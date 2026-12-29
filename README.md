<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/chip-dark.svg">
  <img src="./assets/chip-light.svg" width="100%" alt="Carlos — GPU Computing &amp; Runtime Systems">
</picture>

GPU kernels, agent memory, and the awkward bits of async code.

> **Learning** · Tiled GEMM, one warp at a time. Who loads the tile? Who's still reading when the next one lands?<br>
> **Working on** · Teaching a personal agent to tell “just this once” from “do this every time.”

## Three open questions

**01 / Can an agent forget the exception and keep the rule?**<br>
`sptem-graph` · Trace each step of a skill back to its source. Forget one episode, keep the steps supported by others, and stop an old summary from sneaking the exception back in.

**02 / Two agents say “ship it.” The third has a repro. Now what?**<br>
`agent-consensus` · Run the failing input against the exact revision under review. If it disproves the claim, flip the verdict. Keep the votes.

**03 / You hit cancel. Is the buffer yours again?**<br>
`Zypher` · *Design notes* — A TCP peer goes quiet mid-read. Sketch the race between cancellation and completion. When is cancellation accepted? When does the coroutine get its result? When can you safely reuse the buffer?

## Interests

**Research**　GPU architecture · World models · Reinforcement learning<br>
**Building**　Personal agents · Knowledge systems · Developer tools<br>
**Beyond engineering**　Piano · Music composition · Fiction writing

---

[MACCCTK.github.io](https://MACCCTK.github.io) · [Email](mailto:wanwwrhdyj@gmail.com)
