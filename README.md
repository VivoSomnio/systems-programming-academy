# Systems Programming Academy

Welcome! The Systems Programming Academy (SPA) teaches you to build real
systems software, one small runnable program at a time. Each lesson teaches one
idea and shows it in six languages side by side: C, C++, C#, Go, Python and
TypeScript. Optional EXTENDED companion lessons show the same idea in Assembly
(Windows and Linux), Rust, Erlang and Solidity.

Volume 1, *Foundations of Systems Programming*, starts with setting up your
tools and the language basics, then moves through files, databases, CRUD
applications, REST APIs, networking and web applications. Everything builds
toward one small but complete platform: a notes application with file import
and export, MySQL storage, search, a REST API, a simple web page, validation,
error handling, logging and a Git history.

Volume 2, *Operating Systems*, looks inside the system your programs run on:
processes, file descriptors, system calls, libraries and linking, fork, exec
and wait, signals, file systems, virtual memory, memory-mapped files, threads,
synchronization, services and daemons, containers, and the ways programs talk
to each other. Every lesson runs on Windows first, then the same steps in
Ubuntu under WSL, which Volume 1, Chapter 13 sets up. It builds toward a small
service manager.

## Get the lessons

You do **not** need a GitHub account to read this page or to download the
lessons. Anyone can view and download this repository. You will create a GitHub
account later in the course, when you publish your own work.

There are two ways to get the lessons. Way 1, Git, is recommended; Way 2 needs no tools.

### Way 1: Git (recommended; one command gets every update)

Git copies the whole repository to your computer and can fetch new and
corrected lessons later with one command. Lesson 1.9 teaches Git properly; the
steps below are all you need for now.

**Step 1: install Git (once).** Open **PowerShell** (press the Windows key, type
`PowerShell`, and press Enter) and run:

```
winget install --id Git.Git --exact --source winget
```

The first time you use winget, it may ask whether you agree to the source
agreements terms. Type `Y` and press Enter. If PowerShell says `winget` is not
recognized, open the **Microsoft Store**, search for **App Installer**, click
**Get** or **Update**, then close PowerShell, open a new one, and run the
command again.

Or, if you prefer: download the 64-bit "Git for Windows" installer from
https://git-scm.com/install/windows and run it. Keep the default answer on
every page.

When the install finishes, **close PowerShell and open a new one**, so it can
find the `git` command. Check that it works:

```
git --version
```

It prints a version such as `git version 2.55.0.windows.1`. Any version from
2.55 on is fine.

**Step 2: choose where the lessons go.** A new PowerShell (or Git Bash) window
starts in your home folder, `C:\Users\<your name>`, which both call `~`. To keep
the lessons in your Documents folder instead, run this (it works the same in
PowerShell and Git Bash):

```
cd ~/Documents
pwd
```

`pwd` prints the folder you are in. It should end in `Documents`. If it does
not, the clone in the next step lands somewhere else.

**Step 3: copy the lessons to your computer.** Run:

```
git clone https://github.com/VivoSomnio/systems-programming-academy.git
```

Git creates a folder named `systems-programming-academy` inside the folder you
were in. With the commands above, that is
`C:\Users\<your name>\Documents\systems-programming-academy`. No account or
password is needed.

**Step 4: open the folder.** Run (Git Bash or PowerShell):

```
cd systems-programming-academy
explorer .
```

File Explorer opens the folder. Open a volume folder, `Volume 1` or `Volume 2`,
and then a chapter.

**Getting updates later.** Open PowerShell or Git Bash, go back into the folder, and run
`git pull`:

```
cd ~/Documents/systems-programming-academy
git pull
```

It downloads every new and corrected lesson.

**Keep your own work somewhere else.** Do not save files or type your programs
inside `systems-programming-academy`. Treat it as a read-only library. If you
change files there, `git pull` may refuse to update them. The course keeps your
own programs in a separate folder, `C:\Users\<your name>\spa`, which Chapter 1 creates and
Lesson 1.9 turns into your own Git repository.

### Way 2: download a zip (quickest, no tools needed)

1. Open the **Releases** page:
   https://github.com/VivoSomnio/systems-programming-academy/releases
2. Under the newest release, click the `.zip` file (for example
   `SPA_Volume1_Chapter1.zip`) to download it. Your browser saves it to your
   **Downloads** folder.
3. Open File Explorer, go to **Downloads**, right-click the zip, and choose
   **Extract All...**. Pick a folder you will find again, for example your
   **Documents** folder, and click **Extract**.
4. Open the new folder, then the volume folder (`Volume 1` or `Volume 2`), then
   the chapter you want.

When a new release appears with more chapters, download its zip the same way.
A volume's newest zip holds every published lesson of that volume, so it
replaces the older zips of the same volume.

## Open the lessons

The lessons are Word documents (`.docx`). Open them with any of these:

- **Microsoft Word**, if you have it.
- **LibreOffice Writer**, free, from https://www.libreoffice.org.
- **Word for the web**, free with a Microsoft account, at https://www.office.com.

## Where to start

Start with **Chapter 01 - Development Environment**, Lesson 1.1, and work in
order. Each lesson assumes the ones before it, and Chapter 1 installs every tool
the rest of the course uses.

Volume 2 starts with **Chapter 01 - Processes** in the `Volume 2` folder. It
assumes all of Volume 1, including Chapter 13's Ubuntu setup.

## Folder layout

```
Volume 1/
  Chapter 01 - Development Environment/
  Chapter 02 - Language Fundamentals/
  ...
Volume 2/
  Chapter 01 - Processes/
  Chapter 02 - File Descriptors/
  ...
```

Each chapter folder holds its lesson documents (`.docx`, opens in Microsoft Word
or LibreOffice). File names keep the lesson number, so they sort in order, for
example `SPA_Vol1_Ch5_Lesson5_1_Create_Records.docx`. A name with an `a` after
the number, or `EXTENDED` in it, is the optional companion lesson. Project
documents close each chapter.

## Published chapters

<!-- published-chapters:begin -->
- `Volume 1/Chapter 01 - Development Environment` (14 lessons)
- `Volume 1/Chapter 02 - Language Fundamentals` (34 lessons, 4 projects)
- `Volume 1/Chapter 03 - File Handling` (38 lessons, 4 projects)
- `Volume 1/Chapter 04 - Databases` (30 lessons, 2 projects)
- `Volume 1/Chapter 05 - CRUD Applications` (18 lessons, 2 projects)
- `Volume 1/Chapter 06 - RESTful APIs` (44 lessons, 4 projects)
- `Volume 1/Chapter 07 - Networking Basics` (22 lessons, 2 projects)
- `Volume 1/Chapter 08 - Web Applications` (22 lessons, 2 projects)
- `Volume 1/Chapter 09 - Memory Management` (20 lessons, 2 projects)
- `Volume 1/Chapter 10 - Data Structures` (18 lessons, 2 projects)
- `Volume 1/Chapter 11 - Debugging` (16 lessons, 2 projects)
- `Volume 1/Chapter 12 - Developer Workflow` (20 lessons, 1 project)
- `Volume 1/Chapter 13 - Linux Workflow` (15 lessons, 1 project)
- `Volume 1/Final Project - Notes Platform` (0 lessons, 6 parts)
- `Volume 2/Chapter 01 - Processes` (12 lessons, 2 projects)
- `Volume 2/Chapter 02 - File Descriptors` (14 lessons, 2 projects)
- `Volume 2/Chapter 03 - System Calls` (10 lessons, 2 projects)
- `Volume 2/Chapter 04 - Libraries, Linking, and ABI` (10 lessons, 2 projects)
- `Volume 2/Chapter 05 - Fork, Exec, Wait` (10 lessons, 2 projects)
- `Volume 2/Chapter 06 - Signals` (14 lessons, 2 projects)
- `Volume 2/Chapter 07 - File Systems` (10 lessons, 2 projects)
- `Volume 2/Chapter 08 - Virtual Memory` (8 lessons, 2 projects)
- `Volume 2/Chapter 09 - Memory-Mapped Files` (6 lessons, 2 projects)
- `Volume 2/Chapter 10 - Threads` (8 lessons, 2 projects)
- `Volume 2/Chapter 11 - Synchronization` (12 lessons, 2 projects)
- `Volume 2/Chapter 12 - Semaphores` (6 lessons, 2 projects)
- `Volume 2/Chapter 13 - Services and Daemons` (12 lessons, 2 projects)
<!-- published-chapters:end -->

## The whole course at a glance

This section is the map of everything the Academy will teach, so you can see
what it is and what it is not before you start, and where any lesson you are
reading sits in the whole.

**What it is.** Eight volumes that build on each other, from installing a
compiler to building and operating complete systems: the language fundamentals,
files, databases, APIs, networking and web applications of Volume 1; the
operating system of Volume 2; network programming, infrastructure, distributed
systems, cloud and DevOps engineering in Volumes 3 to 7; and capstone projects
in Volume 8 that rebuild and verify the systems from the earlier volumes. Every
lesson teaches one idea with one small runnable program, shown in six languages
side by side (C, C++, C#, Go, Python and TypeScript), with the exact output to
expect. Every chapter ends in a project that combines only what its lessons
taught. Each volume closes with one or more final projects. The optional
EXTENDED companions show the same idea in Assembly, Rust, Erlang and Solidity.

**What it is not.** It is not a reference manual, a framework tutorial, or an
exam prep course, and it does not teach one language in isolation. There is no
code to copy: every program is printed in its lesson for you to type. It does
not assume anything you have not been taught earlier in the course, so it is
long, and it is meant to be worked in order.

The list below is generated from the course plan. A **published** chapter is
in this repository now. A **planned** chapter is written to the same standard
and released when it passes the same checks, so its titles may still change a
little. Open a volume to see its chapters, lessons and projects.

<!-- curriculum:begin -->
The whole course is 8 volumes, 126 chapters and 989 lessons, plus a project at the end of most chapters and the volumes' final projects. Each chapter below says **published** (its lessons are in this repository now) or **planned** (written to the same standard, released chapter by chapter). Every published lesson is complete: you can finish a chapter today and the next one builds on it when it arrives.

<details>
<summary><b>Volume 1: Foundations of Systems Programming</b> (13 chapters, published)</summary>

- **Chapter 1: Development Environment** (published)
  - Lessons: 1.1 C Setup; 1.2 C++ Setup; 1.3 C# Setup; 1.4 Go Setup; 1.5 Python Setup; 1.6 TypeScript Setup; 1.7 Compiler Basics; 1.8 Build vs Run; 1.9 Using Git; 1.10 First Multi-Language Project; 1.11 Assembly Setup (Optional); 1.12 Rust Setup (Optional); 1.13 Erlang Setup (Optional); 1.14 Solidity Setup (Optional)
  - Project: System Information Utility
- **Chapter 2: Language Fundamentals** (published)
  - Lessons: 2.1 Variables; 2.2 Functions; 2.3 User Input; 2.4 Conditions; 2.5 Loops; 2.6 Strings; 2.7 Arrays and Collections; 2.8 Maps and Dictionaries; 2.9 Structs and Classes; 2.10 Modules; 2.11 Error Handling; 2.12 Working With Dates and Times; 2.13 Working With Directories; 2.14 Working With Environment Information; 2.15 Working With Host and Operating System Information; 2.16 Working With Network Adapter Information; 2.17 Libraries and Packages
  - Project: System Information Utility
- **Chapter 3: File Handling** (published)
  - Lessons: 3.1 Create File; 3.2 Read File; 3.3 Write File; 3.4 Append File; 3.5 Overwrite File; 3.6 Delete File; 3.7 Rename File; 3.8 Copy File; 3.9 Move File; 3.10 File Metadata; 3.11 Directory Traversal; 3.12 Searching Files; 3.13 Text Parsing; 3.14 CSV Files; 3.15 JSON Files; 3.16 Binary Files; 3.17 Configuration Files; 3.18 Logging; 3.19 File Handling Errors
  - Project: Mini File Explorer
  - Project: Contact Manager
- **Chapter 4: Databases** (published)
  - Lessons: 4.0 MySQL Setup; 4.1 Database Concepts; 4.2 MySQL Fundamentals; 4.3 SQL Basics; 4.4 Tables; 4.5 INSERT; 4.6 SELECT; 4.7 UPDATE; 4.8 DELETE; 4.9 Filtering; 4.10 Sorting; 4.11 Joins; 4.12 Indexes; 4.13 Transactions; 4.14 Database Error Handling
  - Project: Database-Backed Contact Manager
- **Chapter 5: CRUD Applications** (published)
  - Lessons: 5.1 Create Records; 5.2 Read Records; 5.3 Update Records; 5.4 Delete Records; 5.5 Search Records; 5.6 Validation; 5.7 Imports; 5.8 Exports; 5.9 CRUD Error Handling
  - Project: Contact Manager
- **Chapter 6: RESTful APIs** (published)
  - Lessons: 6.0 API Setup; 6.1 What Is an API; 6.2 REST Fundamentals; 6.3 Resources and Endpoints; 6.4 HTTP Clients; 6.5 GET Requests; 6.6 POST Requests; 6.7 PUT Requests; 6.8 PATCH Requests; 6.9 DELETE Requests; 6.10 Query Parameters; 6.11 Path Parameters; 6.12 JSON Requests; 6.13 JSON Responses; 6.14 HTTP Status Codes; 6.15 Error Responses; 6.16 Authentication Basics; 6.17 API Versioning; 6.18 Pagination; 6.19 API Testing with Postman and curl; 6.20 API Documentation; 6.21 API Error Handling
  - Project: Contact Manager REST API
- **Chapter 7: Networking Basics** (published)
  - Lessons: 7.1 IP Addresses; 7.2 Hostnames; 7.3 DNS Lookups; 7.4 Testing Connectivity; 7.5 HTTP Requests; 7.6 TCP Versus UDP; 7.7 Ports; 7.8 Network Utilities; 7.9 Traceroute; 7.10 TCP Sockets; 7.11 UDP Sockets
  - Project: Network Diagnostic Utility
- **Chapter 8: Web Applications** (published)
  - Lessons: 8.0 Web Setup; 8.1 HTTP Review; 8.2 Routing; 8.3 Templates; 8.4 Forms; 8.5 Sessions; 8.6 Authentication; 8.7 Static Assets; 8.8 Frontend Integration; 8.9 CRUD Web Interfaces; 8.10 Web Application Error Handling
  - Project: Web Contact Manager
- **Chapter 9: Memory Management** (published)
  - Lessons: 9.1 Stack Memory; 9.2 Heap Memory; 9.3 malloc and new; 9.4 free and delete; 9.5 Smart Pointers; 9.6 Go Garbage Collection; 9.7 Python Memory; 9.8 TypeScript Memory; 9.9 Memory Leaks; 9.10 Memory Management Error Handling
  - Project: Memory Pool
- **Chapter 10: Data Structures** (published)
  - Lessons: 10.1 Arrays; 10.2 Dynamic Arrays; 10.3 Linked Lists; 10.4 Stacks; 10.5 Queues; 10.6 Hash Tables; 10.7 Trees; 10.8 Graphs; 10.9 Big-O Fundamentals
  - Project: In-Memory Database
- **Chapter 11: Debugging** (published)
  - Lessons: 11.0 Installing the Debugging Tools; 11.1 Reading Errors; 11.2 gdb; 11.3 valgrind; 11.4 AddressSanitizer; 11.5 Stack Traces; 11.6 Logging Strategies; 11.7 Debugging Workflow
  - Project: Repair Five Broken Programs
- **Chapter 12: Developer Workflow** (published)
  - Lessons: 12.1 What Is Version Control; 12.2 Git Repositories; 12.3 git clone; 12.4 git status; 12.5 git add; 12.6 git commit; 12.7 git log; 12.8 git branch; 12.9 git merge; 12.10 git rebase; 12.11 git stash; 12.12 git fetch; 12.13 git pull; 12.14 git push; 12.15 Conflict Resolution; 12.16 Cherry Picking; 12.17 Reset Versus Revert; 12.18 Git Best Practices; 12.19 Pull Requests and Code Review
  - Project: Professional Git Workflow
- **Chapter 13: Linux Workflow** (published)
  - Lessons: 13.0 Linux Setup; 13.1 Shell Basics; 13.2 File Operations; 13.3 Users; 13.4 SSH Keys; 13.5 Permissions; 13.6 Processes; 13.7 grep; 13.8 sed; 13.9 awk; 13.10 make; 13.11 cmake; 13.12 Build Automation; 13.13 Environment Variables
  - Project: Linux Build and Run Runbook
- **Final Project: Notes Platform** (published)

</details>

<details>
<summary><b>Volume 2: Operating Systems</b> (16 chapters, 13 of 16 chapters published)</summary>

- **Chapter 1: Processes** (published)
  - Lessons: 1.1 Process Basics; 1.2 PIDs; 1.3 Process Trees; 1.4 Process States; 1.5 Monitoring Processes; 1.6 Attaching a Debugger and Reading Core Dumps
  - Project: Process Viewer
- **Chapter 2: File Descriptors** (published)
  - Lessons: 2.1 stdin; 2.2 stdout; 2.3 stderr; 2.4 Redirects; 2.5 File Handles; 2.6 Anonymous Pipes; 2.7 Sockets as File Descriptors
  - Project: Stream Tee Utility
- **Chapter 3: System Calls** (published)
  - Lessons: 3.1 What Is A System Call; 3.2 File Syscalls; 3.3 Process Syscalls; 3.4 Networking Syscalls; 3.5 User Management
  - Project: System Call Explorer
- **Chapter 4: Libraries, Linking, and ABI** (published)
  - Lessons: 4.1 Static and Dynamic Libraries; 4.2 Building and Linking a Library; 4.3 Name Mangling and extern "C"; 4.4 Calling Conventions and the ABI; 4.5 Mixing Toolchains
  - Project: Cross-Toolchain Library Bridge
- **Chapter 5: Fork, Exec, Wait** (published)
  - Lessons: 5.1 Child Processes; 5.2 fork(); 5.3 exec(); 5.4 wait(); 5.5 Process Pipelines
  - Project: Mini Shell
- **Chapter 6: Signals** (published)
  - Lessons: 6.1 Signal Basics; 6.2 Signal Handlers; 6.3 SIGINT; 6.4 SIGTERM; 6.5 Graceful Shutdown; 6.6 SIGCHLD; 6.7 SIGPIPE
  - Project: Signal-Aware Service
- **Chapter 7: File Systems** (published)
  - Lessons: 7.1 Volumes and File Systems; 7.2 Inodes and File IDs; 7.3 Hard Links and Symbolic Links; 7.4 Access Control Lists; 7.5 Permission Bits and Ownership
  - Project: File System Inspector
- **Chapter 8: Virtual Memory** (published)
  - Lessons: 8.1 Address Spaces; 8.2 Pages and Page Faults; 8.3 Reserving and Committing Memory; 8.4 Memory Protection
  - Project: Memory Map Viewer
- **Chapter 9: Memory-Mapped Files** (published)
  - Lessons: 9.1 Mapping a File; 9.2 Writing Through a Mapping; 9.3 Private Mappings and Copy-on-Write
  - Project: Mapped Record Store
- **Chapter 10: Threads** (published)
  - Lessons: 10.1 Thread Creation; 10.2 Thread Lifecycle; 10.3 Thread Communication; 10.4 Scheduling and Priorities
  - Project: Multi-Threaded Log Parser
- **Chapter 11: Synchronization** (published)
  - Lessons: 11.1 Mutexes; 11.2 RW Locks; 11.3 Condition Variables; 11.4 Thread Safety; 11.5 Deadlock; 11.6 Atomics and Memory Ordering
  - Project: Thread Pool
- **Chapter 12: Semaphores** (published)
  - Lessons: 12.1 Semaphore Basics; 12.2 Producer Consumer; 12.3 Resource Locking
  - Project: Resource Pool
- **Chapter 13: Services and Daemons** (published)
  - Lessons: 13.1 What a Service Is; 13.2 Writing a Windows Service; 13.3 systemd Units; 13.4 Service Logs; 13.5 Restart Policies and Recovery; 13.6 Scheduled Tasks
  - Project: Installed Signal-Aware Service
- **Chapter 14: Process Isolation and Containers** (planned)
  - Lessons: 14.1 Job Objects; 14.2 Control Groups; 14.3 Namespaces; 14.4 Root File Systems; 14.5 Container Engines
  - Project: Mini Container Runner
- **Chapter 15: IPC and Message Queues** (planned)
  - Lessons: 15.1 Named Pipes; 15.2 Unix Domain Sockets; 15.3 Message Queues; 15.4 Message Brokers: RabbitMQ, Kafka, SQS, and Service Bus; 15.5 First Messages with RabbitMQ and Kafka; 15.6 Exchanging JSON Messages
  - Project: Local Chat System
- **Chapter 16: Shared Memory** (planned)
  - Lessons: 16.1 Shared Memory Objects; 16.2 Laying Out Shared Data; 16.3 Multi-Process Access
  - Project: Shared Memory Dashboard
- **Final Project: Mini Service Manager** (planned)

</details>

<details>
<summary><b>Volume 3: Network Programming</b> (19 chapters, planned)</summary>

Teach students how applications communicate over networks.

- **Chapter 1: TCP Fundamentals** (planned)
  - Lessons: 1.0 Packet Capture Setup; 1.1 Networking Review; 1.2 IP Addresses; 1.3 Ports; 1.4 Connections; 1.5 Client/Server Model; 1.6 TCP Handshake; 1.7 TCP Reliability; 1.8 TCP Streams
  - Project: TCP Connectivity Tester
- **Chapter 2: TCP Clients** (planned)
  - Lessons: 2.1 Creating Connections; 2.2 Sending Data; 2.3 Receiving Data; 2.4 Connection Timeouts; 2.5 Reconnection Logic; 2.6 Error Handling
  - Project: Multi-Protocol Client
- **Chapter 3: TCP Servers** (planned)
  - Lessons: 3.1 Listening Sockets; 3.2 Accepting Connections; 3.3 Connection Lifecycle; 3.4 Echo Services; 3.5 Server Logging
  - Project: Echo Server
- **Chapter 4: UDP Programming** (planned)
  - Lessons: 4.1 Datagram Basics; 4.2 UDP Clients; 4.3 UDP Servers; 4.4 Broadcast; 4.5 Reliability Tradeoffs
  - Project: UDP Chat Utility
- **Chapter 5: Multi-Client Servers** (planned)
  - Lessons: 5.1 Concurrent Clients; 5.2 Thread-per-Connection; 5.3 Worker Pools; 5.4 Connection Tracking
  - Project: Multi-User Chat Server
- **Chapter 6: Protocol Design** (planned)
  - Lessons: 6.1 Text Protocols; 6.2 Binary Protocols; 6.3 Versioning; 6.4 Message Framing; 6.5 Protocol Evolution
  - Project: IRC Chat Server
- **Chapter 7: Packet Structures** (planned)
  - Lessons: 7.1 Serialization; 7.2 Message Headers; 7.3 Payload Design; 7.4 Checksums; 7.5 Compatibility
  - Project: Binary Messaging Framework
- **Chapter 8: Event Loops** (planned)
  - Lessons: 8.1 Blocking IO; 8.2 Non-Blocking IO; 8.3 Event Driven Design; 8.4 Scalability Patterns
  - Project: Event Driven Server
- **Chapter 9: select()** (planned)
  - Lessons: 9.1 API Overview; 9.2 Connection Multiplexing; 9.3 Practical Limits
  - Project: select() Chat Server
- **Chapter 10: poll()** (planned)
  - Lessons: 10.1 poll Fundamentals; 10.2 Scaling Connections; 10.3 Practical Usage
  - Project: poll() Chat Server
- **Chapter 11: epoll(), IOCP, and io_uring** (planned)
  - Lessons: 11.1 epoll Overview; 11.2 Edge Triggered; 11.3 Level Triggered; 11.4 High Scale Servers; 11.5 I/O Completion Ports on Windows; 11.6 io_uring
  - Project: High Scale Chat Server
- **Chapter 12: TLS Fundamentals** (planned)
  - Lessons: 12.1 Why TLS Exists; 12.2 Confidentiality; 12.3 Integrity; 12.4 Authentication; 12.5 Certificates; 12.6 Certificate Authorities; 12.7 Chain of Trust
  - Project: Build a TLS-Enabled Server
- **Chapter 13: TLS Internals** (planned)
  - Lessons: 13.1 Client Hello; 13.2 Server Hello; 13.3 Cipher Suites; 13.4 Key Exchange; 13.5 Session Keys; 13.6 TLS 1.2 vs TLS 1.3; 13.7 Handshake Walkthrough
  - Project: Analyze a TLS Handshake
- **Chapter 14: HTTP Fundamentals** (planned)
  - Lessons: 14.1 Request Structure; 14.2 Response Structure; 14.3 Headers; 14.4 Methods; 14.5 Status Codes; 14.6 Keep-Alive; 14.7 Range Requests; 14.8 Streaming Media over HTTP
  - Project: HTTP Server
- **Chapter 15: HTTP/2** (planned)
  - Lessons: 15.1 Binary Frames; 15.2 Streams; 15.3 Multiplexing; 15.4 Header Compression; 15.5 103 Early Hints
  - Project: HTTP/2 Performance Analysis
- **Chapter 16: HTTP/3 and QUIC** (planned)
  - Lessons: 16.1 QUIC Overview; 16.2 UDP Transport; 16.3 Stream Multiplexing; 16.4 Connection Migration; 16.5 Loss Recovery
  - Project: HTTP/3 Client
- **Chapter 17: Network Debugging** (planned)
  - Lessons: 17.1 tcpdump; 17.2 Wireshark; 17.3 Packet Capture Workflows; 17.4 Connection Troubleshooting; 17.5 Port Scanning and Its Ethics
  - Project: Analyze Real Application Traffic
- **Chapter 18: WebSockets** (planned)
  - Lessons: 18.1 Why WebSockets Exist; 18.2 The Upgrade Handshake; 18.3 Frames; 18.4 Ping and Pong; 18.5 Closing Connections; 18.6 Secure WebSockets
  - Project: WebSocket Chat Gateway
- **Chapter 19: RPC with gRPC and Protocol Buffers** (planned)
  - Lessons: 19.1 Remote Procedure Calls; 19.2 Protocol Buffers; 19.3 Code Generation; 19.4 Unary Calls; 19.5 Streaming Calls; 19.6 Deadlines and Errors; 19.7 gRPC over TLS
  - Project: gRPC Contact Service
- **Final Project: File Transfer Utility** (planned)
- **Final Project: IRC Chat Server Integration Review** (planned)
- **Final Project: HTTP Server Integration Review** (planned)

</details>

<details>
<summary><b>Volume 4: Infrastructure Engineering</b> (20 chapters, planned)</summary>

Learn how enterprise infrastructure actually works.

- **Chapter 1: DNS** (planned)
  - Lessons: 1.1 Why DNS Exists; 1.2 Records; 1.3 Queries; 1.4 Recursive Resolution; 1.5 Forwarders; 1.6 Caching; 1.7 DNS Packets; 1.8 Authoritative Servers; 1.9 DNSSEC; 1.10 Encrypted DNS: DNS over TLS and DNS over HTTPS
  - Project: DNS Lookup Utility
- **Chapter 2: DNS Services** (planned)
  - Lessons: 2.1 Stub Resolver; 2.2 Recursive Resolver; 2.3 Cache Management; 2.4 Zone Files; 2.5 Forwarders
  - Project: DNS Forwarder
- **Chapter 3: DHCP** (planned)
  - Lessons: 3.0 Isolated Lab Network Setup; 3.1 Why DHCP Exists; 3.2 Discover; 3.3 Offer; 3.4 Request; 3.5 Acknowledge; 3.6 Lease Storage; 3.7 Reservations; 3.8 DHCP Relay; 3.9 DHCPv6 and SLAAC
  - Project: DHCP Server
- **Chapter 4: HTTP Infrastructure** (planned)
  - Lessons: 4.1 Reverse Proxies; 4.2 Routing; 4.3 Middleware; 4.4 Rate Limiting; 4.5 Caching; 4.6 Compression; 4.7 Forward Proxies; 4.8 Browser Security Policies: CORS and CSP
  - Project: Reverse Proxy
- **Chapter 5: Switching** (planned)
  - Lessons: 5.1 Ethernet; 5.2 MAC Addresses; 5.3 MAC Tables; 5.4 ARP; 5.5 VLANs; 5.6 Trunking; 5.7 IPv6 Neighbor Discovery
  - Project: Layer 2 Network Simulator
- **Chapter 6: Routing Fundamentals** (planned)
  - Lessons: 6.0 Packet I/O Setup; 6.1 CIDR; 6.2 Routing Tables; 6.3 Longest Prefix Match; 6.4 Static Routing; 6.5 Packet Forwarding; 6.6 MTU and Fragmentation; 6.7 IPv6 Routing; 6.8 Multiple Routing Tables (VRFs)
  - Project: Software Router
- **Chapter 7: OSPF Fundamentals** (planned)
  - Lessons: 7.1 Areas; 7.2 Neighbors; 7.3 LSAs; 7.4 SPF; 7.5 Convergence
  - Project: Multi-Router OSPF Lab
- **Chapter 8: Advanced OSPF** (planned)
  - Lessons: 8.1 Backbone Area; 8.2 Stub Areas; 8.3 Totally Stubby Areas; 8.4 NSSA; 8.5 Summarization
  - Project: Enterprise OSPF Design
- **Chapter 9: BGP Fundamentals** (planned)
  - Lessons: 9.1 Autonomous Systems; 9.2 eBGP; 9.3 iBGP; 9.4 Advertisements
  - Project: Multi-AS Network
- **Chapter 10: BGP Operations** (planned)
  - Lessons: 10.1 Path Selection; 10.2 Communities; 10.3 Route Reflectors; 10.4 Confederations; 10.5 Filtering; 10.6 Aggregation
  - Project: ISP Backbone
- **Chapter 11: NAT** (planned)
  - Lessons: 11.1 Source NAT; 11.2 Destination NAT; 11.3 PAT; 11.4 Connection Tracking
  - Project: NAT Gateway
- **Chapter 12: Firewalls** (planned)
  - Lessons: 12.1 Stateless Firewalls; 12.2 Stateful Firewalls; 12.3 Rule Evaluation; 12.4 Logging
  - Project: Firewall Platform
- **Chapter 13: Load Balancing** (planned)
  - Lessons: 13.1 Layer 4; 13.2 Layer 7; 13.3 Health Checks; 13.4 Consistent Hashing; 13.5 Least Connections; 13.6 Weighted Routing; 13.7 Session Affinity
  - Project: High Availability Platform
- **Chapter 14: Service Discovery** (planned)
  - Lessons: 14.1 Why Service Discovery Exists; 14.2 DNS SRV Records; 14.3 Health-Checked DNS Answers; 14.4 Registration and Deregistration
  - Project: DNS-Based Service Directory
- **Chapter 15: Service Networking** (planned)
  - Lessons: 15.1 API Gateways; 15.2 Sidecar Proxies; 15.3 mTLS; 15.4 Service Mesh Concepts
  - Project: Microservices Platform
- **Chapter 16: VPNs and Tunnels** (planned)
  - Lessons: 16.1 Why Tunnels Exist; 16.2 GRE; 16.3 IPsec; 16.4 WireGuard; 16.5 Site-to-Site VPNs; 16.6 Remote-Access VPNs
  - Project: Site-to-Site VPN Lab
- **Chapter 17: Modern Datacenter Networking** (planned)
  - Lessons: 17.1 VLAN Limits; 17.2 Leaf-Spine Fabrics; 17.3 Underlay Networks; 17.4 Overlay Networks; 17.5 VXLAN; 17.6 EVPN
  - Project: Multi-Tenant Network
- **Chapter 18: Kubernetes Fundamentals** (planned)
  - Lessons: 18.1 Why Kubernetes Exists; 18.2 Cluster Architecture; 18.3 Control Plane; 18.4 Worker Nodes; 18.5 A Local Cluster with kind; 18.6 Pods; 18.7 ReplicaSets and Deployments; 18.8 Services; 18.9 ConfigMaps and Secrets; 18.10 Rolling Updates; 18.11 Installing Software with Helm
  - Project: HTTP Server on Kubernetes
- **Chapter 19: Kubernetes Networking** (planned)
  - Lessons: 19.1 Container Networking; 19.2 CNI; 19.3 Cluster Networking; 19.4 Services in Depth; 19.5 Ingress and the Gateway API; 19.6 East-West Traffic; 19.7 DNS Integration; 19.8 Network Policies; 19.9 Service Mesh on Kubernetes
  - Project: Kubernetes Connectivity Lab
- **Chapter 20: Directory Services** (planned)
  - Lessons: 20.1 Why Directory Services Exist; 20.2 LDAP; 20.3 Active Directory Domains; 20.4 Domain Controllers and DNS; 20.5 Kerberos; 20.6 Group Policy; 20.7 Joining and Leaving a Domain
  - Project: Directory-Backed Login Service
- **Final Project: Infrastructure Stack** (planned)

</details>

<details>
<summary><b>Volume 5: Distributed Systems</b> (23 chapters, planned)</summary>

Learn how multiple machines cooperate to provide scalable, reliable services.

- **Chapter 1: Client/Server Design** (planned)
  - Lessons: 1.1 Controllers; 1.2 Responsibilities; 1.3 Communication Patterns; 1.4 Request/Response; 1.5 Push Models; 1.6 Pull Models; 1.7 Failure Scenarios
  - Project: Controller Prototype
- **Chapter 2: Remote Agents** (planned)
  - Lessons: 2.0 Running Several Containers with Compose; 2.1 What Is A Remote Agent; 2.2 Agent Architecture; 2.3 Long-Running Services; 2.4 Agent Registration; 2.5 Agent Identity; 2.6 Agent Configuration; 2.7 Agent Logging; 2.8 Agent Error Handling
  - Project: Remote Agent
- **Chapter 3: Command Execution** (planned)
  - Lessons: 3.1 Remote Commands; 3.2 Safe Execution; 3.3 Capturing Output; 3.4 Capturing Errors; 3.5 Timeouts; 3.6 Execution Logging; 3.7 Result Reporting
  - Project: Remote Executor
- **Chapter 4: File Deployment** (planned)
  - Lessons: 4.1 Why File Distribution Exists; 4.2 Uploading Files; 4.3 Downloading Files; 4.4 Version Tracking; 4.5 Integrity Verification and Checksums; 4.6 Code Signing; 4.7 Rollbacks
  - Project: Deployment Service
- **Chapter 5: Logging** (planned)
  - Lessons: 5.1 Why Centralized Logging Exists; 5.2 Structured Logs; 5.3 Log Collection; 5.4 Log Forwarding; 5.5 Log Storage; 5.6 Log Searching; 5.7 Log Retention
  - Project: Central Log Collector
- **Chapter 6: Metrics** (planned)
  - Lessons: 6.1 What Is A Metric; 6.2 Counters; 6.3 Gauges; 6.4 Histograms; 6.5 Aggregation; 6.6 Time Series; 6.7 Metrics Endpoints
  - Project: Metrics Endpoint
- **Chapter 7: Monitoring and Alerting** (planned)
  - Lessons: 7.1 Why Monitoring Exists; 7.2 System Health; 7.3 Resource Utilization; 7.4 Service Status; 7.5 Monitoring Architecture; 7.6 Polling; 7.7 Agent-Based Monitoring; 7.8 Alerting Rules; 7.9 Dashboards
  - Project: Monitoring Service
- **Chapter 8: Distributed Tracing** (planned)
  - Lessons: 8.1 Why Tracing Exists; 8.2 Spans and Traces; 8.3 Context Propagation; 8.4 Sampling; 8.5 OpenTelemetry; 8.6 Viewing Traces
  - Project: Traced Request Path
- **Chapter 9: Health Checks** (planned)
  - Lessons: 9.1 Why Health Checks Matter; 9.2 Liveness Checks; 9.3 Readiness Checks; 9.4 Dependency Checks; 9.5 Recovery Actions
  - Project: Health Monitoring Service
- **Chapter 10: Heartbeats** (planned)
  - Lessons: 10.1 What Is A Heartbeat; 10.2 Agent Liveness; 10.3 Missing Heartbeats; 10.4 Timeout Detection; 10.5 Failure Detection
  - Project: Heartbeat Tracker
- **Chapter 11: Cluster Communication** (planned)
  - Lessons: 11.1 Node Discovery; 11.2 Peer Communication; 11.3 Cluster Messaging; 11.4 Broadcast; 11.5 Fan-Out; 11.6 Cluster Topologies; 11.7 Gossip Protocols
  - Project: Cluster Messaging System
- **Chapter 12: Message Brokers** (planned)
  - Lessons: 12.1 Message Broker Review; 12.2 Exchanges and Routing; 12.3 Acknowledgements and Redelivery; 12.4 Quorum Queues; 12.5 Dead-Letter Queues; 12.6 Delivery Guarantees; 12.7 Idempotent Consumers; 12.8 The Outbox Pattern; 12.9 Sagas
  - Project: Command Queue
- **Chapter 13: Service Discovery** (planned)
  - Lessons: 13.1 Service Discovery Review; 13.2 Registration; 13.3 Deregistration; 13.4 Health Awareness; 13.5 Service Lookup; 13.6 Load Awareness; 13.7 Registry Consistency
  - Project: Service Registry
- **Chapter 14: Distributed Coordination** (planned)
  - Lessons: 14.1 Why Coordination Exists; 14.2 Shared State Problems; 14.3 Configuration Distribution; 14.4 Leader Responsibilities
  - Project: Cluster Coordinator
- **Chapter 15: Leader Election** (planned)
  - Lessons: 15.1 Why Leaders Exist; 15.2 Single Leader Models; 15.3 Election Triggers; 15.4 Failover; 15.5 Leader Replacement
  - Project: Leader Election Service
- **Chapter 16: Time and Clocks** (planned)
  - Lessons: 16.1 Physical Clocks; 16.2 Clock Synchronization with NTP; 16.3 Clock Skew; 16.4 Lamport Clocks; 16.5 Vector Clocks; 16.6 Hybrid Logical Clocks
  - Project: Event Ordering Lab
- **Chapter 17: Replication** (planned)
  - Lessons: 17.1 Why Replication Exists; 17.2 Primary/Replica; 17.3 Active/Passive; 17.4 Active/Active; 17.5 Synchronous Replication; 17.6 Asynchronous Replication; 17.7 Replication Failure Scenarios
  - Project: Replicated Database
- **Chapter 18: Partitioning** (planned)
  - Lessons: 18.1 Why Partitioning Exists; 18.2 Key-Range Partitioning; 18.3 Hash Partitioning; 18.4 Consistent Hashing Review; 18.5 Rebalancing; 18.6 Request Routing
  - Project: Partitioned Store
- **Chapter 19: Consistency** (planned)
  - Lessons: 19.1 Strong Consistency; 19.2 Eventual Consistency; 19.3 Consistency Tradeoffs; 19.4 Read Repair; 19.5 Conflict Resolution; 19.6 Stale Reads; 19.7 Consistency Models In Real Systems
  - Project: Tunable Consistency Lab
- **Chapter 20: Distributed Caching** (planned)
  - Lessons: 20.1 Why Caching Exists; 20.2 Cache-Aside; 20.3 Write-Through and Write-Behind; 20.4 Expiration and Eviction; 20.5 Cache Invalidation; 20.6 Redis; 20.7 Shared Session Stores
  - Project: Cached Contact Service
- **Chapter 21: Consensus Fundamentals** (planned)
  - Lessons: 21.1 Why Consensus Exists; 21.2 Split Brain; 21.3 Quorum; 21.4 Majority Voting; 21.5 Distributed Agreement; 21.6 Failure Scenarios
  - Project: Consensus Visualizer
- **Chapter 22: Raft** (planned)
  - Lessons: 22.1 Raft Overview; 22.2 Terms; 22.3 Elections; 22.4 Heartbeats; 22.5 Log Replication; 22.6 Commit Process; 22.7 Failure Recovery; 22.8 Coordination Services
  - Project: Mini-Raft Cluster
- **Chapter 23: Event Streaming** (planned)
  - Lessons: 23.1 Logs as Data; 23.2 Topics and Partitions; 23.3 Producers; 23.4 Consumer Groups and Offsets; 23.5 Replication and KRaft; 23.6 Ordering; 23.7 Retention and Compaction; 23.8 Schemas
  - Project: Event Pipeline
- **Final Project: Remote Administration Framework** (planned)
- **Final Project: Monitoring Platform** (planned)
- **Final Project: Distributed Key-Value Store** (planned)

</details>

<details>
<summary><b>Volume 6: Cloud Engineering</b> (16 chapters, planned)</summary>

Learn how modern cloud platforms are built and operated by mapping cloud services to infrastructure, networking, Kubernetes, and distributed systems concepts learned in previous volumes.

- **Chapter 1: Cloud Fundamentals** (planned)
  - Lessons: 1.0 Cloud Account Setup and Cost Guardrails; 1.1 What Is Cloud Computing; 1.2 Why Cloud Exists; 1.3 Regions; 1.4 Availability Zones; 1.5 Fault Domains; 1.6 High Availability; 1.7 Scalability; 1.8 Elasticity; 1.9 Shared Responsibility Model; 1.10 IaaS; 1.11 PaaS; 1.12 SaaS; 1.13 Public Cloud; 1.14 Private Cloud; 1.15 Hybrid Cloud
  - Project: Cloud Footprint Map
- **Chapter 2: Virtual Networking** (planned)
  - Lessons: 2.1 Virtual Networks; 2.2 CIDR Review; 2.3 Public Subnets; 2.4 Private Subnets; 2.5 Route Tables; 2.6 Internet Gateways; 2.7 NAT Gateways; 2.8 Security Groups; 2.9 Network ACLs; 2.10 VPC Peering; 2.11 Transit Architectures; 2.12 Private Connectivity; 2.13 Hybrid Connectivity; 2.14 DNS Integration; 2.15 Infrastructure as Code Preview
  - Project: Multi-Tier Enterprise Network
- **Chapter 3: Compute** (planned)
  - Lessons: 3.1 Virtual Machines; 3.2 VM Images; 3.3 VM Lifecycle; 3.4 VM Scaling; 3.5 Auto Scaling; 3.6 Containers Review; 3.7 Container Scheduling; 3.8 Managed Kubernetes; 3.9 Serverless; 3.10 Event-Driven Compute; 3.11 Hybrid Compute Architectures
  - Project: Deploy The Same Application Four Ways
- **Chapter 4: Storage** (planned)
  - Lessons: 4.1 Object Storage; 4.2 Block Storage; 4.3 File Storage; 4.4 Storage Selection; 4.5 Durability; 4.6 Availability; 4.7 Replication; 4.8 Encryption At Rest; 4.9 Encryption In Transit; 4.10 Lifecycle Policies; 4.11 Backup Fundamentals; 4.12 Disaster Recovery
  - Project: Resilient Backup Platform
- **Chapter 5: Cloud Databases** (planned)
  - Lessons: 5.1 Managed SQL; 5.2 Managed PostgreSQL; 5.3 Managed MySQL; 5.4 Read Replicas; 5.5 Multi-AZ Databases; 5.6 Failover; 5.7 Backups; 5.8 Recovery; 5.9 NoSQL Services; 5.10 Distributed Databases; 5.11 Database Scaling; 5.12 Database Monitoring
  - Project: Highly Available Contact Manager
- **Chapter 6: Cloud Load Balancing** (planned)
  - Lessons: 6.1 Layer 4 Review; 6.2 Layer 7 Review; 6.3 Health Checks; 6.4 Session Affinity; 6.5 SSL/TLS Termination; 6.6 Traffic Distribution; 6.7 Blue-Green Routing; 6.8 Canary Routing; 6.9 Geographic Routing; 6.10 Content Delivery Networks
  - Project: Highly Available Web Platform
- **Chapter 7: Kubernetes Workloads and Storage** (planned)
  - Lessons: 7.1 Kubernetes Review; 7.2 Managed Control Planes; 7.3 Node Pools; 7.4 ConfigMaps in Depth; 7.5 Secrets and Cloud Secret Stores; 7.6 StatefulSets; 7.7 Persistent Volumes; 7.8 Storage Classes; 7.9 Resource Limits; 7.10 Horizontal Scaling; 7.11 Cluster Autoscaling; 7.12 Helm Review
  - Project: Full Kubernetes Contact Platform
- **Chapter 8: Kubernetes Operations** (planned)
  - Lessons: 8.1 Cluster Upgrades; 8.2 Node Maintenance; 8.3 Pod Troubleshooting; 8.4 Networking Troubleshooting; 8.5 Storage Troubleshooting; 8.6 Monitoring Kubernetes; 8.7 Logging Kubernetes; 8.8 Backup And Recovery; 8.9 Kubernetes Security Fundamentals
  - Project: Operate A Production Kubernetes Cluster
- **Chapter 9: AWS in Depth** (planned)
  - Lessons: 9.1 AWS Organizations and Accounts; 9.2 IAM Policies in Depth; 9.3 Route 53 Routing Policies; 9.4 VPC Endpoints and PrivateLink; 9.5 Transit Gateway; 9.6 EC2 Instance Families; 9.7 EC2 Auto Scaling Policies; 9.8 Lambda in Depth; 9.9 S3 Storage Classes and Bucket Policies; 9.10 EBS Volume Types and Snapshots; 9.11 EFS; 9.12 RDS and Aurora; 9.13 DynamoDB; 9.14 ALB and NLB Features; 9.15 EKS in Depth; 9.16 Amazon SQS; 9.17 Amazon SNS and EventBridge; 9.18 CloudWatch; 9.19 CloudFormation
  - Project: AWS Production Environment
- **Chapter 10: Azure in Depth** (planned)
  - Lessons: 10.1 Tenants, Subscriptions, and Management Groups; 10.2 Microsoft Entra ID and Azure RBAC; 10.3 Resource Groups and Azure Resource Manager; 10.4 Hub-and-Spoke Networks; 10.5 Azure Firewall; 10.6 Private Endpoints; 10.7 VM Scale Sets in Depth; 10.8 Azure Functions in Depth; 10.9 Storage Account Tiers and Redundancy; 10.10 Azure SQL and Azure Database for PostgreSQL; 10.11 Cosmos DB; 10.12 Application Gateway and Front Door; 10.13 AKS in Depth; 10.14 Azure Service Bus; 10.15 Event Hubs and Event Grid; 10.16 Azure Monitor; 10.17 Bicep
  - Project: Azure Production Environment
- **Chapter 11: Google Cloud in Depth** (planned)
  - Lessons: 11.1 Organizations, Folders, and Projects; 11.2 Cloud IAM and Service Accounts; 11.3 Global VPC Networks and Shared VPC; 11.4 Hierarchical Firewall Policies; 11.5 Cloud DNS Routing Policies; 11.6 Managed Instance Groups in Depth; 11.7 Cloud Run and Cloud Run Functions; 11.8 Cloud Storage Classes and Policies; 11.9 Cloud SQL and AlloyDB; 11.10 Spanner; 11.11 Global Load Balancing; 11.12 GKE in Depth; 11.13 Pub/Sub; 11.14 Cloud Monitoring and Cloud Logging; 11.15 Private Service Connect
  - Project: Google Cloud Production Environment
- **Chapter 12: Cloud Translation Tables** (planned)
  - Lessons: 12.1 DNS Service Mapping; 12.2 Networking Service Mapping; 12.3 Compute Service Mapping; 12.4 Storage Service Mapping; 12.5 Database Service Mapping; 12.6 Kubernetes Service Mapping; 12.7 Security Service Mapping; 12.8 Observability Service Mapping; 12.9 Messaging Service Mapping
  - Project: Cloud Architecture Translation Guide
- **Chapter 13: Cloud Cost Engineering** (planned)
  - Lessons: 13.1 Why Cloud Costs Explode; 13.2 Cost Visibility; 13.3 Cost Allocation; 13.4 Rightsizing; 13.5 Reserved Capacity; 13.6 Spot Instances; 13.7 Storage Cost Optimization; 13.8 Network Cost Optimization; 13.9 FinOps Fundamentals
  - Project: Cloud Cost Reduction Initiative
- **Chapter 14: Cloud Security** (planned)
  - Lessons: 14.1 Identity Fundamentals; 14.2 IAM Concepts; 14.3 Roles; 14.4 Least Privilege; 14.5 Secrets Management; 14.6 Key Management; 14.7 Encryption; 14.8 Auditing; 14.9 Compliance Concepts; 14.10 Network Security; 14.11 Workload Security; 14.12 OAuth 2.0 and OpenID Connect
  - Project: Secure Cloud Platform
- **Chapter 15: Observability In The Cloud** (planned)
  - Lessons: 15.1 Metrics Review; 15.2 Log Aggregation Review; 15.3 Distributed Tracing Review; 15.4 Dashboards; 15.5 Alerting; 15.6 Capacity Planning; 15.7 Incident Investigation; 15.8 Cloud-Native Monitoring Services; 15.9 SLIs, SLOs, and Error Budgets
  - Project: Cloud Monitoring Platform
- **Chapter 16: Multi-Cloud Architecture** (planned)
  - Lessons: 16.1 Why Multi-Cloud Exists; 16.2 Network Design; 16.3 Identity Integration; 16.4 Cross-Cloud Routing; 16.5 Storage Replication; 16.6 Disaster Recovery; 16.7 Active/Passive Deployments; 16.8 Active/Active Deployments; 16.9 Operational Tradeoffs
  - Project: Multi-Cloud Platform
- **Final Project: Highly Available Contact Platform** (planned)
- **Final Project: Cloud-Native Contact Platform** (planned)
- **Final Project: Multi-Cloud Platform** (planned)

</details>

<details>
<summary><b>Volume 7: DevOps Engineering</b> (13 chapters, planned)</summary>

Learn the real-world tools used to build, deploy, secure, monitor, and operate software platforms in production.

- **Chapter 1: CI/CD Fundamentals** (planned)
  - Lessons: 1.1 What Is CI/CD; 1.2 Pipeline Fundamentals; 1.3 Automated Builds; 1.4 Automated Testing; 1.5 Artifact Creation; 1.6 Artifact Storage; 1.7 Automated Deployments; 1.8 Promotion Between Environments; 1.9 Rollbacks; 1.10 Database Migrations
  - Project: Build First Pipeline
- **Chapter 2: GitHub Actions** (planned)
  - Lessons: 2.1 Enabling and Using GitHub Actions; 2.2 Workflow Files; 2.3 Jobs; 2.4 Steps; 2.5 Secrets; 2.6 Variables; 2.7 Matrix Builds; 2.8 Artifacts; 2.9 Releases; 2.10 Deployments; 2.11 Self-Hosted Runners; 2.12 Troubleshooting
  - Project: Application Pipeline
- **Chapter 3: Azure DevOps** (planned)
  - Lessons: 3.1 Azure DevOps Overview; 3.2 Translating a Workflow to Azure Pipelines; 3.3 Agents; 3.4 Variable Groups and Service Connections; 3.5 Environments and Approvals; 3.6 Troubleshooting
  - Project: Enterprise Pipeline
- **Chapter 4: GitLab CI** (planned)
  - Lessons: 4.1 GitLab CI Overview; 4.2 Translating a Workflow to GitLab CI; 4.3 Runners; 4.4 Variables and Environments; 4.5 Troubleshooting
  - Project: GitLab Application Pipeline
- **Chapter 5: Jenkins** (planned)
  - Lessons: 5.1 Jenkins Overview; 5.2 Translating a Workflow to a Jenkinsfile; 5.3 Agents; 5.4 Credentials; 5.5 Plugins and Their Risks; 5.6 Troubleshooting
  - Project: Jenkins Pipeline
- **Chapter 6: Container Images and Registries** (planned)
  - Lessons: 6.1 Containers Review; 6.2 Dockerfile Practices; 6.3 Multi-Stage Builds; 6.4 Base Images and Image Size; 6.5 Registries; 6.6 Tags and Digests; 6.7 Compose in Depth; 6.8 Image Scanning; 6.9 Building Images in a Pipeline
  - Project: Container Release Pipeline
- **Chapter 7: Infrastructure as Code** (planned)
  - Lessons: 7.1 What Is Infrastructure as Code; 7.2 Providers; 7.3 Resources and Data Sources; 7.4 Plans and Applies; 7.5 State; 7.6 Remote State and Locking; 7.7 Modules; 7.8 Variables and Outputs; 7.9 Drift; 7.10 Terraform in a Pipeline
  - Project: Infrastructure Pipeline
- **Chapter 8: Configuration Management** (planned)
  - Lessons: 8.1 Why Configuration Management Exists; 8.2 Ansible Inventory; 8.3 Playbooks; 8.4 Modules and Idempotency; 8.5 Roles; 8.6 Variables and Ansible Vault; 8.7 Managing Windows Hosts; 8.8 Ansible in a Pipeline
  - Project: Fleet Configuration
- **Chapter 9: Kubernetes Packaging** (planned)
  - Lessons: 9.1 Helm Review; 9.2 Writing a Chart; 9.3 Templates and Values; 9.4 Releases, Upgrades, and Rollbacks; 9.5 Chart Repositories; 9.6 Kustomize
  - Project: Contact Platform Chart
- **Chapter 10: GitOps** (planned)
  - Lessons: 10.1 What Is GitOps; 10.2 Argo CD; 10.3 Applications; 10.4 Sync and Drift; 10.5 Environments; 10.6 Rollbacks; 10.7 Secrets in GitOps
  - Project: GitOps Delivery
- **Chapter 11: Progressive Delivery** (planned)
  - Lessons: 11.1 Rolling Deployments; 11.2 Blue-Green Deployments; 11.3 Canary Deployments; 11.4 Argo Rollouts; 11.5 Automated Analysis; 11.6 Feature Flags
  - Project: Canary Release
- **Chapter 12: Software Supply Chain Security** (planned)
  - Lessons: 12.1 Supply Chain Threats; 12.2 Dependency Scanning; 12.3 SBOMs; 12.4 Signing with Sigstore; 12.5 Build Provenance; 12.6 OpenID Connect from Pipelines to Clouds; 12.7 Hardening Pipelines
  - Project: Signed Release
- **Chapter 13: Platform Engineering** (planned)
  - Lessons: 13.1 What Is A Platform Team; 13.2 Internal Developer Platforms; 13.3 Self-Service Infrastructure; 13.4 Golden Paths; 13.5 Standardization; 13.6 Platform APIs; 13.7 Platform Governance; 13.8 Developer Experience
  - Project: Internal Developer Platform
- **Final Project: Automated Delivery Platform** (planned)

</details>

<details>
<summary><b>Volume 8: Capstones</b> (6 chapters, planned)</summary>

Combine everything learned throughout SPA into complete systems and platforms.

- **Chapter 1: IRC Chat Server** (planned)
  - Lessons: 1.1 IRC Protocol Review; 1.2 Client Connections; 1.3 Channels; 1.4 User Registration; 1.5 Commands; 1.6 Authentication; 1.7 Message Routing; 1.8 Multi-User Support; 1.9 Logging; 1.10 Monitoring
  - Project: Production IRC Server
- **Chapter 2: HTTP Server** (planned)
  - Lessons: 2.1 HTTP Request Parsing; 2.2 HTTP Response Generation; 2.3 Routing; 2.4 Static Files; 2.5 Error Responses; 2.6 Middleware; 2.7 Logging; 2.8 Metrics; 2.9 Security Hardening: CSRF, File Uploads, and Rate Limits
  - Project: Production HTTP Server
- **Chapter 3: DNS Forwarder** (planned)
  - Lessons: 3.1 DNS Forwarder Review; 3.2 Upstream Selection and Failover; 3.3 Cache Tuning; 3.4 Cache Invalidation; 3.5 Failure Handling; 3.6 Forwarder Metrics
  - Project: DNS Forwarder
- **Chapter 4: DHCP Server** (planned)
  - Lessons: 4.1 Lease Allocation; 4.2 Discover, Offer, Request, and Acknowledge Review; 4.3 Lease Persistence Across Restarts; 4.4 Reservations at Scale; 4.5 DHCP Relay for Multiple Subnets; 4.6 Lease Logging and Auditing
  - Project: DHCP Server
- **Chapter 5: Software Router** (planned)
  - Lessons: 5.1 Software Router Review; 5.2 Forwarding Performance; 5.3 Interface Management; 5.4 Route Updates; 5.5 Multiple Routing Tables; 5.6 NAT Integration
  - Project: Software Router
- **Chapter 6: Remote Administration Framework** (planned)
  - Lessons: 6.1 Enrolling Many Agents; 6.2 Command Execution at Scale; 6.3 Staged File Deployment; 6.4 Fleet Monitoring; 6.5 Audit Logging; 6.6 Discovering Agents
  - Project: Remote Administration Framework

</details>
<!-- curriculum:end -->

## Type the code, never copy it

There is no code folder here, on purpose. Every program is printed in full in
its lesson. Type it yourself, line by line. Typing is how your hands and eyes
learn the syntax, and the mistakes you make and fix while typing teach as much
as the lesson does. Each lesson shows the exact output to expect, so you can
check your work.

## Tools you need

Chapter 1 walks you through installing and checking each one:

- **C and C++:** GCC (`gcc` and `g++`), from MSYS2 UCRT64 on Windows
- **C#:** the .NET SDK
- **Go:** the Go toolchain
- **Python:** Python 3
- **TypeScript:** Node.js and the TypeScript compiler (`tsc`)
- **Git**, for getting updates and, later, for your own projects

Lesson 4.0 adds MySQL Server with the `mysql` command-line client, and each
language's MySQL connector, installed inside the lesson project. On Windows the
C++ connector also needs the Visual Studio Build Tools (Lesson 4.0 explains why).

The EXTENDED lessons use NASM (with WSL Ubuntu for Linux Assembly), Rust,
Erlang/OTP, and the Solidity compiler with Foundry. They are optional.

## Windows first

Every lesson's Windows commands have been run and checked. Linux and macOS
command blocks are printed in the lessons too, but they have not been verified
yet. If one does not work for you, the Windows steps show what it is meant to do.

## Your own secrets

Nothing secret ships in this repository. When a lesson needs a database
password, a certificate or an API key, it shows you how to create your own and
keep it out of your source code (for example in an environment variable such as
`SPA_DB_PASSWORD`). Never commit your secrets to Git.

## License

The lessons are licensed under CC BY-NC-SA 4.0 (see `LICENSE`). The code
printed in the lessons is also available under the MIT License (see
`LICENSE-CODE`), so you may use what you type in your own work.

Copyright (c) 2026 Scott Jarboe.
