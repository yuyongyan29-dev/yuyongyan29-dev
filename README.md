# yanyan

AI product manager in Hangzhou. I design agent products and ship them end to end, from the PRD to working software, with Claude Code and Codex.

I care about useful developer tools, local-first agents, and the small details that make software behave correctly.

[Open source](#open-source) · [Projects](#projects) · [Now](#now) · [Contact](#contact)

---

## Open source

Small, well-tested fixes merged upstream. Each one starts from a real reproduction.

| Project | What changed | PRs |
| --- | --- | --- |
| [fast-json-stringify](https://github.com/fastify/fast-json-stringify) | `objectMechanism: 'native'` keeps array-index keys in the same order as the default mechanism | [#941](https://github.com/fastify/fast-json-stringify/pull/941) |
| [Nim](https://github.com/nim-lang/Nim) | `strformat` centers integers with `^` and no width instead of failing at run time or compile time | [#26819](https://github.com/nim-lang/Nim/pull/26819) |
| [mruby](https://github.com/mruby/mruby) | `Array.new` rejects a negative size and re-`initialize` drops leftover elements; `unpack("m")` keeps the last bytes of base64 input without `=` padding; `String#to_f` and `Float()` parse numbers longer than 80 bytes | [#7858](https://github.com/mruby/mruby/pull/7858) · [#7849](https://github.com/mruby/mruby/pull/7849) · [#7847](https://github.com/mruby/mruby/pull/7847) |
| [Effect](https://github.com/Effect-TS/effect) | String case helpers keep Unicode letters, combining marks, and digits; `Cron.next` and `Cron.prev` no longer drift by an hour across DST changes | [#10638](https://github.com/Effect-TS/effect/pull/10638) · [#10936](https://github.com/Effect-TS/effect/pull/10936) |
| [HeyForm](https://github.com/heyform/heyform) | Saved dates and date logic respect the field's format; reports skip unanswered optional questions; selects stay readable in dark mode | [#406](https://github.com/heyform/heyform/pull/406) · [#401](https://github.com/heyform/heyform/pull/401) · [#393](https://github.com/heyform/heyform/pull/393) · [#380](https://github.com/heyform/heyform/pull/380) · [#391](https://github.com/heyform/heyform/pull/391) |

[All my pull requests →](https://github.com/pulls?q=is%3Apr+author%3Ayuyongyan29-dev)

## Projects

**[claude-pet](https://github.com/yuyongyan29-dev/claude-pet)**: Clawd, a pixel pet that lives above your Claude Code prompt.  
<sub>TypeScript · Claude Code plugin</sub>

**[agent-town](https://github.com/yuyongyan29-dev/agent-town)**: your local AI coding agents, drawn as a living 3D miniature town.  
<sub>JavaScript · Visualization</sub>

**[Bree](https://github.com/yuyongyan29-dev/Bree)**: a macOS memory inspector with a keyboard-driven TUI that labels AI and developer tools.  
<sub>Rust · macOS · Developer tooling</sub>

**[jd-radar](https://github.com/yuyongyan29-dev/jd-radar)**: a local job-decision agent for Chinese job seekers. It turns job descriptions into decision cards, flags red flags, and drafts follow-up questions.  
<sub>Python · AI agents</sub>

**[ai-agent-roadmap](https://github.com/yuyongyan29-dev/ai-agent-roadmap)**: a 37-week path from zero to production AI agent engineering, with runnable code at every step.  
<sub>Python · Learning path</sub>

## Now

Building AI-enabled products and internal business systems at cenbo:

- AI assistants for enterprise operations and employee self-service
- Retail growth tools for campaign planning and AI-assisted content
- Mobile campaign execution, progress tracking, and reporting for store teams

Company projects are private.

## Contact

[yuyongyan29@gmail.com](mailto:yuyongyan29@gmail.com) · [X @wei_yan77180](https://x.com/wei_yan77180)

Open to AI PM and agent roles.
