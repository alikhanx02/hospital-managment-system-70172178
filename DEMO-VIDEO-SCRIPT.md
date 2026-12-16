# Hospital Patient Management System demo

Allow about 2 minutes 30 seconds. Prepare a fresh build with no patient file. Keep the terminal and browser side by side. Use the fictional records below.

### 0:00–0:20 | Introduction

Start the server and open http://localhost:8080.

“My roll number is 70172178. This is our Hospital Patient Management System. It uses a C++ server and a web interface to demonstrate four data structures. We start with an empty clinic. Watch how the counters change as patients arrive.”

### 0:20–0:55 | Registration

Add Sara, 30, Flu. Then add Ali, 22, Cold and Zain, 40, Cough.

“Each registration creates one patient with a unique ID. The linked list keeps the original registration order. A queue tracks who is waiting, and a binary search tree indexes names. Sara arrived first, so she is at the front. All three patients are waiting.”

### 0:55–1:25 | Sorting and search

Switch to **A to Z**. Search by name for **aLI**, then by ID for **3**.

“Ali sorts before Sara, but Sara still leads the queue. The tree puts Ali to the left of Sara and Zain to the right. That gives us two levels. An in-order traversal lists the names alphabetically. Name search ignores case. Searching by ID scans the linked list and finds Zain.”

### 1:25–2:00 | Treatment

Click **Treat next patient** twice, pausing after each click.

“Sara leaves the queue first. Her status changes to Treated and her record appears on the history stack. Ali goes next. Notice that Ali is now above Sara. The queue serves the earliest arrival first, while the stack displays the latest treatment first. Zain is still waiting. All three records remain in the table.”

### 2:00–2:30 | Restart and recap

Stop the server with Ctrl+C, run it again and refresh the page.

“The server saves records in a text file after registration and treatment. On startup it rebuilds the four structures. We still see one waiting patient and two treated patients. Together, the list, queue, stack and tree give us four useful ways to access the same records.”
