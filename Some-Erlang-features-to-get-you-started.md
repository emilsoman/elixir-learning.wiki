## Some Erlang Basics

* Functional language
* Dynamically typed
* Garbage collected
* Compiled and bytecode runs on the Erlang VM
* Can also be interpreted.

It was originally written at Ericsson 30 years ago to build apps for telecom domain. The focus was to build apps that would run with 100% uptime.

What makes Erlang special are two main ideas:
1. Concurrency
2. Fault tolerance

### Concurrency

While in most programming languages, you'd write threads to achieve concurrency, Erlang supports concurrency as a
language level feature. In Erlang, everything runs inside Erlang VM level processes (not to be confused with OS level processes). Data is never shared between processes. Instead communication happens via message passing. You can think of processes as "actors" that will do some job and talk to each other by sending messages. So if you want to perform 2 tasks concurrently, you would spawn 2 processes and use messages to make use of return values.
The Erlang VM has a scheduler built into it which automatically schedules these processes on the available CPU resources. This makes most of the pain in writing concurrent code go away. Also, Erlang processes are extremely lightweight - I spawned around 20 million idle processes on my macbook air and it only became a little sluggish.
We'll learn more about processes and how to use them going forward.

### Fault tolerance

Erlang makes it easy to watch for exit signals from processes and restart them if required without manual intervention. Watch [this old school demo](https://youtu.be/xrIjfIjssLE?t=5m27s) by the creators of Erlang where they show how an error while making a call is isolated and automatically restarted. This ability to isolate errors and restart processes makes it easy to run long running apps without much trouble.

Another killer feature of Erlang is its OTP library, aka The Open Telecom Platform which is a set of patterns which we can use to build servers, clients etc by implementing some behaviours without having to write everything from scratch. The name OTP is a not valid these days because it's used in all sorts of domains to build applications of all kinds.

Elixir is just a syntax that gets compiled to Erlang bytecode and runs on the same Erlang VM. Knowing these basics about Erlang will help us reason about Elixir code and help us understand a lot of things that otherwise may look like magic.