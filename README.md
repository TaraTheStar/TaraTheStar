I build software for **hardware you own**: your machine, your phone, your
synth, with no vendor's cloud or permission in between.

### Local AI

Local-first AI tools in Go: the box that serves the model, and what runs against
it, on a network you control. No cloud dependency, no vendor accounts, no
telemetry.

**[ensō](https://github.com/TaraTheStar/enso)** (円相): a small TUI coding
agent for the terminal. Point it at any OpenAI-compatible chat endpoint and it
reads, writes, and runs, with the tool loop visible as it happens.
· [documentation](https://tarathestar.github.io/enso/)

**[familiar](https://github.com/TaraTheStar/familiar)**: a voice companion for
a small robot on your desk. It wakes when called, listens, thinks, and answers
aloud, with speech, language, and voice all served from your own machine.
· [documentation](https://tarathestar.github.io/familiar/)

**[fintan](https://github.com/TaraTheStar/fintan)**: a private assistant for
the people of one household, on a box they own. Each person has their own
personas, conversations, and memory, which nobody else on the box can read.
People join with a passkey, and code runs only in containers.
· [documentation](https://tarathestar.github.io/fintan/)

**[gabija](https://github.com/TaraTheStar/gabija)**: tends a local-LLM server
on an AMD Strix Halo box: the engines that run models on the GPU, and the
models they serve, kept in step with a shared list of recommendations. It can
install fintan beside them.
· [documentation](https://tarathestar.github.io/gabija/)

**[azoth](https://github.com/TaraTheStar/azoth)**: the shared foundation the
others are built from: model clients, storage, paths, tooling, IPC. Its
streaming LLM client is hardened for the ways local models fail, and stands on
its own.
· [documentation](https://pkg.go.dev/github.com/TaraTheStar/azoth)

### Music

Tools for instruments and making music with Linux.

**[microfreak-dfu](https://github.com/TaraTheStar/microfreak-dfu)**: update an
Arturia MicroFreak's firmware from Linux, where MIDI Control Center does not
run. The same USB DFU exchange MCC performs, from a browser tab or a Python
command line.
· [updater](https://tarathestar.github.io/microfreak-dfu/)

**[kinnara](https://github.com/TaraTheStar/kinnara)**: packs for the OP-1
Field's open-field platform. The first is iris, a chord instrument: chord
buttons under the left hand, one root key under the right, on whatever synth
sound the unit is on.
· [manual](https://github.com/TaraTheStar/kinnara/blob/main/iris/manual.md)

### Mobile Linux

Debian and mainline Linux as a daily phone OS.

**[fp6-mobian](https://github.com/TaraTheStar/fp6-mobian)**: Mobian (Debian
and Phosh) as a daily phone on the Fairphone (Gen. 6), with calls, SMS and data
over VoLTE and full-disk encryption. Kernel packaging, device glue, and an
install that keeps the modem's calibration data intact.
· [documentation](https://tarathestar.github.io/fp6-mobian/)

<sub>☾ ✶ ☽</sub>

Everything together at **[tarathestar.github.io](https://tarathestar.github.io/)**.
