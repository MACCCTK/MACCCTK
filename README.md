<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/chip-dark.svg">
  <img src="./assets/chip-light.svg" width="100%" alt="Carlos — GPU Computing &amp; Runtime Systems">
</picture>

I build tools for AI agents and study how GPU kernels move data.

## Right now

- **Learning CUDA** — I'm using reductions and tiled matrix multiplication to learn when threads can safely reuse shared memory.
- **Designing agent memory** — How can a personal agent forget one experience without losing a skill it learned from several others?

## Selected work

**sptem-graph** · Rust<br>
A memory library for coding agents. It lets you trace a rule back to its source and retire it when the evidence changes.

**agent-consensus** · C++20<br>
In a simulated code review, a verified counterexample overturned a 2–1 majority. The library keeps the original votes so you can replay the decision.

**ros2-fault-contract** · ROS 2<br>
I test controller recovery in simulation. I shrank a case where a controller accepted a stale command from eight steps to six. The injected bug reproduced on all ten replays.

---

**Other interests** · Piano and fiction writing.

[MACCCTK.github.io](https://MACCCTK.github.io) · [Email](mailto:wanwwrhdyj@gmail.com)
