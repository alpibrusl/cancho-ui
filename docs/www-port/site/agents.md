# cancho

> See what a program can touch before you run it. cancho is a systems programming language whose compiler says what code may do, and the tools built with it, for software written by AI agents and checked by machines.

Status, 2026-12-13: cancho 0.1.2, pre-1.0. The compiler is written in cancho, builds from a committed seed with clang alone and reproduces itself byte for byte. It writes programs for Linux (x86-64, aarch64) and macOS (Apple silicon). With `--backend native` it writes the machine code itself, and on Linux needs no clang, no LLVM and no linker; LLVM, through clang, is the default and makes the faster programs today. Both are supported, and we are working on the speed of native programs. cancho-os, an operating system written in cancho with no Linux and no C under it, runs on a Raspberry Pi 4 and a Raspberry Pi 5.

## The idea

- Built for agents, not adapted from humans: you should not have to read what an agent wrote to trust it. The compiler verifies it, says what it may do, and answers in data. Comprehension is one basis for trust; verification is another. The case: https://alpibru.com/manifesto
- A value is consumed exactly once. A `res` value must be consumed on every path; there are no destructors, no garbage collector, no exceptions.
- Reaching the outside world (console, file, network, foreign code) requires holding a capability for it. `split(world)` is the only source of authority, and every piece must be handed on or `release`d.
- Effect rows are exact: performing an effect you did not declare, or declaring one you do not perform, is refused.
- Every refusal has a stable rule tag (for example `linear-value-unconsumed`, `effect-not-declared`). Match on the tag, not the prose.
- Dependencies pin to content hashes. There is no version string.

## What is new

- **cancho-os runs on a Raspberry Pi 4 and a Raspberry Pi 5.** The same kernel image boots both, with Ethernet, Wi-Fi, SSH, the SD card and a monitor, and no Linux or C under it. On the Pi 4 a model that obeys a hostile note is refused everything it was not lent, and one agent can approve a tool another one brings. ([where it stands](https://github.com/alpibrusl/cancho-os#readme), [the hostile note](https://github.com/alpibrusl/cancho-os/blob/main/docs/demo-injection.md), [lending](https://github.com/alpibrusl/cancho-os/blob/main/docs/lending.md))
- **The compiler writes the whole program itself.** With `--backend native` on Linux, x86-64 and aarch64, one file is the whole toolchain: no clang, no LLVM, no linker. The compiler builds itself with it, and cancho-os its kernel. It is quick, too: building the whole compiler takes 8 seconds with it and 22 with clang, on an Apple M4 Max. ([native backend](https://github.com/alpibrusl/cancho/blob/main/docs/native-backend.md), [the times](https://github.com/alpibrusl/cancho/blob/main/docs/native-gap.md), [the CI run](https://github.com/alpibrusl/cancho/actions/runs/49019288178))
- **cancho-db: a database you can let agents write to.** It speaks PostgreSQL’s protocol with its own storage and SQL engine. An agent logs in with a capability token, works on a branch, and every commit is signed and chained; three independent verifiers can check the log. ([cancho-db](https://github.com/alpibrusl/cancho-db#readme), [watch it](https://alpibrusl.github.io/cancho-db/#story))
- **cancho-gpu: a 27B model, fine-tuning and pictures on a Mac.** Its kernels run Qwen3.8-27B at 43.6 tokens a second with the model’s own draft head, beside Ollama’s 45.5 in the same run, fine-tune models with LoRA to the gradients of torch, and edit a photograph end to end in 92 seconds. ([benchmark](https://github.com/alpibrusl/cancho-gpu/blob/main/docs/benchmark.md), [images and video](https://github.com/alpibrusl/cancho-gpu/blob/main/docs/diffusion.md))

## What is next

- **The compiler’s own backend, everywhere.** On Linux it already goes from a cancho program to a file that runs with no clang, no LLVM and no system linker. The goal is the same on every platform the compiler supports. Both backends are supported, and we are working on making native programs faster. ([the design and its status](https://github.com/alpibrusl/cancho/blob/main/docs/native-backend.md), [cancho#840](https://github.com/alpibrusl/cancho/issues/840))
- **cancho-os: more machines, and the cloud.** The same kernel on x86-64 PCs and on cloud servers, and robots that learn through the safety core. ([cancho-os roadmap](https://github.com/alpibrusl/cancho-os/blob/main/docs/ROADMAP.md), [x86-64](https://github.com/alpibrusl/cancho-os/blob/main/docs/x86.md))
- **cancho-db: taking over a PostgreSQL database.** A shadow run follows a live PostgreSQL beside it and compares the answers, so that a real application can move across with evidence. ([cancho-db](https://github.com/alpibrusl/cancho-db#readme))
- **The language, towards 1.0.** One measured slice at a time; the roadmap is the index of what landed and what is next. ([cancho roadmap](https://alpibrusl.github.io/cancho/ROADMAP.html))

## Commands

```sh
cancho check <file.cho>... [--std] [--output json]   # refuse, or say nothing
cancho build <file.cho>... [-o <output>] [--std]     # native binary
cancho run   <file.cho>... [--std]                   # build, run, exit with the program's status
cancho test  <file.cho>... [--std]                   # run every `fn test_*`; exit 4 if one failed
cancho authority <file.cho> [--std] [--output json]  # what the program may do, and what it never touches
cancho introspect                                    # the command tree, as data
cancho skill                                         # a SKILL.md, as data
```

Start here to write cancho: https://github.com/alpibrusl/cancho/blob/main/AGENTS.md
Docs: https://alpibrusl.github.io/cancho/

## Where to start

### Build software with agents

Start with the language and the agent workflow: describe a task, let an agent build it, read the checks.

- [cancho](https://github.com/alpibrusl/cancho) `built`: Refuses a leaked resource by a named rule, says what a program may do, and builds a native binary. Page: https://alpibrusl.github.io/cancho/ Next: Run the compiler: https://cancho.dev/#try
- [cancho-code](https://github.com/alpibrusl/cancho-code) `built`: Turns a brief into small units and builds each one until the compiler and its examples agree; 38 of 39 units on 13 small libraries in its own evaluation. Page: https://alpibrusl.github.io/cancho-code/ Next: Paste its agent prompt into your coding agent: https://github.com/alpibrusl/cancho-code/blob/main/docs/agent-prompt.md
- [cancho-tools](https://github.com/alpibrusl/cancho-tools) `early`: A stale write is refused with a rule tag and the hash to retry: two agents, one file (a transcript in its README). Page: https://alpibrusl.github.io/cancho-tools/ Next: Read the two-agents demo: https://github.com/alpibrusl/cancho-tools#one-complete-flow-two-agents-one-file

### Build software infrastructure

Services and tools written in cancho, each with an authority report the compiler derives.

- [cancho-db](https://github.com/alpibrusl/cancho-db) `built`: Gives each agent a token and a branch of your data, refuses what the token does not allow, and signs every commit. psql connects to it. Page: https://alpibrusl.github.io/cancho-db/ Next: Watch agents run a shop on it: https://alpibrusl.github.io/cancho-db/#story
- [cancho-hooks](https://github.com/alpibrusl/cancho-hooks) `alpha`: An event is on disk before the 202 answer, then signed (Standard Webhooks), retried and replayable. Page: https://alpibrusl.github.io/cancho-hooks/ Next: Read its landing page: https://alpibrusl.github.io/cancho-hooks/
- [cancho-cache](https://github.com/alpibrusl/cancho-cache) `alpha`: Answers 86 of Redis 7.0’s commands over RESP2 and RESP3, byte for byte as Redis does in its tests. Page: https://alpibrusl.github.io/cancho-cache/ Next: Try it from redis-cli: https://github.com/alpibrusl/cancho-cache#readme
- [cancho-table](https://github.com/alpibrusl/cancho-table) `early`: A wrong column name is refused with a rule tag and the corrected command as a repair. Page: https://alpibrusl.github.io/cancho-table/ Next: Read its landing page: https://alpibrusl.github.io/cancho-table/

### Explore new computing boundaries

Hardware, GPUs, robotics and an operating system.

- [cancho-os](https://github.com/alpibrusl/cancho-os) `built`: Runs on a Raspberry Pi 4 and 5 with no Linux and no C. An agent reaches only what it was lent, and every change keeps the old version and a line in the record. Page: https://alpibrusl.github.io/cancho-os/ Next: Read where it stands: https://github.com/alpibrusl/cancho-os#readme
- [cancho-hdl](https://github.com/alpibrusl/cancho-hdl) `built`: A .chw contract is checked (a field overlap is refused as `field-overlap`), and a C header, device tree, SystemVerilog and CMSIS-SVD are generated from it. Page: https://alpibrusl.github.io/cancho-hdl/ Next: See its refusal examples: https://github.com/alpibrusl/cancho-hdl#readme
- [cancho-gpu](https://github.com/alpibrusl/cancho-gpu) `built`: Compiles typed kernels to Metal and CUDA C; on a Mac they run a 27B language model, fine-tune smaller ones, and edit pictures. Page: https://alpibrusl.github.io/cancho-gpu/ Next: Read its landing page: https://alpibrusl.github.io/cancho-gpu/
- [cancho-robot](https://github.com/alpibrusl/cancho-robot) `built`: Reads a real two-armed robot and judges every motion with a safety core; cancho-os moves an arm through it. Page: https://alpibrusl.github.io/cancho-robot/ Next: Read its landing page: https://alpibrusl.github.io/cancho-robot/

## What is verified

A passing check shows that the checks listed here passed. It does not show a program is correct or secure in every respect, and tests exercise the behaviour they cover, not all behaviour. None of this is a certification, and no independent audit is claimed.

### Verified by the compiler

- A value is consumed exactly once. A resource left unconsumed is refused as `linear-value-unconsumed` (28 refusal fixtures). ([rule fixtures](https://github.com/alpibrusl/cancho/blob/main/docs/agent-errors.md))
- Effect rows are exact. Performing an effect the signature does not declare is refused as `effect-not-declared` (43 fixtures); declaring one that is not performed is refused too. ([rule fixtures](https://github.com/alpibrusl/cancho/blob/main/docs/agent-errors.md), [authority](https://github.com/alpibrusl/cancho/blob/main/docs/authority.md))
- Authority is derived, not declared: `cancho authority` lists what a program can reach, and says “unbounded” when foreign code is reachable. ([authority](https://github.com/alpibrusl/cancho/blob/main/docs/authority.md), [foreign code](https://github.com/alpibrusl/cancho/blob/main/docs/foreign-authority.md))
- Every refusal carries a stable rule tag, and `--output json` gives it as data. ([the contract](https://github.com/alpibrusl/cancho/blob/main/docs/agent-errors.md))
- Each declaration has a content hash (`cancho ids`); dependencies pin to hashes. ([canonical AST (status: proposed)](https://github.com/alpibrusl/cancho/blob/main/docs/canonical-ast.md))

### Exercised by tests

- 448 refusal fixtures, each naming the rule it must be refused with, and 134 accepting programs. ([tests/reject](https://github.com/alpibrusl/cancho/tree/main/tests/reject), [tests/accept](https://github.com/alpibrusl/cancho/tree/main/tests/accept))
- The fixtures are real programs, built and run; the gate (format, file budget, links, the seed, the fixtures, the compiler’s tests) is written in cancho and shell, and runs on Linux and macOS. ([the gate](https://github.com/alpibrusl/cancho/blob/main/docs/gate.md), [CONTRIBUTING](https://github.com/alpibrusl/cancho/blob/main/CONTRIBUTING.md))
- Every checked code block in AGENTS.md is a fixture; changing a rule name to a wrong one turns the suite red (checked by doing it). ([AGENTS.md](https://github.com/alpibrusl/cancho/blob/main/AGENTS.md))
- A mutation fuzzer feeds token-level edits of every program to the compiler, requiring a stable print-and-parse, a rule tag on every refusal (none of them `internal`), and that what the checker accepts the backend compiles. ([fuzzer](https://github.com/alpibrusl/cancho/blob/main/tests/commands/fuzz.sh), [design](https://github.com/alpibrusl/cancho/blob/main/docs/fuzzing.md))
- Tests are checked by breaking what they cover and watching them fail. ([CONTRIBUTING](https://github.com/alpibrusl/cancho/blob/main/CONTRIBUTING.md), [differential testing](https://github.com/alpibrusl/cancho/blob/main/docs/differential.md))
- The gate builds the compiler from the committed seed and requires it to reproduce itself byte for byte. On Linux, x86-64 and aarch64, the compiler also builds itself with its own backend, on a machine with every linker and C compiler taken off it. ([the CI run](https://github.com/alpibrusl/cancho/actions/runs/49019288178), [what the gate leaves out](https://github.com/alpibrusl/cancho/blob/main/tests/run.known))

### Before you rely on it

- cancho is pre-1.0: the language is still growing, and a dependency is a hash, so what you pinned does not change under you. ([README](https://github.com/alpibrusl/cancho#readme))
- The TLS and SSH stacks are written in cancho and have not had an independent review. Use them on a network you trust. ([cancho-fetch](https://github.com/alpibrusl/cancho-fetch#readme), [cancho-ssh](https://github.com/alpibrusl/cancho-ssh#readme))
- The authority report says what a program can reach, not whether what it does there is right. When foreign code is reachable it says “unbounded”. ([authority](https://github.com/alpibrusl/cancho/blob/main/docs/authority.md))

Counted at cancho 1f8eb189, 2026-12-12. Each line links its evidence; a claim found false is corrected here, in place.

## Ecosystem

Stages: `working` = Does what its README claims.; `alpha` = Runs, may change, not for production.; `early` = Built and tested, with named gaps.; `built` = Code exists and is documented; its README does not name a stage.

### Language and compiler

- [cancho](https://github.com/alpibrusl/cancho) `built`: The language and its compiler, written in cancho. One 1.2 MB file that builds native programs and says what each one can reach. Release 0.1.2. Authority: `cancho authority` derives it from the program. Pre-1.0. Page: https://alpibrusl.github.io/cancho/
- [cancho-ui](https://github.com/alpibrusl/cancho-ui) `built`: A UI language whose compiler knows what each component is allowed to do. Builds JavaScript and DOM. Authority: a component declares `requires Clock;`; a missing or unused declaration is refused (capability-missing, capability-unused). Page: https://alpibrusl.github.io/cancho-ui/

### Services

- [cancho-hooks](https://github.com/alpibrusl/cancho-hooks) `alpha`: Webhook delivery: on disk before the 202, signed, retried, dead-lettered and replayable. Alpha. Page: https://alpibrusl.github.io/cancho-hooks/
- [cancho-cache](https://github.com/alpibrusl/cancho-cache) `alpha`: Redis-compatible cache over RESP2 and RESP3: strings and hashes, transactions, expiry, six eviction policies and a snapshot that survives a restart, in a fixed arena. Authority: no foreign code; it can write only inside the one directory it is given; checked in CI. Answers 86 of Redis 7.0’s 240 commands, with replies byte-identical to Redis 7.0.15 over 959 test cases. Page: https://alpibrusl.github.io/cancho-cache/
- [cancho-gateway](https://github.com/alpibrusl/cancho-gateway) `early`: An HTTP/1.1 reverse proxy you can audit: strict, bounded parsing, TLS 1.3, WebSocket, API keys and JWT, rate limits, pooled upstreams. Authority: no files and no foreign code, held by CI. The upstream set is compiled in and enforced by exact match before every connect. Page: https://alpibrusl.github.io/cancho-gateway/
- [cancho-mqtt](https://github.com/alpibrusl/cancho-mqtt) `alpha`: An MQTT broker you can reason about: 3.1.1 over plain TCP, QoS 0 to 2, retained messages, wills and persistent sessions, on one thread with bounded memory. Authority: cannot touch a file, dial out or call foreign code (proved by the compiler). Alpha, in memory, over plain TCP: for a network you trust. Page: https://alpibrusl.github.io/cancho-mqtt/
- [cancho-dns](https://github.com/alpibrusl/cancho-dns) `early`: A forwarding and caching DNS resolver: a bounded packet parser, UDP and TCP, an answer cache in a fixed arena, an access list and response-rate limiting. Authority: no foreign code, no processes, and no file but its entropy source. Page: https://alpibrusl.github.io/cancho-dns/
- [cancho-oci](https://github.com/alpibrusl/cancho-oci) `alpha`: Container images without a daemon: builds a reproducible FROM-scratch image, combines platforms into one index, and moves images to and from a registry. Authority: oci-build has no network in its report.
- [cancho-forge](https://github.com/alpibrusl/cancho-forge) `built`: An agent-run software company you can audit: state, budgets, approvals and evidence are kept by the runtime, and a worker cannot accept its own work. Authority: the dispatcher can start only the worker’s own programs. An append-only journal that recovers from a kill at every crash point, and a step is accepted only when a check Forge runs itself passes. Page: https://alpibrusl.github.io/cancho-forge/
- [cancho-db](https://github.com/alpibrusl/cancho-db) `built`: A database that speaks PostgreSQL’s protocol and whose every write is checkable: each transaction is a signed, hash-chained commit that records who wrote, under which capability, and what the statements did. Rests on: cancho-token. Branches, checked merges and capability tokens for agents; three independent verifiers (cancho, Python, Go) agree on 467 golden vectors. Page: https://alpibrusl.github.io/cancho-db/
- [cancho-chain](https://github.com/alpibrusl/cancho-chain) `built`: An authority and execution layer for blockchain agents: the agent proposes, a separate policy decides, and a signer in its own process signs only the exact bytes approved. Research, run against mock nodes. Page: https://alpibrusl.github.io/cancho-chain/

### Libraries

- [cancho-pg](https://github.com/alpibrusl/cancho-pg) `early`: PostgreSQL client: v3 protocol, SCRAM-SHA-256, extended queries, TLS, non-blocking pool. Authority: network and heap only; no C or foreign calls.
- [cancho-schema](https://github.com/alpibrusl/cancho-schema) `early`: Schemas as data: validation, problem+json errors and JSON Schema 2020-12 from one value. Authority: heap only; no C.
- [cancho-web](https://github.com/alpibrusl/cancho-web) `alpha`: Typed routes, validated bodies, problem+json errors and an OpenAPI document from one declaration. Authority: one thread, no FFI. Rests on: cancho-schema. Page: https://alpibrusl.github.io/cancho-web/
- [cancho-log](https://github.com/alpibrusl/cancho-log) `early`: A durable, append-only log with crash-safe recovery that cuts off a torn tail, and a hash-chained trail of events that can be verified. Authority: no FFI.
- [cancho-stats](https://github.com/alpibrusl/cancho-stats) `built`: Statistics whose last digit you can check: a command line for describing data and drawing inferences, with exact sums and error bounds written before the code. Page: https://alpibrusl.github.io/cancho-stats/
- [cancho-ml](https://github.com/alpibrusl/cancho-ml) `alpha`: Classical machine learning on tabular data as a command line an agent can read: eight models, one JSON line out, or a named refusal with a repair. Alpha. Page: https://alpibrusl.github.io/cancho-ml/
- [cancho-mqtt-client](https://github.com/alpibrusl/cancho-mqtt-client) `built`: An MQTT 3.1.1 client library: connect, publish, subscribe, will, QoS 0 and 1, and a reconnect with bounded backoff. The other half of cancho-mqtt.
- [cancho-ssh](https://github.com/alpibrusl/cancho-ssh) `built`: An SSH server that owns no socket, no clock, no file and no heap: bytes in, bytes out. OpenSSH, asyncssh, Dropbear and paramiko log in to it, and cancho-os puts its shell on the network with it. Page: https://alpibrusl.github.io/cancho-ssh/
- [cancho-agent](https://github.com/alpibrusl/cancho-agent) `built`: A provider-neutral agent library: OpenAI-compatible and Anthropic adapters, the tool loop, and an MCP client over stdio and HTTP. All of it testable without a model.
- [cancho-token](https://github.com/alpibrusl/cancho-token) `built`: Capability tokens: a chain of Ed25519-signed blocks that its holder can only make narrower, offline. cancho-db and cancho-os both read it.
- [cancho-money](https://github.com/alpibrusl/cancho-money) `alpha`: Exact decimal money: integer minor units and ISO 4217 currencies, no floats, and mixing currencies is refused.
- [cancho-tz](https://github.com/alpibrusl/cancho-tz) `alpha`: IANA time zones, with the hours that happen twice and the ones that never do. Agrees with CPython’s zoneinfo on 537,088 instants over 345 zones.

### Tools

- [cancho-tools](https://github.com/alpibrusl/cancho-tools) `early`: Twelve small tools for agents (seek, list, peek, jsonq, tally, hash, write, replace, move, archive, run, token). JSON out, tagged refusals that often carry a repair. Authority: a compiler-proven authority per binary. Page: https://alpibrusl.github.io/cancho-tools/
- [cancho-table](https://github.com/alpibrusl/cancho-table) `early`: Select, filter, group and aggregate CSV, JSON lines and Parquet for agents; bounded, exact, byte-stable. Rests on: cancho-tools. Page: https://alpibrusl.github.io/cancho-table/
- [cancho-code](https://github.com/alpibrusl/cancho-code) `built`: An AI coding assistant that proves its work: the cancho compiler checks every piece the model writes, and a task is done only when the compiler and the task's own examples say so. Its README reports 38 of 39 units verified on 13 small libraries built from hand-written plans (Claude Haiku 5.5, hidden tests); conditions are in its eval/results. Page: https://alpibrusl.github.io/cancho-code/
- [cancho-client-gen](https://github.com/alpibrusl/cancho-client-gen) `built`: Reads the OpenAPI 3.1 document that cancho-web generates and writes strictly typed clients; the contract, both ways. Authority: the clients it writes make no foreign call. Rests on: cancho-web. Page: https://alpibrusl.github.io/cancho-client-gen/
- [cancho-fetch](https://github.com/alpibrusl/cancho-fetch) `alpha`: An agent-safe fetch: HTTP and HTTPS to a fixed, built-in list of hosts, with the list in the binary’s authority row instead of a flag. Authority: one `net_out` label per host, and nothing else reaches the network. Rests on: cancho-tools. Alpha. Get, head, post, put, patch and delete, per-host credentials and an MCP server.
- [cancho-plot](https://github.com/alpibrusl/cancho-plot) `built`: Plots as a command line: data in on standard input, SVG or a chart in plain text out. Page: https://alpibrusl.github.io/cancho-plot/
- [cancho-opt](https://github.com/alpibrusl/cancho-opt) `built`: Numerical optimisation as a command line: Nelder-Mead that follows SciPy’s bit for bit, BFGS, and SPSA for noisy objectives. Page: https://alpibrusl.github.io/cancho-opt/
- [cancho-solve](https://github.com/alpibrusl/cancho-solve) `built`: Linear and mixed-integer models in a small text language, checked before anything is solved, with an answer that can be verified on its own. Page: https://alpibrusl.github.io/cancho-solve/
- [cancho-flow](https://github.com/alpibrusl/cancho-flow) `early`: Runs a program as a recorded step: what went in, which program ran and what came out, as a content-addressed record you can check against the files later. Page: https://alpibrusl.github.io/cancho-flow/

### Hardware and kernels

- [cancho-os](https://github.com/alpibrusl/cancho-os) `built`: An operating system for agents, on bare metal: no Linux, no libc and no C under it. A person lends an agent a key, a place to read and a place to write; everything is recorded, and what it changed can be put back. Authority: the report lists every hardware register the kernel can reach, and says it never touches foreign code; checked in CI. Rests on: cancho-tools, cancho-robot. Runs on a Raspberry Pi 4 and a Raspberry Pi 5, with Ethernet, Wi-Fi, SSH and a monitor; starts on an x86-64 PC. On the Pi 4 it moves a robot’s wrist through the safety core. Page: https://alpibrusl.github.io/cancho-os/
- [cancho-robot](https://github.com/alpibrusl/cancho-robot) `built`: A robot arm controller whose authority you can check: the Feetech servo bus, calibration, SO-101 kinematics and a safety core that judges every motion. Research. 48,000 reads a side from a real robot with no failures, equal to the vendor SDK’s; cancho-os moves an arm through its safety core. Page: https://alpibrusl.github.io/cancho-robot/
- [cancho-gpu](https://github.com/alpibrusl/cancho-gpu) `built`: A compiler for typed tile kernels (.chx) to CUDA C and Metal, written in cancho. On a Metal GPU its kernels run and train language models, and make images, video and transcripts of speech. Qwen3.8-27B decodes at 43.6 tokens a second on an M4 Max with the model’s draft head, beside Ollama’s 45.5 in the same run; it also fine-tunes with LoRA and edits pictures. Page: https://alpibrusl.github.io/cancho-gpu/
- [cancho-hdl](https://github.com/alpibrusl/cancho-hdl) `built`: One .chw file declares the software/hardware boundary (registers, fields, interrupts, DMA); it is checked, and a C header, device tree, SystemVerilog RTL and CMSIS-SVD are generated from it. One cancho program: parse, validate, check, generate (five targets), diff, impact and report. Page: https://alpibrusl.github.io/cancho-hdl/
- [cancho-rl](https://github.com/alpibrusl/cancho-rl) `built`: Reinforcement learning for language models on a Metal GPU: sampling, grading and the policy-gradient loop, driven from cancho and reproducible bit for bit. Rests on: cancho-gpu. Page: https://alpibrusl.github.io/cancho-rl/
- [cancho-quantum](https://github.com/alpibrusl/cancho-quantum) `built`: A quantum state-vector simulator where a qubit is a linear value, so the compiler refuses to copy one or forget one. Noise models and OpenQASM input, checked against Qiskit. Page: https://alpibrusl.github.io/cancho-quantum/

More, including repositories not listed here: https://github.com/orgs/alpibrusl/repositories?q=cancho-&type=public

## Measured

On the gate of cancho 1f8eb189, in CI, 2026-12-12 (moves as the work does; https://github.com/alpibrusl/cancho/actions/runs/49019288178):

- 133 / 134 programs that must be accepted are built and run with the output their directives state, by the gate on every push.
- 439 / 448 programs that must be refused are refused, each by the rule its file names, by the gate on every push; the other 9 are for a WebAssembly target.
- 58 named rules the refusal programs exercise, stable tags a program can match on.

Record: https://github.com/alpibrusl/cancho/blob/main/docs/gate.md

## Machine-readable

- https://cancho.dev/data/ecosystem.json: every project above as JSON
- https://cancho.dev/data/demos.json: recorded command sessions (real output) for the projects that have one
- https://cancho.dev/llms.txt and https://cancho.dev/llms-full.txt
