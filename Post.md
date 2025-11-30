# Turning FreeRTOS Tasks into Edge-Aware Workloads  

Hello! 👋 This post walks through a little experiment I’ve been hacking on: a **C library that lets you build “edge-aware” tasks on top of FreeRTOS**.

The core idea:  
> Model an application as *one logical task* but *two physical RTOS tasks* — a **client** and a **server** — and let the system decide at runtime whether the server runs **locally** or is **offloaded** to an edge server.  

When the server runs locally, the client just queues work to a local RTOS task and suspends itself. When the server is offloaded, the client instead forwards the request over the network and waits for the response.

All of this is wrapped in a small framework that also handles **self-suspending tasks**, **monitoring**, and **offloading decisions**.

> 📑 Note: This post explains the ideas and shows some code snippets, but not every single line of the implementation. Think of it as a guide to the architecture rather than a drop-in library. The drop-in library is continuously under development, but can be found here!

---

# 🚀 Why Edge Computing & Offloading in the First Place?

Embedded devices are getting ambitious:

- Camera-based perception on MCUs  
- Local AI inference  
- Multi-sensor fusion  
- Real-time analytics for robots, drones, cars…

But your microcontroller still has:

- Limited CPU  
- Limited RAM  
- Limited energy budget  

So you quickly hit the “this doesn’t fit” wall. That’s where **edge computing** comes in:

- Keep **time-critical & safety-critical** parts on the device.
- Offload **heavy computation** (DNN layers, optimization, data crunching) to a nearby **edge server** with more compute.

This pattern is usually called **offloading** or **remote execution**. But when you’re doing it inside a real-time OS like FreeRTOS, life gets interesting:

- You can’t just `printf` your data to the cloud and hope for the best.
- You need to respect **deadlines**, **periods**, and **task priorities**.
- You should be able to **switch** between local and remote execution *on the fly*, depending on network delay, CPU load, or policy.

This is exactly what this library is trying to explore.

---

# 🧠 Self-Suspending Tasks – The Secret Sauce

Let’s zoom in on one key idea: **self-suspending tasks**.

A **self-suspending task** is a task that voluntarily suspends itself at well-defined points in its control flow. Instead of being force-suspended by someone else (which can be dangerous if the task holds locks or is in a critical section), the task checks a flag:

```c
// Pseudo:
while (1) {
    do_some_work();

    if (should_suspend_me) {
        vTaskSuspend(NULL);  // I voluntarily stop here
    }
}
```

Why is this useful for offloading?

- When we decide a task’s “server part” should move from local to remote,
- We don’t want to kill it mid-write or mid-critical section.
- Instead, we **set a signal** telling it: “At the next safe checkpoint, please suspend yourself.”
- The task reaches `check_self_suspend()` → sees the signal → calls `vTaskSuspend(NULL)`.

This cooperative pattern is the backbone of the offloading library:  
**the offloader never forcefully stomps on your tasks — the tasks participate.**

---

# 📦 Big Picture: The Edge Task Library

Conceptually, the experiment does four things:

1. **Wraps your application as an “edge application task” (EA task)**  
   One logical application = client + server tasks (or just local).

2. **Tracks metrics** about each task  
   - Execution time, CPU cycles, data size, period, etc.

3. **Implements a self-suspension protocol**  
   - A control flag signals “please suspend”.
   - Tasks check this flag at safe points.

4. **Provides an offloading engine**  
   - Periodically decides: run locally vs offload.
   - Communicates with an edge server via HTTP.
   - Can be overridden over UART with human-readable commands.

Let’s unpack that.

---

## 🖼️ Suggested Image #1 – Architecture Overview

**Description for image generation:**

> A diagram showing an MCU on the left (with the FreeRTOS logo) and an Edge Server on the right (a small “server rack” icon).  
> Inside the MCU box:
> - A “Client Task (MyTask-cl)” block.
> - A “Server Task (MyTask-sv)” block.
> - A “Task Monitor” box observing both.
> - Queues connecting client ↔ server.
> A dashed arrow from the Client Task to the Edge Server labelled “HTTP Request (offload)”.  
> A small box labelled “Offload Controller” watches metrics and decides LOCAL vs REMOTE.  
> Arrows showing:
> - Local mode: Client → Queue → Server (local).  
> - Remote mode: Client → HTTP → Edge Server.

---

# 🔍 Edge Application Tasks: Client & Server

The library introduces this abstraction:

> An **Edge Application Task** (EA task) is one logical application represented as:
>
> - A **client task** (always running on the device)  
> - A **server task** (runs locally *or* gets offloaded)  
> - Or a simpler **local-only task** (just one RTOS task)

Naming convention (example `MyTask`):

- `MyTask-cl` → client task (always local)
- `MyTask-sv` → server task (local heavy compute segment)
- `MyTask-lc` → local-only “classic” FreeRTOS task

You don’t manually call `xTaskCreatePinnedToCore()` for each one. Instead, you use a helper like:

```c
int CreateEATaskPinnedToCoreDynamic(
    const char *TaskName,
    UBaseType_t Priority,
    TaskFunction_t TaskCodeClient,
    TaskFunction_t TaskCodeServer,
    // ... other config (core, period, WCET, execution site, etc.)
);
```

- If you pass an **offloadable application type**, the library creates:
  - `TaskName-cl` and `TaskName-sv`  
  - Sets up queues and bookkeeping structs.
- If you pass **LOCAL**, it creates `TaskName-lc` only.

Behind the scenes, each task is registered in a global array of structs (a sort of **task table**) that tracks:

- Task handle
- Name
- Type (client/server/local)
- Period, WCET
- Execution site (LOCAL / REMOTE)
- Edge host (`192.168.x.y:port`)
- Last execution metrics (time, CPU cycles, data size)
- A `relation` string linking client ↔ server

This table is what the offloader and monitoring system use to make decisions.

---

## 🖼️ Suggested Image #2 – Task Model

**Description for image generation:**

> A diagram with three columns:
> - Left: “Logical Application: ImageFilter” (one box).
> - Middle: “Client Task: ImageFilter-cl” and “Server Task: ImageFilter-sv” stacked vertically, connected by two arrows representing client→server and server→client queues.
> - Right: “Execution Site” showing two modes:
>   - LOCAL: Server Task box inside MCU.  
>   - REMOTE: Server Task ghosted out on MCU, a solid “ImageFilter-sv (remote)” box on an Edge Server.  
> A small toggle switch icon labelled “Offload Decision” flipping between LOCAL and REMOTE.

---

# ⏱️ Monitoring Tasks (without losing your mind)

To make offloading decisions, we need **measurements**. For each monitored task, the library wraps the main job with:

```c
monitor_sample_t s = start_task_monitoring();

/* Your task’s actual work here */
process_image(frame);
filter_noise();
run_fft();

int idx = end_task_monitoring(s, payload_size_bytes);
check_self_suspend(idx);
```

What happens inside:

- `start_task_monitoring()`:
  - Records current **tick count** and **CPU cycle counter**.
- `end_task_monitoring()`:
  - Reads end tick + cycles.
  - Computes:
    - Execution time in ms (OE2EL).
    - CPU cycles.
    - Stores payload size (e.g., bytes sent or processed).
    - Updates the entry in the task table.
- `check_self_suspend(idx)`:
  - Looks at a control flag (`signal_request`) associated with that task.
  - If the offloader (or UART interface) has requested suspension, the task calls `vTaskSuspend(NULL)` *right there*.

This pattern makes each task **cooperative**: it runs, reports, then politely asks “should I put myself to sleep now?”.

---

# 💤 Self-Suspension Protocol

The suspension logic is simple but powerful:

- Each monitored task has a `signal_request` field:
  - `SIGNAL_WAIT` → keep running as usual.
  - `SIGNAL_SUSPEND` → next time you finish a job, suspend yourself.

Pseudo-code:

```c
void check_self_suspend(int idx)
{
    if (monitoredTasks[idx].signal_request == SIGNAL_SUSPEND) {
        monitoredTasks[idx].signal_request = SIGNAL_WAIT;
        vTaskSuspend(NULL);  // self-suspend current task
    }
}
```

Who sets this flag?

- The **Offloader** when it decides a server should move to the edge.
- The **Task Interface (UART)** when an external controller says “SUSPEND TaskX-sv”.

The nice part: tasks only suspend at the **end of a cycle**, when they’re not inside critical sections or holding shared resources. Much nicer than an arbitrary async stop.

---

# 🧮 Offload Controller: Local vs Edge

Now the fun part: **deciding where to run the server part**.

There’s a dedicated FreeRTOS task — think `OffloadControllerTask` — that:

1. Wakes up periodically (e.g., every 500 ms).
2. Scans the task table to find **client tasks** (`*-cl`).
3. For each client, gathers:
   - Its period, latest execution time, data size.
   - Its associated server’s metrics.
4. Calls a prediction engine to estimate remote execution time:
   - Sometimes via **UART** to an external predictor (PC / ML model).
   - Or using a simple local heuristic.

The predictor returns something like:

```c
// For each client:
prediction[i].remote_et_ms  // predicted time if offloaded
prediction[i].host          // suggested edge host
```

Then, depending on the selected mode, the controller runs one of:

- **Always Local**: everything stays on the device.
- **Always Remote**: everything offloaded (for experiments).
- **Greedy**: offload tasks where remote_et < local_et.
- **Lyapunov-based**: a more advanced control algorithm that considers:
  - Queues, backlog, deadlines.
  - Trade-offs between delay and resource usage.
- **RODA or other heuristics**: custom lightweight policies.

The controller finally decides for each client:

```c
best_decision[i] = true;  // offload
// or
best_decision[i] = false; // keep local
```

and updates:

- `execution_site` (LOCAL/REMOTE),
- `host` (edge server address),
- Sometimes sets `signal_request` on the corresponding server task so it self-suspends if switching to REMOTE.

---

## 🖼️ Suggested Image #3 – Offload Decision Timeline

**Description for image generation:**

> A horizontal timeline representing time slices (0 ms, 500 ms, 1000 ms…).  
> At each 500 ms mark, a bubble labeled “Offload Controller Tick” that:
>  - Reads metrics (small icons of charts).
>  - Computes predictions (calculator icon).
>  - Emits decisions (arrows pointing to tasks: “TaskA → REMOTE”, “TaskB → LOCAL”).  
> Some segments show the server box moving from MCU to Edge Server (remote mode) then back.

---

# 🌐 Client Behavior: Local vs HTTP Mode

From the application developer’s perspective, the **client task** is where you write your logic. Something like:

```c
void MyTaskClient(void *pvParameters)
{
    for (;;) {
        monitor_sample_t s = start_task_monitoring();

        // 1) Prepare request (e.g., sensor data, image, etc.)
        build_request(&req);

        // 2) Decide how to send it (local queue vs HTTP).
        if (is_server_remote("MyTask")) {
            send_request_to_edge_http(&req);
            wait_for_edge_response(&resp);
        } else {
            send_request_to_local_server_queue(&req);
            wait_for_local_server_response(&resp);
        }

        // 3) Handle response
        process_response(&resp);

        int idx = end_task_monitoring(s, req.size_bytes);
        check_self_suspend(idx);
    }
}
```

`is_server_remote("MyTask")` consults the task table: if its server’s execution site is REMOTE, the client uses the **Edge Communications Manager** to speak HTTP to `host`. Otherwise, it just uses FreeRTOS queues to talk to the local server task.

So you **don’t** change your application logic each time you move a function to the edge — the library flips the path.

---

# 🎧 UART Control: ONLOAD, OFFLOAD, SUSPEND, RESUME

Sometimes you want a human (or another controller) to override the offloader:

- Force a task to offload.
- Bring a task back on-device.
- Suspend or resume specific tasks.
- Change edge hosts on the fly.

For that, there’s a small UART-based **Task Interface** task that reads commands like:

```txt
{[ImageTask-sv, offload, host, 192.168.2.50:9000],
 [ImageTask-sv, onload,  host, 192.168.2.10:8000]}
```

The parser translates each entry into:

```c
typedef struct {
    char name[32];      // "ImageTask-sv"
    char action[16];    // "offload" / "onload" / "suspend" / "resume"
    char parameter[16]; // e.g., "host"
    char value[64];     // e.g., "192.168.2.50:9000"
} task_decision_t;
```

Then applies them:

- **OFFLOAD**:
  - Mark the server execution site as REMOTE.
  - Update `host` for client & server.
  - Set `signal_request = SIGNAL_SUSPEND` for the server → it self-suspends at next checkpoint.

- **ONLOAD**:
  - Mark the server execution site as LOCAL.
  - Resume the server task if it was suspended.
  - Optionally resume the client if needed.

- **SUSPEND** / **RESUME**:
  - Direct cooperative suspension / resumption of the given task.

This gives you a nice **text protocol** to orchestrate experiments or integrate a controller PC.

---

## 🖼️ Suggested Image #4 – UART Command Console

**Description for image generation:**

> A pseudo-terminal screenshot style image showing a serial console.
> On the left: incoming commands:
>   `[ImageTask-sv, offload, host, 192.168.2.50:9000]`
>   `[ImageTask-sv, onload, host, 192.168.2.10:8000]`
> On the right: a “Task Table” representation updating with:
>   - Name: ImageTask-sv
>   - Execution Site: LOCAL → REMOTE → LOCAL  
> Animated arrows from the console text to the MCU task table, illustrating that UART commands change task state.

---

# 📊 System Metrics: Beyond Single Tasks

The library doesn’t just look at individual tasks. It also has a **System Metrics** module that collects:

- CPU load, CPU frequency
- Heap usage (total, free, largest block)
- Wireless stats (RSSI, channel, TX power)
- Possibly temperature or other sensors

This is wrapped into a `system_resources_t` struct and can be serialized over UART or used directly by the offloader:

- When CPU is overloaded → offload more tasks.
- When RSSI is poor (bad Wi-Fi quality) → prefer local.
- When energy-saving is important → offload energy-hungry tasks to a plugged-in edge server.

So you can imagine evolving the offloader from “delay-only” to **multi-criteria**: delay + energy + reliability.

---

# 🧩 Putting It All Together – A Minimal Example Flow

Let’s walk through a scenario for a single application `ImageTask`:

1. **Initialization**
   - You call `CreateEATaskPinnedToCoreDynamic("ImageTask", ...)` with both client & server functions.
   - Library creates:
     - `ImageTask-cl` (client).
     - `ImageTask-sv` (server).
   - It also registers both in the task table and sets default execution site = LOCAL.

2. **Local Operation**
   - `ImageTask-cl`:
     - Reads camera frames.
     - Sends them to `ImageTask-sv` via a FreeRTOS queue.
     - Waits for processed frames.
   - `ImageTask-sv` runs locally, doing e.g., image filtering or object detection.

3. **Monitoring + Offload Decision**
   - Every 500 ms, `OffloadControllerTask`:
     - Reads execution metrics of `ImageTask-cl` and `ImageTask-sv`.
     - Predicts remote execution time for `ImageTask` on the edge.
     - Decides that offloading will reduce delay (or energy, or both).
     - Marks `ImageTask-sv` execution site as REMOTE.
     - Sets `signal_request = SIGNAL_SUSPEND` for `ImageTask-sv`.

4. **Server Self-Suspends**
   - On its next loop, `ImageTask-sv` calls `check_self_suspend()` at the end of a job.
   - Sees `SIGNAL_SUSPEND` → calls `vTaskSuspend(NULL)`.
   - Local heavy compute is now “parked”.

5. **Client Switches to HTTP Mode**
   - `ImageTask-cl` sees that its server is now REMOTE.
   - Instead of `xQueueSend()` to a local server, it:
     - Packs frame into an HTTP request.
     - Sends it to `host` (edge server).
     - Waits for the HTTP response.
   - Response comes back → client proceeds as usual.

6. **Manual Override Over UART**
   - You type into UART:
     ```txt
     [ImageTask-sv, onload, host, 127.0.0.1:0]
     ```
   - The library:
     - Marks server as LOCAL.
     - Resumes `ImageTask-sv`.
     - Client now goes back to queue-based communication.

All of this with **no changes to the core application logic** beyond using the EA task API and the monitoring helpers.

---

# 🧵 What You Can Build on Top

Once you have this pattern, you can start playing with:

- **Adaptive offloading policies**:
  - Deadline-aware.
  - Energy-aware.
  - Reliability-aware (considering network jitter).
- **Scheduling integration**:
  - Combine with EDF or Rate Monotonic in FreeRTOS.
  - Use periods and WCETs to maintain schedulability when tasks move.

- **Multi-edge setups**:
  - Different edge servers with different capabilities.
  - Let the prediction module pick not only *local vs remote* but *which edge*.

- **Application-level QoS knobs**:
  - Some tasks are “must stay local”.
  - Some are “best effort, offload when possible”.

---

# ✅ Summary

We’ve just walked through a small but powerful idea:

> Wrap your FreeRTOS tasks in a library that models them as **edge-aware client/server pairs**, adds **monitoring**, **self-suspending**, and an **offload controller** so they can transparently jump between **local execution** and **edge servers**.

Key ingredients:

- **EA Tasks**: client + server abstraction.
- **Monitoring hooks** at each cycle.
- **Self-suspending protocol** for safe offload transitions.
- **Offload controller + prediction engine**.
- **UART control plane** so humans/tools can orchestrate it.

If you’d like, in a follow-up post we can:

- Walk through a concrete example with real code for `ImageTask-cl`/`sv`.
- Show how to plug in a real prediction model.
- Or extend this with EDF scheduling for the local tasks. 😄

If you build something on top of this idea — or break it spectacularly — I’d love to hear about it.
