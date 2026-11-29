<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/profile-signature/dark-still.png" />
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/profile-signature/light-still.png" />
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-signature/dark.gif" />
  <img src="assets/profile-signature/light.gif" alt="Harvey" width="280" height="85" />
</picture>

# What I’ve built

**I build real-time editors, publish tools on npm, and contribute to outside projects.**

This page lists what I’ve shipped since 2018: products, npm packages and contributions to outside projects. Each claim has a link.

Numbers are as of 8 November 2026.

## In numbers

- **6 Tiptap extensions** on npm. I am the only maintainer of all six. [npm profile](https://www.npmjs.com/~h.marzban)
- **18 pull requests** merged by outside maintainers, at Etherpad, Mozilla and others. My bug reports led to fixes in Tiptap and Hocuspocus. [Details](#contributions-to-outside-projects)
- **Etherpad** (18,622 stars): I moved its server and client from Socket.IO 2 to 3. [#6152](https://github.com/ether/etherpad/pull/6152)
- **5.67 GB to 961 MB**: the docs.plus backend image after my build work for v2.0.1. [Build notes](case-studies/docs-plus-builds.md)

## Editing together

[docs.plus](https://docs.plus) · [Source](https://github.com/docs-plus/docs.plus) · [Releases](https://github.com/docs-plus/docs.plus/releases)

docs.plus is a free and open-source real-time collaborative document editor. It has a hierarchical table of contents and per-heading chat. It is built on Tiptap, ProseMirror and Yjs.

I build docs.plus, from the editor to the collaboration server.

The v2.0.1 release cut the backend image from 5.67 GB to 961 MB. It cut the build from 997 s to 683 s. [Build notes](case-studies/docs-plus-builds.md).

The [Editor playground](https://hmarzban.github.io/tiptap-editor-demo/) is a React and Tiptap demo with a toolbar, link popovers, indent and themes. Yjs syncs it between tabs of one browser.

## Tiptap extensions

I build six Tiptap extensions for docs.plus and publish them on npm.

| Extension | What it does | Downloads |
| :--- | :--- | :--- |
| **HyperMultimedia**<br>[npm](https://www.npmjs.com/package/@docs.plus/extension-hypermultimedia) · [source](https://github.com/docs-plus/docs.plus/tree/main/extensions/extension-hypermultimedia) | Images, audio, video, and embeds from YouTube, Vimeo, SoundCloud, Spotify, X, and Loom. Each one gets a caption and a media toolbar. | [![HyperMultimedia downloads per month](https://badgen.net/npm/dm/@docs.plus/extension-hypermultimedia?label=)](https://www.npmjs.com/package/@docs.plus/extension-hypermultimedia) |
| **Mermaid**<br>[npm](https://www.npmjs.com/package/@docs.plus/extension-mermaid) · [source](https://github.com/docs-plus/docs.plus/tree/main/extensions/extension-mermaid) | Turns Mermaid code blocks into live SVG diagrams that redraw as you type. Drawn by Pele and loaded on demand. | [![Mermaid downloads per month](https://badgen.net/npm/dm/@docs.plus/extension-mermaid?label=)](https://www.npmjs.com/package/@docs.plus/extension-mermaid) |
| **Hyperlink**<br>[npm](https://www.npmjs.com/package/@docs.plus/extension-hyperlink) · [source](https://github.com/docs-plus/docs.plus/tree/main/extensions/extension-hyperlink) | Autolinks web addresses, emails, and phone numbers as you type. Adds popovers to create, preview, and edit links. | [![Hyperlink downloads per month](https://badgen.net/npm/dm/@docs.plus/extension-hyperlink?label=)](https://www.npmjs.com/package/@docs.plus/extension-hyperlink) |
| **Indent**<br>[npm](https://www.npmjs.com/package/@docs.plus/extension-indent) · [source](https://github.com/docs-plus/docs.plus/tree/main/extensions/extension-indent) | Tab indents paragraphs, while lists and tables keep Tab. A selection indents line by line. | [![Indent downloads per month](https://badgen.net/npm/dm/@docs.plus/extension-indent?label=)](https://www.npmjs.com/package/@docs.plus/extension-indent) |
| **Inline code**<br>[npm](https://www.npmjs.com/package/@docs.plus/extension-inline-code) · [source](https://github.com/docs-plus/docs.plus/tree/main/extensions/extension-inline-code) | An inline-code mark that adds no stray space when you leave a code span. Code spans keep their backticks in Markdown. | [![Inline code downloads per month](https://badgen.net/npm/dm/@docs.plus/extension-inline-code?label=)](https://www.npmjs.com/package/@docs.plus/extension-inline-code) |
| **Placeholder**<br>[npm](https://www.npmjs.com/package/@docs.plus/extension-placeholder) · [source](https://github.com/docs-plus/docs.plus/tree/main/extensions/extension-placeholder) | Placeholder hints whose cost follows cursor depth, not document length. Nested blocks work with no extra option. | [![Placeholder downloads per month](https://badgen.net/npm/dm/@docs.plus/extension-placeholder?label=)](https://www.npmjs.com/package/@docs.plus/extension-placeholder) |

The [awesome-tiptap](https://github.com/ueberdosis/awesome-tiptap) list has 798 stars. It lists all six extensions and docs.plus. My pull requests [#86](https://github.com/ueberdosis/awesome-tiptap/pull/86) and [#97](https://github.com/ueberdosis/awesome-tiptap/pull/97) added them.

[Code search](https://github.com/search?q=%22%40docs.plus%2Fextension-hyperlink%22+path%3Apackage.json&type=code) finds at least 8 outside repos that list Hyperlink in their `package.json`, besides docs.plus and my own repos. [zenblog](https://github.com/jordienr/zenblog) (254 stars) lists Hyperlink as a dependency.

[npm lists me](https://www.npmjs.com/~h.marzban) as a maintainer of 11 packages in all. They include `ned-lib-cli`, first published on 4 October 2018. They also include `q2ma`, which I co-maintain with Babak.

## Contributions to outside projects

- **[Etherpad](https://github.com/ether/etherpad)** (18,622 stars). [#6152](https://github.com/ether/etherpad/pull/6152) moved the server, client, settings and backend tests from Socket.IO 2 to 3. [#6188](https://github.com/ether/etherpad/pull/6188) then revised the Socket.IO transport.
- **Etherpad plugins.** I fixed [ep_table_of_contents](https://github.com/ether/ep_table_of_contents/pull/57) and [ep_sticky_attributes](https://github.com/ether/ep_sticky_attributes/commit/0e1014e74a95796da2e6761a0d9fbf3e67382bdd). In 2020 I built [ep_wrtc_heading](https://github.com/HMarzban/ep_wrtc_heading): WebRTC video, audio and a chat room for each heading.
- **Tiptap and Hocuspocus.** I build docs.plus on both, and I report what I find. My [y-tiptap report](https://github.com/ueberdosis/y-tiptap/issues/55) led to a fix in [Tiptap #8475](https://github.com/ueberdosis/tiptap/pull/8475). My [Hocuspocus report](https://github.com/ueberdosis/hocuspocus/issues/1199) led to [#1200](https://github.com/ueberdosis/hocuspocus/pull/1200).
- **Mozilla.** Two CSS fixes in [addons-frontend](https://github.com/mozilla/addons-frontend): [#6763](https://github.com/mozilla/addons-frontend/pull/6763) and [#6890](https://github.com/mozilla/addons-frontend/pull/6890).

## Interface experiments

- [Matsu theme](https://hmarzban.github.io/daisyui-matsu-theme/) adds paper textures and warm colors to DaisyUI 5 and Tailwind 4, with a CLI installer. It is inspired by [Matt Wierzbicki’s Matsu theme](https://matsu-theme.vercel.app/). [Source](https://github.com/HMarzban/daisyui-matsu-theme), 42 stars.
- [Avatar maker](https://hmarzban.github.io/notion-avatar-generator/) builds a Notion-style avatar from layered parts and exports a 1024×1024 PNG. The artwork is by [DrawKit](https://www.drawkit.com/illustrations/notion-style-avatar-creator). [Source](https://github.com/HMarzban/notion-avatar-generator), 13 stars.

## Developer tools

**[macup](https://hmarzban.github.io/macup/)** is a macOS update tool written in Go with a Bubble Tea terminal UI. It runs Homebrew, language toolchains, editor extensions, Mac App Store and container checks in parallel across five lanes.

- **Opt-in background Autopilot** via `launchd` that checks battery, thermal load, metered networks, active calls and builds before running, with no macOS privacy prompts.
- **Offline rollback and running-app protection.** Pre-fetches open casks, applies eligible updates after you quit with APFS Copy-on-Write backups, and keeps prior Homebrew Cellar kegs for seven days.
- **Seven-tab interactive report** with adaptive dark and light themes, unmanaged `/Applications` audits, `Brewfile` snapshots and `--json` / `--md` output.
- **Universal macOS binary** for Apple Silicon and Intel, installed from [my Homebrew tap](https://github.com/HMarzban/homebrew-tap) (`brew install HMarzban/tap/macup`). Listed in [awesome-mac](https://github.com/jaywcjlove/awesome-mac/pull/5217).

[Website](https://hmarzban.github.io/macup/) · [Source](https://github.com/HMarzban/macup) · [Releases](https://github.com/HMarzban/macup/releases)

**[nextcost](https://hmarzban.github.io/nextcost/)** is a Claude Code plugin that draws a live band above the prompt in the terminal and desktop app, with no tokens or network calls. It shows the prompt-cache countdown, re-warm price, session spend, context fill and 5-hour and weekly limits.

[Website](https://hmarzban.github.io/nextcost/) · [Source](https://github.com/HMarzban/nextcost) (5 stars) · [Releases](https://github.com/HMarzban/nextcost/releases)

## Something to play

**[Fusegrid](https://hmarzban.github.io/fusegrid/)** is a bomb-grid arcade game that runs in your browser. Switch between Classic 2D, Pixel and Real 3D at any time, with no reload.

- **Eight rooms**, each with its own chiptune theme. Three Heat levels: Core, Plus and Max.
- **A Daily board** seeded from the date, and challenge codes that let a friend play your exact board.
- **Keyboard, game controller or touch.** Install it as an app, and it runs offline after your first visit.
- **No bundler, no build step and zero npm runtime dependencies.** The simulation is deterministic: same seed and same inputs give the same outcome.

[Play Fusegrid](https://hmarzban.github.io/fusegrid/) · [Source](https://github.com/HMarzban/fusegrid)

## Earlier projects

- **Ned** (2018). [Ned](https://github.com/HMarzban/ned) is my framework experiment for single-page apps in vanilla JS, with routes, components and modules. The source branch is [base_modular](https://github.com/HMarzban/ned/tree/base_modular). Its family:
  - [ned-cli](https://github.com/HMarzban/ned-cli): the `ned-lib-cli` command line tool on npm. It creates, serves and deploys a Ned project.
  - [ned-seed](https://github.com/HMarzban/ned-seed): a starter app.
  - [tscw](https://github.com/HMarzban/tscw): the `tscw-cli` tool on npm. It compiles TypeScript, bundles with Webpack and watches files.
  - [ned-shards-dashboard-lite](https://github.com/HMarzban/ned-shards-dashboard-lite): Ned with the credited Shards Dashboard Lite template. The design belongs to its original authors.
- **pipe2time.ir** (2018). [pipe2time.ir](https://github.com/HMarzban/pipe2time.ir) turns time.ir calendar data into JSON and ICS files. 24 stars and 6 forks.
- **q2m** (2020). [q2m](https://github.com/unicornist/q2m) is a query-to-MongoDB library developed with [Babak Khorrami](https://github.com/unicornist). Its npm package is `q2ma`. In 2026 I modernized its dependencies in [#18](https://github.com/unicornist/q2m/pull/18).
- **wsgateway** (2021). [wsgateway](https://github.com/HMarzban/wsgateway) is a Socket.IO gateway with Redis fan-out and Node/PM2 clustering, with tests in CI.

<details>
<summary>More projects</summary>

- [MagicMirror](https://github.com/HMarzban/MagicMirror) (2018): a Raspberry Pi mirror prototype, with an Electron desktop app and an Ionic mobile app.
- [react-native-first-try](https://github.com/HMarzban/react-native-first-try) (2018): a React Native shopping UI with a demo GIF.
- [ganjoor-mongodb](https://github.com/HMarzban/ganjoor-mongodb) (2020): a one-time MySQL to MongoDB migration of the Ganjoor poetry dataset.
- [xarboilerplate](https://github.com/HMarzban/xarboilerplate) and [ts-xarboilerplate](https://github.com/HMarzban/ts-xarboilerplate) (2020): API starters in JavaScript and TypeScript, with tests.
- [pipe2badesaba.ir](https://github.com/HMarzban/pipe2badesaba.ir) (2021): a Go experiment that turns Badesaba calendar events into JSON and ICS.
- [gpt-search-flights](https://github.com/HMarzban/gpt-search-flights) (2023): a Deno and Hono experiment in OpenAI function calling, with offline test fixtures.
- [codecrafters-redis-javascript](https://github.com/HMarzban/codecrafters-redis-javascript) (2023): a Redis protocol learning project.
- [express-ts-zod](https://github.com/HMarzban/express-ts-zod) (2024): an Express example that validates requests with Zod, with tests in CI.

</details>

Open to work on real-time, local-first, and collaborative applications.

[Email](mailto:marzban98@gmail.com) · [X](https://x.com/mhossein_)

[Back to my profile](README.md)
