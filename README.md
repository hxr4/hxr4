![Harinarayanan R — systems, audio, browsers](./terminal.svg)

I build macOS tools and experiment with Linux telemetry. My favorite debugging question is **where did that number come from?**

B.Tech student at Jain University, Kochi · Kerala, India

[![Portfolio](./buttons/portfolio.svg)](https://www.hariforreal.in/) [![Contact](./buttons/contact.svg)](https://www.hariforreal.in/#contact) [![LinkedIn](./buttons/linkedin.svg)](https://linkedin.com/in/hari456)

## Selected work

### [AudioScope](https://github.com/hxr4/AudioScope) · Swift, Core Audio

How far can you follow a song from an app to your headphones? AudioScope taps individual macOS processes and labels each reading with its source and method. It even distinguishes “unknown” from [what the Mac can’t observe](https://github.com/hxr4/AudioScope#provenance). [Explore a sample-rate evidence test](https://github.com/hxr4/AudioScope#where-did-the-sample-rate-change).

### [Kith](https://github.com/hxr4/kith) · Go, TCP

Send a training job from a laptop to a paired GPU machine over the LAN. Kith checks the remote machine’s capabilities before moving files, streams logs back and verifies the outputs. The [test harness](https://github.com/hxr4/kith#development) runs two daemons over real TCP and tests crashes with `kill -9`. [See the rejection and retry demo](https://github.com/hxr4/kith#what-moves-when-a-job-gets-rejected).

### [Forge](https://github.com/hxr4/forge_brow) · AppKit, Chromium Embedded Framework

A macOS browser that shows running localhost servers on the new tab page. I directed the product and debugging while an AI coding agent wrote the Swift and C++. My favorite catch was a convincing breakdown of blocked requests that came from invented ratios. The panel now uses per-type counters.

[Download for Apple Silicon](https://github.com/hxr4/forge_brow/releases/latest) · [How I checked the agent’s work](https://github.com/hxr4/forge_brow#how-this-was-built)

## `~/bench`

**[Homelab notes](https://github.com/hxr4/hxr4/tree/main/homelab)** · What survives `exit`? I closed my SSH session to see whether the dashboard on my headless Debian box would still answer.

**Linmon** is an early Rust library for Linux telemetry. I’m testing context-switch rates with synthetic counters. Two identical readings over a valid interval mean zero. A missing reading means we don’t know.

## Built for Kerala

- [Welfare Navigator](https://github.com/hxr4/welfarenavigator) explains welfare scheme matches in Malayalam and English and asks only questions that can change the result.
- [OPPU · ഒപ്പ്](https://github.com/hxr4/oppu) is a student bus pass that conductors can check offline. Built with Anamika Jaideep for the ANAVANDI hackathon.

`if it runs close to the metal, i want to poke it.`
