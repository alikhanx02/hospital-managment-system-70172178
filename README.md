# Hospital Patient Management System

A data structures project that models a clinic visit from registration to treatment. The browser displays the waiting line, treatment history and searchable records. A C++ HTTP server manages the records and saves changes locally.

## Group details

| Roll number | GitHub account |
| --- | --- |
| 70172178 | [alikhanx02](https://github.com/alikhanx02) |

[Project repository](https://github.com/alikhanx02/hospital-managment-system-70172178)

## Build and run

Use a C++17 compiler with thread support, a modern browser, a writable backend directory and an available TCP port 8080. The project includes cpp-httplib 0.18.3. No database, Node.js installation or separate web server is required.

Run one of the following command blocks from the repository root. Keep the terminal open. Start the server inside `hospital-system/backend` so it can find `../frontend` and save `patients.txt` in the backend directory.

### Windows PowerShell

Use LLVM-MinGW with its bin directory on PATH. The GCC 4.9.2 bundled with older Dev-C++ installations rejects the C++17 flag.

```powershell
Set-Location .\hospital-system\backend
clang++ -std=c++17 main.cpp -o server.exe -lws2_32
.\server.exe
```

### Linux with GCC

```bash
cd hospital-system/backend
g++ -std=c++17 main.cpp -o server -pthread
./server
```

Open [localhost on port 8080](http://localhost:8080) in the browser. Stop with Ctrl+C. To resume, run the executable again from the same directory and refresh the browser.

## Using the dashboard

1. Fill in **Name**, **Age** (an integer from 1 to 150) and **Disease**. The form allows up to 40 characters per text field. Select **Add patient** and note the assigned ID.
2. Check **Waiting queue** for the current FRONT. Select **Treat next patient** to mark that record Treated. The newest treatment appears at TOP in **Treatment history**.
3. Search by numeric ID or full name. Name matching ignores ASCII case and returns all matching records. Repeat a search after treatment to refresh its result.
4. Switch between **Order added** and **A to Z**. Sorting changes only the displayed table. The counters show total, waiting, treated and tree height in levels.

## How the data structures work

[Hospital.h](hospital-system/backend/Hospital.h) coordinates four linked structures. The list owns each [Patient](hospital-system/backend/Patient.h) object. The other structures hold pointers to the same objects, so a status change is visible across views.

| Implementation | Role | Time complexity excluding file I/O and string processing |
| --- | --- | --- |
| [Singly linked list](hospital-system/backend/LinkedList.h) | Preserves registration order with head and tail pointers | Append O(1), ID lookup and traversal O(n) |
| [FIFO queue](hospital-system/backend/Queue.h) | Registers arrivals at the rear and removes the front for treatment | Enqueue and dequeue O(1) |
| [LIFO stack](hospital-system/backend/Stack.h) | Pushes treated patients and lists newest first. Pop is used for cleanup | Push and pop O(1), display O(t) for t treatments |
| [Binary search tree](hospital-system/backend/BST.h) | Indexes lowercase names, places equal keys on the right and traverses in order for A to Z | Insert and exact lookup O(h), traversal and height O(n) |

For n records, the unbalanced tree can reach height h = n. Each successful addition or treatment also rewrites all n records in registration order. The file uses `id|name|age|disease|status`. Startup rebuilds the structures and continues above the highest ID.

## Files and limits

[main.cpp](hospital-system/backend/main.cpp) uses the bundled [HTTP header](hospital-system/backend/httplib.h) and serves [index.html](hospital-system/frontend/index.html), [style.css](hospital-system/frontend/style.css) and [script.js](hospital-system/frontend/script.js). The data file is created on first save.

Use fictional data on a trusted, isolated network. The server listens on all IPv4 interfaces without authentication and stores records in plain text. File write failures are not reported in the dashboard. The interface has no edit, delete or undo action.

## Demo video

The recording link is pending. Follow the [2–3 minute script](DEMO-VIDEO-SCRIPT.md) and [sample inputs and expected results](demo-tests.md).
