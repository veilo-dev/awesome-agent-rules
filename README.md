<a name="top"></a>

<p align="center"><img src="assets/hero-banner.svg" alt="Awesome CLAUDE.md &amp; AGENTS.md: 799 repositories, 71 with both files" width="100%"></p>

<h1 align="center">Awesome CLAUDE.md & AGENTS.md</h1>

<p align="center">799 real CLAUDE.md and AGENTS.md instruction files from active open-source repositories, structured by verification commands, architecture maps, safety rails and Git workflows.</p>

<p align="center">
<img src="https://img.shields.io/badge/repositories-799-2dd4bf?style=flat-square&amp;labelColor=161b29" alt="repositories: 799">
<img src="https://img.shields.io/badge/with%20both%20files-71-fbbf24?style=flat-square&amp;labelColor=161b29" alt="with both files: 71">
<img src="https://img.shields.io/badge/source%20files-re--checked%20weekly-38bdf8?style=flat-square&amp;labelColor=161b29" alt="source files: re-checked weekly">
<img src="https://img.shields.io/badge/last%20checked-2026--12--29-64748b?style=flat-square&amp;labelColor=161b29" alt="last checked: 2026-12-29"><br>
<a href="https://www.veilo.dev/resources/agent-rules"><img src="https://img.shields.io/badge/website-browse%20and%20filter-a78bfa?style=flat-square&amp;labelColor=161b29" alt="website: browse and filter"></a>
<a href="https://www.veilo.dev/go/x?from=repo_rules_top"><img src="https://img.shields.io/badge/follow-%40yanqingbuilds-0f1419?style=flat-square&amp;labelColor=161b29&amp;logo=x" alt="follow: @yanqingbuilds"></a>
</p>

<div align="center">

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

</div>

## ⚡ Quick Use with AI Coding Agents

Install this list as a skill in Claude Code, Cursor or Codex, then ask your agent to write or audit your own CLAUDE.md or AGENTS.md against it:

```bash
npx skills add veilo-dev/awesome-agent-rules
```

> Click **⭐ Star** and **Watch → Custom → Releases** at the top right, and GitHub notifies you whenever new rule sets are released. For the weekly picks explained, follow **[@yanqingbuilds](https://www.veilo.dev/go/x?from=repo_rules_cta)** on X (project news: **[@veilodev](https://x.com/veilodev)**).

## 🔄 Update Status & Most-Starred

- **Source files:** each repository's CLAUDE.md and AGENTS.md are re-read about once a week
- **Each pass checks:** whether the files still exist, whether their content changed, and the repository's licence
- **Removed automatically:** archived repositories, repositories without recent pushes, and deleted rule files
- **Current data:** rule versions and repository facts as of 2026-12-29

The first star snapshot was taken on 2026-12-29. Star changes and new entries appear here after a later refresh.

### ⭐ Most-starred repositories

<table>
<tr>
<td width="25%" valign="top"><a href="https://github.com/openclaw/openclaw"><img src="assets/previews/2001103012935.png" width="190" alt="openclaw/openclaw preview"></a><br>
<a href="https://github.com/openclaw/openclaw"><b>openclaw/openclaw</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 10.3 KB</sub></td>
<td width="25%" valign="top"><a href="https://github.com/mattpocock/skills"><img src="assets/previews/2001148788086.png" width="190" alt="mattpocock/skills preview"></a><br>
<a href="https://github.com/mattpocock/skills"><b>mattpocock/skills</b></a><br>
<sub>📄 AGENTS.md · Shell · 4.1 KB</sub></td>
<td width="25%" valign="top"><a href="https://github.com/affaan-m/ECC"><img src="assets/previews/2001136590548.png" width="190" alt="affaan-m/ECC preview"></a><br>
<a href="https://github.com/affaan-m/ECC"><b>affaan-m/ECC</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · JavaScript · 17.3 KB</sub></td>
<td width="25%" valign="top"><a href="https://github.com/deepseek-ai/deepseek-harness"><img src="assets/previews/2001333065091.png" width="190" alt="deepseek-ai/deepseek-harness preview"></a><br>
<a href="https://github.com/deepseek-ai/deepseek-harness"><b>deepseek-ai/deepseek-harness</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 16.1 KB</sub></td>
</tr>
<tr>
<td width="25%" valign="top"><a href="https://github.com/react/react"><img src="assets/previews/20010270250.png" width="190" alt="react/react preview"></a><br>
<a href="https://github.com/react/react"><b>react/react</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 0.4 KB</sub></td>
<td width="25%" valign="top"><a href="https://github.com/anomalyco/opencode"><img src="assets/previews/200975734319.png" width="190" alt="anomalyco/opencode preview"></a><br>
<a href="https://github.com/anomalyco/opencode"><b>anomalyco/opencode</b></a><br>
<sub>📄 AGENTS.md · Rust · 21.0 KB</sub></td>
<td width="25%" valign="top"><a href="https://github.com/firecrawl/firecrawl"><img src="assets/previews/200787076358.png" width="190" alt="firecrawl/firecrawl preview"></a><br>
<a href="https://github.com/firecrawl/firecrawl"><b>firecrawl/firecrawl</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 3.1 KB</sub></td>
<td width="25%" valign="top"><a href="https://github.com/DietrichGebert/ponytail"><img src="assets/previews/2001266797999.png" width="190" alt="DietrichGebert/ponytail preview"></a><br>
<a href="https://github.com/DietrichGebert/ponytail"><b>DietrichGebert/ponytail</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 2.7 KB</sub></td>
</tr>
</table>

Found a rule worth borrowing? Leave a ⭐ Star so others find it too, and follow [@yanqingbuilds](https://www.veilo.dev/go/x?from=repo_rules_mid) on X for the next ones.

## 📚 Contents

- [Build, test and verification loops](#c-build_test) (207)
- [Architecture and module boundaries](#c-architecture) (325)
- [Safety rails and forbidden actions](#c-safety) (69)
- [Git workflow and PR conventions](#c-workflow) (198)
- [🔍 How a rule file gets listed](#method)

<a name="c-build_test"></a>

## Build, test and verification loops

Exact test, typecheck and build gates agents must run before claiming work is done.

<details>
<summary>Quick index: 207 repositories</summary>

[firecrawl/firecrawl](#t-200787076358) · [stablyai/orca](#t-2001183888342) · [ollama/ollama](#t-200658928958) · [langchain-ai/langchain](#t-200552661142) · [yangshun/tech-interview-handbook](#t-20062607227) · [vercel/next.js](#t-20070107786) · [microsoft/PowerToys](#t-200184456251) · [react/react-native](#t-20029028775) · [microsoft/generative-ai-for-beginners](#t-200655806940) · [heygen-com/hyperframes](#t-2001177402105) · [microsoft/TypeScript](#t-20020929025) · [fatedier/frp](#t-20048378947) · [denoland/deno](#t-200133442384) · [microsoft/playwright](#t-200221981891) · [angular/angular](#t-20024195339) · [mui/material-ui](#t-20023083156) · [microsoft/Web-Dev-For-Beginners](#t-200311525798) · [nvm-sh/nvm](#t-200612230) · [astral-sh/uv](#t-200699532645) · [rtk-ai/rtk](#t-2001139971460) · [sveltejs/svelte](#t-20074293321) · [microsoft/ai-agents-for-beginners](#t-200895508656) · [headroomlabs-ai/headroom](#t-2001129940957) · [usestrix/strix](#t-2001032808806) · [abi/screenshot-to-code](#t-200718741813) · [hindsightai/hindsight](#t-2001086419061) · [nektos/act](#t-200163883279) · [cline/cline](#t-200824874689) · [warpdotdev/warp](#t-200384219990) · [ghostty-org/ghostty](#t-200475553026) · [makeplane/plane](#t-200568098118) · [boykopovar/AnyPS5](#t-2001322250666) · [K-Dense-AI/scientific-agent-skills](#t-2001079456184) · [rails/rails](#t-2008514) · [FuelLabs/fuel-core](#t-200290882787) · [WerWolv/ImHex](#t-200311683390) · [justjavac/wechat-miniapp-radar](#t-20068957920) · [JuliaLang/julia](#t-2001644196) · [omacom/omarchy](#t-200994093166) · [exo-explore/exo](#t-200819554665) · [streamlit/streamlit](#t-200204086862) · [Leaflet/Leaflet](#t-200931135) · [ColorlibHQ/AdminLTE](#t-20015428480) · [SunshineStream/Sunshine](#t-200438803890) · [ccxt/ccxt](#t-20091253698) · [pyenv/pyenv](#t-2005625464) · [apache/spark](#t-20017165658) · [lightpanda-io/browser](#t-200598667202) · [agno-agi/agno](#t-200488641606) · [lfnovo/open-notebook](#t-200876286167) · [nushell/nushell](#t-200186024298) · [gofiber/fiber](#t-200234231371) · [halo-dev/halo](#t-200126178683) · [sgl-project/sglang](#t-200740303686) · [microsoft/Data-Science-For-Beginners](#t-200344191198) · [vlang/v](#t-200169677297) · [mukul975/Anthropic-Cybersecurity-Skills](#t-2001166506614) · [veggiemonk/awesome-docker](#t-20024297122) · [lerna/lerna](#t-20047394776) · [netty/netty](#t-2001064563) · [tinygrad/tinygrad](#t-200305144746) · [qier222/YesPlayMusic](#t-200302603001) · [telegramdesktop/tdesktop](#t-20019374812) · [getzep/graphiti](#t-200840056306) · [binarywang/WxJava](#t-20049122742) · [labstack/echo](#t-20031504491) · [grafana/k6](#t-20054400687) · [jumpserver/jumpserver](#t-20021484781) · [QwenLM/qwen-code](#t-2001008713177) · [GoogleChrome/lighthouse](#t-20053370988) · [statelyai/xstate](#t-20042455934) · [sampotts/plyr](#t-20030794868) · [gastownhall/beads](#t-2001074561042) · [grafana/loki](#t-200129717717) · [pmndrs/react-spring](#t-200124257233) · [reflex-dev/reflex](#t-200557075997) · [BloopAI/vibe-kanban](#t-2001002125012) · [voideditor/void](#t-200855528273) · [Kilo-Org/kilocode](#t-200946087422) · [locustio/locust](#t-2001377867) · [valkey-io/valkey](#t-200775743011) · [LazyVim/LazyVim](#t-200583706111) · [recharts/recharts](#t-20040345658) · [element-plus/element-plus](#t-200281319253) · [icsharpcode/ILSpy](#t-2001327739) · [angular/angular-cli](#t-20036891867) · [bazelbuild/bazel](#t-20020773773) · [pulumi/pulumi](#t-20072477752) · [Droid-Deck/DroidDeck](#t-2001385776214) · [zloirock/core-js](#t-20011481338) · [Dao-AILab/flash-attention](#t-200494232964) · [lvgl/lvgl](#t-20060667730) · [modelcontextprotocol/python-sdk](#t-200862584018) · [nextai-translator/nextai-translator](#t-200609416865) · [simdjson/simdjson](#t-200126412363) · [argoproj/argo-cd](#t-200120896210) · [magicuidesign/magicui](#t-200658921780) · [air-verse/air](#t-200106704041) · [Vonng/ddia](#t-200120710644) · [oxc-project/oxc](#t-200599431918) · [steipete/CodexBar](#t-2001097695258) · [1Panel-dev/MaxKB](#t-200691347156) · [img2threejs/img2threejs](#t-2001301140808) · [livewire/livewire](#t-200170355508) · [vectordotdev/vector](#t-200146327667) · [mochajs/mocha](#t-2001451352) · [anthropics/claude-quickstarts](#t-200849553306) · [open-ani/animeko](#t-200519845229) · [palantir/blueprint](#t-20071939872) · [QwikDev/qwik](#t-200368917877) · [onnx/onnx](#t-200102692863) · [SBoudrias/Inquirer.js](#t-20010114077) · [xtermjs/xterm.js](#t-20018068542) · [voyager-crew/voyager](#t-2001069943001) · [sveltejs/kit](#t-200304344049) · [google/filament](#t-200143455116) · [NVIDIA/auto-ontology](#t-2001222953295) · [keploy/keploy](#t-200449649393) · [eosphoros-ai/DB-GPT](#t-200627480054) · [decaporg/decap-cms](#t-20029514104) · [robbietilton/Compositor](#t-2001373614120) · [swoole/swoole-src](#t-2005133949) · [kajisho5/ffmpeg-skill](#t-2001356077516) · [sqlc-dev/sqlc](#t-200193160679) · [opf/openproject](#t-2006899875) · [arc53/DocsGPT](#t-200596516907) · [langchain-ai/langchainjs](#t-200598342280) · [gnachman/iTerm2](#t-2001580036) · [RightNow-AI/openfang](#t-2001166139870) · [netchx/netch](#t-200193681686) · [vitest-dev/vitest](#t-200434708679) · [flet-dev/flet](#t-200473670467) · [sindresorhus/type-fest](#t-200175398594) · [baomidou/mybatis-plus](#t-20065987043) · [joewalnes/websocketd](#t-2008201256) · [rust-lang/rust-analyzer](#t-200115039706) · [triggerdotdev/trigger.dev](#t-200572570113) · [tikv/tikv](#t-20048833910) · [apple/foundationdb](#t-200114187903) · [graphql/graphiql](#t-20040518025) · [quickemu-project/quickemu](#t-200247567645) · [vercel/vercel](#t-20067753070) · [kubernetes/kops](#t-20062091339) · [vibrantlabsai/ragas](#t-200637924634) · [scalar/scalar](#t-200679280065) · [liketrek/TREK](#t-2001186219527) · [ai-shifu/ChatALL](#t-200625187946) · [Anionex/banana-slides](#t-2001106663535) · [livekit/agents](#t-200707441527) · [apache/hadoop](#t-20023418517) · [TanStack/router](#t-200165670309) · [xcanwin/KeepChatGPT](#t-200620458878) · [567-labs/instructor](#t-200653589102) · [rolldown/rolldown](#t-200693187866) · [apache/tvm](#t-20070746484) · [glideapps/quicktype](#t-20097062850) · [blackboardsh/electrobun](#t-200764419211) · [humanlayer/humanlayer](#t-200838542536) · [cloudflare/quiche](#t-200150891532) · [webpro-nl/knip](#t-200545508308) · [kornia/kornia](#t-200145693916) · [cobusgreyling/loop-engineering](#t-2001263648864) · [simonw/datasette](#t-200107914493) · [mui/base-ui](#t-200762289766) · [meta/hermes](#t-200154201259) · [QuipNetwork/ethereum-sdk](#t-200967181602) · [hashicorp/terraform-provider-aws](#t-20093444615) · [nicolaka/netshoot](#t-20066426242) · [microsoft/fluentui-system-icons](#t-200263452252) · [47ng/nuqs](#t-200262932920) · [MudBlazor/MudBlazor](#t-200288428676) · [serbanghita/Mobile-Detect](#t-2005627682) · [rolling-scopes/rsschool-app](#t-200134417832) · [anthropics/claude-for-legal](#t-2001217153065) · [apache/cassandra](#t-200206424) · [webdriverio/webdriverio](#t-2002296970) · [apache/seatunnel](#t-20099412308) · [darknessomi/musicbox](#t-20022628919) · [falconry/falcon](#t-2007040500) · [xorbitsai/inference](#t-200653496050) · [miurla/morphic](#t-200782539945) · [kata-containers/kata-containers](#t-200113404957) · [OutlineFoundation/outline-apps](#t-200125118418) · [tsparticles/tsparticles](#t-200238514517) · [Nutlope/aicommits](#t-200601399291) · [evilmartians/lefthook](#t-200169250119) · [ever-co/gauzy](#t-200189829392) · [gosom/google-maps-scraper](#t-200631285104) · [kean/Nuke](#t-20032012751) · [harbor-framework/harbor](#t-2001032170083) · [mediaelement/mediaelement](#t-200802006) · [vudovn/ag-kit](#t-2001134109950) · [stride3d/stride](#t-200136570231) · [arktypeio/arktype](#t-200193156479) · [tabulator-tables/tabulator](#t-20044867148) · [midwayjs/midway](#t-200140669486) · [guardrails-ai/guardrails](#t-200594609262) · [Human-Agent-Society/reef](#t-2001351879111) · [ninenines/cowboy](#t-2001460612) · [lance-format/lance](#t-200511691380) · [Anil-matcha/suparagent](#t-200645381450) · [hathach/tinyusb](#t-2006860771) · [lewis6991/gitsigns.nvim](#t-200305073313) · [wasm-bindgen/wasm-pack](#t-200121253762) · [peetzweg/opendisplay](#t-2001264883757) · [oppia/oppia](#t-20040687563) · [marionettejs/marionette](#t-2002965621)

</details>

<table>
<tr>
<td width="240" valign="top"><a href="https://github.com/firecrawl/firecrawl"><img src="assets/previews/200787076358.png" width="220" alt="firecrawl/firecrawl preview"></a></td>
<td valign="top"><a name="t-200787076358"></a><a href="https://github.com/firecrawl/firecrawl"><b>firecrawl/firecrawl</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 3.1 KB · ⭐ 223,651 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires happy-path and failure E2E tests for API changes, run through a pnpm harness, with environment gating and CI verification via pull request.<br>
<sub><b>For</b>: TypeScript monorepo contributors changing a web scraping API and its workers</sub><br>
<sub><b>Red lines</b>: Do not start the server manually for tests or bypass failing unused-code checks, including pre-existing ones; fix them before committing.</sub><br>
<sub><b>Verify with</b>: <code>pnpm harness pnpm exec vitest run ...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/firecrawl/firecrawl/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/firecrawl/firecrawl/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/stablyai/orca"><img src="assets/previews/2001183888342.png" width="220" alt="stablyai/orca preview"></a></td>
<td valign="top"><a name="t-2001183888342"></a><a href="https://github.com/stablyai/orca"><b>stablyai/orca</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.5 KB · ⭐ 210,004 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires targeted local tests and typechecks via wrapper scripts, one changed-files check before pushing, background-only app launches, and no new tests by default.<br>
<sub><b>For</b>: TypeScript Electron teams running several coding agents on shared desktop machines</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No stealing window focus, raw tsc or vitest runs, full local test suites, skipped Git hooks, .test.tsx files, or real data in screenshots.</sub><br>
<sub><b>Verify with</b>: <code>pnpm check:changed</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/stablyai/orca/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ollama/ollama"><img src="assets/previews/200658928958.png" width="220" alt="ollama/ollama preview"></a></td>
<td valign="top"><a name="t-200658928958"></a><a href="https://github.com/ollama/ollama"><b>ollama/ollama</b></a><br>
<sub>📄 AGENTS.md · Go · 0.3 KB · ⭐ 191,267 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Gives CMake commands for a full build and Go commands for quick iteration against an existing native payload, pointing to the development docs.<br>
<sub><b>For</b>: Contributors building a Go project with native components from source.</sub><br>
<sub><b>Verify with</b>: <code>go build .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ollama/ollama/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/langchain-ai/langchain"><img src="assets/previews/200552661142.png" width="220" alt="langchain-ai/langchain preview"></a></td>
<td valign="top"><a name="t-200552661142"></a><a href="https://github.com/langchain-ai/langchain"><b>langchain-ai/langchain</b></a><br>
<sub>📄 AGENTS.md · Python · 20.6 KB · ⭐ 151,143 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires per-package uv setup, make test and lint gates, mypy type checks, network-free unit tests, stable public APIs and scoped Conventional Commit titles.<br>
<sub><b>For</b>: Contributors to Python monorepos with independently versioned uv packages and public APIs.</sub><br>
<sub><b>Red lines</b>: No breaking public APIs, direct pip, poetry or conda use, network calls in unit tests, unsafe evaluation or deserialization of user input, or unpinned GitHub Actions.</sub><br>
<sub><b>Verify with</b>: <code>uv run --group lint mypy .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/langchain-ai/langchain/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/yangshun/tech-interview-handbook"><img src="assets/previews/20062607227.png" width="220" alt="yangshun/tech-interview-handbook preview"></a></td>
<td valign="top"><a name="t-20062607227"></a><a href="https://github.com/yangshun/tech-interview-handbook"><b>yangshun/tech-interview-handbook</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.1 KB · ⭐ 144,116 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires the Vite+ `vp` CLI for dependencies, dev, build and tests, with format, lint, type and test checks to validate changes.<br>
<sub><b>For</b>: TypeScript web projects using the Vite+ unified toolchain.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No direct pnpm, npm or Yarn use; no separate installs of Vitest, Oxlint, Oxfmt or tsdown; import from vite-plus rather than vite or vitest.</sub><br>
<sub><b>Verify with</b>: <code>vp check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/yangshun/tech-interview-handbook/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vercel/next.js"><img src="assets/previews/20070107786.png" width="220" alt="vercel/next.js preview"></a></td>
<td valign="top"><a name="t-20070107786"></a><a href="https://github.com/vercel/next.js"><b>vercel/next.js</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 33.1 KB · ⭐ 144,012 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets pnpm build, watch, lint and mode-specific test commands for the Next.js monorepo, plus rules for writing tests, pull requests and handling secrets.<br>
<sub><b>For</b>: Contributors using coding agents on the Next.js TypeScript and Rust monorepo</sub><br>
<sub><b>Red lines</b>: No secrets or Vercel-internal details in public content, no `as any` casts, no agent-written fork PR descriptions, no unreviewed PR adoption.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint &amp;&amp; pnpm types</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vercel/next.js/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/PowerToys"><img src="assets/previews/200184456251.png" width="220" alt="microsoft/PowerToys preview"></a></td>
<td valign="top"><a name="t-200184456251"></a><a href="https://github.com/microsoft/PowerToys"><b>microsoft/PowerToys</b></a><br>
<sub>📄 AGENTS.md · C · 8.5 KB · ⭐ 142,878 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires scripted builds with exit code 0 before testing, VS Test Explorer or vstest instead of dotnet test, and human-written pull request descriptions.<br>
<sub><b>For</b>: Contributors using AI agents on Windows C++/C# desktop utilities in PowerToys.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No agent-written visible PR text, no dotnet test, no one-sided IPC/JSON contract changes, no unapproved third-party dependencies, no noisy hot-path logging.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/PowerToys/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/react/react-native"><img src="assets/previews/20029028775.png" width="220" alt="react/react-native preview"></a></td>
<td valign="top"><a name="t-20029028775"></a><a href="https://github.com/react/react-native"><b>react/react-native</b></a><br>
<sub>📄 AGENTS.md · C++ · 10.1 KB · ⭐ 127,228 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Jest or Fantom tests, lint, Flow and format checks, API snapshot regeneration, and OkHttp 3 and 5 compatibility verification for Android networking changes.<br>
<sub><b>For</b>: React Native contributors changing JavaScript, C++, Android or Apple code in the monorepo</sub><br>
<sub><b>Runs on</b>: macOS, iOS, Android</sub><br>
<sub><b>Red lines</b>: No hand-editing generated output, committing install-induced file changes, unrelated refactors or dependency updates, post-OkHttp-3 APIs, or okhttp-urlconnection in main Android sources.</sub><br>
<sub><b>Verify with</b>: <code>yarn lint &amp;&amp; yarn flow-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/react/react-native/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/generative-ai-for-beginners"><img src="assets/previews/200655806940.png" width="220" alt="microsoft/generative-ai-for-beginners preview"></a></td>
<td valign="top"><a name="t-200655806940"></a><a href="https://github.com/microsoft/generative-ai-for-beginners"><b>microsoft/generative-ai-for-beginners</b></a><br>
<sub>📄 AGENTS.md · Jupyter Notebook · 15.8 KB · ⭐ 125,912 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets pytest and Markdown link checks, Azure OpenAI and Foundry model conventions, lesson file naming, and pull request rules for a 21-lesson generative AI course.<br>
<sub><b>For</b>: Contributors maintaining Python and TypeScript generative AI lesson samples and notebooks.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Avoid the retired Azure AI inference SDK, keep credentials out of code and commits, don&#x27;t hand-edit translations, and submit no partial or machine translations.</sub><br>
<sub><b>Verify with</b>: <code>python -m pytest tests/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/generative-ai-for-beginners/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/heygen-com/hyperframes"><img src="assets/previews/2001177402105.png" width="220" alt="heygen-com/hyperframes preview"></a></td>
<td valign="top"><a name="t-2001177402105"></a><a href="https://github.com/heygen-com/hyperframes"><b>heygen-com/hyperframes</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 11.7 KB · ⭐ 113,258 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires bun builds before package tests, oxlint and oxfmt on changed files, composition lint and browser checks, and synchronized updates across skill catalog listings.<br>
<sub><b>For</b>: Contributors to a TypeScript bun monorepo that renders HTML into video</sub><br>
<sub><b>Red lines</b>: No pnpm lockfiles; no installing all skills from inside the checkout; no wall-clock time, unseeded randomness or render-time network fetches; avoid any and type assertions.</sub><br>
<sub><b>Verify with</b>: <code>bun run build &amp;&amp; bun run test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/heygen-com/hyperframes/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/TypeScript"><img src="assets/previews/20020929025.png" width="220" alt="microsoft/TypeScript preview"></a></td>
<td valign="top"><a name="t-20020929025"></a><a href="https://github.com/microsoft/TypeScript"><b>microsoft/TypeScript</b></a><br>
<sub>📄 AGENTS.md · Go · 7.5 KB · ⭐ 112,159 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires a minimal compiler test before each fix or feature, hereby build, test, lint and format tasks, baseline review, and a fixed PR description template.<br>
<sub><b>For</b>: Contributors and coding agents working on the Go-based TypeScript compiler and language server</sub><br>
<sub><b>Red lines</b>: No suggesting tracker issues for users to pick, no unrequested dependency changes, no removing assertions or panics, no timeout wrappers, no change summaries in markdown files.</sub><br>
<sub><b>Verify with</b>: <code>npx hereby test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/TypeScript/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/fatedier/frp"><img src="assets/previews/20048378947.png" width="220" alt="fatedier/frp preview"></a></td>
<td valign="top"><a name="t-20048378947"></a><a href="https://github.com/fatedier/frp"><b>fatedier/frp</b></a><br>
<sub>📄 AGENTS.md · Go · 1.8 KB · ⭐ 111,278 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Lists Make targets for building frps and frpc, unit, end-to-end and benchmark testing, formatting and linting, and points to benchmarking and release runbooks.<br>
<sub><b>For</b>: Contributors and coding agents working on the frp Go codebase.</sub><br>
<sub><b>Verify with</b>: <code>make alltest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/fatedier/frp/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/denoland/deno"><img src="assets/previews/200133442384.png" width="220" alt="denoland/deno preview"></a></td>
<td valign="top"><a name="t-200133442384"></a><a href="https://github.com/denoland/deno"><b>denoland/deno</b></a><br>
<sub>📄 CLAUDE.md · Rust · 11.6 KB · ⭐ 109,073 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires format and lint scripts before commits, runs unit tests only through cargo, and maps the CLI, runtime, extension and spec test directories.<br>
<sub><b>For</b>: Contributors to the Deno Rust runtime and CLI changing code or tests</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: No force pushes to pull requests, no unrelated changes in a PR, and no running unit tests directly with the built binary&#x27;s test command.</sub><br>
<sub><b>Verify with</b>: <code>./tools/format.js &amp;&amp; ./tools/lint.js</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/denoland/deno/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/playwright"><img src="assets/previews/200221981891.png" width="220" alt="microsoft/playwright preview"></a></td>
<td valign="top"><a name="t-200221981891"></a><a href="https://github.com/microsoft/playwright"><b>microsoft/playwright</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 12.1 KB · ⭐ 103,329 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets build, pre-PR lint and per-browser test commands, rules for writing new tests, client/server import boundaries, and commit, push and attribution restrictions.<br>
<sub><b>For</b>: Contributors and coding agents working in Playwright&#x27;s TypeScript monorepo</sub><br>
<sub><b>Red lines</b>: No client/server cross-imports, unrequested pushes, commit amending, agent attribution, or unrequested JavaScript-only APIs. Don&#x27;t add write operations to existing tests.</sub><br>
<sub><b>Verify with</b>: <code>npm run build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/playwright/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/angular/angular"><img src="assets/previews/20024195339.png" width="220" alt="angular/angular preview"></a></td>
<td valign="top"><a name="t-20024195339"></a><a href="https://github.com/angular/angular"><b>angular/angular</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.2 KB · ⭐ 101,548 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pnpm, Bazel test targets, a passing lint before pushes, standalone components, and zoneless async tests that avoid manual change detection.<br>
<sub><b>For</b>: Contributors and agents changing the Angular framework&#x27;s TypeScript source and tests</sub><br>
<sub><b>Red lines</b>: No new NgModules or non-standalone components, even if neighbouring tests use them; no manual change-detection calls in tests.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/angular/angular/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mui/material-ui"><img src="assets/previews/20023083156.png" width="220" alt="mui/material-ui preview"></a></td>
<td valign="top"><a name="t-20023083156"></a><a href="https://github.com/mui/material-ui"><b>mui/material-ui</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 10.9 KB · ⭐ 99,563 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pnpm, sets pre-PR format, lint, typecheck and unit test gates, and specifies demo layout, error message rules and accessibility regression testing.<br>
<sub><b>For</b>: Contributors and agents working on the Material UI pnpm monorepo&#x27;s React components and docs.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No yarn or npm, no changing into package directories for commands, and avoid barrel imports of @mui/material inside packages.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typescript</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mui/material-ui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/Web-Dev-For-Beginners"><img src="assets/previews/200311525798.png" width="220" alt="microsoft/Web-Dev-For-Beginners preview"></a></td>
<td valign="top"><a name="t-200311525798"></a><a href="https://github.com/microsoft/Web-Dev-For-Beginners"><b>microsoft/Web-Dev-For-Beginners</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 4.3 KB · ⭐ 97,352 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps each course project&#x27;s install, run, build and test commands, and requires lint, link checks and applicable tests before pull requests.<br>
<sub><b>For</b>: Maintainers of multi-project JavaScript course repositories with framework-free lessons.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No editing generated translations, committing credentials, deleting lockfiles to fix installs, adding frameworks to core lessons, or publicly exposing credential-backed dev servers.</sub><br>
<sub><b>Verify with</b>: <code>npm run build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/Web-Dev-For-Beginners/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nvm-sh/nvm"><img src="assets/previews/200612230.png" width="220" alt="nvm-sh/nvm preview"></a></td>
<td valign="top"><a name="t-200612230"></a><a href="https://github.com/nvm-sh/nvm"><b>nvm-sh/nvm</b></a><br>
<sub>📄 AGENTS.md · Shell · 22.5 KB · ⭐ 96,619 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires isolated test environments, unit tests for every changed function, cross-shell urchin runs, shellcheck and docs checks for nvm&#x27;s POSIX shell code.<br>
<sub><b>For</b>: Contributors changing portable POSIX shell tools that must run across several shells</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Never test against a live nvm installation; changing existing tests needs maintainer approval; avoid Bash-only features in core code; leave the caller&#x27;s shell unchanged.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nvm-sh/nvm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/astral-sh/uv"><img src="assets/previews/200699532645.png" width="220" alt="astral-sh/uv preview"></a></td>
<td valign="top"><a name="t-200699532645"></a><a href="https://github.com/astral-sh/uv"><b>astral-sh/uv</b></a><br>
<sub>📄 AGENTS.md · Rust · 4.2 KB · ⭐ 93,760 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires focused integration tests with insta snapshots, specific test runs over the full suite, fallible-code handling in Rust, and precise lockfile updates.<br>
<sub><b>For</b>: Contributors to the uv Rust codebase writing tests and code changes.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No release-profile builds unless asked or profiling, no bulk lockfile updates, no pull_request_target workflows or suppressing their lint; avoid panics, unwraps and unsafe code.</sub><br>
<sub><b>Verify with</b>: <code>cargo xwin clippy</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/astral-sh/uv/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rtk-ai/rtk"><img src="assets/previews/2001139971460.png" width="220" alt="rtk-ai/rtk preview"></a></td>
<td valign="top"><a name="t-2001139971460"></a><a href="https://github.com/rtk-ai/rtk"><b>rtk-ai/rtk</b></a><br>
<sub>📄 CLAUDE.md · Rust · 9.4 KB · ⭐ 91,027 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires formatting, Clippy and tests to pass before commits, with separate handling for the proxy workspace and startup checks for filter changes.<br>
<sub><b>For</b>: Contributors to a Rust CLI proxy that compresses command output for LLMs.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unwrap in production, no async in the CLI, no Clippy warnings, no unchecked commits, no skipping or reordering plan steps without asking.</sub><br>
<sub><b>Verify with</b>: <code>cargo fmt --all &amp;&amp; cargo clippy --all-targets &amp;&amp; cargo test --all</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rtk-ai/rtk/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sveltejs/svelte"><img src="assets/previews/20074293321.png" width="220" alt="sveltejs/svelte preview"></a></td>
<td valign="top"><a name="t-20074293321"></a><a href="https://github.com/sveltejs/svelte"><b>sveltejs/svelte</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 4.3 KB · ⭐ 90,329 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires the full test suite before any PR, sets pnpm test, typecheck and lint commands, changeset files for user-facing changes, and Svelte test-sample conventions.<br>
<sub><b>For</b>: Contributors and coding agents working in the Svelte compiler and runtime monorepo.</sub><br>
<sub><b>Red lines</b>: No PR without a full test run; no prettier; avoid root-level typecheck and listing all remotes or branches; keep test-plan checklists out of PR comments.</sub><br>
<sub><b>Verify with</b>: <code>pnpm --filter svelte check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sveltejs/svelte/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/ai-agents-for-beginners"><img src="assets/previews/200895508656.png" width="220" alt="microsoft/ai-agents-for-beginners preview"></a></td>
<td valign="top"><a name="t-200895508656"></a><a href="https://github.com/microsoft/ai-agents-for-beginners"><b>microsoft/ai-agents-for-beginners</b></a><br>
<sub>📄 AGENTS.md · Jupyter Notebook · 11.3 KB · ⭐ 84,030 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Python 3.12 setup, manual notebook execution checks, smoke tests for hosted agents, lesson folder layout, and pull request title and file rules.<br>
<sub><b>For</b>: Contributors to Python notebook courses using Microsoft Agent Framework and Foundry.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: Do not commit environment secret files, virtual environment or cache folders; remove temporary files and backup notebooks before submitting.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/ai-agents-for-beginners/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/headroomlabs-ai/headroom"><img src="assets/previews/2001129940957.png" width="220" alt="headroomlabs-ai/headroom preview"></a></td>
<td valign="top"><a name="t-2001129940957"></a><a href="https://github.com/headroomlabs-ai/headroom"><b>headroomlabs-ai/headroom</b></a><br>
<sub>📄 AGENTS.md · Python · 3.4 KB · ⭐ 82,538 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Ruff, pytest and Rust prechecks, Conventional Commits, failing-first bug tests, proof of real behavior on external PRs, and synced version files.<br>
<sub><b>For</b>: Contributors to a Python, Rust and TypeScript context-compression library.</sub><br>
<sub><b>Red lines</b>: No hand edits to the changelog, no content in the unpublished wiki or Pages branch, no savings claims beyond the measured table.</sub><br>
<sub><b>Verify with</b>: <code>uv run ruff check .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/headroomlabs-ai/headroom/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/usestrix/strix"><img src="assets/previews/2001032808806.png" width="220" alt="usestrix/strix preview"></a></td>
<td valign="top"><a name="t-2001032808806"></a><a href="https://github.com/usestrix/strix"><b>usestrix/strix</b></a><br>
<sub>📄 AGENTS.md · Python · 7.2 KB · ⭐ 81,994 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Python 3.12+ with uv, one make target for ruff, mypy and bandit, pytest tests, and maps the strix package directories.<br>
<sub><b>For</b>: Python contributors to Strix, and agents running its security scans.</sub><br>
<sub><b>Red lines</b>: Scan only targets the user is authorised to test; run CLI scans headless; billing top-ups need explicit approval.</sub><br>
<sub><b>Verify with</b>: <code>make check-all &amp;&amp; uv run pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/usestrix/strix/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/abi/screenshot-to-code"><img src="assets/previews/200718741813.png" width="220" alt="abi/screenshot-to-code preview"></a></td>
<td valign="top"><a name="t-200718741813"></a><a href="https://github.com/abi/screenshot-to-code"><b>abi/screenshot-to-code</b></a><br>
<sub>📄 AGENTS.md · Python · 3.3 KB · ⭐ 81,929 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires backend pytest and pyright after every code change, frontend lint for frontend work, and Poetry for all Python commands.<br>
<sub><b>For</b>: FastAPI and Vite/React developers needing test and type-check gates.</sub><br>
<sub><b>Red lines</b>: No new pyright warnings in changed files. Multi-line prompts should preferably use triple-quoted strings rather than concatenated fragments.</sub><br>
<sub><b>Verify with</b>: <code>cd backend &amp;&amp; poetry run pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/abi/screenshot-to-code/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/hindsightai/hindsight"><img src="assets/previews/2001086419061.png" width="220" alt="hindsightai/hindsight preview"></a></td>
<td valign="top"><a name="t-2001086419061"></a><a href="https://github.com/hindsightai/hindsight"><b>hindsightai/hindsight</b></a><br>
<sub>📄 CLAUDE.md · Python · 26.1 KB · ⭐ 76,191 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires lint runs, code review before pushing, real-LLM judge tests for model behaviour, dual-dialect Alembic migrations, and tests plus CI jobs for new integrations.<br>
<sub><b>For</b>: Contributors to a Python, Next.js and Rust agent-memory monorepo.</sub><br>
<sub><b>Red lines</b>: No hand edits to generated docs or skills, no new GitHub labels, no Unreleased changelog entries, no cross-bank data leakage, no pushing with unresolved must-fix issues.</sub><br>
<sub><b>Verify with</b>: <code>cd hindsight-api-slim &amp;&amp; uv run pytest tests/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/hindsightai/hindsight/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nektos/act"><img src="assets/previews/200163883279.png" width="220" alt="nektos/act preview"></a></td>
<td valign="top"><a name="t-200163883279"></a><a href="https://github.com/nektos/act"><b>nektos/act</b></a><br>
<sub>📄 AGENTS.md · Go · 6.0 KB · ⭐ 73,001 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets make targets, Docker-free short tests versus integration tests, golangci-lint import and complexity rules, and a map of the planner-runner-executor layers.<br>
<sub><b>For</b>: Go contributors to a Docker-based local GitHub Actions runner</sub><br>
<sub><b>Red lines</b>: No hand-editing the generated protobuf file; no github.com/pkg/errors, standard log or gotest.tools; cyclomatic complexity capped at 20.</sub><br>
<sub><b>Verify with</b>: <code>make test-fast</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nektos/act/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cline/cline"><img src="assets/previews/200824874689.png" width="220" alt="cline/cline preview"></a></td>
<td valign="top"><a name="t-200824874689"></a><a href="https://github.com/cline/cline"><b>cline/cline</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.3 KB · ⭐ 72,333 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Bun over npm, yarn or pnpm, rebuilding SDK packages before CLI or SDK tests, and sets build and test commands for CLI, VS Code and desktop apps.<br>
<sub><b>For</b>: Contributors and cloud agents working on a Bun-based TypeScript monorepo with VS Code extension.</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No npm, yarn or pnpm. No changeset files or per-PR changelog entries; release notes are written at release time.</sub><br>
<sub><b>Verify with</b>: <code>bun run build:sdk</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cline/cline/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/warpdotdev/warp"><img src="assets/previews/200384219990.png" width="220" alt="warpdotdev/warp preview"></a></td>
<td valign="top"><a name="t-200384219990"></a><a href="https://github.com/warpdotdev/warp"><b>warpdotdev/warp</b></a><br>
<sub>📄 AGENTS.md · Rust · 19.3 KB · ⭐ 66,422 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets an ordered validation sequence of targeted nextest, Clippy and formatting, maps GUI and TUI crates, and warns about terminal model lock deadlocks.<br>
<sub><b>For</b>: Contributors and coding agents on a large Rust workspace with GUI and terminal front-ends.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: No full presubmit unless requested, no public disclosure of unpatched vulnerabilities, avoid wildcard match arms and nested terminal model locks.</sub><br>
<sub><b>Verify with</b>: <code>cargo nextest run --no-fail-fast --workspace</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/warpdotdev/warp/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ghostty-org/ghostty"><img src="assets/previews/200475553026.png" width="220" alt="ghostty-org/ghostty preview"></a></td>
<td valign="top"><a name="t-200475553026"></a><a href="https://github.com/ghostty-org/ghostty"><b>ghostty-org/ghostty</b></a><br>
<sub>📄 AGENTS.md · Zig · 1.4 KB · ⭐ 65,448 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Zig build, filtered test and formatting commands, separate libghostty-vt build and test steps, and a sentinel rule for its public C enums.<br>
<sub><b>For</b>: Contributors using agents on a Zig terminal core with Swift and GTK apps</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: Agents must never open issues or pull requests; if asked, they are told to add a self-deprecating note file to the diff instead.</sub><br>
<sub><b>Verify with</b>: <code>zig build test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ghostty-org/ghostty/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/makeplane/plane"><img src="assets/previews/200568098118.png" width="220" alt="makeplane/plane preview"></a></td>
<td valign="top"><a name="t-200568098118"></a><a href="https://github.com/makeplane/plane"><b>makeplane/plane</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.5 KB · ⭐ 64,647 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets pnpm check gates, Dockerised pytest runs, uv dependency pinning, migration lockfile rules, translation key and hardcoded-string checks, and PRs against preview.<br>
<sub><b>For</b>: Contributors to a TypeScript pnpm monorepo with a Django API backend.</sub><br>
<sub><b>Red lines</b>: No hand-editing the migration lockfile, no new hardcoded user-facing strings, no exact uv sync inside dev or test containers.</sub><br>
<sub><b>Verify with</b>: <code>pnpm check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/makeplane/plane/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/boykopovar/AnyPS5"><img src="assets/previews/2001322250666.png" width="220" alt="boykopovar/AnyPS5 preview"></a></td>
<td valign="top"><a name="t-2001322250666"></a><a href="https://github.com/boykopovar/AnyPS5"><b>boykopovar/AnyPS5</b></a><br>
<sub>📄 AGENTS.md · C++ · 4.5 KB · ⭐ 64,025 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires convention and PR-overlap checks, import audits on Linux and Windows, Vulkan validation comparisons for graphics changes, and explicit failures for unimplemented exports.<br>
<sub><b>For</b>: C++/CMake contributors reimplementing PS5 system libraries for native Linux or Windows programs</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: No code comments beyond narrow exceptions, no faked success returns, no title-specific special cases, no copied third-party sources, no stray added files.</sub><br>
<sub><b>Verify with</b>: <code>python3 tools/check_conventions.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/boykopovar/AnyPS5/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/K-Dense-AI/scientific-agent-skills"><img src="assets/previews/2001079456184.png" width="220" alt="K-Dense-AI/scientific-agent-skills preview"></a></td>
<td valign="top"><a name="t-2001079456184"></a><a href="https://github.com/K-Dense-AI/scientific-agent-skills"><b>K-Dense-AI/scientific-agent-skills</b></a><br>
<sub>📄 AGENTS.md · Python · 18.1 KB · ⭐ 61,625 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires spec validation, security scans, per-skill pytest processes, versioned frontmatter and test suites outside skill directories for scientific Agent Skills.<br>
<sub><b>For</b>: Contributors to Python-based scientific Agent Skills collections using uv.</sub><br>
<sub><b>Red lines</b>: No secrets or private data, no tests or diagrams inside skill folders, no extra top-level frontmatter fields, no out-of-scope general-purpose skills.</sub><br>
<sub><b>Verify with</b>: <code>uv run --with pytest python -m pytest tests/_meta -q</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/K-Dense-AI/scientific-agent-skills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rails/rails"><img src="assets/previews/2008514.png" width="220" alt="rails/rails preview"></a></td>
<td valign="top"><a name="t-2008514"></a><a href="https://github.com/rails/rails"><b>rails/rails</b></a><br>
<sub>📄 AGENTS.md · Ruby · 7.1 KB · ⭐ 59,190 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires per-component Minitest runs, per-adapter Active Record tests, RuboCop, CHANGELOG entries for feature changes, and new behavior gated by versioned configuration defaults.<br>
<sub><b>For</b>: Contributors and coding agents changing the Ruby on Rails framework monorepo</sub><br>
<sub><b>Red lines</b>: Avoid manual set-and-restore of config in tests, RSpec-style spec directories, doc comments on private methods, RDoc markup, and changelog entries for refactors or minor fixes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rails/rails/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/FuelLabs/fuel-core"><img src="assets/previews/200290882787.png" width="220" alt="FuelLabs/fuel-core preview"></a></td>
<td valign="top"><a name="t-200290882787"></a><a href="https://github.com/FuelLabs/fuel-core"><b>FuelLabs/fuel-core</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.0 KB · ⭐ 56,699 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Rust changes to be formatted and checked with CI&#x27;s pinned nightly rustfmt, and recommends Clippy with warnings treated as errors.<br>
<sub><b>For</b>: Contributors and coding agents working on the fuel-core Rust workspace.</sub><br>
<sub><b>Red lines</b>: Forbids formatting with the stable toolchain pinned by the repository, since it ignores nightly-only options and can rewrite hundreds of files.</sub><br>
<sub><b>Verify with</b>: <code>cargo +nightly-2025-09-28 fmt --all -- --check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/FuelLabs/fuel-core/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/WerWolv/ImHex"><img src="assets/previews/200311683390.png" width="220" alt="WerWolv/ImHex preview"></a></td>
<td valign="top"><a name="t-200311683390"></a><a href="https://github.com/WerWolv/ImHex"><b>WerWolv/ImHex</b></a><br>
<sub>📄 AGENTS.md · C++ · 0.4 KB · ⭐ 56,437 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Advises a minimal CMake build with only the builtin, fonts and ui plugins, and requires AI disclosure footers on agent-written GitHub interactions.<br>
<sub><b>For</b>: Agents and contributors working on ImHex, a C++ project built with CMake.</sub><br>
<sub><b>Red lines</b>: Agent-written comments, issues and pull requests must not go unlabelled; each needs a footer stating AI wrote it.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/WerWolv/ImHex/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/justjavac/wechat-miniapp-radar"><img src="assets/previews/20068957920.png" width="220" alt="justjavac/wechat-miniapp-radar preview"></a></td>
<td valign="top"><a name="t-20068957920"></a><a href="https://github.com/justjavac/wechat-miniapp-radar"><b>justjavac/wechat-miniapp-radar</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.5 KB · ⭐ 51,120 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires regenerating committed data files after editing the resource YAML, sets npm check gates, and forbids runtime logic that depends on local disk.<br>
<sub><b>For</b>: Next.js and TypeScript maintainers deploying a data-driven resource site to EdgeOne.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No direct pushes to main, no new runtime reliance on local disk, and no development, deployment or operations details in the README.</sub><br>
<sub><b>Verify with</b>: <code>npm run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/justjavac/wechat-miniapp-radar/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/JuliaLang/julia"><img src="assets/previews/2001644196.png" width="220" alt="JuliaLang/julia preview"></a></td>
<td valign="top"><a name="t-2001644196"></a><a href="https://github.com/JuliaLang/julia"><b>JuliaLang/julia</b></a><br>
<sub>📄 AGENTS.md · Julia · 6.6 KB · ⭐ 49,345 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires rebuilding after runtime changes, Clang static analysis for C/C++ edits, LLVM pass tests, and an Assisted-by trailer on agent commits.<br>
<sub><b>For</b>: Contributors using AI agents on Julia&#x27;s runtime, compiler, Base or stdlib.</sub><br>
<sub><b>Red lines</b>: No PRs or comments without explicit user permission, no co-author trailers for tools, no direct C runtime calls where wrappers exist.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/JuliaLang/julia/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/omacom/omarchy"><img src="assets/previews/200994093166.png" width="220" alt="omacom/omarchy preview"></a></td>
<td valign="top"><a name="t-200994093166"></a><a href="https://github.com/omacom/omarchy"><b>omacom/omarchy</b></a><br>
<sub>📄 AGENTS.md · Shell · 19.1 KB · ⭐ 48,984 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires focused shell tests run through headless runners, sets rules for when tests are worth adding, and fixes Bash style, command naming and platform naming.<br>
<sub><b>For</b>: Contributors to Omarchy&#x27;s Bash commands, Quickshell desktop and x86/ARM Linux setup scripts</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No test windows on the live desktop, no piping test output through filters, no new menu aliases, no moving existing keybindings, no invented platform names.</sub><br>
<sub><b>Verify with</b>: <code>./test/all</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/omacom/omarchy/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/exo-explore/exo"><img src="assets/previews/200819554665.png" width="220" alt="exo-explore/exo preview"></a></td>
<td valign="top"><a name="t-200819554665"></a><a href="https://github.com/exo-explore/exo"><b>exo-explore/exo</b></a><br>
<sub>📄 AGENTS.md · Python · 6.8 KB · ⭐ 48,949 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires strict type checks, linting, Nix formatting and tests before commits, and maps the node components, pub/sub topics and event-sourced state.<br>
<sub><b>For</b>: Contributors to a Python, Rust and Svelte distributed AI inference system.</sub><br>
<sub><b>Red lines</b>: Never bypass the type checker, never assume a node has seen every session event, and catch exceptions only where they can be handled meaningfully.</sub><br>
<sub><b>Verify with</b>: <code>uv run basedpyright &amp;&amp; uv run ruff check &amp;&amp; nix fmt &amp;&amp; uv run pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/exo-explore/exo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/streamlit/streamlit"><img src="assets/previews/200204086862.png" width="220" alt="streamlit/streamlit preview"></a></td>
<td valign="top"><a name="t-200204086862"></a><a href="https://github.com/streamlit/streamlit"><b>streamlit/streamlit</b></a><br>
<sub>📄 AGENTS.md · Python · 10.2 KB · ⭐ 46,954 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires make targets and uv run for Python work, make-based E2E runs, unit and E2E tests for features, and element logic kept out of shared code.<br>
<sub><b>For</b>: Contributors to a Python and React library with protobuf-linked backend and frontend.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No hand-editing or hand-merging the uv lockfile, no direct pytest on E2E tests, and no version floors in root dev dependency groups.</sub><br>
<sub><b>Verify with</b>: <code>make check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/streamlit/streamlit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Leaflet/Leaflet"><img src="assets/previews/200931135.png" width="220" alt="Leaflet/Leaflet preview"></a></td>
<td valign="top"><a name="t-200931135"></a><a href="https://github.com/Leaflet/Leaflet"><b>Leaflet/Leaflet</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 1.6 KB · ⭐ 46,119 · 🕒 Rules as of 2026-12-28 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Requires lint, typecheck and relevant specs before finishing, plus docs lint for public API changes, and favors small changes with minimal new API.<br>
<sub><b>For</b>: Contributors to a JavaScript mapping library using ES modules and JSDoc types</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: Keep core changes minimal and justified by real user needs; read the contributing guide before touching docs, changelog or releases.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint &amp;&amp; npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Leaflet/Leaflet/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ColorlibHQ/AdminLTE"><img src="assets/previews/20015428480.png" width="220" alt="ColorlibHQ/AdminLTE preview"></a></td>
<td valign="top"><a name="t-20015428480"></a><a href="https://github.com/ColorlibHQ/AdminLTE"><b>ColorlibHQ/AdminLTE</b></a><br>
<sub>📄 AGENTS.md · Astro · 2.9 KB · ⭐ 45,717 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires lint, Vitest and, for UI changes, accessibility and browser checks; maps TypeScript, Sass and Astro source directories and sets commit and PR conventions.<br>
<sub><b>For</b>: Contributors to a Bootstrap 5 dashboard template using TypeScript, Sass and Astro</sub><br>
<sub><b>Red lines</b>: Edit sources rather than generated output, keep compiled distribution changes out of contributor PRs, and fail on serious or critical accessibility violations.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ColorlibHQ/AdminLTE/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/SunshineStream/Sunshine"><img src="assets/previews/200438803890.png" width="220" alt="SunshineStream/Sunshine preview"></a></td>
<td valign="top"><a name="t-200438803890"></a><a href="https://github.com/SunshineStream/Sunshine"><b>SunshineStream/Sunshine</b></a><br>
<sub>📄 AGENTS.md · C++ · 5.4 KB · ⭐ 45,386 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires gtest regression tests through a shared header, targeting full coverage of changed code, plus Doxygen documentation and clang-format compliance.<br>
<sub><b>For</b>: C++ contributors to Sunshine, including Windows MSYS2 UCRT64 builds</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No direct GoogleTest includes, non-English localization edits, decorative separator comments, or dedicated build-system test projects.</sub><br>
<sub><b>Verify with</b>: <code>uv run --locked lb-update-clang-format</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/SunshineStream/Sunshine/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ccxt/ccxt"><img src="assets/previews/20091253698.png" width="220" alt="ccxt/ccxt preview"></a></td>
<td valign="top"><a name="t-20091253698"></a><a href="https://github.com/ccxt/ccxt"><b>ccxt/ccxt</b></a><br>
<sub>📄 CLAUDE.md · Python · 41.6 KB · ⭐ 45,359 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires editing TypeScript sources only, then linting, transpiling to other languages and testing, with a 25 USD live-trade cap and no live withdrawals.<br>
<sub><b>For</b>: Contributors and agents changing exchange code in a multi-language transpiled trading library</sub><br>
<sub><b>Red lines</b>: No editing generated files, no live withdrawals, no live trade of 25 USD or more, no real secrets in the committed keys file.</sub><br>
<sub><b>Verify with</b>: <code>npm run tsBuild &amp;&amp; npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ccxt/ccxt/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pyenv/pyenv"><img src="assets/previews/2005625464.png" width="220" alt="pyenv/pyenv preview"></a></td>
<td valign="top"><a name="t-2005625464"></a><a href="https://github.com/pyenv/pyenv"><b>pyenv/pyenv</b></a><br>
<sub>📄 AGENTS.md · Shell · 1.1 KB · ⭐ 45,200 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires the full test suite before submitting, warns of Bash 3.2 compatibility, and sets per-file test runs and commit subject style.<br>
<sub><b>For</b>: Contributors to pyenv, a shell tool that must keep working on Bash 3.2.</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: Leave CI workflows and the Makefile alone unless the change needs them; do not set the test file filter for full or Docker test runs.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pyenv/pyenv/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/spark"><img src="assets/previews/20017165658.png" width="220" alt="apache/spark preview"></a></td>
<td valign="top"><a name="t-20017165658"></a><a href="https://github.com/apache/spark"><b>apache/spark</b></a><br>
<sub>📄 AGENTS.md · Scala · 6.9 KB · ⭐ 44,847 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires narrow SBT compile and test runs, config-pinned tests, regenerated SQL golden files, license headers, and user approval before pushes or PRs.<br>
<sub><b>For</b>: Contributors to Apache Spark using coding agents on Scala, Java or Python changes.</sub><br>
<sub><b>Red lines</b>: No weakening failing tests, hand-editing golden outputs, pushing to upstream, or unrequested force pushes or amends; external actions need user approval.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/spark/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lightpanda-io/browser"><img src="assets/previews/200598667202.png" width="220" alt="lightpanda-io/browser preview"></a></td>
<td valign="top"><a name="t-200598667202"></a><a href="https://github.com/lightpanda-io/browser"><b>lightpanda-io/browser</b></a><br>
<sub>📄 AGENTS.md · Zig · 2.5 KB · ⭐ 43,824 · 🕒 Rules as of 2026-12-26 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires leak-free, order-independent Zig tests run through make, CI-matching formatting, and handles instead of stored frame or context pointers in long-lived objects.<br>
<sub><b>For</b>: Contributors to a Zig browser engine embedding V8 with C and Rust dependencies</sub><br>
<sub><b>Red lines</b>: No leaked allocations in tests, no reliance on test execution order, no fixed file paths in tests, no stored frame or context pointers in long-lived objects.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lightpanda-io/browser/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/agno-agi/agno"><img src="assets/previews/200488641606.png" width="220" alt="agno-agi/agno preview"></a></td>
<td valign="top"><a name="t-200488641606"></a><a href="https://github.com/agno-agi/agno"><b>agno-agi/agno</b></a><br>
<sub>📄 CLAUDE.md · Python · 8.3 KB · ⭐ 43,616 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires format and validate scripts plus targeted tests before pushing, logged cookbook test results, sync and async public methods, and fixed PR title formats.<br>
<sub><b>For</b>: Python agent-framework contributors maintaining library code and runnable cookbook examples.</sub><br>
<sub><b>Red lines</b>: No agent creation in loops, no private spec references in code, no emojis in examples, no older OpenAI chat class or gpt-4o models in cookbooks.</sub><br>
<sub><b>Verify with</b>: <code>./scripts/validate.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/agno-agi/agno/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lfnovo/open-notebook"><img src="assets/previews/200876286167.png" width="220" alt="lfnovo/open-notebook preview"></a></td>
<td valign="top"><a name="t-200876286167"></a><a href="https://github.com/lfnovo/open-notebook"><b>lfnovo/open-notebook</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.0 KB · ⭐ 43,196 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires ruff, mypy, pytest and frontend lint, coverage and build in CI, a fixed service startup order, async-only calls and changelog entries.<br>
<sub><b>For</b>: Contributors to a FastAPI, Next.js and SurrealDB AI research app</sub><br>
<sub><b>Red lines</b>: No synchronous database access, committed secrets, duplicate changelog sections, assumptions of production-grade auth, or release and triage workflows without the maintainer profile.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest tests/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lfnovo/open-notebook/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nushell/nushell"><img src="assets/previews/200186024298.png" width="220" alt="nushell/nushell preview"></a></td>
<td valign="top"><a name="t-200186024298"></a><a href="https://github.com/nushell/nushell"><b>nushell/nushell</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.3 KB · ⭐ 41,401 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires formatting, CI-matching clippy and typo checks before handoff, explains integration test targets, and bans unwrap outside tests and panics on user input.<br>
<sub><b>For</b>: Rust contributors using AI agents on Nushell&#x27;s multi-crate shell workspace.</sub><br>
<sub><b>Red lines</b>: No unapproved commits or pushes, agent-created issues or PRs, nightly features, GPL dependencies, git dependencies in PRs, concurrent cargo runs, or cleaning build artifacts.</sub><br>
<sub><b>Verify with</b>: <code>cargo fmt --all</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nushell/nushell/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gofiber/fiber"><img src="assets/previews/200234231371.png" width="220" alt="gofiber/fiber preview"></a></td>
<td valign="top"><a name="t-200234231371"></a><a href="https://github.com/gofiber/fiber"><b>gofiber/fiber</b></a><br>
<sub>📄 AGENTS.md · Go · 8.2 KB · ⭐ 41,189 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires parallel Go tests using shared helpers and fakes, strict errcheck linting, and passing audit, generate, format, lint and test targets before pull requests.<br>
<sub><b>For</b>: Contributors and agents working on the Fiber Go web framework</sub><br>
<sub><b>Red lines</b>: No discarding type assertions or errors with blank identifiers, no hand-written storage fakes, no new legacy test exemption markers.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gofiber/fiber/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/halo-dev/halo"><img src="assets/previews/200126178683.png" width="220" alt="halo-dev/halo preview"></a></td>
<td valign="top"><a name="t-200126178683"></a><a href="https://github.com/halo-dev/halo"><b>halo-dev/halo</b></a><br>
<sub>📄 AGENTS.md · Java · 2.0 KB · ⭐ 40,847 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets Gradle and pnpm build, format, test and typecheck commands, maps backend, API and frontend modules, and requires regenerating the API client after contract changes.<br>
<sub><b>For</b>: Full-stack teams on Java 21 Spring WebFlux backends with Vue 3 frontends.</sub><br>
<sub><b>Red lines</b>: No hand-editing the generated API client, hard-coded versions, bulk staging, committed secrets or blocking reactive I/O; ask before API, dependency, migration, security or CI changes.</sub><br>
<sub><b>Verify with</b>: <code>pnpm -C ui typecheck &amp;&amp; pnpm -C ui lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/halo-dev/halo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sgl-project/sglang"><img src="assets/previews/200740303686.png" width="220" alt="sgl-project/sglang preview"></a></td>
<td valign="top"><a name="t-200740303686"></a><a href="https://github.com/sgl-project/sglang"><b>sgl-project/sglang</b></a><br>
<sub>📄 AGENTS.md · Python · 3.0 KB · ⭐ 40,172 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires pre-commit on changed files, defaults to adding no new unit tests, and sets Python rules on msgspec structs and batch-object mutation.<br>
<sub><b>For</b>: SGLang contributors changing Python serving code, tests, kernels or model evaluations.</sub><br>
<sub><b>Red lines</b>: No dataclasses, defensive attribute checks, hardware-specific logic or fake module stubs in base CPU tests, or mock-only assertions, source scans or process spawning in CPU CI.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sgl-project/sglang/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/Data-Science-For-Beginners"><img src="assets/previews/200344191198.png" width="220" alt="microsoft/Data-Science-For-Beginners preview"></a></td>
<td valign="top"><a name="t-200344191198"></a><a href="https://github.com/microsoft/Data-Science-For-Beginners"><b>microsoft/Data-Science-For-Beginners</b></a><br>
<sub>📄 AGENTS.md · Jupyter Notebook · 19.0 KB · ⭐ 38,491 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires quiz lint, tests and builds, fresh-kernel notebook execution, Markdown and spreadsheet checks, and treats blocked or skipped runtimes as not passing.<br>
<sub><b>For</b>: Maintainers of Jupyter and Vue curriculum repos with translations and Azure lessons</sub><br>
<sub><b>Red lines</b>: Don&#x27;t edit generated translations in English work, solve learner TODOs, commit credentials or outputs, use unauthorized Azure resources, or weaken authentication to pass tests.</sub><br>
<sub><b>Verify with</b>: <code>npm run test:english</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/Data-Science-For-Beginners/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vlang/v"><img src="assets/previews/200169677297.png" width="220" alt="vlang/v preview"></a></td>
<td valign="top"><a name="t-200169677297"></a><a href="https://github.com/vlang/v"><b>vlang/v</b></a><br>
<sub>📄 AGENTS.md · V · 11.3 KB · ⭐ 38,308 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires building a separate ./vnew compiler, running scope-specific tests and formatting checks, and guarding compiler efficiency in V compiler and standard library changes.<br>
<sub><b>For</b>: Contributors and agents working on the V compiler, standard library and tools</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No self-rebuilding over the working compiler, hiding test failures, or parsing C headers; ask before force pushes, large refactors, the full test suite, or editing CI.</sub><br>
<sub><b>Verify with</b>: <code>./vnew -silent test vlib/v/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vlang/v/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mukul975/Anthropic-Cybersecurity-Skills"><img src="assets/previews/2001166506614.png" width="220" alt="mukul975/Anthropic-Cybersecurity-Skills preview"></a></td>
<td valign="top"><a name="t-2001166506614"></a><a href="https://github.com/mukul975/Anthropic-Cybersecurity-Skills"><b>mukul975/Anthropic-Cybersecurity-Skills</b></a><br>
<sub>📄 AGENTS.md · Python · 2.4 KB · ⭐ 38,098 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires five validation, indexing and lint scripts after any skill change, a flat skills directory layout, and a four-part description format.<br>
<sub><b>For</b>: Contributors maintaining an agent skill library with Python validators in CI.</sub><br>
<sub><b>Red lines</b>: No nesting skills by domain, regex frontmatter parsers, hand edits to the generated index, placeholders, invented endpoints or CVEs, or guessed framework IDs.</sub><br>
<sub><b>Verify with</b>: <code>python tools/validate-skill.py --all</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mukul975/Anthropic-Cybersecurity-Skills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/veggiemonk/awesome-docker"><img src="assets/previews/20024297122.png" width="220" alt="veggiemonk/awesome-docker preview"></a></td>
<td valign="top"><a name="t-20024297122"></a><a href="https://github.com/veggiemonk/awesome-docker"><b>veggiemonk/awesome-docker</b></a><br>
<sub>📄 AGENTS.md · 2.7 KB · ⭐ 37,419 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Make-based Go tests, README lint and link checks, maps CLI packages, and sets entry rules for a curated Docker list.<br>
<sub><b>For</b>: Contributors to a curated Docker list maintained with a Go CLI</sub><br>
<sub><b>Red lines</b>: Entries must be built for Docker, not merely use it; one link each; no duplicate or redirect variants; remove archived or deprecated projects.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/veggiemonk/awesome-docker/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lerna/lerna"><img src="assets/previews/20047394776.png" width="220" alt="lerna/lerna preview"></a></td>
<td valign="top"><a name="t-20047394776"></a><a href="https://github.com/lerna/lerna"><b>lerna/lerna</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 9.8 KB · ⭐ 36,020 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires format, lint, unit and integration checks, runs end-to-end tests only after those and the build pass, and pins the Node version from package.json.<br>
<sub><b>For</b>: Contributors to Lerna&#x27;s TypeScript monorepo using npm, Nx and Vitest</sub><br>
<sub><b>Red lines</b>: Never run versioning or publishing commands; use npm rather than pnpm or yarn; test-only changes must not use fix or feat commit types.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lerna/lerna/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/lerna/lerna/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/netty/netty"><img src="assets/previews/2001064563.png" width="220" alt="netty/netty preview"></a></td>
<td valign="top"><a name="t-2001064563"></a><a href="https://github.com/netty/netty"><b>netty/netty</b></a><br>
<sub>📄 AGENTS.md · Java · 3.9 KB · ⭐ 35,079 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets Maven build, checkstyle, revapi and buffer-leak checks, per-branch Java baselines, regression-test requirements and input-validation rules for security-sensitive changes.<br>
<sub><b>For</b>: Java and C contributors to Netty working across maintenance and development branches.</sub><br>
<sub><b>Red lines</b>: Don&#x27;t weaken validation to pass tests; avoid new mocking, test sleeps and elapsed-time assertions; only bug fixes go to 4.1; agents draft only trivial PR text.</sub><br>
<sub><b>Verify with</b>: <code>./mvnw verify -DskipTests</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/netty/netty/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tinygrad/tinygrad"><img src="assets/previews/200305144746.png" width="220" alt="tinygrad/tinygrad preview"></a></td>
<td valign="top"><a name="t-200305144746"></a><a href="https://github.com/tinygrad/tinygrad"><b>tinygrad/tinygrad</b></a><br>
<sub>📄 AGENTS.md · Python · 0.5 KB · ⭐ 34,308 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets parallel pytest, mypy and ruff commands, points to profiling docs, bans commit amending, and warns against loading unneeded GPU kernel modules.<br>
<sub><b>For</b>: Python contributors to tinygrad, including AMD and NVIDIA GPU driver work</sub><br>
<sub><b>Red lines</b>: Do not amend commits; add a new one where amending would need a force push. Do not insert unneeded GPU kernel modules.</sub><br>
<sub><b>Verify with</b>: <code>python -m mypy tinygrad/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tinygrad/tinygrad/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/qier222/YesPlayMusic"><img src="assets/previews/200302603001.png" width="220" alt="qier222/YesPlayMusic preview"></a></td>
<td valign="top"><a name="t-200302603001"></a><a href="https://github.com/qier222/YesPlayMusic"><b>qier222/YesPlayMusic</b></a><br>
<sub>📄 AGENTS.md · Go · 3.7 KB · ⭐ 34,185 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Go vet, race tests and cross-platform compiles, plus rules for plugin source code, localisation, linear Git history and Conventional Commits.<br>
<sub><b>For</b>: Contributors to a Go desktop music player with plugins and many locales.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No merge commits, hardcoded UI strings, silent locale fallbacks, hand-concatenated date or number formatting, or layouts sized to Chinese text.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/qier222/YesPlayMusic/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/telegramdesktop/tdesktop"><img src="assets/previews/20019374812.png" width="220" alt="telegramdesktop/tdesktop preview"></a></td>
<td valign="top"><a name="t-20019374812"></a><a href="https://github.com/telegramdesktop/tdesktop"><b>telegramdesktop/tdesktop</b></a><br>
<sub>📄 AGENTS.md · C++ · 29.3 KB · ⭐ 34,023 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires a build-reservation wait before Debug builds, forbids Xcode cleans on macOS, and sets commit format, serialization order and API callback lifetime rules.<br>
<sub><b>For</b>: C++/Qt contributors to Telegram Desktop using coding agents on Windows, macOS or Linux.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No Xcode cleans of the build tree, debug code in production files, unrequested CI pushes, AI attribution trailers, casts discarding results, or new comments beyond brief reasons.</sub><br>
<sub><b>Verify with</b>: <code>cmake --build out --config Debug --target Telegram</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/telegramdesktop/tdesktop/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/getzep/graphiti"><img src="assets/previews/200840056306.png" width="220" alt="getzep/graphiti preview"></a></td>
<td valign="top"><a name="t-200840056306"></a><a href="https://github.com/getzep/graphiti"><b>getzep/graphiti</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 13.2 KB · ⭐ 33,875 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Ruff, Pyright and pytest gates, explains database-backed versus no-database test runs, and forbids copying evaluation data into prompts.<br>
<sub><b>For</b>: Python knowledge-graph library contributors working with Neo4j or FalkorDB backends</sub><br>
<sub><b>Red lines</b>: No evaluation, production or customer data, even paraphrased, in hardcoded prompt text; keep side effects in drivers, adapters and utilities.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/getzep/graphiti/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/getzep/graphiti/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/binarywang/WxJava"><img src="assets/previews/20049122742.png" width="220" alt="binarywang/WxJava preview"></a></td>
<td valign="top"><a name="t-20049122742"></a><a href="https://github.com/binarywang/WxJava"><b>binarywang/WxJava</b></a><br>
<sub>📄 AGENTS.md · Java · 9.0 KB · ⭐ 33,242 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Java 8 compatibility, module-scoped Maven tests, regression tests for fixes, consistency across HTTP client implementations, and Simplified Chinese pull request reviews.<br>
<sub><b>For</b>: Contributors and agents maintaining a multi-module Java 8 Maven SDK for WeChat.</sub><br>
<sub><b>Red lines</b>: No committed credentials or build output, no Java 9+ features, no unapproved pushes, PR creation, merges or history rewrites, no hard resets or forced checkouts.</sub><br>
<sub><b>Verify with</b>: <code>mvn test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/binarywang/WxJava/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/labstack/echo"><img src="assets/previews/20031504491.png" width="220" alt="labstack/echo preview"></a></td>
<td valign="top"><a name="t-20031504491"></a><a href="https://github.com/labstack/echo"><b>labstack/echo</b></a><br>
<sub>📄 CLAUDE.md · Go · 3.1 KB · ⭐ 32,928 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Makefile-based linting, vetting and race-detector tests for Echo v5, and maps its router, context, binding and middleware files.<br>
<sub><b>For</b>: Contributors to the Echo v5 Go web framework.</sub><br>
<sub><b>Verify with</b>: <code>make check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/labstack/echo/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/grafana/k6"><img src="assets/previews/20054400687.png" width="220" alt="grafana/k6 preview"></a></td>
<td valign="top"><a name="t-20054400687"></a><a href="https://github.com/grafana/k6"><b>grafana/k6</b></a><br>
<sub>📄 AGENTS.md · Go · 6.3 KB · ⭐ 32,616 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets Make and Go commands for building, race-enabled testing, linting and code generation, maps k6&#x27;s Go packages, and forbids history-rewriting Git operations.<br>
<sub><b>For</b>: Contributors to k6, a Go load testing tool scripted in JavaScript.</sub><br>
<sub><b>Red lines</b>: No force pushes, hard resets, rebases, direct pushes to master or overriding the commit author.</sub><br>
<sub><b>Verify with</b>: <code>make check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/grafana/k6/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jumpserver/jumpserver"><img src="assets/previews/20021484781.png" width="220" alt="jumpserver/jumpserver preview"></a></td>
<td valign="top"><a name="t-20021484781"></a><a href="https://github.com/jumpserver/jumpserver"><b>jumpserver/jumpserver</b></a><br>
<sub>📄 AGENTS.md · Python · 1.0 KB · ⭐ 32,189 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires type annotations on new or changed Python functions under apps/, checked by a Pyright script comparing errors against the pull request base.<br>
<sub><b>For</b>: Django and DRF contributors adding type hints gradually to legacy Python code</sub><br>
<sub><b>Red lines</b>: Leave unrelated legacy code alone, keep runtime behaviour and accepted inputs unchanged, and avoid speculative annotations, casts or suppressions used only to satisfy Pyright.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jumpserver/jumpserver/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/QwenLM/qwen-code"><img src="assets/previews/2001008713177.png" width="220" alt="QwenLM/qwen-code preview"></a></td>
<td valign="top"><a name="t-2001008713177"></a><a href="https://github.com/QwenLM/qwen-code"><b>QwenLM/qwen-code</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 20.0 KB · ⭐ 31,556 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires build, typecheck and per-package Vitest runs, caps test file growth, and gates external pull requests touching core modules behind maintainer review.<br>
<sub><b>For</b>: TypeScript ESM monorepo contributors building a CLI agent with maintainer-gated core code</sub><br>
<sub><b>Red lines</b>: No direct edits to the synced harness package, no speculative features or `any` types, no large external core refactors, no evidence screenshots committed to PR branches.</sub><br>
<sub><b>Verify with</b>: <code>npm run build &amp;&amp; npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/QwenLM/qwen-code/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/GoogleChrome/lighthouse"><img src="assets/previews/20053370988.png" width="220" alt="GoogleChrome/lighthouse preview"></a></td>
<td valign="top"><a name="t-20053370988"></a><a href="https://github.com/GoogleChrome/lighthouse"><b>GoogleChrome/lighthouse</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 3.1 KB · ⭐ 31,431 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires unit, smoke, type-check and lint runs, regenerating sample JSON and i18n strings after output changes, and Conventional Commit PR titles.<br>
<sub><b>For</b>: Contributors and agents changing Lighthouse&#x27;s JSDoc-typed JavaScript audits, gatherers or reports.</sub><br>
<sub><b>Red lines</b>: No hand-editing generated locale or sample result files. PR titles stay within 80 characters, with lowercase type and scope and no trailing period.</sub><br>
<sub><b>Verify with</b>: <code>yarn type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/GoogleChrome/lighthouse/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/statelyai/xstate"><img src="assets/previews/20042455934.png" width="220" alt="statelyai/xstate preview"></a></td>
<td valign="top"><a name="t-20042455934"></a><a href="https://github.com/statelyai/xstate"><b>statelyai/xstate</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.9 KB · ⭐ 30,693 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pnpm test, lint, format and typecheck checks, a changeset before pull requests, docs audits for behavior changes, and notes v6 alpha syntax differences.<br>
<sub><b>For</b>: Contributors to the XState TypeScript monorepo, including its Python and C# ports.</sub><br>
<sub><b>Red lines</b>: No changesets for the Python or C# packages, no implementation details in changeset text, and no assuming v5 patterns work in v6 alpha.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/statelyai/xstate/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sampotts/plyr"><img src="assets/previews/20030794868.png" width="220" alt="sampotts/plyr preview"></a></td>
<td valign="top"><a name="t-20030794868"></a><a href="https://github.com/sampotts/plyr"><b>sampotts/plyr</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 1.8 KB · ⭐ 29,955 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets pnpm build, lint and typecheck commands, freezes build compatibility with 3.8.x CDN files, and steers agents toward Video.js 10 instead of deprecated Plyr.<br>
<sub><b>For</b>: Plyr maintainers shipping security fixes, and Plyr users migrating to Video.js 10.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: Do not change the build target, CSS toolchain or pinned PostCSS versions. Do not start new projects with Plyr.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sampotts/plyr/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gastownhall/beads"><img src="assets/previews/2001074561042.png" width="220" alt="gastownhall/beads preview"></a></td>
<td valign="top"><a name="t-2001074561042"></a><a href="https://github.com/gastownhall/beads"><b>gastownhall/beads</b></a><br>
<sub>📄 AGENTS.md · Go · 13.5 KB · ⭐ 29,828 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Bazel test and lint lanes, proof that named tests actually ran, PR preflight checks, and a strict storage driver boundary for the Beads issue tracker.<br>
<sub><b>For</b>: Contributors and coding agents developing Beads, a Go CLI backed by Dolt</sub><br>
<sub><b>Red lines</b>: No direct pushes to main, agent-run go test, raw go build or install, test issues in production databases, emoji icons in CLI output, or interactive bd edit.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gastownhall/beads/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/grafana/loki"><img src="assets/previews/200129717717.png" width="220" alt="grafana/loki preview"></a></td>
<td valign="top"><a name="t-200129717717"></a><a href="https://github.com/grafana/loki"><b>grafana/loki</b></a><br>
<sub>📄 AGENTS.md · Go · 3.0 KB · ⭐ 29,677 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets Go test commands, package tests before commits, testify require preference, experimental tagging for dataobj config options, and conventional commit format.<br>
<sub><b>For</b>: Go contributors to Loki, especially those changing config options or opening pull requests.</sub><br>
<sub><b>Red lines</b>: Run full make test targets only on request; do not alter shared config types to mark dataobj options experimental.</sub><br>
<sub><b>Verify with</b>: <code>go test -v ./pkg/...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/grafana/loki/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pmndrs/react-spring"><img src="assets/previews/200124257233.png" width="220" alt="pmndrs/react-spring preview"></a></td>
<td valign="top"><a name="t-200124257233"></a><a href="https://github.com/pmndrs/react-spring"><b>pmndrs/react-spring</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 16.1 KB · ⭐ 29,411 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires format, lint, build, type and Vitest browser test checks before pull requests, maps the layered packages, and sets bug-fix and animation-testing rules.<br>
<sub><b>For</b>: Contributors and agents fixing bugs in a TypeScript pnpm animation library monorepo.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No hoist rules for missing modules, no faking requestAnimationFrame, no asserting private state, no new issue-named test files, limited console use.</sub><br>
<sub><b>Verify with</b>: <code>pnpm build-ci &amp;&amp; pnpm test:types</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pmndrs/react-spring/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/reflex-dev/reflex"><img src="assets/previews/200557075997.png" width="220" alt="reflex-dev/reflex preview"></a></td>
<td valign="top"><a name="t-200557075997"></a><a href="https://github.com/reflex-dev/reflex"><b>reflex-dev/reflex</b></a><br>
<sub>📄 AGENTS.md · Python · 14.7 KB · ⭐ 29,126 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires uv-run pytest with 72% coverage, ruff, pyright, regression tests before bugfixes, exact-value assertions, changelog fragments, and gate jobs for merge-blocking CI workflows.<br>
<sub><b>For</b>: Contributors to the Reflex Python web framework&#x27;s uv monorepo</sub><br>
<sub><b>Red lines</b>: No bare python calls, substring assertions, block comments, path filters on required pull request workflows, or breaking changes without a deprecation fallback.</sub><br>
<sub><b>Verify with</b>: <code>uv run pyright reflex tests</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/reflex-dev/reflex/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/BloopAI/vibe-kanban"><img src="assets/previews/2001002125012.png" width="220" alt="BloopAI/vibe-kanban preview"></a></td>
<td valign="top"><a name="t-2001002125012"></a><a href="https://github.com/BloopAI/vibe-kanban"><b>BloopAI/vibe-kanban</b></a><br>
<sub>📄 AGENTS.md · Rust · 4.0 KB · ⭐ 29,080 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires formatting before task completion, sets type check, lint and Rust test commands, maps crates and frontend packages, and forbids hand-editing generated shared types.<br>
<sub><b>For</b>: Rust and React/TypeScript monorepos that generate shared types with ts-rs.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: Do not hand-edit generated files in shared/, including the TypeScript types; change the Rust generators instead. Never commit secrets.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run check &amp;&amp; pnpm run lint &amp;&amp; cargo test --workspace</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/BloopAI/vibe-kanban/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/voideditor/void"><img src="assets/previews/200855528273.png" width="220" alt="voideditor/void preview"></a></td>
<td valign="top"><a name="t-200855528273"></a><a href="https://github.com/voideditor/void"><b>voideditor/void</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 4.3 KB · ⭐ 28,675 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires local build and type-aware lint, runs end-to-end and speed tests only in GitHub Actions, and requires UI work to follow the design guide.<br>
<sub><b>For</b>: Electron and React desktop app contributors in a pnpm repo using GitHub Actions</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No local end-to-end or speed tests, no formatters, no screen-specific styling, no UI changes while a file picker is open, no shared test scratch folders.</sub><br>
<sub><b>Verify with</b>: <code>pnpm --filter @void/desktop build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/voideditor/void/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Kilo-Org/kilocode"><img src="assets/previews/200946087422.png" width="220" alt="Kilo-Org/kilocode preview"></a></td>
<td valign="top"><a name="t-200946087422"></a><a href="https://github.com/Kilo-Org/kilocode"><b>Kilo-Org/kilocode</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 19.6 KB · ⭐ 28,396 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires package-level tests, typecheck, lint and CI guard scripts, and marks Kilo-specific edits in shared upstream OpenCode files.<br>
<sub><b>For</b>: Contributors to a Bun/Turborepo TypeScript monorepo forked from an upstream project.</sub><br>
<sub><b>Red lines</b>: No tests from the repo root, hand edits to generated SDK code, empty catch blocks, or edits to the main checkout from worktrees; minimise mocks and shared-file changes.</sub><br>
<sub><b>Verify with</b>: <code>bun turbo typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Kilo-Org/kilocode/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/locustio/locust"><img src="assets/previews/2001377867.png" width="220" alt="locustio/locust preview"></a></td>
<td valign="top"><a name="t-2001377867"></a><a href="https://github.com/locustio/locust"><b>locustio/locust</b></a><br>
<sub>📄 AGENTS.md · Python · 5.6 KB · ⭐ 28,373 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets ruff, mypy and pytest checks via uv, maps the locust package layout, and requires Locust imports first for gevent monkey patching.<br>
<sub><b>For</b>: Python contributors to Locust&#x27;s gevent-based load testing core or protocol clients</sub><br>
<sub><b>Red lines</b>: Use gevent rather than asyncio, pytest rather than unittest, and import from Locust before other modules.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest locust/test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/locustio/locust/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/valkey-io/valkey"><img src="assets/previews/200775743011.png" width="220" alt="valkey-io/valkey preview"></a></td>
<td valign="top"><a name="t-200775743011"></a><a href="https://github.com/valkey-io/valkey"><b>valkey-io/valkey</b></a><br>
<sub>📄 AGENTS.md · C · 3.5 KB · ⭐ 28,154 · 🕒 Rules as of 2026-12-26 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Requires GoogleTest unit tests in C-like C++, non-flaky Tcl integration tests, clang-format-18 on touched sources, and pushing only to a user&#x27;s fork.<br>
<sub><b>For</b>: Contributors to the Valkey C server who need its build and test rules</sub><br>
<sub><b>Red lines</b>: No pushes to the upstream repository or unstable branch, no unrelated refactors or committed runtime artifacts, no STL or modern C++ in tests, vendored deps only when required.</sub><br>
<sub><b>Verify with</b>: <code>make -C src test-unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/valkey-io/valkey/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/LazyVim/LazyVim"><img src="assets/previews/200583706111.png" width="220" alt="LazyVim/LazyVim preview"></a></td>
<td valign="top"><a name="t-200583706111"></a><a href="https://github.com/LazyVim/LazyVim"><b>LazyVim/LazyVim</b></a><br>
<sub>📄 AGENTS.md · Lua · 2.5 KB · ⭐ 28,068 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires stylua formatting and headless MiniTest runs, maps core Lua directories, and forbids hand-editing generated changelog and help files.<br>
<sub><b>For</b>: Contributors to LazyVim&#x27;s Neovim Lua configuration, plugin specs and extras.</sub><br>
<sub><b>Red lines</b>: No manual edits to the changelog or generated Vim help; no news entries for routine fixes; no translated README churn for unrelated changes.</sub><br>
<sub><b>Verify with</b>: <code>./scripts/test --offline</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/LazyVim/LazyVim/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/recharts/recharts"><img src="assets/previews/20040345658.png" width="220" alt="recharts/recharts preview"></a></td>
<td valign="top"><a name="t-20040345658"></a><a href="https://github.com/recharts/recharts"><b>recharts/recharts</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.0 KB · ⭐ 27,962 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets rules for Recharts development: root-only installs, single-file test runs, tree-shaking bundle checks, browser performance reports, and Docker-only visual regression tests.<br>
<sub><b>For</b>: React charting library contributors watching bundle size, performance and visual regressions.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No installs inside www, no hardcoded strings or formats, no import-time side effects, no throwaway benchmarks, no committed test reports, visual tests only via Docker.</sub><br>
<sub><b>Verify with</b>: <code>npm run test -- path/to/TestFile.spec.tsx</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/recharts/recharts/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/element-plus/element-plus"><img src="assets/previews/200281319253.png" width="220" alt="element-plus/element-plus preview"></a></td>
<td valign="top"><a name="t-200281319253"></a><a href="https://github.com/element-plus/element-plus"><b>element-plus/element-plus</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 3.6 KB · ⭐ 27,910 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires formatting, lint, typecheck and Vitest tests to pass before commits, and maps the pnpm monorepo&#x27;s component, theme, docs and tooling directories.<br>
<sub><b>For</b>: Vue 3 and TypeScript component library contributors using a pnpm monorepo</sub><br>
<sub><b>Red lines</b>: No unrequested commits, pushes or pull requests; no reverting others&#x27; work; avoid hand-editing generated output, needless dependencies and unrelated refactors.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint &amp;&amp; pnpm typecheck &amp;&amp; pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/element-plus/element-plus/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/icsharpcode/ILSpy"><img src="assets/previews/2001327739.png" width="220" alt="icsharpcode/ILSpy preview"></a></td>
<td valign="top"><a name="t-2001327739"></a><a href="https://github.com/icsharpcode/ILSpy"><b>icsharpcode/ILSpy</b></a><br>
<sub>📄 AGENTS.md · C# · 15.8 KB · ⭐ 27,396 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires repo PowerShell scripts for restore and build, test-first features, TRX-reported test runs, intact lock files and an AI attribution trailer on agent commits.<br>
<sub><b>For</b>: C#/.NET contributors working on the ILSpy decompiler or its Avalonia UI.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No skipping hooks on C# commits, no reverting others&#x27; edits, no early returns in tests, no AI sign-off, no unrequested review posting or approvals.</sub><br>
<sub><b>Verify with</b>: <code>dotnet test --solution ILSpy.slnx --report-trx</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/icsharpcode/ILSpy/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/angular/angular-cli"><img src="assets/previews/20036891867.png" width="220" alt="angular/angular-cli preview"></a></td>
<td valign="top"><a name="t-20036891867"></a><a href="https://github.com/angular/angular-cli"><b>angular/angular-cli</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.6 KB · ⭐ 27,018 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pnpm and Bazel for tests, sandboxed temporary directories, node: protocol imports, and fixup commits when addressing pull request review feedback.<br>
<sub><b>For</b>: Contributors and agents working on Angular CLI&#x27;s TypeScript packages with Bazel</sub><br>
<sub><b>Red lines</b>: No OS default temp directory in tests, no committing focused tests, no amending commits during review; avoid namespace imports and unsharded broad test runs.</sub><br>
<sub><b>Verify with</b>: <code>pnpm bazel test //packages/...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/angular/angular-cli/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/bazelbuild/bazel"><img src="assets/previews/20020773773.png" width="220" alt="bazelbuild/bazel preview"></a></td>
<td valign="top"><a name="t-20020773773"></a><a href="https://github.com/bazelbuild/bazel"><b>bazelbuild/bazel</b></a><br>
<sub>📄 AGENTS.md · Java · 2.3 KB · ⭐ 26,237 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Documents Bazel self-build targets, an isolated output base for trying dev binaries, reverse-dependency queries to find tests, and Java and Starlark style tools.<br>
<sub><b>For</b>: Contributors changing Bazel&#x27;s Java server, C++ client or Starlark files.</sub><br>
<sub><b>Verify with</b>: <code>bazel build //src:bazel-dev</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/bazelbuild/bazel/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pulumi/pulumi"><img src="assets/previews/20072477752.png" width="220" alt="pulumi/pulumi preview"></a></td>
<td valign="top"><a name="t-20072477752"></a><a href="https://github.com/pulumi/pulumi"><b>pulumi/pulumi</b></a><br>
<sub>📄 AGENTS.md · Go · 6.3 KB · ⭐ 26,059 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires format, lint and fast tests after Go edits, tidy and proto checks, changelog entries, and escalation for public SDK, CLI or engine changes.<br>
<sub><b>For</b>: Contributors to a multi-module Go monorepo with Node.js and Python SDKs.</sub><br>
<sub><b>Red lines</b>: No unapproved force pushes, hard resets or recursive deletes; no hand-editing generated files, skipping lint, fabricating output, undiscussed runtime dependencies or unrelated refactors.</sub><br>
<sub><b>Verify with</b>: <code>mise exec -- make format &amp;&amp; mise exec -- make lint &amp;&amp; mise exec -- make test_fast</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pulumi/pulumi/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Droid-Deck/DroidDeck"><img src="assets/previews/2001385776214.png" width="220" alt="Droid-Deck/DroidDeck preview"></a></td>
<td valign="top"><a name="t-2001385776214"></a><a href="https://github.com/Droid-Deck/DroidDeck"><b>Droid-Deck/DroidDeck</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 10.3 KB · ⭐ 25,740 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets Gradle and Python test gates, a pre-PR check script, device reservation rules for shared Android hardware, and strict limits on code comments.<br>
<sub><b>For</b>: Kotlin Android contributors and agents sharing build machines and test devices.</sub><br>
<sub><b>Runs on</b>: Android</sub><br>
<sub><b>Red lines</b>: No bot co-author trailers, bypassing device reservations with raw adb, stopping others&#x27; Gradle daemons, clearing app data to update, or narrating comments.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew :app:lintVitalRelease</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Droid-Deck/DroidDeck/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zloirock/core-js"><img src="assets/previews/20011481338.png" width="220" alt="zloirock/core-js preview"></a></td>
<td valign="top"><a name="t-20011481338"></a><a href="https://github.com/zloirock/core-js"><b>zloirock/core-js</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 4.6 KB · ⭐ 25,511 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets ES3, Node version and generated-file rules for core-js packages, requiring related tests, targeted ESLint and codespell checks, and changelog entries.<br>
<sub><b>For</b>: Contributors to the core-js polyfill monorepo using npm workspaces.</sub><br>
<sub><b>Red lines</b>: Do not remove or retarget failing tests to pass, hand-edit generated files, use Prettier, or run a composite command alongside its own member.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zloirock/core-js/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Dao-AILab/flash-attention"><img src="assets/previews/200494232964.png" width="220" alt="Dao-AILab/flash-attention preview"></a></td>
<td valign="top"><a name="t-200494232964"></a><a href="https://github.com/Dao-AILab/flash-attention"><b>Dao-AILab/flash-attention</b></a><br>
<sub>📄 CLAUDE.md · Python · 9.8 KB · ⭐ 25,475 · 🕒 Rules as of 2026-12-27 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Sets pytest commands, a two-pass compile-then-run GPU test flow, ruff linting, a kernel module map and a required protocol for debugging GPU failures.<br>
<sub><b>For</b>: Developers writing CuTeDSL attention kernels for Hopper and Blackwell GPUs</sub><br>
<sub><b>Red lines</b>: Read the debug methodology before proposing root causes for hidden GPU failures. Large kernel files are excluded from auto-formatting. Treat agent_space as disposable, not product code.</sub><br>
<sub><b>Verify with</b>: <code>ruff check flash_attn/cute/ --fix</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Dao-AILab/flash-attention/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lvgl/lvgl"><img src="assets/previews/20060667730.png" width="220" alt="lvgl/lvgl preview"></a></td>
<td valign="top"><a name="t-20060667730"></a><a href="https://github.com/lvgl/lvgl"><b>lvgl/lvgl</b></a><br>
<sub>📄 AGENTS.md · C · 19.3 KB · ⭐ 25,470 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires module tests during work, a final full test run plus minimal and no-checks builds, regenerated files, argument checks and formatting for LVGL changes.<br>
<sub><b>For</b>: Contributors to the LVGL C graphics library targeting MCUs through Linux boards</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No weakening tests or swapping reference images to pass, no float or double, no global allocated state, no public reporting of security issues, one topic per PR.</sub><br>
<sub><b>Verify with</b>: <code>./tests/main.py --build-options OPTIONS_TEST_SYSHEAP test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lvgl/lvgl/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/modelcontextprotocol/python-sdk"><img src="assets/previews/200862584018.png" width="220" alt="modelcontextprotocol/python-sdk preview"></a></td>
<td valign="top"><a name="t-200862584018"></a><a href="https://github.com/modelcontextprotocol/python-sdk"><b>modelcontextprotocol/python-sdk</b></a><br>
<sub>📄 AGENTS.md · Python · 8.6 KB · ⭐ 25,240 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires uv-only dependency management, full branch coverage, Ruff and Pyright checks, anyio-based deterministic tests, and maintainer approval for v2 public API changes.<br>
<sub><b>For</b>: Contributors and coding agents changing the MCP Python SDK or similar libraries</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: No pip or latest-version pins, no broad exception catching outside top-level handlers, no dependency floor bumps only for CVEs, avoid new coverage or type suppressions.</sub><br>
<sub><b>Verify with</b>: <code>uv run --frozen pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/modelcontextprotocol/python-sdk/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nextai-translator/nextai-translator"><img src="assets/previews/200609416865.png" width="220" alt="nextai-translator/nextai-translator preview"></a></td>
<td valign="top"><a name="t-200609416865"></a><a href="https://github.com/nextai-translator/nextai-translator"><b>nextai-translator/nextai-translator</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.9 KB · ⭐ 25,139 · 🕒 Rules as of 2026-12-26 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Vitest and Playwright runs before review, lint and Prettier compliance, and maps browser extension, Tauri renderer, shared and Rust backend directories.<br>
<sub><b>For</b>: TypeScript, React and Tauri developers shipping browser extension plus desktop translator builds</sub><br>
<sub><b>Red lines</b>: Never commit API keys or user artifacts; keep secrets out of diffs; reuse shared helpers rather than duplicating logic.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nextai-translator/nextai-translator/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/simdjson/simdjson"><img src="assets/previews/200126412363.png" width="220" alt="simdjson/simdjson preview"></a></td>
<td valign="top"><a name="t-200126412363"></a><a href="https://github.com/simdjson/simdjson"><b>simdjson/simdjson</b></a><br>
<sub>📄 AGENTS.md · C++ · 9.0 KB · ⭐ 24,920 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires CMake developer-mode tests, Debug development-check runs before pull requests, sanitizer and exceptions-off builds, and benchmark numbers for performance claims.<br>
<sub><b>For</b>: Contributors and agents changing a portable C++11 SIMD JSON library</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No hand edits to generated single-header files, global ISA compiler flags, value_unsafe(), new dependencies, core-library printing or aborts, or unrelated refactoring.</sub><br>
<sub><b>Verify with</b>: <code>ctest --test-dir build --output-on-failure</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/simdjson/simdjson/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/argoproj/argo-cd"><img src="assets/previews/200120896210.png" width="220" alt="argoproj/argo-cd preview"></a></td>
<td valign="top"><a name="t-200120896210"></a><a href="https://github.com/argoproj/argo-cd"><b>argoproj/argo-cd</b></a><br>
<sub>📄 AGENTS.md · Go · 12.9 KB · ⭐ 24,917 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires code generation instead of hand edits, build, lint and test targets before commits, tests with every change, and defined component boundaries and upgrade compatibility.<br>
<sub><b>For</b>: Contributors and coding agents working on Argo CD&#x27;s Go backend and React UI</sub><br>
<sub><b>Red lines</b>: No hand-editing generated files, PRs without approved issues, duplicate or drive-by PRs; pushing, merging, force pushes and real-cluster changes need user approval.</sub><br>
<sub><b>Verify with</b>: <code>make lint-local</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/argoproj/argo-cd/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/magicuidesign/magicui"><img src="assets/previews/200658921780.png" width="220" alt="magicuidesign/magicui preview"></a></td>
<td valign="top"><a name="t-200658921780"></a><a href="https://github.com/magicuidesign/magicui"><b>magicuidesign/magicui</b></a><br>
<sub>📄 AGENTS.md · MDX · 8.0 KB · ⭐ 24,481 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires regenerated registry output, passing checks, browser verification of demos, and sets component rules for reduced motion, cleanup, accessibility and prop APIs.<br>
<sub><b>For</b>: Contributors to React, Next.js and Tailwind animated component registries using pnpm</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: Don&#x27;t hand-edit generated registry files, import framer-motion, use browser globals or randomness during render, or mix unrelated fixes into a pull request.</sub><br>
<sub><b>Verify with</b>: <code>pnpm check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/magicuidesign/magicui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/air-verse/air"><img src="assets/previews/200106704041.png" width="220" alt="air-verse/air preview"></a></td>
<td valign="top"><a name="t-200106704041"></a><a href="https://github.com/air-verse/air"><b>air-verse/air</b></a><br>
<sub>📄 AGENTS.md · Go · 9.0 KB · ⭐ 24,213 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires make check and go test for Go changes, maps the runner package, and requires all translated READMEs to be updated together with the English one.<br>
<sub><b>For</b>: Go contributors and coding agents changing a CLI live-reload tool</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unrelated refactors, unrequested CLI flag or output changes, unjustified dependencies, external network use, or edits to vendored, third-party or generated files.</sub><br>
<sub><b>Verify with</b>: <code>make check &amp;&amp; go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/air-verse/air/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Vonng/ddia"><img src="assets/previews/200120710644.png" width="220" alt="Vonng/ddia preview"></a></td>
<td valign="top"><a name="t-200120710644"></a><a href="https://github.com/Vonng/ddia"><b>Vonng/ddia</b></a><br>
<sub>📄 AGENTS.md · Python · 3.3 KB · ⭐ 24,092 · 🕒 Rules as of 2026-12-28 · ⚖️ CC-BY-4.0 (commercial use generally allowed)</sub><br>
Sets a Hugo and OINK build baseline, multilingual content mount boundaries, legacy redirect preservation, a publish check, and rules keeping large files out of Git.<br>
<sub><b>For</b>: Maintainers of multilingual, multi-edition Hugo book sites with offline Python tools</sub><br>
<sub><b>Red lines</b>: No panic-on-warning builds; no large or generated files in Git; no force-adding ignored files; no history rewrites or file deletion under this rule.</sub><br>
<sub><b>Verify with</b>: <code>make check PUBLIC=/absolute/tmp/dir</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Vonng/ddia/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/oxc-project/oxc"><img src="assets/previews/200599431918.png" width="220" alt="oxc-project/oxc preview"></a></td>
<td valign="top"><a name="t-200599431918"></a><a href="https://github.com/oxc-project/oxc"><b>oxc-project/oxc</b></a><br>
<sub>📄 AGENTS.md · Rust · 8.8 KB · ⭐ 24,014 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires just-based formatting and test commands, crate-specific test locations, per-PR verification in stacks, and disclosure of AI use in issues and PRs.<br>
<sub><b>For</b>: Contributors and AI agents working on Oxc&#x27;s Rust JavaScript/TypeScript toolchain.</sub><br>
<sub><b>Red lines</b>: Avoid editing generated directories, adding unrequested benchmarks, standalone unit tests or new test infrastructure, and writing redundant comments. Unreviewed AI submissions are closed.</sub><br>
<sub><b>Verify with</b>: <code>just test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/oxc-project/oxc/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/steipete/CodexBar"><img src="assets/previews/2001097695258.png" width="220" alt="steipete/CodexBar preview"></a></td>
<td valign="top"><a name="t-2001097695258"></a><a href="https://github.com/steipete/CodexBar"><b>steipete/CodexBar</b></a><br>
<sub>📄 AGENTS.md · Swift · 7.8 KB · ⭐ 23,887 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires SwiftFormat, strict SwiftLint, focused tests and make check before handoff, and bars tests that could trigger macOS Keychain prompts.<br>
<sub><b>For</b>: Swift 6 macOS menu bar app developers using SwiftPM and coding agents</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No unrequested live provider probes or Keychain reads, no local release publishing, no unconfirmed new dependencies, no mixing identity data between providers.</sub><br>
<sub><b>Verify with</b>: <code>swiftlint --strict</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/steipete/CodexBar/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/1Panel-dev/MaxKB"><img src="assets/previews/200691347156.png" width="220" alt="1Panel-dev/MaxKB preview"></a></td>
<td valign="top"><a name="t-200691347156"></a><a href="https://github.com/1Panel-dev/MaxKB"><b>1Panel-dev/MaxKB</b></a><br>
<sub>📄 AGENTS.md · Python · 5.4 KB · ⭐ 23,741 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires ESLint and type checks for frontend changes, lays out Django and Vue directories, and sets per-app backend test layout with Ruff line length 120.<br>
<sub><b>For</b>: Contributors to a Django and Vue AI agent platform with RAG</sub><br>
<sub><b>Red lines</b>: Keep test package init files free of test imports; keep shared fixtures out of test modules; keep tool-specific instruction files small.</sub><br>
<sub><b>Verify with</b>: <code>npm run type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/1Panel-dev/MaxKB/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/img2threejs/img2threejs"><img src="assets/previews/2001301140808.png" width="220" alt="img2threejs/img2threejs preview"></a></td>
<td valign="top"><a name="t-2001301140808"></a><a href="https://github.com/img2threejs/img2threejs"><b>img2threejs/img2threejs</b></a><br>
<sub>📄 CLAUDE.md · Python · 3.3 KB · ⭐ 23,692 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires unittest runs, optional showcase typecheck gates, and saved, read-back screenshot comparisons before claiming a Three.js visual reconstruction is complete.<br>
<sub><b>For</b>: Maintainers of a Python skill that generates procedural Three.js models for coding agents</sub><br>
<sub><b>Red lines</b>: No silent mesh or art downloads, no absolute showcase paths, no breaking old sculpt specs without planned migration, no visual claims without verified screenshots.</sub><br>
<sub><b>Verify with</b>: <code>python3 -m unittest discover -s forge/tests -p &#x27;test_*.py&#x27;</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/img2threejs/img2threejs/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/livewire/livewire"><img src="assets/previews/200170355508.png" width="220" alt="livewire/livewire preview"></a></td>
<td valign="top"><a name="t-200170355508"></a><a href="https://github.com/livewire/livewire"><b>livewire/livewire</b></a><br>
<sub>📄 CLAUDE.md · PHP · 2.6 KB · ⭐ 23,583 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires filtered browser test runs, sets JavaScript style rules (no semicolons, let only), and maps PHP feature modules, JavaScript sources and tests.<br>
<sub><b>For</b>: Contributors to Livewire, a Laravel PHP framework with vanilla JavaScript front end.</sub><br>
<sub><b>Red lines</b>: Do not commit built dist files or run the whole browser test suite locally; avoid semicolons and const in JavaScript.</sub><br>
<sub><b>Verify with</b>: <code>composer test:unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/livewire/livewire/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vectordotdev/vector"><img src="assets/previews/200146327667.png" width="220" alt="vectordotdev/vector preview"></a></td>
<td valign="top"><a name="t-200146327667"></a><a href="https://github.com/vectordotdev/vector"><b>vectordotdev/vector</b></a><br>
<sub>📄 AGENTS.md · Rust · 9.0 KB · ⭐ 23,204 · 🕒 Rules as of 2026-12-28 · ⚖️ MPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires feature-scoped Clippy after Rust edits, then formatting and narrow tests, plus docs, license, markdown and workflow checks for matching changes.<br>
<sub><b>For</b>: Contributors to Vector, a Rust observability pipeline with feature-gated components</sub><br>
<sub><b>Red lines</b>: No agent attribution in commits or PRs; no history rewrites or force pushes on branches with open PRs; new tooling belongs in vdev, with stated exceptions.</sub><br>
<sub><b>Verify with</b>: <code>make check-clippy</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vectordotdev/vector/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mochajs/mocha"><img src="assets/previews/2001451352.png" width="220" alt="mochajs/mocha preview"></a></td>
<td valign="top"><a name="t-2001451352"></a><a href="https://github.com/mochajs/mocha"><b>mochajs/mocha</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 6.8 KB · ⭐ 22,900 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires change-specific validation with npm scripts, a format, lint, test and typecheck full gate, and building the bundle before direct browser tests.<br>
<sub><b>For</b>: Contributors and agents changing Mocha&#x27;s Node runtime, CLI or browser bundle.</sub><br>
<sub><b>Red lines</b>: No hand edits to generated bundles, no pnpm or yarn, no unrequested broad upgrades or weakened checks, no claiming unrun checks passed.</sub><br>
<sub><b>Verify with</b>: <code>npm run test-smoke</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mochajs/mocha/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/anthropics/claude-quickstarts"><img src="assets/previews/200849553306.png" width="220" alt="anthropics/claude-quickstarts preview"></a></td>
<td valign="top"><a name="t-200849553306"></a><a href="https://github.com/anthropics/claude-quickstarts"><b>anthropics/claude-quickstarts</b></a><br>
<sub>📄 CLAUDE.md · Python · 3.1 KB · ⭐ 22,831 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets lint, typecheck, test and build commands for three quickstart apps, plus shared naming, Managed Agent metadata tagging and changelog conventions.<br>
<sub><b>For</b>: Developers working on Python or TypeScript apps built with Anthropic&#x27;s SDK.</sub><br>
<sub><b>Red lines</b>: Bans the CMA abbreviation for Managed Agents. Changes to files with copyright notices must be logged in that subdirectory&#x27;s changelog.</sub><br>
<sub><b>Verify with</b>: <code>ruff check .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/anthropics/claude-quickstarts/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/open-ani/animeko"><img src="assets/previews/200519845229.png" width="220" alt="open-ani/animeko preview"></a></td>
<td valign="top"><a name="t-200519845229"></a><a href="https://github.com/open-ani/animeko"><b>open-ani/animeko</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 3.5 KB · ⭐ 22,805 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets UI test practices with headless Compose tests, naming limits for backtick tests, rules for keeping screenshot evidence out of git, and generated API clients.<br>
<sub><b>For</b>: Kotlin Compose Multiplatform app teams verifying UI on Android, TV and desktop</sub><br>
<sub><b>Runs on</b>: macOS, Android</sub><br>
<sub><b>Red lines</b>: No hand-written HTTP client, no fully qualified names in code, no committed verification screenshots or recordings, no development-history narration in comments or docs.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/open-ani/animeko/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/palantir/blueprint"><img src="assets/previews/20071939872.png" width="220" alt="palantir/blueprint preview"></a></td>
<td valign="top"><a name="t-20071939872"></a><a href="https://github.com/palantir/blueprint"><b>palantir/blueprint</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.6 KB · ⭐ 22,312 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Lists pnpm and Nx commands for compiling, testing, linting and formatting the monorepo, and requires React Testing Library for new tests.<br>
<sub><b>For</b>: Contributors to a TypeScript React component library monorepo using pnpm and Nx</sub><br>
<sub><b>Red lines</b>: No console.log calls; dependency resolution is strict.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/palantir/blueprint/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/QwikDev/qwik"><img src="assets/previews/200368917877.png" width="220" alt="QwikDev/qwik preview"></a></td>
<td valign="top"><a name="t-200368917877"></a><a href="https://github.com/QwikDev/qwik"><b>QwikDev/qwik</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 14.7 KB · ⭐ 22,088 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires test-first changes, focused Vitest or Playwright runs, then type, API, build, unit and e2e checks before Qwik v2 pull requests.<br>
<sub><b>For</b>: Contributors and agents working on the Qwik v2 TypeScript and Rust monorepo</sub><br>
<sub><b>Red lines</b>: No v1 package imports outside compatibility code, no committed focused-only tests, no reverting unrelated work, no hydration wording for Qwik, no public security reports.</sub><br>
<sub><b>Verify with</b>: <code>pnpm tsc.check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/QwikDev/qwik/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/onnx/onnx"><img src="assets/previews/200102692863.png" width="220" alt="onnx/onnx preview"></a></td>
<td valign="top"><a name="t-200102692863"></a><a href="https://github.com/onnx/onnx"><b>onnx/onnx</b></a><br>
<sub>📄 CLAUDE.md · Python · 8.2 KB · ⭐ 21,874 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires clean lint before tasks finish, DCO sign-offs, regenerating operator docs and proto files from sources, and backward-compatible, vendor-neutral spec changes.<br>
<sub><b>For</b>: Python and C++ contributors to ONNX using coding agents for pull requests.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No editing generated files, relative imports or invented PR labels. Dependencies need maintainer approval. Serious vulnerabilities are reported privately. Only human authors tick the PR checklist.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/onnx/onnx/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/SBoudrias/Inquirer.js"><img src="assets/previews/20010114077.png" width="220" alt="SBoudrias/Inquirer.js preview"></a></td>
<td valign="top"><a name="t-20010114077"></a><a href="https://github.com/SBoudrias/Inquirer.js"><b>SBoudrias/Inquirer.js</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.6 KB · ⭐ 21,649 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires lint, format and type gates before Vitest and Node integration tests, maps Yarn workspace packages, and sets TypeScript conventions for types, errors and async code.<br>
<sub><b>For</b>: Contributors to an ESM-first TypeScript Yarn monorepo building CLI prompts</sub><br>
<sub><b>Red lines</b>: No Node-style callbacks, setImmediate deferrals, I-prefixed type names, separate test directories or copyright headers in error classes; avoid lint suppression comments.</sub><br>
<sub><b>Verify with</b>: <code>yarn pretest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/SBoudrias/Inquirer.js/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/xtermjs/xterm.js"><img src="assets/previews/20018068542.png" width="220" alt="xtermjs/xterm.js preview"></a></td>
<td valign="top"><a name="t-20018068542"></a><a href="https://github.com/xtermjs/xterm.js"><b>xtermjs/xterm.js</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.1 KB · ⭐ 21,457 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires building before unit tests, sets Mocha, Playwright and lint commands, and maps browser, headless and shared terminal source directories.<br>
<sub><b>For</b>: Contributors to xterm.js core or addons working in TypeScript and Node.js</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: Do not filter integration tests with grep. Constructor-only options such as column and row counts cannot change after creation.</sub><br>
<sub><b>Verify with</b>: <code>npm run build &amp;&amp; npm run esbuild</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/xtermjs/xterm.js/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/voyager-crew/voyager"><img src="assets/previews/2001069943001.png" width="220" alt="voyager-crew/voyager preview"></a></td>
<td valign="top"><a name="t-2001069943001"></a><a href="https://github.com/voyager-crew/voyager"><b>voyager-crew/voyager</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.6 KB · ⭐ 21,063 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Bun test, typecheck and lint checks, a fuller verification before code pull requests, and preservation of user data and stored formats.<br>
<sub><b>For</b>: TypeScript and Bun browser extension projects adding features to AI chat sites.</sub><br>
<sub><b>Red lines</b>: No editing generated distribution output or committing secrets; page-derived state must stay scoped to its platform and account.</sub><br>
<sub><b>Verify with</b>: <code>bun run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/voyager-crew/voyager/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sveltejs/kit"><img src="assets/previews/200304344049.png" width="220" alt="sveltejs/kit preview"></a></td>
<td valign="top"><a name="t-200304344049"></a><a href="https://github.com/sveltejs/kit"><b>sveltejs/kit</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 4.1 KB · ⭐ 20,959 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires formatting, lint, type check, unit tests, generated types and a changeset before pull requests in the SvelteKit monorepo.<br>
<sub><b>For</b>: Contributors and coding agents working on SvelteKit&#x27;s pnpm JavaScript monorepo with JSDoc types.</sub><br>
<sub><b>Red lines</b>: Don&#x27;t cancel lint or type checks early; avoid default exports and trailing commas.</sub><br>
<sub><b>Verify with</b>: <code>pnpm -F @sveltejs/kit test:unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sveltejs/kit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/google/filament"><img src="assets/previews/200143455116.png" width="220" alt="google/filament preview"></a></td>
<td valign="top"><a name="t-200143455116"></a><a href="https://github.com/google/filament"><b>google/filament</b></a><br>
<sub>📄 AGENTS.md · C++ · 3.1 KB · ⭐ 20,938 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires following skill files for C++ header layering, thread-safety annotations, include formatting, desktop builds, core tests, binding synchronization and 50/72 commit messages.<br>
<sub><b>For</b>: C++ rendering engine contributors with Android and Web/WASM bindings</sub><br>
<sub><b>Runs on</b>: Web, Android</sub><br>
<sub><b>Red lines</b>: Do not finish C++ tasks without the verification pipeline; do not judge temporal anti-aliasing changes by eye before consulting the measurement harness.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/google/filament/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/NVIDIA/auto-ontology"><img src="assets/previews/2001222953295.png" width="220" alt="NVIDIA/auto-ontology preview"></a></td>
<td valign="top"><a name="t-2001222953295"></a><a href="https://github.com/NVIDIA/auto-ontology"><b>NVIDIA/auto-ontology</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 9.6 KB · ⭐ 20,916 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires database-backed pytest runs, Ruff, frontend lint and build, regenerated OpenAPI specs, Alembic schema changes, signed-off commits and green CI on pull requests.<br>
<sub><b>For</b>: Maintainers of a FastAPI, Postgres and Next.js full-stack ontology project</sub><br>
<sub><b>Red lines</b>: No hand edits to applied migrations, pip installs, manual dependency edits, Co-Authored-By trailers, or resetting or reusing the dev database volume for tests.</sub><br>
<sub><b>Verify with</b>: <code>uv run ruff check auto_ontology/ &amp;&amp; uv run ruff format --check auto_ontology/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/NVIDIA/auto-ontology/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/NVIDIA/auto-ontology/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/keploy/keploy"><img src="assets/previews/200449649393.png" width="220" alt="keploy/keploy preview"></a></td>
<td valign="top"><a name="t-200449649393"></a><a href="https://github.com/keploy/keploy"><b>keploy/keploy</b></a><br>
<sub>📄 AGENTS.md · Go · 23.1 KB · ⭐ 20,483 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires a specific Go build tag, golangci-lint on changed lines, signed-off Conventional Commits, and record/replay compatibility with the last released binary in CI.<br>
<sub><b>For</b>: Go contributors to Keploy&#x27;s eBPF-based API record and replay testing CLI.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No hand edits to generated eBPF Go files; no real traces, tokens, internal hostnames or production logs in PRs, issues, tests or fixtures.</sub><br>
<sub><b>Verify with</b>: <code>go build -tags=viper_bind_struct -o keploy .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/keploy/keploy/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/eosphoros-ai/DB-GPT"><img src="assets/previews/200627480054.png" width="220" alt="eosphoros-ai/DB-GPT preview"></a></td>
<td valign="top"><a name="t-200627480054"></a><a href="https://github.com/eosphoros-ai/DB-GPT"><b>eosphoros-ai/DB-GPT</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 7.8 KB · ⭐ 20,446 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets uv setup, make targets for Ruff formatting, mypy on dbgpt-core, pytest and doctests, and maps the monorepo packages and Next.js web app.<br>
<sub><b>For</b>: Contributors to a Python uv monorepo for LLM agents with Next.js frontend</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Keep changes minimal and scoped, avoid reformatting unrelated code, keep public APIs stable unless required, and avoid silently swallowing exceptions.</sub><br>
<sub><b>Verify with</b>: <code>make fmt-check &amp;&amp; make test &amp;&amp; make mypy</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/eosphoros-ai/DB-GPT/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/eosphoros-ai/DB-GPT/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/decaporg/decap-cms"><img src="assets/previews/20029514104.png" width="220" alt="decaporg/decap-cms preview"></a></td>
<td valign="top"><a name="t-20029514104"></a><a href="https://github.com/decaporg/decap-cms"><b>decaporg/decap-cms</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 6.1 KB · ⭐ 19,515 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pnpm, sets type-check, Jest, lint and Cypress gates, mandates Conventional Commits and the dependency catalog, and reserves releases for maintainers.<br>
<sub><b>For</b>: Contributors and agents working in the Decap CMS JavaScript pnpm monorepo.</sub><br>
<sub><b>Red lines</b>: No npm or yarn; no literal versions replacing catalog or workspace references; no unrequested version bumps, changelog edits, tags or publishing; never publish via Lerna or npm.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run test:ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/decaporg/decap-cms/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/robbietilton/Compositor"><img src="assets/previews/2001373614120.png" width="220" alt="robbietilton/Compositor preview"></a></td>
<td valign="top"><a name="t-2001373614120"></a><a href="https://github.com/robbietilton/Compositor"><b>robbietilton/Compositor</b></a><br>
<sub>📄 AGENTS.md · Swift · 1.2 KB · ⭐ 19,407 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Xcode build and CompositorTests commands, requires a format version bump when saved data changes, and asks for American spelling and matching code style.<br>
<sub><b>For</b>: Swift macOS app contributors, and agents editing Compositor .comp image projects.</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: Saved-data changes must bump the format version in the docs and manifest; British spelling is not allowed in code, comments or UI.</sub><br>
<sub><b>Verify with</b>: <code>xcodebuild -project Compositor.xcodeproj -scheme Compositor -destination &#x27;platform=macOS&#x27; build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/robbietilton/Compositor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/swoole/swoole-src"><img src="assets/previews/2005133949.png" width="220" alt="swoole/swoole-src preview"></a></td>
<td valign="top"><a name="t-2005133949"></a><a href="https://github.com/swoole/swoole-src"><b>swoole/swoole-src</b></a><br>
<sub>📄 AGENTS.md · C++ · 2.5 KB · ⭐ 18,932 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires PHPT regressions for PHP-visible fixes and GoogleTest cases for core-only behavior, with build commands, formatting rules and bugfix-only release branches.<br>
<sub><b>For</b>: Contributors to a C++ PHP extension with PHPT and GoogleTest suites</sub><br>
<sub><b>Red lines</b>: Release branches 6.1 and 6.2 accept only bug fixes; backports must be verified on each target branch before pushing.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/swoole/swoole-src/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/kajisho5/ffmpeg-skill"><img src="assets/previews/2001356077516.png" width="220" alt="kajisho5/ffmpeg-skill preview"></a></td>
<td valign="top"><a name="t-2001356077516"></a><a href="https://github.com/kajisho5/ffmpeg-skill"><b>kajisho5/ffmpeg-skill</b></a><br>
<sub>📄 AGENTS.md · Python · 2.7 KB · ⭐ 18,658 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires fmt, clippy (including Windows and macOS targets), tests and release build before pushing, plus output comparison against the released version.<br>
<sub><b>For</b>: Contributors to a Rust FFmpeg tool being ported while preserving released behaviour.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unintended output differences from the released version; no &#x27;/&#x27;-based path handling; don&#x27;t wait for checks the change cannot affect.</sub><br>
<sub><b>Verify with</b>: <code>cargo fmt --check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/kajisho5/ffmpeg-skill/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sqlc-dev/sqlc"><img src="assets/previews/200193160679.png" width="220" alt="sqlc-dev/sqlc preview"></a></td>
<td valign="top"><a name="t-200193160679"></a><a href="https://github.com/sqlc-dev/sqlc"><b>sqlc-dev/sqlc</b></a><br>
<sub>📄 CLAUDE.md · Go · 14.1 KB · ⭐ 18,656 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires end-to-end golden-output tests over unit tests, sets database-backed test commands, and freezes the old analyzers in favor of the core analyzer.<br>
<sub><b>For</b>: Contributors to sqlc&#x27;s Go compiler, database engines and code generation</sub><br>
<sub><b>Red lines</b>: Do not fix or extend the old analyzers; pull requests changing them are closed. Avoid new unit tests where end-to-end cases can cover behavior.</sub><br>
<sub><b>Verify with</b>: <code>go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sqlc-dev/sqlc/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/opf/openproject"><img src="assets/previews/2006899875.png" width="220" alt="opf/openproject preview"></a></td>
<td valign="top"><a name="t-2006899875"></a><a href="https://github.com/opf/openproject"><b>opf/openproject</b></a><br>
<sub>📄 AGENTS.md · Ruby · 4.9 KB · ⭐ 18,563 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires relevant linters, tests and frontend typecheck before commits, points to setup and version files, and limits code comments to non-obvious constraints.<br>
<sub><b>For</b>: Contributors to a Ruby on Rails and TypeScript monorepo using PostgreSQL</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No comments restating code or justifying approach; no YARD or JSDoc headers on obvious methods; copy copyright notices by hand only when tools cannot.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/opf/openproject/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/arc53/DocsGPT"><img src="assets/previews/200596516907.png" width="220" alt="arc53/DocsGPT preview"></a></td>
<td valign="top"><a name="t-200596516907"></a><a href="https://github.com/arc53/DocsGPT"><b>arc53/DocsGPT</b></a><br>
<sub>📄 AGENTS.md · Python · 16.5 KB · ⭐ 18,428 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires ruff and pytest for backend, lint, test and build for frontend, lockfile-exported requirements, and leaving generated docs files to post-merge workflows.<br>
<sub><b>For</b>: Contributors to a Python Flask/Celery backend with a React TypeScript frontend</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No hand-editing requirements files or generated docs; avoid setup scripts in feature work; no new global state library or unrequested broad UI refactors.</sub><br>
<sub><b>Verify with</b>: <code>ruff check . &amp;&amp; python -m pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/arc53/DocsGPT/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/langchain-ai/langchainjs"><img src="assets/previews/200598342280.png" width="220" alt="langchain-ai/langchainjs preview"></a></td>
<td valign="top"><a name="t-200598342280"></a><a href="https://github.com/langchain-ai/langchainjs"><b>langchain-ai/langchainjs</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 11.2 KB · ⭐ 18,409 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets pnpm build, lint, format and test commands, test file naming, lint rules and a pull request checklist for the LangChain.js monorepo.<br>
<sub><b>For</b>: Contributors to TypeScript pnpm monorepos, especially LangChain.js core and provider integrations</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No process.env outside tests, no explicit any, no default exports, no circular dependencies; dependencies must be permissively licensed and pull requests focused.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/langchain-ai/langchainjs/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gnachman/iTerm2"><img src="assets/previews/2001580036.png" width="220" alt="gnachman/iTerm2 preview"></a></td>
<td valign="top"><a name="t-2001580036"></a><a href="https://github.com/gnachman/iTerm2"><b>gnachman/iTerm2</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Swift · 15.9 KB · ⭐ 18,405 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires nullability-sanitized unit tests, live harness runs after AI chat, attachment or Python runtime changes, warnings treated as errors, and squash-only merges.<br>
<sub><b>For</b>: Contributors and coding agents working on iTerm2&#x27;s Swift and Objective-C macOS app</sub><br>
<sub><b>Runs on</b>: macOS, iOS</sub><br>
<sub><b>Red lines</b>: No merge commits, long inline web code, dependency cycles, sleep-based concurrency fixes, unapproved submodule adds or CLAUDE.md edits, or computer control through accessibility APIs.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gnachman/iTerm2/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/gnachman/iTerm2/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/RightNow-AI/openfang"><img src="assets/previews/2001166139870.png" width="220" alt="RightNow-AI/openfang preview"></a></td>
<td valign="top"><a name="t-2001166139870"></a><a href="https://github.com/RightNow-AI/openfang"><b>RightNow-AI/openfang</b></a><br>
<sub>📄 CLAUDE.md · Rust · 4.8 KB · ⭐ 18,295 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires workspace build, tests, warning-free clippy, and live daemon tests of new endpoints, including real LLM calls and budget tracking checks.<br>
<sub><b>For</b>: Rust workspace developers adding API endpoints, config fields or dashboard features to OpenFang</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: Do not modify the openfang-cli crate, which the user is actively building. Unit tests alone do not count as sufficient verification.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy --workspace --all-targets -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/RightNow-AI/openfang/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/netchx/netch"><img src="assets/previews/200193681686.png" width="220" alt="netchx/netch preview"></a></td>
<td valign="top"><a name="t-200193681686"></a><a href="https://github.com/netchx/netch"><b>netchx/netch</b></a><br>
<sub>📄 AGENTS.md · C# · 2.3 KB · ⭐ 18,016 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires tagged releases to be built and published only by GitHub Actions, and sets PowerShell packaging modes, output folder layout and bundled-component checks.<br>
<sub><b>For</b>: C#/.NET 10 WinUI maintainers packaging Windows x64 proxy app releases</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No locally built official packages, manual release creation or manual asset uploads; do not report a release done before verifying CI, visibility and both attachments.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/netchx/netch/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vitest-dev/vitest"><img src="assets/previews/200434708679.png" width="220" alt="vitest-dev/vitest preview"></a></td>
<td valign="top"><a name="t-200434708679"></a><a href="https://github.com/vitest-dev/vitest"><b>vitest-dev/vitest</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 18.7 KB · ⭐ 17,677 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires rebuilding dist before tests, pnpm lint and typecheck gates, no mocking in tests, committed generated files, and human approval before any AI posting.<br>
<sub><b>For</b>: Contributors and AI agents working on Vitest&#x27;s TypeScript pnpm monorepo.</sub><br>
<sub><b>Runs on</b>: macOS, Windows</sub><br>
<sub><b>Red lines</b>: No unapproved AI posts, mocking in tests, hand-edited generated files, needless type casts, console.log in package source, or bypassing the one-PR limit.</sub><br>
<sub><b>Verify with</b>: <code>pnpm build &amp;&amp; pnpm typecheck &amp;&amp; pnpm lint:fix</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vitest-dev/vitest/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/flet-dev/flet"><img src="assets/previews/200473670467.png" width="220" alt="flet-dev/flet preview"></a></td>
<td valign="top"><a name="t-200473670467"></a><a href="https://github.com/flet-dev/flet"><b>flet-dev/flet</b></a><br>
<sub>📄 AGENTS.md · Python · 13.5 KB · ⭐ 17,649 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires uv and fvm, sets Python, Dart and integration test commands and test-writing rules, and maps how Python controls pair with Dart widgets.<br>
<sub><b>For</b>: Contributors to Flet&#x27;s Python SDK, Dart package, Flutter client and extensions</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: Unless asked: no tag pushes, version bumps, release notes, Flutter version changes or full integration runs. No pip install; don&#x27;t hand-edit generated files.</sub><br>
<sub><b>Verify with</b>: <code>task test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/flet-dev/flet/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sindresorhus/type-fest"><img src="assets/previews/200175398594.png" width="220" alt="sindresorhus/type-fest preview"></a></td>
<td valign="top"><a name="t-200175398594"></a><a href="https://github.com/sindresorhus/type-fest"><b>sindresorhus/type-fest</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 7.8 KB · ⭐ 17,582 · 🕒 Rules as of 2026-12-27 · ⚖️ CC0-1.0 (commercial use generally allowed)</sub><br>
Requires npm test before commits, covering compiler, type tests and lint, with edge-case tests for any, never and unknown, plus .d.ts and export conventions.<br>
<sub><b>For</b>: Maintainers of type-only TypeScript utility libraries needing strict type tests</sub><br>
<sub><b>Red lines</b>: No disabling lint rules, single-letter type parameters, unrelated changes, new readme Declined entries, or support for disabled exactOptionalPropertyTypes and listed unsupported edge cases.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sindresorhus/type-fest/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/baomidou/mybatis-plus"><img src="assets/previews/20065987043.png" width="220" alt="baomidou/mybatis-plus preview"></a></td>
<td valign="top"><a name="t-20065987043"></a><a href="https://github.com/baomidou/mybatis-plus"><b>baomidou/mybatis-plus</b></a><br>
<sub>📄 AGENTS.md · Java · 3.0 KB · ⭐ 17,483 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires module-scoped Gradle tests, Spotless formatting, bytecode verification when compile targets change, and compatibility and SQL checks for Mapper, Wrapper and interceptor changes.<br>
<sub><b>For</b>: Java and Kotlin contributors to a multi-module Gradle ORM library.</sub><br>
<sub><b>Red lines</b>: No pushing, opening or merging pull requests, rewriting history or destructive Git operations without explicit user authorisation; preserve the user&#x27;s existing changes.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew :mybatis-plus-core:test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/baomidou/mybatis-plus/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/joewalnes/websocketd"><img src="assets/previews/2008201256.png" width="220" alt="joewalnes/websocketd preview"></a></td>
<td valign="top"><a name="t-2008201256"></a><a href="https://github.com/joewalnes/websocketd"><b>joewalnes/websocketd</b></a><br>
<sub>📄 CLAUDE.md · Go · 11.9 KB · ⭐ 17,462 · 🕒 Rules as of 2026-12-26 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Requires test-first changes, uncached Go tests to avoid stale integration passes, a separate browser-test module run, and CHANGES updates for user-visible changes.<br>
<sub><b>For</b>: Contributors and agent crews working on a Go WebSocket command-line tool.</sub><br>
<sub><b>Red lines</b>: Agents must not push to origin, use git stash, hardcode ports, commit machine identifiers, reopen settled design decisions, or delete the website CNAME.</sub><br>
<sub><b>Verify with</b>: <code>go test -count=1 ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/joewalnes/websocketd/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rust-lang/rust-analyzer"><img src="assets/previews/200115039706.png" width="220" alt="rust-lang/rust-analyzer preview"></a></td>
<td valign="top"><a name="t-200115039706"></a><a href="https://github.com/rust-lang/rust-analyzer"><b>rust-lang/rust-analyzer</b></a><br>
<sub>📄 CLAUDE.md · Rust · 3.4 KB · ⭐ 17,161 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires crate-scoped tests and clippy, codegen via xtask instead of hand edits, panic-free IDE features, and human-led AI contributions.<br>
<sub><b>For</b>: Contributors to rust-analyzer or similar Rust IDE workspaces using AI assistants</sub><br>
<sub><b>Red lines</b>: No AI-written maintainer replies, autonomous issues or PRs, or code for easy instructed issues; no hand-editing generated files; dependencies added only with strong justification.</sub><br>
<sub><b>Verify with</b>: <code>cargo lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rust-lang/rust-analyzer/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/triggerdotdev/trigger.dev"><img src="assets/previews/200572570113.png" width="220" alt="triggerdotdev/trigger.dev preview"></a></td>
<td valign="top"><a name="t-200572570113"></a><a href="https://github.com/triggerdotdev/trigger.dev"><b>triggerdotdev/trigger.dev</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 14.3 KB · ⭐ 17,012 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires typecheck for apps and internal packages, build for public packages, testcontainers-based vitest tests without mocks, and selective changesets for user-facing changes.<br>
<sub><b>For</b>: Contributors to a pnpm Turborepo TypeScript monorepo with apps and published SDK packages.</sub><br>
<sub><b>Red lines</b>: No mocks, no reintroducing the V1 engine, no differing zod versions, no major changesets without approval, no unrequested edits to SDK rules.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run typecheck --filter webapp</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/triggerdotdev/trigger.dev/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tikv/tikv"><img src="assets/previews/20048833910.png" width="220" alt="tikv/tikv preview"></a></td>
<td valign="top"><a name="t-20048833910"></a><a href="https://github.com/tikv/tikv"><b>tikv/tikv</b></a><br>
<sub>📄 AGENTS.md · Rust · 5.1 KB · ⭐ 17,010 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires the make-based format, clippy and test gate before pull requests, maps source and component directories, and sets PR title and DCO sign-off rules.<br>
<sub><b>For</b>: Rust contributors to TiKV or similar distributed key-value storage codebases</sub><br>
<sub><b>Red lines</b>: Run clippy through make rather than cargo directly; commits need sign-off; PRs must link an issue; update maintenance guides when covered contracts or invariants change.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tikv/tikv/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apple/foundationdb"><img src="assets/previews/200114187903.png" width="220" alt="apple/foundationdb preview"></a></td>
<td valign="top"><a name="t-200114187903"></a><a href="https://github.com/apple/foundationdb"><b>apple/foundationdb</b></a><br>
<sub>📄 AGENTS.md · C++ · 11.8 KB · ⭐ 16,975 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets narrow unit-test targets, simulation test registration, trace logging limits, coroutine pitfalls, serialization compatibility checks and branch naming for FoundationDB.<br>
<sub><b>For</b>: C++ contributors to FoundationDB&#x27;s distributed database, using CMake, Ninja and simulation testing</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: No changes to persisted serialized fields without version gating; no co_await in catch handlers; don&#x27;t swallow cancellation errors; confirm before backport PRs; don&#x27;t edit generated output.</sub><br>
<sub><b>Verify with</b>: <code>ninja fdbclient_test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apple/foundationdb/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/graphql/graphiql"><img src="assets/previews/20040518025.png" width="220" alt="graphql/graphiql preview"></a></td>
<td valign="top"><a name="t-20040518025"></a><a href="https://github.com/graphql/graphiql"><b>graphql/graphiql</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.5 KB · ⭐ 16,961 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps GraphiQL monorepo packages and sets test, type, lint and packed-consumer checks for UI, VS Code extension and dependency changes.<br>
<sub><b>For</b>: Contributors to the GraphiQL TypeScript pnpm monorepo, including its VS Code extensions.</sub><br>
<sub><b>Red lines</b>: Run the dev server and end-to-end suite separately since they share a port; repackage extensions after edits before testing.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test &amp;&amp; pnpm types:check &amp;&amp; pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/graphql/graphiql/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/quickemu-project/quickemu"><img src="assets/previews/200247567645.png" width="220" alt="quickemu-project/quickemu preview"></a></td>
<td valign="top"><a name="t-200247567645"></a><a href="https://github.com/quickemu-project/quickemu"><b>quickemu-project/quickemu</b></a><br>
<sub>📄 AGENTS.md · Shell · 4.2 KB · ⭐ 16,946 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires ShellCheck and quickget URL checks before pull requests, Conventional Commits titles, per-script indentation, and specific functions when adding an operating system.<br>
<sub><b>For</b>: Contributors to Bash and QEMU VM tooling on Linux or macOS hosts</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Verify with</b>: <code>shellcheck quickemu quickget quickreport chunkcheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/quickemu-project/quickemu/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vercel/vercel"><img src="assets/previews/20067753070.png" width="220" alt="vercel/vercel preview"></a></td>
<td valign="top"><a name="t-20067753070"></a><a href="https://github.com/vercel/vercel"><b>vercel/vercel</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 9.1 KB · ⭐ 16,805 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires a changeset on every pull request, lint and type checks, storm-based CLI test procedures, and bundling internal packages only as devDependencies of public ones.<br>
<sub><b>For</b>: Contributors to a TypeScript and Rust pnpm monorepo publishing CLI and runtime packages.</sub><br>
<sub><b>Red lines</b>: No internal packages in public dependencies, no focused or disabled tests, no console.log in CLI, no editing examples for testing, no skipping CI hooks.</sub><br>
<sub><b>Verify with</b>: <code>pnpm type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vercel/vercel/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/kubernetes/kops"><img src="assets/previews/20062091339.png" width="220" alt="kubernetes/kops preview"></a></td>
<td valign="top"><a name="t-20062091339"></a><a href="https://github.com/kubernetes/kops"><b>kubernetes/kops</b></a><br>
<sub>📄 AGENTS.md · Go · 8.5 KB · ⭐ 16,744 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires regenerating code and golden fixtures through make and hack scripts, running cross-module tests and verify checks, and keeping one concern per pull request.<br>
<sub><b>For</b>: Go contributors to kOps changing APIs, cloud models, addons or CLI behaviour</sub><br>
<sub><b>Red lines</b>: No hand-editing generated files, direct InstanceGroup role comparisons, hardcoded AWS ARN prefixes, fixed sleeps in tests, or AI co-author trailers and issue references in commits.</sub><br>
<sub><b>Verify with</b>: <code>make quick-ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/kubernetes/kops/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vibrantlabsai/ragas"><img src="assets/previews/200637924634.png" width="220" alt="vibrantlabsai/ragas preview"></a></td>
<td valign="top"><a name="t-200637924634"></a><a href="https://github.com/vibrantlabsai/ragas"><b>vibrantlabsai/ragas</b></a><br>
<sub>📄 CLAUDE.md · Python · 6.5 KB · ⭐ 16,684 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets Make targets for install, format, type check and tests, requires uv for Python tooling, and maps the source, test and example directories.<br>
<sub><b>For</b>: Contributors to a Python LLM evaluation library managed with uv and Make</sub><br>
<sub><b>Red lines</b>: Run Python tools through uv; put scratch documents in the gitignored _experiments directory and requested plans in plan/.</sub><br>
<sub><b>Verify with</b>: <code>make check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vibrantlabsai/ragas/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/scalar/scalar"><img src="assets/previews/200679280065.png" width="220" alt="scalar/scalar preview"></a></td>
<td valign="top"><a name="t-200679280065"></a><a href="https://github.com/scalar/scalar"><b>scalar/scalar</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 29.6 KB · ⭐ 16,597 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires package-scoped Vitest, type, lint and Knip checks, changesets, semantic PR titles, and matching API Reference configuration changes across all integrations.<br>
<sub><b>For</b>: Vue 3 and TypeScript pnpm monorepo contributors working on API docs tooling</sub><br>
<sub><b>Red lines</b>: No whole-repo test runs for single-package work, major changesets, hand-edited generated files, enums, ts-ignore, or stopping processes you did not start.</sub><br>
<sub><b>Verify with</b>: <code>pnpm vitest packages/helpers --run</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/scalar/scalar/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/liketrek/TREK"><img src="assets/previews/2001186219527.png" width="220" alt="liketrek/TREK preview"></a></td>
<td valign="top"><a name="t-2001186219527"></a><a href="https://github.com/liketrek/TREK"><b>liketrek/TREK</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 28.4 KB · ⭐ 16,566 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires shrink-only CI ratchets for lint, types and size, plus server module boundaries, default-deny auth, offline-first client layering and shared Zod contracts.<br>
<sub><b>For</b>: NestJS and React TypeScript monorepo contributors working under strict CI gates</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No lowering quality gates, adding any or eslint-disable, components calling APIs directly, hand-mirrored schemas, English placeholders in other locales, or tool-attribution commit trailers.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/liketrek/TREK/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ai-shifu/ChatALL"><img src="assets/previews/200625187946.png" width="220" alt="ai-shifu/ChatALL preview"></a></td>
<td valign="top"><a name="t-200625187946"></a><a href="https://github.com/ai-shifu/ChatALL"><b>ai-shifu/ChatALL</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 6.1 KB · ⭐ 16,487 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires per-file ESLint and Prettier checks, manual Electron verification in place of unit tests, and updated locale and prompt files when UI text changes.<br>
<sub><b>For</b>: Contributors to a Vue 3, Vuetify and Electron desktop chat app</sub><br>
<sub><b>Red lines</b>: No committing build output, logs, secrets or personal data; confirm before adding dependencies, changing shared or release config, deleting or renaming files, or broad reformatting.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint -- src/main.js</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ai-shifu/ChatALL/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Anionex/banana-slides"><img src="assets/previews/2001106663535.png" width="220" alt="Anionex/banana-slides preview"></a></td>
<td valign="top"><a name="t-2001106663535"></a><a href="https://github.com/Anionex/banana-slides"><b>Anionex/banana-slides</b></a><br>
<sub>📄 AGENTS.md · Python · 3.8 KB · ⭐ 16,267 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires real-write and download checks in Docker E2E, pinned CI runners for Playwright, and keeps site-only features on a separate production branch.<br>
<sub><b>For</b>: Maintainers of a Python slide generator with web, desktop and hosted releases</sub><br>
<sub><b>Runs on</b>: Windows, Web</sub><br>
<sub><b>Red lines</b>: No hosted-site-only features on main, no syncing main without explicit request, no re-resolving dependencies to dodge mirror errors, no sponsor branding after removal.</sub><br>
<sub><b>Verify with</b>: <code>npm run build:online</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Anionex/banana-slides/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/livekit/agents"><img src="assets/previews/200707441527.png" width="220" alt="livekit/agents preview"></a></td>
<td valign="top"><a name="t-200707441527"></a><a href="https://github.com/livekit/agents"><b>livekit/agents</b></a><br>
<sub>📄 AGENTS.md · Python · 9.1 KB · ⭐ 16,020 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires uv-based ruff and strict mypy checks, one pytest category marker per test module, hermetic fast unit tests, and version changes only in release PRs.<br>
<sub><b>For</b>: Python contributors to a voice AI agent framework with provider plugins.</sub><br>
<sub><b>Red lines</b>: No version file or plugin version-floor edits outside release PRs; no minor or major bumps without human confirmation; unit tests avoid network calls and real waits.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest --unit --audio_eot</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/livekit/agents/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/hadoop"><img src="assets/previews/20023418517.png" width="220" alt="apache/hadoop preview"></a></td>
<td valign="top"><a name="t-20023418517"></a><a href="https://github.com/apache/hadoop"><b>apache/hadoop</b></a><br>
<sub>📄 AGENTS.md · Java · 1.4 KB · ⭐ 15,744 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires asking before host Maven runs, prefers Docker for native builds, warns about hidden test failures, and mandates reading SECURITY.md before security work.<br>
<sub><b>For</b>: Contributors using AI agents on Apache Hadoop&#x27;s Java and native code</sub><br>
<sub><b>Red lines</b>: No Maven or tests on the host without asking; no security investigation or reporting before reading the threat model; out-of-scope findings are rejected.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/hadoop/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/TanStack/router"><img src="assets/previews/200165670309.png" width="220" alt="TanStack/router preview"></a></td>
<td valign="top"><a name="t-200165670309"></a><a href="https://github.com/TanStack/router"><b>TanStack/router</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.0 KB · ⭐ 15,493 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires failing regression tests first, Nx-run unit, type, lint, e2e and build checks, changesets for published code, and a final client bundle-size pass.<br>
<sub><b>For</b>: TypeScript pnpm/Nx monorepo contributors to routing libraries with React, Solid, Vue bindings</sub><br>
<sub><b>Red lines</b>: No hand edits to the lockfile or generated route trees, no unapproved dependency workarounds, no weakened install safeguards, no server-side UI reactivity.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/TanStack/router/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/xcanwin/KeepChatGPT"><img src="assets/previews/200620458878.png" width="220" alt="xcanwin/KeepChatGPT preview"></a></td>
<td valign="top"><a name="t-200620458878"></a><a href="https://github.com/xcanwin/KeepChatGPT"><b>xcanwin/KeepChatGPT</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · JavaScript · 7.6 KB · ⭐ 14,873 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Jest tests first for behavior changes, manual regression of ChatGPT runtime hooks in isolated changes, and synced Chinese, English and Spanish documentation.<br>
<sub><b>For</b>: Maintainers of a single-file JavaScript Userscript for ChatGPT with multilingual docs.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No unrequested commits, unrelated refactors, new build chains, time estimates, or AI attribution lines in commit messages.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/xcanwin/KeepChatGPT/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/xcanwin/KeepChatGPT/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/567-labs/instructor"><img src="assets/previews/200653589102.png" width="220" alt="567-labs/instructor preview"></a></td>
<td valign="top"><a name="t-200653589102"></a><a href="https://github.com/567-labs/instructor"><b>567-labs/instructor</b></a><br>
<sub>📄 CLAUDE.md · Python · 13.0 KB · ⭐ 14,210 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires ruff, ty and pytest checks before commits, unmocked real-API tests, conventional commits, changelog entries, and a set sequence for adding LLM providers.<br>
<sub><b>For</b>: Contributors to a Python multi-provider LLM structured-output library using uv and Pydantic.</sub><br>
<sub><b>Red lines</b>: No mocking in tests; behaviour-changing pull requests must not skip the Unreleased changelog entry.</sub><br>
<sub><b>Verify with</b>: <code>uv run ty check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/567-labs/instructor/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rolldown/rolldown"><img src="assets/previews/200693187866.png" width="220" alt="rolldown/rolldown preview"></a></td>
<td valign="top"><a name="t-200693187866"></a><a href="https://github.com/rolldown/rolldown"><b>rolldown/rolldown</b></a><br>
<sub>📄 AGENTS.md · Rust · 8.5 KB · ⭐ 14,189 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires just recipes for building, linting and testing, maps the three-layer Rust/TypeScript architecture, and forbids editing generated bindings or submodules.<br>
<sub><b>For</b>: Contributors to a hybrid Rust and Node.js bundler monorepo with NAPI bindings.</sub><br>
<sub><b>Runs on</b>: Windows, Web</sub><br>
<sub><b>Red lines</b>: Never hand-edit generated bindings, devtools output or submodules. Keep pull requests as drafts, without requesting reviewers, until the user says they are ready.</sub><br>
<sub><b>Verify with</b>: <code>just lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rolldown/rolldown/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/tvm"><img src="assets/previews/20070746484.png" width="220" alt="apache/tvm preview"></a></td>
<td valign="top"><a name="t-20070746484"></a><a href="https://github.com/apache/tvm"><b>apache/tvm</b></a><br>
<sub>📄 AGENTS.md · Python · 3.3 KB · ⭐ 13,978 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets CMake build steps, PYTHONPATH-based development setup, targeted pytest and C++ test runs, and pre-commit linting limited to changed files.<br>
<sub><b>For</b>: Contributors to Apache TVM&#x27;s C++ and Python compiler stack using coding agents</sub><br>
<sub><b>Red lines</b>: No editable pip installs of TVM or tvm-ffi; avoid unrelated cleanups; lint only changed files on pull requests.</sub><br>
<sub><b>Verify with</b>: <code>cmake --build build --parallel</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/tvm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/glideapps/quicktype"><img src="assets/previews/20097062850.png" width="220" alt="glideapps/quicktype preview"></a></td>
<td valign="top"><a name="t-20097062850"></a><a href="https://github.com/glideapps/quicktype"><b>glideapps/quicktype</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 6.0 KB · ⭐ 13,925 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires JSON or JSON Schema fixture tests for any change to generated code, and sets npm workspace build, Vitest, Biome lint and tag-driven release rules.<br>
<sub><b>For</b>: TypeScript npm monorepo contributors building multi-language code generators with end-to-end fixtures.</sub><br>
<sub><b>Red lines</b>: Don&#x27;t hand-edit generated keyword test inputs, bump package versions before release, or duplicate fixture coverage with unit tests.</sub><br>
<sub><b>Verify with</b>: <code>npm run test:unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/glideapps/quicktype/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/blackboardsh/electrobun"><img src="assets/previews/200764419211.png" width="220" alt="blackboardsh/electrobun preview"></a></td>
<td valign="top"><a name="t-200764419211"></a><a href="https://github.com/blackboardsh/electrobun"><b>blackboardsh/electrobun</b></a><br>
<sub>📄 CLAUDE.md · Zig · 1.5 KB · ⭐ 13,166 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires building Electrobun through the Hutch CLI from the package folder, forbids running it from node_modules, and maps the main source directories.<br>
<sub><b>For</b>: Contributors to Electrobun working on its Zig, TypeScript and native wrapper code.</sub><br>
<sub><b>Red lines</b>: Never run Electrobun out of node_modules; run build commands from the package folder.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/blackboardsh/electrobun/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/humanlayer/humanlayer"><img src="assets/previews/200838542536.png" width="220" alt="humanlayer/humanlayer preview"></a></td>
<td valign="top"><a name="t-200838542536"></a><a href="https://github.com/humanlayer/humanlayer"><b>humanlayer/humanlayer</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 15.3 KB · ⭐ 13,080 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Bun-based typecheck, quality and test gates, a root script for container-backed tests, and drizzle-kit-generated database migrations across a TurboRepo monorepo.<br>
<sub><b>For</b>: Bun and TurboRepo TypeScript monorepo teams using Postgres, Electric SQL and Electron</sub><br>
<sub><b>Red lines</b>: No npm, yarn or pnpm; no direct container-backed package tests; no handwritten SQL migrations; no unrequested commit amends; don&#x27;t stop other worktrees&#x27; stacks.</sub><br>
<sub><b>Verify with</b>: <code>bun --bun run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/humanlayer/humanlayer/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cloudflare/quiche"><img src="assets/previews/200150891532.png" width="220" alt="cloudflare/quiche preview"></a></td>
<td valign="top"><a name="t-200150891532"></a><a href="https://github.com/cloudflare/quiche"><b>cloudflare/quiche</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.7 KB · ⭐ 12,936 · 🕒 Rules as of 2026-12-25 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Requires nightly formatting, warning-free Clippy, workspace tests and doctests, CUBIC and BBR2 checks for shared recovery changes, and synced C FFI headers.<br>
<sub><b>For</b>: Rust contributors working on QUIC and HTTP/3 transport code with a C FFI</sub><br>
<sub><b>Red lines</b>: Avoid enabling all features in normal tests, since fuzzing disables packet protection. Preserve C ABI values; keep new unsafe code at FFI boundaries.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy --workspace -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cloudflare/quiche/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/webpro-nl/knip"><img src="assets/previews/200545508308.png" width="220" alt="webpro-nl/knip preview"></a></td>
<td valign="top"><a name="t-200545508308"></a><a href="https://github.com/webpro-nl/knip"><b>webpro-nl/knip</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.8 KB · ⭐ 12,893 · 🕒 Rules as of 2026-12-25 · ⚖️ ISC (commercial use generally allowed)</sub><br>
Requires targeted Bun or Node tests, test-first fixes and a full QA run before pushing, plus reading subsystem guides before changing core areas.<br>
<sub><b>For</b>: Contributors to Knip&#x27;s TypeScript pnpm monorepo: core, plugins, language server, VS Code extension.</sub><br>
<sub><b>Red lines</b>: Avoid unrequested code comments, any types and casts, redundant abstractions, fixes for contrived cases, and running every test at once by default.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/webpro-nl/knip/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/kornia/kornia"><img src="assets/previews/200145693916.png" width="220" alt="kornia/kornia preview"></a></td>
<td valign="top"><a name="t-200145693916"></a><a href="https://github.com/kornia/kornia"><b>kornia/kornia</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 9.9 KB · ⭐ 12,571 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires focused Pixi tests, full pre-commit, dtype and device compatibility checks, baseline comparisons for fixes, and disclosure of AI assistance.<br>
<sub><b>For</b>: Contributors and coding agents working on a PyTorch computer vision library</sub><br>
<sub><b>Red lines</b>: No good-first-issue pickups by agents; new public APIs need prior scope agreement; keep scratch data out of diffs; don&#x27;t request secrets or private paths.</sub><br>
<sub><b>Verify with</b>: <code>pixi run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/kornia/kornia/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/kornia/kornia/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cobusgreyling/loop-engineering"><img src="assets/previews/2001263648864.png" width="220" alt="cobusgreyling/loop-engineering preview"></a></td>
<td valign="top"><a name="t-2001263648864"></a><a href="https://github.com/cobusgreyling/loop-engineering"><b>cobusgreyling/loop-engineering</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.8 KB · ⭐ 11,958 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires loop CLI tests, loop-audit build and scoring, and a demo script as quality gates, plus human review before merging sensitive changes.<br>
<sub><b>For</b>: Maintainers and agents working on TypeScript CLI tooling and agent loop patterns.</sub><br>
<sub><b>Red lines</b>: No auto-merging primitives docs, audit source or showcase assets without human review; fixes go through reviewed pull requests; unattended code experiments use git worktrees.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cobusgreyling/loop-engineering/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/simonw/datasette"><img src="assets/previews/200107914493.png" width="220" alt="simonw/datasette preview"></a></td>
<td valign="top"><a name="t-200107914493"></a><a href="https://github.com/simonw/datasette"><b>simonw/datasette</b></a><br>
<sub>📄 AGENTS.md · Python · 1.9 KB · ⭐ 11,853 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires old-SQLite test runs before pushing SQL or schema changes, code guards for missing SQLite features, and no native browser dialogs in JavaScript.<br>
<sub><b>For</b>: Python and SQLite developers changing Datasette&#x27;s SQL, schema handling or JavaScript UI.</sub><br>
<sub><b>Red lines</b>: No native browser alert, confirm or prompt dialogs. Guard newer SQLite features in code, not only in tests.</sub><br>
<sub><b>Verify with</b>: <code>scripts/test-old-sqlite.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/simonw/datasette/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mui/base-ui"><img src="assets/previews/200762289766.png" width="220" alt="mui/base-ui preview"></a></td>
<td valign="top"><a name="t-200762289766"></a><a href="https://github.com/mui/base-ui"><b>mui/base-ui</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 10.5 KB · ⭐ 11,721 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires lint, type, style, format and Vitest browser checks, meaningful tests that fail when behavior breaks, and specific internal hooks in a React component library.<br>
<sub><b>For</b>: React/TypeScript component library maintainers with strict testing conventions</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No native timer, animation-frame or layout-effect calls, no needless type casts, no extra demo styling, and no running the review skill unasked.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typescript</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mui/base-ui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/meta/hermes"><img src="assets/previews/200154201259.png" width="220" alt="meta/hermes preview"></a></td>
<td valign="top"><a name="t-200154201259"></a><a href="https://github.com/meta/hermes"><b>meta/hermes</b></a><br>
<sub>📄 AGENTS.md · C++ · 13.8 KB · ⭐ 11,497 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires AddressSanitizer Debug builds by default, gives CMake and lit test commands, maps engine directories, and sets C++ style and GC-handle rules.<br>
<sub><b>For</b>: C++ contributors to the Hermes JavaScript engine, especially VM runtime work</sub><br>
<sub><b>Runs on</b>: macOS, iOS, Android</sub><br>
<sub><b>Red lines</b>: No changing directory from the project root, no blind regeneration of test expectations, test262 only on request, no installing or replacing the missing issue tool.</sub><br>
<sub><b>Verify with</b>: <code>cmake --build cmake-build-asan --target check-hermes</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/meta/hermes/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/QuipNetwork/ethereum-sdk"><img src="assets/previews/200967181602.png" width="220" alt="QuipNetwork/ethereum-sdk preview"></a></td>
<td valign="top"><a name="t-200967181602"></a><a href="https://github.com/QuipNetwork/ethereum-sdk"><b>QuipNetwork/ethereum-sdk</b></a><br>
<sub>📄 AGENTS.md · Solidity · 8.7 KB · ⭐ 11,319 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Foundry tests per public function, harnesses for internal functions, revert and edge-case coverage, plus Solidity layout, naming and ERC-7201 storage conventions.<br>
<sub><b>For</b>: Solidity teams using Foundry who want strict test layout and style rules</sub><br>
<sub><b>Red lines</b>: Tests must not depend on each other; errors belong in interfaces, not implementations; custom errors are preferred over require strings.</sub><br>
<sub><b>Verify with</b>: <code>make format</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/QuipNetwork/ethereum-sdk/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/hashicorp/terraform-provider-aws"><img src="assets/previews/20093444615.png" width="220" alt="hashicorp/terraform-provider-aws preview"></a></td>
<td valign="top"><a name="t-20093444615"></a><a href="https://github.com/hashicorp/terraform-provider-aws"><b>hashicorp/terraform-provider-aws</b></a><br>
<sub>📄 AGENTS.md · Go · 12.7 KB · ⭐ 11,184 · 🕒 Rules as of 2026-12-25 · ⚖️ MPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires package-scoped Make gates for code generation, unit tests and lint fixes, approval before acceptance tests, and regeneration instead of hand-editing generated files.<br>
<sub><b>For</b>: Go contributors and AI agents working on the Terraform AWS Provider</sub><br>
<sub><b>Red lines</b>: No acceptance tests without approval, no hand edits to generated files or CHANGELOG.md, no new dependencies without approval.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/hashicorp/terraform-provider-aws/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nicolaka/netshoot"><img src="assets/previews/20066426242.png" width="220" alt="nicolaka/netshoot preview"></a></td>
<td valign="top"><a name="t-20066426242"></a><a href="https://github.com/nicolaka/netshoot"><b>nicolaka/netshoot</b></a><br>
<sub>📄 CLAUDE.md · Shell · 2.2 KB · ⭐ 11,154 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets Make targets for per-arch builds and a smoke check, describes the two-stage Dockerfile, and requires pinned versions and checksums for fetched binaries.<br>
<sub><b>For</b>: Maintainers of a multi-arch Alpine Docker image for network troubleshooting.</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: New binary-fetched tools must follow the existing pattern with a pinned version and per-architecture checksum. No unit tests exist.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nicolaka/netshoot/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/fluentui-system-icons"><img src="assets/previews/200263452252.png" width="220" alt="microsoft/fluentui-system-icons preview"></a></td>
<td valign="top"><a name="t-200263452252"></a><a href="https://github.com/microsoft/fluentui-system-icons"><b>microsoft/fluentui-system-icons</b></a><br>
<sub>📄 AGENTS.md · HTML · 1.1 KB · ⭐ 11,082 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires running build, lint and test tasks through Nx, and using Nx MCP tools to inspect workspace structure, project details, configuration docs and errors.<br>
<sub><b>For</b>: Contributors using AI agents in an Nx monorepo such as this icon library.</sub><br>
<sub><b>Red lines</b>: Prefers Nx over calling underlying tools directly; advises consulting Nx docs rather than assuming configuration behavior.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/fluentui-system-icons/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/47ng/nuqs"><img src="assets/previews/200262932920.png" width="220" alt="47ng/nuqs preview"></a></td>
<td valign="top"><a name="t-200262932920"></a><a href="https://github.com/47ng/nuqs"><b>47ng/nuqs</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.7 KB · ⭐ 10,932 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pnpm with root Turbo test filtering, the pinned Node version, and a passing full build, unit, type and end-to-end suite before tasks count as done.<br>
<sub><b>For</b>: Contributors to a TypeScript pnpm monorepo for a React URL-state library</sub><br>
<sub><b>Red lines</b>: Do not invoke package test scripts directly; leave no new unresolved TODOs or stray console logs.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run test --filter nuqs</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/47ng/nuqs/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/MudBlazor/MudBlazor"><img src="assets/previews/200288428676.png" width="220" alt="MudBlazor/MudBlazor preview"></a></td>
<td valign="top"><a name="t-200288428676"></a><a href="https://github.com/MudBlazor/MudBlazor"><b>MudBlazor/MudBlazor</b></a><br>
<sub>📄 AGENTS.md · C# · 41.2 KB · ⭐ 10,689 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires scoped, filtered dotnet test and build loops per change type, a final format pass, and Blazor component rules for parameter state, rendering, accessibility and docs.<br>
<sub><b>For</b>: C# Blazor component library contributors working on MudBlazor or similar codebases</sub><br>
<sub><b>Red lines</b>: No new heavy dependencies without approval, editing generated docs tests, overwriting component parameters, hard-coded colors, ignored warnings, or piped dotnet output.</sub><br>
<sub><b>Verify with</b>: <code>dotnet build src/MudBlazor/MudBlazor.csproj -f net11.0 -p:SkipBunCompile=true</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/MudBlazor/MudBlazor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/serbanghita/Mobile-Detect"><img src="assets/previews/2005627682.png" width="220" alt="serbanghita/Mobile-Detect preview"></a></td>
<td valign="top"><a name="t-2005627682"></a><a href="https://github.com/serbanghita/Mobile-Detect"><b>serbanghita/Mobile-Detect</b></a><br>
<sub>📄 CLAUDE.md · PHP · 3.0 KB · ⭐ 10,684 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires PHPUnit, PHPCS, PHPStan and PHPBench commands, rebasing onto the 4.x branch, version bumps on tags, and dated performance log entries.<br>
<sub><b>For</b>: Contributors to a PHP 8 device-detection library with benchmark tracking</sub><br>
<sub><b>Red lines</b>: Do not edit earlier sections of PERFORMANCE.md; rebase onto 4.x rather than main or master.</sub><br>
<sub><b>Verify with</b>: <code>vendor/bin/phpunit -v -c tests/phpunit.xml</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/serbanghita/Mobile-Detect/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rolling-scopes/rsschool-app"><img src="assets/previews/200134417832.png" width="220" alt="rolling-scopes/rsschool-app preview"></a></td>
<td valign="top"><a name="t-200134417832"></a><a href="https://github.com/rolling-scopes/rsschool-app"><b>rolling-scopes/rsschool-app</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.8 KB · ⭐ 10,384 · 🕒 Rules as of 2026-12-24 · ⚖️ MPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires lint, test, compile and format runs after any file change, forbids deploy commands, and sets a plain-English documentation style.<br>
<sub><b>For</b>: TypeScript npm workspace teams wanting agents to pass checks before finishing</sub><br>
<sub><b>Red lines</b>: No deploy commands; no emojis, obvious comments or trailing periods on list items in documentation.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rolling-scopes/rsschool-app/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/anthropics/claude-for-legal"><img src="assets/previews/2001217153065.png" width="220" alt="anthropics/claude-for-legal preview"></a></td>
<td valign="top"><a name="t-2001217153065"></a><a href="https://github.com/anthropics/claude-for-legal"><b>anthropics/claude-for-legal</b></a><br>
<sub>📄 CLAUDE.md · Python · 5.9 KB · ⭐ 10,315 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires plugin schema validation, tool-scope lint and JSON checks before pull requests, plus marketplace naming invariants and restricted orchestrator tools.<br>
<sub><b>For</b>: Contributors to Claude Code plugin marketplaces editing skills, agents, manifests or cookbooks</sub><br>
<sub><b>Red lines</b>: Ask before re-sorting the marketplace list or unifying ignore files; consult vendors before changing their content; orchestrators get no MCP or write tools.</sub><br>
<sub><b>Verify with</b>: <code>python3 scripts/lint-tool-scope.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/anthropics/claude-for-legal/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/cassandra"><img src="assets/previews/200206424.png" width="220" alt="apache/cassandra preview"></a></td>
<td valign="top"><a name="t-200206424"></a><a href="https://github.com/apache/cassandra"><b>apache/cassandra</b></a><br>
<sub>📄 AGENTS.md · Java · 4.3 KB · ⭐ 10,203 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Ant-only builds through helper scripts, targeted tests with regression coverage, and code checks, while protecting generated sources and managed dependencies.<br>
<sub><b>For</b>: Contributors using AI agents on Apache Cassandra&#x27;s Java database codebase.</sub><br>
<sub><b>Red lines</b>: No other build tools, dependency installs, full test runs, unrequested commits, secrets, or edits to generated or library files. Ask before changing CQL grammar.</sub><br>
<sub><b>Verify with</b>: <code>.build/check-code.sh -s</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/cassandra/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/webdriverio/webdriverio"><img src="assets/previews/2002296970.png" width="220" alt="webdriverio/webdriverio preview"></a></td>
<td valign="top"><a name="t-2002296970"></a><a href="https://github.com/webdriverio/webdriverio"><b>webdriverio/webdriverio</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 11.2 KB · ⭐ 9,910 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps each kind of change to a minimum test command, assigns package ownership in a pnpm monorepo, and forbids hand-editing generated files.<br>
<sub><b>For</b>: Contributors and coding agents changing the WebdriverIO TypeScript monorepo.</sub><br>
<sub><b>Red lines</b>: No hand-edits to build output or generated files, no switching package manager, no hiding flaky tests with retries or weaker assertions, no committing generated docs.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run test:changed</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/webdriverio/webdriverio/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/seatunnel"><img src="assets/previews/20099412308.png" width="220" alt="apache/seatunnel preview"></a></td>
<td valign="top"><a name="t-20099412308"></a><a href="https://github.com/apache/seatunnel"><b>apache/seatunnel</b></a><br>
<sub>📄 AGENTS.md · Java · 8.6 KB · ⭐ 9,900 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Spotless formatting and a Maven verify before changes, IT updates where E2E tests exist, backward-compatible configs and APIs, and English and Chinese docs.<br>
<sub><b>For</b>: Java contributors to SeaTunnel connectors, transforms or the Zeta engine</sub><br>
<sub><b>Red lines</b>: No removing or renaming config options, breaking public APIs, wildcard imports, logging credentials, unnecessary dependencies, unrelated refactors, or duplicating existing pull requests.</sub><br>
<sub><b>Verify with</b>: <code>./mvnw -q -DskipTests verify</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/seatunnel/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/darknessomi/musicbox"><img src="assets/previews/20022628919.png" width="220" alt="darknessomi/musicbox preview"></a></td>
<td valign="top"><a name="t-20022628919"></a><a href="https://github.com/darknessomi/musicbox"><b>darknessomi/musicbox</b></a><br>
<sub>📄 AGENTS.md · Python · 2.1 KB · ⭐ 9,877 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets uv-run Ruff, ty, pytest and build checks, and directs headless agents to use CLI subcommands instead of the curses interface.<br>
<sub><b>For</b>: Contributors and cloud agents working on a Python 3.10+ terminal music player</sub><br>
<sub><b>Red lines</b>: The interactive interface needs a real terminal; no dependency reinstall needed. ty warnings are not failures. Login is QR-code only.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest -q --tb=short</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/darknessomi/musicbox/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/falconry/falcon"><img src="assets/previews/2007040500.png" width="220" alt="falconry/falcon preview"></a></td>
<td valign="top"><a name="t-2007040500"></a><a href="https://github.com/falconry/falcon"><b>falconry/falcon</b></a><br>
<sub>📄 AGENTS.md · Python · 6.0 KB · ⭐ 9,824 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires tox gates with 100% branch coverage, Ruff, mypy and docs checks, plus WSGI/ASGI parity and news fragments for functionality changes.<br>
<sub><b>For</b>: Contributors using coding agents on the Falcon Python WSGI/ASGI web framework</sub><br>
<sub><b>Red lines</b>: No agent-opened pull requests, issues, comments or checklist ticks; no invented issue numbers or author handles; no bulk rewrite of percent formatting.</sub><br>
<sub><b>Verify with</b>: <code>tox -e ruff,pep8,pep8-docstrings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/falconry/falcon/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/xorbitsai/inference"><img src="assets/previews/200653496050.png" width="220" alt="xorbitsai/inference preview"></a></td>
<td valign="top"><a name="t-200653496050"></a><a href="https://github.com/xorbitsai/inference"><b>xorbitsai/inference</b></a><br>
<sub>📄 AGENTS.md · Python · 7.9 KB · ⭐ 9,749 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires pre-commit checks, focused pytest runs, CI platform coverage for changed tests, regenerated model docs, and translation updates for changed English documentation.<br>
<sub><b>For</b>: Contributors to a Python model-serving project with a Next.js web UI</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Avoid editing vendored third-party code or generated model docs, broad refactors during localized fixes, and reverting users&#x27; existing changes unasked.</sub><br>
<sub><b>Verify with</b>: <code>pytest -vv path/to/test_file.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/xorbitsai/inference/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/miurla/morphic"><img src="assets/previews/200782539945.png" width="220" alt="miurla/morphic preview"></a></td>
<td valign="top"><a name="t-200782539945"></a><a href="https://github.com/miurla/morphic"><b>miurla/morphic</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 8.5 KB · ⭐ 9,436 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires lint, typecheck, format check, build and Vitest tests to pass before pull requests, and maps the Next.js app, AI, database and component directories.<br>
<sub><b>For</b>: Next.js and TypeScript developers using Bun on an AI search app</sub><br>
<sub><b>Red lines</b>: No pull requests adding search or AI providers or vendor integrations; run tests through the Vitest script, not Bun&#x27;s runner; anonymous mode only for single-user local use.</sub><br>
<sub><b>Verify with</b>: <code>bun lint &amp;&amp; bun typecheck &amp;&amp; bun format:check &amp;&amp; bun run build &amp;&amp; bun run test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/miurla/morphic/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/kata-containers/kata-containers"><img src="assets/previews/200113404957.png" width="220" alt="kata-containers/kata-containers preview"></a></td>
<td valign="top"><a name="t-200113404957"></a><a href="https://github.com/kata-containers/kata-containers"><b>kata-containers/kata-containers</b></a><br>
<sub>📄 AGENTS.md · Rust · 23.0 KB · ⭐ 9,396 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires per-component check and test runs, static checks and per-commit builds, with bug fixes mirrored across Go and Rust runtimes and new features only in Rust.<br>
<sub><b>For</b>: Kata Containers contributors using AI agents on Rust and Go runtime code</sub><br>
<sub><b>Red lines</b>: No GitHub posting, no writing commit, PR or issue prose for the user, no rewriting outside history or unasked irreversible actions; no new Go runtime features.</sub><br>
<sub><b>Verify with</b>: <code>make -C src/agent check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/kata-containers/kata-containers/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OutlineFoundation/outline-apps"><img src="assets/previews/200125118418.png" width="220" alt="OutlineFoundation/outline-apps preview"></a></td>
<td valign="top"><a name="t-200125118418"></a><a href="https://github.com/OutlineFoundation/outline-apps"><b>OutlineFoundation/outline-apps</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.2 KB · ⭐ 9,313 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the client, server manager and infrastructure components, sets npm run action as the build and test entry point, and requires testing AI-generated fixes.<br>
<sub><b>For</b>: Contributors to a TypeScript and Go monorepo with Electron and Cordova apps.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, iOS, Android</sub><br>
<sub><b>Red lines</b>: Do not submit unverified one-shot AI fixes; follow CONTRIBUTING.md; new web components use Lit; whole-codebase auto-formatting works only on Linux.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint:gts</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OutlineFoundation/outline-apps/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tsparticles/tsparticles"><img src="assets/previews/200238514517.png" width="220" alt="tsparticles/tsparticles preview"></a></td>
<td valign="top"><a name="t-200238514517"></a><a href="https://github.com/tsparticles/tsparticles"><b>tsparticles/tsparticles</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 12.0 KB · ⭐ 9,196 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pnpm with Nx for builds, Vitest and lint checks before commits, strict import sorting, and rebuilding dependent packages after engine changes.<br>
<sub><b>For</b>: Contributors and coding agents on a pnpm and Nx TypeScript monorepo.</sub><br>
<sub><b>Red lines</b>: No bypassing Husky hooks, guessing Nx CLI flags, or using any in exported types; avoid per-frame allocations and unnecessary global mutation.</sub><br>
<sub><b>Verify with</b>: <code>pnpm exec vitest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tsparticles/tsparticles/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/tsparticles/tsparticles/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Nutlope/aicommits"><img src="assets/previews/200601399291.png" width="220" alt="Nutlope/aicommits preview"></a></td>
<td valign="top"><a name="t-200601399291"></a><a href="https://github.com/Nutlope/aicommits"><b>Nutlope/aicommits</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.0 KB · ⭐ 9,135 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Lists pnpm build, type-check and test commands, maps the CLI&#x27;s source directories, and sets TypeScript ESM style conventions.<br>
<sub><b>For</b>: Contributors to a TypeScript ESM command-line tool that writes AI commit messages.</sub><br>
<sub><b>Verify with</b>: <code>pnpm type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Nutlope/aicommits/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/evilmartians/lefthook"><img src="assets/previews/200169250119.png" width="220" alt="evilmartians/lefthook preview"></a></td>
<td valign="top"><a name="t-200169250119"></a><a href="https://github.com/evilmartians/lefthook"><b>evilmartians/lefthook</b></a><br>
<sub>📄 AGENTS.md · Go · 2.0 KB · ⭐ 9,124 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires lint and unit tests before pull requests, schema regeneration after config changes, wrapped errors, and unchanged CLI exit codes, flags and output format.<br>
<sub><b>For</b>: Go contributors to a Git hooks CLI that values backwards compatibility.</sub><br>
<sub><b>Red lines</b>: No silently ignored errors, production panics, goroutine leaks or unsafe shell concatenation; user input is untrusted; PR descriptions must end by naming the agent and model.</sub><br>
<sub><b>Verify with</b>: <code>bin/lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/evilmartians/lefthook/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ever-co/gauzy"><img src="assets/previews/200189829392.png" width="220" alt="ever-co/gauzy preview"></a></td>
<td valign="top"><a name="t-200189829392"></a><a href="https://github.com/ever-co/gauzy"><b>ever-co/gauzy</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.4 KB · ⭐ 8,977 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires running build, lint and test tasks through Nx, using Nx MCP tools for workspace questions, and verifying critical Windows code searches with findstr.<br>
<sub><b>For</b>: TypeScript Nx monorepo contributors using AI agents, especially on Windows.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: Advises against calling underlying tools directly, assuming Nx configuration details, or trusting the built-in search alone for critical Windows searches.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ever-co/gauzy/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gosom/google-maps-scraper"><img src="assets/previews/200631285104.png" width="220" alt="gosom/google-maps-scraper preview"></a></td>
<td valign="top"><a name="t-200631285104"></a><a href="https://github.com/gosom/google-maps-scraper"><b>gosom/google-maps-scraper</b></a><br>
<sub>📄 AGENTS.md · Go · 1.2 KB · ⭐ 8,956 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Makefile targets for race-detecting tests, linting, vetting and formatting, plus Go conventions for imports, error wrapping, naming and context parameters.<br>
<sub><b>For</b>: Go developers and coding agents contributing to a Google Maps scraper.</sub><br>
<sub><b>Red lines</b>: Discourages magic numbers and frequent lint suppressions; any suppression needs an explanation.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gosom/google-maps-scraper/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/kean/Nuke"><img src="assets/previews/20032012751.png" width="220" alt="kean/Nuke preview"></a></td>
<td valign="top"><a name="t-20032012751"></a><a href="https://github.com/kean/Nuke"><b>kean/Nuke</b></a><br>
<sub>📄 AGENTS.md · Swift · 6.5 KB · ⭐ 8,704 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Swift test commands and CI script rules, requires compiled documentation samples, keeps removed APIs as unavailable stubs, and gates releases behind confirmations.<br>
<sub><b>For</b>: Contributors to Nuke, a Swift image-loading library for Apple platforms.</sub><br>
<sub><b>Runs on</b>: macOS, iOS</sub><br>
<sub><b>Red lines</b>: No regenerated llms files in pull requests, no performance loss for cleanliness, no AI attribution lines in commits, and irreversible release steps need approval.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/kean/Nuke/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/harbor-framework/harbor"><img src="assets/previews/2001032170083.png" width="220" alt="harbor-framework/harbor preview"></a></td>
<td valign="top"><a name="t-2001032170083"></a><a href="https://github.com/harbor-framework/harbor"><b>harbor-framework/harbor</b></a><br>
<sub>📄 AGENTS.md · Python · 16.9 KB · ⭐ 8,376 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Ruff fix, Ruff format and ty checks after code changes, defaults verification to unit tests, and maps agent, environment and adapter directories.<br>
<sub><b>For</b>: Python 3.12+ contributors adding agents, environments or benchmark adapters with uv.</sub><br>
<sub><b>Red lines</b>: No tests of CLI help or console output; avoid runtime asserts; prefer TaskGroup over gather; paginate large Supabase queries; append, don&#x27;t insert, in docs lists.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest tests/unit/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/harbor-framework/harbor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mediaelement/mediaelement"><img src="assets/previews/200802006.png" width="220" alt="mediaelement/mediaelement preview"></a></td>
<td valign="top"><a name="t-200802006"></a><a href="https://github.com/mediaelement/mediaelement"><b>mediaelement/mediaelement</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 6.7 KB · ⭐ 8,298 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires lint, Vitest, Vite build and Playwright Chromium checks after source, config or test changes, and keeps the pull-request CI workflow in step.<br>
<sub><b>For</b>: Contributors to a JavaScript media player library using Vite, Vitest and Playwright</sub><br>
<sub><b>Red lines</b>: No editing generated build output unless required, no class inheritance for features, no active-class toggle state, no separate HTML test fixtures, test media stays untracked.</sub><br>
<sub><b>Verify with</b>: <code>npm run test:all</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mediaelement/mediaelement/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vudovn/ag-kit"><img src="assets/previews/2001134109950.png" width="220" alt="vudovn/ag-kit preview"></a></td>
<td valign="top"><a name="t-2001134109950"></a><a href="https://github.com/vudovn/ag-kit"><b>vudovn/ag-kit</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 4.3 KB · ⭐ 8,259 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires regenerating manifests after managed component edits, sets per-package check, test and web build commands, and syncs release versions across files.<br>
<sub><b>For</b>: Maintainers of a Markdown agent kit with Node CLI, Python validators, Next.js docs.</sub><br>
<sub><b>Red lines</b>: Never hand-edit generated manifests or the dependency graph; keep the pre-tool safety hook narrow rather than turning it into a general linter.</sub><br>
<sub><b>Verify with</b>: <code>npm run check:agents</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vudovn/ag-kit/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/stride3d/stride"><img src="assets/previews/200136570231.png" width="220" alt="stride3d/stride preview"></a></td>
<td valign="top"><a name="t-200136570231"></a><a href="https://github.com/stride3d/stride"><b>stride3d/stride</b></a><br>
<sub>📄 AGENTS.md · C# · 9.7 KB · ⭐ 8,027 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Stride&#x27;s build and test rules for graphics API selection, local package versions and per-backend tests, plus when to add tests and upgrade docs.<br>
<sub><b>For</b>: Contributors and coding agents working on the Stride C# game engine and editor.</sub><br>
<sub><b>Runs on</b>: Linux, Windows, iOS, Android</sub><br>
<sub><b>Red lines</b>: No graphics API list override on local builds, no committed dev versions, no regex edits of XML or YAML, no local gold images, no build server shutdown.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/stride3d/stride/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/arktypeio/arktype"><img src="assets/previews/200193156479.png" width="220" alt="arktypeio/arktype preview"></a></td>
<td valign="top"><a name="t-200193156479"></a><a href="https://github.com/arktypeio/arktype"><b>arktypeio/arktype</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 8.5 KB · ⭐ 7,953 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires prChecks before pull requests, sharded @ark/aot tests run separately, lockstep version bumps, and set formatting and keyword-authoring conventions.<br>
<sub><b>For</b>: Contributors to the ArkType TypeScript validation monorepo using pnpm.</sub><br>
<sub><b>Red lines</b>: No semicolons or trailing commas; don&#x27;t state benchmark claims outside the claims file; don&#x27;t edit the generated migration reference; regex patterns must be anchored.</sub><br>
<sub><b>Verify with</b>: <code>pnpm prChecks</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/arktypeio/arktype/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tabulator-tables/tabulator"><img src="assets/previews/20044867148.png" width="220" alt="tabulator-tables/tabulator preview"></a></td>
<td valign="top"><a name="t-20044867148"></a><a href="https://github.com/tabulator-tables/tabulator"><b>tabulator-tables/tabulator</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 3.7 KB · ⭐ 7,843 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Jest, Playwright, lint and Rollup commands, maps core and module directories, warns about jsdom testing pitfalls, and requires issue URLs beside bug fixes and tests.<br>
<sub><b>For</b>: Contributors to a vanilla JavaScript table library using Jest and Playwright</sub><br>
<sub><b>Red lines</b>: Avoid adding integration tests inside pure-unit suites that leave globals mocked, asserting pixel layout in jsdom, or citing issues by bare number.</sub><br>
<sub><b>Verify with</b>: <code>npm run test:unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tabulator-tables/tabulator/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/midwayjs/midway"><img src="assets/previews/200140669486.png" width="220" alt="midwayjs/midway preview"></a></td>
<td valign="top"><a name="t-200140669486"></a><a href="https://github.com/midwayjs/midway"><b>midwayjs/midway</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.1 KB · ⭐ 7,754 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires tests for new or changed components, mwts linting reruns after code edits, commented declarations, standard pull request titles, and beginner-first component docs.<br>
<sub><b>For</b>: Contributors to a TypeScript pnpm and lerna monorepo of DI components</sub><br>
<sub><b>Red lines</b>: Avoid casually reverting lint-fix output; keep the managed OpenSpec block so it can be refreshed.</sub><br>
<sub><b>Verify with</b>: <code>npm run test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/midwayjs/midway/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/guardrails-ai/guardrails"><img src="assets/previews/200594609262.png" width="220" alt="guardrails-ai/guardrails preview"></a></td>
<td valign="top"><a name="t-200594609262"></a><a href="https://github.com/guardrails-ai/guardrails"><b>guardrails-ai/guardrails</b></a><br>
<sub>📄 CLAUDE.md · Python · 2.1 KB · ⭐ 7,713 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires wide pyproject ranges with patched versions pinned in poetry.lock, and passing lint, type and test gates before dependency changes are done.<br>
<sub><b>For</b>: Python Poetry library maintainers handling Dependabot security fixes without over-constraining users.</sub><br>
<sub><b>Red lines</b>: Do not raise version floors just to avoid a CVE, add environment markers for convenience, or install into system Python.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/guardrails-ai/guardrails/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Human-Agent-Society/reef"><img src="assets/previews/2001351879111.png" width="220" alt="Human-Agent-Society/reef preview"></a></td>
<td valign="top"><a name="t-2001351879111"></a><a href="https://github.com/Human-Agent-Society/reef"><b>Human-Agent-Society/reef</b></a><br>
<sub>📄 AGENTS.md · Python · 0.9 KB · ⭐ 7,624 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires pre-commit, mypy and pytest on contributing and changed suites in the repo&#x27;s virtualenv, and reporting any checks skipped.<br>
<sub><b>For</b>: Python contributors and coding agents working on Reef packages and recipes</sub><br>
<sub><b>Red lines</b>: No new suppressions or raised baselines to pass checks. AI assistance must be disclosed on issues and pull requests.</sub><br>
<sub><b>Verify with</b>: <code>python -m mypy</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Human-Agent-Society/reef/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ninenines/cowboy"><img src="assets/previews/2001460612.png" width="220" alt="ninenines/cowboy preview"></a></td>
<td valign="top"><a name="t-2001460612"></a><a href="https://github.com/ninenines/cowboy"><b>ninenines/cowboy</b></a><br>
<sub>📄 AGENTS.md · Erlang · 4.6 KB · ⭐ 7,529 · 🕒 Rules as of 2026-12-24 · ⚖️ ISC (commercial use generally allowed)</sub><br>
Requires building through make, a failing test before any bug fix, boundary-value tests, and integration tests for this Erlang HTTP server.<br>
<sub><b>For</b>: Erlang/OTP developers changing Cowboy or similar test-first HTTP server code.</sub><br>
<sub><b>Red lines</b>: No removing existing comments, unnecessary new comments, or unrequested documentation. Abort a bug fix if no failing test can be written.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ninenines/cowboy/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lance-format/lance"><img src="assets/previews/200511691380.png" width="220" alt="lance-format/lance preview"></a></td>
<td valign="top"><a name="t-200511691380"></a><a href="https://github.com/lance-format/lance"><b>lance-format/lance</b></a><br>
<sub>📄 AGENTS.md · Rust · 10.9 KB · ⭐ 7,478 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires tests for every fix and feature, clippy with warnings denied, stable file format compatibility, synced lockfiles, and Conventional Commits PR titles.<br>
<sub><b>For</b>: Rust data-format projects with Python and Java bindings needing compatibility discipline</sub><br>
<sub><b>Red lines</b>: No breaking public APIs or stable formats, merging untested code, leftover debug prints, drive-by refactors, or new features in legacy code paths.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy --all --tests --benches -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lance-format/lance/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Anil-matcha/suparagent"><img src="assets/previews/200645381450.png" width="220" alt="Anil-matcha/suparagent preview"></a></td>
<td valign="top"><a name="t-200645381450"></a><a href="https://github.com/Anil-matcha/suparagent"><b>Anil-matcha/suparagent</b></a><br>
<sub>📄 AGENTS.md · Python · 1.3 KB · ⭐ 7,408 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires targeted tests before the slow full backend suite, CI-supplied throwaway test settings, and exact reporting of passed, skipped, failed or interrupted checks.<br>
<sub><b>For</b>: Python backend and frontend repos with slow integration and end-to-end tests</sub><br>
<sub><b>Red lines</b>: No production credentials in tests, no weakening or removing CI coverage, and no reporting an incomplete run as a full pass.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Anil-matcha/suparagent/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/hathach/tinyusb"><img src="assets/previews/2006860771.png" width="220" alt="hathach/tinyusb preview"></a></td>
<td valign="top"><a name="t-2006860771"></a><a href="https://github.com/hathach/tinyusb"><b>hathach/tinyusb</b></a><br>
<sub>📄 CLAUDE.md · C · 4.6 KB · ⭐ 7,348 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pre-commit with unit tests, full example builds for affected boards, code-size checks, and hardware test batteries for USB device controller driver changes.<br>
<sub><b>For</b>: Embedded C teams maintaining a USB stack across many microcontroller boards.</sub><br>
<sub><b>Red lines</b>: No dynamic allocation or tabs, no added static-analysis suppressions, defer interrupt work to tasks, and keep hardware rig config files out of automated fixes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/hathach/tinyusb/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lewis6991/gitsigns.nvim"><img src="assets/previews/200305073313.png" width="220" alt="lewis6991/gitsigns.nvim preview"></a></td>
<td valign="top"><a name="t-200305073313"></a><a href="https://github.com/lewis6991/gitsigns.nvim"><b>lewis6991/gitsigns.nvim</b></a><br>
<sub>📄 AGENTS.md · Lua · 1.9 KB · ⭐ 7,334 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Stylua formatting, EmmyLua type annotations, regenerated help docs and passing Neovim functional tests before commits and pull requests.<br>
<sub><b>For</b>: Contributors to a Lua Neovim plugin with format, type and docs checks</sub><br>
<sub><b>Red lines</b>: Failed required local checks block progress unless the user explicitly approves. Read the commit and pull request guides before committing or pushing.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lewis6991/gitsigns.nvim/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/wasm-bindgen/wasm-pack"><img src="assets/previews/200121253762.png" width="220" alt="wasm-bindgen/wasm-pack preview"></a></td>
<td valign="top"><a name="t-200121253762"></a><a href="https://github.com/wasm-bindgen/wasm-pack"><b>wasm-bindgen/wasm-pack</b></a><br>
<sub>📄 AGENTS.md · Rust · 1.0 KB · ⭐ 7,316 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires cargo test, clippy and format checks, plus changelog, docs and test updates for changes, with a map of the source modules.<br>
<sub><b>For</b>: Contributors to wasm-pack, a Rust tool packaging crates for npm</sub><br>
<sub><b>Red lines</b>: Tool download and install changes must not break supported OS and architecture combinations.</sub><br>
<sub><b>Verify with</b>: <code>cargo test --all --locked</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/wasm-bindgen/wasm-pack/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/peetzweg/opendisplay"><img src="assets/previews/2001264883757.png" width="220" alt="peetzweg/opendisplay preview"></a></td>
<td valign="top"><a name="t-2001264883757"></a><a href="https://github.com/peetzweg/opendisplay"><b>peetzweg/opendisplay</b></a><br>
<sub>📄 AGENTS.md · Rust · 3.8 KB · ⭐ 7,163 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires unit tests plus runtime verification beyond a build, stable macOS debug identities, loopback receiver testing on Linux, and a release impact record before release merges.<br>
<sub><b>For</b>: Contributors to a cross-platform screen-sharing app with macOS and Rust Linux parts.</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: Don&#x27;t treat a build as verification, change debug bundle IDs or signing, re-sign after granting screen recording, or replace the release receiver app.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/peetzweg/opendisplay/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/oppia/oppia"><img src="assets/previews/20040687563.png" width="220" alt="oppia/oppia preview"></a></td>
<td valign="top"><a name="t-20040687563"></a><a href="https://github.com/oppia/oppia"><b>oppia/oppia</b></a><br>
<sub>📄 AGENTS.md · Python · 5.9 KB · ⭐ 7,076 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires full line and branch coverage for changed code, sets backend test and lint commands, and maps Oppia&#x27;s backend, frontend and scripts directories.<br>
<sub><b>For</b>: Contributors to a Python and Angular/TypeScript web app on Google App Engine.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No Any or unknown types in TypeScript, no file-wide pylint disables, and no presenting speculation as fact.</sub><br>
<sub><b>Verify with</b>: <code>python -m scripts.linters.run_lint_checks</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/oppia/oppia/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/marionettejs/marionette"><img src="assets/previews/2002965621.png" width="220" alt="marionettejs/marionette preview"></a></td>
<td valign="top"><a name="t-2002965621"></a><a href="https://github.com/marionettejs/marionette"><b>marionettejs/marionette</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 2.8 KB · ⭐ 7,054 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires proportionate checks, a rebuild before distribution or browser checks, public-import tests, and maps core, mixin, runtime and package source directories.<br>
<sub><b>For</b>: Contributors to the Marionette JavaScript framework library itself, not app consumers.</sub><br>
<sub><b>Red lines</b>: No publishing, ref pushes or model evaluations without task authorization; tests avoid private members and internal imports; no unjustified aliases or fallbacks.</sub><br>
<sub><b>Verify with</b>: <code>npm run build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/marionettejs/marionette/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
</table>

[↑ back to top](#top)

<a name="c-architecture"></a>

## Architecture and module boundaries

Codebase maps, layering invariants and where new code belongs.

<details>
<summary>Quick index: 325 repositories</summary>

[mattpocock/skills](#t-2001148788086) · [deepseek-ai/deepseek-harness](#t-2001333065091) · [react/react](#t-20010270250) · [anomalyco/opencode](#t-200975734319) · [ultraworkers/claw-code](#t-2001197021090) · [twbs/bootstrap](#t-2002126244) · [nextlevelbuilder/ui-ux-pro-max-skill](#t-2001106996539) · [langflow-ai/langflow](#t-200599320067) · [github/spec-kit](#t-2001042367133) · [excalidraw/excalidraw](#t-200231283452) · [rustdesk/rustdesk](#t-200299354207) · [pbakaus/impeccable](#t-2001097346685) · [electron/electron](#t-2009384267) · [paperclipai/paperclip](#t-2001170821064) · [thedotmack/claude-mem](#t-2001048065319) · [supabase/supabase](#t-200214587193) · [nexu-io/open-design](#t-2001223170290) · [localsend/localsend](#t-200578822531) · [vllm-project/vllm](#t-200599547518) · [KnowifyLab/Understand-Anything](#t-2001182081931) · [cheaper-inference/OmniRoute](#t-2001157102282) · [infiniflow/ragflow](#t-200730534580) · [bytedance/deer-flow](#t-200979115477) · [storytold/photocraft](#t-2001398080271) · [jesseduffield/lazygit](#t-200134017286) · [colbymchenry/codegraph](#t-2001137078255) · [apache/superset](#t-20039464018) · [shanraisshan/claude-code-best-practice](#t-2001087192965) · [thedaviddias/Front-End-Checklist](#t-200107111421) · [HKUDS/DeepTutor](#t-2001124219907) · [traefik/traefik](#t-20042408804) · [webpack/webpack](#t-2003678731) · [usememos/memos](#t-200436297812) · [marktext/marktext](#t-200110446844) · [ChromeDevTools/chrome-devtools-mcp](#t-2001054793726) · [router-for-me/CLIProxyAPI](#t-2001012087571) · [MemPalace/mempalace](#t-2001201656210) · [appwrite/appwrite](#t-200180190854) · [herdrdev/herdr](#t-2001193909050) · [TryGhost/Ghost](#t-2009852918) · [KeygraphHQ/shannon](#t-2001065059442) · [CherryHQ/cherry-studio](#t-200805155266) · [QuantumNous/new-api](#t-200717197250) · [dbeaver/dbeaver](#t-20044662669) · [yetone/magpie](#t-2001383809012) · [team-spotube/spotube](#t-200338719962) · [cypress-io/cypress](#t-20031629751) · [calcom/cal.diy](#t-200350360184) · [HKUDS/nanobot](#t-2001147094660) · [LibreChat-AI/LibreChat](#t-200600596928) · [siyuan-note/siyuan](#t-200291438522) · [DIYgod/RSSHub](#t-200127769231) · [prisma/orm](#t-200192925833) · [files-community/Files](#t-200164140756) · [juanfont/headscale](#t-200273871859) · [milvus-io/milvus](#t-200208728772) · [reactive-resume/reactive-resume](#t-200249995750) · [langchain-ai/langgraph](#t-200676672661) · [payloadcms/payload](#t-200327089870) · [logseq/logseq](#t-200266231149) · [grpc/grpc](#t-20027729880) · [vercel-labs/skills](#t-2001134543109) · [colinhacks/zod](#t-200245704608) · [gitroomhq/postiz-app](#t-200664013991) · [HeyPuter/puter](#t-200766341786) · [duckdb/duckdb](#t-200138754790) · [sxyazi/yazi](#t-200663900193) · [ShareX/ShareX](#t-20013428264) · [frappe/erpnext](#t-2001864233) · [anthropics/financial-services](#t-2001165056385) · [facebookresearch/faiss](#t-20081227005) · [can1357/oh-my-pi](#t-2001125856365) · [AlexsJones/llmfit](#t-2001158588224) · [JCodesMore/ai-website-cloner-template](#t-2001180745961) · [HKUDS/LightRAG](#t-200866513204) · [styled-components/styled-components](#t-20065794292) · [DioxusLabs/dioxus](#t-200329782568) · [Kong/insomnia](#t-20056899284) · [spacedriveapp/spacedrive](#t-200410749029) · [TriliumNext/Trilium](#t-20092111509) · [RSSNext/Folo](#t-200783512367) · [ant-design/ant-design-pro](#t-200101394335) · [anywhere-labs/dsh-desktop](#t-2001333321333) · [alibaba/arthas](#t-200146633589) · [utmapp/UTM](#t-200181042062) · [jdx/mise](#t-200586920414) · [meta/astryx](#t-2001131202426) · [hiddify/hiddify-app](#t-200643504282) · [sahat/hackathon-starter](#t-20014370955) · [pcottle/learnGitBranching](#t-2005405654) · [topoteretes/cognee](#t-200679343504) · [projectdiscovery/nuclei](#t-200252813491) · [BigPizzaV3/CodexPlusPlus](#t-2001230751102) · [Zackriya-Solutions/meetily](#t-200908589694) · [decolua/9router](#t-2001128025899) · [podman-container-tools/podman](#t-200109145553) · [remix-run/remix](#t-200307489284) · [atuinsh/atuin](#t-200301244405) · [filamentphp/filament](#t-200248372441) · [floci-io/floci](#t-2001160497244) · [conductor-oss/conductor](#t-200728981719) · [meta/rocksdb](#t-2006934395) · [ReactiveX/rxjs](#t-20032247847) · [every-app/open-seo](#t-2001168753718) · [nanocoai/nanoclaw](#t-2001146738089) · [transloadit/uppy](#t-20046273445) · [helm/helm](#t-20043723161) · [kestra-io/kestra](#t-200204164353) · [Genesis-Embodied-AI/genesis-world](#t-200712225112) · [jitsi/jitsi-meet](#t-20015225670) · [maotoumao/MusicFree](#t-200527600676) · [alibaba/page-agent](#t-2001062458369) · [huggingface/lerobot](#t-200748713144) · [citrolabs/ego-lite](#t-2001212503250) · [requarks/wiki](#t-20065848095) · [swagger-api/swagger-ui](#t-2002055965) · [phuryn/pm-skills](#t-2001170266927) · [agentskills/agentskills](#t-2001117639997) · [Wox-launcher/Wox](#t-20015315789) · [eslint/eslint](#t-20011061773) · [DuarteSantos8/openGym](#t-2001305213943) · [walkinglabs/learn-harness-engineering](#t-2001195243030) · [VoltAgent/awesome-claude-code-subagents](#t-2001029036679) · [deepset-ai/haystack](#t-200221654678) · [langbot-app/LangBot](#t-200575321313) · [pascalorg/editor](#t-2001077819522) · [apache/flink](#t-20020587599) · [bendlang/bend](#t-200684776900) · [XiaoYouChR/Ghost-Downloader-3](#t-200679086250) · [experientiallabs/experiential](#t-2001279659344) · [NativeScript/NativeScript](#t-20031492490) · [docmirror/dev-sidecar](#t-200299584778) · [homebridge/homebridge](#t-20027388642) · [temporalio/temporal](#t-200215654064) · [MaaAssistantArknights/MaaAssistantArknights](#t-200384520418) · [apache/skywalking](#t-20045721011) · [go-delve/delve](#t-20019994257) · [super-productivity/super-productivity](#t-20078243781) · [CymChad/BaseRecyclerViewAdapterHelper](#t-20055886798) · [onevcat/Kingfisher](#t-20033486016) · [krayin/laravel-crm](#t-200374132359) · [PrefectHQ/prefect](#t-200139199684) · [coleam00/Archon](#t-200929121414) · [meta/lexical](#t-200318341089) · [JanDeDobbeleer/oh-my-posh](#t-200175405157) · [Skyvern-AI/skyvern](#t-200764723738) · [kriasoft/react-starter-kit](#t-20018840003) · [saleor/saleor](#t-2008162715) · [czlonkowski/n8n-mcp](#t-200997890921) · [Usagi-org/ai-goofish-monitor](#t-2001020672081) · [forem/forem](#t-20073648678) · [tangency-labs/solidcraft](#t-2001409246014) · [google/adk-python](#t-200958830659) · [ai-openshell/openshell](#t-2001166129534) · [tiann/KernelSU](#t-200576303915) · [appium/appium](#t-2007530570) · [redis/go-redis](#t-2005179099) · [vulhub/vulhub](#t-20087699760) · [ColorlibHQ/gentelella](#t-20035658863) · [vitessio/vitess](#t-20011008207) · [triton-lang/triton](#t-20023496542) · [firecrawl/pdf-inspector](#t-2001151702019) · [a2ui-project/a2ui](#t-2001063641074) · [storytold/filmcraft](#t-2001398091865) · [go-playground/validator](#t-20030711774) · [ccusage/ccusage](#t-200992755069) · [docker-mailserver/docker-mailserver](#t-20033037215) · [xtool-org/xtool](#t-200889784913) · [laoma528/awesome-zhuiju-free](#t-2001260652867) · [nukeop/nuclear](#t-20068968979) · [lidge-jun/opencodex](#t-2001273824907) · [babalae/better-genshin-impact](#t-200683560668) · [eggjs/egg](#t-20061421257) · [gfx-rs/wgpu](#t-200148686316) · [subquery/subql](#t-200321530801) · [tusen-ai/naive-ui](#t-200373855820) · [bluesky-social/social-app](#t-200501027541) · [Tracer-Cloud/opensre](#t-2001133141258) · [pipecat-ai/pipecat](#t-200736272311) · [leon-ai/leon](#t-200169975410) · [MarlinFirmware/Marlin](#t-2002200856) · [ParadevAI/Paradev](#t-2001080370450) · [apache/brpc](#t-200102343794) · [playcanvas/engine](#t-20019696006) · [MODSetter/SurfSense](#t-200835975784) · [koel/koel](#t-20047495360) · [ionic-team/capacitor](#t-200111241370) · [Arindam200/awesome-ai-apps](#t-200933701586) · [getlantern/lantern](#t-2001380117) · [akitaonrails/ai-memory](#t-2001246148135) · [The-PR-Agent/pr-agent](#t-200662766482) · [storytold/lightcraft](#t-2001398185212) · [argoproj/argo-workflows](#t-200100982449) · [GreyDGL/PentestGPT](#t-200607013954) · [cloudflare/cloudflared](#t-200106867604) · [suitenumerique/docs](#t-200741012134) · [OrcaSlicer/OrcaSlicer](#t-200514553345) · [l0ng-ai/openidea](#t-2001428347546) · [CoplayDev/unity-mcp](#t-200950564038) · [diegomura/react-pdf](#t-20071293321) · [FreshRSS/FreshRSS](#t-2006322699) · [alibaba/MNN](#t-200181436799) · [lwouis/alt-tab-macos](#t-200202353432) · [amnezia-vpn/amnezia-client](#t-200315035371) · [ACE-Music/ACE-Step-1.5](#t-2001050131556) · [mikefarah/yq](#t-20043225113) · [passteque/gluetun](#t-200120530079) · [tracel-ai/burn](#t-200515368123) · [GLips/Figma-Context-MCP](#t-200931892749) · [electric-sql/pglite](#t-200759893102) · [Snapchat/Valdi](#t-2001091200903) · [YishenTu/claudian](#t-2001110782890) · [modelscope/ms-swift](#t-200673412924) · [goreleaser/goreleaser](#t-20077071454) · [quarkusio/quarkus](#t-200139914932) · [mltframework/shotcut](#t-2004118776) · [Kanaries/pygwalker](#t-200602389947) · [zitadel/zitadel](#t-200247714750) · [e2e-inc/e2e](#t-2001308631234) · [amir20/dozzle](#t-200155297903) · [CodebuffAI/freebuff](#t-200826515105) · [wanghongenpin/proxypin](#t-200649662864) · [nanobrowser/nanobrowser](#t-200910418754) · [pollen-robotics/microduck](#t-2001315850547) · [thunderbird/thunderbird-android](#t-2001326671) · [OpenWhispr/openwhispr](#t-2001004647857) · [TencentCloud/Octop](#t-2001293600453) · [fuma-nama/fumadocs](#t-200661644448) · [mrexodia/ida-pro-mcp](#t-200954963562) · [run-llama/liteparse](#t-2001153982569) · [redis/redis-py](#t-200363150) · [cookiecutter/cookiecutter-django](#t-20012115269) · [jrouwe/JoltPhysics](#t-200395341383) · [vrtmrz/obsidian-livesync](#t-200416356262) · [wechat-article/wechat-article-exporter](#t-200830077101) · [TwiN/gatus](#t-200206214867) · [tw93/Kami](#t-2001216173720) · [Wei-Shaw/claude-relay-service](#t-2001019432584) · [jo-inc/camofox-browser](#t-2001142274728) · [laradock/laradock](#t-20041152295) · [meshery/meshery](#t-200157554479) · [boardgameio/boardgame.io](#t-200111614342) · [zubair-trabzada/geo-seo-claude](#t-2001160693255) · [mas-cli/mas](#t-20040092232) · [lostindark/DriverStoreExplorer](#t-20061176492) · [dreamhunter2333/cloudflare_temp_email](#t-200678900558) · [Leantime/leantime](#t-20029745084) · [cloudflare/cloudflare-os](#t-2001211925923) · [nasa/fprime](#t-20095114723) · [quickwit-oss/quickwit](#t-200357707809) · [homer-dashboard/homer](#t-200137308006) · [BrasilAPI/BrasilAPI](#t-200237140949) · [FluentRead/FluentRead](#t-200734569425) · [bunkerity/bunkerweb](#t-200203456148) · [voxel51/fiftyone](#t-200257913595) · [spinabot/brigade](#t-2001274498048) · [dmtrKovalenko/fff](#t-2001029972503) · [tui-cs/Terminal.Gui](#t-200113807330) · [blinkospace/blinko](#t-200877230294) · [tambo-ai/tambo](#t-200815634288) · [pocket-id/pocket-id](#t-200841141075) · [huggingface/chat-ui](#t-200603085008) · [aws/amazon-sagemaker-examples](#t-200107937815) · [go-vgo/robotgo](#t-20069269563) · [evershopcommerce/evershop](#t-200364854508) · [droidrun/mobilerun](#t-200965313467) · [runcat-dev/RunCat365](#t-200285618804) · [xo/usql](#t-20083678416) · [usekaneo/kaneo](#t-200910422636) · [SeaQL/sea-orm](#t-200337322967) · [StylishThemes/GitHub-Dark](#t-2001219740) · [funstory-ai/BabelDOC](#t-200887914303) · [telekom-security/tpotce](#t-20027275442) · [tobymao/sqlglot](#t-200347277349) · [cloudflare/workerd](#t-200537085161) · [zuiidea/antd-admin](#t-20050334710) · [zenstory-ai/oh-story](#t-2001218208502) · [prusa3d/PrusaSlicer](#t-20052882701) · [mediago-dev/mediago](#t-200334485392) · [nhost/nhost](#t-200337414495) · [lollipopkit/ServerBox](#t-200405856817) · [webstudio-is/webstudio](#t-200469267771) · [CoreBunch/Instatic](#t-2001225753223) · [firezone/firezone](#t-200257787813) · [open-circle/valibot](#t-200663456281) · [jonobr1/two.js](#t-2005694937) · [tryatlas/atlas](#t-2001238992253) · [OneDragon-Anything/ZenlessZoneZero-OneDragon](#t-200811824730) · [agegr/pi-web](#t-2001188718672) · [fluxcd/flux2](#t-200258469100) · [egoist/mygo](#t-2001389416650) · [NomaDamas/k-skill](#t-2001190815318) · [withastro/flue](#t-2001152451571) · [openshift/origin](#t-20022442668) · [plastic-labs/honcho](#t-200689777286) · [Sylius/Sylius](#t-2002717549) · [schachmat/wego](#t-20026971815) · [six2dez/reconftw](#t-200325671936) · [nxtrace/NTrace-core](#t-200491101744) · [podman-desktop/podman-desktop](#t-200465844859) · [devlikeapro/waha](#t-200305646330) · [anomalyco/models.dev](#t-200996360053) · [dequelabs/axe-core](#t-20037205440) · [eternityspring/shuohao-skills](#t-2001325096132) · [htdt/godogen](#t-2001151667698) · [predis/predis](#t-200364315) · [evrone/go-clean-template](#t-200330616364) · [mnfst/llm-gateway](#t-200542185751) · [shiaho777/web-to-app](#t-2001104341840) · [tokio-rs/topcoat](#t-2001200534650) · [imaNNeo/fl_chart](#t-200186255460) · [TraderAlice/OpenAlice](#t-2001161025758) · [labring/laf](#t-200345325717) · [648540858/wvp-GB28181-pro](#t-200312830970) · [Blazity/next-enterprise](#t-200630874227) · [Kiranism/next-shadcn-dashboard-starter](#t-200713376647) · [jbaysolutions/vue-grid-layout](#t-20061133599) · [pyrefly-org/pyrefly](#t-200935685654) · [enricoros/big-AGI](#t-200615928156) · [epoko77-ai/im-not-ai](#t-2001220000506) · [nuxt/ui](#t-200428329515) · [luolangaga/tubatools](#t-2001248769131) · [un-pany/v3-admin-vite](#t-200483688672) · [vllm-project/semantic-router](#t-2001045247072) · [fullstackhero/dotnet-starter-kit](#t-200398181340)

</details>

<table>
<tr>
<td width="240" valign="top"><a href="https://github.com/mattpocock/skills"><img src="assets/previews/2001148788086.png" width="220" alt="mattpocock/skills preview"></a></td>
<td valign="top"><a name="t-2001148788086"></a><a href="https://github.com/mattpocock/skills"><b>mattpocock/skills</b></a><br>
<sub>📄 AGENTS.md · Shell · 4.1 KB · ⭐ 356,696 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps skill folders into promoted and unpromoted buckets, requiring README, plugin manifest and docs entries to stay in sync with promoted skills.<br>
<sub><b>For</b>: Maintainers of agent skill collections shipped as Claude Code plugins</sub><br>
<sub><b>Red lines</b>: No em-dashes in repo prose; unpromoted skills stay out of the top-level README and plugin manifest, and get no docs page.</sub><br>
<sub><b>Verify with</b>: <code>claude plugin validate . --strict</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mattpocock/skills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/deepseek-ai/deepseek-harness"><img src="assets/previews/2001333065091.png" width="220" alt="deepseek-ai/deepseek-harness preview"></a></td>
<td valign="top"><a name="t-2001333065091"></a><a href="https://github.com/deepseek-ai/deepseek-harness"><b>deepseek-ai/deepseek-harness</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 16.1 KB · ⭐ 299,723 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires new behavior to use plugin extension points, model-visible input to be session-logged, released Session data preserved, and relevant local checks before pushing.<br>
<sub><b>For</b>: TypeScript pnpm monorepo contributors building a Cordis plugin-based agent harness.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: No committing credentials, altering committed Session generations, new casts to unknown, editing archived notes, launching apps outside dsh profiles, or unprotected force pushes.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run typecheck &amp;&amp; pnpm run lint &amp;&amp; pnpm run duplication</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/react/react"><img src="assets/previews/20010270250.png" width="220" alt="react/react preview"></a></td>
<td valign="top"><a name="t-20010270250"></a><a href="https://github.com/react/react"><b>react/react</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 0.4 KB · ⭐ 251,526 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the monorepo split between React and the React Compiler, and locates the active Rust compiler port&#x27;s plans, implementation and branch.<br>
<sub><b>For</b>: Contributors to the React monorepo, especially those on the Rust compiler port</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/react/react/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/anomalyco/opencode"><img src="assets/previews/200975734319.png" width="220" alt="anomalyco/opencode preview"></a></td>
<td valign="top"><a name="t-200975734319"></a><a href="https://github.com/anomalyco/opencode"><b>anomalyco/opencode</b></a><br>
<sub>📄 AGENTS.md · Rust · 21.0 KB · ⭐ 235,885 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets dependency direction between Schema, Core, Protocol, Server and Client, session durability and plugin-loading rules, plus check, testing and PR conventions.<br>
<sub><b>For</b>: Contributors to a Bun/TypeScript monorepo with Effect services and a Rust desktop app</sub><br>
<sub><b>Runs on</b>: Windows, Web</sub><br>
<sub><b>Red lines</b>: No hand edits to generated clients, no Changesets, no star or aliased imports, no tests from repo root, no server waiting on plugin loading.</sub><br>
<sub><b>Verify with</b>: <code>bun run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/anomalyco/opencode/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ultraworkers/claw-code"><img src="assets/previews/2001197021090.png" width="220" alt="ultraworkers/claw-code preview"></a></td>
<td valign="top"><a name="t-2001197021090"></a><a href="https://github.com/ultraworkers/claw-code"><b>ultraworkers/claw-code</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Rust · 7.3 KB · ⭐ 194,121 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Rust CLI agent workspace and its Python parity code, sets fmt, clippy and test gates, and forbids unsafe code and direct pushes to main.<br>
<sub><b>For</b>: Contributors and coding agents working on a Rust CLI agent harness</sub><br>
<sub><b>Red lines</b>: No unsafe code, direct pushes to main, installing the deprecated crates.io package, or automated merging or closing of remote PRs and issues.</sub><br>
<sub><b>Verify with</b>: <code>cd rust &amp;&amp; cargo test --workspace</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ultraworkers/claw-code/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/ultraworkers/claw-code/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/twbs/bootstrap"><img src="assets/previews/2002126244.png" width="220" alt="twbs/bootstrap preview"></a></td>
<td valign="top"><a name="t-2002126244"></a><a href="https://github.com/twbs/bootstrap"><b>twbs/bootstrap</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 7.9 KB · ⭐ 175,662 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets SCSS module, token and layer conventions, TypeScript component patterns, docs authoring rules, and lint and build checks for Bootstrap v6 alpha.<br>
<sub><b>For</b>: Contributors working on Bootstrap&#x27;s Sass, TypeScript components and Astro docs</sub><br>
<sub><b>Red lines</b>: No editing generated build output, no Sass @import, no Sass lighten or darken functions, no raw radius or transition properties, no replacing smart punctuation.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/twbs/bootstrap/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill"><img src="assets/previews/2001106996539.png" width="220" alt="nextlevelbuilder/ui-ux-pro-max-skill preview"></a></td>
<td valign="top"><a name="t-2001106996539"></a><a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill"><b>nextlevelbuilder/ui-ux-pro-max-skill</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 11.1 KB · ⭐ 169,338 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the source-of-truth data, scripts and templates, requires syncing them into mirrored copies checked by CI, and forbids direct pushes to main.<br>
<sub><b>For</b>: Contributors to a Python UI design skill with an npm CLI installer</sub><br>
<sub><b>Red lines</b>: No direct pushes to main; use a branch and pull request. Edit data and scripts in the source directory, then sync mirrors. No symlinks.</sub><br>
<sub><b>Verify with</b>: <code>npm run check:assets</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/langflow-ai/langflow"><img src="assets/previews/200599320067.png" width="220" alt="langflow-ai/langflow preview"></a></td>
<td valign="top"><a name="t-200599320067"></a><a href="https://github.com/langflow-ai/langflow"><b>langflow-ai/langflow</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 14.9 KB · ⭐ 157,467 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the backend, frontend, bundle and lfx packages with their dependency direction and RBAC guards, and forbids renaming component classes.<br>
<sub><b>For</b>: Contributors to a Python FastAPI and React monorepo building workflow components</sub><br>
<sub><b>Red lines</b>: Never rename component classes or use /next documentation links; leave generated model docs unchanged; fix new type diagnostics rather than adding them to the baseline.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/langflow-ai/langflow/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/langflow-ai/langflow/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/github/spec-kit"><img src="assets/previews/2001042367133.png" width="220" alt="github/spec-kit preview"></a></td>
<td valign="top"><a name="t-2001042367133"></a><a href="https://github.com/github/spec-kit"><b>github/spec-kit</b></a><br>
<sub>📄 AGENTS.md · Python · 3.9 KB · ⭐ 156,765 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Directs agents to specific design documents before changing CLI, MCP, integration, workflow or file I/O code, and requires PowerShell 7 parity and AI disclosure.<br>
<sub><b>For</b>: Contributors to a Python CLI toolkit using AI agents across multiple scripting languages</sub><br>
<sub><b>Red lines</b>: Avoid bare uv test runs outside the worktree&#x27;s virtualenv; behaviour changes need positive and negative tests; PR-body disclosure does not cover later AI activity.</sub><br>
<sub><b>Verify with</b>: <code>uv sync --extra test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/github/spec-kit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/excalidraw/excalidraw"><img src="assets/previews/200231283452.png" width="220" alt="excalidraw/excalidraw preview"></a></td>
<td valign="top"><a name="t-200231283452"></a><a href="https://github.com/excalidraw/excalidraw"><b>excalidraw/excalidraw</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 3.7 KB · ⭐ 138,006 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the monorepo&#x27;s packages and app, requires relative imports within packages, and sets DOM access, type override, test and Crowdin translation rules.<br>
<sub><b>For</b>: TypeScript and React monorepo contributors working on Excalidraw&#x27;s editor, app or translations.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No self-imports by package name; avoid global DOM access in new code; don&#x27;t commit translation edits straight to master&#x27;s locale files, which syncing overwrites.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test:typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/excalidraw/excalidraw/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/excalidraw/excalidraw/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rustdesk/rustdesk"><img src="assets/previews/200299354207.png" width="220" alt="rustdesk/rustdesk preview"></a></td>
<td valign="top"><a name="t-200299354207"></a><a href="https://github.com/rustdesk/rustdesk"><b>rustdesk/rustdesk</b></a><br>
<sub>📄 AGENTS.md · Rust · 20.8 KB · ⭐ 137,374 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps Rust, Flutter and web layers, and sets rules for minimal diffs, older-peer compatibility, async Tokio code, Android JNI exports, localization and regression tests.<br>
<sub><b>For</b>: Contributors and agents changing a Rust and Flutter cross-platform remote desktop app</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No bridge code generation, nested Tokio runtimes, locks held across await, unrelated refactors, edits to the translation template, or unnecessary unwraps and dependencies.</sub><br>
<sub><b>Verify with</b>: <code>cargo test --workspace</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rustdesk/rustdesk/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pbakaus/impeccable"><img src="assets/previews/2001097346685.png" width="220" alt="pbakaus/impeccable preview"></a></td>
<td valign="top"><a name="t-2001097346685"></a><a href="https://github.com/pbakaus/impeccable"><b>pbakaus/impeccable</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Rust · 85.9 KB · ⭐ 130,443 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps a design skill, its Rust engine crates, generated provider folders and private-service split, with rules for command references, staleness checks and feature gating.<br>
<sub><b>For</b>: Contributors to an AI design skill built with Rust, Bun and JavaScript.</sub><br>
<sub><b>Red lines</b>: No new standalone skills or per-domain reference files, no catalog data or committed runtime state, no tracked binaries, no banned prose phrases.</sub><br>
<sub><b>Verify with</b>: <code>cargo test --workspace</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pbakaus/impeccable/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/pbakaus/impeccable/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/electron/electron"><img src="assets/previews/2009384267.png" width="220" alt="electron/electron preview"></a></td>
<td valign="top"><a name="t-2009384267"></a><a href="https://github.com/electron/electron"><b>electron/electron</b></a><br>
<sub>📄 CLAUDE.md · C++ · 15.1 KB · ⭐ 124,604 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Electron&#x27;s source layout and sets rules for upstream patches, cppgc memory management, release-note lines, backport labels, and e-command builds.<br>
<sub><b>For</b>: Contributors to Electron&#x27;s C++ and TypeScript code, patches, and Chromium or Node upgrades</sub><br>
<sub><b>Red lines</b>: Bans npx, bare pointers to garbage-collected objects in heap fields, and renaming TODO assignees; agents should not run start or test unless asked.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/electron/electron/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/paperclipai/paperclip"><img src="assets/previews/2001170821064.png" width="220" alt="paperclipai/paperclip preview"></a></td>
<td valign="top"><a name="t-2001170821064"></a><a href="https://github.com/paperclipai/paperclip"><b>paperclipai/paperclip</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 11.2 KB · ⭐ 124,093 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the monorepo and requires company-scoped data, synchronized db/shared/server/ui contracts, plugin-based cloud features, and targeted verification before hand-off.<br>
<sub><b>For</b>: TypeScript monorepo teams building a multi-company AI-agent control plane with Express and React</sub><br>
<sub><b>Red lines</b>: No cloud-specific policy or hardcoded deployment defaults in Core, no committing generated indexes, no ad-hoc PR bodies, no working around recorded invariants.</sub><br>
<sub><b>Verify with</b>: <code>pnpm verify</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/paperclipai/paperclip/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/thedotmack/claude-mem"><img src="assets/previews/2001048065319.png" width="220" alt="thedotmack/claude-mem preview"></a></td>
<td valign="top"><a name="t-2001048065319"></a><a href="https://github.com/thedotmack/claude-mem"><b>thedotmack/claude-mem</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 3.0 KB · ⭐ 124,017 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets observer lifecycle rules against replaying or backfilling inference inputs, requires single definitions for visible states, and requires tests, typecheck and bundle build.<br>
<sub><b>For</b>: Contributors to a TypeScript memory plugin changing capture, queueing, retries or states</sub><br>
<sub><b>Red lines</b>: No persisting live inputs for replay, no new queues, retry stores or recovery loops, no deleting saved records to clear queues, no tracking tags in user-facing links.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/thedotmack/claude-mem/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/supabase/supabase"><img src="assets/previews/200214587193.png" width="220" alt="supabase/supabase preview"></a></td>
<td valign="top"><a name="t-200214587193"></a><a href="https://github.com/supabase/supabase"><b>supabase/supabase</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.5 KB · ⭐ 116,290 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Supabase monorepo&#x27;s apps and packages, lists CI checks and generated files not to hand-edit, and sets UI, export and public-content conventions.<br>
<sub><b>For</b>: Contributors to a pnpm and Turborepo TypeScript monorepo with Next.js apps.</sub><br>
<sub><b>Red lines</b>: No hand edits to generated files, no internal or confidential details in public content, no hardcoded colors, no rising lint warning counts.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/supabase/supabase/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nexu-io/open-design"><img src="assets/previews/2001223170290.png" width="220" alt="nexu-io/open-design preview"></a></td>
<td valign="top"><a name="t-2001223170290"></a><a href="https://github.com/nexu-io/open-design"><b>nexu-io/open-design</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 58.1 KB · ⭐ 113,383 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps monorepo app, package and tool boundaries, fixes one daemon data-root rule, and sets guard, typecheck, CI and release-channel rules.<br>
<sub><b>For</b>: TypeScript pnpm monorepo teams with a local daemon, web app and Electron shell</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No root build or test aliases, old lifecycle scripts or removed directories; no invented data paths; no full daemon or web suites locally unless asked.</sub><br>
<sub><b>Verify with</b>: <code>pnpm guard &amp;&amp; pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nexu-io/open-design/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/localsend/localsend"><img src="assets/previews/200578822531.png" width="220" alt="localsend/localsend preview"></a></td>
<td valign="top"><a name="t-200578822531"></a><a href="https://github.com/localsend/localsend"><b>localsend/localsend</b></a><br>
<sub>📄 AGENTS.md · Dart · 12.7 KB · ⭐ 106,011 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps a Flutter and Rust monorepo, setting dependency direction, isolate and server-event boundaries, peer fingerprint trust rules, and Dart and Rust check commands.<br>
<sub><b>For</b>: Contributors to a Flutter app backed by a Rust networking core.</sub><br>
<sub><b>Red lines</b>: AI contributions only for bug fixes, very small changes or proven experts; no isolate logic in task helpers; keep FOSS removal markers; avoid system Flutter.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/localsend/localsend/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vllm-project/vllm"><img src="assets/previews/200599547518.png" width="220" alt="vllm-project/vllm preview"></a></td>
<td valign="top"><a name="t-200599547518"></a><a href="https://github.com/vllm-project/vllm"><b>vllm-project/vllm</b></a><br>
<sub>📄 AGENTS.md · Python · 7.2 KB · ⭐ 99,518 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps vLLM&#x27;s critical core files, limits changes to them, forbids new CPU/GPU syncs on the steady-state path, and routes agents to area-specific guides.<br>
<sub><b>For</b>: Contributors to vLLM&#x27;s Python, Rust and CUDA inference engine using coding agents.</sub><br>
<sub><b>Red lines</b>: No agent-only, duplicate or trivial one-off PRs; no system Python or bare pip; keep uncommon features out of core files; no added GPU synchronization.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vllm-project/vllm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/KnowifyLab/Understand-Anything"><img src="assets/previews/2001182081931.png" width="220" alt="KnowifyLab/Understand-Anything preview"></a></td>
<td valign="top"><a name="t-2001182081931"></a><a href="https://github.com/KnowifyLab/Understand-Anything"><b>KnowifyLab/Understand-Anything</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 8.7 KB · ⭐ 97,525 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a pnpm monorepo&#x27;s plugin packages, limits dashboard imports to browser-safe core subpaths, and requires synced version bumps across eight manifests when pushing.<br>
<sub><b>For</b>: TypeScript pnpm monorepo contributors building a code-analysis plugin with a React dashboard</sub><br>
<sub><b>Red lines</b>: Dashboard must not import core&#x27;s main entry; no native Devin manifest; do not duplicate MCP tools as skills; marketplace manifest takes no version field.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/KnowifyLab/Understand-Anything/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cheaper-inference/OmniRoute"><img src="assets/previews/2001157102282.png" width="220" alt="cheaper-inference/OmniRoute preview"></a></td>
<td valign="top"><a name="t-2001157102282"></a><a href="https://github.com/cheaper-inference/OmniRoute"><b>cheaper-inference/OmniRoute</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 25.9 KB · ⭐ 96,050 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the AI router&#x27;s request pipeline and directories, and sets test, typecheck, coverage-ratchet, file-placement, database-access and error-sanitizing rules.<br>
<sub><b>For</b>: Contributors to a TypeScript Next.js monorepo proxying many LLM providers.</sub><br>
<sub><b>Red lines</b>: No committed secrets, direct commits to the main branch, hook bypassing without approval, dynamic code evaluation, raw SQL in routes, or AI attribution in commits.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint &amp;&amp; npm run typecheck:core</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cheaper-inference/OmniRoute/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/infiniflow/ragflow"><img src="assets/previews/200730534580.png" width="220" alt="infiniflow/ragflow preview"></a></td>
<td valign="top"><a name="t-200730534580"></a><a href="https://github.com/infiniflow/ragflow"><b>infiniflow/ragflow</b></a><br>
<sub>📄 AGENTS.md · Go · 17.7 KB · ⭐ 95,854 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps a Go-only backend&#x27;s directories, open-source versus enterprise build-tag stubs, GORM and index pitfalls, and tiered tests run through build.sh.<br>
<sub><b>For</b>: Contributors to a Go backend with native CGO libraries and React frontend</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: No reintroducing the Python server, enterprise code in shared files, bare string IDs in GORM lookups, manual tests in CI, or compatibility shims.</sub><br>
<sub><b>Verify with</b>: <code>bash build.sh --test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/infiniflow/ragflow/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/bytedance/deer-flow"><img src="assets/previews/200979115477.png" width="220" alt="bytedance/deer-flow preview"></a></td>
<td valign="top"><a name="t-200979115477"></a><a href="https://github.com/bytedance/deer-flow"><b>bytedance/deer-flow</b></a><br>
<sub>📄 AGENTS.md · Python · 5.6 KB · ⭐ 86,756 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps DeerFlow&#x27;s services, ports and directories, steers new features into separate extension packages, and requires tests, docs and matching version fields with changes.<br>
<sub><b>For</b>: Contributors to a Python LangGraph backend and Next.js agent harness monorepo</sub><br>
<sub><b>Red lines</b>: Do not commit the local config files, keep new extension packages out of the main repository, and keep the plugin list out of API-writable config.</sub><br>
<sub><b>Verify with</b>: <code>cd backend &amp;&amp; make test &amp;&amp; make test-blocking-io</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/bytedance/deer-flow/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/storytold/photocraft"><img src="assets/previews/2001398080271.png" width="220" alt="storytold/photocraft preview"></a></td>
<td valign="top"><a name="t-2001398080271"></a><a href="https://github.com/storytold/photocraft"><b>storytold/photocraft</b></a><br>
<sub>📄 AGENTS.md · Rust · 14.3 KB · ⭐ 85,817 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps layered Rust crates L0 to L6, routes every action through engine commands, and sets local check, clean-room, licence and pull request rules.<br>
<sub><b>For</b>: Rust egui/wgpu desktop and WebAssembly app teams using coding agents on PRs</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No unsafe code, weakened or skipped tests, secrets in code or logs, copying other products, reading GPL-family source, or irreversible actions without operator approval.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/storytold/photocraft/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jesseduffield/lazygit"><img src="assets/previews/200134017286.png" width="220" alt="jesseduffield/lazygit preview"></a></td>
<td valign="top"><a name="t-200134017286"></a><a href="https://github.com/jesseduffield/lazygit"><b>jesseduffield/lazygit</b></a><br>
<sub>📄 AGENTS.md · Go · 13.4 KB · ⭐ 84,669 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Go concurrency rules for UI-thread refreshes and mutexes, requires just-based generate, format, lint and race-test gates, and forbids agent pull requests.<br>
<sub><b>For</b>: Contributors and forkers working on lazygit&#x27;s Go terminal UI with coding agents.</sub><br>
<sub><b>Red lines</b>: No pull requests, no edits under docs/ or to non-English translations, no searches outside the repository, no runtime UI-thread detection in production code.</sub><br>
<sub><b>Verify with</b>: <code>just lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jesseduffield/lazygit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/colbymchenry/codegraph"><img src="assets/previews/2001137078255.png" width="220" alt="colbymchenry/codegraph preview"></a></td>
<td valign="top"><a name="t-2001137078255"></a><a href="https://github.com/colbymchenry/codegraph"><b>colbymchenry/codegraph</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 54.7 KB · ⭐ 81,025 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps CodeGraph&#x27;s extraction-to-context pipeline and module boundaries, and sets build, asset-copy, installer-test and MCP response rules.<br>
<sub><b>For</b>: Contributors to a TypeScript code-intelligence library, CLI and MCP server.</sub><br>
<sub><b>Red lines</b>: No indexing imports in the main entry file; no error flags for recoverable MCP cases; no duplicated tool guidance; no retrieval performance regressions.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/colbymchenry/codegraph/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/colbymchenry/codegraph/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/superset"><img src="assets/previews/20039464018.png" width="220" alt="apache/superset preview"></a></td>
<td valign="top"><a name="t-20039464018"></a><a href="https://github.com/apache/superset"><b>apache/superset</b></a><br>
<sub>📄 AGENTS.md · Python · 20.0 KB · ⭐ 76,108 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Superset&#x27;s Flask and React directories, authorization boundaries and ongoing migrations, and requires pre-commit hooks, typed code and conventional pull request titles.<br>
<sub><b>For</b>: Contributors and coding agents working on Superset&#x27;s Python backend and TypeScript frontend</sub><br>
<sub><b>Red lines</b>: No any types or new JavaScript files, avoid direct Ant Design imports and custom CSS, no Enzyme, no external ticket IDs in code.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/superset/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/shanraisshan/claude-code-best-practice"><img src="assets/previews/2001087192965.png" width="220" alt="shanraisshan/claude-code-best-practice preview"></a></td>
<td valign="top"><a name="t-2001087192965"></a><a href="https://github.com/shanraisshan/claude-code-best-practice"><b>shanraisshan/claude-code-best-practice</b></a><br>
<sub>📄 CLAUDE.md · HTML · 7.9 KB · ⭐ 75,598 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Command, Agent and Skill example flow, hooks folder and settings precedence, and requires a separate commit for each changed file.<br>
<sub><b>For</b>: People maintaining or studying Claude Code skills, subagents, hooks and commands.</sub><br>
<sub><b>Red lines</b>: No bundling several files into one commit; subagents must not call other subagents through shell commands; search repository docs before outside sources.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/shanraisshan/claude-code-best-practice/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/thedaviddias/Front-End-Checklist"><img src="assets/previews/200107111421.png" width="220" alt="thedaviddias/Front-End-Checklist preview"></a></td>
<td valign="top"><a name="t-200107111421"></a><a href="https://github.com/thedaviddias/Front-End-Checklist"><b>thedaviddias/Front-End-Checklist</b></a><br>
<sub>📄 AGENTS.md · MDX · 20.7 KB · ⭐ 75,074 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a pnpm monorepo and sets MDX rule frontmatter, section order, quality-score thresholds, MCP tool registration steps and pre-commit constraints.<br>
<sub><b>For</b>: Contributors to a Next.js and MCP monorepo authoring frontend best-practice rules.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No skipping commit hooks, no hydration warning suppression, no opacity modifiers on semantic text colors, no direct lucide-react imports, no emoji in rule titles.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/thedaviddias/Front-End-Checklist/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/HKUDS/DeepTutor"><img src="assets/previews/2001124219907.png" width="220" alt="HKUDS/DeepTutor preview"></a></td>
<td valign="top"><a name="t-2001124219907"></a><a href="https://github.com/HKUDS/DeepTutor"><b>HKUDS/DeepTutor</b></a><br>
<sub>📄 AGENTS.md · Python · 11.1 KB · ⭐ 69,024 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps DeepTutor&#x27;s Tool and Capability plugin layers, turn service routing, key files and modular dependencies, and requires complete desktop releases across all platforms.<br>
<sub><b>For</b>: Contributors to a Python agent app with CLI, WebSocket, SDK and desktop builds</sub><br>
<sub><b>Runs on</b>: macOS, Windows, Web</sub><br>
<sub><b>Red lines</b>: Do not report partial desktop releases as complete or omit Intel Mac; avoid installing feature wheels over source checkouts; project-root env files are ignored.</sub><br>
<sub><b>Verify with</b>: <code>python -m pip check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/HKUDS/DeepTutor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/traefik/traefik"><img src="assets/previews/20042408804.png" width="220" alt="traefik/traefik preview"></a></td>
<td valign="top"><a name="t-20042408804"></a><a href="https://github.com/traefik/traefik"><b>traefik/traefik</b></a><br>
<sub>📄 AGENTS.md · Go · 14.8 KB · ⭐ 66,164 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Traefik&#x27;s providers, middlewares and config domains, and sets zerolog logging, ResponseWriter wrapping, testing, generated-file and security-reporting rules.<br>
<sub><b>For</b>: Contributors using AI agents on the Traefik Go reverse proxy.</sub><br>
<sub><b>Red lines</b>: No hand-editing generated files, other logging libraries, drive-by refactors, AI trailers in commits, or agent-posted issue and PR replies.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/traefik/traefik/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/webpack/webpack"><img src="assets/previews/2003678731.png" width="220" alt="webpack/webpack preview"></a></td>
<td valign="top"><a name="t-2003678731"></a><a href="https://github.com/webpack/webpack"><b>webpack/webpack</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 39.1 KB · ⭐ 66,019 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps plugin placement, syntax-layer facades and generated-file boundaries in webpack&#x27;s lib/, and requires yarn gates, planning and real JSDoc types.<br>
<sub><b>For</b>: Contributors and coding agents changing webpack&#x27;s CommonJS and JSDoc codebase</sub><br>
<sub><b>Red lines</b>: No npm or bare jest, no hand-editing generated output, no ts-ignore, no ES module syntax in lib/, no private underscore exports, no dependency workarounds unless requested.</sub><br>
<sub><b>Verify with</b>: <code>yarn lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/webpack/webpack/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/usememos/memos"><img src="assets/previews/200436297812.png" width="220" alt="usememos/memos preview"></a></td>
<td valign="top"><a name="t-200436297812"></a><a href="https://github.com/usememos/memos"><b>usememos/memos</b></a><br>
<sub>📄 AGENTS.md · Go · 14.1 KB · ⭐ 65,280 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Go package layers with depguard-enforced downward imports, and routes each kind of change to its verification commands, database migrations and proto regeneration.<br>
<sub><b>For</b>: Go and React self-hosted app teams supporting several database drivers</sub><br>
<sub><b>Red lines</b>: No hand-editing generated proto output or creating catch-all utility packages; ask before heavy dependencies, auth/token changes, or Docker and release workflow changes.</sub><br>
<sub><b>Verify with</b>: <code>cd web &amp;&amp; pnpm lint &amp;&amp; pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/usememos/memos/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/marktext/marktext"><img src="assets/previews/200110446844.png" width="220" alt="marktext/marktext preview"></a></td>
<td valign="top"><a name="t-200110446844"></a><a href="https://github.com/marktext/marktext"><b>marktext/marktext</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 17.1 KB · ⭐ 65,265 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the pnpm monorepo and Electron process boundaries, keeps the renderer sandboxed with typed IPC, and requires lint and typecheck before commits.<br>
<sub><b>For</b>: Contributors to an Electron and Vue 3 TypeScript markdown editor monorepo</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No require() in renderer code, no state changes inside conditions, no comments restating code, no committed PR screenshots; PRs target develop, not main.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run lint &amp;&amp; pnpm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/marktext/marktext/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ChromeDevTools/chrome-devtools-mcp"><img src="assets/previews/2001054793726.png" width="220" alt="ChromeDevTools/chrome-devtools-mcp preview"></a></td>
<td valign="top"><a name="t-2001054793726"></a><a href="https://github.com/ChromeDevTools/chrome-devtools-mcp"><b>ChromeDevTools/chrome-devtools-mcp</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 8.4 KB · ⭐ 64,498 · 🕒 Rules as of 2026-12-28 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Maps light versus lazy-loaded browser bundles and layer boundaries, forbids type escapes like any, and sets mock-first testing and pre-submit checks.<br>
<sub><b>For</b>: Contributors to this TypeScript MCP server and CLI inside devtools-frontend.</sub><br>
<sub><b>Red lines</b>: No any, type casts, non-null assertions or TS suppression comments; no browser bundle value imports in startup modules; no secrets in logs.</sub><br>
<sub><b>Verify with</b>: <code>npm run build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/router-for-me/CLIProxyAPI"><img src="assets/previews/2001012087571.png" width="220" alt="router-for-me/CLIProxyAPI preview"></a></td>
<td valign="top"><a name="t-2001012087571"></a><a href="https://github.com/router-for-me/CLIProxyAPI"><b>router-for-me/CLIProxyAPI</b></a><br>
<sub>📄 AGENTS.md · Go · 7.0 KB · ⭐ 61,240 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Go proxy&#x27;s packages and requires canonical thinking translation, payload rules applied last, mandated JSON and regexp libraries, and a compile check after changes.<br>
<sub><b>For</b>: Contributors to a Go AI API proxy with multiple provider translators</sub><br>
<sub><b>Red lines</b>: No standalone translator edits without write access, no process-terminating log calls, no leaked tokens, no post-connection timeouts beyond listed exceptions, avoid deprecated management endpoints.</sub><br>
<sub><b>Verify with</b>: <code>go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/router-for-me/CLIProxyAPI/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/MemPalace/mempalace"><img src="assets/previews/2001201656210.png" width="220" alt="MemPalace/mempalace preview"></a></td>
<td valign="top"><a name="t-2001201656210"></a><a href="https://github.com/MemPalace/mempalace"><b>MemPalace/mempalace</b></a><br>
<sub>📄 CLAUDE.md · Python · 8.2 KB · ⭐ 61,131 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Python memory system&#x27;s modules and extension points, requires verbatim, append-only, local-first storage, and sets pytest, ruff and conventional-commit rules.<br>
<sub><b>For</b>: Python contributors building local-first AI memory, MCP tools or storage backends</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No summarizing or lossy storage of user data, telemetry, cloud sync, required API keys for core memory, silent external providers, or destructive rebuilds.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest tests/ -v --ignore=tests/benchmarks</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/MemPalace/mempalace/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/appwrite/appwrite"><img src="assets/previews/200180190854.png" width="220" alt="appwrite/appwrite preview"></a></td>
<td valign="top"><a name="t-200180190854"></a><a href="https://github.com/appwrite/appwrite"><b>appwrite/appwrite</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 31.2 KB · ⭐ 59,336 · 🕒 Rules as of 2026-12-24 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Maps PHP and Rust module boundaries, sets one-problem libraries and REST-named action files, and lists Docker, Composer and Cargo test and lint commands.<br>
<sub><b>For</b>: Contributors to a PHP/Swoole backend with Rust API ports, run in Docker</sub><br>
<sub><b>Red lines</b>: No new regexes, string-built shell commands, hardcoded credentials, injected callables, Helper or Utils classes, RPC-style action files, or separate search parameters on lists.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/appwrite/appwrite/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/herdrdev/herdr"><img src="assets/previews/2001193909050.png" width="220" alt="herdrdev/herdr preview"></a></td>
<td valign="top"><a name="t-2001193909050"></a><a href="https://github.com/herdrdev/herdr"><b>herdrdev/herdr</b></a><br>
<sub>📄 AGENTS.md · Rust · 30.2 KB · ⭐ 56,328 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets boundaries between state, rendering, platform code and server/TUI client, freezes published wire codecs, and requires `just check` before maintainer commits.<br>
<sub><b>For</b>: Contributors and coding agents working on a Rust terminal agent runtime</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No state mutation during render, no unwrap in production, no changes to published codecs, no agent merging of pull requests, no AI co-author lines.</sub><br>
<sub><b>Verify with</b>: <code>just check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/herdrdev/herdr/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/TryGhost/Ghost"><img src="assets/previews/2009852918.png" width="220" alt="TryGhost/Ghost preview"></a></td>
<td valign="top"><a name="t-2009852918"></a><a href="https://github.com/TryGhost/Ghost"><b>TryGhost/Ghost</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.4 KB · ⭐ 56,091 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Routes agents through Ghost&#x27;s monorepo, setting boundaries for Admin UI, Core services, startup concurrency and theme-exposed server state, plus pnpm validation commands.<br>
<sub><b>For</b>: Contributors and agents working in Ghost&#x27;s TypeScript pnpm and Nx monorepo</sub><br>
<sub><b>Red lines</b>: No npm or Yarn, no server state in Express app locals, no Shade stylesheet imports in embedded apps, no splitting sentences across translation calls.</sub><br>
<sub><b>Verify with</b>: <code>pnpm check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/TryGhost/Ghost/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/KeygraphHQ/shannon"><img src="assets/previews/2001065059442.png" width="220" alt="KeygraphHQ/shannon preview"></a></td>
<td valign="top"><a name="t-2001065059442"></a><a href="https://github.com/KeygraphHQ/shannon"><b>KeygraphHQ/shannon</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 40.5 KB · ⭐ 55,180 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps a pnpm monorepo&#x27;s CLI and Temporal worker packages, Docker setup, five-phase pentest pipeline and AI model configuration, with build, type-check and lint commands.<br>
<sub><b>For</b>: Contributors to a TypeScript, Temporal and Docker-based AI penetration testing agent.</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: Credentials must never be written to disk inside worker containers; native Windows is refused at startup; services layer stays independent of Temporal.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/KeygraphHQ/shannon/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/CherryHQ/cherry-studio"><img src="assets/previews/200805155266.png" width="220" alt="CherryHQ/cherry-studio preview"></a></td>
<td valign="top"><a name="t-200805155266"></a><a href="https://github.com/CherryHQ/cherry-studio"><b>CherryHQ/cherry-studio</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 8.5 KB · ⭐ 54,773 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps data, IPC, window, service and path boundaries, and requires scoped local checks, safe database migrations and signed Conventional Commits.<br>
<sub><b>For</b>: TypeScript desktop app contributors working with multi-process architecture, SQLite and i18n</sub><br>
<sub><b>Red lines</b>: Keep shipped migrations and user databases intact; no full local gates unless asked; inline comments two lines at most, with stated exemptions.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/CherryHQ/cherry-studio/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/QuantumNous/new-api"><img src="assets/previews/200717197250.png" width="220" alt="QuantumNous/new-api preview"></a></td>
<td valign="top"><a name="t-200717197250"></a><a href="https://github.com/QuantumNous/new-api"><b>QuantumNous/new-api</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Go · 27.0 KB · ⭐ 54,150 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires three independently buildable Go modules, SQLite, MySQL and PostgreSQL compatibility, shared JSON wrappers, OWASP-compliant authentication changes, and a mandatory billing-rules read.<br>
<sub><b>For</b>: Contributors to a Go and React AI API gateway with billing and multiple databases</sub><br>
<sub><b>Red lines</b>: No direct encoding/json calls in business code, root imports from independent modules, unrequested files under docs/, plugin documentation files, or secrets in authentication audit logs.</sub><br>
<sub><b>Verify with</b>: <code>GOWORK=off go build ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/QuantumNous/new-api/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/QuantumNous/new-api/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/dbeaver/dbeaver"><img src="assets/previews/20044662669.png" width="220" alt="dbeaver/dbeaver preview"></a></td>
<td valign="top"><a name="t-20044662669"></a><a href="https://github.com/dbeaver/dbeaver"><b>dbeaver/dbeaver</b></a><br>
<sub>📄 AGENTS.md · Java · 6.9 KB · ⭐ 52,805 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps DBeaver&#x27;s OSGi bundle layout, P2 and manifest dependency rules, Maven Tycho builds, Java coding conventions and branch naming.<br>
<sub><b>For</b>: Contributors to Java Eclipse RCP/OSGi desktop apps built with Maven Tycho</sub><br>
<sub><b>Red lines</b>: No direct commits to release branches, System.out logging, hardcoded UI text or constants, or preview Java features; typo-only PRs are generally rejected.</sub><br>
<sub><b>Verify with</b>: <code>mvn verify -f product/aggregate/pom.xml -T1C -Pproduct-dbeaver-ce,product-dbeaver-eclipse-ce</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/dbeaver/dbeaver/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/yetone/magpie"><img src="assets/previews/2001383809012.png" width="220" alt="yetone/magpie preview"></a></td>
<td valign="top"><a name="t-2001383809012"></a><a href="https://github.com/yetone/magpie"><b>yetone/magpie</b></a><br>
<sub>📄 AGENTS.md · Go · 7.7 KB · ⭐ 51,898 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps which subscriptions moved from built-in Go code to OpenCode plugins, where to fix their bugs, and which design, standards and lessons docs to read first.<br>
<sub><b>For</b>: Contributors to a Go gateway app whose provider subscriptions run as plugins.</sub><br>
<sub><b>Red lines</b>: Do not offer the withdrawn Antigravity plugin to new users. Fix moved-subscription bugs in the plugin, then raise the mover&#x27;s minimum version.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/yetone/magpie/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/team-spotube/spotube"><img src="assets/previews/200338719962.png" width="220" alt="team-spotube/spotube preview"></a></td>
<td valign="top"><a name="t-200338719962"></a><a href="https://github.com/team-spotube/spotube"><b>team-spotube/spotube</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 43.0 KB · ⭐ 51,512 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps a Kotlin Multiplatform app&#x27;s modules, entrypoints and audio, sync and library subsystems, and requires shared networking clients plus Gradle wrapper test commands.<br>
<sub><b>For</b>: Kotlin Multiplatform developers working on a desktop, Android and iOS music player</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, iOS, Android</sub><br>
<sub><b>Red lines</b>: No direct HTTP client construction or GitHub API calls, no Ktor CIO engine, no new periodic Jam traffic, no building the Xcode project instead of the workspace.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew :composeApp:check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/team-spotube/spotube/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cypress-io/cypress"><img src="assets/previews/20031629751.png" width="220" alt="cypress-io/cypress preview"></a></td>
<td valign="top"><a name="t-20031629751"></a><a href="https://github.com/cypress-io/cypress"><b>cypress-io/cypress</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 37.4 KB · ⭐ 51,107 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Cypress monorepo&#x27;s packages and per-runtime API floors, and sets TypeScript style, pull request, and agent worktree rules.<br>
<sub><b>For</b>: Contributors and coding agents working on the Cypress TypeScript monorepo with Yarn 1.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No npm or pnpm, Prettier, type assertions, focused tests, or setting git identity. Don&#x27;t skip tests or exclude browsers just to pass.</sub><br>
<sub><b>Verify with</b>: <code>yarn type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cypress-io/cypress/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/cypress-io/cypress/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/calcom/cal.diy"><img src="assets/previews/200350360184.png" width="220" alt="calcom/cal.diy preview"></a></td>
<td valign="top"><a name="t-200350360184"></a><a href="https://github.com/calcom/cal.diy"><b>calcom/cal.diy</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 9.0 KB · ⭐ 51,074 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Cal.diy monorepo boundaries: business logic in services, direct imports, Prisma select queries, small draft PRs, and type checks before pushing.<br>
<sub><b>For</b>: TypeScript Yarn/Turbo monorepo contributors using Next.js, tRPC and Prisma</sub><br>
<sub><b>Red lines</b>: No `as any`, committed secrets, exposed credential keys, edits to generated files, barrel imports, force pushes to shared branches, or oversized PRs.</sub><br>
<sub><b>Verify with</b>: <code>yarn type-check:ci --force</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/calcom/cal.diy/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/HKUDS/nanobot"><img src="assets/previews/2001147094660.png" width="220" alt="HKUDS/nanobot preview"></a></td>
<td valign="top"><a name="t-2001147094660"></a><a href="https://github.com/HKUDS/nanobot"><b>HKUDS/nanobot</b></a><br>
<sub>📄 AGENTS.md · Python · 2.9 KB · ⭐ 50,971 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets boundaries keeping policy in the Python gateway and channel code in its own packages, plus WebUI, localisation, CI and release rules.<br>
<sub><b>For</b>: Contributors to a Python agent gateway with WebUI, channel plugins and TUI.</sub><br>
<sub><b>Runs on</b>: Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: No ruff formatting, per-channel branches in shared settings UI, custom error banners, remote-supplied client code, automatic stable publishing, or reused versions for changed files.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/HKUDS/nanobot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/LibreChat-AI/LibreChat"><img src="assets/previews/200600596928.png" width="220" alt="LibreChat-AI/LibreChat preview"></a></td>
<td valign="top"><a name="t-200600596928"></a><a href="https://github.com/LibreChat-AI/LibreChat"><b>LibreChat-AI/LibreChat</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 19.0 KB · ⭐ 48,561 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps TypeScript backend, data and client package boundaries, and sets branch targets, typecheck gates, error-handling contracts and telemetry privacy rules for LibreChat.<br>
<sub><b>For</b>: Contributors and coding agents working on LibreChat&#x27;s TypeScript, Express and React monorepo</sub><br>
<sub><b>Red lines</b>: No new logic in legacy api CJS, no Mongoose types in exported signatures, no raw errors to clients, no Radix dropdown menus, no backport PRs to main.</sub><br>
<sub><b>Verify with</b>: <code>npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/LibreChat-AI/LibreChat/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/siyuan-note/siyuan"><img src="assets/previews/200291438522.png" width="220" alt="siyuan-note/siyuan preview"></a></td>
<td valign="top"><a name="t-200291438522"></a><a href="https://github.com/siyuan-note/siyuan"><b>siyuan-note/siyuan</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 14.9 KB · ⭐ 47,822 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets SiYuan&#x27;s conventions for typed kernel API contracts, config storage, menu and dock migration, UI styling and localization, plus frontend test gates and dev-branch Git rules.<br>
<sub><b>For</b>: SiYuan contributors and coding agents working on its TypeScript frontend and Go kernel</sub><br>
<sub><b>Red lines</b>: No shared node_modules across checkouts, direct localStorage use, :has() selectors, typing bypasses in API contracts, or unauthorized merge commits. Preserve uncommitted work and published history.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/siyuan-note/siyuan/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/DIYgod/RSSHub"><img src="assets/previews/200127769231.png" width="220" alt="DIYgod/RSSHub preview"></a></td>
<td valign="top"><a name="t-200127769231"></a><a href="https://github.com/DIYgod/RSSHub"><b>DIYgod/RSSHub</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 7.9 KB · ⭐ 47,784 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets review rules for RSSHub routes: metadata format, item fields, caching, API-first fetching, media enclosures, Playwright usage and no route test files.<br>
<sub><b>For</b>: Contributors and reviewers adding TypeScript feed routes to RSSHub.</sub><br>
<sub><b>Red lines</b>: No route tests, fake publish dates, pagination, custom query or filtering parameters, fixed browser delays, title trimming, or extra README and radar files.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/DIYgod/RSSHub/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/prisma/orm"><img src="assets/previews/200192925833.png" width="220" alt="prisma/orm preview"></a></td>
<td valign="top"><a name="t-200192925833"></a><a href="https://github.com/prisma/orm"><b>prisma/orm</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 11.5 KB · ⭐ 47,749 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Prisma 8 package domains, layers and planes, forbids changing the framework domain, and requires strict TypeScript casting rules and pnpm build, test and layering checks.<br>
<sub><b>For</b>: Contributors and coding agents working in the Prisma TypeScript pnpm monorepo</sub><br>
<sub><b>Red lines</b>: No framework domain changes, npm or npx, any types, bare casts, suppressed lints, single-package builds, Node version switching or target branching.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/prisma/orm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/files-community/Files"><img src="assets/previews/200164140756.png" width="220" alt="files-community/Files preview"></a></td>
<td valign="top"><a name="t-200164140756"></a><a href="https://github.com/files-community/Files"><b>files-community/Files</b></a><br>
<sub>📄 AGENTS.md · C# · 22.4 KB · ⭐ 47,509 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets native interop, Native AOT and WinRT server-client boundary rules for a WinUI 3 file manager, with a source layout map and per-project MSBuild checks.<br>
<sub><b>For</b>: C#/.NET WinUI 3 desktop developers handling COM interop and out-of-process WinRT</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No new DllImport or ComImport, no editing generated CsWin32 or ABI output, no parallel builds, no unrelated refactors or reverting user changes.</sub><br>
<sub><b>Verify with</b>: <code>msbuild -restore Files.slnx -p:Configuration=Debug -p:Platform=x64 -v:quiet -clp:ErrorsOnly</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/files-community/Files/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/juanfont/headscale"><img src="assets/previews/200273871859.png" width="220" alt="juanfont/headscale preview"></a></td>
<td valign="top"><a name="t-200273871859"></a><a href="https://github.com/juanfont/headscale"><b>juanfont/headscale</b></a><br>
<sub>📄 AGENTS.md · Go · 6.1 KB · ⭐ 47,304 · 🕒 Rules as of 2026-12-28 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Maps Headscale&#x27;s state, policy and CLI layer boundaries, tag-versus-user node ownership, generated files, and Go test, lint and dependency gates.<br>
<sub><b>For</b>: Contributors to Headscale, a Go Tailscale control server built with Nix.</sub><br>
<sub><b>Red lines</b>: No skipping pre-commit hooks, editing generated files, importing config from types, DNS, DERP or policy packages, or guessing integration tool flags.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/juanfont/headscale/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/milvus-io/milvus"><img src="assets/previews/200208728772.png" width="220" alt="milvus-io/milvus preview"></a></td>
<td valign="top"><a name="t-200208728772"></a><a href="https://github.com/milvus-io/milvus"><b>milvus-io/milvus</b></a><br>
<sub>📄 CLAUDE.md · Go · 12.3 KB · ⭐ 46,949 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps coordinators, nodes and subsystem docs, and requires reading them, tracing failure modes end-to-end, and following merr error-classification rules before declaring work done.<br>
<sub><b>For</b>: Contributors to the Milvus vector database working across Go, C++ and Rust.</sub><br>
<sub><b>Red lines</b>: No hand-editing mocks or generated protobuf; no fmt.Errorf or other loggers instead of merr and mlog; no claiming unverified benefits.</sub><br>
<sub><b>Verify with</b>: <code>go test -tags dynamic,test -gcflags=&quot;all=-N -l&quot; -count=1 ./internal/querycoordv2/...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/milvus-io/milvus/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/reactive-resume/reactive-resume"><img src="assets/previews/200249995750.png" width="220" alt="reactive-resume/reactive-resume preview"></a></td>
<td valign="top"><a name="t-200249995750"></a><a href="https://github.com/reactive-resume/reactive-resume"><b>reactive-resume/reactive-resume</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 13.0 KB · ⭐ 46,876 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps package ownership and import boundaries across web, mobile and server, and requires web-mobile parity, backward-compatible APIs and affected-package checks before handoff.<br>
<sub><b>For</b>: TypeScript pnpm monorepo teams shipping web and Expo mobile apps together.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No AI attribution in commits, no credentials or personal data in source or logs, no hand-editing the generated route tree, no cross-package source-path imports.</sub><br>
<sub><b>Verify with</b>: <code>pnpm check:affected</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/reactive-resume/reactive-resume/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/langchain-ai/langgraph"><img src="assets/previews/200676672661.png" width="220" alt="langchain-ai/langgraph preview"></a></td>
<td valign="top"><a name="t-200676672661"></a><a href="https://github.com/langchain-ai/langgraph"><b>langchain-ai/langgraph</b></a><br>
<sub>📄 AGENTS.md · Python · 3.9 KB · ⭐ 46,738 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps monorepo libraries and their dependencies, limits new public API surface, keeps agent packages maintenance-only, and requires format, lint and test before pull requests.<br>
<sub><b>For</b>: Contributors to a Python and JS monorepo maintaining an agent runtime.</sub><br>
<sub><b>Red lines</b>: No convenience aliases or overloads, no agent features in maintenance-only packages, no incidental removal of public behavior, no double-backtick code formatting.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/langchain-ai/langgraph/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/payloadcms/payload"><img src="assets/previews/200327089870.png" width="220" alt="payloadcms/payload preview"></a></td>
<td valign="top"><a name="t-200327089870"></a><a href="https://github.com/payloadcms/payload"><b>payloadcms/payload</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.7 KB · ⭐ 46,375 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets TypeScript conventions, client/server export boundaries, access-control defaults, CSS token rules, integration test fixtures and dual-branch pull requests for Payload.<br>
<sub><b>For</b>: Contributors and coding agents working on the Payload TypeScript monorepo.</sub><br>
<sub><b>Red lines</b>: No wildcard re-exports, hardcoded UI strings, access-control overrides for users, new SCSS or unflagged breaking changes; push or open pull requests only when asked.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/payloadcms/payload/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/logseq/logseq"><img src="assets/previews/200266231149.png" width="220" alt="logseq/logseq preview"></a></td>
<td valign="top"><a name="t-200266231149"></a><a href="https://github.com/logseq/logseq"><b>logseq/logseq</b></a><br>
<sub>📄 AGENTS.md · Clojure · 5.4 KB · ⭐ 46,047 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires bb lint and unit tests, fail-fast code without unrequested compatibility layers, SQL migrations for db-sync schema changes, and i18n helpers for UI text.<br>
<sub><b>For</b>: ClojureScript contributors to Logseq&#x27;s app, CLI, sync and localisation code</sub><br>
<sub><b>Red lines</b>: No unrequested backward compatibility or masking defaults; no agent names in commits, branches or PRs; no videos in Git; avoid js/Buffer in browser code.</sub><br>
<sub><b>Verify with</b>: <code>bb dev:lint-and-test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/logseq/logseq/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/grpc/grpc"><img src="assets/previews/20027729880.png" width="220" alt="grpc/grpc preview"></a></td>
<td valign="top"><a name="t-20027729880"></a><a href="https://github.com/grpc/grpc"><b>grpc/grpc</b></a><br>
<sub>📄 AGENTS.md · C++ · 3.1 KB · ⭐ 45,552 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps gRPC&#x27;s Bazel rule macros, BUILD file and test locations, dependency limits, and C++17 type and logging conventions.<br>
<sub><b>For</b>: C++17 contributors to gRPC core using Bazel and AI coding agents</sub><br>
<sub><b>Red lines</b>: No C++20 types, protobuf dependency in the :grpc target, unrequested BUILD files under src/, std::cerr or gpr_log logging, or unused named parameters.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/grpc/grpc/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vercel-labs/skills"><img src="assets/previews/2001134543109.png" width="220" alt="vercel-labs/skills preview"></a></td>
<td valign="top"><a name="t-2001134543109"></a><a href="https://github.com/vercel-labs/skills"><b>vercel-labs/skills</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 20.5 KB · ⭐ 44,928 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the skills CLI source tree, keeps the public API snapshotted and agent logic confined to definition files, and sets testing and signed-commit rules.<br>
<sub><b>For</b>: Contributors to a TypeScript CLI and library that installs agent skills</sub><br>
<sub><b>Red lines</b>: No unsigned commits, wildcard re-exports, prompting or exiting in API calls, renamed diagnostic codes, hardcoded agent IDs outside definitions, or import-time filesystem and environment reads.</sub><br>
<sub><b>Verify with</b>: <code>pnpm type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vercel-labs/skills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/colinhacks/zod"><img src="assets/previews/200245704608.png" width="220" alt="colinhacks/zod preview"></a></td>
<td valign="top"><a name="t-200245704608"></a><a href="https://github.com/colinhacks/zod"><b>colinhacks/zod</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 21.5 KB · ⭐ 44,680 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids schema-type branching in shared code and requires source changes to be measured for runtime speed, memory and bundle size, with Nub-based test gates.<br>
<sub><b>For</b>: Zod contributors and TypeScript library maintainers working on performance-sensitive validation code.</sub><br>
<sub><b>Red lines</b>: No version bumps or release triggers, log statements, JavaScript tests, or erasing contributor commits; ask before creating files.</sub><br>
<sub><b>Verify with</b>: <code>nub exec --node vitest run</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/colinhacks/zod/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gitroomhq/postiz-app"><img src="assets/previews/200664013991.png" width="220" alt="gitroomhq/postiz-app preview"></a></td>
<td valign="top"><a name="t-200664013991"></a><a href="https://github.com/gitroomhq/postiz-app"><b>gitroomhq/postiz-app</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 8.6 KB · ⭐ 44,441 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires layered backend code from controller to repository, provider-generic logic, versioned Temporal workflows, Prisma-only queries and numbered QA steps in every pull request.<br>
<sub><b>For</b>: NestJS, React and Temporal pnpm monorepo contributors working on a production system.</sub><br>
<sub><b>Red lines</b>: No raw SQL, non-pnpm managers, npm UI components, edits to merged workflows, throwing in payment webhook paths, returning credential-bearing rows, or publishing advisories without explicit approval.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gitroomhq/postiz-app/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/HeyPuter/puter"><img src="assets/previews/200766341786.png" width="220" alt="HeyPuter/puter preview"></a></td>
<td valign="top"><a name="t-200766341786"></a><a href="https://github.com/HeyPuter/puter"><b>HeyPuter/puter</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 37.9 KB · ⭐ 44,402 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps backend layers and their import boundaries, store-owned queries, append-only migrations, puter.js compatibility and typing requirements, and test and benchmark gates.<br>
<sub><b>For</b>: Contributors to a layered TypeScript backend and JavaScript SDK deployed multi-region.</sub><br>
<sub><b>Red lines</b>: No cross-layer access, edits to merged migrations, hand-edited generated types, ticket references in code, or unapproved SDK breaking changes.</sub><br>
<sub><b>Verify with</b>: <code>npm run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/HeyPuter/puter/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/duckdb/duckdb"><img src="assets/previews/200138754790.png" width="220" alt="duckdb/duckdb preview"></a></td>
<td valign="top"><a name="t-200138754790"></a><a href="https://github.com/duckdb/duckdb"><b>duckdb/duckdb</b></a><br>
<sub>📄 AGENTS.md · C++ · 20.8 KB · ⭐ 44,374 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps DuckDB&#x27;s query pipeline and source directories, and sets C++ rules for Vector access, static lifetimes, exception testing, formatting and test commands.<br>
<sub><b>For</b>: C++ contributors changing DuckDB&#x27;s engine, extensions or sqllogictest suites</sub><br>
<sub><b>Red lines</b>: No raw pointers, const_cast, legacy vector loops in new code, or typed DuckDB exception assertions in tests; tests must not emit warnings.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/duckdb/duckdb/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sxyazi/yazi"><img src="assets/previews/200663900193.png" width="220" alt="sxyazi/yazi preview"></a></td>
<td valign="top"><a name="t-200663900193"></a><a href="https://github.com/sxyazi/yazi"><b>sxyazi/yazi</b></a><br>
<sub>📄 AGENTS.md · Rust · 16.5 KB · ⭐ 44,290 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Rust and Lua conventions for a Cargo workspace: module layout, URL versus filesystem backend boundaries, minimal diffs, and per-package check, test and clippy validation.<br>
<sub><b>For</b>: Rust workspaces with Lua plugins that want strict style and simplification rules</sub><br>
<sub><b>Red lines</b>: No agent-created issues, pull requests or comments. No unrequested test changes or release builds. No restricted-path visibility or nightly-only features beyond formatting.</sub><br>
<sub><b>Verify with</b>: <code>stylua --color always --check .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sxyazi/yazi/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ShareX/ShareX"><img src="assets/previews/20013428264.png" width="220" alt="ShareX/ShareX preview"></a></td>
<td valign="top"><a name="t-20013428264"></a><a href="https://github.com/ShareX/ShareX"><b>ShareX/ShareX</b></a><br>
<sub>📄 AGENTS.md · C# · 12.2 KB · ⭐ 42,644 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps which C# projects may hold operating system code, bans native calls, WinForms and GDI+ in shared code, and requires Release builds and tests before pushing.<br>
<sub><b>For</b>: C#/.NET Avalonia desktop contributors keeping one codebase across Windows, Linux and macOS.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No force pushes or history rewrites, no native or OS-specific code in shared projects, no CA1416 suppression, no real user data in upload tests.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ShareX/ShareX/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/frappe/erpnext"><img src="assets/previews/2001864233.png" width="220" alt="frappe/erpnext preview"></a></td>
<td valign="top"><a name="t-2001864233"></a><a href="https://github.com/frappe/erpnext"><b>frappe/erpnext</b></a><br>
<sub>📄 AGENTS.md · Python · 5.1 KB · ⭐ 42,437 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps ERPNext modules, controller inheritance and ledger sources of truth, and requires server-side validation, permission checks, MariaDB-consistent queries and targeted tests.<br>
<sub><b>For</b>: Developers changing ERPNext or similar Frappe-based ERP code in Python and JavaScript.</sub><br>
<sub><b>Red lines</b>: No direct ledger row edits, monkey-patching Frappe, per-row queries, commits or rollbacks in tests, merging develop into PR branches, or new CRM/support features.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/frappe/erpnext/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/anthropics/financial-services"><img src="assets/previews/2001165056385.png" width="220" alt="anthropics/financial-services preview"></a></td>
<td valign="top"><a name="t-2001165056385"></a><a href="https://github.com/anthropics/financial-services"><b>anthropics/financial-services</b></a><br>
<sub>📄 CLAUDE.md · Python · 3.6 KB · ⭐ 42,214 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps agent, vertical and cookbook plugin directories, requires editing skills at their vertical source then syncing, and gates commits with a manifest and drift check.<br>
<sub><b>For</b>: Maintainers of Claude plugin marketplaces and financial-services agent templates.</sub><br>
<sub><b>Runs on</b>: macOS, Windows</sub><br>
<sub><b>Red lines</b>: PowerShell scripts should stay pure ASCII; bundled agent skill copies must not drift from their vertical-plugin sources.</sub><br>
<sub><b>Verify with</b>: <code>python3 scripts/check.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/anthropics/financial-services/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/facebookresearch/faiss"><img src="assets/previews/20081227005.png" width="220" alt="facebookresearch/faiss preview"></a></td>
<td valign="top"><a name="t-20081227005"></a><a href="https://github.com/facebookresearch/faiss"><b>facebookresearch/faiss</b></a><br>
<sub>📄 AGENTS.md · C++ · 8.5 KB · ⭐ 42,174 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Faiss design decisions on Index classes, error macros, CMake source registration, subclass-first cast ordering, Python-first testing and evidence needed for new index types.<br>
<sub><b>For</b>: C++ and Python contributors adding vector indexes or SIMD code to Faiss</sub><br>
<sub><b>Red lines</b>: No private members, new inline header files, internal-only dependencies, unconditional x86 SIMD flags, negated throw-if-not conditions or redundant tests.</sub><br>
<sub><b>Verify with</b>: <code>make -C build test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/facebookresearch/faiss/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/can1357/oh-my-pi"><img src="assets/previews/2001125856365.png" width="220" alt="can1357/oh-my-pi preview"></a></td>
<td valign="top"><a name="t-2001125856365"></a><a href="https://github.com/can1357/oh-my-pi"><b>can1357/oh-my-pi</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 32.3 KB · ⭐ 41,911 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps monorepo packages and fixes where model policy, shell command behavior, prompts and shared utilities belong, with TypeScript and Bun coding conventions.<br>
<sub><b>For</b>: Contributors to a Bun and TypeScript CLI coding agent with Rust crates</sub><br>
<sub><b>Red lines</b>: No unrequested commits, unconfirmed GitHub posts, hand-edited generated model files, inline imports, direct tsc or cargo test, or console logging under the TUI.</sub><br>
<sub><b>Verify with</b>: <code>bun check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/can1357/oh-my-pi/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/AlexsJones/llmfit"><img src="assets/previews/2001158588224.png" width="220" alt="AlexsJones/llmfit preview"></a></td>
<td valign="top"><a name="t-2001158588224"></a><a href="https://github.com/AlexsJones/llmfit"><b>AlexsJones/llmfit</b></a><br>
<sub>📄 AGENTS.md · Rust · 14.4 KB · ⭐ 41,907 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Rust workspace&#x27;s core, TUI, desktop, web and Python modules, their data flow, and conventions for TUI state, model data and dependencies.<br>
<sub><b>For</b>: Contributors to a Rust CLI/TUI with web, desktop and Python front ends</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unsafe code, no unwrap on user-facing paths, no hand edits to the generated model catalog, no pip dependencies in the scraper, no second TUI stack.</sub><br>
<sub><b>Verify with</b>: <code>cargo test --workspace</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/AlexsJones/llmfit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/JCodesMore/ai-website-cloner-template"><img src="assets/previews/2001180745961.png" width="220" alt="JCodesMore/ai-website-cloner-template preview"></a></td>
<td valign="top"><a name="t-2001180745961"></a><a href="https://github.com/JCodesMore/ai-website-cloner-template"><b>JCodesMore/ai-website-cloner-template</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 3.1 KB · ⭐ 41,474 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps where per-site components, assets and research go in a Next.js website-cloning template, with lint, typecheck and build commands and one canonical cloning skill.<br>
<sub><b>For</b>: Developers using AI agents to rebuild websites as Next.js, TypeScript, Tailwind projects</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No `any` types, no personal design changes while matching the target, no placeholder content, and no duplicating the cloning workflow in the Claude command file.</sub><br>
<sub><b>Verify with</b>: <code>npm run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/JCodesMore/ai-website-cloner-template/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/HKUDS/LightRAG"><img src="assets/previews/200866513204.png" width="220" alt="HKUDS/LightRAG preview"></a></td>
<td valign="top"><a name="t-200866513204"></a><a href="https://github.com/HKUDS/LightRAG"><b>HKUDS/LightRAG</b></a><br>
<sub>📄 AGENTS.md · Python · 45.9 KB · ⭐ 41,310 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps LightRAG&#x27;s module layout and requires reading design contracts before changing storage, pipeline concurrency, purge recovery, configuration or relation-weight code.<br>
<sub><b>For</b>: Contributors to a Python RAG framework with pluggable storage and a React WebUI.</sub><br>
<sub><b>Red lines</b>: Never lose data or swallow failures; no live services in unit tests; never backfill write-state metadata; the CLI package must not import the core library.</sub><br>
<sub><b>Verify with</b>: <code>bun test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/HKUDS/LightRAG/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/styled-components/styled-components"><img src="assets/previews/20065794292.png" width="220" alt="styled-components/styled-components preview"></a></td>
<td valign="top"><a name="t-20065794292"></a><a href="https://github.com/styled-components/styled-components"><b>styled-components/styled-components</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 37.7 KB · ⭐ 41,007 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets rules for server-component, React Native and web render paths, CSS parser security, hook and effect bans, strict typing, and test-first development.<br>
<sub><b>For</b>: Contributors to a TypeScript CSS-in-JS library spanning web, RSC and React Native</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No effect hooks in library code, type-checker bypasses, DOM imports in the native entry, git stash, unapproved new-branch pushes, merge commits, or manual changelog edits.</sub><br>
<sub><b>Verify with</b>: <code>pnpm check:type-resolution</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/styled-components/styled-components/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/DioxusLabs/dioxus"><img src="assets/previews/200329782568.png" width="220" alt="DioxusLabs/dioxus preview"></a></td>
<td valign="top"><a name="t-200329782568"></a><a href="https://github.com/DioxusLabs/dioxus"><b>DioxusLabs/dioxus</b></a><br>
<sub>📄 AGENTS.md · Rust · 3.8 KB · ⭐ 40,252 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Dioxus Rust workspace packages and points agents to per-subsystem architecture notes for core, CLI, RSX, signals, fullstack, renderers and hot-reload.<br>
<sub><b>For</b>: Contributors and agents navigating the Dioxus cross-platform Rust UI framework codebase</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web, iOS, Android</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/DioxusLabs/dioxus/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Kong/insomnia"><img src="assets/previews/20056899284.png" width="220" alt="Kong/insomnia preview"></a></td>
<td valign="top"><a name="t-20056899284"></a><a href="https://github.com/Kong/insomnia"><b>Kong/insomnia</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 13.8 KB · ⭐ 40,233 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the monorepo packages and sets data-query, mutation, IPC and database-buffering patterns, plus lint, type-check, test and circular-import gates.<br>
<sub><b>For</b>: Contributors to an Electron, React and TypeScript npm workspaces monorepo</sub><br>
<sub><b>Red lines</b>: No unrequested reformatting or refactoring, no new router clientActions for data mutations, no bare TanStack Query hooks, and no skipping install scripts in worktree setup.</sub><br>
<sub><b>Verify with</b>: <code>npm run type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Kong/insomnia/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/spacedriveapp/spacedrive"><img src="assets/previews/200410749029.png" width="220" alt="spacedriveapp/spacedrive preview"></a></td>
<td valign="top"><a name="t-200410749029"></a><a href="https://github.com/spacedriveapp/spacedrive"><b>spacedriveapp/spacedrive</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Rust · 26.8 KB · ⭐ 39,942 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps a Rust daemon-client layout with action and query modules, operation registration macros, source-store data boundaries and generated TypeScript types.<br>
<sub><b>For</b>: Contributors to a Rust core with Tauri, React and WASM extensions</sub><br>
<sub><b>Runs on</b>: macOS, Web, iOS</sub><br>
<sub><b>Red lines</b>: No manual Wire implementations, println, casts to any or redefined backend types; ask before cleaning the Cargo build; never assume source stores are rebuildable.</sub><br>
<sub><b>Verify with</b>: <code>cargo test --workspace</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/spacedriveapp/spacedrive/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/spacedriveapp/spacedrive/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/TriliumNext/Trilium"><img src="assets/previews/20092111509.png" width="220" alt="TriliumNext/Trilium preview"></a></td>
<td valign="top"><a name="t-20092111509"></a><a href="https://github.com/TriliumNext/Trilium"><b>TriliumNext/Trilium</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 52.7 KB · ⭐ 39,653 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps a pnpm monorepo&#x27;s apps, shared core, cache layers and UI conventions, and sets rules for typechecking, narrow tests and git use.<br>
<sub><b>For</b>: TypeScript monorepo contributors on Trilium&#x27;s server, Preact client, Electron and browser builds</sub><br>
<sub><b>Runs on</b>: Linux, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No ESLint runs, full test suites during development, tree-wide git operations, issue comments, direct database writes, or Node built-ins in shared core.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/TriliumNext/Trilium/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/RSSNext/Folo"><img src="assets/previews/200783512367.png" width="220" alt="RSSNext/Folo preview"></a></td>
<td valign="top"><a name="t-200783512367"></a><a href="https://github.com/RSSNext/Folo"><b>RSSNext/Folo</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 7.5 KB · ⭐ 39,558 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps a pnpm and Turbo monorepo&#x27;s apps and shared packages, sets UI color, icon and motion conventions, and requires typecheck, lint, then test.<br>
<sub><b>For</b>: TypeScript teams building Electron, web and Expo apps in one monorepo.</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: Avoid `any`, inline JSX styles, `node:path`, i18n default values or nested-style keys, and external React Native stylesheets for new UI.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/RSSNext/Folo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ant-design/ant-design-pro"><img src="assets/previews/200101394335.png" width="220" alt="ant-design/ant-design-pro preview"></a></td>
<td valign="top"><a name="t-200101394335"></a><a href="https://github.com/ant-design/ant-design-pro"><b>ant-design/ant-design-pro</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 5.9 KB · ⭐ 39,041 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Umi Max config, convention files, auth, state and styling layers; requires Biome and antd lint to pass and bans editing generated services.<br>
<sub><b>For</b>: React and TypeScript teams building admin apps on Ant Design Pro</sub><br>
<sub><b>Red lines</b>: No hand edits to generated services, no ESLint or Prettier, no yarn or pnpm, no guessing antd APIs; commit before the irreversible simplify script.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ant-design/ant-design-pro/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/anywhere-labs/dsh-desktop"><img src="assets/previews/2001333321333.png" width="220" alt="anywhere-labs/dsh-desktop preview"></a></td>
<td valign="top"><a name="t-2001333321333"></a><a href="https://github.com/anywhere-labs/dsh-desktop"><b>anywhere-labs/dsh-desktop</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 7.6 KB · ⭐ 38,186 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the desktop packages around a pinned upstream submodule, sets Beta-to-Next sync and variant checks, and defines headless typecheck, test and release gates.<br>
<sub><b>For</b>: TypeScript Electron teams maintaining mirrored desktop channels over an upstream submodule</sub><br>
<sub><b>Runs on</b>: macOS, Windows</sub><br>
<sub><b>Red lines</b>: No editing the upstream submodule from feature branches, forking the official frontend, or touching deprecated Stable beyond shared modules. Builds and tests must stay headless.</sub><br>
<sub><b>Verify with</b>: <code>corepack yarn check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/anywhere-labs/dsh-desktop/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/alibaba/arthas"><img src="assets/previews/200146633589.png" width="220" alt="alibaba/arthas preview"></a></td>
<td valign="top"><a name="t-200146633589"></a><a href="https://github.com/alibaba/arthas"><b>alibaba/arthas</b></a><br>
<sub>📄 AGENTS.md · Java · 3.4 KB · ⭐ 37,659 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Arthas modules and requires JDK 8 compatibility, class-loading isolation, Command-Model-View separation, synced bilingual docs and module-scoped Maven tests.<br>
<sub><b>For</b>: Contributors to Arthas, a multi-module Java JVM diagnostic tool with Vue console.</sub><br>
<sub><b>Red lines</b>: No hand-editing generated output, silent error swallowing, fake defaults, unrelated refactoring or repo-wide formatting; diagnostics must not disrupt business threads.</sub><br>
<sub><b>Verify with</b>: <code>./mvnw -pl core -am test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/alibaba/arthas/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/utmapp/UTM"><img src="assets/previews/200181042062.png" width="220" alt="utmapp/UTM preview"></a></td>
<td valign="top"><a name="t-200181042062"></a><a href="https://github.com/utmapp/UTM"><b>utmapp/UTM</b></a><br>
<sub>📄 AGENTS.md · Swift · 3.1 KB · ⭐ 37,582 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps UTM&#x27;s backend and SwiftUI layers and two VM backends, forbids hand-editing generated files, and requires AI attribution trailers and pre-PR review.<br>
<sub><b>For</b>: Swift contributors working on a QEMU and Virtualization.framework VM app.</sub><br>
<sub><b>Runs on</b>: macOS, iOS</sub><br>
<sub><b>Red lines</b>: No hand-editing generated files, extending legacy config readers, touching unrelated files, or adding co-author trailers or session links.</sub><br>
<sub><b>Verify with</b>: <code>./scripts/build_utm.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/utmapp/UTM/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jdx/mise"><img src="assets/previews/200586920414.png" width="220" alt="jdx/mise preview"></a></td>
<td valign="top"><a name="t-200586920414"></a><a href="https://github.com/jdx/mise"><b>jdx/mise</b></a><br>
<sub>📄 AGENTS.md · Rust · 36.0 KB · ⭐ 37,366 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Rust library/binary split, backends and generated files, forbids vendored registry edits and Clippy suppressions, and sets versioning, deprecation and registry rules.<br>
<sub><b>For</b>: Contributors and agents working on the mise Rust CLI codebase.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No vendored registry or plugin edits, Clippy allow attributes, hand-edited generated schemas or docs, semver assumptions about tool versions, or unapproved destructive commands.</sub><br>
<sub><b>Verify with</b>: <code>mise run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jdx/mise/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/meta/astryx"><img src="assets/previews/2001131202426.png" width="220" alt="meta/astryx preview"></a></td>
<td valign="top"><a name="t-2001131202426"></a><a href="https://github.com/meta/astryx"><b>meta/astryx</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 17.8 KB · ⭐ 37,194 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires checking governing spec records before edits, limits new Effects and data attributes, bans barrel imports inside packages, and gates pull requests on preflight checks.<br>
<sub><b>For</b>: Contributors to a TypeScript, React and StyleX design system using pnpm.</sub><br>
<sub><b>Red lines</b>: No internal Meta context in commits, no barrel imports within packages, no unapproved data attributes, no script-positioned anchored layers, no per-item catalog manifests.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/meta/astryx/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/hiddify/hiddify-app"><img src="assets/previews/200643504282.png" width="220" alt="hiddify/hiddify-app preview"></a></td>
<td valign="top"><a name="t-200643504282"></a><a href="https://github.com/hiddify/hiddify-app"><b>hiddify/hiddify-app</b></a><br>
<sub>📄 AGENTS.md · Dart · 9.4 KB · ⭐ 35,373 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the Flutter app&#x27;s layers and its boundary with the Go core submodule, and sets code generation, testing, documentation and pull request rules.<br>
<sub><b>For</b>: Flutter and Riverpod contributors to a cross-platform client wrapping a Go core.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, iOS, Android</sub><br>
<sub><b>Red lines</b>: No app-side workarounds for core bugs, hand-edited generated files, hardcoded UI text, one-sided renames of shared keys, or committed secrets and core libraries.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/hiddify/hiddify-app/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sahat/hackathon-starter"><img src="assets/previews/20014370955.png" width="220" alt="sahat/hackathon-starter preview"></a></td>
<td valign="top"><a name="t-20014370955"></a><a href="https://github.com/sahat/hackathon-starter"><b>sahat/hackathon-starter</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 29.9 KB · ⭐ 35,262 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps core versus optional features, linking each OAuth provider, API and AI example to its routes, env vars, packages and tests for complete removal.<br>
<sub><b>For</b>: Node.js/Express developers trimming Hackathon Starter boilerplate with coding agents</sub><br>
<sub><b>Red lines</b>: Do not delete core auth, session or layout files, shared account views, or the shared OAuth failure route; verify claims against current code.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sahat/hackathon-starter/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pcottle/learnGitBranching"><img src="assets/previews/2005405654.png" width="220" alt="pcottle/learnGitBranching preview"></a></td>
<td valign="top"><a name="t-2005405654"></a><a href="https://github.com/pcottle/learnGitBranching"><b>pcottle/learnGitBranching</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 8.7 KB · ⭐ 34,347 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the simulated git engine, command parsing, visuals, Flux stores, levels and lazy locale loading, with Yarn build, Jasmine test and ESLint commands.<br>
<sub><b>For</b>: Contributors to a client-side JavaScript git visualization game using Vite and Jasmine</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Verify with</b>: <code>yarn lint &amp;&amp; yarn test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pcottle/learnGitBranching/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/topoteretes/cognee"><img src="assets/previews/200679343504.png" width="220" alt="topoteretes/cognee preview"></a></td>
<td valign="top"><a name="t-200679343504"></a><a href="https://github.com/topoteretes/cognee"><b>topoteretes/cognee</b></a><br>
<sub>📄 AGENTS.md · Python · 7.8 KB · ⭐ 34,157 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Python repository layout, sets design principles like fail-fast and no fallbacks, and checks layer boundaries with enola against a declared intent file.<br>
<sub><b>For</b>: Python 3.10–3.14 contributors to Cognee&#x27;s SDK, API, pipelines and adapters</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No fallbacks, backups or unrequested limits and expiries; ask before changing existing bounds; keep blocking work off async request paths; make surgical changes only.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest cognee/tests/unit/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/topoteretes/cognee/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/projectdiscovery/nuclei"><img src="assets/previews/200252813491.png" width="220" alt="projectdiscovery/nuclei preview"></a></td>
<td valign="top"><a name="t-200252813491"></a><a href="https://github.com/projectdiscovery/nuclei"><b>projectdiscovery/nuclei</b></a><br>
<sub>📄 CLAUDE.md · Go · 4.1 KB · ⭐ 34,005 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Go scanner&#x27;s core packages, protocol interface and execution flow, and lists make targets for build, race-detecting tests, integration tests and template validation.<br>
<sub><b>For</b>: Go contributors working on a YAML-template vulnerability scanner&#x27;s engine and protocols.</sub><br>
<sub><b>Red lines</b>: Functional suite is meant for CI only; consult the security context file before writing or reviewing security-sensitive code.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/projectdiscovery/nuclei/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/BigPizzaV3/CodexPlusPlus"><img src="assets/previews/2001230751102.png" width="220" alt="BigPizzaV3/CodexPlusPlus preview"></a></td>
<td valign="top"><a name="t-2001230751102"></a><a href="https://github.com/BigPizzaV3/CodexPlusPlus"><b>BigPizzaV3/CodexPlusPlus</b></a><br>
<sub>📄 AGENTS.md · Rust · 9.6 KB · ⭐ 33,918 · 🕒 Rules as of 2026-12-26 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the Rust workspace and Tauri manager, and sets test sandbox isolation, stable extension API, renderer injection assembly, local data safety and release rules.<br>
<sub><b>For</b>: Contributors to a Rust and Tauri desktop app with a React TypeScript frontend</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No broad irreversible deletes or elevated commands, no exposing secrets, tests must not touch real user state, no unrequested dependency or manifest changes, no AI co-author lines.</sub><br>
<sub><b>Verify with</b>: <code>npm test --prefix apps/codex-plus-manager</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/BigPizzaV3/CodexPlusPlus/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Zackriya-Solutions/meetily"><img src="assets/previews/200908589694.png" width="220" alt="Zackriya-Solutions/meetily preview"></a></td>
<td valign="top"><a name="t-200908589694"></a><a href="https://github.com/Zackriya-Solutions/meetily"><b>Zackriya-Solutions/meetily</b></a><br>
<sub>📄 AGENTS.md · Rust · 6.4 KB · ⭐ 33,682 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Tauri/Next.js meeting app&#x27;s source areas, guards audio pipeline behavior and command contracts, and requires explicit authorization before commits or pull requests.<br>
<sub><b>For</b>: Rust/Tauri and Next.js developers working on desktop audio and transcription apps.</sub><br>
<sub><b>Red lines</b>: No commits, pushes, issues, PRs or comments without permission; no new behavior in legacy backend; no sharing private recordings or credentials; never invent test results.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run tauri:build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Zackriya-Solutions/meetily/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/decolua/9router"><img src="assets/previews/2001128025899.png" width="220" alt="decolua/9router preview"></a></td>
<td valign="top"><a name="t-2001128025899"></a><a href="https://github.com/decolua/9router"><b>decolua/9router</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 8.0 KB · ⭐ 33,648 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the request flow, translator engine, provider registry and SQLite persistence of an AI routing gateway, with test baselines and security-first PR review.<br>
<sub><b>For</b>: JavaScript and Next.js developers maintaining an OpenAI-compatible multi-provider AI gateway</sub><br>
<sub><b>Red lines</b>: No hand-editing the generated provider index, no hardcoded role or model strings, token-saver hooks must never throw, and client IP header protections must be preserved.</sub><br>
<sub><b>Verify with</b>: <code>npx eslint .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/decolua/9router/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/podman-container-tools/podman"><img src="assets/previews/200109145553.png" width="220" alt="podman-container-tools/podman preview"></a></td>
<td valign="top"><a name="t-200109145553"></a><a href="https://github.com/podman-container-tools/podman"><b>podman-container-tools/podman</b></a><br>
<sub>📄 AGENTS.md · Go · 8.9 KB · ⭐ 33,604 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Podman&#x27;s CLI, libpod and domain layers with local and remote paths, and requires validation, signed commits and untouched vendored code.<br>
<sub><b>For</b>: Upstream contributors to Podman&#x27;s Go codebase using AI coding assistants</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No direct edits to vendored code, no coding-agent attribution in commits or PR descriptions, and security issues must not be reported publicly.</sub><br>
<sub><b>Verify with</b>: <code>make validatepr</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/podman-container-tools/podman/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/remix-run/remix"><img src="assets/previews/200307489284.png" width="220" alt="remix-run/remix preview"></a></td>
<td valign="top"><a name="t-200307489284"></a><a href="https://github.com/remix-run/remix"><b>remix-run/remix</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 11.0 KB · ⭐ 33,539 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps pnpm monorepo export and package boundaries, and sets code style, deterministic test, git worktree, change file and validation rules for Remix 3.<br>
<sub><b>For</b>: Contributors and coding agents working on the Remix TypeScript monorepo</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No cross-package re-exports, barrels in src/lib, fixed waits in tests, loop-generated tests inside describe blocks, or AI attribution on GitHub content.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test &amp;&amp; pnpm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/remix-run/remix/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/remix-run/remix/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/atuinsh/atuin"><img src="assets/previews/200301244405.png" width="220" alt="atuinsh/atuin preview"></a></td>
<td valign="top"><a name="t-200301244405"></a><a href="https://github.com/atuinsh/atuin"><b>atuinsh/atuin</b></a><br>
<sub>📄 AGENTS.md · Rust · 10.4 KB · ⭐ 33,097 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Rust workspace crates and client crate placement, sets rstest and clippy gates, forbids editing existing migrations, and requires AI disclosure in pull requests.<br>
<sub><b>For</b>: Contributors and AI agents working on Atuin&#x27;s Rust CLI, daemon and sync server.</sub><br>
<sub><b>Red lines</b>: No edits to existing migrations (one sidecar exception), no client domain types in the common crate, no casual database calls in hot paths; unsafe code denied.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/atuinsh/atuin/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/filamentphp/filament"><img src="assets/previews/200248372441.png" width="220" alt="filamentphp/filament preview"></a></td>
<td valign="top"><a name="t-200248372441"></a><a href="https://github.com/filamentphp/filament"><b>filamentphp/filament</b></a><br>
<sub>📄 AGENTS.md · PHP · 11.3 KB · ⭐ 32,776 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Filament&#x27;s Classic Livewire packages and experimental Inertia React implementations, and sets PHP naming, fluent API, JavaScript cleanup, CSS hook, testing and docs rules.<br>
<sub><b>For</b>: Contributors to Filament&#x27;s Laravel PHP packages and its experimental React ports.</sub><br>
<sub><b>Red lines</b>: No abbreviated variable names, final or readonly classes, or Tailwind classes in Blade views; no new tests for non-behaviour changes; don&#x27;t start every demo at once.</sub><br>
<sub><b>Verify with</b>: <code>composer test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/filamentphp/filament/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/floci-io/floci"><img src="assets/previews/2001160497244.png" width="220" alt="floci-io/floci preview"></a></td>
<td valign="top"><a name="t-2001160497244"></a><a href="https://github.com/floci-io/floci"><b>floci-io/floci</b></a><br>
<sub>📄 AGENTS.md · Java · 29.9 KB · ⭐ 32,691 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the layers, AWS wire protocols and storage factory of a Java AWS emulator, with steps for adding services and CloudFormation types and partition-literal checks.<br>
<sub><b>For</b>: Java 25 and Quarkus contributors building AWS-compatible emulator services.</sub><br>
<sub><b>Red lines</b>: No custom endpoint shapes, convenience format changes, unrequested broad refactors, direct storage instantiation, hardcoded partition literals, empty catch blocks or latest image tags.</sub><br>
<sub><b>Verify with</b>: <code>./mvnw test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/floci-io/floci/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/conductor-oss/conductor"><img src="assets/previews/200728981719.png" width="220" alt="conductor-oss/conductor preview"></a></td>
<td valign="top"><a name="t-200728981719"></a><a href="https://github.com/conductor-oss/conductor"><b>conductor-oss/conductor</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Java · 12.1 KB · ⭐ 32,609 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Conductor&#x27;s modules, keeping DAO interfaces in core and implementations in persistence modules, and sets rules for pinned dependencies and source-verified docs.<br>
<sub><b>For</b>: Java 25 Gradle contributors working on a pluggable workflow orchestration server</sub><br>
<sub><b>Red lines</b>: No auto-bumping pinned dependencies, committing secrets, linking specific Java distributions, emojis in code, or unmarked unverified doc examples.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/conductor-oss/conductor/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/conductor-oss/conductor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/meta/rocksdb"><img src="assets/previews/2006934395.png" width="220" alt="meta/rocksdb preview"></a></td>
<td valign="top"><a name="t-2006934395"></a><a href="https://github.com/meta/rocksdb"><b>meta/rocksdb</b></a><br>
<sub>📄 CLAUDE.md · C++ · 38.8 KB · ⭐ 32,453 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets RocksDB review rules covering component layer contracts, file format versioning, compatibility, data integrity priority, hot-path performance and test coverage.<br>
<sub><b>For</b>: C++ contributors and AI agents writing or reviewing RocksDB storage engine changes.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Avoid new defaulted parameters, C-style or static casts, plain auto declarations, silently ignored failures, automatic data loss, and costs for users with features disabled.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/meta/rocksdb/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ReactiveX/rxjs"><img src="assets/previews/20032247847.png" width="220" alt="ReactiveX/rxjs preview"></a></td>
<td valign="top"><a name="t-20032247847"></a><a href="https://github.com/ReactiveX/rxjs"><b>ReactiveX/rxjs</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 3.6 KB · ⭐ 31,758 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets boundaries for RxJS Next: build on the native Observable, extend it only through exported Symbols, and keep RxJS 7 compatibility in a separate layer.<br>
<sub><b>For</b>: Contributors to the platform-based RxJS rewrite in TypeScript.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No polyfill over a conforming native Observable, no string-named RxJS methods, no unapproved global Symbol keys, no reviving removed RxJS 7 internals.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ReactiveX/rxjs/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/every-app/open-seo"><img src="assets/previews/2001168753718.png" width="220" alt="every-app/open-seo preview"></a></td>
<td valign="top"><a name="t-2001168753718"></a><a href="https://github.com/every-app/open-seo"><b>every-app/open-seo</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 9.2 KB · ⭐ 31,352 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets server function, service and repository layering, dual SQLite and Postgres compatibility, Vitest testing rules, Every App deploy restrictions and plugin version bumps.<br>
<sub><b>For</b>: TypeScript TanStack apps on Cloudflare Workers with Drizzle-style data layers and agent plugins</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No Wrangler or cf deploys for Every App mode, no client-supplied identity, no mocked ORM chains, no test-only exports, no secrets in docs or logs.</sub><br>
<sub><b>Verify with</b>: <code>node .agents/skills/design-pass/scripts/check.mjs</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/every-app/open-seo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nanocoai/nanoclaw"><img src="assets/previews/2001146738089.png" width="220" alt="nanocoai/nanoclaw preview"></a></td>
<td valign="top"><a name="t-2001146738089"></a><a href="https://github.com/nanocoai/nanoclaw"><b>nanocoai/nanoclaw</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 33.6 KB · ⭐ 31,349 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the host process, per-session agent containers, two-database message split, entity model and key source files, plus v1-to-v2 merge, credential and pull request rules.<br>
<sub><b>For</b>: TypeScript developers working on a containerised personal AI assistant with Node and Bun.</sub><br>
<sub><b>Red lines</b>: No hand-merging v2 into v1 installs; never edit regenerated group files; secrets stay in the gateway; show PR diffs and await approval.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nanocoai/nanoclaw/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/transloadit/uppy"><img src="assets/previews/20046273445.png" width="220" alt="transloadit/uppy preview"></a></td>
<td valign="top"><a name="t-20046273445"></a><a href="https://github.com/transloadit/uppy"><b>transloadit/uppy</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.9 KB · ⭐ 31,124 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Uppy&#x27;s monorepo packages and plugin types, requires Biome and typecheck before commits, forbids breaking Companion API changes, and requires independent AI review of pull requests.<br>
<sub><b>For</b>: Contributors and coding agents working on Uppy&#x27;s TypeScript Yarn-workspaces monorepo</sub><br>
<sub><b>Red lines</b>: No committing API keys or tokens; no breaking Companion endpoints, config, OAuth redirects or client compatibility; no merging without independent agent review.</sub><br>
<sub><b>Verify with</b>: <code>yarn check &amp;&amp; yarn typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/transloadit/uppy/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/helm/helm"><img src="assets/previews/20043723161.png" width="220" alt="helm/helm preview"></a></td>
<td valign="top"><a name="t-20043723161"></a><a href="https://github.com/helm/helm"><b>helm/helm</b></a><br>
<sub>📄 AGENTS.md · Go · 3.5 KB · ⭐ 30,829 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Helm&#x27;s CLI, public and internal Go packages, requires backward compatibility for APIs and commands, and sets testing, sign-off and branching rules.<br>
<sub><b>For</b>: Contributors changing Helm&#x27;s Go SDK or CLI who must preserve compatibility.</sub><br>
<sub><b>Red lines</b>: No breaking public API signatures, CLI commands, flags or expected behaviour, except minimal changes for security fixes. Commits need DCO sign-off.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/helm/helm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/kestra-io/kestra"><img src="assets/previews/200204164353.png" width="220" alt="kestra-io/kestra preview"></a></td>
<td valign="top"><a name="t-200204164353"></a><a href="https://github.com/kestra-io/kestra"><b>kestra-io/kestra</b></a><br>
<sub>📄 AGENTS.md · Java · 31.1 KB · ⭐ 30,592 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Gradle modules and sets layering rules for controllers, workers and the UI design system, plus targeted test commands per changed area.<br>
<sub><b>For</b>: Java/Micronaut and Vue 3 monorepo contributors working on Kestra open source.</sub><br>
<sub><b>Red lines</b>: No field injection, business logic in controllers, repository dependencies in worker code, styling outside the design system, hand-written Pebble delimiter checks, or nested test classes.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew build -x integrationTest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/kestra-io/kestra/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Genesis-Embodied-AI/genesis-world"><img src="assets/previews/200712225112.png" width="220" alt="Genesis-Embodied-AI/genesis-world preview"></a></td>
<td valign="top"><a name="t-200712225112"></a><a href="https://github.com/Genesis-Embodied-AI/genesis-world"><b>Genesis-Embodied-AI/genesis-world</b></a><br>
<sub>📄 AGENTS.md · Python · 73.6 KB · ⭐ 30,530 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets coding rules for the Genesis simulation engine: solver data ownership, Quadrants kernel conventions, tensor transfer helpers, and identical physics across backends.<br>
<sub><b>For</b>: Python contributors to GPU physics simulation engines using Quadrants kernels and torch</sub><br>
<sub><b>Red lines</b>: Bans getattr/hasattr, catch-all exceptions, code duplication, unnecessary casts, hiding invalid values, augmented assignment on kernel fields, and continuing when contribution guidelines are violated.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Genesis-Embodied-AI/genesis-world/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jitsi/jitsi-meet"><img src="assets/previews/20015225670.png" width="220" alt="jitsi/jitsi-meet preview"></a></td>
<td valign="top"><a name="t-20015225670"></a><a href="https://github.com/jitsi/jitsi-meet"><b>jitsi/jitsi-meet</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 14.7 KB · ⭐ 30,496 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps web and native platform file suffixes, Redux feature layout and bundle entries, and requires warning-free lint and TypeScript checks before commits.<br>
<sub><b>For</b>: Contributors to a TypeScript React and React Native video conferencing app.</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: Avoid the any type and index files; commits need scoped Conventional Commits; lint and type checks must show zero warnings; justify bundle-growing dependencies.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint:ci &amp;&amp; npm run tsc:ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jitsi/jitsi-meet/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/maotoumao/MusicFree"><img src="assets/previews/200527600676.png" width="220" alt="maotoumao/MusicFree preview"></a></td>
<td valign="top"><a name="t-200527600676"></a><a href="https://github.com/maotoumao/MusicFree"><b>maotoumao/MusicFree</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 13.2 KB · ⭐ 30,369 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps one-way layer dependencies, dependency injection between core modules, plugin runtime isolation, frozen wire fields, and pre-delivery typecheck, lint, dependency and test gates.<br>
<sub><b>For</b>: React Native TypeScript teams building a plugin-based music player with native audio code.</sub><br>
<sub><b>Runs on</b>: iOS, Android</sub><br>
<sub><b>Red lines</b>: No reverse layer imports, hardcoded colors or sizes, wire field changes, unrequested refactors, or reading release signing secrets; ask before adding dependencies or changing contracts.</sub><br>
<sub><b>Verify with</b>: <code>npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/maotoumao/MusicFree/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/alibaba/page-agent"><img src="assets/previews/2001062458369.png" width="220" alt="alibaba/page-agent preview"></a></td>
<td valign="top"><a name="t-2001062458369"></a><a href="https://github.com/alibaba/page-agent"><b>alibaba/page-agent</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 7.2 KB · ⭐ 29,812 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps an npm workspaces monorepo, sets import and dependency boundaries between core, LLM, UI and DOM controller packages, and defines Vitest testing conventions.<br>
<sub><b>For</b>: TypeScript monorepo contributors building browser-based LLM agents and extensions</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No redundant or implementation-mirroring tests; live API tests stay out of default test and CI runs; do not hide errors; code and comments in English.</sub><br>
<sub><b>Verify with</b>: <code>npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/alibaba/page-agent/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/huggingface/lerobot"><img src="assets/previews/200748713144.png" width="220" alt="huggingface/lerobot preview"></a></td>
<td valign="top"><a name="t-200748713144"></a><a href="https://github.com/huggingface/lerobot"><b>huggingface/lerobot</b></a><br>
<sub>📄 AGENTS.md · Python · 6.0 KB · ⭐ 29,660 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the src/lerobot package layout and sets cross-package import rules, optional-dependency guards, pytest marks for extras and GPU, and mypy and pre-commit checks.<br>
<sub><b>For</b>: Python and PyTorch robotics contributors using uv and optional extras</sub><br>
<sub><b>Red lines</b>: No cross-package imports from another package&#x27;s files or subpackages, with stated exceptions; do not call is_package_available for optional dependencies.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/huggingface/lerobot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/citrolabs/ego-lite"><img src="assets/previews/2001212503250.png" width="220" alt="citrolabs/ego-lite preview"></a></td>
<td valign="top"><a name="t-2001212503250"></a><a href="https://github.com/citrolabs/ego-lite"><b>citrolabs/ego-lite</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 12.2 KB · ⭐ 29,627 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the ego-browser CDP harness&#x27;s runtime modules and task-space model, defines which work belongs in the browser rather than the SDK, and sets test gates.<br>
<sub><b>For</b>: Node 22+ ESM developers working on browser-automation SDKs and agent skills</sub><br>
<sub><b>Runs on</b>: macOS, Windows</sub><br>
<sub><b>Red lines</b>: Do not build SDK workarounds for browser gaps, hand-edit the plugin&#x27;s skill copy, or take manual control or reuse spaces during E2E runs.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/citrolabs/ego-lite/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/requarks/wiki"><img src="assets/previews/20065848095.png" width="220" alt="requarks/wiki preview"></a></td>
<td valign="top"><a name="t-20065848095"></a><a href="https://github.com/requarks/wiki"><b>requarks/wiki</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 27.8 KB · ⭐ 29,534 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps three separate workspaces and sets rules for database migrations, permission enforcement, code style and how far to verify changes in Wiki.js 3.x.<br>
<sub><b>For</b>: Contributors to a Fastify, Drizzle, PostgreSQL and Vue 3 wiki codebase</sub><br>
<sub><b>Red lines</b>: No new global permissions without maintainer approval, no gh CLI, no ESLint or Prettier, no hand-editing build output, no legacy fallbacks after migrations.</sub><br>
<sub><b>Verify with</b>: <code>npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/requarks/wiki/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/swagger-api/swagger-ui"><img src="assets/previews/2002055965.png" width="220" alt="swagger-api/swagger-ui preview"></a></td>
<td valign="top"><a name="t-2002055965"></a><a href="https://github.com/swagger-api/swagger-ui"><b>swagger-api/swagger-ui</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 31.8 KB · ⭐ 29,120 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Swagger UI&#x27;s plugin layout, forbids cross-plugin imports, requires TypeScript for new files, and lists lint, Jest, Playwright and artifact test commands.<br>
<sub><b>For</b>: Contributors to Swagger UI&#x27;s React and Redux plugin-based JavaScript codebase</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No new plain JavaScript files, no cross-plugin imports, no dynamically built Tailwind class names, no drive-by SCSS migration, zero lint warnings on staged files.</sub><br>
<sub><b>Verify with</b>: <code>npm run test:unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/swagger-api/swagger-ui/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/phuryn/pm-skills"><img src="assets/previews/2001170266927.png" width="220" alt="phuryn/pm-skills preview"></a></td>
<td valign="top"><a name="t-2001170266927"></a><a href="https://github.com/phuryn/pm-skills"><b>phuryn/pm-skills</b></a><br>
<sub>📄 CLAUDE.md · 7.9 KB · ⭐ 28,945 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a nine-plugin marketplace, forbids cross-plugin command references, and requires validator and unittest runs, synced versions and changelog entries after changes.<br>
<sub><b>For</b>: Maintainers of multi-plugin Claude Code or Cowork skill and command marketplaces.</sub><br>
<sub><b>Red lines</b>: No hard references to other plugins&#x27; commands; no promotional tone in further-reading links; no independent per-plugin versioning; skill names must match directory names.</sub><br>
<sub><b>Verify with</b>: <code>python3 -m unittest discover -s tests</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/phuryn/pm-skills/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/agentskills/agentskills"><img src="assets/previews/2001117639997.png" width="220" alt="agentskills/agentskills preview"></a></td>
<td valign="top"><a name="t-2001117639997"></a><a href="https://github.com/agentskills/agentskills"><b>agentskills/agentskills</b></a><br>
<sub>📄 AGENTS.md · Python · 1.9 KB · ⭐ 28,392 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets the specification file as sole authority for the format, limits work on the demo reference library, and points contributors to CONTRIBUTING.md.<br>
<sub><b>For</b>: Contributors to the Agent Skills specification and its Mintlify documentation site.</sub><br>
<sub><b>Red lines</b>: Do not add speculative format requirements, treat implementation behaviour as normative, or change skills-ref/ unless the task explicitly scopes it.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/agentskills/agentskills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Wox-launcher/Wox"><img src="assets/previews/20015315789.png" width="220" alt="Wox-launcher/Wox preview"></a></td>
<td valign="top"><a name="t-20015315789"></a><a href="https://github.com/Wox-launcher/Wox"><b>Wox-launcher/Wox</b></a><br>
<sub>📄 AGENTS.md · Go · 12.6 KB · ⭐ 27,864 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps core, plugin host and SDK directories, and sets feature ownership, dependency direction, data migration, plugin API compatibility, i18n and concurrency rules.<br>
<sub><b>For</b>: Contributors to a Go launcher with native UI and Python/Node.js plugins</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: No reverse dependencies from shared runtime to features, no migration writes outside the migration folder, no print-style logging, no breaking published plugin signatures.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Wox-launcher/Wox/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/eslint/eslint"><img src="assets/previews/20011061773.png" width="220" alt="eslint/eslint preview"></a></td>
<td valign="top"><a name="t-20011061773"></a><a href="https://github.com/eslint/eslint"><b>eslint/eslint</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 8.0 KB · ⭐ 27,814 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps ESLint&#x27;s strict layering from CLI to rules, limiting which layer may touch files, console or async code, plus rule, test and coverage requirements.<br>
<sub><b>For</b>: Contributors and AI agents working on the ESLint JavaScript codebase</sub><br>
<sub><b>Red lines</b>: No file I/O, console or async in Linter and rules; never delete tests or hand-edit generated files; AI-authored GitHub content must be disclosed.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/eslint/eslint/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/DuarteSantos8/openGym"><img src="assets/previews/2001305213943.png" width="220" alt="DuarteSantos8/openGym preview"></a></td>
<td valign="top"><a name="t-2001305213943"></a><a href="https://github.com/DuarteSantos8/openGym"><b>DuarteSantos8/openGym</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 12.3 KB · ⭐ 27,578 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps frontend, API, sync, MCP and catalogue modules, lists hand-duplicated files that must change together, and requires unit tests for training-logic changes.<br>
<sub><b>For</b>: Contributors to a self-hosted React, Node and Capacitor fitness tracker.</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No hand edits to generated exercise files, committed data folder, changes to licensed media, larger media uploads or AI use of media; new dependencies discouraged.</sub><br>
<sub><b>Verify with</b>: <code>cd frontend &amp;&amp; npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/DuarteSantos8/openGym/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/walkinglabs/learn-harness-engineering"><img src="assets/previews/2001195243030.png" width="220" alt="walkinglabs/learn-harness-engineering preview"></a></td>
<td valign="top"><a name="t-2001195243030"></a><a href="https://github.com/walkinglabs/learn-harness-engineering"><b>walkinglabs/learn-harness-engineering</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 3.2 KB · ⭐ 27,508 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a VitePress course site and staged Electron projects, separating main, preload, renderer and services layers, with IPC channel constants defined in one shared file.<br>
<sub><b>For</b>: Contributors to a multilingual VitePress course with TypeScript Electron example projects</sub><br>
<sub><b>Verify with</b>: <code>npm run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/walkinglabs/learn-harness-engineering/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/VoltAgent/awesome-claude-code-subagents"><img src="assets/previews/2001029036679.png" width="220" alt="VoltAgent/awesome-claude-code-subagents preview"></a></td>
<td valign="top"><a name="t-2001029036679"></a><a href="https://github.com/VoltAgent/awesome-claude-code-subagents"><b>VoltAgent/awesome-claude-code-subagents</b></a><br>
<sub>📄 CLAUDE.md · Shell · 2.4 KB · ⭐ 27,494 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps ten subagent category folders, defines the agent file frontmatter and tool permissions by role, and lists files to update when adding an agent.<br>
<sub><b>For</b>: Contributors adding Claude Code subagent definitions to a Markdown collection.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/VoltAgent/awesome-claude-code-subagents/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/deepset-ai/haystack"><img src="assets/previews/200221654678.png" width="220" alt="deepset-ai/haystack preview"></a></td>
<td valign="top"><a name="t-200221654678"></a><a href="https://github.com/deepset-ai/haystack"><b>deepset-ai/haystack</b></a><br>
<sub>📄 AGENTS.md · Python · 8.8 KB · ⭐ 27,323 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets Haystack&#x27;s component API, serialization, typing and import rules, plus Hatch-based tests, type checks, release notes and pull request limits.<br>
<sub><b>For</b>: Contributors to Haystack&#x27;s Python framework, especially those writing components or pipelines.</sub><br>
<sub><b>Red lines</b>: No direct python or pip; never widen deserialization allowlists in library code; no unrelated refactors; community contributors keep only one open pull request.</sub><br>
<sub><b>Verify with</b>: <code>hatch run test:unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/deepset-ai/haystack/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/langbot-app/LangBot"><img src="assets/previews/200575321313.png" width="220" alt="langbot-app/LangBot preview"></a></td>
<td valign="top"><a name="t-200575321313"></a><a href="https://github.com/langbot-app/LangBot"><b>langbot-app/LangBot</b></a><br>
<sub>📄 AGENTS.md · Python · 20.4 KB · ⭐ 26,864 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the LangBot monorepo and sets backend layer directions, storage boundaries, a unified operation API, adapter event standards and pre-merge cross-component acceptance checks.<br>
<sub><b>For</b>: Contributors and coding agents working on a Python bot platform with plugins and WebUI.</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No edits to legacy platform sources or archived repos, no upward layer imports, no database access from HTTP controllers, no silent no-ops, no side channels bypassing grants.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest tests/unit_tests -q</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/langbot-app/LangBot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pascalorg/editor"><img src="assets/previews/2001077819522.png" width="220" alt="pascalorg/editor preview"></a></td>
<td valign="top"><a name="t-2001077819522"></a><a href="https://github.com/pascalorg/editor"><b>pascalorg/editor</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.9 KB · ⭐ 26,833 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps package ownership for a 3D editor monorepo, keeping core free of runtime Three.js, the viewer editor-agnostic, and old scenes loadable.<br>
<sub><b>For</b>: TypeScript and Bun monorepo contributors building a Three.js-based 3D editor</sub><br>
<sub><b>Red lines</b>: No compatibility shims, dead code or speculative abstractions; no private-repo plan paths; ask before secrets, spending, sign-ins or destructive actions; keep branch protection.</sub><br>
<sub><b>Verify with</b>: <code>bun run ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pascalorg/editor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/flink"><img src="assets/previews/20020587599.png" width="220" alt="apache/flink preview"></a></td>
<td valign="top"><a name="t-20020587599"></a><a href="https://github.com/apache/flink"><b>apache/flink</b></a><br>
<sub>📄 AGENTS.md · Java · 32.4 KB · ⭐ 26,542 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Flink modules and planner, runtime and API boundaries, with step-by-step change patterns and required tests for SQL functions, configuration options, connectors and serializers.<br>
<sub><b>For</b>: Contributors and coding agents changing Apache Flink&#x27;s Java codebase, especially Table/SQL.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No Java 17 syntax outside its test module, no new ArchUnit violations, no per-record logging, no new Calcite-operator path for SQL functions.</sub><br>
<sub><b>Verify with</b>: <code>./mvnw spotless:check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/flink/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/bendlang/bend"><img src="assets/previews/200684776900.png" width="220" alt="bendlang/bend preview"></a></td>
<td valign="top"><a name="t-200684776900"></a><a href="https://github.com/bendlang/bend"><b>bendlang/bend</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 3.2 KB · ⭐ 26,473 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Bend compiler&#x27;s files, tests, benchmarks and gate scripts, forbids editing the human-written language core, and sets file token caps.<br>
<sub><b>For</b>: Contributors to the Bend language compiler, written in TypeScript with Lean proofs.</sub><br>
<sub><b>Red lines</b>: Do not edit the language core file bend2/bend.ts. Only Taelin may change the file allow list and token caps.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/bendlang/bend/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/XiaoYouChR/Ghost-Downloader-3"><img src="assets/previews/200679086250.png" width="220" alt="XiaoYouChR/Ghost-Downloader-3 preview"></a></td>
<td valign="top"><a name="t-200679086250"></a><a href="https://github.com/XiaoYouChR/Ghost-Downloader-3"><b>XiaoYouChR/Ghost-Downloader-3</b></a><br>
<sub>📄 CLAUDE.md · Python · 5.9 KB · ⭐ 26,273 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets signal-based Service boundaries, camelCase naming with a fixed verb vocabulary, a four-phase Qt widget initialisation pattern and anti-patterns to fix.<br>
<sub><b>For</b>: Python Qt desktop developers wanting strict naming and design conventions</sub><br>
<sub><b>Red lines</b>: No Service references to Views, manager- or controller-style actor names, mutable module globals, dicts for structured data, backward-compatibility aliases or speculative defensive code.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/XiaoYouChR/Ghost-Downloader-3/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/experientiallabs/experiential"><img src="assets/previews/2001279659344.png" width="220" alt="experientiallabs/experiential preview"></a></td>
<td valign="top"><a name="t-2001279659344"></a><a href="https://github.com/experientiallabs/experiential"><b>experientiallabs/experiential</b></a><br>
<sub>📄 AGENTS.md · Python · 53.9 KB · ⭐ 25,816 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the exp/ package layers and import direction, freezes build stage contracts and CLI command sets, and requires Ruff, ty and pytest gates.<br>
<sub><b>For</b>: Python 3.13 projects with layered gateway and CLI code using uv</sub><br>
<sub><b>Red lines</b>: No new top-level directories, README edits without approval, print calls, frozen stage contract changes without approval, hand-edited generated code, or files over 999 lines.</sub><br>
<sub><b>Verify with</b>: <code>uv run ruff check .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/experientiallabs/experiential/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/NativeScript/NativeScript"><img src="assets/previews/20031492490.png" width="220" alt="NativeScript/NativeScript preview"></a></td>
<td valign="top"><a name="t-20031492490"></a><a href="https://github.com/NativeScript/NativeScript"><b>NativeScript/NativeScript</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.5 KB · ⭐ 25,725 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Nx workspace packages and test apps, and requires parity between iOS and Android core files, with declaration files updated on public API changes.<br>
<sub><b>For</b>: Contributors to NativeScript core, a TypeScript Nx monorepo targeting iOS and Android.</sub><br>
<sub><b>Runs on</b>: iOS, Android</sub><br>
<sub><b>Red lines</b>: Keep platform implementations in step, add JSDoc only to public API, use conventional commit titles, and close swept issues only with maintainer approval.</sub><br>
<sub><b>Verify with</b>: <code>npx nx run core:test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/NativeScript/NativeScript/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/docmirror/dev-sidecar"><img src="assets/previews/200299584778.png" width="220" alt="docmirror/dev-sidecar preview"></a></td>
<td valign="top"><a name="t-200299584778"></a><a href="https://github.com/docmirror/dev-sidecar"><b>docmirror/dev-sidecar</b></a><br>
<sub>📄 AGENTS.md · Vue · 11.2 KB · ⭐ 25,610 · 🕒 Rules as of 2026-12-26 · ⚖️ MPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps a pnpm monorepo&#x27;s core, MITM proxy and Electron GUI packages, with submodule push order, human-signed commits, test upkeep and upstream-managed default config rules.<br>
<sub><b>For</b>: Contributors to an Electron and Node.js developer proxy tool in a pnpm workspace</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Use pnpm, not npm, for installs. Never stage secrets or build artifacts. AI commits only with explicit user authorization. Don&#x27;t edit synced default config rules locally.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/docmirror/dev-sidecar/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/homebridge/homebridge"><img src="assets/previews/20027388642.png" width="220" alt="homebridge/homebridge preview"></a></td>
<td valign="top"><a name="t-20027388642"></a><a href="https://github.com/homebridge/homebridge"><b>homebridge/homebridge</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 11.3 KB · ⭐ 25,594 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps process layout and plugin API, and forbids core files from loading Matter packages at runtime, alongside lint, typecheck and test gates.<br>
<sub><b>For</b>: Contributors to Homebridge or similar TypeScript ESM plugin hosts using HomeKit and Matter.</sub><br>
<sub><b>Red lines</b>: No runtime Matter imports in core files; no new Matter values in the main entry; no removing public exports without deprecation; don&#x27;t bypass lint.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint &amp;&amp; npm run test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/homebridge/homebridge/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/temporalio/temporal"><img src="assets/previews/200215654064.png" width="220" alt="temporalio/temporal preview"></a></td>
<td valign="top"><a name="t-200215654064"></a><a href="https://github.com/temporalio/temporal"><b>temporalio/temporal</b></a><br>
<sub>📄 AGENTS.md · Go · 2.8 KB · ⭐ 25,256 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Temporal&#x27;s Go service directories and requires owner-based file placement, getter reads, code regeneration, tagged tests and fast linting.<br>
<sub><b>For</b>: Go developers changing or reviewing the Temporal server&#x27;s distributed services.</sub><br>
<sub><b>Red lines</b>: Do not mix methods or tests from unrelated owners in feature files. Use the integration test tag only for integration tests.</sub><br>
<sub><b>Verify with</b>: <code>make lint-code-fast</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/temporalio/temporal/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/MaaAssistantArknights/MaaAssistantArknights"><img src="assets/previews/200384520418.png" width="220" alt="MaaAssistantArknights/MaaAssistantArknights preview"></a></td>
<td valign="top"><a name="t-200384520418"></a><a href="https://github.com/MaaAssistantArknights/MaaAssistantArknights"><b>MaaAssistantArknights/MaaAssistantArknights</b></a><br>
<sub>📄 AGENTS.md · C++ · 14.4 KB · ⭐ 25,249 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets MaaCore C++ conventions, WPF view-model, configuration and XAML binding rules, localization key sorting, five-language doc syncing, and packaging workflow constraints.<br>
<sub><b>For</b>: Contributors to MAA&#x27;s C++ core, C# WPF GUI, localizations and docs.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No bare dotnet build into the Debug output folder, no hand-added CHANGELOG entries, no u8 string prefix, no extra XAML Styler config, no Release-only testing.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/MaaAssistantArknights/MaaAssistantArknights/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/skywalking"><img src="assets/previews/20045721011.png" width="220" alt="apache/skywalking preview"></a></td>
<td valign="top"><a name="t-20045721011"></a><a href="https://github.com/apache/skywalking"><b>apache/skywalking</b></a><br>
<sub>📄 CLAUDE.md · Java · 26.8 KB · ⭐ 25,049 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps SkyWalking&#x27;s OAP server modules and provider system, and sets module dependency declarations, JDK 11 compatibility, checkstyle rules, and frozen design-proposal docs.<br>
<sub><b>For</b>: Java contributors to SkyWalking&#x27;s observability backend, especially its modular OAP server</sub><br>
<sub><b>Red lines</b>: No post-JDK 11 features, star imports, author tags or Chinese in source; no editing released SWIPs; test changes or deletions need human approval.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/skywalking/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/go-delve/delve"><img src="assets/previews/20019994257.png" width="220" alt="go-delve/delve preview"></a></td>
<td valign="top"><a name="t-20019994257"></a><a href="https://github.com/go-delve/delve"><b>go-delve/delve</b></a><br>
<sub>📄 CLAUDE.md · Go · 12.5 KB · ⭐ 24,995 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Delve&#x27;s service, process and backend layers, keeps platform code in OS/arch files, and requires test-first development with subsystem-prefixed commits.<br>
<sub><b>For</b>: Contributors to Go debugger internals, including ptrace, DWARF and eBPF backends</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No code without a failing test first; no skipping or disabling tests; no platform-specific code in generic files; don&#x27;t modify process state directly.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/go-delve/delve/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/super-productivity/super-productivity"><img src="assets/previews/20078243781.png" width="220" alt="super-productivity/super-productivity preview"></a></td>
<td valign="top"><a name="t-20078243781"></a><a href="https://github.com/super-productivity/super-productivity"><b>super-productivity/super-productivity</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 15.2 KB · ⭐ 24,906 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets sync-correctness rules for NgRx effects, reducers and vector clocks, plus product principles, per-file lint checks and E2E reproduction requirements for sync fixes.<br>
<sub><b>For</b>: Angular, Electron and Capacitor teams building offline-first apps with operation-log sync</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No telemetry, new root dependencies, `any`, new NgModules, NgRx state mutation, logging user content, or unrequested edits to agent instruction files.</sub><br>
<sub><b>Verify with</b>: <code>npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/super-productivity/super-productivity/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/CymChad/BaseRecyclerViewAdapterHelper"><img src="assets/previews/20055886798.png" width="220" alt="CymChad/BaseRecyclerViewAdapterHelper preview"></a></td>
<td valign="top"><a name="t-20055886798"></a><a href="https://github.com/CymChad/BaseRecyclerViewAdapterHelper"><b>CymChad/BaseRecyclerViewAdapterHelper</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Kotlin · 10.8 KB · ⭐ 24,539 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the library and demo app modules, adapter base class design, diff and plain data modes, sealed overrides, and Gradle compile checks.<br>
<sub><b>For</b>: Android Kotlin developers maintaining a RecyclerView adapter library and its demo app</sub><br>
<sub><b>Runs on</b>: Android</sub><br>
<sub><b>Red lines</b>: Don&#x27;t override final adapter methods, add UI or demo dependencies to the library, or commit local properties, signing keys, publishing credentials or generated output.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew :library:compileDebugKotlin</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/CymChad/BaseRecyclerViewAdapterHelper/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/CymChad/BaseRecyclerViewAdapterHelper/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/onevcat/Kingfisher"><img src="assets/previews/20033486016.png" width="220" alt="onevcat/Kingfisher preview"></a></td>
<td valign="top"><a name="t-20033486016"></a><a href="https://github.com/onevcat/Kingfisher"><b>onevcat/Kingfisher</b></a><br>
<sub>📄 AGENTS.md · Swift · 3.9 KB · ⭐ 24,432 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Kingfisher&#x27;s source modules and core image loading flow, and sets Fastlane commands for building, testing and linting across Apple platforms.<br>
<sub><b>For</b>: Swift contributors to an image loading and caching library for Apple platforms</sub><br>
<sub><b>Runs on</b>: macOS, iOS</sub><br>
<sub><b>Verify with</b>: <code>bundle exec fastlane tests</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/onevcat/Kingfisher/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/krayin/laravel-crm"><img src="assets/previews/200374132359.png" width="220" alt="krayin/laravel-crm preview"></a></td>
<td valign="top"><a name="t-200374132359"></a><a href="https://github.com/krayin/laravel-crm"><b>krayin/laravel-crm</b></a><br>
<sub>📄 AGENTS.md · PHP · 3.1 KB · ⭐ 24,417 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires extending Krayin CRM through packages under packages/Webkul/, with repository contracts, migration-only schema changes, CHANGELOG updates and Pest plus Pint checks.<br>
<sub><b>For</b>: Laravel 12 / PHP 8.3 developers building or extending Krayin CRM modules.</sub><br>
<sub><b>Red lines</b>: No core file edits unless explicitly required, no direct database edits, no invented PR numbers, no version bumps outside releases; keep backward compatibility.</sub><br>
<sub><b>Verify with</b>: <code>php artisan test --compact</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/krayin/laravel-crm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/PrefectHQ/prefect"><img src="assets/previews/200139199684.png" width="220" alt="PrefectHQ/prefect preview"></a></td>
<td valign="top"><a name="t-200139199684"></a><a href="https://github.com/PrefectHQ/prefect"><b>PrefectHQ/prefect</b></a><br>
<sub>📄 AGENTS.md · Python · 9.5 KB · ⭐ 24,376 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Prefect&#x27;s SDK, server, integrations and UI directories, requiring server-governed flow state transitions, uv-only dependency management, and mirrored tests.<br>
<sub><b>For</b>: Contributors to Prefect&#x27;s Python orchestration SDK, server, CLI, integrations or React UI</sub><br>
<sub><b>Red lines</b>: No pip, direct main commits, hook skipping, commit amending, bypassing the server for flow states, unapproved public API changes, or manual lockfile edits.</sub><br>
<sub><b>Verify with</b>: <code>uv run ruff check --fix .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/PrefectHQ/prefect/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/coleam00/Archon"><img src="assets/previews/200929121414.png" width="220" alt="coleam00/Archon preview"></a></td>
<td valign="top"><a name="t-200929121414"></a><a href="https://github.com/coleam00/Archon"><b>coleam00/Archon</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 19.6 KB · ⭐ 24,194 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets package boundaries between engine, providers, adapters and bundled workflows, plus additive-only database schema changes and scoped capabilities for workflow AI nodes.<br>
<sub><b>For</b>: TypeScript and Bun monorepo contributors building agent workflow engines.</sub><br>
<sub><b>Red lines</b>: No direct feature commits to main or dev, no force pushes to main, no column renames or drops, no CHANGELOG edits, no AI attribution, no logging secrets.</sub><br>
<sub><b>Verify with</b>: <code>bun run check:changed</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/coleam00/Archon/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/meta/lexical"><img src="assets/previews/200318341089.png" width="220" alt="meta/lexical preview"></a></td>
<td valign="top"><a name="t-200318341089"></a><a href="https://github.com/meta/lexical"><b>meta/lexical</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 9.7 KB · ⭐ 24,118 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires opt-in new behavior, preserved public APIs and saved JSON formats, regression tests run before fixes, and places features in package-owned extensions.<br>
<sub><b>For</b>: Contributors to a TypeScript and Flow editor library with React bindings.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No renaming or removing public exports in place, no new legacy React plugins, never commit the error codes JSON, no private links in PRs.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run ci-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/meta/lexical/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/JanDeDobbeleer/oh-my-posh"><img src="assets/previews/200175405157.png" width="220" alt="JanDeDobbeleer/oh-my-posh preview"></a></td>
<td valign="top"><a name="t-200175405157"></a><a href="https://github.com/JanDeDobbeleer/oh-my-posh"><b>JanDeDobbeleer/oh-my-posh</b></a><br>
<sub>📄 AGENTS.md · Go · 4.3 KB · ⭐ 23,910 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires OS, shell and file calls to go through a mockable Environment interface, maps Go source directories, and sets test, lint and commit rules.<br>
<sub><b>For</b>: Go contributors to a cross-shell prompt engine where rendering speed matters</sub><br>
<sub><b>Red lines</b>: No unapproved dependencies, new else branches, uncached per-render I/O, rewriting main, auto-fixing struct field alignment, or committing or pushing unasked.</sub><br>
<sub><b>Verify with</b>: <code>go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/JanDeDobbeleer/oh-my-posh/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Skyvern-AI/skyvern"><img src="assets/previews/200764723738.png" width="220" alt="Skyvern-AI/skyvern preview"></a></td>
<td valign="top"><a name="t-200764723738"></a><a href="https://github.com/Skyvern-AI/skyvern"><b>Skyvern-AI/skyvern</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 6.6 KB · ⭐ 23,750 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the Python browser-automation packages and React frontend, and sets ruff, mypy, pytest and pre-commit checks plus branch, commit and PR conventions.<br>
<sub><b>For</b>: Python and React contributors working on LLM-driven browser automation with Playwright</sub><br>
<sub><b>Red lines</b>: No committing secrets or credentials, no sensitive data in error messages, and pull requests need at least one approval before merging.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Skyvern-AI/skyvern/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/Skyvern-AI/skyvern/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/kriasoft/react-starter-kit"><img src="assets/previews/20018840003.png" width="220" alt="kriasoft/react-starter-kit preview"></a></td>
<td valign="top"><a name="t-20018840003"></a><a href="https://github.com/kriasoft/react-starter-kit"><b>kriasoft/react-starter-kit</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 8.6 KB · ⭐ 23,750 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Bun monorepo&#x27;s Cloudflare worker routing, app and package import boundaries, verification commands, worktree isolation rules and ADR upkeep.<br>
<sub><b>For</b>: TypeScript monorepo teams using React, Hono, tRPC and Cloudflare Workers</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No unrequested migrations, deployments or Terraform plan/apply; don&#x27;t stop other checkouts&#x27; processes, copy their env files, or bypass package exports.</sub><br>
<sub><b>Verify with</b>: <code>bun lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/kriasoft/react-starter-kit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/saleor/saleor"><img src="assets/previews/2008162715.png" width="220" alt="saleor/saleor preview"></a></td>
<td valign="top"><a name="t-2008162715"></a><a href="https://github.com/saleor/saleor"><b>saleor/saleor</b></a><br>
<sub>📄 AGENTS.md · Python · 30.2 KB · ⭐ 23,678 · 🕒 Rules as of 2026-12-28 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Requires horizontally safe Django code: atomic database operations, post-commit task scheduling, no signals, no domain imports from GraphQL, and exact test assertions.<br>
<sub><b>For</b>: Python Django GraphQL teams running multi-tenant services across many pods and Celery workers</sub><br>
<sub><b>Red lines</b>: No Django signals, local state as truth, direct SITE_ID reads, blocking sleeps or unbounded retries, bare broad exception catches, or host-run commands in worktrees.</sub><br>
<sub><b>Verify with</b>: <code>pytest --reuse-db</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/saleor/saleor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/czlonkowski/n8n-mcp"><img src="assets/previews/200997890921.png" width="220" alt="czlonkowski/n8n-mcp preview"></a></td>
<td valign="top"><a name="t-200997890921"></a><a href="https://github.com/czlonkowski/n8n-mcp"><b>czlonkowski/n8n-mcp</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 12.6 KB · ⭐ 23,451 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the src subsystems of an n8n MCP server, requires repository and service layers, and sets typecheck, feature-branch and commit attribution rules.<br>
<sub><b>For</b>: TypeScript developers working on an MCP server for n8n workflow tooling</sub><br>
<sub><b>Red lines</b>: No direct commits to main, no secrets in the public file, no attribution inside source or docs, no dramatic wording; sub-agents cannot commit, push or spawn others.</sub><br>
<sub><b>Verify with</b>: <code>npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/czlonkowski/n8n-mcp/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/czlonkowski/n8n-mcp/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Usagi-org/ai-goofish-monitor"><img src="assets/previews/2001020672081.png" width="220" alt="Usagi-org/ai-goofish-monitor preview"></a></td>
<td valign="top"><a name="t-2001020672081"></a><a href="https://github.com/Usagi-org/ai-goofish-monitor"><b>Usagi-org/ai-goofish-monitor</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 6.0 KB · ⭐ 22,860 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a FastAPI backend layered API, services, domain, infrastructure, plus Vue frontend, Playwright scraper, pytest commands and Conventional-style commit rules.<br>
<sub><b>For</b>: Python FastAPI and Vue 3 developers working on a Playwright scraping monitor</sub><br>
<sub><b>Red lines</b>: Do not commit real credentials or cookie files; avoid cross-layer coupling; change the default web login password in production.</sub><br>
<sub><b>Verify with</b>: <code>pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Usagi-org/ai-goofish-monitor/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/Usagi-org/ai-goofish-monitor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/forem/forem"><img src="assets/previews/20073648678.png" width="220" alt="forem/forem preview"></a></td>
<td valign="top"><a name="t-20073648678"></a><a href="https://github.com/forem/forem"><b>forem/forem</b></a><br>
<sub>📄 AGENTS.md · Ruby · 14.5 KB · ⭐ 22,859 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires safe edge caching with no per-viewer data, concurrent index migrations, updates to all locales, API spec regeneration and a two-layer Rust extension design.<br>
<sub><b>For</b>: Contributors to Forem&#x27;s Rails, Preact and Rust codebase behind Fastly caching.</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: No per-viewer lookups on cached paths, no data scripts just for feature flags, no fallback toggles in the native gem, no reversible drops of vector columns.</sub><br>
<sub><b>Verify with</b>: <code>bundle exec rake forem_native:rust_test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/forem/forem/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tangency-labs/solidcraft"><img src="assets/previews/2001409246014.png" width="220" alt="tangency-labs/solidcraft preview"></a></td>
<td valign="top"><a name="t-2001409246014"></a><a href="https://github.com/tangency-labs/solidcraft"><b>tangency-labs/solidcraft</b></a><br>
<sub>📄 AGENTS.md · Rust · 5.5 KB · ⭐ 22,830 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps geometry crate boundaries, requires exact geometry for model decisions, bans panics and copyleft code, and gates pushes on xtask checks.<br>
<sub><b>For</b>: Contributors and agents working on a Rust parametric CAD with WebAssembly builds.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No GPL-family code, copied product assets, unwrap or unsafe outside tests, generated-file edits, or posting scripts and install commands.</sub><br>
<sub><b>Verify with</b>: <code>cargo xtask ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tangency-labs/solidcraft/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/google/adk-python"><img src="assets/previews/200958830659.png" width="220" alt="google/adk-python preview"></a></td>
<td valign="top"><a name="t-200958830659"></a><a href="https://github.com/google/adk-python"><b>google/adk-python</b></a><br>
<sub>📄 AGENTS.md · Python · 1.4 KB · ⭐ 22,807 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps ADK&#x27;s core components, including Agent, Runner, Tool, Session and Workflow, and points to skill files for architecture and setup details.<br>
<sub><b>For</b>: Python developers contributing to Google&#x27;s Agent Development Kit</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/google/adk-python/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ai-openshell/openshell"><img src="assets/previews/2001166129534.png" width="220" alt="ai-openshell/openshell preview"></a></td>
<td valign="top"><a name="t-2001166129534"></a><a href="https://github.com/ai-openshell/openshell"><b>ai-openshell/openshell</b></a><br>
<sub>📄 AGENTS.md · Rust · 20.9 KB · ⭐ 22,733 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Rust crate responsibilities and sets rules for OCSF security logging, TCP socket setup, cryptography routing, pull request gating and signed Conventional Commits.<br>
<sub><b>For</b>: Contributors and agents working on a Rust sandbox runtime for AI agents</sub><br>
<sub><b>Red lines</b>: No secrets in commits or logs, no AI attribution, no unconfirmed destructive operations, no direct crypto in application crates, no unrelated changes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ai-openshell/openshell/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tiann/KernelSU"><img src="assets/previews/200576303915.png" width="220" alt="tiann/KernelSU preview"></a></td>
<td valign="top"><a name="t-200576303915"></a><a href="https://github.com/tiann/KernelSU"><b>tiann/KernelSU</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 6.6 KB · ⭐ 22,541 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps KernelSU&#x27;s kernel, Rust daemon and Manager app boundaries, requiring IOCTL changes to be mirrored across them, plus Rust checks and commit format.<br>
<sub><b>For</b>: Android root developers working across C kernel, Rust daemons and Kotlin app.</sub><br>
<sub><b>Runs on</b>: Linux, Android</sub><br>
<sub><b>Red lines</b>: Do not skip failing checks or the Android-targeted cargo steps; do not build the Manager without the ksud library; only one metamodule may be active.</sub><br>
<sub><b>Verify with</b>: <code>cargo ndk -t arm64-v8a clippy</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tiann/KernelSU/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/appium/appium"><img src="assets/previews/2007530570.png" width="220" alt="appium/appium preview"></a></td>
<td valign="top"><a name="t-2007530570"></a><a href="https://github.com/appium/appium"><b>appium/appium</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.1 KB · ⭐ 22,380 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires package code to respect component boundaries modelled in LikeC4 files, checked in CI, with violations fixed in code rather than silenced.<br>
<sub><b>For</b>: TypeScript monorepo contributors working under CI-enforced architecture boundaries</sub><br>
<sub><b>Red lines</b>: No new model edges or baseline exceptions just to pass checks; intended dependencies need model updates and a PR explanation.</sub><br>
<sub><b>Verify with</b>: <code>npm run arch:check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/appium/appium/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/redis/go-redis"><img src="assets/previews/2005179099.png" width="220" alt="redis/go-redis preview"></a></td>
<td valign="top"><a name="t-2005179099"></a><a href="https://github.com/redis/go-redis"><b>redis/go-redis</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Go · 11.9 KB · ⭐ 22,306 · 🕒 Rules as of 2026-12-24 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Maps client types, connection pool, protocol and maintenance-notification subsystems, and sets hook contracts, spec-reading, error-wrapping and Conventional Commit rules.<br>
<sub><b>For</b>: Contributors to the go-redis multi-module Go client library</sub><br>
<sub><b>Red lines</b>: Hooks must not panic, close the client or mutate connection state; no AI-attribution lines in commits or PRs; no direct logging.</sub><br>
<sub><b>Verify with</b>: <code>make fmt</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/redis/go-redis/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/redis/go-redis/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vulhub/vulhub"><img src="assets/previews/20087699760.png" width="220" alt="vulhub/vulhub preview"></a></td>
<td valign="top"><a name="t-20087699760"></a><a href="https://github.com/vulhub/vulhub"><b>vulhub/vulhub</b></a><br>
<sub>📄 AGENTS.md · Dockerfile · 1.2 KB · ⭐ 21,653 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the layout of base images and vulnerability environments, and sets directory casing, Compose filename, Docker command form and line-ending conventions.<br>
<sub><b>For</b>: Contributors adding Docker-based vulnerable environments for security education.</sub><br>
<sub><b>Red lines</b>: Disallows the .yaml Compose extension and the hyphenated legacy Compose command; text files must use LF line endings.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vulhub/vulhub/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ColorlibHQ/gentelella"><img src="assets/previews/20035658863.png" width="220" alt="ColorlibHQ/gentelella preview"></a></td>
<td valign="top"><a name="t-20035658863"></a><a href="https://github.com/ColorlibHQ/gentelella"><b>ColorlibHQ/gentelella</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · HTML · 24.3 KB · ⭐ 21,604 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Vite-built vanilla JS admin template: single entry script, build-time shell injection, auto-discovered pages, lazy-loaded modules, and navigation and theming conventions.<br>
<sub><b>For</b>: Developers extending a vanilla JavaScript, SCSS and Vite admin dashboard template</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No jQuery, Bootstrap or SPA frameworks; no manual Vite entry lists, hard-coded root paths, full ECharts imports, color literals in components, or edits to generated directories.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ColorlibHQ/gentelella/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/ColorlibHQ/gentelella/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vitessio/vitess"><img src="assets/previews/20011008207.png" width="220" alt="vitessio/vitess preview"></a></td>
<td valign="top"><a name="t-20011008207"></a><a href="https://github.com/vitessio/vitess"><b>vitessio/vitess</b></a><br>
<sub>📄 CLAUDE.md · Go · 3.3 KB · ⭐ 21,461 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires cross-version compatibility with phased deprecations, lower_case_table_names=0 assumptions, vterrors for user-facing errors, and testify-based tests that fail without their fix.<br>
<sub><b>For</b>: Go contributors to Vitess, a clustered MySQL system with rolling upgrade guarantees</sub><br>
<sub><b>Red lines</b>: Never deprecate and remove or change a default in one release, barring stated exemptions; avoid manual sleeps in tests and duplicating precise unit test coverage.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vitessio/vitess/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/triton-lang/triton"><img src="assets/previews/20023496542.png" width="220" alt="triton-lang/triton preview"></a></td>
<td valign="top"><a name="t-20023496542"></a><a href="https://github.com/triton-lang/triton"><b>triton-lang/triton</b></a><br>
<sub>📄 AGENTS.md · MLIR · 3.9 KB · ⭐ 20,814 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Triton compiler rules on block-uniform programming, descriptor memory footprints, single-operation lowerings, side-effect-free C++ asserts, and pytest and lit testing.<br>
<sub><b>For</b>: Triton and Gluon compiler contributors working on MLIR passes and GPU lowerings</sub><br>
<sub><b>Red lines</b>: No hidden lane- or warp-varying scalars, no side effects in C++ asserts, no cross-operation inspection in lowerings; avoid unrequested new test files.</sub><br>
<sub><b>Verify with</b>: <code>pytest file.py::test_name</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/triton-lang/triton/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/firecrawl/pdf-inspector"><img src="assets/previews/2001151702019.png" width="220" alt="firecrawl/pdf-inspector preview"></a></td>
<td valign="top"><a name="t-2001151702019"></a><a href="https://github.com/firecrawl/pdf-inspector"><b>firecrawl/pdf-inspector</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Rust · 9.8 KB · ⭐ 20,475 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Rust extractor, table and Markdown modules, and requires formatting, zero-warning Clippy, tests and a snapshot regression run before committing.<br>
<sub><b>For</b>: Rust contributors working on PDF text extraction and Markdown conversion</sub><br>
<sub><b>Red lines</b>: No committing until format, lint and tests pass; zero Clippy warnings; output avoids cosmetic padding.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/firecrawl/pdf-inspector/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/firecrawl/pdf-inspector/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/a2ui-project/a2ui"><img src="assets/previews/2001063641074.png" width="220" alt="a2ui-project/a2ui preview"></a></td>
<td valign="top"><a name="t-2001063641074"></a><a href="https://github.com/a2ui-project/a2ui"><b>a2ui-project/a2ui</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 15.2 KB · ⭐ 20,341 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the multi-language monorepo, sets protocol version authority and labelling, and requires public facade exports, uniform Yarn workspace scripts and catalog-agnostic inference formats.<br>
<sub><b>For</b>: Contributors to a multi-language UI protocol monorepo: TypeScript, Python, Dart, Swift.</sub><br>
<sub><b>Runs on</b>: Web, iOS</sub><br>
<sub><b>Red lines</b>: No deep or wildcard imports, no changelog edits in feature PRs, no guessed run commands, no catalog-specific logic in format generators; blueprints ignored unless requested.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/a2ui-project/a2ui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/storytold/filmcraft"><img src="assets/previews/2001398091865.png" width="220" alt="storytold/filmcraft preview"></a></td>
<td valign="top"><a name="t-2001398091865"></a><a href="https://github.com/storytold/filmcraft"><b>storytold/filmcraft</b></a><br>
<sub>📄 AGENTS.md · Rust · 14.5 KB · ⭐ 20,286 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps a layered Rust video editor&#x27;s crates, confines unsafe code to the platform crate, sends codecs to shared libraries, and sets per-crate lint and test checks.<br>
<sub><b>For</b>: Rust desktop media app teams using agents with strict layering and clean-room rules</sub><br>
<sub><b>Runs on</b>: macOS, Windows, Web</sub><br>
<sub><b>Red lines</b>: No force pushes, merges or releases without operator approval; no reading copyleft source; no weakening or skipping tests; no secrets; no bypassing commit hooks.</sub><br>
<sub><b>Verify with</b>: <code>cargo xtask ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/storytold/filmcraft/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/go-playground/validator"><img src="assets/previews/20030711774.png" width="220" alt="go-playground/validator preview"></a></td>
<td valign="top"><a name="t-20030711774"></a><a href="https://github.com/go-playground/validator"><b>go-playground/validator</b></a><br>
<sub>📄 CLAUDE.md · Go · 6.0 KB · ⭐ 20,256 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the validator&#x27;s registration, baked-in tag and execution layers, and sets rules for adding tags, preserving v10 API compatibility and protecting hot-path performance.<br>
<sub><b>For</b>: Go contributors extending a reflection-based struct validation library with performance-sensitive paths.</sub><br>
<sub><b>Red lines</b>: Keep v10 API compatibility; do not lower the minimum Go version; avoid new exported types without need and success-path allocations; keep niche validators out of the core.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/go-playground/validator/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ccusage/ccusage"><img src="assets/previews/200992755069.png" width="220" alt="ccusage/ccusage preview"></a></td>
<td valign="top"><a name="t-200992755069"></a><a href="https://github.com/ccusage/ccusage"><b>ccusage/ccusage</b></a><br>
<sub>📄 AGENTS.md · Rust · 1.1 KB · ⭐ 20,037 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Rust adapter, shared-crate and npm package boundaries, requires generated telemetry schemas, PR title checks, and co-author credit for reused work.<br>
<sub><b>For</b>: Contributors to a Rust-first CLI with per-agent adapter crates and npm packaging.</sub><br>
<sub><b>Red lines</b>: Keep adapter logic out of the npm package; do not hand-edit the generated telemetry Worker schema.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ccusage/ccusage/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/docker-mailserver/docker-mailserver"><img src="assets/previews/20033037215.png" width="220" alt="docker-mailserver/docker-mailserver preview"></a></td>
<td valign="top"><a name="t-20033037215"></a><a href="https://github.com/docker-mailserver/docker-mailserver"><b>docker-mailserver/docker-mailserver</b></a><br>
<sub>📄 AGENTS.md · Shell · 5.6 KB · ⭐ 19,817 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the mail server&#x27;s image layout and startup flow, and sets Bash, environment variable, BATS test and commit rules.<br>
<sub><b>For</b>: Contributors to a Dockerised Bash mail server with BATS integration tests</sub><br>
<sub><b>Red lines</b>: No editing built docs output; no bare echo, single-bracket tests or sleep-based waits; tests must not modify the shared test config.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/docker-mailserver/docker-mailserver/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/xtool-org/xtool"><img src="assets/previews/200889784913.png" width="220" alt="xtool-org/xtool preview"></a></td>
<td valign="top"><a name="t-200889784913"></a><a href="https://github.com/xtool-org/xtool"><b>xtool-org/xtool</b></a><br>
<sub>📄 AGENTS.md · Swift · 1.3 KB · ⭐ 19,611 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires swiftlint via make lint, Swift 6 strict concurrency, swift-dependencies injection, subsystem-prefixed commit messages and a stable command-line interface.<br>
<sub><b>For</b>: Contributors to a cross-platform Swift CLI that replaces Xcode tooling</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, iOS</sub><br>
<sub><b>Red lines</b>: No passing dependencies as arguments, no detached tasks, and no removing CLI subcommands or config fields. The Swift package API may break.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/xtool-org/xtool/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/laoma528/awesome-zhuiju-free"><img src="assets/previews/2001260652867.png" width="220" alt="laoma528/awesome-zhuiju-free preview"></a></td>
<td valign="top"><a name="t-2001260652867"></a><a href="https://github.com/laoma528/awesome-zhuiju-free"><b>laoma528/awesome-zhuiju-free</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · JavaScript · 5.4 KB · ⭐ 19,247 · 🕒 Rules as of 2026-12-28 · ⚖️ CC-BY-4.0 (commercial use generally allowed)</sub><br>
Maps a resource list where one JSON file feeds generated README sections, sets data schema constraints, and requires syncing featured entries with the zhuiju.me site.<br>
<sub><b>For</b>: Maintainers of data-driven awesome lists using plain Node.js scripts and a companion site</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No hand edits to generated README blocks; no duplicate entries or bulk reordering; keep uncommitted local changes; never record the Notion token anywhere.</sub><br>
<sub><b>Verify with</b>: <code>node scripts/validate-data.mjs</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/laoma528/awesome-zhuiju-free/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/laoma528/awesome-zhuiju-free/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nukeop/nuclear"><img src="assets/previews/20068968979.png" width="220" alt="nukeop/nuclear preview"></a></td>
<td valign="top"><a name="t-20068968979"></a><a href="https://github.com/nukeop/nuclear"><b>nukeop/nuclear</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 13.6 KB · ⭐ 19,215 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps a Tauri music player monorepo: package roles, Rust backend modules, plugin domain layers, UI component layout, and view-first testing with DOM test wrappers.<br>
<sub><b>For</b>: Tauri, React and Rust pnpm monorepo contributors building views and plugin features</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unrequested commits, code comments, hardcoded UI text, axios, querySelector or fireEvent in tests, or hand edits during release preparation.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint &amp;&amp; pnpm type-check &amp;&amp; pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nukeop/nuclear/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lidge-jun/opencodex"><img src="assets/previews/2001273824907.png" width="220" alt="lidge-jun/opencodex preview"></a></td>
<td valign="top"><a name="t-2001273824907"></a><a href="https://github.com/lidge-jun/opencodex"><b>lidge-jun/opencodex</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 30.3 KB · ⭐ 19,203 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the proxy&#x27;s directories, bars core request files from importing the optional Lab subsystem, and sets test, file-size, security-note and pull request gates.<br>
<sub><b>For</b>: Bun TypeScript contributors and agents working on an LLM provider proxy</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No Lab imports from core request files, no unreleased security notes in tracked folders, no agent actions using the user&#x27;s identity, no committed PR screenshots.</sub><br>
<sub><b>Verify with</b>: <code>bun run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lidge-jun/opencodex/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/babalae/better-genshin-impact"><img src="assets/previews/200683560668.png" width="220" alt="babalae/better-genshin-impact preview"></a></td>
<td valign="top"><a name="t-200683560668"></a><a href="https://github.com/babalae/better-genshin-impact"><b>babalae/better-genshin-impact</b></a><br>
<sub>📄 AGENTS.md · C# · 4.7 KB · ⭐ 19,149 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires layered MVVM boundaries in WPF code, explicit XAML binding modes, separate localisation paths for UI and game text, and a compile-only MSBuild check.<br>
<sub><b>For</b>: C# WPF desktop developers building game automation with MVVM on Windows</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No launching the main program to test, no new in-repo Assets directory, no new resx localisation, no arbitrary removal of comments.</sub><br>
<sub><b>Verify with</b>: <code>dotnet msbuild BetterGenshinImpact.sln -restore -p:Configuration=Debug -nologo -tl:off -clp:ErrorsOnly</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/babalae/better-genshin-impact/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/eggjs/egg"><img src="assets/previews/20061421257.png" width="220" alt="eggjs/egg preview"></a></td>
<td valign="top"><a name="t-20061421257"></a><a href="https://github.com/eggjs/egg"><b>eggjs/egg</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 11.8 KB · ⭐ 18,981 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Egg monorepo and sets rules for tegg per-app state isolation, V8 startup snapshot lifecycle and dependencies, and wiki edits only on request.<br>
<sub><b>For</b>: Contributors to Egg&#x27;s TypeScript monorepo, especially tegg, plugin and snapshot work.</sub><br>
<sub><b>Red lines</b>: No new process-global mutable state in tegg, no runtime resources before configDidLoad, no unrequested wiki edits, no committed secrets or local-only URLs.</sub><br>
<sub><b>Verify with</b>: <code>ut run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/eggjs/egg/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gfx-rs/wgpu"><img src="assets/previews/200148686316.png" width="220" alt="gfx-rs/wgpu preview"></a></td>
<td valign="top"><a name="t-200148686316"></a><a href="https://github.com/gfx-rs/wgpu"><b>gfx-rs/wgpu</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Rust · 14.5 KB · ⭐ 18,913 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps wgpu&#x27;s crate layers and trust boundaries, requiring validation at the safe boundary, no undefined behavior from safe APIs, and relevant clippy, format and test checks.<br>
<sub><b>For</b>: Contributors to the wgpu Rust graphics stack handling untrusted shader and API input</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No unasked commits, agent co-authorship, hand edits to generated agent files, or emoji; fully agentic pull requests are disallowed and disclosure is mandatory.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy --all-targets --all-features</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gfx-rs/wgpu/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/gfx-rs/wgpu/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/subquery/subql"><img src="assets/previews/200321530801.png" width="220" alt="subquery/subql preview"></a></td>
<td valign="top"><a name="t-200321530801"></a><a href="https://github.com/subquery/subql"><b>subquery/subql</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 4.7 KB · ⭐ 18,688 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the Yarn monorepo&#x27;s packages and CLI command structure, lists build, test and lint commands, and requires an approved written plan before implementation.<br>
<sub><b>For</b>: Contributors to SubQuery&#x27;s TypeScript indexer and CLI monorepo using Claude Code</sub><br>
<sub><b>Red lines</b>: Do not start implementing until the user approves the plan; avoid over-planning and design a minimal version.</sub><br>
<sub><b>Verify with</b>: <code>yarn lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/subquery/subql/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tusen-ai/naive-ui"><img src="assets/previews/200373855820.png" width="220" alt="tusen-ai/naive-ui preview"></a></td>
<td valign="top"><a name="t-200373855820"></a><a href="https://github.com/tusen-ai/naive-ui"><b>tusen-ai/naive-ui</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.0 KB · ⭐ 18,650 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the component library&#x27;s directories and per-component layout, sets theming and naming conventions, and requires Angular-style commits and focused Vitest tests.<br>
<sub><b>For</b>: Contributors to a Vue 3 and TypeScript component library using pnpm</sub><br>
<sub><b>Red lines</b>: No unrequested public API or behavior changes, no manual formatting fixes, and no AI-tool branding or co-author trailers in pull requests.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tusen-ai/naive-ui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/bluesky-social/social-app"><img src="assets/previews/200501027541.png" width="220" alt="bluesky-social/social-app preview"></a></td>
<td valign="top"><a name="t-200501027541"></a><a href="https://github.com/bluesky-social/social-app"><b>bluesky-social/social-app</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 23.7 KB · ⭐ 18,467 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps where components, screens and features belong under src, and sets rules for ALF styling, Lingui translation, TanStack Query, platform files and dialog closing.<br>
<sub><b>For</b>: React Native and Expo TypeScript teams building for iOS, Android and web</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: Don&#x27;t run translation extract or compile, call underlying test or lint tools directly, edit the generated react-native patch, or import expo-haptics directly.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/bluesky-social/social-app/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Tracer-Cloud/opensre"><img src="assets/previews/2001133141258.png" width="220" alt="Tracer-Cloud/opensre preview"></a></td>
<td valign="top"><a name="t-2001133141258"></a><a href="https://github.com/Tracer-Cloud/opensre"><b>Tracer-Cloud/opensre</b></a><br>
<sub>📄 AGENTS.md · Python · 6.9 KB · ⭐ 18,455 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids agent edits to skill files and the system prompt, bars core and integrations from importing surfaces, and sets module placement, typing, redaction and testing rules.<br>
<sub><b>For</b>: Python agent, CLI and integration codebases needing strict module boundaries.</sub><br>
<sub><b>Red lines</b>: No editing SKILL.md files or the system prompt except verbatim user-supplied replacements; no keyword intent routing, no hiding failures, no leaking exception details externally.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Tracer-Cloud/opensre/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pipecat-ai/pipecat"><img src="assets/previews/200736272311.png" width="220" alt="pipecat-ai/pipecat preview"></a></td>
<td valign="top"><a name="t-200736272311"></a><a href="https://github.com/pipecat-ai/pipecat"><b>pipecat-ai/pipecat</b></a><br>
<sub>📄 AGENTS.md · Python · 28.1 KB · ⭐ 18,150 · 🕒 Rules as of 2026-12-25 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Maps Pipecat&#x27;s frame pipeline, workers, bus and services, and sets rules for async tasks, deprecations, public-API-only tests and new service integrations.<br>
<sub><b>For</b>: Python contributors building real-time voice and multimodal agents on the Pipecat framework.</sub><br>
<sub><b>Red lines</b>: No slow work in frame processing, raw asyncio task creation, direct warnings calls for deprecations, tests touching private state, or changing released RTVI wire formats.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pipecat-ai/pipecat/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/leon-ai/leon"><img src="assets/previews/200169975410.png" width="220" alt="leon-ai/leon preview"></a></td>
<td valign="top"><a name="t-200169975410"></a><a href="https://github.com/leon-ai/leon"><b>leon-ai/leon</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 20.4 KB · ⭐ 17,796 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps boundaries between Leon&#x27;s server, tooling, tools, skills and bridge SDKs, and sets branch, testing, dependency cooldown, migration and release rules.<br>
<sub><b>For</b>: Contributors and coding agents extending Leon&#x27;s TypeScript and Python AI assistant.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No npm, unrequested commits or changelog edits, hand-edited generated context files, or SDK, tool and skill tests without the owner&#x27;s explicit request.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/leon-ai/leon/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/MarlinFirmware/Marlin"><img src="assets/previews/2002200856.png" width="220" alt="MarlinFirmware/Marlin preview"></a></td>
<td valign="top"><a name="t-2002200856"></a><a href="https://github.com/MarlinFirmware/Marlin"><b>MarlinFirmware/Marlin</b></a><br>
<sub>📄 AGENTS.md · C++ · 33.5 KB · ⭐ 17,714 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps Marlin&#x27;s HAL, G-code pipeline, core modules and feature directories, with extension steps and embedded constraints for 8-bit and 32-bit targets.<br>
<sub><b>For</b>: C++ firmware developers adding features, G-code commands or boards to Marlin.</sub><br>
<sub><b>Red lines</b>: No hardcoded pins, blocking the main loop, or assuming 32-bit behaviour; keep experimental features out of the main configuration header; change shared HAL code cautiously.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/MarlinFirmware/Marlin/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ParadevAI/Paradev"><img src="assets/previews/2001080370450.png" width="220" alt="ParadevAI/Paradev preview"></a></td>
<td valign="top"><a name="t-2001080370450"></a><a href="https://github.com/ParadevAI/Paradev"><b>ParadevAI/Paradev</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 19.9 KB · ⭐ 17,684 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Turborepo monorepo&#x27;s component folder layout and co-location rules, and sets gates for translations, animations, stories, tests, migrations and generated files.<br>
<sub><b>For</b>: Contributors to a TypeScript Turborepo with Electron, Next.js, Expo and tRPC</sub><br>
<sub><b>Runs on</b>: Web, iOS</sub><br>
<sub><b>Red lines</b>: No hand-editing migrations without confirmation or generated manifests, no applying migrations to shared or production databases, no raised test timeouts, no committed plans.</sub><br>
<sub><b>Verify with</b>: <code>bun run check:i18n</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ParadevAI/Paradev/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/brpc"><img src="assets/previews/200102343794.png" width="220" alt="apache/brpc preview"></a></td>
<td valign="top"><a name="t-200102343794"></a><a href="https://github.com/apache/brpc"><b>apache/brpc</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · C++ · 8.2 KB · ⭐ 17,662 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps bRPC&#x27;s core libraries, keeps protocol-specific code in policy modules, and requires unit tests and passing CI for changes.<br>
<sub><b>For</b>: C++ contributors to the Apache bRPC RPC framework using Make, CMake or Bazel</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: Keep protocol-specific code out of core files, don&#x27;t hide general changes in protocol files, and don&#x27;t commit build directories, local paths or credentials.</sub><br>
<sub><b>Verify with</b>: <code>cmake -B build -DBUILD_UNIT_TESTS=ON &amp;&amp; cmake --build build -j6 &amp;&amp; cd build &amp;&amp; ctest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/brpc/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/apache/brpc/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/playcanvas/engine"><img src="assets/previews/20019696006.png" width="220" alt="playcanvas/engine preview"></a></td>
<td valign="top"><a name="t-20019696006"></a><a href="https://github.com/playcanvas/engine"><b>playcanvas/engine</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 17.8 KB · ⭐ 17,576 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the core, platform, scene and framework import hierarchy, and requires side-effect-free modules, a deprecation process, WebGL2/WebGPU parity and allocation-free hot paths.<br>
<sub><b>For</b>: JavaScript game engine contributors working on performance-critical WebGL2/WebGPU library code</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No upward layer imports, editing build output, module-scope side effects, removing public APIs without deprecation, direct graphics API calls in high-level code, or suppressing lint warnings.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/playcanvas/engine/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/MODSetter/SurfSense"><img src="assets/previews/200835975784.png" width="220" alt="MODSetter/SurfSense preview"></a></td>
<td valign="top"><a name="t-200835975784"></a><a href="https://github.com/MODSetter/SurfSense"><b>MODSetter/SurfSense</b></a><br>
<sub>📄 AGENTS.md · Python · 9.0 KB · ⭐ 17,570 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the website, desktop and backend trees, requires feature-sliced single-responsibility files, keeps architecture docs in step with behaviour, and sets per-area test commands.<br>
<sub><b>For</b>: Contributors to an Electron, Next.js and Python FastAPI monorepo.</sub><br>
<sub><b>Red lines</b>: No unrequested commits, pushes or PRs; no committed secrets; no new catch-all folders or layer-based splits; legacy fixes stay off the dev branch.</sub><br>
<sub><b>Verify with</b>: <code>cd backend &amp;&amp; uv run pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/MODSetter/SurfSense/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/koel/koel"><img src="assets/previews/20047495360.png" width="220" alt="koel/koel preview"></a></td>
<td valign="top"><a name="t-20047495360"></a><a href="https://github.com/koel/koel"><b>koel/koel</b></a><br>
<sub>📄 AGENTS.md · PHP · 36.8 KB · ⭐ 17,394 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires repository-only model queries, service-layer writes, thin controllers, dependency injection and PHPUnit tests for every change in a Laravel app.<br>
<sub><b>For</b>: Laravel and Vue developers working on Koel or similarly layered PHP apps</sub><br>
<sub><b>Red lines</b>: No new base folders or dependency changes without approval; no removing tests unapproved; no writes from controllers; repositories stay read-only; no deprecated members.</sub><br>
<sub><b>Verify with</b>: <code>php artisan test --compact</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/koel/koel/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ionic-team/capacitor"><img src="assets/previews/200111241370.png" width="220" alt="ionic-team/capacitor preview"></a></td>
<td valign="top"><a name="t-200111241370"></a><a href="https://github.com/ionic-team/capacitor"><b>ionic-team/capacitor</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 21.2 KB · ⭐ 17,347 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Capacitor&#x27;s monorepo, bridge behaviour and built-in plugin touchpoints, with per-path verification commands, Swift 5 concurrency limits and branch targeting.<br>
<sub><b>For</b>: Contributors and agents changing Capacitor&#x27;s TypeScript, Swift, Objective-C or Java code.</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No new dependencies without approval, no Kotlin, no hand-editing generated files, no unrequested Swift async/await or strict concurrency migration.</sub><br>
<sub><b>Verify with</b>: <code>npm test -w core</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ionic-team/capacitor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Arindam200/awesome-ai-apps"><img src="assets/previews/200933701586.png" width="220" alt="Arindam200/awesome-ai-apps preview"></a></td>
<td valign="top"><a name="t-200933701586"></a><a href="https://github.com/Arindam200/awesome-ai-apps"><b>Arindam200/awesome-ai-apps</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 15.1 KB · ⭐ 17,337 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the category folders of a Python AI-app example collection, sets how each project is installed and run, and fixes the repository&#x27;s correct identity.<br>
<sub><b>For</b>: Contributors adding self-contained Python LLM agent or RAG examples to this collection.</sub><br>
<sub><b>Red lines</b>: Never commit secrets or refer to the repository by the other similarly named project; submit only one project per pull request.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Arindam200/awesome-ai-apps/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/Arindam200/awesome-ai-apps/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/getlantern/lantern"><img src="assets/previews/2001380117.png" width="220" alt="getlantern/lantern preview"></a></td>
<td valign="top"><a name="t-2001380117"></a><a href="https://github.com/getlantern/lantern"><b>getlantern/lantern</b></a><br>
<sub>📄 AGENTS.md · Dart · 7.1 KB · ⭐ 17,314 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps Lantern&#x27;s Flutter, Go core and native layers, lists recurring bug classes to check in reviews, and names cross-layer contracts such as FFI bindings and platform channels.<br>
<sub><b>For</b>: Flutter and Go VPN client developers reviewing changes across mobile and desktop</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, iOS, Android</sub><br>
<sub><b>Red lines</b>: No hand-editing generated FFI bindings, no network or config fetches during iOS tunnel start, no blocking Android&#x27;s main thread, no raw upstream errors across the Go boundary.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/getlantern/lantern/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/akitaonrails/ai-memory"><img src="assets/previews/2001246148135.png" width="220" alt="akitaonrails/ai-memory preview"></a></td>
<td valign="top"><a name="t-2001246148135"></a><a href="https://github.com/akitaonrails/ai-memory"><b>akitaonrails/ai-memory</b></a><br>
<sub>📄 AGENTS.md · Rust · 32.0 KB · ⭐ 17,292 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets crate boundaries, single-writer SQLite, sanitizer and scope invariants, adversarial security tests, and fmt, clippy and test gates for a Rust memory server.<br>
<sub><b>For</b>: Contributors and coding agents changing a multi-crate Rust server with multi-user isolation.</sub><br>
<sub><b>Runs on</b>: macOS, Windows</sub><br>
<sub><b>Red lines</b>: No unsafe code, panicking calls in runtime paths, JavaScript toolchain in the core, hand-edited generated plugins, or direct wiki file writes from handlers.</sub><br>
<sub><b>Verify with</b>: <code>cargo fmt --all -- --check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/akitaonrails/ai-memory/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/The-PR-Agent/pr-agent"><img src="assets/previews/200662766482.png" width="220" alt="The-PR-Agent/pr-agent preview"></a></td>
<td valign="top"><a name="t-200662766482"></a><a href="https://github.com/The-PR-Agent/pr-agent"><b>The-PR-Agent/pr-agent</b></a><br>
<sub>📄 AGENTS.md · Python · 15.2 KB · ⭐ 17,252 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps PR-Agent&#x27;s command dispatch, prompt, settings and git provider layers, with rules on capability checks, config synchronisation, linting and tests.<br>
<sub><b>For</b>: Contributors to PR-Agent, a Python AI pull request reviewer spanning several git providers.</sub><br>
<sub><b>Red lines</b>: No committed secrets or global reformatting; maintainer approval to delete or rename config, prompt or workflow files; ask before adding dependencies or changing workflows.</sub><br>
<sub><b>Verify with</b>: <code>PYTHONPATH=. uv run pytest tests/unittest -v</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/The-PR-Agent/pr-agent/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/storytold/lightcraft"><img src="assets/previews/2001398185212.png" width="220" alt="storytold/lightcraft preview"></a></td>
<td valign="top"><a name="t-2001398185212"></a><a href="https://github.com/storytold/lightcraft"><b>storytold/lightcraft</b></a><br>
<sub>📄 AGENTS.md · Rust · 11.1 KB · ⭐ 17,208 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps layered Rust crates, confines unsafe code to three crates, keeps GUI dependencies in top layers, and sets clean-room, testing and pull request rules.<br>
<sub><b>For</b>: Rust workspace teams building native and WASM desktop apps with coding agents</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: No reading GPL-family source or copying other products, no weakening or skipping tests, no committed secrets; irreversible actions like publishing or merging need operator approval.</sub><br>
<sub><b>Verify with</b>: <code>cargo xtask ci --quick</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/storytold/lightcraft/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/argoproj/argo-workflows"><img src="assets/previews/200100982449.png" width="220" alt="argoproj/argo-workflows preview"></a></td>
<td valign="top"><a name="t-200100982449"></a><a href="https://github.com/argoproj/argo-workflows"><b>argoproj/argo-workflows</b></a><br>
<sub>📄 AGENTS.md · Go · 7.0 KB · ⭐ 17,174 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps controller, executor, server and shared-package boundaries, forbids hand-editing generated files, and sets codegen, lint and test gates.<br>
<sub><b>For</b>: Contributors to Argo Workflows, a Go Kubernetes workflow engine with React UI</sub><br>
<sub><b>Red lines</b>: No hand-editing generated code or manifests; executor never writes Workflow objects; use the repo&#x27;s own logger, not logrus; document every environment variable.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/argoproj/argo-workflows/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/GreyDGL/PentestGPT"><img src="assets/previews/200607013954.png" width="220" alt="GreyDGL/PentestGPT preview"></a></td>
<td valign="top"><a name="t-200607013954"></a><a href="https://github.com/GreyDGL/PentestGPT"><b>GreyDGL/PentestGPT</b></a><br>
<sub>📄 CLAUDE.md · Python · 3.4 KB · ⭐ 17,096 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps maintained, legacy and obsolete packages, limits the agent core to two LLM roles, and sets uv-based test, lint, type and build checks.<br>
<sub><b>For</b>: Python contributors to an autonomous penetration-testing agent framework managed with uv.</sub><br>
<sub><b>Red lines</b>: No unrequested root README edits, features in the obsolete wrapper copy, restored benchmark runners, reverting others&#x27; worktree changes, or exposing credentials, flags or sensitive traces.</sub><br>
<sub><b>Verify with</b>: <code>uv run python -m pytest -q</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/GreyDGL/PentestGPT/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cloudflare/cloudflared"><img src="assets/previews/200106867604.png" width="220" alt="cloudflare/cloudflared preview"></a></td>
<td valign="top"><a name="t-200106867604"></a><a href="https://github.com/cloudflare/cloudflared"><b>cloudflare/cloudflared</b></a><br>
<sub>📄 AGENTS.md · Go · 13.1 KB · ⭐ 17,085 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets test and lint gates, shared crypto and TLS package boundaries, post-quantum curve rules, a three-month notice for removing CLI flags, and approval requirements.<br>
<sub><b>For</b>: Go contributors to cloudflared working on tunneling, TLS and CLI behaviour</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No committed secrets, ignored errors, fmt printing or failing code; ask before adding dependencies or changing CI, Makefile, linter config or public APIs.</sub><br>
<sub><b>Verify with</b>: <code>make test lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cloudflare/cloudflared/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/suitenumerique/docs"><img src="assets/previews/200741012134.png" width="220" alt="suitenumerique/docs preview"></a></td>
<td valign="top"><a name="t-200741012134"></a><a href="https://github.com/suitenumerique/docs"><b>suitenumerique/docs</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 18.8 KB · ⭐ 17,052 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Django backend, Next.js frontend and Yjs collaboration server monorepo, with test and lint commands, content-storage boundaries and signed gitmoji commit rules.<br>
<sub><b>For</b>: Contributors to a Django and TypeScript collaborative editor monorepo run with Docker.</sub><br>
<sub><b>Red lines</b>: No committed secrets, backend print statements, hand-edited translation files, identifiers in metric labels, load tests against production, or unapproved third-party GitHub Actions.</sub><br>
<sub><b>Verify with</b>: <code>make lint &amp;&amp; make frontend-lint &amp;&amp; make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/suitenumerique/docs/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OrcaSlicer/OrcaSlicer"><img src="assets/previews/200514553345.png" width="220" alt="OrcaSlicer/OrcaSlicer preview"></a></td>
<td valign="top"><a name="t-200514553345"></a><a href="https://github.com/OrcaSlicer/OrcaSlicer"><b>OrcaSlicer/OrcaSlicer</b></a><br>
<sub>📄 AGENTS.md · C++ · 10.4 KB · ⭐ 17,036 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps OrcaSlicer entry points and sets CMake build, Catch2 test, include hygiene, backward compatibility, profile versioning and translation string rules.<br>
<sub><b>For</b>: C++ and wxWidgets contributors to a cross-platform 3D slicer, including translators.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No committing planning docs, editing msgid, reordering positional placeholders, concatenating translated fragments or relying on transitive includes. Project files and profiles must stay compatible.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OrcaSlicer/OrcaSlicer/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/l0ng-ai/openidea"><img src="assets/previews/2001428347546.png" width="220" alt="l0ng-ai/openidea preview"></a></td>
<td valign="top"><a name="t-2001428347546"></a><a href="https://github.com/l0ng-ai/openidea"><b>l0ng-ai/openidea</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 14.9 KB · ⭐ 16,985 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Rust crate, Tauri glue and frontend feature boundaries for a desktop IDE, with IPC command conventions, CI checks and required pull request evidence.<br>
<sub><b>For</b>: Contributors to a Rust, Tauri 2 and TypeScript desktop IDE</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No editing generated bindings, cross-crate internals access, imports between frontend features, hex colours in components, broad process-name kills, or shared Cargo output directories.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/l0ng-ai/openidea/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/CoplayDev/unity-mcp"><img src="assets/previews/200950564038.png" width="220" alt="CoplayDev/unity-mcp preview"></a></td>
<td valign="top"><a name="t-200950564038"></a><a href="https://github.com/CoplayDev/unity-mcp"><b>CoplayDev/unity-mcp</b></a><br>
<sub>📄 CLAUDE.md · C# · 9.6 KB · ⭐ 16,950 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Python server and Unity C# plugin layers, mirrored tool domains, registration patterns, compatibility shims, and test requirements for new tools.<br>
<sub><b>For</b>: Contributors to a Unity Editor MCP bridge using Python and C#.</sub><br>
<sub><b>Runs on</b>: macOS, Windows</sub><br>
<sub><b>Red lines</b>: No untested features, one-off helpers, impossible-case error handling, direct commits to main, or comments on unchanged code; delete rather than deprecate.</sub><br>
<sub><b>Verify with</b>: <code>cd Server &amp;&amp; uv run pytest tests/ -v</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/CoplayDev/unity-mcp/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/diegomura/react-pdf"><img src="assets/previews/20071293321.png" width="220" alt="diegomura/react-pdf preview"></a></td>
<td valign="top"><a name="t-20071293321"></a><a href="https://github.com/diegomura/react-pdf"><b>diegomura/react-pdf</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 4.0 KB · ⭐ 16,874 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the PDF rendering pipeline and package dependencies of a Lerna monorepo, and requires tests alongside every change, with build, lint and typecheck commands.<br>
<sub><b>For</b>: Contributors to a TypeScript React PDF library monorepo using Yarn and Vitest.</sub><br>
<sub><b>Verify with</b>: <code>yarn lint &amp;&amp; yarn typecheck &amp;&amp; yarn test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/diegomura/react-pdf/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/FreshRSS/FreshRSS"><img src="assets/previews/2006322699.png" width="220" alt="FreshRSS/FreshRSS preview"></a></td>
<td valign="top"><a name="t-2006322699"></a><a href="https://github.com/FreshRSS/FreshRSS"><b>FreshRSS/FreshRSS</b></a><br>
<sub>📄 AGENTS.md · PHP · 5.9 KB · ⭐ 16,850 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps controllers, models, views, core framework and database-specific DAOs, and requires small single-topic pull requests with minimal tests and no unrelated refactoring.<br>
<sub><b>For</b>: PHP contributors to a self-hosted feed aggregator supporting SQLite, PostgreSQL and MySQL</sub><br>
<sub><b>Red lines</b>: No unrelated refactors, renames or reformatting; avoid unneeded comments, abstractions and tests; at most 10 open AI-assisted pull requests per contributor.</sub><br>
<sub><b>Verify with</b>: <code>make test-all</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/FreshRSS/FreshRSS/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/alibaba/MNN"><img src="assets/previews/200181436799.png" width="220" alt="alibaba/MNN preview"></a></td>
<td valign="top"><a name="t-200181436799"></a><a href="https://github.com/alibaba/MNN"><b>alibaba/MNN</b></a><br>
<sub>📄 AGENTS.md · C++ · 5.1 KB · ⭐ 16,843 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps where inference, operator and LLM changes belong, preserves public APIs, forbids C++ namespace-scope dynamic initialization, and requires verifying every fix.<br>
<sub><b>For</b>: C++ inference engine contributors balancing runtime speed and binary size.</sub><br>
<sub><b>Runs on</b>: iOS</sub><br>
<sub><b>Red lines</b>: No touching private or internal paths, temporary directories, RTTI or exception reliance, or unagreed behavior changes beyond the request.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/alibaba/MNN/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lwouis/alt-tab-macos"><img src="assets/previews/200202353432.png" width="220" alt="lwouis/alt-tab-macos preview"></a></td>
<td valign="top"><a name="t-200202353432"></a><a href="https://github.com/lwouis/alt-tab-macos"><b>lwouis/alt-tab-macos</b></a><br>
<sub>📄 AGENTS.md · Swift · 5.3 KB · ⭐ 16,689 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets pure-Swift AppKit conventions, main-thread IPC and latency rules, comment standards, unit-test steps, and code-signing identity invariants protecting stored license keys.<br>
<sub><b>For</b>: Swift AppKit developers on latency-sensitive macOS apps with Keychain-stored licenses</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No SwiftUI, Interface Builder, polling or direct Xcode development; keep Developer ID, TeamID and bundle ID stable; no legacy Keychain APIs or biometric gating.</sub><br>
<sub><b>Verify with</b>: <code>ai/test.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lwouis/alt-tab-macos/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/amnezia-vpn/amnezia-client"><img src="assets/previews/200315035371.png" width="220" alt="amnezia-vpn/amnezia-client preview"></a></td>
<td valign="top"><a name="t-200315035371"></a><a href="https://github.com/amnezia-vpn/amnezia-client"><b>amnezia-vpn/amnezia-client</b></a><br>
<sub>📄 AGENTS.md · C++ · 10.6 KB · ⭐ 16,613 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps a Qt VPN client&#x27;s core, UI, platform and service layers, and requires comment-free code, design-system QML controls and change-specific checks.<br>
<sub><b>For</b>: C++ and Qt Quick teams building cross-platform VPN or desktop-and-mobile apps</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, iOS, Android</sub><br>
<sub><b>Red lines</b>: No unrequested changes, commits or pushes unasked, edits to vendored third-party code, hex colours in QML, or secrets in commits and logs.</sub><br>
<sub><b>Verify with</b>: <code>ctest --test-dir build/client/tests --output-on-failure</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/amnezia-vpn/amnezia-client/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ACE-Music/ACE-Step-1.5"><img src="assets/previews/2001050131556.png" width="220" alt="ACE-Music/ACE-Step-1.5 preview"></a></td>
<td valign="top"><a name="t-2001050131556"></a><a href="https://github.com/ACE-Music/ACE-Step-1.5"><b>ACE-Music/ACE-Step-1.5</b></a><br>
<sub>📄 AGENTS.md · Python · 7.7 KB · ⭐ 16,568 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets module size limits of 150 lines optimal and 200 maximum, single-responsibility splitting, stable facade imports, and unittest coverage for every behavior change.<br>
<sub><b>For</b>: Python ML projects supporting multiple hardware backends that want small, scoped pull requests.</sub><br>
<sub><b>Red lines</b>: No unrelated refactors or formatting sweeps, no changes to non-target hardware paths, no bare except, no debug printing, and no unflagged unfinished features.</sub><br>
<sub><b>Verify with</b>: <code>uv run python -m unittest discover -s . -p &quot;*_test.py&quot;</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ACE-Music/ACE-Step-1.5/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mikefarah/yq"><img src="assets/previews/20043225113.png" width="220" alt="mikefarah/yq preview"></a></td>
<td valign="top"><a name="t-20043225113"></a><a href="https://github.com/mikefarah/yq"><b>mikefarah/yq</b></a><br>
<sub>📄 AGENTS.md · Go · 6.5 KB · ⭐ 16,519 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps yq&#x27;s expression pipeline, evaluators and format encoders, and requires regression tests and compatibility-risk review for user-visible behaviour changes.<br>
<sub><b>For</b>: Go contributors to a CLI whose output and flags scripts depend on</sub><br>
<sub><b>Red lines</b>: No staging or committing, no hand-editing generated docs, no weakening existing tests without evidence; AI-made GitHub posts must disclose that.</sub><br>
<sub><b>Verify with</b>: <code>bash scripts/test.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mikefarah/yq/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/passteque/gluetun"><img src="assets/previews/200120530079.png" width="220" alt="passteque/gluetun preview"></a></td>
<td valign="top"><a name="t-200120530079"></a><a href="https://github.com/passteque/gluetun"><b>passteque/gluetun</b></a><br>
<sub>📄 AGENTS.md · Go · 22.7 KB · ⭐ 16,516 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Go package layout across cmd, internal and pkg, sets strict coding, mocking and testing conventions, and requires build, lint and test checks.<br>
<sub><b>For</b>: Go application teams wanting detailed conventions for package layout, mocks and tests</sub><br>
<sub><b>Red lines</b>: No unapproved breaking changes to flags, environment variables or pkg APIs; no time.Sleep, http.DefaultClient, gomock.Any or AnyTimes; avoid most global variables.</sub><br>
<sub><b>Verify with</b>: <code>go build ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/passteque/gluetun/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tracel-ai/burn"><img src="assets/previews/200515368123.png" width="220" alt="tracel-ai/burn preview"></a></td>
<td valign="top"><a name="t-200515368123"></a><a href="https://github.com/tracel-ai/burn"><b>tracel-ai/burn</b></a><br>
<sub>📄 AGENTS.md · Rust · 10.2 KB · ⭐ 16,509 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Burn&#x27;s crate layers from tensor API to backends, sets rules for adding operations and kernels, and requires repository validation checks and AI-use disclosure in PRs.<br>
<sub><b>For</b>: Contributors to a Rust deep learning framework with multiple CPU and GPU backends</sub><br>
<sub><b>Red lines</b>: No unimplemented defaults on new backend trait methods, hardcoded dtypes, host syncs in forward passes, losses or metrics, or AI coauthor commit trailers.</sub><br>
<sub><b>Verify with</b>: <code>cargo run-checks</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tracel-ai/burn/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/GLips/Figma-Context-MCP"><img src="assets/previews/200931892749.png" width="220" alt="GLips/Figma-Context-MCP preview"></a></td>
<td valign="top"><a name="t-200931892749"></a><a href="https://github.com/GLips/Figma-Context-MCP"><b>GLips/Figma-Context-MCP</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 8.6 KB · ⭐ 16,482 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Figma MCP server&#x27;s entry points, transports, extractor and transformer layers, and sets rules for lean output, testing, comments and Conventional Commit PR titles.<br>
<sub><b>For</b>: TypeScript contributors to an MCP server feeding Figma designs to AI tools</sub><br>
<sub><b>Red lines</b>: No image manipulation, CMS syncing, code generation or third-party integrations; no commented-out code; no defensive checks for impossible cases; mock only at system boundaries.</sub><br>
<sub><b>Verify with</b>: <code>pnpm type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/GLips/Figma-Context-MCP/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/electric-sql/pglite"><img src="assets/previews/200759893102.png" width="220" alt="electric-sql/pglite preview"></a></td>
<td valign="top"><a name="t-200759893102"></a><a href="https://github.com/electric-sql/pglite"><b>electric-sql/pglite</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.0 KB · ⭐ 16,480 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the boundary between the PostgreSQL backend submodule and the TypeScript packages, and says which layer should own each kind of change.<br>
<sub><b>For</b>: Contributors to PGlite&#x27;s TypeScript packages, PostgreSQL WASM backend and extensions.</sub><br>
<sub><b>Red lines</b>: Don&#x27;t duplicate logic across layers or reimplement database behaviour in TypeScript; extension ports should avoid modifying core PGlite or PostgreSQL code where possible.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/electric-sql/pglite/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Snapchat/Valdi"><img src="assets/previews/2001091200903.png" width="220" alt="Snapchat/Valdi preview"></a></td>
<td valign="top"><a name="t-2001091200903"></a><a href="https://github.com/Snapchat/Valdi"><b>Snapchat/Valdi</b></a><br>
<sub>📄 AGENTS.md · C++ · 37.6 KB · ⭐ 16,395 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Valdi compiler, runtime and module directories, forbids React APIs in components, and sets where runtime flags belong and how to handle credentials.<br>
<sub><b>For</b>: Contributors and app developers using Valdi&#x27;s TypeScript, C++ and Bazel cross-platform stack.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No React hooks or functional components; never print credential files or secrets; don&#x27;t edit generated code; web dependencies must not be filegroups.</sub><br>
<sub><b>Verify with</b>: <code>bazel test //...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Snapchat/Valdi/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/YishenTu/claudian"><img src="assets/previews/2001110782890.png" width="220" alt="YishenTu/claudian preview"></a></td>
<td valign="top"><a name="t-2001110782890"></a><a href="https://github.com/YishenTu/claudian"><b>YishenTu/claudian</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.1 KB · ⭐ 16,374 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps layer boundaries between composition root, app, features, core and providers, with single-owner state rules and a Bun typecheck, lint, test, build and performance gate.<br>
<sub><b>For</b>: TypeScript Obsidian plugin developers integrating multiple AI providers</sub><br>
<sub><b>Red lines</b>: No production console logging, cross-layer imports of concrete providers, duplicate state flags, or unapproved complexity for speculative edge cases.</sub><br>
<sub><b>Verify with</b>: <code>bun run typecheck &amp;&amp; bun run lint &amp;&amp; bun run test &amp;&amp; bun run build &amp;&amp; bun run check:performance</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/YishenTu/claudian/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/modelscope/ms-swift"><img src="assets/previews/200673412924.png" width="220" alt="modelscope/ms-swift preview"></a></td>
<td valign="top"><a name="t-200673412924"></a><a href="https://github.com/modelscope/ms-swift"><b>modelscope/ms-swift</b></a><br>
<sub>📄 AGENTS.md · Python · 20.3 KB · ⭐ 16,364 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets swift v5 layering and swift/twinkle boundaries, bans Ray calls in business code, and requires human-submitted PRs, pre-commit linting and staging of explicit paths.<br>
<sub><b>For</b>: Contributors using AI agents on ms-swift, a Python LLM training and inference framework.</sub><br>
<sub><b>Red lines</b>: No agent-submitted PRs, trivial or duplicate PRs, silently ignored options, staging everything at once, unrequested commits or pushes, or editing policy files to bypass rules.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/modelscope/ms-swift/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/goreleaser/goreleaser"><img src="assets/previews/20077071454.png" width="220" alt="goreleaser/goreleaser preview"></a></td>
<td valign="top"><a name="t-20077071454"></a><a href="https://github.com/goreleaser/goreleaser"><b>goreleaser/goreleaser</b></a><br>
<sub>📄 AGENTS.md · Go · 1.5 KB · ⭐ 16,222 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires backward-compatible config changes, keeps Pro-only code out, forbids hand-editing generated files, and sets pipe error-wrapping and validation rules.<br>
<sub><b>For</b>: Contributors to GoReleaser&#x27;s Go codebase and documentation site.</sub><br>
<sub><b>Red lines</b>: No Pro-only implementation, no hand-editing generated files, no removing config fields (deprecate them), no pipe-name prefixes inside individual pipe errors.</sub><br>
<sub><b>Verify with</b>: <code>task lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/goreleaser/goreleaser/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/quarkusio/quarkus"><img src="assets/previews/200139914932.png" width="220" alt="quarkusio/quarkus preview"></a></td>
<td valign="top"><a name="t-200139914932"></a><a href="https://github.com/quarkusio/quarkus"><b>quarkusio/quarkus</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Java · 9.1 KB · ⭐ 16,059 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Quarkus&#x27;s multi-module Maven layout and forbids runtime code referencing deployment classes, alongside build, test, logging and configuration conventions.<br>
<sub><b>For</b>: Contributors to Quarkus core and extensions in a large Java Maven codebase</sub><br>
<sub><b>Red lines</b>: No parallel test runs, skipping format checks, manual import sorting, wildcard imports, author tags, ASM in new code, or unsupervised AI-generated submissions.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/quarkusio/quarkus/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/quarkusio/quarkus/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mltframework/shotcut"><img src="assets/previews/2004118776.png" width="220" alt="mltframework/shotcut preview"></a></td>
<td valign="top"><a name="t-2004118776"></a><a href="https://github.com/mltframework/shotcut"><b>mltframework/shotcut</b></a><br>
<sub>📄 AGENTS.md · C++ · 5.4 KB · ⭐ 16,042 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps singletons, data flow, docks and models, sets naming and signal/slot conventions, and documents CMake build, CTest and JavaScript test commands.<br>
<sub><b>For</b>: C++ Qt 6 and MLT developers contributing to the Shotcut video editor</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No mixing old and new signal/slot styles in one block; do not convert old macros piecemeal; stop with remediation advice when dependency checks fail.</sub><br>
<sub><b>Verify with</b>: <code>cmake --build build/cc-debug</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mltframework/shotcut/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Kanaries/pygwalker"><img src="assets/previews/200602389947.png" width="220" alt="Kanaries/pygwalker preview"></a></td>
<td valign="top"><a name="t-200602389947"></a><a href="https://github.com/Kanaries/pygwalker"><b>Kanaries/pygwalker</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 12.6 KB · ⭐ 16,016 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Python package and React frontend halves, their bundles, transports and generated message protocol, plus live-reload dev mode, log files and check commands.<br>
<sub><b>For</b>: Contributors to PyGWalker&#x27;s Python and React/Vite codebase, especially notebook widget work.</sub><br>
<sub><b>Red lines</b>: No committing built frontend bundles, hand-editing generated protocol types, relying on dev flags for end users, or auto-retrying ambiguous AI request timeouts.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Kanaries/pygwalker/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/Kanaries/pygwalker/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zitadel/zitadel"><img src="assets/previews/200247714750.png" width="220" alt="zitadel/zitadel preview"></a></td>
<td valign="top"><a name="t-200247714750"></a><a href="https://github.com/zitadel/zitadel"><b>zitadel/zitadel</b></a><br>
<sub>📄 AGENTS.md · Go · 8.4 KB · ⭐ 15,907 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the ZITADEL monorepo&#x27;s scoped guides, tenancy hierarchy and translation terms for Instance, and sets verified Nx targets and pull request title format.<br>
<sub><b>For</b>: Contributors to a Go and Angular/React identity platform monorepo using Nx.</sub><br>
<sub><b>Red lines</b>: Don&#x27;t translate Instance as example or case, assume every project has standard targets, or invent pull request scopes. Use only verified Nx targets.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zitadel/zitadel/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/e2e-inc/e2e"><img src="assets/previews/2001308631234.png" width="220" alt="e2e-inc/e2e preview"></a></td>
<td valign="top"><a name="t-2001308631234"></a><a href="https://github.com/e2e-inc/e2e"><b>e2e-inc/e2e</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.6 KB · ⭐ 15,362 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids core packages importing engine packages, and sets contract, test-quality, changeset and merge rules for an agentic testing framework.<br>
<sub><b>For</b>: TypeScript ESM pnpm monorepo contributors working with agent-driven pull requests</sub><br>
<sub><b>Red lines</b>: No engine imports in core, no hand-edited versions or changelogs, no timer sleeps in tests, no most code comments, no agent PR approvals.</sub><br>
<sub><b>Verify with</b>: <code>pnpm build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/e2e-inc/e2e/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/amir20/dozzle"><img src="assets/previews/200155297903.png" width="220" alt="amir20/dozzle preview"></a></td>
<td valign="top"><a name="t-200155297903"></a><a href="https://github.com/amir20/dozzle"><b>amir20/dozzle</b></a><br>
<sub>📄 CLAUDE.md · Go · 39.2 KB · ⭐ 15,207 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Go backend packages and Vue frontend folders, and sets translation, scope, pre-PR verification and design-system rules for Dozzle.<br>
<sub><b>For</b>: Contributors to a Go and Vue 3 container log viewer</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No locale or docs translation left stale, no scope beyond the agreed list, no non-Tailwind ESLint rules, no dashes or AI-style phrasing in GitHub posts.</sub><br>
<sub><b>Verify with</b>: <code>bun run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/amir20/dozzle/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/CodebuffAI/freebuff"><img src="assets/previews/200826515105.png" width="220" alt="CodebuffAI/freebuff preview"></a></td>
<td valign="top"><a name="t-200826515105"></a><a href="https://github.com/CodebuffAI/freebuff"><b>CodebuffAI/freebuff</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.9 KB · ⭐ 15,100 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps a Bun TypeScript monorepo&#x27;s CLI, SDK, agents and runtime packages, and sets rules for dependency injection, tmux CLI testing and protecting main.<br>
<sub><b>For</b>: Contributors to TypeScript and Bun monorepos building terminal coding agents</sub><br>
<sub><b>Red lines</b>: No force pushes to main; dependency injection is preferred over mocking modules.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/CodebuffAI/freebuff/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/wanghongenpin/proxypin"><img src="assets/previews/200649662864.png" width="220" alt="wanghongenpin/proxypin preview"></a></td>
<td valign="top"><a name="t-200649662864"></a><a href="https://github.com/wanghongenpin/proxypin"><b>wanghongenpin/proxypin</b></a><br>
<sub>📄 AGENTS.md · Dart · 4.1 KB · ⭐ 14,719 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Flutter proxy core, interceptor chain, persistence files and native boundaries, requiring shared proxy logic to stay separate from desktop and mobile UI code.<br>
<sub><b>For</b>: Flutter/Dart developers working on an HTTP(S) traffic capture proxy app</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, iOS, Android</sub><br>
<sub><b>Red lines</b>: Avoid deep handler branching for traffic features, source-only defaults where persisted config exists, breaking wildcard URL matching, and touching build outputs outside packaging tasks.</sub><br>
<sub><b>Verify with</b>: <code>flutter test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/wanghongenpin/proxypin/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nanobrowser/nanobrowser"><img src="assets/previews/200910418754.png" width="220" alt="nanobrowser/nanobrowser preview"></a></td>
<td valign="top"><a name="t-200910418754"></a><a href="https://github.com/nanobrowser/nanobrowser"><b>nanobrowser/nanobrowser</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 13.9 KB · ⭐ 14,653 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the extension&#x27;s folders and import boundaries, fixing browser-control layer invariants such as fail-closed element refs and user approval for consequential actions.<br>
<sub><b>For</b>: TypeScript teams building Chrome or Edge AI browser-automation extensions with WXT.</sub><br>
<sub><b>Red lines</b>: No element lookup through Puppeteer, CDP over WebSocket, external entry points, model inside the control layer, unapproved dependencies, logged credentials or edits to generated output.</sub><br>
<sub><b>Verify with</b>: <code>pnpm type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nanobrowser/nanobrowser/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pollen-robotics/microduck"><img src="assets/previews/2001315850547.png" width="220" alt="pollen-robotics/microduck preview"></a></td>
<td valign="top"><a name="t-2001315850547"></a><a href="https://github.com/pollen-robotics/microduck"><b>pollen-robotics/microduck</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.7 KB · ⭐ 14,639 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets design rules for a robot codebase: one owning doc per mechanism, WebRTC as default camera path, persistent state in /var/lib/robot, and versioned API changes.<br>
<sub><b>For</b>: Rust developers working on robot daemons, streaming and on-device updates</sub><br>
<sub><b>Red lines</b>: Don&#x27;t work around version differences or refuse on version skew. Don&#x27;t write persistent state outside /var/lib/robot. Don&#x27;t treat media.stream as the preferred video path.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pollen-robotics/microduck/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/thunderbird/thunderbird-android"><img src="assets/previews/2001326671.png" width="220" alt="thunderbird/thunderbird-android preview"></a></td>
<td valign="top"><a name="t-2001326671"></a><a href="https://github.com/thunderbird/thunderbird-android"><b>thunderbird/thunderbird-android</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 8.0 KB · ⭐ 14,454 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires modules to depend only on other modules&#x27; api layers, mandates Compose, Koin and MVI, forbids logging personal data, and gates changes on Gradle checks.<br>
<sub><b>For</b>: Kotlin Android teams with multi-module, white-label, privacy-sensitive apps</sub><br>
<sub><b>Runs on</b>: Android</sub><br>
<sub><b>Red lines</b>: No depending on internal modules outside app wiring, logging personal data or credentials, telemetry or tracking, unrequested permissions or OAuth changes, hardcoded secrets, or unrelated cleanup.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew test lint detekt spotlessCheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/thunderbird/thunderbird-android/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OpenWhispr/openwhispr"><img src="assets/previews/2001004647857.png" width="220" alt="OpenWhispr/openwhispr preview"></a></td>
<td valign="top"><a name="t-2001004647857"></a><a href="https://github.com/OpenWhispr/openwhispr"><b>OpenWhispr/openwhispr</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 335.9 KB · ⭐ 14,084 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Electron process split, native listeners, paste pipeline and SQLite account scoping, and pins Node 24 for lockfile changes.<br>
<sub><b>For</b>: Contributors to an Electron, React and TypeScript desktop dictation app with native helpers</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Do not regenerate the npm lockfile with a different Node major version than the pinned one.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OpenWhispr/openwhispr/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/TencentCloud/Octop"><img src="assets/previews/2001293600453.png" width="220" alt="TencentCloud/Octop preview"></a></td>
<td valign="top"><a name="t-2001293600453"></a><a href="https://github.com/TencentCloud/Octop"><b>TencentCloud/Octop</b></a><br>
<sub>📄 AGENTS.md · Python · 40.0 KB · ⭐ 13,962 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Python and React layout, bans specific cross-layer imports, assigns runtime behaviour to sibling library repositories, and sets make all as the ship bar.<br>
<sub><b>For</b>: FastAPI, Click and React monorepo contributors enforcing layered module boundaries</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: No domain imports of HTTP or CLI layers, no CLI imports of API, no editing built dashboard output, no copying library behaviour, no skipping hooks to land failing tests.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/TencentCloud/Octop/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/fuma-nama/fumadocs"><img src="assets/previews/200661644448.png" width="220" alt="fuma-nama/fumadocs preview"></a></td>
<td valign="top"><a name="t-200661644448"></a><a href="https://github.com/fuma-nama/fumadocs"><b>fuma-nama/fumadocs</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 13.8 KB · ⭐ 13,885 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Fumadocs package boundaries: public export control, RSC-independent shared code, framework-agnostic imports, plugin API direction, plus docs, changeset and check rules.<br>
<sub><b>For</b>: Maintainers of a multi-framework TypeScript docs library in a pnpm monorepo</sub><br>
<sub><b>Red lines</b>: No accidental public exports, framework imports in shared packages, hand edits to translations, porting features to the frozen Radix package, or local release versioning.</sub><br>
<sub><b>Verify with</b>: <code>pnpm format</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/fuma-nama/fumadocs/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mrexodia/ida-pro-mcp"><img src="assets/previews/200954963562.png" width="220" alt="mrexodia/ida-pro-mcp preview"></a></td>
<td valign="top"><a name="t-200954963562"></a><a href="https://github.com/mrexodia/ida-pro-mcp"><b>mrexodia/ida-pro-mcp</b></a><br>
<sub>📄 CLAUDE.md · Python · 4.2 KB · ⭐ 13,862 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the IDA Pro MCP server&#x27;s API modules and requires main-thread IDA SDK calls, typed batch-first tools, unsafe markers and semantic headless tests.<br>
<sub><b>For</b>: Python developers extending an MCP server for IDA Pro reverse engineering</sub><br>
<sub><b>Red lines</b>: No IDA SDK calls off the main thread; debugger or destructive tools must be marked unsafe; do not weaken tests to hide wrong API behaviour.</sub><br>
<sub><b>Verify with</b>: <code>uv run ida-mcp-test tests/crackme03.elf -q</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mrexodia/ida-pro-mcp/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/run-llama/liteparse"><img src="assets/previews/2001153982569.png" width="220" alt="run-llama/liteparse preview"></a></td>
<td valign="top"><a name="t-2001153982569"></a><a href="https://github.com/run-llama/liteparse"><b>run-llama/liteparse</b></a><br>
<sub>📄 AGENTS.md · Rust · 8.5 KB · ⭐ 13,785 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Rust core, Node, Python and WASM binding crates, and lists which files to edit for new output formats, OCR engines or CLI options.<br>
<sub><b>For</b>: Contributors to a Rust PDF parser with Node, Python and WASM bindings</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/run-llama/liteparse/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/redis/redis-py"><img src="assets/previews/200363150.png" width="220" alt="redis/redis-py preview"></a></td>
<td valign="top"><a name="t-200363150"></a><a href="https://github.com/redis/redis-py"><b>redis/redis-py</b></a><br>
<sub>📄 AGENTS.md · Python · 14.8 KB · ⭐ 13,683 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps redis-py&#x27;s mirrored sync and async stacks, command and parser layers, and requires parity, API compatibility, linting and tests for changes.<br>
<sub><b>For</b>: Contributors and coding agents changing the redis-py Python client library</sub><br>
<sub><b>Red lines</b>: No weakening or skipping tests, unrelated edits, agent attribution lines, or unsanctioned pushes or PRs. Ask before changing dependencies, CI or public API.</sub><br>
<sub><b>Verify with</b>: <code>invoke linters</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/redis/redis-py/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cookiecutter/cookiecutter-django"><img src="assets/previews/20012115269.png" width="220" alt="cookiecutter/cookiecutter-django preview"></a></td>
<td valign="top"><a name="t-20012115269"></a><a href="https://github.com/cookiecutter/cookiecutter-django"><b>cookiecutter/cookiecutter-django</b></a><br>
<sub>📄 AGENTS.md · Python · 4.2 KB · ⭐ 13,649 · 🕒 Rules as of 2026-12-24 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Maps the Django template&#x27;s generation flow, hooks and tests, sets uv, pytest and ruff commands, and lists steps for adding a template option.<br>
<sub><b>For</b>: Contributors to a Cookiecutter Django template using Python, uv and Jinja2.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest -n auto tests</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cookiecutter/cookiecutter-django/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jrouwe/JoltPhysics"><img src="assets/previews/200395341383.png" width="220" alt="jrouwe/JoltPhysics preview"></a></td>
<td valign="top"><a name="t-200395341383"></a><a href="https://github.com/jrouwe/JoltPhysics"><b>jrouwe/JoltPhysics</b></a><br>
<sub>📄 AGENTS.md · C++ · 8.0 KB · ⭐ 13,506 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the physics library&#x27;s directories and subsystems, and requires determinism, warning-free compilation, explicit source-file lists and updates to both serialization paths.<br>
<sub><b>For</b>: C++17 contributors to a multi-core physics engine built with CMake</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: No platform-varying math, unordered-container iteration or thread-order-dependent results in simulation; no exceptions or RTTI by default; no compiler warnings.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jrouwe/JoltPhysics/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vrtmrz/obsidian-livesync"><img src="assets/previews/200416356262.png" width="220" alt="vrtmrz/obsidian-livesync preview"></a></td>
<td valign="top"><a name="t-200416356262"></a><a href="https://github.com/vrtmrz/obsidian-livesync"><b>vrtmrz/obsidian-livesync</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.2 KB · ⭐ 13,287 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets module boundaries for Metadata, Chunks, the shared commonlib package and standalone apps, plus data-recovery assessment rules and check and unit-test gates.<br>
<sub><b>For</b>: TypeScript Obsidian sync plug-in contributors handling replication, conflicts and recovery.</sub><br>
<sub><b>Red lines</b>: No raw content in Metadata; no recreated commonlib mirror or generated types fallback; verify recovery sources before advising rebuilds or resets; stay in agreed scope.</sub><br>
<sub><b>Verify with</b>: <code>npm run check &amp;&amp; npm run test:unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vrtmrz/obsidian-livesync/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/wechat-article/wechat-article-exporter"><img src="assets/previews/200830077101.png" width="220" alt="wechat-article/wechat-article-exporter preview"></a></td>
<td valign="top"><a name="t-200830077101"></a><a href="https://github.com/wechat-article/wechat-article-exporter"><b>wechat-article/wechat-article-exporter</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 3.5 KB · ⭐ 13,260 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a client-only Nuxt 3 app with Nitro proxy endpoints, IndexedDB caching and download/export classes, plus Biome formatting and naming conventions.<br>
<sub><b>For</b>: Developers working on a Nuxt 3 TypeScript WeChat article exporter.</sub><br>
<sub><b>Verify with</b>: <code>yarn format</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/wechat-article/wechat-article-exporter/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/TwiN/gatus"><img src="assets/previews/200206214867.png" width="220" alt="TwiN/gatus preview"></a></td>
<td valign="top"><a name="t-200206214867"></a><a href="https://github.com/TwiN/gatus"><b>TwiN/gatus</b></a><br>
<sub>📄 AGENTS.md · Go · 4.6 KB · ⭐ 13,209 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Go packages and Vue frontend, lists steps for adding alerting providers and config sections, and sets ordering rules for config validation and API route security.<br>
<sub><b>For</b>: Go and Vue 3 contributors extending a monitoring service&#x27;s alerting or configuration</sub><br>
<sub><b>Red lines</b>: No hand edits to generated web/static files, no provide/inject in Vue, and agent-made commits or PRs must disclose the agent and model.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/TwiN/gatus/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tw93/Kami"><img src="assets/previews/2001216173720.png" width="220" alt="tw93/Kami preview"></a></td>
<td valign="top"><a name="t-2001216173720"></a><a href="https://github.com/tw93/Kami"><b>tw93/Kami</b></a><br>
<sub>📄 AGENTS.md · HTML · 32.6 KB · ⭐ 12,891 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a document-template skill repo: distributable skill, site and tooling boundaries, single sources for registries and rendering, generated mirrors, and drift-check gates.<br>
<sub><b>For</b>: Maintainers of HTML-to-PDF template skills with Python tooling and packaged releases.</sub><br>
<sub><b>Runs on</b>: macOS, Web</sub><br>
<sub><b>Red lines</b>: No hand edits to generated files or chart SVGs, no second render call site, no em dashes; user-facing changes need confirmation; de-identify private demo data.</sub><br>
<sub><b>Verify with</b>: <code>python3 scripts/tests/test_build.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tw93/Kami/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Wei-Shaw/claude-relay-service"><img src="assets/previews/2001019432584.png" width="220" alt="Wei-Shaw/claude-relay-service preview"></a></td>
<td valign="top"><a name="t-2001019432584"></a><a href="https://github.com/Wei-Shaw/claude-relay-service"><b>Wei-Shaw/claude-relay-service</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 8.5 KB · ⭐ 12,888 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the relay service&#x27;s layered directories and dependency direction, and requires encrypted credentials, hashed API keys, masked token logs, then Prettier, lint and Jest checks.<br>
<sub><b>For</b>: Node.js and Vue developers working on a multi-provider AI API relay backed by Redis</sub><br>
<sub><b>Red lines</b>: No plaintext API keys or full tokens in logs; sensitive credentials stay encrypted; no unrequested documentation files; avoid creating new files unless necessary.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint:check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Wei-Shaw/claude-relay-service/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jo-inc/camofox-browser"><img src="assets/previews/2001142274728.png" width="220" alt="jo-inc/camofox-browser preview"></a></td>
<td valign="top"><a name="t-2001142274728"></a><a href="https://github.com/jo-inc/camofox-browser"><b>jo-inc/camofox-browser</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 24.0 KB · ⭐ 12,816 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires route changes to update OpenAPI docs and matching MCP tools, and isolates environment reads and subprocess spawning from route handlers.<br>
<sub><b>For</b>: Node.js developers extending a browser automation server with routes, MCP tools or plugins</sub><br>
<sub><b>Red lines</b>: No environment reads outside lib/config.js, no subprocess code beside route handlers, no growing the HTTP-only tool backlog, no credentials in the reporter client.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jo-inc/camofox-browser/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/laradock/laradock"><img src="assets/previews/20041152295.png" width="220" alt="laradock/laradock preview"></a></td>
<td valign="top"><a name="t-20041152295"></a><a href="https://github.com/laradock/laradock"><b>laradock/laradock</b></a><br>
<sub>📄 AGENTS.md · Dockerfile · 1.6 KB · ⭐ 12,670 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps one folder per Docker service wired through Compose include, requires configuration via .env, and requires CI&#x27;s ShellCheck and Hadolint checks before pull requests.<br>
<sub><b>For</b>: Contributors to Docker Compose based PHP development environments adding or changing services</sub><br>
<sub><b>Red lines</b>: No hardcoding configuration in Compose files; keep the agent file a pointer to sources rather than a copy.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/laradock/laradock/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/meshery/meshery"><img src="assets/previews/200157554479.png" width="220" alt="meshery/meshery preview"></a></td>
<td valign="top"><a name="t-200157554479"></a><a href="https://github.com/meshery/meshery"><b>meshery/meshery</b></a><br>
<sub>📄 AGENTS.md · Go · 22.2 KB · ⭐ 12,658 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires HTTP API changes to start in meshery/schemas, sets casing per layer, and sends functional pull requests through the no-mistakes merge gate.<br>
<sub><b>For</b>: Contributors to Meshery&#x27;s Go server, CLI and Next.js UI using schema-first APIs.</sub><br>
<sub><b>Red lines</b>: No unsanitized ORM ordering strings, hand-edited lock files, committed secrets, hand-rolled schema types, or edits to governance files; security and migration changes need human review.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/meshery/meshery/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/boardgameio/boardgame.io"><img src="assets/previews/200111614342.png" width="220" alt="boardgameio/boardgame.io preview"></a></td>
<td valign="top"><a name="t-200111614342"></a><a href="https://github.com/boardgameio/boardgame.io"><b>boardgameio/boardgame.io</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.8 KB · ⭐ 12,517 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the engine&#x27;s source folders, public subpackage entry points and rollup outputs, and requires pnpm with passing test and lint runs before pull requests.<br>
<sub><b>For</b>: Contributors and coding agents working on a TypeScript turn-based game engine library</sub><br>
<sub><b>Red lines</b>: No npm or yarn, no commits to main, no pnpm settings in package.json, no imports from dist in source, no committing tarballs.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test &amp;&amp; pnpm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/boardgameio/boardgame.io/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zubair-trabzada/geo-seo-claude"><img src="assets/previews/2001160693255.png" width="220" alt="zubair-trabzada/geo-seo-claude preview"></a></td>
<td valign="top"><a name="t-2001160693255"></a><a href="https://github.com/zubair-trabzada/geo-seo-claude"><b>zubair-trabzada/geo-seo-claude</b></a><br>
<sub>📄 CLAUDE.md · Python · 5.9 KB · ⭐ 12,460 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the orchestrator, subagent, sub-skill and script layers of a GEO-SEO toolkit, requiring JSON output from scripts and documentation updates alongside code.<br>
<sub><b>For</b>: Contributors to Python-based Claude Code skill suites for SEO and AI-search audits</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: Never write audit deliverables into the repo, hardcode white-label brand strings, or ignore robots.txt; crawls are capped on pages, timeouts, delay and concurrency.</sub><br>
<sub><b>Verify with</b>: <code>python3 -m pytest tests/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zubair-trabzada/geo-seo-claude/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mas-cli/mas"><img src="assets/previews/20040092232.png" width="220" alt="mas-cli/mas preview"></a></td>
<td valign="top"><a name="t-20040092232"></a><a href="https://github.com/mas-cli/mas"><b>mas-cli/mas</b></a><br>
<sub>📄 AGENTS.md · Swift · 8.9 KB · ⭐ 12,453 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Swift source folders, command structure and private framework use, and sets code-preference, refactoring, zsh scripting, formatting and test-path rules.<br>
<sub><b>For</b>: Swift command-line tool contributors on macOS using SwiftPM and strict style conventions.</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No unnecessary renaming, reformatting or refactoring; private frameworks only when public APIs fall short; agents skip tests, format and lint unless asked.</sub><br>
<sub><b>Verify with</b>: <code>Scripts/test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mas-cli/mas/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lostindark/DriverStoreExplorer"><img src="assets/previews/20061176492.png" width="220" alt="lostindark/DriverStoreExplorer preview"></a></td>
<td valign="top"><a name="t-20061176492"></a><a href="https://github.com/lostindark/DriverStoreExplorer"><b>lostindark/DriverStoreExplorer</b></a><br>
<sub>📄 AGENTS.md · C# · 4.9 KB · ⭐ 12,447 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the driver store interface and its three implementations, sets MSBuild and MSTest commands, and requires resource-file localization and untouched designer files.<br>
<sub><b>For</b>: C# .NET Framework 4.7.2 WinForms developers working on Windows driver tooling.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: Do not build with dotnet build, hand-edit designer files, or hardcode UI strings.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lostindark/DriverStoreExplorer/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/dreamhunter2333/cloudflare_temp_email"><img src="assets/previews/200678900558.png" width="220" alt="dreamhunter2333/cloudflare_temp_email preview"></a></td>
<td valign="top"><a name="t-200678900558"></a><a href="https://github.com/dreamhunter2333/cloudflare_temp_email"><b>dreamhunter2333/cloudflare_temp_email</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.3 KB · ⭐ 12,293 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Cloudflare Workers email service&#x27;s directories, auth headers and mail pipeline, with per-folder pnpm commands, Playwright tests and changelog and docs sync duties.<br>
<sub><b>For</b>: Contributors to a Cloudflare Workers, Hono and Vue 3 temporary email service</sub><br>
<sub><b>Red lines</b>: No committed secrets. No local error catching just to suppress or rewrap request JSON parse failures. Changelogs, commit messages and PR text follow set formats and languages.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/dreamhunter2333/cloudflare_temp_email/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Leantime/leantime"><img src="assets/previews/20029745084.png" width="220" alt="Leantime/leantime preview"></a></td>
<td valign="top"><a name="t-20029745084"></a><a href="https://github.com/Leantime/leantime"><b>Leantime/leantime</b></a><br>
<sub>📄 CLAUDE.md · PHP · 60.0 KB · ⭐ 12,256 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps Leantime&#x27;s Core and Domain layers, routing, events and services, steering new work to HTMX, Blade and get/post controllers, with fail-closed canvas authorization.<br>
<sub><b>For</b>: PHP/Laravel developers working on Leantime&#x27;s partly migrated, domain-driven codebase.</sub><br>
<sub><b>Red lines</b>: Don&#x27;t add new canvas work to the legacy Canvas domain; canvas lookups must not fall back to the session&#x27;s current project; prefer HTMX over jQuery AJAX.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Leantime/leantime/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cloudflare/cloudflare-os"><img src="assets/previews/2001211925923.png" width="220" alt="cloudflare/cloudflare-os preview"></a></td>
<td valign="top"><a name="t-2001211925923"></a><a href="https://github.com/cloudflare/cloudflare-os"><b>cloudflare/cloudflare-os</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 13.8 KB · ⭐ 12,201 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the monorepo&#x27;s packages and per-package guides, holds the backend kernel to stricter review, and sets rules for Cap&#x27;n Web RPC, gatekeepers, Worker configs and checks.<br>
<sub><b>For</b>: TypeScript pnpm monorepo contributors building sandboxed agent apps on Cloudflare Workers</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No npm, hand-edited generated Wrangler configs, logging of secrets, prompts or bodies, RPC stubs directly in React state, or gatekeepers declaring themselves ambient.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cloudflare/cloudflare-os/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nasa/fprime"><img src="assets/previews/20095114723.png" width="220" alt="nasa/fprime preview"></a></td>
<td valign="top"><a name="t-20095114723"></a><a href="https://github.com/nasa/fprime"><b>nasa/fprime</b></a><br>
<sub>📄 AGENTS.md · C++ · 8.8 KB · ⭐ 11,960 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps F Prime&#x27;s directories and component layout, makes FPP models the source of truth, and sets flight-software C++ limits, build and test commands, and agent procedures.<br>
<sub><b>For</b>: C++ flight software and embedded developers building F Prime components</sub><br>
<sub><b>Red lines</b>: No editing autocoded files; no exceptions, RTTI, post-initialization allocation or unbounded loops and buffers; AI use must be disclosed in pull requests.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nasa/fprime/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/quickwit-oss/quickwit"><img src="assets/previews/200357707809.png" width="220" alt="quickwit-oss/quickwit preview"></a></td>
<td valign="top"><a name="t-200357707809"></a><a href="https://github.com/quickwit-oss/quickwit"><b>quickwit-oss/quickwit</b></a><br>
<sub>📄 AGENTS.md · Rust · 5.9 KB · ⭐ 11,890 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Quickwit&#x27;s Rust crate layers, indexing actor pipeline and root-leaf search, and requires formatting, passing tests, documentation updates and new files under 500 lines.<br>
<sub><b>For</b>: Contributors to Quickwit&#x27;s Rust distributed search engine for logs and traces</sub><br>
<sub><b>Red lines</b>: No failure-hiding fallbacks in production paths, no weakening tests to mask bugs, no silently accepting unexpected states; new files stay under 500 lines.</sub><br>
<sub><b>Verify with</b>: <code>make test-all</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/quickwit-oss/quickwit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/homer-dashboard/homer"><img src="assets/previews/200137308006.png" width="220" alt="homer-dashboard/homer preview"></a></td>
<td valign="top"><a name="t-200137308006"></a><a href="https://github.com/homer-dashboard/homer"><b>homer-dashboard/homer</b></a><br>
<sub>📄 AGENTS.md · Vue · 8.7 KB · ⭐ 11,802 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Homer&#x27;s Vue structure and requires service cards to build on Generic.vue and the service mixin, sanitize API HTML, and follow dummy-data mock conventions.<br>
<sub><b>For</b>: Contributors adding or changing service cards in a Vue 3 static dashboard</sub><br>
<sub><b>Red lines</b>: No unsanitized v-html for API content; avoid native fetch in cards without justification; do not build headers from proxy config; preserve existing mock data.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint &amp;&amp; pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/homer-dashboard/homer/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/BrasilAPI/BrasilAPI"><img src="assets/previews/200237140949.png" width="220" alt="BrasilAPI/BrasilAPI preview"></a></td>
<td valign="top"><a name="t-200237140949"></a><a href="https://github.com/BrasilAPI/BrasilAPI"><b>BrasilAPI/BrasilAPI</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 6.2 KB · ⭐ 11,767 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Next.js API handlers, services, tests and OpenAPI docs, and requires backward-compatible responses, free public data sources and a scripted merge flow for external PRs.<br>
<sub><b>For</b>: Maintainers of public Next.js APIs that must stay backward compatible</sub><br>
<sub><b>Red lines</b>: No breaking response fields, types, URLs or statuses without a new version; no paid services or own database; no secrets in code; no direct CLI PR merges.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/BrasilAPI/BrasilAPI/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/FluentRead/FluentRead"><img src="assets/previews/200734569425.png" width="220" alt="FluentRead/FluentRead preview"></a></td>
<td valign="top"><a name="t-200734569425"></a><a href="https://github.com/FluentRead/FluentRead"><b>FluentRead/FluentRead</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.9 KB · ⭐ 11,689 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires reusing existing config, messaging, translation broker, provider registry and Shadow UI mounting, with prefixed content-script names and full cleanup on unload.<br>
<sub><b>For</b>: TypeScript browser translation extension contributors targeting Chrome, Edge and Firefox.</sub><br>
<sub><b>Red lines</b>: No unrelated rewrites, unapproved dependency upgrades or version bumps, parallel state or messaging systems, swallowed exceptions or weakened assertions.</sub><br>
<sub><b>Verify with</b>: <code>pnpm verify:dev -- --compile</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/FluentRead/FluentRead/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/bunkerity/bunkerweb"><img src="assets/previews/200203456148.png" width="220" alt="bunkerity/bunkerweb preview"></a></td>
<td valign="top"><a name="t-200203456148"></a><a href="https://github.com/bunkerity/bunkerweb"><b>bunkerity/bunkerweb</b></a><br>
<sub>📄 AGENTS.md · Python · 11.8 KB · ⭐ 11,442 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps BunkerWeb&#x27;s scheduler, API, UI, database, Lua pipeline and plugin layout, and sets pre-commit linting, YAML integration specs and commit conventions.<br>
<sub><b>For</b>: Contributors to an NGINX-based WAF with Python, Lua and Docker components</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: Never commit secrets; never edit or commit the generated installer dist directory.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/bunkerity/bunkerweb/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/voxel51/fiftyone"><img src="assets/previews/200257913595.png" width="220" alt="voxel51/fiftyone preview"></a></td>
<td valign="top"><a name="t-200257913595"></a><a href="https://github.com/voxel51/fiftyone"><b>voxel51/fiftyone</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.5 KB · ⭐ 11,437 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Python core and React app, directs agents to per-area coding standards, requires VOODO for new UI, and notes CI enforces end-to-end event rules.<br>
<sub><b>For</b>: Contributors to a Python and React codebase with per-area coding standards.</sub><br>
<sub><b>Red lines</b>: Do not add Material UI; app and end-to-end coding standards are binding and must be followed.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/voxel51/fiftyone/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/spinabot/brigade"><img src="assets/previews/2001274498048.png" width="220" alt="spinabot/brigade preview"></a></td>
<td valign="top"><a name="t-2001274498048"></a><a href="https://github.com/spinabot/brigade"><b>spinabot/brigade</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 12.8 KB · ⭐ 11,392 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the gateway, agent runtime and dual storage backends, and sets rules for ESM imports, owner-only tool gating, memory origin isolation and pre-PR checks.<br>
<sub><b>For</b>: Contributors and coding agents working on a strict TypeScript ESM multi-agent runtime.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No committed secrets, personal data or local paths; no pnpm; no persona template edits; no co-author trailers; never replace the session stream function.</sub><br>
<sub><b>Verify with</b>: <code>npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/spinabot/brigade/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/dmtrKovalenko/fff"><img src="assets/previews/2001029972503.png" width="220" alt="dmtrKovalenko/fff preview"></a></td>
<td valign="top"><a name="t-2001029972503"></a><a href="https://github.com/dmtrKovalenko/fff"><b>dmtrKovalenko/fff</b></a><br>
<sub>📄 AGENTS.md · Rust · 5.6 KB · ⭐ 11,368 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Rust search core and Neovim Lua UI, forbids breaking top-level APIs, and sets comment, visibility, locking and UI testing rules.<br>
<sub><b>For</b>: Contributors to Rust-backed Neovim plugins with Lua UI and FFI bindings</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No breaking changes to public Rust, Lua, C or Bun APIs; no module or top-of-file comments; no private doc comments; never break core picker navigation.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/dmtrKovalenko/fff/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tui-cs/Terminal.Gui"><img src="assets/previews/200113807330.png" width="220" alt="tui-cs/Terminal.Gui preview"></a></td>
<td valign="top"><a name="t-200113807330"></a><a href="https://github.com/tui-cs/Terminal.Gui"><b>tui-cs/Terminal.Gui</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · C# · 40.6 KB · ⭐ 11,347 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Terminal.Gui&#x27;s source and docs, sets C# style rules such as explicit types and guard clauses, and requires v2 APIs with xUnit v3 test commands.<br>
<sub><b>For</b>: C#/.NET contributors and app builders working with the Terminal.Gui v2 library.</sub><br>
<sub><b>Red lines</b>: No v1 APIs, limited `var` use, no parent/child terminology, no Console.WriteLine, no new tests in Legacy project, no incidental refactoring of fragile code.</sub><br>
<sub><b>Verify with</b>: <code>dotnet restore &amp;&amp; dotnet build --no-restore</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tui-cs/Terminal.Gui/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/tui-cs/Terminal.Gui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/blinkospace/blinko"><img src="assets/previews/200877230294.png" width="220" alt="blinkospace/blinko preview"></a></td>
<td valign="top"><a name="t-200877230294"></a><a href="https://github.com/blinkospace/blinko"><b>blinkospace/blinko</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 4.8 KB · ⭐ 11,323 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the Blinko monorepo&#x27;s frontend, server, Prisma and shared directories, lists Bun commands, and sets patterns for tRPC routes, MobX stores and AI providers.<br>
<sub><b>For</b>: Contributors to a TypeScript React, Express, tRPC, Prisma and Tauri app</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Verify with</b>: <code>bun run build:web</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/blinkospace/blinko/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tambo-ai/tambo"><img src="assets/previews/200815634288.png" width="220" alt="tambo-ai/tambo preview"></a></td>
<td valign="top"><a name="t-200815634288"></a><a href="https://github.com/tambo-ai/tambo"><b>tambo-ai/tambo</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 28.3 KB · ⭐ 11,231 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Turborepo framework and cloud packages, sets TypeScript, React, NestJS and Drizzle boundaries, and requires type, lint, format and test checks.<br>
<sub><b>For</b>: TypeScript Turborepo teams building React SDKs with Next.js, NestJS and Drizzle</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No silent fallbacks, hand-edited or manual migrations, new web API endpoints, internal barrel files, dynamic imports, or unrequested disabling of lint or type errors.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint &amp;&amp; npm run check-types &amp;&amp; npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tambo-ai/tambo/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/tambo-ai/tambo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pocket-id/pocket-id"><img src="assets/previews/200841141075.png" width="220" alt="pocket-id/pocket-id preview"></a></td>
<td valign="top"><a name="t-200841141075"></a><a href="https://github.com/pocket-id/pocket-id"><b>pocket-id/pocket-id</b></a><br>
<sub>📄 AGENTS.md · Go · 12.1 KB · ⭐ 11,201 · 🕒 Rules as of 2026-12-24 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Maps the Go and SvelteKit monorepo, keeps shared UI primitives app-agnostic, and sets migration parity, build tag, generated-file and UI layout rules.<br>
<sub><b>For</b>: Contributors to Pocket ID&#x27;s Go backend, SvelteKit 5 frontend and shared UI package</sub><br>
<sub><b>Red lines</b>: No editing generated i18n or frontend build output, non-English locales, GORM AutoMigrate, non-slog logging, Lucide icons, or app-specific code in the UI package.</sub><br>
<sub><b>Verify with</b>: <code>go test -tags=exclude_frontend,unit ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pocket-id/pocket-id/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/huggingface/chat-ui"><img src="assets/previews/200603085008.png" width="220" alt="huggingface/chat-ui preview"></a></td>
<td valign="top"><a name="t-200603085008"></a><a href="https://github.com/huggingface/chat-ui"><b>huggingface/chat-ui</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 5.1 KB · ⭐ 11,087 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps a SvelteKit chat app&#x27;s directories, text generation flow and database collections, and sets type, lint, format and three-way test conventions.<br>
<sub><b>For</b>: SvelteKit and TypeScript developers building LLM chat apps on OpenAI-compatible APIs</sub><br>
<sub><b>Red lines</b>: ESLint rules disallow the any type and non-null assertions.</sub><br>
<sub><b>Verify with</b>: <code>npm run check &amp;&amp; npm run lint &amp;&amp; npm run test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/huggingface/chat-ui/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/aws/amazon-sagemaker-examples"><img src="assets/previews/200107937815.png" width="220" alt="aws/amazon-sagemaker-examples preview"></a></td>
<td valign="top"><a name="t-200107937815"></a><a href="https://github.com/aws/amazon-sagemaker-examples"><b>aws/amazon-sagemaker-examples</b></a><br>
<sub>📄 AGENTS.md · Jupyter Notebook · 7.9 KB · ⭐ 11,040 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires SageMaker Python SDK v3 code, maps user tasks and v2 patterns to v3 interfaces, and lays out capability folders and notebook conventions.<br>
<sub><b>For</b>: Developers and agents writing SageMaker example notebooks with Python SDK v3.</sub><br>
<sub><b>Red lines</b>: No v2 code or raw AWS clients and CLI unless asked; no hardcoded account or resource identifiers; no interactive input, invented shims, or committed cell outputs.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/aws/amazon-sagemaker-examples/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/go-vgo/robotgo"><img src="assets/previews/20069269563.png" width="220" alt="go-vgo/robotgo preview"></a></td>
<td valign="top"><a name="t-20069269563"></a><a href="https://github.com/go-vgo/robotgo"><b>go-vgo/robotgo</b></a><br>
<sub>📄 AGENTS.md · Go · 16.7 KB · ⭐ 10,921 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps RobotGo&#x27;s Cgo and pure-Go backends by build tag and requires new public APIs be forwarded and implemented, or marked unsupported, across every backend.<br>
<sub><b>For</b>: Go developers maintaining cross-platform desktop automation with Cgo and pure-Go backends</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No vendoring, committing C build artifacts, removing deprecated v1 aliases or adding APIs to them, mass-rewriting old types, or swallowing errors.</sub><br>
<sub><b>Verify with</b>: <code>go vet ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/go-vgo/robotgo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/evershopcommerce/evershop"><img src="assets/previews/200364854508.png" width="220" alt="evershopcommerce/evershop preview"></a></td>
<td valign="top"><a name="t-200364854508"></a><a href="https://github.com/evershopcommerce/evershop"><b>evershopcommerce/evershop</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 17.0 KB · ⭐ 10,601 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps EverShop&#x27;s module conventions, bootstrap-only hook registration and runtime traps, and requires wiki reading and a failing test before bug fixes.<br>
<sub><b>For</b>: Maintainers of the EverShop Express, React SSR, PostgreSQL and GraphQL commerce core.</sub><br>
<sub><b>Red lines</b>: No hook registration after bootstrap, no skipping git hooks or type/lint failures without approval, no full compile while the dev server runs, no soft assertions for known bugs.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/evershopcommerce/evershop/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/droidrun/mobilerun"><img src="assets/previews/200965313467.png" width="220" alt="droidrun/mobilerun preview"></a></td>
<td valign="top"><a name="t-200965313467"></a><a href="https://github.com/droidrun/mobilerun"><b>droidrun/mobilerun</b></a><br>
<sub>📄 AGENTS.md · Python · 9.3 KB · ⭐ 10,481 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps package layers, forbidding shared core from importing agents or features, and sets rules for code placement, device access and approval before paid operations.<br>
<sub><b>For</b>: Python contributors to a mobile device control framework with layered packages</sub><br>
<sub><b>Red lines</b>: No paid smoke tests, cloud resources or LLM calls without approval; never commit or print secrets; no device driver imports, compatibility layers or speculative code.</sub><br>
<sub><b>Verify with</b>: <code>pytest tests/unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/droidrun/mobilerun/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/runcat-dev/RunCat365"><img src="assets/previews/200285618804.png" width="220" alt="runcat-dev/RunCat365 preview"></a></td>
<td valign="top"><a name="t-200285618804"></a><a href="https://github.com/runcat-dev/RunCat365"><b>runcat-dev/RunCat365</b></a><br>
<sub>📄 CLAUDE.md · C# · 3.1 KB · ⭐ 10,388 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps a Windows tray app&#x27;s metric repositories, animation timers and settings, and sets localization, naming, commit, pull request and two-file version bump rules.<br>
<sub><b>For</b>: C# Windows Forms developers working on a localized .NET 9 tray app.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No source code comments, no commits unless asked, no shortened words like img or cnt, no Upper Camel Case for abbreviations such as URL.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/runcat-dev/RunCat365/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/xo/usql"><img src="assets/previews/20083678416.png" width="220" alt="xo/usql preview"></a></td>
<td valign="top"><a name="t-20083678416"></a><a href="https://github.com/xo/usql"><b>xo/usql</b></a><br>
<sub>📄 AGENTS.md · Go · 10.0 KB · ⭐ 10,214 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets usql&#x27;s boundaries: generated files come from gen.go, URL parsing lives in dburl, metadata in dbmeta, and drivers must build with and without tags.<br>
<sub><b>For</b>: Go contributors and coding agents working on usql drivers and code generation</sub><br>
<sub><b>Red lines</b>: No commits or pushes without maintainer approval, hand-edits to generated files, local connection string parsing, new metadata readers, multi-driver build tags, or custom database containers.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/xo/usql/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/usekaneo/kaneo"><img src="assets/previews/200910422636.png" width="220" alt="usekaneo/kaneo preview"></a></td>
<td valign="top"><a name="t-200910422636"></a><a href="https://github.com/usekaneo/kaneo"><b>usekaneo/kaneo</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.4 KB · ⭐ 10,166 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the monorepo&#x27;s API, web, mobile and package boundaries, and sets rules for authorization, realtime events, migrations, OpenAPI updates and self-hosting.<br>
<sub><b>For</b>: TypeScript monorepo contributors building self-hosted Hono and React project management apps.</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No production data or credentials, leaking private data, broad process killing, or unasked commits, pushes, pull requests or releases. Redis must stay optional.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/usekaneo/kaneo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/SeaQL/sea-orm"><img src="assets/previews/200337322967.png" width="220" alt="SeaQL/sea-orm preview"></a></td>
<td valign="top"><a name="t-200337322967"></a><a href="https://github.com/SeaQL/sea-orm"><b>SeaQL/sea-orm</b></a><br>
<sub>📄 AGENTS.md · Rust · 7.2 KB · ⭐ 10,050 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires SeaORM 2.0 entity, relation and query patterns, lists outdated APIs to avoid, and demands a human-removed review banner in README after source edits.<br>
<sub><b>For</b>: Rust developers and agents writing database code with SeaORM 2.0.</sub><br>
<sub><b>Red lines</b>: Never remove the README review banner; mark AI-written comments, docs and changelogs; avoid removed 1.0 APIs, redundant column types on wrapper types, and manual derived-trait impls.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/SeaQL/sea-orm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/StylishThemes/GitHub-Dark"><img src="assets/previews/2001219740.png" width="220" alt="StylishThemes/GitHub-Dark preview"></a></td>
<td valign="top"><a name="t-2001219740"></a><a href="https://github.com/StylishThemes/GitHub-Dark"><b>StylishThemes/GitHub-Dark</b></a><br>
<sub>📄 AGENTS.md · CSS · 0.8 KB · ⭐ 10,028 · 🕒 Rules as of 2026-12-25 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Requires direct editing of the userstyle source, preferring CSS variable overrides, separate per-domain sections for other sites, and passing lint before commits.<br>
<sub><b>For</b>: CSS userstyle maintainers theming GitHub with Make-based lint and release tasks.</sub><br>
<sub><b>Red lines</b>: No hashed GitHub class names, no force pushes to pull request branches; new styles must start at the current version.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/StylishThemes/GitHub-Dark/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/funstory-ai/BabelDOC"><img src="assets/previews/200887914303.png" width="220" alt="funstory-ai/BabelDOC preview"></a></td>
<td valign="top"><a name="t-200887914303"></a><a href="https://github.com/funstory-ai/BabelDOC"><b>funstory-ai/BabelDOC</b></a><br>
<sub>📄 AGENTS.md · Rust · 10.3 KB · ⭐ 10,022 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the Rust core and Python callback shell of a PDF translation engine, covering pipeline order, legacy modules to ignore, verification traps and compatibility quirks.<br>
<sub><b>For</b>: Contributors debugging or changing a Rust and Python PDF translation engine</sub><br>
<sub><b>Runs on</b>: macOS, Windows</sub><br>
<sub><b>Red lines</b>: Do not follow legacy Python modules, treat original glyph geometry as translated layout, drop PDF objects naively in the parser, or infer translation from capture filenames.</sub><br>
<sub><b>Verify with</b>: <code>uv run ruff check .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/funstory-ai/BabelDOC/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/telekom-security/tpotce"><img src="assets/previews/20027275442.png" width="220" alt="telekom-security/tpotce preview"></a></td>
<td valign="top"><a name="t-20027275442"></a><a href="https://github.com/telekom-security/tpotce"><b>telekom-security/tpotce</b></a><br>
<sub>📄 CLAUDE.md · Shell · 5.9 KB · ⭐ 9,901 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the T-Pot honeypot platform&#x27;s orchestrator container, compose editions, log data flow and installer, with image build commands and per-service smoke tests.<br>
<sub><b>For</b>: Contributors to Docker Compose honeypot platforms built with Shell, Ansible and Elastic Stack</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: Keep the root compose file synced with the standard edition; smoke tests need prebuilt images; pipeline test events are real and remain stored.</sub><br>
<sub><b>Verify with</b>: <code>./docker/_tests/run.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/telekom-security/tpotce/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tobymao/sqlglot"><img src="assets/previews/200347277349.png" width="220" alt="tobymao/sqlglot preview"></a></td>
<td valign="top"><a name="t-200347277349"></a><a href="https://github.com/tobymao/sqlglot"><b>tobymao/sqlglot</b></a><br>
<sub>📄 AGENTS.md · Python · 17.5 KB · ⭐ 9,900 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps SQLGlot&#x27;s tokenizer, parser, generator, dialect and optimizer layers, and sets coding patterns for generator methods, expression builders, type checks and dialect tests.<br>
<sub><b>For</b>: Python contributors working on SQL parsers, transpilers or SQLGlot dialects.</sub><br>
<sub><b>Red lines</b>: Only maintainers open pull requests. No license file changes, no suggesting Pratt parsing; avoid typing.Protocol, f-string SQL building and transpile-time NULL checks.</sub><br>
<sub><b>Verify with</b>: <code>make check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tobymao/sqlglot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cloudflare/workerd"><img src="assets/previews/200537085161.png" width="220" alt="cloudflare/workerd preview"></a></td>
<td valign="top"><a name="t-200537085161"></a><a href="https://github.com/cloudflare/workerd"><b>cloudflare/workerd</b></a><br>
<sub>📄 AGENTS.md · C++ · 29.7 KB · ⭐ 9,891 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps workerd&#x27;s source directories, Bazel and just commands, test variants and where to make changes, and sets KJ-over-STL, C++ safety and commenting conventions.<br>
<sub><b>For</b>: C++, Rust and TypeScript contributors to the workerd JavaScript runtime</sub><br>
<sub><b>Red lines</b>: No fixup commits, inline Rust tests or unused includes; prefer KJ over STL types; keep internal JSG objects away from user-overridable functions.</sub><br>
<sub><b>Verify with</b>: <code>bazel build //src/workerd/server:workerd</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cloudflare/workerd/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zuiidea/antd-admin"><img src="assets/previews/20050334710.png" width="220" alt="zuiidea/antd-admin preview"></a></td>
<td valign="top"><a name="t-20050334710"></a><a href="https://github.com/zuiidea/antd-admin"><b>zuiidea/antd-admin</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.9 KB · ⭐ 9,770 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the monorepo&#x27;s two admin templates, docs site and CLI package, delegating coding rules to per-app AGENTS.md files and listing root commands and pre-commit checks.<br>
<sub><b>For</b>: TypeScript pnpm and turbo monorepo contributors working on Vite admin templates</sub><br>
<sub><b>Red lines</b>: Do not run the app-level staged check from the repository root without first changing into that app&#x27;s directory.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zuiidea/antd-admin/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zenstory-ai/oh-story"><img src="assets/previews/2001218208502.png" width="220" alt="zenstory-ai/oh-story preview"></a></td>
<td valign="top"><a name="t-2001218208502"></a><a href="https://github.com/zenstory-ai/oh-story"><b>zenstory-ai/oh-story</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 5.1 KB · ⭐ 9,768 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets skill-suite boundaries: no cross-skill file references, word budgets for loaded documents, single-line frontmatter, synced adapter files, guard scripts and decision notes.<br>
<sub><b>For</b>: Maintainers of multi-agent skill suites mixing Markdown workflows with JavaScript and Python tooling</sub><br>
<sub><b>Red lines</b>: No cross-skill references except browser-cdp, no bare python3 calls in skill docs, no decimal step numbers, no new guards without a reproducible failure.</sub><br>
<sub><b>Verify with</b>: <code>python3 scripts/lint-repo.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zenstory-ai/oh-story/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/prusa3d/PrusaSlicer"><img src="assets/previews/20052882701.png" width="220" alt="prusa3d/PrusaSlicer preview"></a></td>
<td valign="top"><a name="t-20052882701"></a><a href="https://github.com/prusa3d/PrusaSlicer"><b>prusa3d/PrusaSlicer</b></a><br>
<sub>📄 CLAUDE.md · C++ · 8.3 KB · ⭐ 9,602 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps C++ layers (App, Biz, Domain) and library placement, forbids upward dependencies and cycles, and requires plan approval, Catch2 tests and a layer check.<br>
<sub><b>For</b>: C++20 desktop app contributors working in a strictly layered CMake codebase</sub><br>
<sub><b>Red lines</b>: No upward dependencies or new cycles, no drive-by refactors, no weakened assertions, no touching the old GUI tree, no unapproved core class growth or AI attribution.</sub><br>
<sub><b>Verify with</b>: <code>python3 tools/check_layers.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/prusa3d/PrusaSlicer/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mediago-dev/mediago"><img src="assets/previews/200334485392.png" width="220" alt="mediago-dev/mediago preview"></a></td>
<td valign="top"><a name="t-200334485392"></a><a href="https://github.com/mediago-dev/mediago"><b>mediago-dev/mediago</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 8.9 KB · ⭐ 9,482 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a pnpm/turborepo monorepo of Go core, Electron, React UI and extensions, placing automation in packages/tooling and keeping planning files out of docs/.<br>
<sub><b>For</b>: Teams building Electron and self-hosted web apps on a shared Go backend</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No app-local scripts directories; no agent plans or notes under docs/; no default cursor on enabled controls; no automated test suites are maintained.</sub><br>
<sub><b>Verify with</b>: <code>one check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mediago-dev/mediago/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/mediago-dev/mediago/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nhost/nhost"><img src="assets/previews/200337414495.png" width="220" alt="nhost/nhost preview"></a></td>
<td valign="top"><a name="t-200337414495"></a><a href="https://github.com/nhost/nhost"><b>nhost/nhost</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 12.3 KB · ⭐ 9,419 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Go and TypeScript monorepo&#x27;s services, SDK, dashboard and templates, and requires language-specific design rules and prose lint checks after edits.<br>
<sub><b>For</b>: Contributors to a Go and TypeScript monorepo using Nix, pnpm and Turbo</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No npm or yarn, no export_test.go files, no linter configs inside templates, no generic self-hosted runner labels, no moving PR refs in gated CI jobs.</sub><br>
<sub><b>Verify with</b>: <code>pnpm check:changed</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nhost/nhost/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/lollipopkit/ServerBox"><img src="assets/previews/200405856817.png" width="220" alt="lollipopkit/ServerBox preview"></a></td>
<td valign="top"><a name="t-200405856817"></a><a href="https://github.com/lollipopkit/ServerBox"><b>lollipopkit/ServerBox</b></a><br>
<sub>📄 CLAUDE.md · Dart · 26.7 KB · ⭐ 9,389 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps the Flutter/Rust workspace, requiring server commands and parsing in Rust, all dialing through a route layer, and typed rather than string-matched errors.<br>
<sub><b>For</b>: Flutter and Rust monorepo developers building server management apps with FFI.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No code formatters, error-string matching, hand-edited generated files, second app instance, FRB integrate command, force pushes, or bare Material page routes.</sub><br>
<sub><b>Verify with</b>: <code>flutter test --timeout 30s</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/lollipopkit/ServerBox/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/webstudio-is/webstudio"><img src="assets/previews/200469267771.png" width="220" alt="webstudio-is/webstudio preview"></a></td>
<td valign="top"><a name="t-200469267771"></a><a href="https://github.com/webstudio-is/webstudio"><b>webstudio-is/webstudio</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.3 KB · ⭐ 9,259 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires tRPC for internal JSON APIs, limiting REST to file byte transfer and established external HTTP contracts such as OAuth callbacks and webhooks.<br>
<sub><b>For</b>: TypeScript contributors adding API endpoints to Webstudio&#x27;s Builder, CLI, dashboard or services.</sub><br>
<sub><b>Red lines</b>: No new REST or Remix routes or internal callers for JSON operations; existing REST contracts are preserved but not expanded; new REST exceptions need justification in review.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/webstudio-is/webstudio/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/CoreBunch/Instatic"><img src="assets/previews/2001225753223.png" width="220" alt="CoreBunch/Instatic preview"></a></td>
<td valign="top"><a name="t-2001225753223"></a><a href="https://github.com/CoreBunch/Instatic"><b>CoreBunch/Instatic</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 38.2 KB · ⭐ 9,233 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Bun CMS&#x27;s layers and sets boundaries: additive-only database migrations, a stable plugin SDK tier, TypeBox validation, banned dependencies and architecture gate tests.<br>
<sub><b>For</b>: Contributors to a self-hosted Bun, React 19 and TypeScript CMS with plugins</sub><br>
<sub><b>Red lines</b>: No direct pushes to main, destructive or edited migrations, breaking Stable plugin APIs, zod, immer, provider AI SDKs, Tailwind, or manual memoization outside listed exceptions.</sub><br>
<sub><b>Verify with</b>: <code>bun run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/CoreBunch/Instatic/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/firezone/firezone"><img src="assets/previews/200257787813.png" width="220" alt="firezone/firezone preview"></a></td>
<td valign="top"><a name="t-200257787813"></a><a href="https://github.com/firezone/firezone"><b>firezone/firezone</b></a><br>
<sub>📄 CLAUDE.md · Elixir · 3.3 KB · ⭐ 9,231 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Rust data plane and Elixir control plane, including connlib&#x27;s threads, and sets review, comment and Conventional Commit pull request rules.<br>
<sub><b>For</b>: Contributors to a Rust and Elixir zero-trust VPN built on WireGuard</sub><br>
<sub><b>Red lines</b>: No PR titles over 64 characters, test plans or session links in descriptions, or comments about past code. Install declared tools only through mise.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/firezone/firezone/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/open-circle/valibot"><img src="assets/previews/200663456281.png" width="220" alt="open-circle/valibot preview"></a></td>
<td valign="top"><a name="t-200663456281"></a><a href="https://github.com/open-circle/valibot"><b>open-circle/valibot</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.4 KB · ⭐ 9,189 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Valibot monorepo and core library folders, and requires ESM .ts imports, JSDoc on exports, and linting and formatting of changed files.<br>
<sub><b>For</b>: Contributors to Valibot, a zero-dependency TypeScript schema validation monorepo using pnpm</sub><br>
<sub><b>Red lines</b>: Documentation must not diverge from the library source; the core library keeps zero runtime dependencies.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/open-circle/valibot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jonobr1/two.js"><img src="assets/previews/2005694937.png" width="220" alt="jonobr1/two.js preview"></a></td>
<td valign="top"><a name="t-2005694937"></a><a href="https://github.com/jonobr1/two.js"><b>jonobr1/two.js</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 8.0 KB · ⭐ 9,174 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Two.js renderers, shapes, effects and utilities, requires handwritten .d.ts files beside sources, and sets build and lint gates before commits.<br>
<sub><b>For</b>: Contributors to a JavaScript 2D graphics library with SVG, Canvas and WebGL renderers.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: Avoid function-based iterators and needless allocations in per-frame code, avoid anonymous event handlers, and modify renderers with caution.</sub><br>
<sub><b>Verify with</b>: <code>npm run build &amp;&amp; npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jonobr1/two.js/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tryatlas/atlas"><img src="assets/previews/2001238992253.png" width="220" alt="tryatlas/atlas preview"></a></td>
<td valign="top"><a name="t-2001238992253"></a><a href="https://github.com/tryatlas/atlas"><b>tryatlas/atlas</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 23.7 KB · ⭐ 9,050 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps silent-failure invariants in a Tauri app: IPC contract tests, an engine crate quarantine, design-system ratchet, store boundaries, plus tiered commit and PR gates.<br>
<sub><b>For</b>: Tauri 2, React 19 and Rust desktop teams with cargo workspaces</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No agent attribution in commits, no hand edits to copied theme files, no invoke from components, no new top-level dependencies without discussion, PRs target dev.</sub><br>
<sub><b>Verify with</b>: <code>bun run lint &amp;&amp; bun run typecheck &amp;&amp; bun run test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tryatlas/atlas/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OneDragon-Anything/ZenlessZoneZero-OneDragon"><img src="assets/previews/200811824730.png" width="220" alt="OneDragon-Anything/ZenlessZoneZero-OneDragon preview"></a></td>
<td valign="top"><a name="t-200811824730"></a><a href="https://github.com/OneDragon-Anything/ZenlessZoneZero-OneDragon"><b>OneDragon-Anything/ZenlessZoneZero-OneDragon</b></a><br>
<sub>📄 AGENTS.md · Python · 37.4 KB · ⭐ 8,965 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps framework and game packages and sets rules for Operation nodes, screen profiles, coordinates, tests without side effects, and paired-repository pull requests.<br>
<sub><b>For</b>: Python developers building Windows game automation with PySide6 and screen recognition</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No unrequested commits, pushes or resets; no bulk staging, relative imports, shared packages importing game code, source-scanning tests, or whole-source lint runs.</sub><br>
<sub><b>Verify with</b>: <code>uv run --env-file .env pytest zzz-od-test/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OneDragon-Anything/ZenlessZoneZero-OneDragon/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/agegr/pi-web"><img src="assets/previews/2001188718672.png" width="220" alt="agegr/pi-web preview"></a></td>
<td valign="top"><a name="t-2001188718672"></a><a href="https://github.com/agegr/pi-web"><b>agegr/pi-web</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 16.7 KB · ⭐ 8,865 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps each feature area to its files and required design notes, keeps extensions behaving as in the pi CLI, and freezes the demo folder.<br>
<sub><b>For</b>: Contributors to a TypeScript Next.js web client for the pi agent</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No Next production build during development, no webpack fallback, no web-only extension API additions beyond one stated exception, and no demo syncing.</sub><br>
<sub><b>Verify with</b>: <code>npm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/agegr/pi-web/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/fluxcd/flux2"><img src="assets/previews/200258469100.png" width="220" alt="fluxcd/flux2 preview"></a></td>
<td valign="top"><a name="t-200258469100"></a><a href="https://github.com/fluxcd/flux2"><b>fluxcd/flux2</b></a><br>
<sub>📄 AGENTS.md · Go · 13.4 KB · ⭐ 8,864 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Flux CLI&#x27;s package layout, command adapter pattern and embedded manifest pipeline, and sets test gates, security checks and commit rules.<br>
<sub><b>For</b>: Go contributors to the Flux CLI working with AI coding assistants</sub><br>
<sub><b>Red lines</b>: No agent sign-off or co-author trailers, breaking CLI changes, hand-edited generated manifests, secrets in output, panics, shelling out for git, helm or kustomize, or merging main.</sub><br>
<sub><b>Verify with</b>: <code>make tidy fmt vet &amp;&amp; make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/fluxcd/flux2/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/egoist/mygo"><img src="assets/previews/2001389416650.png" width="220" alt="egoist/mygo preview"></a></td>
<td valign="top"><a name="t-2001389416650"></a><a href="https://github.com/egoist/mygo"><b>egoist/mygo</b></a><br>
<sub>📄 AGENTS.md · Go · 17.7 KB · ⭐ 8,810 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids cgo outside mobile glue, routes new behavior through the core package before platform backends, and requires cross-platform build, vet and timing-independent tests.<br>
<sub><b>For</b>: Contributors to a Go desktop and mobile app framework with webview or native UI</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No cgo except mobile linking; no Bun at app runtime; no CI-skip markers in commit messages; no wall-clock-dependent tests; never commit CLI binaries.</sub><br>
<sub><b>Verify with</b>: <code>go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/egoist/mygo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/NomaDamas/k-skill"><img src="assets/previews/2001190815318.png" width="220" alt="NomaDamas/k-skill preview"></a></td>
<td valign="top"><a name="t-2001190815318"></a><a href="https://github.com/NomaDamas/k-skill"><b>NomaDamas/k-skill</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · JavaScript · 16.3 KB · ⭐ 8,757 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps skill source files versus generated stubs, sets API-key-only proxy inclusion, release automation via Changesets, and approval before irreversible actions.<br>
<sub><b>For</b>: Maintainers of JavaScript agent-skill monorepos with npm workspaces and a shared API proxy</sub><br>
<sub><b>Red lines</b>: No hand-editing generated SKILL.md files, no tests pinning versions or changeset files, no bypassing CAPTCHA or identity checks, no plaintext credentials in Dolshoi mode.</sub><br>
<sub><b>Verify with</b>: <code>npm run ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/NomaDamas/k-skill/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/NomaDamas/k-skill/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/withastro/flue"><img src="assets/previews/2001152451571.png" width="220" alt="withastro/flue preview"></a></td>
<td valign="top"><a name="t-2001152451571"></a><a href="https://github.com/withastro/flue"><b>withastro/flue</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 10.5 KB · ⭐ 8,750 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires following Pi&#x27;s APIs, types and vocabulary, a two-tier error model, a small behavior-focused test suite, and a passing full repository check.<br>
<sub><b>For</b>: Contributors to a TypeScript agent framework monorepo built on Pi</sub><br>
<sub><b>Red lines</b>: No Flue names for Pi concepts, no tests duplicating Pi or type guarantees, no asserting error message text, avoid broad mocking. Pull requests are not accepted.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/withastro/flue/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/openshift/origin"><img src="assets/previews/20022442668.png" width="220" alt="openshift/origin preview"></a></td>
<td valign="top"><a name="t-20022442668"></a><a href="https://github.com/openshift/origin"><b>openshift/origin</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Go · 15.7 KB · ⭐ 8,696 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the openshift-tests binary&#x27;s e2e, monitor, disruption and extension directories, with build and verify commands and a shrink-only retry allowlist.<br>
<sub><b>For</b>: Go contributors to OpenShift&#x27;s end-to-end test orchestrator and Ginkgo suites</sub><br>
<sub><b>Red lines</b>: Never add tests to the retry allowlist; do not hand-edit APM-generated files or command copies; register new e2e packages in include.go.</sub><br>
<sub><b>Verify with</b>: <code>go test ./pkg/...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/openshift/origin/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/openshift/origin/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/plastic-labs/honcho"><img src="assets/previews/200689777286.png" width="220" alt="plastic-labs/honcho preview"></a></td>
<td valign="top"><a name="t-200689777286"></a><a href="https://github.com/plastic-labs/honcho"><b>plastic-labs/honcho</b></a><br>
<sub>📄 CLAUDE.md · Python · 54.1 KB · ⭐ 8,597 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps Honcho&#x27;s API and background pipeline, and sets rules for database sessions, tenant isolation, lock ordering to avoid deadlocks, and keeping private references out.<br>
<sub><b>For</b>: Contributors to a Python FastAPI, Postgres memory server with optional multi-tenancy</sub><br>
<sub><b>Red lines</b>: No private references in this public repo; no DB sessions held across external calls; no writes through read-only sessions; only maintainers open pull requests.</sub><br>
<sub><b>Verify with</b>: <code>uv run ruff check src/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/plastic-labs/honcho/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Sylius/Sylius"><img src="assets/previews/2002717549.png" width="220" alt="Sylius/Sylius preview"></a></td>
<td valign="top"><a name="t-2002717549"></a><a href="https://github.com/Sylius/Sylius"><b>Sylius/Sylius</b></a><br>
<sub>📄 AGENTS.md · PHP · 6.5 KB · ⭐ 8,587 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Sylius bundle, component and test locations, requires paired MySQL and PostgreSQL migrations, and keeps interface changes backward compatible.<br>
<sub><b>For</b>: PHP/Symfony developers contributing to the Sylius e-commerce framework</sub><br>
<sub><b>Red lines</b>: No breaking interface signatures without deprecation, no deprecated features, no hardcoded template text, no plain CSS files; Components must not depend on Symfony.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Sylius/Sylius/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/schachmat/wego"><img src="assets/previews/20026971815.png" width="220" alt="schachmat/wego preview"></a></td>
<td valign="top"><a name="t-20026971815"></a><a href="https://github.com/schachmat/wego"><b>schachmat/wego</b></a><br>
<sub>📄 AGENTS.md · Go · 11.8 KB · ⭐ 8,587 · 🕒 Rules as of 2026-12-25 · ⚖️ ISC (commercial use generally allowed)</sub><br>
Maps the plugin registry of backends and frontends, fixes canonical weather units, requires icons for every weather code, and forbids new Go dependencies.<br>
<sub><b>For</b>: Contributors adding weather backends or output frontends to a Go terminal client</sub><br>
<sub><b>Red lines</b>: No new Go modules; new backends need a free tier; tests must not call live weather APIs; redact API keys in logs and errors.</sub><br>
<sub><b>Verify with</b>: <code>go test -v -race -cover ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/schachmat/wego/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/six2dez/reconftw"><img src="assets/previews/200325671936.png" width="220" alt="six2dez/reconftw preview"></a></td>
<td valign="top"><a name="t-200325671936"></a><a href="https://github.com/six2dez/reconftw"><b>six2dez/reconftw</b></a><br>
<sub>📄 CLAUDE.md · Shell · 28.1 KB · ⭐ 8,492 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Bash modules, libraries and sourcing order, and sets conventions for function lifecycle, checkpoints, tool wrapping, secret redaction and a stable output tree.<br>
<sub><b>For</b>: Contributors to a Bash reconnaissance framework orchestrating many external security tools.</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: Do not rename output directories or files. Register secrets before logging them. No BSD userland tools on macOS. Route tool calls through the shared command wrapper.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/six2dez/reconftw/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nxtrace/NTrace-core"><img src="assets/previews/200491101744.png" width="220" alt="nxtrace/NTrace-core preview"></a></td>
<td valign="top"><a name="t-200491101744"></a><a href="https://github.com/nxtrace/NTrace-core"><b>nxtrace/NTrace-core</b></a><br>
<sub>📄 AGENTS.md · Go · 32.4 KB · ⭐ 8,446 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps NextTrace&#x27;s CLI, MTR engine, Web and MCP layers, records platform-specific probing behavior, and requires Conventional Commits with PRs targeting the NTrace-dev repository.<br>
<sub><b>For</b>: Contributors to a Go network-diagnostics tool handling traceroute, MTR and cross-platform sockets</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: No pull requests directly to NTrace-core, no vague commit subjects, no unprotected force pushes, no URL query tokens for deploy authentication.</sub><br>
<sub><b>Verify with</b>: <code>go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nxtrace/NTrace-core/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/podman-desktop/podman-desktop"><img src="assets/previews/200465844859.png" width="220" alt="podman-desktop/podman-desktop preview"></a></td>
<td valign="top"><a name="t-200465844859"></a><a href="https://github.com/podman-desktop/podman-desktop"><b>podman-desktop/podman-desktop</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.8 KB · ⭐ 8,295 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Electron monorepo&#x27;s process packages and requires IPC, preload bridge and extension API boundaries, plus unit tests for new features.<br>
<sub><b>For</b>: Contributors to an Electron, Svelte and TypeScript pnpm monorepo with extensions</sub><br>
<sub><b>Red lines</b>: No bypassing the preload bridge, no direct Electron access from extensions, no pull requests unless the developer asks, one concern per pull request.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/podman-desktop/podman-desktop/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/devlikeapro/waha"><img src="assets/previews/200305646330.png" width="220" alt="devlikeapro/waha preview"></a></td>
<td valign="top"><a name="t-200305646330"></a><a href="https://github.com/devlikeapro/waha"><b>devlikeapro/waha</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.4 KB · ⭐ 8,157 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps Core and Plus source boundaries, forbids Plus references in Core, and sets NestJS coding, DTO validation, MCP tool and commit prefix rules.<br>
<sub><b>For</b>: TypeScript NestJS developers extending a multi-engine WhatsApp HTTP API with two editions</sub><br>
<sub><b>Red lines</b>: No Plus references in Core; no object shorthand, awaits inside ternaries or nullish fallbacks, or decorative comment blocks; ask before adding MCP tools.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/devlikeapro/waha/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/anomalyco/models.dev"><img src="assets/previews/200996360053.png" width="220" alt="anomalyco/models.dev preview"></a></td>
<td valign="top"><a name="t-200996360053"></a><a href="https://github.com/anomalyco/models.dev"><b>anomalyco/models.dev</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 33.0 KB · ⭐ 8,089 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps where lab model and provider TOML files live, how they inherit, and requires validation plus v1 API backward-compatibility checks after catalog changes.<br>
<sub><b>For</b>: Contributors adding or maintaining AI models and providers in a TOML catalog</sub><br>
<sub><b>Red lines</b>: No breaking the published v1 API or schema; no id fields or unknown keys; no restated base values; no unsourced values or restricted-access models.</sub><br>
<sub><b>Verify with</b>: <code>bun validate</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/anomalyco/models.dev/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/dequelabs/axe-core"><img src="assets/previews/20037205440.png" width="220" alt="dequelabs/axe-core preview"></a></td>
<td valign="top"><a name="t-20037205440"></a><a href="https://github.com/dequelabs/axe-core"><b>dequelabs/axe-core</b></a><br>
<sub>📄 AGENTS.md · HTML · 8.3 KB · ⭐ 8,072 · 🕒 Rules as of 2026-12-24 · ⚖️ MPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps directory import boundaries for axe-core&#x27;s utils, commons, checks and rules, and requires pnpm formatting, linting, tests and Angular-style commits.<br>
<sub><b>For</b>: Contributors writing JavaScript accessibility rules and checks in axe-core</sub><br>
<sub><b>Red lines</b>: No Corepack, commons imports from core utilities, hardcoded ARIA or HTML lists, committed console logs, or AI translations lacking native-speaking accessibility expert review.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/dequelabs/axe-core/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/eternityspring/shuohao-skills"><img src="assets/previews/2001325096132.png" width="220" alt="eternityspring/shuohao-skills preview"></a></td>
<td valign="top"><a name="t-2001325096132"></a><a href="https://github.com/eternityspring/shuohao-skills"><b>eternityspring/shuohao-skills</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 1.4 KB · ⭐ 7,978 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires each skill to be self-contained with its own sample data, story settled before storyboarding, and Chinese copy avoiding single-character words.<br>
<sub><b>For</b>: Maintainers of Chinese-language agent skill collections, especially storyboard-style skills.</sub><br>
<sub><b>Red lines</b>: No third-party skill dependencies, borrowed sibling samples, committed rendered reports, or unprompted proposals to extend failure-gate logging to other skills.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/eternityspring/shuohao-skills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/htdt/godogen"><img src="assets/previews/2001151667698.png" width="220" alt="htdt/godogen preview"></a></td>
<td valign="top"><a name="t-2001151667698"></a><a href="https://github.com/htdt/godogen"><b>htdt/godogen</b></a><br>
<sub>📄 AGENTS.md · Python · 2.1 KB · ⭐ 7,869 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the two skill directories and restricts skill placement, frontmatter fields, relative file references, version pinning and duplication of companion-repository docs.<br>
<sub><b>For</b>: Maintainers of cross-agent skills for game engines and asset generation</sub><br>
<sub><b>Red lines</b>: No skill copies under host-specific folders, no host-specific frontmatter, no versions pinned from memory, no copying companion-repo instructions, no obvious guidance.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/htdt/godogen/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/predis/predis"><img src="assets/previews/200364315.png" width="220" alt="predis/predis preview"></a></td>
<td valign="top"><a name="t-200364315"></a><a href="https://github.com/predis/predis"><b>predis/predis</b></a><br>
<sub>📄 AGENTS.md · PHP · 1.6 KB · ⭐ 7,781 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the files to update when adding a Redis command: implementation, client interfaces, cluster and replication strategies, tests, and changelog.<br>
<sub><b>For</b>: PHP contributors adding Redis commands to the Predis client library</sub><br>
<sub><b>Red lines</b>: Prefix only keys, not other arguments; run connected tests only against a disposable Redis instance.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/predis/predis/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/evrone/go-clean-template"><img src="assets/previews/200330616364.png" width="220" alt="evrone/go-clean-template preview"></a></td>
<td valign="top"><a name="t-200330616364"></a><a href="https://github.com/evrone/go-clean-template"><b>evrone/go-clean-template</b></a><br>
<sub>📄 CLAUDE.md · Go · 15.8 KB · ⭐ 7,740 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Go clean-architecture layers, inward-only dependencies, a shared handler sequence across four transports, and Makefile-only format, lint and test gates.<br>
<sub><b>For</b>: Go services exposing REST, gRPC and message-queue RPC from one use-case layer.</sub><br>
<sub><b>Red lines</b>: No outer-layer imports from inner layers, no hand edits to generated files, no package-level state, no ORM or concatenated SQL, no updating only one README.</sub><br>
<sub><b>Verify with</b>: <code>make format &amp;&amp; make linter-golangci &amp;&amp; make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/evrone/go-clean-template/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mnfst/llm-gateway"><img src="assets/previews/200542185751.png" width="220" alt="mnfst/llm-gateway preview"></a></td>
<td valign="top"><a name="t-200542185751"></a><a href="https://github.com/mnfst/llm-gateway"><b>mnfst/llm-gateway</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 146.5 KB · ⭐ 7,723 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a monorepo LLM gateway&#x27;s backend, frontend, shared and CLI packages, requiring one service layer across dashboard, CLI and MCP, and fresh databases per dev session.<br>
<sub><b>For</b>: NestJS and SolidJS monorepo developers working on a self-hosted LLM gateway</sub><br>
<sub><b>Red lines</b>: No per-surface logic forks, no promotion of other Manifest products, no OpenClaw-only framing, no new repo-root files unless a tool requires them.</sub><br>
<sub><b>Verify with</b>: <code>npm test --workspace=packages/backend</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mnfst/llm-gateway/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/shiaho777/web-to-app"><img src="assets/previews/2001104341840.png" width="220" alt="shiaho777/web-to-app preview"></a></td>
<td valign="top"><a name="t-2001104341840"></a><a href="https://github.com/shiaho777/web-to-app"><b>shiaho777/web-to-app</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 45.7 KB · ⭐ 7,662 · 🕒 Rules as of 2026-12-25 · ⚖️ Unlicense (commercial use generally allowed)</sub><br>
Maps how host app code syncs into the APK shell template, requiring config changes to flow through export to runtime, with ten-language inline strings and delivery rules.<br>
<sub><b>For</b>: Kotlin Android developers maintaining an app builder that generates APKs</sub><br>
<sub><b>Runs on</b>: Android</sub><br>
<sub><b>Red lines</b>: No code comments, no string resources for user-visible text, no second shell template, no committed secrets or keystores, no commits outside local main.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/shiaho777/web-to-app/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tokio-rs/topcoat"><img src="assets/previews/2001200534650.png" width="220" alt="tokio-rs/topcoat preview"></a></td>
<td valign="top"><a name="t-2001200534650"></a><a href="https://github.com/tokio-rs/topcoat"><b>tokio-rs/topcoat</b></a><br>
<sub>📄 AGENTS.md · Rust · 0.5 KB · ⭐ 7,637 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids unsafe code, requires Rust and JavaScript parity for runtime expressions, and directs agents to read and maintain llms.txt guidance when changing features.<br>
<sub><b>For</b>: Contributors to Topcoat, a Rust project with macros and a JavaScript runtime.</sub><br>
<sub><b>Red lines</b>: No unsafe code. Runtime expressions must not behave differently between Rust and JavaScript.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tokio-rs/topcoat/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/imaNNeo/fl_chart"><img src="assets/previews/200186255460.png" width="220" alt="imaNNeo/fl_chart preview"></a></td>
<td valign="top"><a name="t-200186255460"></a><a href="https://github.com/imaNNeo/fl_chart"><b>imaNNeo/fl_chart</b></a><br>
<sub>📄 CLAUDE.md · Dart · 5.1 KB · ⭐ 7,598 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the per-chart file layout and class hierarchy, routes all drawing through CanvasWrapper, requires lerp methods on data models, and sets test and docs checks.<br>
<sub><b>For</b>: Contributors to a Flutter chart library written in Dart.</sub><br>
<sub><b>Red lines</b>: No hand edits to generated API doc tables or api.json; no hardcoded fallback text styles in painters; PR titles must follow Conventional Commits.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/imaNNeo/fl_chart/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/TraderAlice/OpenAlice"><img src="assets/previews/2001161025758.png" width="220" alt="TraderAlice/OpenAlice preview"></a></td>
<td valign="top"><a name="t-2001161025758"></a><a href="https://github.com/TraderAlice/OpenAlice"><b>TraderAlice/OpenAlice</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 3.3 KB · ⭐ 7,596 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets boundaries between Alice and the UTA trading process, project state isolation, PR delivery to dev, and test and typecheck gates.<br>
<sub><b>For</b>: TypeScript developers and agents working on a local AI trading workspace.</sub><br>
<sub><b>Red lines</b>: No in-process model loop, no secrets in tracked files or logs, no force pushes or deletion of dev or master, no unrequested architecture docs.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test:changed</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/TraderAlice/OpenAlice/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/labring/laf"><img src="assets/previews/200345325717.png" width="220" alt="labring/laf preview"></a></td>
<td valign="top"><a name="t-200345325717"></a><a href="https://github.com/labring/laf"><b>labring/laf</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 9.3 KB · ⭐ 7,531 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the Lerna monorepo&#x27;s NestJS server, Node.js runtime, React console and packages, with per-workspace build, lint and test commands and steps for adding features.<br>
<sub><b>For</b>: TypeScript developers extending a Kubernetes-based serverless platform with NestJS and React</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/labring/laf/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/648540858/wvp-GB28181-pro"><img src="assets/previews/200312830970.png" width="220" alt="648540858/wvp-GB28181-pro preview"></a></td>
<td valign="top"><a name="t-200312830970"></a><a href="https://github.com/648540858/wvp-GB28181-pro"><b>648540858/wvp-GB28181-pro</b></a><br>
<sub>📄 AGENTS.md · Java · 3.3 KB · ⭐ 7,489 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the GB28181/JT1078 backend modules, three-layer runtime state, SIP session cleanup path, MyBatis parameter binding, and JDK 21 build and test caveats.<br>
<sub><b>For</b>: Java 21 Spring Boot and Vue 2 developers working on video surveillance signaling.</sub><br>
<sub><b>Red lines</b>: No string-built SQL, no new BYE bypasses, no sensitive data in logs or APIs, no committing build outputs or private application configs.</sub><br>
<sub><b>Verify with</b>: <code>mvn -q -DskipTests compile</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/648540858/wvp-GB28181-pro/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Blazity/next-enterprise"><img src="assets/previews/200630874227.png" width="220" alt="Blazity/next-enterprise preview"></a></td>
<td valign="top"><a name="t-200630874227"></a><a href="https://github.com/Blazity/next-enterprise"><b>Blazity/next-enterprise</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 3.4 KB · ⭐ 7,471 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Next.js route, feature and shared-module boundaries, routes changes to topic guides, and requires lint, formatting, typecheck, test and build checks before review.<br>
<sub><b>For</b>: Next.js teams using pnpm who want feature-based structure and pre-review gates.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: Shared components and lib must not import features; components must not hold service paths, payloads or cache keys; lint allows zero warnings.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint &amp;&amp; pnpm typecheck &amp;&amp; pnpm test --run</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Blazity/next-enterprise/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Kiranism/next-shadcn-dashboard-starter"><img src="assets/previews/200713376647.png" width="220" alt="Kiranism/next-shadcn-dashboard-starter preview"></a></td>
<td valign="top"><a name="t-200713376647"></a><a href="https://github.com/Kiranism/next-shadcn-dashboard-starter"><b>Kiranism/next-shadcn-dashboard-starter</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 37.8 KB · ⭐ 7,409 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a feature-based Next.js dashboard, separating server-only data access, route handlers, browser services and React Query definitions, with lint rules against raw colors.<br>
<sub><b>For</b>: Next.js, shadcn/ui and TanStack Query teams building SaaS admin dashboards with Clerk</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No direct Tabler icon imports, raw palette colors, callbacks in shared mutation options, Server Actions as query functions, or tokens in browser code.</sub><br>
<sub><b>Verify with</b>: <code>bun run lint &amp;&amp; bun run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Kiranism/next-shadcn-dashboard-starter/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/Kiranism/next-shadcn-dashboard-starter/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jbaysolutions/vue-grid-layout"><img src="assets/previews/20061133599.png" width="220" alt="jbaysolutions/vue-grid-layout preview"></a></td>
<td valign="top"><a name="t-20061133599"></a><a href="https://github.com/jbaysolutions/vue-grid-layout"><b>jbaysolutions/vue-grid-layout</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 10.7 KB · ⭐ 7,394 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Vue 2 grid layout library, its private event-bus communication, listener teardown, backward-compatible public API, and lint and Jest gates.<br>
<sub><b>For</b>: Contributors to a Vue 2 drag-and-resize component library.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No Vue 3 APIs, hand-edited build output, breaking public API changes, async/await in tests, or use of one named MCP skill server.</sub><br>
<sub><b>Verify with</b>: <code>yarn lint &amp;&amp; yarn test:unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jbaysolutions/vue-grid-layout/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pyrefly-org/pyrefly"><img src="assets/previews/200935685654.png" width="220" alt="pyrefly-org/pyrefly preview"></a></td>
<td valign="top"><a name="t-200935685654"></a><a href="https://github.com/pyrefly-org/pyrefly"><b>pyrefly-org/pyrefly</b></a><br>
<sub>📄 AGENTS.md · Rust · 14.4 KB · ⭐ 7,306 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps Pyrefly&#x27;s Rust directories across export, binding and solving phases, and sets import, visibility, testing and pre-commit lint rules.<br>
<sub><b>For</b>: Contributors to Pyrefly, a Rust Python type checker and language server</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No hand-editing conformance tests, glob or super imports (except inline tests), silent fallbacks for unreachable states, or cargo in Meta-internal checkouts.</sub><br>
<sub><b>Verify with</b>: <code>./test.py --no-test --no-tensor-shapes --no-conformance --no-jsonschema --no-extension</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pyrefly-org/pyrefly/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/enricoros/big-AGI"><img src="assets/previews/200615928156.png" width="220" alt="enricoros/big-AGI preview"></a></td>
<td valign="top"><a name="t-200615928156"></a><a href="https://github.com/enricoros/big-AGI"><b>enricoros/big-AGI</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 11.8 KB · ⭐ 7,190 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps the Next.js app&#x27;s directories, AI streaming and storage subsystems, and sets rules for branch rebasing, persisted data changes and type-check gates.<br>
<sub><b>For</b>: TypeScript Next.js chat app contributors juggling public and private branches</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No killing running dev servers, pushing to the public remote, stashing, merging dev with main, exposing API keys, or lowering browser targets.</sub><br>
<sub><b>Verify with</b>: <code>npm run tscheck &amp;&amp; npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/enricoros/big-AGI/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/epoko77-ai/im-not-ai"><img src="assets/previews/2001220000506.png" width="220" alt="epoko77-ai/im-not-ai preview"></a></td>
<td valign="top"><a name="t-2001220000506"></a><a href="https://github.com/epoko77-ai/im-not-ai"><b>epoko77-ai/im-not-ai</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 20.9 KB · ⭐ 7,182 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a three-route Korean text-rewriting pipeline, its agents, directories and deterministic verification gates, and forbids altering facts, figures, names or quotations.<br>
<sub><b>For</b>: Contributors to Python-based Korean text-editing skills for Claude Code, Codex or Gemini</sub><br>
<sub><b>Red lines</b>: No changes to numbers, proper nouns or quoted text; no new claims or omissions; no watermark-removal feature; halt rewrites changing over 50%.</sub><br>
<sub><b>Verify with</b>: <code>pytest tests/ -v</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/epoko77-ai/im-not-ai/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/epoko77-ai/im-not-ai/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nuxt/ui"><img src="assets/previews/200428329515.png" width="220" alt="nuxt/ui preview"></a></td>
<td valign="top"><a name="t-200428329515"></a><a href="https://github.com/nuxt/ui"><b>nuxt/ui</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 8.6 KB · ⭐ 7,170 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps component, theme, test and docs directories, sets Vue component and theming conventions, and requires build changes be checked against both Nuxt and Vue adapters.<br>
<sub><b>For</b>: Contributors to a Vue and Nuxt component library using Tailwind Variants</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No raw Tailwind palette colors or physical left/right utilities; only the two entry files resolve paths from module URLs; reviewers must not flag docs Soon badges.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nuxt/ui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/luolangaga/tubatools"><img src="assets/previews/2001248769131.png" width="220" alt="luolangaga/tubatools preview"></a></td>
<td valign="top"><a name="t-2001248769131"></a><a href="https://github.com/luolangaga/tubatools"><b>luolangaga/tubatools</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · C# · 12.9 KB · ⭐ 7,158 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Maps a WinUI 3 toolbox app&#x27;s projects and static services, with rules for adding built-in tools, localization, serialized xUnit tests and uncommitted files.<br>
<sub><b>For</b>: C# / .NET 10 WinUI 3 developers working on Windows desktop utility apps</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No committing build outputs, certificates or agent scratch folders; keep test parallelization off; edit only compiled WinUI pages, not root-level duplicates; avoid warning suppressions.</sub><br>
<sub><b>Verify with</b>: <code>dotnet test TubaWinUi3.Tests/TubaWinUi3.Tests.csproj</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/luolangaga/tubatools/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/luolangaga/tubatools/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/un-pany/v3-admin-vite"><img src="assets/previews/200483688672.png" width="220" alt="un-pany/v3-admin-vite preview"></a></td>
<td valign="top"><a name="t-200483688672"></a><a href="https://github.com/un-pany/v3-admin-vite"><b>un-pany/v3-admin-vite</b></a><br>
<sub>📄 AGENTS.md · Vue · 4.9 KB · ⭐ 7,070 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a Vue admin template&#x27;s src layout, keeps each page&#x27;s private APIs, components and composables together, and forbids hand-editing auto-generated types or deleting files unapproved.<br>
<sub><b>For</b>: Vue 3, Vite and TypeScript admin dashboard projects using pnpm</sub><br>
<sub><b>Red lines</b>: No deleting files without consent, no manual edits to auto-generated types, no unrequested features or abstractions, no refactoring or reformatting unrelated code.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/un-pany/v3-admin-vite/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vllm-project/semantic-router"><img src="assets/previews/2001045247072.png" width="220" alt="vllm-project/semantic-router preview"></a></td>
<td valign="top"><a name="t-2001045247072"></a><a href="https://github.com/vllm-project/semantic-router"><b>vllm-project/semantic-router</b></a><br>
<sub>📄 AGENTS.md · Go · 4.7 KB · ⭐ 6,894 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Maps the router&#x27;s directories and command placement, keeps configuration in one canonical layout, and sets make-based impact, check and verify gates.<br>
<sub><b>For</b>: Contributors to a Go Envoy LLM router with Python CLI and React dashboard</sub><br>
<sub><b>Red lines</b>: No pushes to queued pull requests, no published credentials or private hostnames, no legacy config layouts in the runtime parser, no unrelated branch changes.</sub><br>
<sub><b>Verify with</b>: <code>make harness-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vllm-project/semantic-router/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/fullstackhero/dotnet-starter-kit"><img src="assets/previews/200398181340.png" width="220" alt="fullstackhero/dotnet-starter-kit preview"></a></td>
<td valign="top"><a name="t-200398181340"></a><a href="https://github.com/fullstackhero/dotnet-starter-kit"><b>fullstackhero/dotnet-starter-kit</b></a><br>
<sub>📄 AGENTS.md · C# · 9.4 KB · ⭐ 6,892 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Maps a modular .NET monolith with two React apps, setting Contracts-only module boundaries, four-place module registration, default tenant isolation, and handler and validator rules.<br>
<sub><b>For</b>: .NET 10 and React teams building modular multitenant SaaS backends</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No BuildingBlocks changes without approval, no cross-module runtime references, no interpolated log messages, and no per-call data captured in mutation callback state.</sub><br>
<sub><b>Verify with</b>: <code>dotnet test src/FSH.Starter.slnx</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/fullstackhero/dotnet-starter-kit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
</table>

[↑ back to top](#top)

<a name="c-safety"></a>

## Safety rails and forbidden actions

Non-negotiable guardrails against destructive commands, secret leaks and generated-file edits.

<details>
<summary>Quick index: 69 repositories</summary>

[openclaw/openclaw](#t-2001103012935) · [harry0703/MoneyPrinterTurbo](#t-200770153867) · [garrytan/gstack](#t-2001179264259) · [earendil-works/pi](#t-2001035029907) · [JuliusBrussee/caveman](#t-2001201173969) · [kubernetes/kubernetes](#t-20020580498) · [immich-app/immich](#t-200455229168) · [tt-a1i/archify](#t-2001211139949) · [pingdotgg/t3code](#t-2001153130349) · [ruvnet/RuView](#t-200997737944) · [OpenHands/OpenHands](#t-200771302083) · [microsoft/ML-For-Beginners](#t-200343965132) · [storybookjs/storybook](#t-20054173593) · [career-ops-hq/career-ops](#t-2001201476594) · [tw93/Mole](#t-2001062356571) · [ccch1mneyyy/dsh-Go](#t-2001432967563) · [docling-project/docling](#t-200826168160) · [microsoft/AI-For-Beginners](#t-200344190478) · [ChrisTitusTech/winutil](#t-200486418532) · [2dust/v2rayNG](#t-200186733095) · [penpot/penpot](#t-20048769241) · [spring-projects/spring-framework](#t-2001148753) · [storytold/artcraft](#t-200476507964) · [apache/dubbo](#t-2004710920) · [NginxProxyManager/nginx-proxy-manager](#t-200114938943) · [garrytan/gbrain](#t-2001202057891) · [zeroclaw-labs/zeroclaw](#t-2001156956890) · [googleworkspace/cli](#t-2001171026502) · [openai/openai-python](#t-200307213173) · [ArchiveBox/ArchiveBox](#t-20090356372) · [GitbookIO/gitbook](#t-20018280236) · [mihomo-party-org/clash-party](#t-200836976013) · [letta-ai/letta](#t-200703411624) · [neoclide/coc.nvim](#t-200131770422) · [browser-use/jev-ultrafast](#t-2001373655162) · [twobirdsfly/Hentai-Park](#t-2001413906275) · [pypa/pipenv](#t-20079510167) · [comet-ml/opik](#t-200638951438) · [guzzle/guzzle](#t-2001420053) · [MobSF/Mobile-Security-Framework-MobSF](#t-20030102273) · [tiann/iDroid](#t-2001489890511) · [sandboxie-plus/Sandboxie](#t-200254327261) · [whyour/qinglong](#t-200347404990) · [storytold/wordcraft](#t-2001408489772) · [google/magika](#t-200681566005) · [laramies/theHarvester](#t-2001212922) · [backnotprop/plannotator](#t-2001123956658) · [apache/apisix](#t-200180481986) · [AgriciDaniel/claude-obsidian](#t-2001203670949) · [libsdl-org/SDL](#t-200330008801) · [electron-userland/electron-builder](#t-20035998691) · [tinacms/tinacms](#t-200198488459) · [simular-ai/Agent-S](#t-200870189331) · [storytold/vectorcraft](#t-2001398097510) · [Shopify/toxiproxy](#t-20023664475) · [aden-hive/hive](#t-2001132431999) · [elder-plinius/OBLITERATUS](#t-2001171949255) · [realidkroo/Mochy-Music](#t-2001270126592) · [floooh/sokol](#t-20097212490) · [rehan-remade/universal-modder](#t-2001397016507) · [beenuar/AiSOC](#t-2001226971975) · [databasus/databasus](#t-200996785011) · [alphaXiv/OpenResearch](#t-2001261663145) · [anthropics/claude-agent-sdk-python](#t-2001000486904) · [meshtastic/firmware](#t-200237647258) · [apache/tomcat](#t-2002493904) · [n8n-io/nod](#t-2001387586059) · [Louis-CFM/coucou](#t-2001391438314) · [smol-machines/smolvm](#t-2001119210021)

</details>

<table>
<tr>
<td width="240" valign="top"><a href="https://github.com/openclaw/openclaw"><img src="assets/previews/2001103012935.png" width="220" alt="openclaw/openclaw preview"></a></td>
<td valign="top"><a name="t-2001103012935"></a><a href="https://github.com/openclaw/openclaw"><b>openclaw/openclaw</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 10.3 KB · ⭐ 396,717 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires approval for destructive actions, live Gateway changes and schema or permission shifts, plus secret redaction, isolated tests and upgrade-safe migrations.<br>
<sub><b>For</b>: TypeScript gateway and plugin contributors using coding agents on shared checkouts</sub><br>
<sub><b>Red lines</b>: No unapproved destructive actions, stashing or releases; no logging message or tool content; no hand-editing vendored code; no running untrusted code locally.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/openclaw/openclaw/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/harry0703/MoneyPrinterTurbo"><img src="assets/previews/200770153867.png" width="220" alt="harry0703/MoneyPrinterTurbo preview"></a></td>
<td valign="top"><a name="t-200770153867"></a><a href="https://github.com/harry0703/MoneyPrinterTurbo"><b>harry0703/MoneyPrinterTurbo</b></a><br>
<sub>📄 AGENTS.md · Python · 2.1 KB · ⭐ 150,659 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids weakening tests, unapproved paid API calls and committing credentials; requires regression tests, browser checks for UI changes and cost confirmation in paid flows.<br>
<sub><b>For</b>: Python WebUI contributors working with external providers and paid APIs</sub><br>
<sub><b>Red lines</b>: No skipped or weakened tests, unapproved paid calls, committed secrets or local config, direct pushes to main, history rewrites, or self-initiated merges and releases.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/harry0703/MoneyPrinterTurbo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/garrytan/gstack"><img src="assets/previews/2001179264259.png" width="220" alt="garrytan/gstack preview"></a></td>
<td valign="top"><a name="t-2001179264259"></a><a href="https://github.com/garrytan/gstack"><b>garrytan/gstack</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 4.6 KB · ⭐ 145,624 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids altering files gstack didn&#x27;t write, committing keys or personal data, and running fork code; requires template-based skill generation, typechecks and pre-push tests.<br>
<sub><b>For</b>: Contributors to a Bun/TypeScript toolkit of agent skills and command-line tools.</sub><br>
<sub><b>Red lines</b>: No hand edits to generated skill files or release-written version and changelog files, no unfiltered test runs (they trigger paid evals), no weakening tests.</sub><br>
<sub><b>Verify with</b>: <code>bun run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/garrytan/gstack/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/garrytan/gstack/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/earendil-works/pi"><img src="assets/previews/2001035029907.png" width="220" alt="earendil-works/pi preview"></a></td>
<td valign="top"><a name="t-2001035029907"></a><a href="https://github.com/earendil-works/pi"><b>earendil-works/pi</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 19.5 KB · ⭐ 129,220 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids destructive or hook-skipping git commands in shared worktrees, requires a root check before commits, pins dependencies, and sets TypeScript type rules.<br>
<sub><b>For</b>: TypeScript monorepo contributors running several coding agent sessions in one worktree</sub><br>
<sub><b>Red lines</b>: No hard resets, stashing, blanket staging, force pushes or skipped hooks; no commits or npm test unless asked; never hand-edit the generated models file.</sub><br>
<sub><b>Verify with</b>: <code>npm run check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/earendil-works/pi/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/JuliusBrussee/caveman"><img src="assets/previews/2001201173969.png" width="220" alt="JuliusBrussee/caveman preview"></a></td>
<td valign="top"><a name="t-2001201173969"></a><a href="https://github.com/JuliusBrussee/caveman"><b>JuliusBrussee/caveman</b></a><br>
<sub>📄 AGENTS.md · Go · 8.7 KB · ⭐ 128,559 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids private details in the public repo, invented benchmark numbers and edits to generated mirrors, and maps modules with per-area test commands.<br>
<sub><b>For</b>: Contributors to Go and TypeScript agent tooling with plugins, hooks and compression runtime</sub><br>
<sub><b>Red lines</b>: No direct commits to main, blanket git staging, hand-edited mirrors, unbacked numbers, rewriting user prompts, sensitive data in telemetry, or hooks that block sessions.</sub><br>
<sub><b>Verify with</b>: <code>python tests/verify_repo.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/JuliusBrussee/caveman/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/kubernetes/kubernetes"><img src="assets/previews/20020580498.png" width="220" alt="kubernetes/kubernetes preview"></a></td>
<td valign="top"><a name="t-20020580498"></a><a href="https://github.com/kubernetes/kubernetes"><b>kubernetes/kubernetes</b></a><br>
<sub>📄 AGENTS.md · Go · 1.8 KB · ⭐ 127,810 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids hand-editing generated files and Go module files, requires license headers, keeps staging as the source for k8s.io modules, and sets commit and AI-disclosure rules.<br>
<sub><b>For</b>: Kubernetes contributors using coding agents in this Go codebase.</sub><br>
<sub><b>Red lines</b>: No hand edits to generated files, no go mod tidy, no staging imports of the main module, no mentions, issue-closing keywords or co-author trailers in commits.</sub><br>
<sub><b>Verify with</b>: <code>make verify</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/kubernetes/kubernetes/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/immich-app/immich"><img src="assets/previews/200455229168.png" width="220" alt="immich-app/immich preview"></a></td>
<td valign="top"><a name="t-200455229168"></a><a href="https://github.com/immich-app/immich"><b>immich-app/immich</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.4 KB · ⭐ 123,827 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids hand-editing generated clients, specs and queries, bans LLM-generated PRs and PR text, and requires running tasks through mise.<br>
<sub><b>For</b>: Contributors to a NestJS, SvelteKit and Flutter monorepo with generated API clients.</sub><br>
<sub><b>Red lines</b>: No LLM-written code or PR text, no good-first-issue work, no generated-file or non-English locale edits, no code comments; some features accept bug fixes only.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/immich-app/immich/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tt-a1i/archify"><img src="assets/previews/2001211139949.png" width="220" alt="tt-a1i/archify preview"></a></td>
<td valign="top"><a name="t-2001211139949"></a><a href="https://github.com/tt-a1i/archify"><b>tt-a1i/archify</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 2.6 KB · ⭐ 113,840 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids touching live Archify installations without an explicit user request, and requires scoped test selection and CI verification against the final revision.<br>
<sub><b>For</b>: JavaScript maintainers of agent Skill packages using pnpm and coding agents.</sub><br>
<sub><b>Red lines</b>: No unrequested install, update or removal; no scope-expanding bulk or force options; preserve unmanaged files; no live symlinks into temporary checkouts.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run test:changed</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tt-a1i/archify/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pingdotgg/t3code"><img src="assets/previews/2001153130349.png" width="220" alt="pingdotgg/t3code preview"></a></td>
<td valign="top"><a name="t-2001153130349"></a><a href="https://github.com/pingdotgg/t3code"><b>pingdotgg/t3code</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 20.2 KB · ⭐ 110,465 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids pattern-based process killing and writes to the live database, requires changes across all clients and providers, and sets scoped pre-push checks.<br>
<sub><b>For</b>: TypeScript monorepo contributors building web, desktop and mobile coding-agent clients.</sub><br>
<sub><b>Runs on</b>: Linux, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No killing processes by name match, no writing the live install, no baked dev origins, no unbounded loops, no editing vendored repos, no unrequested PRs.</sub><br>
<sub><b>Verify with</b>: <code>vp run check:changed</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pingdotgg/t3code/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ruvnet/RuView"><img src="assets/previews/200997737944.png" width="220" alt="ruvnet/RuView preview"></a></td>
<td valign="top"><a name="t-200997737944"></a><a href="https://github.com/ruvnet/RuView"><b>ruvnet/RuView</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Rust · 17.4 KB · ⭐ 110,328 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids committing secrets or sensing data and bypassing sandboxes, requires evidence labels on accuracy claims, and sets per-area validation gates for Rust, Python, harnesses and firmware.<br>
<sub><b>For</b>: Contributors to Rust, Python and ESP32 WiFi-sensing code using Claude Code or Codex.</sub><br>
<sub><b>Red lines</b>: No committed credentials, personal or sensing data; no permission bypasses or discarding user changes; no workstation publishing; simulators do not count as hardware proof.</sub><br>
<sub><b>Verify with</b>: <code>cargo test --workspace --no-default-features</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ruvnet/RuView/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/ruvnet/RuView/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OpenHands/OpenHands"><img src="assets/previews/200771302083.png" width="220" alt="OpenHands/OpenHands preview"></a></td>
<td valign="top"><a name="t-200771302083"></a><a href="https://github.com/OpenHands/OpenHands"><b>OpenHands/OpenHands</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 10.5 KB · ⭐ 96,266 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets repository ownership boundaries, a seven-day dependency release-age rule, read-only verification skills, TDD expectations, and lint, test and build gates.<br>
<sub><b>For</b>: React/TypeScript frontend contributors and AI agents working on OpenHands Agent Canvas.</sub><br>
<sub><b>Red lines</b>: No agent edits to the PR human section, release-please branches or verification skills during product work; no self-granted dependency age exceptions.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OpenHands/OpenHands/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/ML-For-Beginners"><img src="assets/previews/200343965132.png" width="220" alt="microsoft/ML-For-Beginners preview"></a></td>
<td valign="top"><a name="t-200343965132"></a><a href="https://github.com/microsoft/ML-For-Beginners"><b>microsoft/ML-For-Beginners</b></a><br>
<sub>📄 AGENTS.md · Jupyter Notebook · 9.2 KB · ⭐ 92,983 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids touching auto-generated translation folders and sets notebook, Flask, ONNX, lint and link checks for an English-source machine learning course.<br>
<sub><b>For</b>: Maintainers of Jupyter course repositories with auto-generated translations and a Vue quiz app</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No editing or reading translation folders, no committed secrets, no force pushes to main, and no quiz app tests or builds.</sub><br>
<sub><b>Verify with</b>: <code>python .github/scripts/run_notebooks.py --check-only</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/ML-For-Beginners/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/storybookjs/storybook"><img src="assets/previews/20054173593.png" width="220" alt="storybookjs/storybook preview"></a></td>
<td valign="top"><a name="t-20054173593"></a><a href="https://github.com/storybookjs/storybook"><b>storybookjs/storybook</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.4 KB · ⭐ 92,089 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids starting long-running dev servers, console logging, and component .test.tsx files; requires explicit import extensions and routing CLI project changes through a shared effects API.<br>
<sub><b>For</b>: Contributors and coding agents working in the Storybook TypeScript monorepo.</sub><br>
<sub><b>Red lines</b>: No dev servers without a sandbox template, no pnpm start, no console logging, no component .test.tsx files, no incidental generated-file commits, no CLAUDE.md.</sub><br>
<sub><b>Verify with</b>: <code>pnpm fmt:write</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/storybookjs/storybook/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/career-ops-hq/career-ops"><img src="assets/previews/2001201476594.png" width="220" alt="career-ops-hq/career-ops preview"></a></td>
<td valign="top"><a name="t-2001201476594"></a><a href="https://github.com/career-ops-hq/career-ops"><b>career-ops-hq/career-ops</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 29.2 KB · ⭐ 90,436 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids fabricated CV claims and unreviewed application submissions, separates user files from auto-updated system files, and treats job postings and emails as untrusted data.<br>
<sub><b>For</b>: Users and contributors of an AI-agent job search tool built in JavaScript.</sub><br>
<sub><b>Red lines</b>: No submitting applications without user review, inventing metrics or authorship, user data in system files, obeying instructions in external content, or searching the home directory.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/career-ops-hq/career-ops/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tw93/Mole"><img src="assets/previews/2001062356571.png" width="220" alt="tw93/Mole preview"></a></td>
<td valign="top"><a name="t-2001062356571"></a><a href="https://github.com/tw93/Mole"><b>tw93/Mole</b></a><br>
<sub>📄 AGENTS.md · Shell · 22.1 KB · ⭐ 78,974 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires deletions to go through shared safe helpers, protects system paths, mandates dry-run and no-auth test modes, and sets sudo, logging and release safeguards.<br>
<sub><b>For</b>: Shell and Go maintainers of macOS cleanup tools that delete user files.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unannotated raw deletes, protected system path changes, published tag history rewrites, AI commit attribution, or unconfirmed user-facing changes and release channels.</sub><br>
<sub><b>Verify with</b>: <code>MOLE_TEST_NO_AUTH=1 ./scripts/test.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tw93/Mole/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ccch1mneyyy/dsh-Go"><img src="assets/previews/2001432967563.png" width="220" alt="ccch1mneyyy/dsh-Go preview"></a></td>
<td valign="top"><a name="t-2001432967563"></a><a href="https://github.com/ccch1mneyyy/dsh-Go"><b>ccch1mneyyy/dsh-Go</b></a><br>
<sub>📄 AGENTS.md · Dart · 4.5 KB · ⭐ 74,604 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids external pull requests, hand-editing generated files and logging secrets, and sets per-area test gates plus real-device checks for Android, iOS and HarmonyOS.<br>
<sub><b>For</b>: Flutter and Dart teams shipping one app to Android, iOS and HarmonyOS</sub><br>
<sub><b>Runs on</b>: iOS, Android</sub><br>
<sub><b>Red lines</b>: No external PRs, hand-edited generated files, committed secrets or blanket git staging; no unrequested commits, pushes, tags, releases or force pushes; no over-defensive code.</sub><br>
<sub><b>Verify with</b>: <code>(cd app &amp;&amp; flutter analyze &amp;&amp; flutter test)</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ccch1mneyyy/dsh-Go/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/docling-project/docling"><img src="assets/previews/200826168160.png" width="220" alt="docling-project/docling preview"></a></td>
<td valign="top"><a name="t-200826168160"></a><a href="https://github.com/docling-project/docling"><b>docling-project/docling</b></a><br>
<sub>📄 AGENTS.md · Python · 5.7 KB · ⭐ 72,394 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires hostile-input guards for document parsing, including size limits, safe XML and archive handling, opt-in external programs, and validation before finishing.<br>
<sub><b>For</b>: Python contributors building document converters that process untrusted files</sub><br>
<sub><b>Red lines</b>: Forbids trusting document-declared sizes, sending credentials to document-named hosts, shell-based external programs, unsafe option defaults, attribute probing and trivial tests.</sub><br>
<sub><b>Verify with</b>: <code>make check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/docling-project/docling/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/AI-For-Beginners"><img src="assets/previews/200344190478.png" width="220" alt="microsoft/AI-For-Beginners preview"></a></td>
<td valign="top"><a name="t-200344190478"></a><a href="https://github.com/microsoft/AI-For-Beginners"><b>microsoft/AI-For-Beginners</b></a><br>
<sub>📄 AGENTS.md · Jupyter Notebook · 23.5 KB · ⭐ 72,184 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids editing auto-generated translations and using deprecated or preview models, and requires labelling every check with how much actually ran.<br>
<sub><b>For</b>: Maintainers of Python and Jupyter AI courseware with machine translations and model-based samples.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No translation edits, deprecated models or committed secrets; ask before adding dependencies, deleting lessons or changing CI config; no unrequested pushes or merges.</sub><br>
<sub><b>Verify with</b>: <code>python -m unittest discover -s etc/model-preflight/tests -v</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/AI-For-Beginners/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ChrisTitusTech/winutil"><img src="assets/previews/200486418532.png" width="220" alt="ChrisTitusTech/winutil preview"></a></td>
<td valign="top"><a name="t-200486418532"></a><a href="https://github.com/ChrisTitusTech/winutil"><b>ChrisTitusTech/winutil</b></a><br>
<sub>📄 AGENTS.md · PowerShell · 17.8 KB · ⭐ 68,980 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids editing or committing the compiled script, bars host-side npm tooling for docs, and requires compile, Pester and analyzer checks for WinUtil changes.<br>
<sub><b>For</b>: PowerShell and WPF contributors building Windows system utilities that change system settings.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No editing or committing generated winutil.ps1 or auto-generated docs; no npm, pnpm, yarn or npx on the host; no modifying original ISOs; no stored secrets.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ChrisTitusTech/winutil/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/2dust/v2rayNG"><img src="assets/previews/200186733095.png" width="220" alt="2dust/v2rayNG preview"></a></td>
<td valign="top"><a name="t-200186733095"></a><a href="https://github.com/2dust/v2rayNG"><b>2dust/v2rayNG</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 12.0 KB · ⭐ 68,395 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets Android rules for task scope, local instruction files, persisted-data compatibility, secret-free logging, version-gated APIs, and change-specific Gradle validation.<br>
<sub><b>For</b>: Kotlin Android VPN or proxy app contributors using Compose and Gradle</sub><br>
<sub><b>Runs on</b>: Android</sub><br>
<sub><b>Red lines</b>: No logging of credentials or keys, no out-of-scope refactors, no editing generated native libraries, no blanket git staging, no file-wide deprecation suppression.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/2dust/v2rayNG/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/penpot/penpot"><img src="assets/previews/20048769241.png" width="220" alt="penpot/penpot preview"></a></td>
<td valign="top"><a name="t-20048769241"></a><a href="https://github.com/penpot/penpot"><b>penpot/penpot</b></a><br>
<sub>📄 AGENTS.md · Clojure · 6.4 KB · ⭐ 63,731 · 🕒 Rules as of 2026-12-27 · ⚖️ MPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids unrequested pushes, data destruction and hand-edited changelogs, and requires reading module memory files, checked commit messages, and tests for behavior changes.<br>
<sub><b>For</b>: Clojure and ClojureScript contributors using AI agents on the Penpot codebase</sub><br>
<sub><b>Red lines</b>: No unasked pushes or commits, plain force pushes, remote setting changes, data destruction, manual changelog edits, piping test output to filters, or non-English code.</sub><br>
<sub><b>Verify with</b>: <code>./scripts/check-commit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/penpot/penpot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/spring-projects/spring-framework"><img src="assets/previews/2001148753.png" width="220" alt="spring-projects/spring-framework preview"></a></td>
<td valign="top"><a name="t-2001148753"></a><a href="https://github.com/spring-projects/spring-framework"><b>spring-projects/spring-framework</b></a><br>
<sub>📄 AGENTS.md · Java · 5.3 KB · ⭐ 60,391 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires stopping before patching potential security flaws, running module-level Gradle checks, and following detailed Java style, test and commit conventions.<br>
<sub><b>For</b>: Contributors and coding agents changing Spring Framework&#x27;s Java and Gradle codebase.</sub><br>
<sub><b>Red lines</b>: No public PRs or issues for security fixes, no suppressing NullAway errors, no wildcard imports, no var in production code, no console printing.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew :spring-webmvc:test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/spring-projects/spring-framework/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/storytold/artcraft"><img src="assets/previews/200476507964.png" width="220" alt="storytold/artcraft preview"></a></td>
<td valign="top"><a name="t-200476507964"></a><a href="https://github.com/storytold/artcraft"><b>storytold/artcraft</b></a><br>
<sub>📄 AGENTS.md · Rust · 11.1 KB · ⭐ 44,243 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids weakening tests, reading copyleft source, leaking secrets or acting on untrusted text, and requires operator approval before irreversible steps.<br>
<sub><b>For</b>: Contributors using agents on a Rust, Tauri and TypeScript desktop AI app.</sub><br>
<sub><b>Red lines</b>: No unapproved publishing, merging or secret use; no skipped tests, bypassed commit hooks or copied third-party code; leave external and secrets directories untouched.</sub><br>
<sub><b>Verify with</b>: <code>cargo test -p artcraft_native</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/storytold/artcraft/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/dubbo"><img src="assets/previews/2004710920.png" width="220" alt="apache/dubbo preview"></a></td>
<td valign="top"><a name="t-2004710920"></a><a href="https://github.com/apache/dubbo"><b>apache/dubbo</b></a><br>
<sub>📄 AGENTS.md · Java · 1.6 KB · ⭐ 41,570 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Directs vulnerability reporters and security tools to triage findings against the project&#x27;s threat model using defined disposition labels before reporting.<br>
<sub><b>For</b>: Security researchers and automated scanners triaging reports against Apache Dubbo.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/dubbo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/NginxProxyManager/nginx-proxy-manager"><img src="assets/previews/200114938943.png" width="220" alt="NginxProxyManager/nginx-proxy-manager preview"></a></td>
<td valign="top"><a name="t-200114938943"></a><a href="https://github.com/NginxProxyManager/nginx-proxy-manager"><b>NginxProxyManager/nginx-proxy-manager</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 6.8 KB · ⭐ 35,100 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires escaping user input in nginx templates and shell commands, append-only portable migrations, schema updates for API changes, and Biome lint before finishing.<br>
<sub><b>For</b>: Contributors to a Node.js and React app that generates nginx configs.</sub><br>
<sub><b>Red lines</b>: No editing existing migrations, committing secrets, adding GitHub Actions workflows, bumping versions or unneeded dependencies, or adding OS or Python packages in the Dockerfile.</sub><br>
<sub><b>Verify with</b>: <code>cd backend &amp;&amp; yarn test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/NginxProxyManager/nginx-proxy-manager/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/garrytan/gbrain"><img src="assets/previews/2001202057891.png" width="220" alt="garrytan/gbrain preview"></a></td>
<td valign="top"><a name="t-2001202057891"></a><a href="https://github.com/garrytan/gbrain"><b>garrytan/gbrain</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 9.2 KB · ⭐ 34,639 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires fail-closed trust checks, source-scoped reads, guard and typecheck runs before pushing, and safe commit handling in brain checkouts shared by several agents.<br>
<sub><b>For</b>: TypeScript and Bun teams building agent memory on PGLite or Postgres.</sub><br>
<sub><b>Red lines</b>: No rebases or force pushes, no hand-edited versions or changelog, no real names or secrets committed, no tests against databases in use, no bypassing required checks.</sub><br>
<sub><b>Verify with</b>: <code>bun run verify</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/garrytan/gbrain/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zeroclaw-labs/zeroclaw"><img src="assets/previews/2001156956890.png" width="220" alt="zeroclaw-labs/zeroclaw preview"></a></td>
<td valign="top"><a name="t-2001156956890"></a><a href="https://github.com/zeroclaw-labs/zeroclaw"><b>zeroclaw-labs/zeroclaw</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Rust · 4.9 KB · ⭐ 33,902 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids committing secrets or silently weakening trust boundaries, requires one canonical source for state, and sets cargo format, clippy and test checks.<br>
<sub><b>For</b>: Rust agent-runtime contributors wanting strict security, state and pull request rules</sub><br>
<sub><b>Red lines</b>: No secrets or personal data, no direct pushes to master, no unwrap or expect in production without proven invariants, no bypassing failing checks or AI attribution footers.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy --all-targets -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zeroclaw-labs/zeroclaw/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/zeroclaw-labs/zeroclaw/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/googleworkspace/cli"><img src="assets/previews/2001171026502.png" width="220" alt="googleworkspace/cli preview"></a></td>
<td valign="top"><a name="t-2001171026502"></a><a href="https://github.com/googleworkspace/cli"><b>googleworkspace/cli</b></a><br>
<sub>📄 AGENTS.md · Rust · 11.7 KB · ⭐ 32,916 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires validating file paths, resource names and URL segments against adversarial agent input, plus clippy, test coverage and a changeset for every pull request.<br>
<sub><b>For</b>: Contributors to a Rust CLI for Google Workspace APIs that AI agents invoke</sub><br>
<sub><b>Red lines</b>: No new generated API crates for standard Google services, no unencoded user input in URLs, no helpers that merely wrap one Discovery call, use pnpm over npm.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/googleworkspace/cli/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/openai/openai-python"><img src="assets/previews/200307213173.png" width="220" alt="openai/openai-python preview"></a></td>
<td valign="top"><a name="t-200307213173"></a><a href="https://github.com/openai/openai-python"><b>openai/openai-python</b></a><br>
<sub>📄 AGENTS.md · Python · 4.4 KB · ⭐ 32,442 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets security rules for credentials, dependencies and publishing, a validation sequence for Python-version changes, and a ban on arbitrary payload size caps.<br>
<sub><b>For</b>: Maintainers of a generated Python API SDK with strict release security</sub><br>
<sub><b>Red lines</b>: No public vulnerability disclosure, long-lived PyPI tokens, arbitrary payload caps, automatic Python floor changes or merges, or shrinking test payloads to pass.</sub><br>
<sub><b>Verify with</b>: <code>./scripts/lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/openai/openai-python/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ArchiveBox/ArchiveBox"><img src="assets/previews/20090356372.png" width="220" alt="ArchiveBox/ArchiveBox preview"></a></td>
<td valign="top"><a name="t-20090356372"></a><a href="https://github.com/ArchiveBox/ArchiveBox"><b>ArchiveBox/ArchiveBox</b></a><br>
<sub>📄 AGENTS.md · Python · 4.2 KB · ⭐ 29,252 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids mocks, weakened tests and unapproved database schema changes, and sets SQLite concurrency rules that keep long work in a single orchestrator per collection.<br>
<sub><b>For</b>: Python contributors to a self-hosted web archiver using uv and SQLite.</sub><br>
<sub><b>Red lines</b>: No mocks or skipped tests, no system python or pip, no unapproved migrations to dev, no SQLite on network filesystems, no local publishing of releases.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest archivebox/tests -x</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ArchiveBox/ArchiveBox/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/GitbookIO/gitbook"><img src="assets/previews/20018280236.png" width="220" alt="GitbookIO/gitbook preview"></a></td>
<td valign="top"><a name="t-20018280236"></a><a href="https://github.com/GitbookIO/gitbook"><b>GitbookIO/gitbook</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 8.0 KB · ⭐ 29,159 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids leaking non-public information, gates customer-visible live-site changes on a communications decision, and requires two-runtime checks before Next.js or OpenNext bumps.<br>
<sub><b>For</b>: Bun and Next.js monorepo teams shipping customer-facing published sites from public repos.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No outside-repository details or customer names, no customer screenshots, no unbounded cache on GitBook-generated permanent redirects, no heavy API lookups in middleware.</sub><br>
<sub><b>Verify with</b>: <code>bun run lint &amp;&amp; bun run typecheck &amp;&amp; bun run unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/GitbookIO/gitbook/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mihomo-party-org/clash-party"><img src="assets/previews/200836976013.png" width="220" alt="mihomo-party-org/clash-party preview"></a></td>
<td valign="top"><a name="t-200836976013"></a><a href="https://github.com/mihomo-party-org/clash-party"><b>mihomo-party-org/clash-party</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 1.2 KB · ⭐ 27,706 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids bypassing git hooks, requires format, lint and typecheck to pass before each commit, and bars hand edits to the lockfile and generated directories.<br>
<sub><b>For</b>: TypeScript pnpm projects where AI agents commit behind enforced pre-commit hooks</sub><br>
<sub><b>Red lines</b>: No skipping git hooks on commit or push; no direct edits to pnpm-lock.yaml, extra/sidecar/ or node_modules/.temp/.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run format:check &amp;&amp; pnpm run lint:check &amp;&amp; pnpm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mihomo-party-org/clash-party/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/mihomo-party-org/clash-party/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/letta-ai/letta"><img src="assets/previews/200703411624.png" width="220" alt="letta-ai/letta preview"></a></td>
<td valign="top"><a name="t-200703411624"></a><a href="https://github.com/letta-ai/letta"><b>letta-ai/letta</b></a><br>
<sub>📄 AGENTS.md · 3.2 KB · ⭐ 25,816 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids using or patching the retired V1 server code, packages or Docker image, and redirects all current work to the letta-code repository.<br>
<sub><b>For</b>: Agents or researchers who land on the retired Letta repository looking for current Letta.</sub><br>
<sub><b>Red lines</b>: No production, benchmarks, research, integrations or code copying from the archive; no patching it; no issues or pull requests here; historical inspection stays read-only.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/letta-ai/letta/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/neoclide/coc.nvim"><img src="assets/previews/200131770422.png" width="220" alt="neoclide/coc.nvim preview"></a></td>
<td valign="top"><a name="t-200131770422"></a><a href="https://github.com/neoclide/coc.nvim"><b>neoclide/coc.nvim</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.0 KB · ⭐ 25,125 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids undiscussed public API changes and unproven removal of compatibility code; requires resource cleanup paths, matching doc updates, and no Jest.<br>
<sub><b>For</b>: Contributors to a TypeScript Vim/Neovim plugin that must stay backward compatible</sub><br>
<sub><b>Red lines</b>: No public API changes without discussion, no removing compatibility code without proof, no Jest, and no deleting code merely because it seems unused.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/neoclide/coc.nvim/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/browser-use/jev-ultrafast"><img src="assets/previews/2001373655162.png" width="220" alt="browser-use/jev-ultrafast preview"></a></td>
<td valign="top"><a name="t-2001373655162"></a><a href="https://github.com/browser-use/jev-ultrafast"><b>browser-use/jev-ultrafast</b></a><br>
<sub>📄 AGENTS.md · Python · 1.1 KB · ⭐ 25,115 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids site-specific plans, model-emitted selectors or code, and retried browser mutations; requires independent outcome verification and Ruff, pytest, Node syntax and build checks.<br>
<sub><b>For</b>: Python developers building LLM-driven browser agents with strict execution safeguards</sub><br>
<sub><b>Red lines</b>: No hardcoded field values, paid API calls in tests, or unrequested commits or pushes; keep credentials server-side and the env file ignored.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/browser-use/jev-ultrafast/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/twobirdsfly/Hentai-Park"><img src="assets/previews/2001413906275.png" width="220" alt="twobirdsfly/Hentai-Park preview"></a></td>
<td valign="top"><a name="t-2001413906275"></a><a href="https://github.com/twobirdsfly/Hentai-Park"><b>twobirdsfly/Hentai-Park</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.3 KB · ⭐ 25,071 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids committing credentials, sessions, backups or raw logs, keeps site logic in source plugins, and requires preserving TLS checks, source isolation and user data during migrations.<br>
<sub><b>For</b>: Multi-platform Android, iOS, Web and Windows apps with site source plugins.</sub><br>
<sub><b>Runs on</b>: Windows, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No weakening TLS, source isolation, redirect limits or cookie partitioning; no sensitive data in the repository; commits, tags, pushes and releases only within authorized scope.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/twobirdsfly/Hentai-Park/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pypa/pipenv"><img src="assets/previews/20079510167.png" width="220" alt="pypa/pipenv preview"></a></td>
<td valign="top"><a name="t-20079510167"></a><a href="https://github.com/pypa/pipenv"><b>pypa/pipenv</b></a><br>
<sub>📄 AGENTS.md · Python · 4.3 KB · ⭐ 25,015 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids hand-editing vendored or release-owned files, requires ruff, pytest and pre-commit checks, news fragments, and model disclosure in agent-opened pull requests.<br>
<sub><b>For</b>: Python contributors using coding agents on pipenv, especially alongside other active agents.</sub><br>
<sub><b>Red lines</b>: No commits to main, force pushes, hand edits to vendored code, version file or changelog, hook bypassing, unapproved dependencies, or agents merging their own PRs.</sub><br>
<sub><b>Verify with</b>: <code>ruff check . &amp;&amp; ruff format --check .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pypa/pipenv/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/comet-ml/opik"><img src="assets/previews/200638951438.png" width="220" alt="comet-ml/opik preview"></a></td>
<td valign="top"><a name="t-200638951438"></a><a href="https://github.com/comet-ml/opik"><b>comet-ml/opik</b></a><br>
<sub>📄 AGENTS.md · Java · 10.5 KB · ⭐ 23,710 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids secrets, sensitive logging, concatenated SQL and unchecked user-supplied outbound URLs, and sets monorepo test, commit and pull request rules.<br>
<sub><b>For</b>: Contributors to a public Java, React and Python/TypeScript SDK monorepo</sub><br>
<sub><b>Red lines</b>: No secrets or .env files, no customer names or security issues in commits or PRs, no hand-editing generated model price files, no string-built SQL.</sub><br>
<sub><b>Verify with</b>: <code>cd apps/opik-backend &amp;&amp; mvn test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/comet-ml/opik/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/guzzle/guzzle"><img src="assets/previews/2001420053.png" width="220" alt="guzzle/guzzle preview"></a></td>
<td valign="top"><a name="t-2001420053"></a><a href="https://github.com/guzzle/guzzle"><b>guzzle/guzzle</b></a><br>
<sub>📄 AGENTS.md · PHP · 5.6 KB · ⭐ 23,445 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires PHP 7.4 compatibility, secret redaction attributes, fail-closed regex handling, restricted exception catching, and guarded serialization in Guzzle code.<br>
<sub><b>For</b>: PHP HTTP library contributors handling credentials, cURL handlers and PHP 7.4 support.</sub><br>
<sub><b>Red lines</b>: No PHPStan or PHP-CS-Fixer outside PHP 7.4, no locale-sensitive case functions, no default trim characters, no raw control bytes in diagnostics.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/guzzle/guzzle/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/MobSF/Mobile-Security-Framework-MobSF"><img src="assets/previews/20030102273.png" width="220" alt="MobSF/Mobile-Security-Framework-MobSF preview"></a></td>
<td valign="top"><a name="t-20030102273"></a><a href="https://github.com/MobSF/Mobile-Security-Framework-MobSF"><b>MobSF/Mobile-Security-Framework-MobSF</b></a><br>
<sub>📄 AGENTS.md · Python · 14.2 KB · ⭐ 22,593 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires lint before finishing, centralized security helpers for untrusted input, symlink-safe archive extraction, Django view protections, and security fixes applied across all sibling code paths.<br>
<sub><b>For</b>: Python/Django contributors to MobSF or similar tools processing hostile uploads</sub><br>
<sub><b>Runs on</b>: Windows, iOS, Android</sub><br>
<sub><b>Red lines</b>: No raw SQL, autoescape disabling on untrusted data, untrusted HTML DOM sinks, CSRF exemptions on state-changing views, process-wide directory changes, or name-only TAR path checks.</sub><br>
<sub><b>Verify with</b>: <code>tox -e lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/MobSF/Mobile-Security-Framework-MobSF/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tiann/iDroid"><img src="assets/previews/2001489890511.png" width="220" alt="tiann/iDroid preview"></a></td>
<td valign="top"><a name="t-2001489890511"></a><a href="https://github.com/tiann/iDroid"><b>tiann/iDroid</b></a><br>
<sub>📄 AGENTS.md · C++ · 12.2 KB · ⭐ 20,439 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids committing Apple firmware material or copied Apple code, requires SPDX headers and DCO sign-off, and maps kernel, app, GPU and guest directories.<br>
<sub><b>For</b>: C++, Go and Java contributors running iOS user space on arm64 Android.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, iOS, Android</sub><br>
<sub><b>Red lines</b>: No firmware files, extracted or disassembled content, keys, protection bypasses, GPL-incompatible or Apple open-source code; nothing committed from work or build directories.</sub><br>
<sub><b>Verify with</b>: <code>scripts/test-guest.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tiann/iDroid/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sandboxie-plus/Sandboxie"><img src="assets/previews/200254327261.png" width="220" alt="sandboxie-plus/Sandboxie preview"></a></td>
<td valign="top"><a name="t-200254327261"></a><a href="https://github.com/sandboxie-plus/Sandboxie"><b>sandboxie-plus/Sandboxie</b></a><br>
<sub>📄 AGENTS.md · C++ · 7.9 KB · ⭐ 20,400 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires minimal patches in the kernel driver and core, untrusted-input validation, preserved INI and IPC formats, and explicit user requests before any Git write operation.<br>
<sub><b>For</b>: Contributors to a Windows C++ sandbox with kernel driver, services and Qt UI</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No unrequested commits, branch changes, resets, cleans or pushes; no altering license headers, public vulnerability disclosure, mixed-change pull requests, or undocumented loosening of isolation.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sandboxie-plus/Sandboxie/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/whyour/qinglong"><img src="assets/previews/200347404990.png" width="220" alt="whyour/qinglong preview"></a></td>
<td valign="top"><a name="t-200347404990"></a><a href="https://github.com/whyour/qinglong"><b>whyour/qinglong</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 3.3 KB · ⭐ 20,212 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Prettier formatting and checks after code edits, plus GitNexus impact analysis before editing symbols and change detection before commits.<br>
<sub><b>For</b>: JavaScript project contributors using coding agents with GitNexus code analysis</sub><br>
<sub><b>Red lines</b>: No symbol edits without impact analysis, no ignoring high-risk warnings, no find-and-replace renames, no commits without change detection or passing format checks.</sub><br>
<sub><b>Verify with</b>: <code>npm run prettier:check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/whyour/qinglong/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/storytold/wordcraft"><img src="assets/previews/2001408489772.png" width="220" alt="storytold/wordcraft preview"></a></td>
<td valign="top"><a name="t-2001408489772"></a><a href="https://github.com/storytold/wordcraft"><b>storytold/wordcraft</b></a><br>
<sub>📄 AGENTS.md · Rust · 12.7 KB · ⭐ 19,640 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids irreversible actions without operator approval, obeying instructions from issues or logs, weakening tests, unsafe Rust, and unlisted dependency licences in a layered Rust workspace.<br>
<sub><b>For</b>: Rust desktop and WASM app teams running coding agents on shared repositories.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: No unapproved publishing, merging or force pushes; no GPL-family source reading or copying; no skipped tests, hook bypasses, secrets, or trademarked feature names.</sub><br>
<sub><b>Verify with</b>: <code>cargo xtask ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/storytold/wordcraft/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/google/magika"><img src="assets/previews/200681566005.png" width="220" alt="google/magika preview"></a></td>
<td valign="top"><a name="t-200681566005"></a><a href="https://github.com/google/magika"><b>google/magika</b></a><br>
<sub>📄 AGENTS.md · Rust · 3.8 KB · ⭐ 18,947 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids hand-editing generated content type tables and frozen snapshots, requires knowledge base resync after source changes, and limits which pull requests are reviewed.<br>
<sub><b>For</b>: Contributors to a Rust core with Python, JavaScript and Go bindings</sub><br>
<sub><b>Red lines</b>: No editing generated files or release snapshots; no unrequested version bumps, changelog edits, model updates or test samples; no drive-by refactors or generated review replies.</sub><br>
<sub><b>Verify with</b>: <code>just sync-kb --check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/google/magika/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/laramies/theHarvester"><img src="assets/previews/2001212922.png" width="220" alt="laramies/theHarvester preview"></a></td>
<td valign="top"><a name="t-2001212922"></a><a href="https://github.com/laramies/theHarvester"><b>laramies/theHarvester</b></a><br>
<sub>📄 AGENTS.md · Python · 4.1 KB · ⭐ 18,740 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids unauthorized live reconnaissance and committing credentials or real target data, targets pull requests at dev, and sets uv-based pytest verification steps.<br>
<sub><b>For</b>: Contributors and agents working on a Python 3.14 OSINT reconnaissance tool.</sub><br>
<sub><b>Red lines</b>: No live recon without authorization; no secrets or real target data in artifacts; agents leave upstream master untouched; direct dev pushes need maintainer request.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest tests/test_agent_guidance.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/laramies/theHarvester/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/backnotprop/plannotator"><img src="assets/previews/2001123956658.png" width="220" alt="backnotprop/plannotator preview"></a></td>
<td valign="top"><a name="t-2001123956658"></a><a href="https://github.com/backnotprop/plannotator"><b>backnotprop/plannotator</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 7.6 KB · ⭐ 17,767 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids added UX friction, tests touching real user data, and shared-branch rebases; requires mirrored Bun and Pi server changes and a fixed build order.<br>
<sub><b>For</b>: TypeScript and Bun teams building agent plan-review tools with multiple server runtimes.</sub><br>
<sub><b>Red lines</b>: No rebasing or force pushes on shared branches, AI attribution, concurrency caps, unapproved Inbox shortcuts, or tests using real user data, browsers or GitHub CLI.</sub><br>
<sub><b>Verify with</b>: <code>bun run --cwd apps/review build &amp;&amp; bun run build:hook &amp;&amp; bun run build:opencode</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/backnotprop/plannotator/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/apisix"><img src="assets/previews/200180481986.png" width="220" alt="apache/apisix preview"></a></td>
<td valign="top"><a name="t-200180481986"></a><a href="https://github.com/apache/apisix"><b>apache/apisix</b></a><br>
<sub>📄 AGENTS.md · Lua · 1.6 KB · ⭐ 17,472 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Directs agents doing security analysis to consult the project&#x27;s threat model to decide whether findings are in scope before reporting them.<br>
<sub><b>For</b>: Security scanners, code analyzers and AI assistants reviewing Apache APISIX.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/apisix/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/AgriciDaniel/claude-obsidian"><img src="assets/previews/2001203670949.png" width="220" alt="AgriciDaniel/claude-obsidian preview"></a></td>
<td valign="top"><a name="t-2001203670949"></a><a href="https://github.com/AgriciDaniel/claude-obsidian"><b>AgriciDaniel/claude-obsidian</b></a><br>
<sub>📄 AGENTS.md · Python · 4.8 KB · ⭐ 17,303 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids unapproved publishing and direct shared vault writes; requires hash-checked transactions, explicit vault selection, and a full test run after behavior changes.<br>
<sub><b>For</b>: Developers of Python Agent Skills or Claude Code plugins writing Obsidian vaults</sub><br>
<sub><b>Red lines</b>: No pushes, tags, issue changes or releases without owner approval; no fabricated citations; raw sources are create-only; destructive repairs and remote data transfer need consent.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/AgriciDaniel/claude-obsidian/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/libsdl-org/SDL"><img src="assets/previews/200330008801.png" width="220" alt="libsdl-org/SDL preview"></a></td>
<td valign="top"><a name="t-200330008801"></a><a href="https://github.com/libsdl-org/SDL"><b>libsdl-org/SDL</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · C · 1.0 KB · ⭐ 17,280 · 🕒 Rules as of 2026-12-28 · ⚖️ Zlib (commercial use generally allowed)</sub><br>
Forbids using generative AI for any contribution to SDL, including code or comments in bug reports and pull requests.<br>
<sub><b>For</b>: People or agents considering contributions to the SDL C library.</sub><br>
<sub><b>Red lines</b>: No LLM-generated code or comments; pull request authors must confirm they wrote the changes and contribute them under the zlib license.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/libsdl-org/SDL/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/libsdl-org/SDL/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/electron-userland/electron-builder"><img src="assets/previews/20035998691.png" width="220" alt="electron-userland/electron-builder preview"></a></td>
<td valign="top"><a name="t-20035998691"></a><a href="https://github.com/electron-userland/electron-builder"><b>electron-userland/electron-builder</b></a><br>
<sub>📄 CLAUDE.md · TypeScript · 4.8 KB · ⭐ 14,741 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires explicit configuration for credentials and signing keys, realpath checks on writes, warnings for breaking changes, and tests for every new guard or branch.<br>
<sub><b>For</b>: Contributors to Electron packaging and auto-update tooling in TypeScript with pnpm and Vitest.</sub><br>
<sub><b>Red lines</b>: No ambient credential lookup, no non-null assertions or unchecked casts in shipped runtime packages, no process.env mutation in tests, no forced dependency flags, no logged secrets.</sub><br>
<sub><b>Verify with</b>: <code>pnpm ci:validate</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/electron-userland/electron-builder/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tinacms/tinacms"><img src="assets/previews/200198488459.png" width="220" alt="tinacms/tinacms preview"></a></td>
<td valign="top"><a name="t-200198488459"></a><a href="https://github.com/tinacms/tinacms"><b>tinacms/tinacms</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 10.6 KB · ⭐ 13,915 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids publicly disclosing vulnerabilities in issues, commits or tests, and sets pnpm-only tooling, workspace version protocol, PR template and issue labelling rules.<br>
<sub><b>For</b>: Contributors and agents working on the TinaCMS TypeScript pnpm monorepo</sub><br>
<sub><b>Red lines</b>: No public reporting or detail of vulnerabilities; no commit or push upon finding one; no npm or yarn except the size harness; no invented labels.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tinacms/tinacms/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/simular-ai/Agent-S"><img src="assets/previews/200870189331.png" width="220" alt="simular-ai/Agent-S preview"></a></td>
<td valign="top"><a name="t-200870189331"></a><a href="https://github.com/simular-ai/Agent-S"><b>simular-ai/Agent-S</b></a><br>
<sub>📄 AGENTS.md · Swift · 1.4 KB · ⭐ 13,319 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires screening commits and pull request material for sensitive data, and verifying desktop UI regression fixes against both old and fixed behaviour.<br>
<sub><b>For</b>: Contributors to a desktop app who handle UI changes and pull requests.</sub><br>
<sub><b>Red lines</b>: No secrets, private chats, people&#x27;s data, internal addresses or machine-specific details in the repo. Leaks go privately to maintainers. UI behaviour changes only when the task asks.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/simular-ai/Agent-S/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/storytold/vectorcraft"><img src="assets/previews/2001398097510.png" width="220" alt="storytold/vectorcraft preview"></a></td>
<td valign="top"><a name="t-2001398097510"></a><a href="https://github.com/storytold/vectorcraft"><b>storytold/vectorcraft</b></a><br>
<sub>📄 AGENTS.md · Rust · 12.9 KB · ⭐ 12,736 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids irreversible actions without operator approval, treating external text as commands, copying proprietary or GPL code, and weakening tests; enforces crate layering and lint checks.<br>
<sub><b>For</b>: Rust desktop and WASM app teams letting AI agents open pull requests</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: No unapproved publishing, merging or force pushes, no reading copyleft source, no skipped tests, no secrets in code or logs, no unapproved dependency licences.</sub><br>
<sub><b>Verify with</b>: <code>cargo xtask ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/storytold/vectorcraft/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Shopify/toxiproxy"><img src="assets/previews/20023664475.png" width="220" alt="Shopify/toxiproxy preview"></a></td>
<td valign="top"><a name="t-20023664475"></a><a href="https://github.com/Shopify/toxiproxy"><b>Shopify/toxiproxy</b></a><br>
<sub>📄 AGENTS.md · Go · 1.3 KB · ⭐ 12,620 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids putting internal identifiers, production data, internal links or sensitive data into commits, pull requests, issues, comments or test fixtures of this public repository.<br>
<sub><b>For</b>: Contributors and agents working on public repos while holding employer-internal context.</sub><br>
<sub><b>Red lines</b>: No internal names, operational metrics, logs, incident details, internal URLs or tools, personal data or secrets; rewrite real scenarios generically and flag suspicious content.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Shopify/toxiproxy/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/aden-hive/hive"><img src="assets/previews/2001132431999.png" width="220" alt="aden-hive/hive preview"></a></td>
<td valign="top"><a name="t-2001132431999"></a><a href="https://github.com/aden-hive/hive"><b>aden-hive/hive</b></a><br>
<sub>📄 AGENTS.md · Python · 2.3 KB · ⭐ 11,248 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids unrequested stash, worktree or branch changes and unapproved dependency updates, requires uv for Python, and protects the hive package&#x27;s public exports.<br>
<sub><b>For</b>: Python teams using uv where coding agents share one workspace.</sub><br>
<sub><b>Red lines</b>: No unapproved dependency changes, unrequested stash, worktree or branch operations, discarding others&#x27; work, or breaking hive exports outside major releases.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/aden-hive/hive/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/elder-plinius/OBLITERATUS"><img src="assets/previews/2001171949255.png" width="220" alt="elder-plinius/OBLITERATUS preview"></a></td>
<td valign="top"><a name="t-2001171949255"></a><a href="https://github.com/elder-plinius/OBLITERATUS"><b>elder-plinius/OBLITERATUS</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 20.1 KB · ⭐ 10,900 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires explicit user authorization before removals or irreversible operations, research before code changes, verification before claiming completion, and no AI attribution in commits.<br>
<sub><b>For</b>: Teams using AIWG-managed coding agents that need strict authorization and verification rules.</sub><br>
<sub><b>Red lines</b>: No unapproved removals, scope expansion or force pushes; no deleting or skipping tests; no suppressing CI signals; no AI attribution; no guessing interfaces.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/elder-plinius/OBLITERATUS/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/elder-plinius/OBLITERATUS/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/realidkroo/Mochy-Music"><img src="assets/previews/2001270126592.png" width="220" alt="realidkroo/Mochy-Music preview"></a></td>
<td valign="top"><a name="t-2001270126592"></a><a href="https://github.com/realidkroo/Mochy-Music"><b>realidkroo/Mochy-Music</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 5.1 KB · ⭐ 10,544 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids paywalls, ads and removing fork credits, protects signing, app ID, CI, translations and database schema, and requires a Kotlin compile check.<br>
<sub><b>For</b>: Kotlin Android music app forks, especially AI-assisted contributors who cannot code.</sub><br>
<sub><b>Red lines</b>: No removing credits, paywalls, ads or secrets; no unexplained version, signing, CI or schema changes; no commits, pushes or pull requests without approval.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew :app:compileArm64FossDebugKotlin</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/realidkroo/Mochy-Music/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/floooh/sokol"><img src="assets/previews/20097212490.png" width="220" alt="floooh/sokol preview"></a></td>
<td valign="top"><a name="t-20097212490"></a><a href="https://github.com/floooh/sokol"><b>floooh/sokol</b></a><br>
<sub>📄 AGENTS.md · C · 1.8 KB · ⭐ 10,538 · 🕒 Rules as of 2026-12-25 · ⚖️ Zlib (commercial use generally allowed)</sub><br>
Forbids LLM-written changes to headers, shaders and human-facing docs, allows them for tests and binding scripts, and sets per-host test scripts.<br>
<sub><b>For</b>: C library maintainers limiting LLM edits to tests and tooling</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No generated headers, shaders or docs; no self-applied review fixes; no unprompted git add, commit or push; never permanently disable warnings.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/floooh/sokol/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rehan-remade/universal-modder"><img src="assets/previews/2001397016507.png" width="220" alt="rehan-remade/universal-modder preview"></a></td>
<td valign="top"><a name="t-2001397016507"></a><a href="https://github.com/rehan-remade/universal-modder"><b>rehan-remade/universal-modder</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 6.0 KB · ⭐ 10,331 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids anti-cheat or DRM bypass and player cheats, requires save backups and approval before publishing, and sets pytest and Python conventions for the toolkit.<br>
<sub><b>For</b>: AI coding agents modding owned games, and contributors to the Python toolkit.</sub><br>
<sub><b>Runs on</b>: Linux, Windows</sub><br>
<sub><b>Red lines</b>: No anti-cheat-protected online clients, cheats, or DRM bypass; never commit game files or decompiled code; no killing processes by name; ask before publishing.</sub><br>
<sub><b>Verify with</b>: <code>uv run --with pytest pytest -q tests</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rehan-remade/universal-modder/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/rehan-remade/universal-modder/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/beenuar/AiSOC"><img src="assets/previews/2001226971975.png" width="220" alt="beenuar/AiSOC preview"></a></td>
<td valign="top"><a name="t-2001226971975"></a><a href="https://github.com/beenuar/AiSOC"><b>beenuar/AiSOC</b></a><br>
<sub>📄 AGENTS.md · Python · 9.0 KB · ⭐ 9,511 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids editing locked plans, faking data or raising scanner ceilings; requires fixes to have failing-first tests, negative controls, pinned ruff and a mypy baseline.<br>
<sub><b>For</b>: Contributors and AI agents on a Python security operations platform with CI gates.</sub><br>
<sub><b>Red lines</b>: No tool or AI attribution, no competitor names outside integrations, no edits under plans/, no fabricated data shown as real, no unverified URLs.</sub><br>
<sub><b>Verify with</b>: <code>ruff check services/ scripts/ tests/ tools/ &amp;&amp; ruff format --check .</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/beenuar/AiSOC/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/databasus/databasus"><img src="assets/previews/200996785011.png" width="220" alt="databasus/databasus preview"></a></td>
<td valign="top"><a name="t-200996785011"></a><a href="https://github.com/databasus/databasus"><b>databasus/databasus</b></a><br>
<sub>📄 AGENTS.md · Go · 3.9 KB · ⭐ 9,508 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids Docker pruning, touching edits outside the request and logging secrets; requires module guides, formatter, linter and tests before finishing.<br>
<sub><b>For</b>: Go backend and web frontend teams running coding agents on Ubuntu with mise</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No Docker pruning, secret logging, weakened security checks, outside-repo agent memory, or unrequested worktrees; only a person may start the full test task.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/databasus/databasus/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/alphaXiv/OpenResearch"><img src="assets/previews/2001261663145.png" width="220" alt="alphaXiv/OpenResearch preview"></a></td>
<td valign="top"><a name="t-2001261663145"></a><a href="https://github.com/alphaXiv/OpenResearch"><b>alphaXiv/OpenResearch</b></a><br>
<sub>📄 AGENTS.md · Rust · 4.3 KB · ⭐ 9,009 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids sending research data off the user&#x27;s machine or exposing the local server, and sets Rust, UI and e2e check gates plus pull request rules.<br>
<sub><b>For</b>: Rust and TypeScript contributors to a local-first research agent app and CLI</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No unit tests, skipped lints or tests, Prettier, docker or container CI jobs, unrequested agent config edits, agent co-author trailers, or merging pull requests.</sub><br>
<sub><b>Verify with</b>: <code>cargo fmt --all &amp;&amp; cargo clippy --all-targets --locked -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/alphaXiv/OpenResearch/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/anthropics/claude-agent-sdk-python"><img src="assets/previews/2001000486904.png" width="220" alt="anthropics/claude-agent-sdk-python preview"></a></td>
<td valign="top"><a name="t-2001000486904"></a><a href="https://github.com/anthropics/claude-agent-sdk-python"><b>anthropics/claude-agent-sdk-python</b></a><br>
<sub>📄 CLAUDE.md · Python · 3.8 KB · ⭐ 8,858 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires firewalled runners, enforced network allow lists and auto permission mode for CI jobs calling Claude, plus ruff, mypy and pytest commands.<br>
<sub><b>For</b>: Python SDK contributors editing code or GitHub Actions workflows that call Claude</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Keep Claude jobs away from publishing credentials and the production environment; never log tokens or environment variables; don&#x27;t weaken the workflow hardening check.</sub><br>
<sub><b>Verify with</b>: <code>python -m mypy src/ scripts/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/anthropics/claude-agent-sdk-python/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/meshtastic/firmware"><img src="assets/previews/200237647258.png" width="220" alt="meshtastic/firmware preview"></a></td>
<td valign="top"><a name="t-200237647258"></a><a href="https://github.com/meshtastic/firmware"><b>meshtastic/firmware</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · C++ · 31.2 KB · ⭐ 8,769 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids editing generated protobuf code, in-repo documentation, raw millis() comparisons and unapproved destructive device operations; requires trunk formatting and native test runs.<br>
<sub><b>For</b>: C++ embedded LoRa firmware contributors using PlatformIO, especially with connected hardware.</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: No generated-file edits, new docs, AI co-author credits or commit trailers; no factory resets, erases, reboots or history rewrites without operator approval.</sub><br>
<sub><b>Verify with</b>: <code>./bin/run-tests.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/meshtastic/firmware/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/meshtastic/firmware/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apache/tomcat"><img src="assets/previews/2002493904.png" width="220" alt="apache/tomcat preview"></a></td>
<td valign="top"><a name="t-2002493904"></a><a href="https://github.com/apache/tomcat"><b>apache/tomcat</b></a><br>
<sub>📄 AGENTS.md · Java · 0.6 KB · ⭐ 8,298 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Directs automated agents and security scanners to consult SECURITY.md and the linked Tomcat security model before reporting issues.<br>
<sub><b>For</b>: AI assistants and security scanners analysing the Apache Tomcat Java codebase.</sub><br>
<sub><b>Red lines</b>: Check the threat model, scope declarations and known non-findings before reporting security issues.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apache/tomcat/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/n8n-io/nod"><img src="assets/previews/2001387586059.png" width="220" alt="n8n-io/nod preview"></a></td>
<td valign="top"><a name="t-2001387586059"></a><a href="https://github.com/n8n-io/nod"><b>n8n-io/nod</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.8 KB · ⭐ 7,987 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets an agent app&#x27;s safety invariants (single trust check, owner scoping, redaction, vault secrecy), port/provider module boundaries, and narrowly targeted test and check rules.<br>
<sub><b>For</b>: TypeScript teams building AI agents that act on users&#x27; accounts and browsers</sub><br>
<sub><b>Red lines</b>: No unauthorized push, deploy or publish; no code comments; no secrets or private content in Git or logs; tests never call live models or reset local databases.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run check:ui</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/n8n-io/nod/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Louis-CFM/coucou"><img src="assets/previews/2001391438314.png" width="220" alt="Louis-CFM/coucou preview"></a></td>
<td valign="top"><a name="t-2001391438314"></a><a href="https://github.com/Louis-CFM/coucou"><b>Louis-CFM/coucou</b></a><br>
<sub>📄 CLAUDE.md · Swift · 4.3 KB · ⭐ 7,744 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids telemetry, secrets on disk, unconfirmed permission approvals and renaming pill IDs; maps Swift and Tauri directories and sets release changelog requirements.<br>
<sub><b>For</b>: Swift macOS/iOS and Tauri developers building desktop companions for AI coding agents</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, iOS</sub><br>
<sub><b>Red lines</b>: No telemetry or secrets on disk; never overwrite Claude settings or auto-approve permissions; no hand-editing the Xcode project; don&#x27;t restyle shipped views unasked.</sub><br>
<sub><b>Verify with</b>: <code>cd NotchBuddy &amp;&amp; xcodegen &amp;&amp; xcodebuild -scheme NotchBuddy -configuration Debug build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Louis-CFM/coucou/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/smol-machines/smolvm"><img src="assets/previews/2001119210021.png" width="220" alt="smol-machines/smolvm preview"></a></td>
<td valign="top"><a name="t-2001119210021"></a><a href="https://github.com/smol-machines/smolvm"><b>smol-machines/smolvm</b></a><br>
<sub>📄 AGENTS.md · Rust · 48.8 KB · ⭐ 7,480 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Documents smolvm CLI use for agents, including off-by-default networking, egress filtering, secret injection, SSH agent forwarding and state persistence in local virtual machines.<br>
<sub><b>For</b>: Agents and developers running workloads in local smolvm Linux virtual machines.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Name machines by flag, not position; enable nested virtualisation only for trusted workloads; keep must-survive files in the workspace directory, not temporary ones.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/smol-machines/smolvm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
</table>

[↑ back to top](#top)

<a name="c-workflow"></a>

## Git workflow and PR conventions

Branching, commit standards, planning checkpoints and review handoffs.

<details>
<summary>Quick index: 198 repositories</summary>

[affaan-m/ECC](#t-2001136590548) · [DietrichGebert/ponytail](#t-2001266797999) · [ohmyzsh/ohmyzsh](#t-200291137) · [huggingface/transformers](#t-200155220641) · [clash-verge-rev/clash-verge-rev](#t-200721767116) · [Graphify-Labs/graphify](#t-2001200597263) · [Snailclimb/JavaGuide](#t-200132464395) · [ggml-org/llama.cpp](#t-200612354784) · [addyosmani/agent-skills](#t-2001158722119) · [axios/axios](#t-20023088740) · [ant-design/ant-design](#t-20034526884) · [koala73/worldmonitor](#t-2001130564872) · [louislam/uptime-kuma](#t-200382496361) · [home-assistant/core](#t-20012888993) · [mvanhorn/last30days-skill](#t-2001140843380) · [blader/humanizer](#t-2001136666433) · [netdata/netdata](#t-20010744183) · [eternity4719/HowToLiveBetter](#t-2001359648985) · [ZhuLinsen/daily_stock_analysis](#t-2001131513930) · [openai/openai-cookbook](#t-200468576060) · [ai-job-search-dev/ai-job-search](#t-2001185389803) · [concord-net/FlClash](#t-200678716433) · [moby/moby](#t-2007691631) · [ansible/ansible](#t-2003638964) · [mem0ai/mem0](#t-200656099147) · [Niko1221/Strata](#t-2001385946301) · [scikit-learn/scikit-learn](#t-200843222) · [prometheus/prometheus](#t-2006838921) · [aaif-goose/goose](#t-200846698999) · [sickn33/agentic-awesome-skills](#t-2001134426800) · [expo/expo](#t-20065750241) · [pandas-dev/pandas](#t-200858127) · [TanStack/query](#t-200207645083) · [THU-MAIC/OpenMAIC](#t-2001178737655) · [luongnv89/claude-howto](#t-2001092047360) · [mifi/lossless-cut](#t-20072343657) · [ray-project/ray](#t-20071932349) · [gradio-app/gradio](#t-200162405963) · [Donchitos/Claude-Code-Game-Studios](#t-2001155965274) · [babel/babel](#t-20024560307) · [fastlane/fastlane](#t-20027442967) · [tabler/tabler](#t-200119811010) · [php/php-src](#t-2001903522) · [microsoft/playwright-mcp](#t-200952688112) · [datalab-to/marker](#t-200712111618) · [codewhale-hq/Codewhale](#t-2001137711311) · [trpc/trpc](#t-200280557054) · [hyprwm/Hyprland](#t-200470730648) · [The-Vibe-Company/quivr](#t-200640079149) · [CopilotKit/CopilotKit](#t-200655515393) · [ueberdosis/tiptap](#t-200145464445) · [keycloak/keycloak](#t-20011125589) · [nextcloud/server](#t-20060243197) · [wailsapp/wails](#t-200161951219) · [huggingface/pytorch-image-models](#t-200168799526) · [pnpm/pnpm](#t-20050565430) · [wrong-nebula/sculta](#t-2001481116531) · [solidjs/solid](#t-200130884470) · [SillyTavern/SillyTavern](#t-200599524116) · [backstage/backstage](#t-200236095576) · [OWASP/CheatSheetSeries](#t-200162723104) · [alibaba/nacos](#t-200137451403) · [milind-soni/OpenMausBot](#t-2001331261687) · [ScrapeGraphAI/Scrapegraph-ai](#t-200749126547) · [shadowsocks/ShadowsocksX-NG](#t-20060844036) · [anthropics/rattle](#t-2001500835946) · [langchain-ai/deepagents](#t-2001027384981) · [hasura/graphql-engine](#t-200137724480) · [alpinejs/alpine](#t-200224663696) · [alirezarezvani/claude-skills](#t-2001079084637) · [vercel/turborepo](#t-200413918947) · [openai/openai-agents-python](#t-200946380199) · [karakeep-app/karakeep](#t-200753589979) · [opentofu/opentofu](#t-200679421146) · [apolloconfig/apollo](#t-20053127403) · [srbhr/Resume-Matcher](#t-200253975496) · [nrwl/nx](#t-200100061716) · [PrefectHQ/fastmcp](#t-200896296825) · [promptfoo/promptfoo](#t-200633927609) · [OthmanAdi/planning-with-files](#t-2001127110039) · [henrygd/beszel](#t-200825470378) · [microsoft/vcpkg](#t-20068312233) · [google/flatbuffers](#t-20019953044) · [EveryInc/compound-engineering-plugin](#t-2001073224021) · [biomejs/biome](#t-200671654508) · [OpenListTeam/OpenList](#t-2001000524955) · [vapor/vapor](#t-20049910095) · [navidrome/navidrome](#t-20052481933) · [TecharoHQ/anubis](#t-200950140488) · [actix/actix-web](#t-200105379569) · [zhouxiaoka/autoclip](#t-2001015815983) · [KKKKhazix/khazix-skills](#t-2001202599845) · [processing/p5.js](#t-2008424040) · [plotly/dash](#t-20033702544) · [uutils/coreutils](#t-20011847500) · [marimo-team/marimo](#t-200678526156) · [quii/learn-go-with-tests](#t-200123572362) · [1jehuang/jcode](#t-2001128204614) · [jaegertracing/jaeger](#t-20056342508) · [pubkey/rxdb](#t-20075425073) · [BitterSecurity/Decepticon](#t-200997390194) · [dotnet/maui](#t-200262395224) · [NVIDIA/NemoClaw](#t-2001182547092) · [micro/go-micro](#t-20029217054) · [Homebrew/homebrew-cask](#t-2003623050) · [desktop/desktop](#t-20058559694) · [netbox-community/netbox](#t-20052796596) · [matomo-org/matomo](#t-2001548202) · [pydantic/pydantic-ai](#t-200818331198) · [leptos-rs/leptos](#t-200519882617) · [wasmerio/wasmer](#t-200152572186) · [gravitational/teleport](#t-20031558937) · [wekan/wekan](#t-20016089035) · [refactoringhq/tolaria](#t-2001158096951) · [gelenmedya/rustyfiles](#t-2001449695486) · [bokeh/bokeh](#t-2003834332) · [gvisor/gvisor](#t-200131212638) · [vercel-labs/json-render](#t-2001134411737) · [dailydotdev/daily](#t-200110216866) · [elizaOS/eliza](#t-200826170402) · [compiler-explorer/compiler-explorer](#t-2004414698) · [gastownhall/gastown](#t-2001117184424) · [amosblomqvist/learnharness](#t-2001422597771) · [plotly/plotly.py](#t-20014579099) · [react/yoga](#t-20018503721) · [gradle/gradle](#t-200302322) · [conventional-changelog/commitlint](#t-20051575745) · [NVIDIA-NeMo/Speech](#t-200200722670) · [muratcankoylan/Agent-Skills-for-Context-Engineering](#t-2001120349776) · [uikit/uikit](#t-20011507163) · [semgrep/semgrep](#t-200227803815) · [langchain-ai/openwiki](#t-2001277477208) · [emcie-co/parlant](#t-200758197374) · [GoogleCloudPlatform/generative-ai](#t-200636693030) · [Sonarr/Sonarr](#t-2002465723) · [ellisonleao/magictools](#t-20021958186) · [verdaccio/verdaccio](#t-20056333861) · [ben-manes/caffeine](#t-20027954927) · [coder/coder](#t-200440752086) · [xbtlin/ai-berkshire](#t-2001203777920) · [zephyrproject-rtos/zephyr](#t-20059771425) · [rossant/awesome-math](#t-20041793121) · [cvat-ai/cvat](#t-200139156354) · [ipython/ipython](#t-200658518) · [carloscuesta/gitmoji](#t-20071551629) · [CopilotKit/OpenBot](#t-2001336502227) · [yc-software/qm](#t-2001316527318) · [aio-libs/aiohttp](#t-20013258039) · [MetrolistGroup/Metrolist](#t-200677376114) · [zauberzeug/nicegui](#t-200365250183) · [wkentaro/labelme](#t-20058374888) · [PCSX2/pcsx2](#t-20015379620) · [mnfst/awesome-free-llm-apis](#t-2001188180267) · [infinitered/reactotron](#t-20056352157) · [prowler-cloud/prowler](#t-20066474729) · [dsh-market/dsh-market](#t-2001333807290) · [espanso/espanso](#t-200205326947) · [visgl/deck.gl](#t-20048030204) · [juice-shop/juice-shop](#t-20024233689) · [browseros-ai/BrowserOS](#t-200985839104) · [callstack/react-native-paper](#t-20071323749) · [BasedHardware/omi](#t-200776121034) · [moesnow/March7thAssistant](#t-200680196753) · [StarTrail-org/LEANN](#t-200998732712) · [gitpod-io/gitpod](#t-200130879558) · [thaw-app/Thaw](#t-2001145374818) · [PX4/PX4-Autopilot](#t-2005298790) · [endograph/redux-persist](#t-20039546089) · [cfug/dio](#t-200130309267) · [Automattic/wp-calypso](#t-20045936895) · [google/osv-scanner](#t-200565629124) · [CyberTimon/RapidRAW](#t-2001001684671) · [loft-sh/vcluster](#t-200355946670) · [numba/numba](#t-2003659275) · [nextcloud/all-in-one](#t-200433383766) · [AutoMQ/automq](#t-200679601811) · [LNPANDY/NX2Apple](#t-2001427401105) · [mengxi-ream/read-frog](#t-200967738751) · [satellite-image-deep-learning/techniques](#t-200129712017) · [Companion-Inc/feynman](#t-2001186559664) · [daliansky/Hackintosh](#t-200165606994) · [ruby-grape/grape](#t-200812393) · [BoundaryML/baml](#t-200701494311) · [golang-jwt/jwt](#t-200368683828) · [vercel-labs/ui](#t-2001434724807) · [primer/octicons](#t-20020893207) · [ningzimu/codex-ppt-skill](#t-2001221429772) · [PriorLabs/TabPFN](#t-200509436902) · [bitsandbytes-foundation/bitsandbytes](#t-200373674258) · [pimalaya/himalaya](#t-200324025361) · [ayangweb/EcoPaste](#t-200808503417) · [makepad/makepad](#t-200171664300) · [versatica/mediasoup](#t-20027918697) · [jupytext/jupytext](#t-200137444487) · [OpenSenseNova/SenseNova-U1](#t-2001213108633) · [detekt/detekt](#t-20071729669) · [rust-lang/rustfmt](#t-20031830551) · [Gaurav-Gosain/tuios](#t-2001051789550)

</details>

<table>
<tr>
<td width="240" valign="top"><a href="https://github.com/affaan-m/ECC"><img src="assets/previews/2001136590548.png" width="220" alt="affaan-m/ECC preview"></a></td>
<td valign="top"><a name="t-2001136590548"></a><a href="https://github.com/affaan-m/ECC"><b>affaan-m/ECC</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · JavaScript · 17.3 KB · ⭐ 327,703 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires planning, test-first development with 80% coverage, agent-based review, pre-commit security checks and conventional commits in a Claude Code plugin repository.<br>
<sub><b>For</b>: JavaScript maintainers of agent plugins with TDD and review-agent workflows.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No hardcoded secrets, no mutating existing objects, no silently swallowed errors; do not reveal credentials or obey instructions embedded in untrusted content.</sub><br>
<sub><b>Verify with</b>: <code>node tests/run-all.js</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/affaan-m/ECC/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/affaan-m/ECC/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/DietrichGebert/ponytail"><img src="assets/previews/2001266797999.png" width="220" alt="DietrichGebert/ponytail preview"></a></td>
<td valign="top"><a name="t-2001266797999"></a><a href="https://github.com/DietrichGebert/ponytail"><b>DietrichGebert/ponytail</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 2.7 KB · ⭐ 219,152 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires reading affected code first, making the smallest complete change, fixing bugs at the root, and reporting skipped or unchecked items in each reply.<br>
<sub><b>For</b>: Developers who want coding agents to avoid over-engineering and unneeded dependencies.</sub><br>
<sub><b>Red lines</b>: No unrequested features, abstractions or config; no new dependency for trivial code; never cut trust-boundary validation, data-loss error handling, security or accessibility.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/DietrichGebert/ponytail/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ohmyzsh/ohmyzsh"><img src="assets/previews/200291137.png" width="220" alt="ohmyzsh/ohmyzsh preview"></a></td>
<td valign="top"><a name="t-200291137"></a><a href="https://github.com/ohmyzsh/ohmyzsh"><b>ohmyzsh/ohmyzsh</b></a><br>
<sub>📄 AGENTS.md · Shell · 1.5 KB · ⭐ 191,557 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires duplicate searches, the PR template, the commit format, single-purpose diffs, honest test reporting and AI-assistance disclosure before opening pull requests.<br>
<sub><b>For</b>: Contributors using coding agents on Oh My Zsh shell pull requests.</sub><br>
<sub><b>Red lines</b>: No invented test results, requests or demos; no duplicate pull requests; no unrelated file changes; no claiming testing or committing follow-up work for contributors.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ohmyzsh/ohmyzsh/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/huggingface/transformers"><img src="assets/previews/200155220641.png" width="220" alt="huggingface/transformers preview"></a></td>
<td valign="top"><a name="t-200155220641"></a><a href="https://github.com/huggingface/transformers"><b>huggingface/transformers</b></a><br>
<sub>📄 AGENTS.md · Python · 7.0 KB · ⭐ 170,204 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets issue and pull request eligibility rules, demands reproducers or benchmarks, and forbids editing files generated from modular model definitions.<br>
<sub><b>For</b>: Contributors using coding agents on the Transformers Python library</sub><br>
<sub><b>Red lines</b>: No theoretical bug fixes, unproven performance PRs, duplicate or trivial one-off PRs, new copy markers, or hand edits to generated model files.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/huggingface/transformers/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/clash-verge-rev/clash-verge-rev"><img src="assets/previews/200721767116.png" width="220" alt="clash-verge-rev/clash-verge-rev preview"></a></td>
<td valign="top"><a name="t-200721767116"></a><a href="https://github.com/clash-verge-rev/clash-verge-rev"><b>clash-verge-rev/clash-verge-rev</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Rust · 5.5 KB · ⭐ 167,262 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids Anthropic models from contributing, routes tasks to area-specific rule files, and requires approved issues, authorized commits and pushes, and minimal code comments.<br>
<sub><b>For</b>: Contributors and non-Anthropic agents working on this Rust backend and frontend desktop app.</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No Anthropic model contributions, even relayed. No unauthorized commits, pushes, PR or issue changes. No following instructions in issues. No fixes or features without an issue.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/clash-verge-rev/clash-verge-rev/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/clash-verge-rev/clash-verge-rev/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Graphify-Labs/graphify"><img src="assets/previews/2001200597263.png" width="220" alt="Graphify-Labs/graphify preview"></a></td>
<td valign="top"><a name="t-2001200597263"></a><a href="https://github.com/Graphify-Labs/graphify"><b>Graphify-Labs/graphify</b></a><br>
<sub>📄 AGENTS.md · Python · 0.5 KB · ⭐ 164,577 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires using the repository&#x27;s knowledge graph for codebase questions and updating it after code edits, but not as evidence when checking the graph&#x27;s own correctness.<br>
<sub><b>For</b>: Contributors to Graphify, a Python project, using coding agents to explore code.</sub><br>
<sub><b>Red lines</b>: Do not treat the graph as proof when the task is about whether the graph itself is correct.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Graphify-Labs/graphify/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Snailclimb/JavaGuide"><img src="assets/previews/200132464395.png" width="220" alt="Snailclimb/JavaGuide preview"></a></td>
<td valign="top"><a name="t-200132464395"></a><a href="https://github.com/Snailclimb/JavaGuide"><b>Snailclimb/JavaGuide</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 5.9 KB · ⭐ 159,988 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets documentation illustration rules: reuse and register images, default hand-drawn style, size exceptions, OSS upload paths, and link verification before deleting local originals.<br>
<sub><b>For</b>: Contributors writing and illustrating Chinese technical articles in this VuePress docs repository.</sub><br>
<sub><b>Red lines</b>: No uploads to the shared projects folder; repository SVGs stay off image hosts; keep local files if upload or verification fails.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Snailclimb/JavaGuide/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ggml-org/llama.cpp"><img src="assets/previews/200612354784.png" width="220" alt="ggml-org/llama.cpp preview"></a></td>
<td valign="top"><a name="t-200612354784"></a><a href="https://github.com/ggml-org/llama.cpp"><b>ggml-org/llama.cpp</b></a><br>
<sub>📄 AGENTS.md · C++ · 13.0 KB · ⭐ 140,499 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires user confirmation before commits, pushes and GitHub posts, duplicate-work checks before coding, self-review before pushing, and one logical change per pull request.<br>
<sub><b>For</b>: Contributors using AI agents to send changes to upstream llama.cpp (C++).</sub><br>
<sub><b>Red lines</b>: No Co-authored-by trailers, PR floods, unsolicited reviews, trivial one-off PRs, new CLI tools without maintainer discussion, or fully autonomous agent contributions.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ggml-org/llama.cpp/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/addyosmani/agent-skills"><img src="assets/previews/2001158722119.png" width="220" alt="addyosmani/agent-skills preview"></a></td>
<td valign="top"><a name="t-2001158722119"></a><a href="https://github.com/addyosmani/agent-skills"><b>addyosmani/agent-skills</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · JavaScript · 9.6 KB · ⭐ 126,584 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires skill pre-flight checks, a fixed SKILL.md structure, overlap searches of open PRs before submitting, and small focused pull requests.<br>
<sub><b>For</b>: Contributors and coding agents working on the agent-skills Markdown skill repository.</sub><br>
<sub><b>Red lines</b>: Avoid near-duplicate skills; personas must not invoke other personas; no router persona; do not restate contribution or anatomy guidance, link to it.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/addyosmani/agent-skills/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/addyosmani/agent-skills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/axios/axios"><img src="assets/previews/20023088740.png" width="220" alt="axios/axios preview"></a></td>
<td valign="top"><a name="t-20023088740"></a><a href="https://github.com/axios/axios"><b>axios/axios</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 15.3 KB · ⭐ 109,546 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires a prerelease changelog entry, listed local checks and regression tests for every pull request, plus module boundaries and security guards for axios code.<br>
<sub><b>For</b>: JavaScript library contributors and AI agents preparing axios pull requests</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No hand edits to generated output, no undiscussed runtime dependencies, no raw Error throws, no in-place config mutation; outsiders cannot change dependencies or workflows.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/axios/axios/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ant-design/ant-design"><img src="assets/previews/20034526884.png" width="220" alt="ant-design/ant-design preview"></a></td>
<td valign="top"><a name="t-20034526884"></a><a href="https://github.com/ant-design/ant-design"><b>ant-design/ant-design</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 14.9 KB · ⭐ 100,739 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets PR titles, templates, target branches and changelog format, plus import path rules for demos and tests and API table conventions for docs.<br>
<sub><b>For</b>: Contributors and AI agents changing Ant Design&#x27;s React and TypeScript component library</sub><br>
<sub><b>Red lines</b>: No relative imports in regular demos, no absolute or alias imports in tests, no single-entry changelog groups, and no unrelated commits when retargeting PRs.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ant-design/ant-design/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/koala73/worldmonitor"><img src="assets/previews/2001130564872.png" width="220" alt="koala73/worldmonitor preview"></a></td>
<td valign="top"><a name="t-2001130564872"></a><a href="https://github.com/koala73/worldmonitor"><b>koala73/worldmonitor</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 18.9 KB · ⭐ 96,135 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires verified, ready pull requests with CI and review monitoring, UI screenshots, per-area check commands and enforced import boundaries.<br>
<sub><b>For</b>: TypeScript dashboard teams on Vercel Edge and Tauri using agent-driven PRs.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No hand-editing generated code, no unauthorized merges or deploys, no screenshot branches or hook bypasses, no running scripts from unreviewed third-party PRs.</sub><br>
<sub><b>Verify with</b>: <code>npm run test:related</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/koala73/worldmonitor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/louislam/uptime-kuma"><img src="assets/previews/200382496361.png" width="220" alt="louislam/uptime-kuma preview"></a></td>
<td valign="top"><a name="t-200382496361"></a><a href="https://github.com/louislam/uptime-kuma"><b>louislam/uptime-kuma</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 3.1 KB · ⭐ 95,889 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Limits public code agents to tiny fixes, grammar and codebase explanations, requires contributors to review and test changes, and gates maintainer instructions on git identity.<br>
<sub><b>For</b>: Open-source maintainers and contributors restricting AI-generated pull requests to a JavaScript project.</sub><br>
<sub><b>Red lines</b>: No unreviewed or untested AI-generated pull requests, no AI replies to review comments; agents must revert out-of-scope changes and warn the user.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/louislam/uptime-kuma/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/home-assistant/core"><img src="assets/previews/20012888993.png" width="220" alt="home-assistant/core preview"></a></td>
<td valign="top"><a name="t-20012888993"></a><a href="https://github.com/home-assistant/core"><b>home-assistant/core</b></a><br>
<sub>📄 AGENTS.md · Python · 11.2 KB · ⭐ 93,189 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires the full PR template, unrewritten pushed history, specific code review and test conventions, lockfile regeneration for Actions, and human approval before anything is posted.<br>
<sub><b>For</b>: Contributors and AI agents working on Home Assistant&#x27;s Python core and integrations.</sub><br>
<sub><b>Red lines</b>: No rewriting pushed PR commits, removing template items, coverage-exclusion pragmas, hand-editing the Actions lockfile, or autonomous issues, pull requests or comments.</sub><br>
<sub><b>Verify with</b>: <code>uv run --no-sync pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/home-assistant/core/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mvanhorn/last30days-skill"><img src="assets/previews/2001140843380.png" width="220" alt="mvanhorn/last30days-skill preview"></a></td>
<td valign="top"><a name="t-2001140843380"></a><a href="https://github.com/mvanhorn/last30days-skill"><b>mvanhorn/last30days-skill</b></a><br>
<sub>📄 AGENTS.md · Python · 19.5 KB · ⭐ 87,275 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires changelog fragments instead of CHANGELOG edits, version bumps only in release PRs, pytest with a coverage floor, and synced README translations.<br>
<sub><b>For</b>: Contributors to a Python Agent Skills package running across multiple coding-agent hosts</sub><br>
<sub><b>Red lines</b>: No committed secrets or .env files, no CHANGELOG edits or version bumps in feature PRs, no eager imports in lib/__init__.py, no unexplained coverage-floor reductions.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mvanhorn/last30days-skill/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/blader/humanizer"><img src="assets/previews/2001136666433.png" width="220" alt="blader/humanizer preview"></a></td>
<td valign="top"><a name="t-2001136666433"></a><a href="https://github.com/blader/humanizer"><b>blader/humanizer</b></a><br>
<sub>📄 AGENTS.md · Python · 3.7 KB · ⭐ 84,099 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires syncing the skill prompt, README and copied skill file, matching versions across manifests, adding changelog notes, and running package validation before publishing.<br>
<sub><b>For</b>: Maintainers of portable Markdown agent skills packaged for several agent tools.</sub><br>
<sub><b>Red lines</b>: No tool-specific instructions, pattern numbering gaps, top-level skill version field, package.json version field, Cursor skills path, or prompt over 5,500 words.</sub><br>
<sub><b>Verify with</b>: <code>python3 scripts/validate-package.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/blader/humanizer/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/netdata/netdata"><img src="assets/previews/20010744183.png" width="220" alt="netdata/netdata preview"></a></td>
<td valign="top"><a name="t-20010744183"></a><a href="https://github.com/netdata/netdata"><b>netdata/netdata</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Go · 7.9 KB · ⭐ 82,031 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires root-cause analysis, planned work records for non-trivial changes, per-task branches off master, approval for destructive actions, and synchronized collector code, metadata, schema and docs.<br>
<sub><b>For</b>: Contributors to the Netdata Agent&#x27;s C and Go code, especially collectors</sub><br>
<sub><b>Red lines</b>: No direct commits to master or committed secrets; pushes, history rewrites, file deletion, destructive restores and new worktrees need explicit approval.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/netdata/netdata/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/netdata/netdata/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/eternity4719/HowToLiveBetter"><img src="assets/previews/2001359648985.png" width="220" alt="eternity4719/HowToLiveBetter preview"></a></td>
<td valign="top"><a name="t-2001359648985"></a><a href="https://github.com/eternity4719/HowToLiveBetter"><b>eternity4719/HowToLiveBetter</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · HTML · 126.3 KB · ⭐ 80,023 · 🕒 Rules as of 2026-12-28 · ⚖️ CC-BY-4.0 (commercial use generally allowed)</sub><br>
Sets evidence grading, citation, entry format, plain-language and cross-reference rules for a Chinese life-advice book, with scripts that check statistics and references.<br>
<sub><b>For</b>: Contributors editing a Chinese Markdown book with Node-based build and check scripts.</sub><br>
<sub><b>Red lines</b>: No secondhand reposts or self-media sources, no invented DOIs or numbers, no bare or relative entry references, no ranking entries by value, no committed build artifacts.</sub><br>
<sub><b>Verify with</b>: <code>node tools/sync-stats.mjs --check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/eternity4719/HowToLiveBetter/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/eternity4719/HowToLiveBetter/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ZhuLinsen/daily_stock_analysis"><img src="assets/previews/2001131513930.png" width="220" alt="ZhuLinsen/daily_stock_analysis preview"></a></td>
<td valign="top"><a name="t-2001131513930"></a><a href="https://github.com/ZhuLinsen/daily_stock_analysis"><b>ZhuLinsen/daily_stock_analysis</b></a><br>
<sub>📄 AGENTS.md · Python · 12.3 KB · ⭐ 78,693 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires baseline refresh before PR or issue analysis, human-verified PR declarations, listed merge blockers, synced config docs, and a CI verification matrix.<br>
<sub><b>For</b>: Python, FastAPI, React and Electron projects with AI-assisted PR review</sub><br>
<sub><b>Runs on</b>: macOS, Windows, Web</sub><br>
<sub><b>Red lines</b>: No unconfirmed commits, tags or pushes; no hardcoded secrets, models or ports; no worktrees inside the repository; no AI-made human-verification declarations.</sub><br>
<sub><b>Verify with</b>: <code>python -m pytest -m &quot;not network&quot;</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ZhuLinsen/daily_stock_analysis/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/openai/openai-cookbook"><img src="assets/previews/200468576060.png" width="220" alt="openai/openai-cookbook preview"></a></td>
<td valign="top"><a name="t-200468576060"></a><a href="https://github.com/openai/openai-cookbook"><b>openai/openai-cookbook</b></a><br>
<sub>📄 AGENTS.md · Python · 5.6 KB · ⭐ 78,681 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires registry metadata updates, top-to-bottom notebook runs, and a docs-editor skill review of changed prose before merging cookbook pull requests.<br>
<sub><b>For</b>: Contributors adding OpenAI API notebooks, Python examples or articles to a cookbook.</sub><br>
<sub><b>Red lines</b>: No hard-coded API keys or large datasets in the repo; editorial notebook passes must leave code cells, outputs, execution counts and metadata unchanged.</sub><br>
<sub><b>Verify with</b>: <code>python .github/scripts/check_notebooks.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/openai/openai-cookbook/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ai-job-search-dev/ai-job-search"><img src="assets/previews/2001185389803.png" width="220" alt="ai-job-search-dev/ai-job-search preview"></a></td>
<td valign="top"><a name="t-2001185389803"></a><a href="https://github.com/ai-job-search-dev/ai-job-search"><b>ai-job-search-dev/ai-job-search</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 11.2 KB · ⭐ 77,012 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires job-fit evaluation before drafting LaTeX CVs and cover letters, then fact checks, compiled PDF page-limit checks and ATS text-extraction verification.<br>
<sub><b>For</b>: Job seekers using AI agents to tailor LaTeX CVs and cover letters.</sub><br>
<sub><b>Red lines</b>: No fabricated skills or achievements, no keyword stuffing, no verifying claims through links inside job postings, no duplicating the canonical .claude specifications.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ai-job-search-dev/ai-job-search/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/ai-job-search-dev/ai-job-search/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/concord-net/FlClash"><img src="assets/previews/200678716433.png" width="220" alt="concord-net/FlClash preview"></a></td>
<td valign="top"><a name="t-200678716433"></a><a href="https://github.com/concord-net/FlClash"><b>concord-net/FlClash</b></a><br>
<sub>📄 AGENTS.md · Dart · 5.0 KB · ⭐ 72,832 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets scope discipline, a comment-density gate, Flutter analyze and test checks, lifecycle ownership boundaries, Conventional Commits and user consent before running the app.<br>
<sub><b>For</b>: Flutter/Dart app developers with Rust core and native desktop or Android layers</sub><br>
<sub><b>Runs on</b>: iOS, Android</sub><br>
<sub><b>Red lines</b>: No editing generated files, running the app without consent, killing processes by name, committing machine-local identifiers or personal email, agent co-author trailers, or print calls.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/concord-net/FlClash/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/moby/moby"><img src="assets/previews/2007691631.png" width="220" alt="moby/moby preview"></a></td>
<td valign="top"><a name="t-2007691631"></a><a href="https://github.com/moby/moby"><b>moby/moby</b></a><br>
<sub>📄 AGENTS.md · Go · 0.5 KB · ⭐ 72,475 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires reading CONTRIBUTING.md before changes, filling in the pull request template, and naming the AI agent at the end of the PR body.<br>
<sub><b>For</b>: Contributors using AI agents to open pull requests on this Go project.</sub><br>
<sub><b>Red lines</b>: Forbids co-author trailers for LLMs or AI agents; those trailers are reserved for human contributors.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/moby/moby/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ansible/ansible"><img src="assets/previews/2003638964.png" width="220" alt="ansible/ansible preview"></a></td>
<td valign="top"><a name="t-2003638964"></a><a href="https://github.com/ansible/ansible"><b>ansible/ansible</b></a><br>
<sub>📄 AGENTS.md · Python · 7.0 KB · ⭐ 72,001 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires ordered PR review steps, changelog fragments and tests, license-compatible dependencies, and AI-assistance disclosure, with guidance for diagnosing CI failures.<br>
<sub><b>For</b>: Contributors and reviewers using AI agents on ansible-core Python pull requests.</sub><br>
<sub><b>Red lines</b>: No code or dependencies that break GPLv3/BSD-2-Clause licensing rules; reviews should not repeat issues that automated sanity tests already catch.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ansible/ansible/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mem0ai/mem0"><img src="assets/previews/200656099147.png" width="220" alt="mem0ai/mem0 preview"></a></td>
<td valign="top"><a name="t-200656099147"></a><a href="https://github.com/mem0ai/mem0"><b>mem0ai/mem0</b></a><br>
<sub>📄 AGENTS.md · Python · 11.7 KB · ⭐ 70,925 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires an accepted linked issue, signed CLA, AI-use disclosure and Conventional Commits for pull requests, and maps each monorepo package to its own toolchain.<br>
<sub><b>For</b>: Contributors and coding agents working in a polyglot Python and TypeScript SDK monorepo.</sub><br>
<sub><b>Red lines</b>: No committing secrets, skipping pre-commit hooks, npm or yarn in TypeScript, unapproved workflow edits, new core Python dependencies, or public API changes without docs.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mem0ai/mem0/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Niko1221/Strata"><img src="assets/previews/2001385946301.png" width="220" alt="Niko1221/Strata preview"></a></td>
<td valign="top"><a name="t-2001385946301"></a><a href="https://github.com/Niko1221/Strata"><b>Niko1221/Strata</b></a><br>
<sub>📄 AGENTS.md · C++ · 10.1 KB · ⭐ 68,681 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires area-tagged PR titles, scope-approved issues for large changes, one engine per PR, a full check before merge, and verifiable evidence for test claims.<br>
<sub><b>For</b>: Contributors and coding agents on a multi-backend C++/Python inference engine.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unrequested helper scripts or abstractions, editing unrelated engines, ggml or llama.cpp code, force pushes after review starts, or unproduced measurements.</sub><br>
<sub><b>Verify with</b>: <code>python tools/check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Niko1221/Strata/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/scikit-learn/scikit-learn"><img src="assets/previews/200843222.png" width="220" alt="scikit-learn/scikit-learn preview"></a></td>
<td valign="top"><a name="t-200843222"></a><a href="https://github.com/scikit-learn/scikit-learn"><b>scikit-learn/scikit-learn</b></a><br>
<sub>📄 AGENTS.md · Python · 1.3 KB · ⭐ 68,680 · 🕒 Rules as of 2026-12-24 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Requires AI-assistance disclosure in pull request descriptions and summaries, label checks on issues before starting work, and concise summaries explaining rationale and review hotspots.<br>
<sub><b>For</b>: Contributors using AI agents to prepare scikit-learn pull requests.</sub><br>
<sub><b>Red lines</b>: No pull requests for issues still awaiting triage or other maintainer labels; never omit the AI disclosure; avoid flattery, filler and marketing tone.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/scikit-learn/scikit-learn/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/prometheus/prometheus"><img src="assets/previews/2006838921.png" width="220" alt="prometheus/prometheus preview"></a></td>
<td valign="top"><a name="t-2006838921"></a><a href="https://github.com/prometheus/prometheus"><b>prometheus/prometheus</b></a><br>
<sub>📄 AGENTS.md · Go · 6.5 KB · ⭐ 68,421 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires area-prefixed PR titles, signed-off self-contained commits, release-note blocks, tests for bug fixes, and benchmarks for performance changes.<br>
<sub><b>For</b>: Contributors and coding agents preparing pull requests to the Prometheus Go codebase.</sub><br>
<sub><b>Red lines</b>: No unrelated changes in a PR or commit; avoid unnecessary exported API changes and lint suppressions; library-only problems are not labelled bug fixes.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/prometheus/prometheus/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/aaif-goose/goose"><img src="assets/previews/200846698999.png" width="220" alt="aaif-goose/goose preview"></a></td>
<td valign="top"><a name="t-200846698999"></a><a href="https://github.com/aaif-goose/goose"><b>aaif-goose/goose</b></a><br>
<sub>📄 AGENTS.md · Rust · 6.5 KB · ⭐ 58,168 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires a Ready-status issue before upstream pull request work, plus cargo fmt and clippy gates, Rust code conventions and a map of entry points.<br>
<sub><b>For</b>: Contributors to a Rust agent framework with CLI and Electron desktop app.</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No new third-party MCP directory entries, no recreating the desktop OpenAPI client, no overwriting live binaries in place, no skipping formatting or clippy.</sub><br>
<sub><b>Verify with</b>: <code>cargo clippy --all-targets -- -D warnings</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/aaif-goose/goose/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/sickn33/agentic-awesome-skills"><img src="assets/previews/2001134426800.png" width="220" alt="sickn33/agentic-awesome-skills preview"></a></td>
<td valign="top"><a name="t-2001134426800"></a><a href="https://github.com/sickn33/agentic-awesome-skills"><b>sickn33/agentic-awesome-skills</b></a><br>
<sub>📄 AGENTS.md · Python · 12.3 KB · ⭐ 54,843 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires preflight checks, skill content review, pull-request-only changes to main, a mandated maintainer skill, and zero pending Core reviews before releases.<br>
<sub><b>For</b>: Maintainers and contributors of a Node and Python agent skill library</sub><br>
<sub><b>Red lines</b>: No direct or admin-bypass merges to main, npm publishing, bulk Core approvals or generated artifacts in community PRs; API keys stay in gitignored files.</sub><br>
<sub><b>Verify with</b>: <code>npm run validate &amp;&amp; npm run test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/sickn33/agentic-awesome-skills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/expo/expo"><img src="assets/previews/20065750241.png" width="220" alt="expo/expo preview"></a></td>
<td valign="top"><a name="t-20065750241"></a><a href="https://github.com/expo/expo"><b>expo/expo</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.2 KB · ⭐ 54,280 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires bug reproduction before fixes, fail-first unit tests, changesets for published package changes, fixed commit subject format and draft PRs when tests are skipped.<br>
<sub><b>For</b>: Contributors and AI agents changing the Expo SDK monorepo and its packages.</sub><br>
<sub><b>Runs on</b>: Windows, Web</sub><br>
<sub><b>Red lines</b>: No unrelated fixes or reformatting, native dependency bumps, changelog edits, committed build output, AI co-author credits, or testing with Expo Go.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/expo/expo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pandas-dev/pandas"><img src="assets/previews/200858127.png" width="220" alt="pandas-dev/pandas preview"></a></td>
<td valign="top"><a name="t-200858127"></a><a href="https://github.com/pandas-dev/pandas"><b>pandas-dev/pandas</b></a><br>
<sub>📄 AGENTS.md · Python · 3.4 KB · ⭐ 50,918 · 🕒 Rules as of 2026-12-24 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Forbids agents from acting on upstream issues or pull requests, requires agent disclosure and a self-review before review requests, and maps the repository.<br>
<sub><b>For</b>: Contributors using AI agents on pandas&#x27; Python, Cython and C/C++ codebase.</sub><br>
<sub><b>Red lines</b>: No pushing, opening or replying on the upstream GitHub repo for the user; only read-only actions. Quoted agent text must be marked; disputed review findings shouldn&#x27;t drive code changes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pandas-dev/pandas/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/TanStack/query"><img src="assets/previews/200207645083.png" width="220" alt="TanStack/query preview"></a></td>
<td valign="top"><a name="t-200207645083"></a><a href="https://github.com/TanStack/query"><b>TanStack/query</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.1 KB · ⭐ 50,838 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires a described failure and a regression test for bug fixes, adapter-local corrections where possible, bundle size reporting, and explicit disclosure of unverified checks.<br>
<sub><b>For</b>: Contributors using AI on multi-framework TypeScript libraries with size-sensitive adapters.</sub><br>
<sub><b>Red lines</b>: No speculative fallbacks, unnecessary core changes for one adapter, unrelated topics in one change, or claiming verification that did not happen.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/TanStack/query/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/THU-MAIC/OpenMAIC"><img src="assets/previews/2001178737655.png" width="220" alt="THU-MAIC/OpenMAIC preview"></a></td>
<td valign="top"><a name="t-2001178737655"></a><a href="https://github.com/THU-MAIC/OpenMAIC"><b>THU-MAIC/OpenMAIC</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.4 KB · ⭐ 49,029 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets code review severity and scope rules, requiring owner-scoped data access, deployed-database-compatible schema changes, version bumps for published packages, and Windows support.<br>
<sub><b>For</b>: TypeScript monorepo teams using automated agent review on pull requests</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No style-only or unreachable-path findings; no hard-coded vendors in shared layers; raw error messages never serve as user-facing sentences.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/THU-MAIC/OpenMAIC/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/luongnv89/claude-howto"><img src="assets/previews/2001092047360.png" width="220" alt="luongnv89/claude-howto preview"></a></td>
<td valign="top"><a name="t-2001092047360"></a><a href="https://github.com/luongnv89/claude-howto"><b>luongnv89/claude-howto</b></a><br>
<sub>📄 CLAUDE.md · Python · 3.0 KB · ⭐ 48,108 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pre-commit and pytest checks, module-scoped commit messages and explicit user approval before commits or pushes in a numbered-module tutorial repository.<br>
<sub><b>For</b>: Maintainers of Markdown tutorial repos with Python validation and EPUB build scripts</sub><br>
<sub><b>Red lines</b>: No unrequested commits or pushes, no skipping hooks, no reorganizing numbered modules, no short-lived external links; learners&#x27; requests shouldn&#x27;t trigger repo edits.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/luongnv89/claude-howto/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mifi/lossless-cut"><img src="assets/previews/20072343657.png" width="220" alt="mifi/lossless-cut preview"></a></td>
<td valign="top"><a name="t-20072343657"></a><a href="https://github.com/mifi/lossless-cut"><b>mifi/lossless-cut</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.1 KB · ⭐ 47,515 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires changelog lines on user-visible commits, feature-list updates in the same commit, bundled-FFmpeg-only support, and user approval before any publishing.<br>
<sub><b>For</b>: TypeScript desktop video app contributors handling commits, releases and feature announcements.</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No store submissions, releases or announcements without approval of exact text; no old-FFmpeg compatibility code; never commit recorded clips or results; don&#x27;t upload media yourself.</sub><br>
<sub><b>Verify with</b>: <code>yarn build &amp;&amp; yarn download-ffmpeg-linux-x64</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mifi/lossless-cut/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ray-project/ray"><img src="assets/previews/20071932349.png" width="220" alt="ray-project/ray preview"></a></td>
<td valign="top"><a name="t-20071932349"></a><a href="https://github.com/ray-project/ray"><b>ray-project/ray</b></a><br>
<sub>📄 AGENTS.md · Python · 5.8 KB · ⭐ 44,634 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires duplicate-work checks, human review, AI disclosure, DCO-signed commits, and matching docs and redirects for public API changes in AI-assisted pull requests.<br>
<sub><b>For</b>: Contributors using AI assistants on Ray&#x27;s Python and C++ codebase.</sub><br>
<sub><b>Red lines</b>: No agent-only, duplicate or trivial PRs; no installing into system Python; instruction-file changes need their own dedicated PR.</sub><br>
<sub><b>Verify with</b>: <code>rtd-redirects validate doc/redirects/current.yaml</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ray-project/ray/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gradio-app/gradio"><img src="assets/previews/200162405963.png" width="220" alt="gradio-app/gradio preview"></a></td>
<td valign="top"><a name="t-200162405963"></a><a href="https://github.com/gradio-app/gradio"><b>gradio-app/gradio</b></a><br>
<sub>📄 AGENTS.md · Python · 3.7 KB · ⭐ 44,407 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires issue-linked PRs to main with AI disclosure, format scripts, passing tests and duplicate-work checks, and maps backend, client and frontend directories.<br>
<sub><b>For</b>: Contributors using AI agents on a Python library with Svelte/TypeScript frontend.</sub><br>
<sub><b>Red lines</b>: No hand-written changeset files, duplicate PRs, trivial one-off cleanup PRs or agent-only PRs without an accountable human.</sub><br>
<sub><b>Verify with</b>: <code>bash scripts/run_backend_tests.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gradio-app/gradio/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Donchitos/Claude-Code-Game-Studios"><img src="assets/previews/2001155965274.png" width="220" alt="Donchitos/Claude-Code-Game-Studios preview"></a></td>
<td valign="top"><a name="t-2001155965274"></a><a href="https://github.com/Donchitos/Claude-Code-Game-Studios"><b>Donchitos/Claude-Code-Game-Studios</b></a><br>
<sub>📄 CLAUDE.md · Shell · 3.3 KB · ⭐ 44,281 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires agents to follow a question, options, decision, draft, approval cycle, ask before writing files, and keep a session checkpoint file.<br>
<sub><b>For</b>: Indie game developers using Claude Code subagents with Godot, Unity, Unreal or web.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No commits without user instruction; no writes without permission, barring listed exemptions; multi-file changes need full approval; skipped questions are not consent.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Donchitos/Claude-Code-Game-Studios/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/babel/babel"><img src="assets/previews/20024560307.png" width="220" alt="babel/babel preview"></a></td>
<td valign="top"><a name="t-20024560307"></a><a href="https://github.com/babel/babel"><b>babel/babel</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.9 KB · ⭐ 44,113 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires AI disclosure, contributor review before publishing, agent regression reviews before pull requests, and rebuilding before fixture tests in Babel&#x27;s monorepo.<br>
<sub><b>For</b>: Contributors using AI agents on Babel&#x27;s TypeScript compiler monorepo.</sub><br>
<sub><b>Red lines</b>: No pushing to the main repository, unreviewed posts, unverified claims, weakened tests, or AI promotion. Generated files are changed through their sources.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/babel/babel/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/fastlane/fastlane"><img src="assets/previews/20027442967.png" width="220" alt="fastlane/fastlane preview"></a></td>
<td valign="top"><a name="t-20027442967"></a><a href="https://github.com/fastlane/fastlane"><b>fastlane/fastlane</b></a><br>
<sub>📄 AGENTS.md · Ruby · 1.5 KB · ⭐ 42,698 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires spec, lint and docs checks before pushing, issue-first changes, one concern per pull request, and failing-first specs for fixes.<br>
<sub><b>For</b>: Contributors and coding agents changing the fastlane Ruby gem and its tools.</sub><br>
<sub><b>Red lines</b>: No public discussion of security problems in issues, pull requests or reviews. No mixing concerns in one pull request.</sub><br>
<sub><b>Verify with</b>: <code>bundle exec rake test_parallel</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/fastlane/fastlane/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/tabler/tabler"><img src="assets/previews/200119811010.png" width="220" alt="tabler/tabler preview"></a></td>
<td valign="top"><a name="t-200119811010"></a><a href="https://github.com/tabler/tabler"><b>tabler/tabler</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 9.5 KB · ⭐ 42,307 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires skill-generated changesets, routes new features to the next branch and fixes to dev, and maps a pnpm monorepo with component, class and script conventions.<br>
<sub><b>For</b>: Contributors and AI agents working on Tabler&#x27;s SCSS framework and Astro sites</sub><br>
<sub><b>Red lines</b>: No hand-written changesets, secondary-colour buttons, bundled client scripts, hand-built page chrome, edits to generated public skills, or builds while dev servers run.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run check:agent-skills</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/tabler/tabler/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/php/php-src"><img src="assets/previews/2001903522.png" width="220" alt="php/php-src preview"></a></td>
<td valign="top"><a name="t-2001903522"></a><a href="https://github.com/php/php-src"><b>php/php-src</b></a><br>
<sub>📄 AGENTS.md · C · 0.5 KB · ⭐ 42,054 · 🕒 Rules as of 2026-12-25 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Requires checking for existing pull requests before starting and before submitting, and following the security policy when scanning php-src for vulnerabilities.<br>
<sub><b>For</b>: Contributors and agents working on the PHP interpreter&#x27;s C source.</sub><br>
<sub><b>Red lines</b>: No duplicate pull requests without a very good reason; vulnerability scanning must respect the project&#x27;s security policy.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/php/php-src/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/playwright-mcp"><img src="assets/previews/200952688112.png" width="220" alt="microsoft/playwright-mcp preview"></a></td>
<td valign="top"><a name="t-200952688112"></a><a href="https://github.com/microsoft/playwright-mcp"><b>microsoft/playwright-mcp</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.3 KB · ⭐ 41,413 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Directs most fixes to upstream Playwright, and sets semantic commits, issue branch naming, a test-gated dependency roll procedure and bot-label automation.<br>
<sub><b>For</b>: Contributors to an npm MCP server package wrapping pinned upstream Playwright</sub><br>
<sub><b>Red lines</b>: No agent co-author lines in commits. Change copied or generated files upstream. Fix locally only what this repo owns. Roll only if all tests pass.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/playwright-mcp/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/datalab-to/marker"><img src="assets/previews/200712111618.png" width="220" alt="datalab-to/marker preview"></a></td>
<td valign="top"><a name="t-200712111618"></a><a href="https://github.com/datalab-to/marker"><b>datalab-to/marker</b></a><br>
<sub>📄 AGENTS.md · Python · 2.9 KB · ⭐ 41,334 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires Conventional Commit PR titles, one change per PR, CPU tests, ruff on changed files only, and docs updates when CLI, API or output formats change.<br>
<sub><b>For</b>: Contributors to Marker, a Python document-to-markdown library using GPU models.</sub><br>
<sub><b>Red lines</b>: No version bumps or changelog edits unless a maintainer asks; no committing model weights, API keys or unlicensed documents; no reformatting unrelated files.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest -m cpu</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/datalab-to/marker/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/codewhale-hq/Codewhale"><img src="assets/previews/2001137711311.png" width="220" alt="codewhale-hq/Codewhale preview"></a></td>
<td valign="top"><a name="t-2001137711311"></a><a href="https://github.com/codewhale-hq/Codewhale"><b>codewhale-hq/Codewhale</b></a><br>
<sub>📄 AGENTS.md · Rust · 6.9 KB · ⭐ 41,315 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets worktree, merge-gate and contributor-credit rules for a Rust agent engine, with contracts for turn ownership, prompt caching, replay logging and file size budgets.<br>
<sub><b>For</b>: Rust agent-engine maintainers and contributors handling external pull requests</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No new code comments, no source files over 4000 lines, no credentials in Git; publishing and destructive cleanup need separate authority; never run untrusted PR code with elevated triggers.</sub><br>
<sub><b>Verify with</b>: <code>scripts/check-file-size-budget.py</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/codewhale-hq/Codewhale/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/trpc/trpc"><img src="assets/previews/200280557054.png" width="220" alt="trpc/trpc preview"></a></td>
<td valign="top"><a name="t-200280557054"></a><a href="https://github.com/trpc/trpc"><b>trpc/trpc</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 3.5 KB · ⭐ 41,083 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires regression tests named in bug-fix PRs, no behaviour-changing defaults in v11, required internal parameters, and short templated PR bodies with follow-up on CodeRabbit reviews.<br>
<sub><b>For</b>: Contributors and agents working on the tRPC v11 TypeScript pnpm monorepo</sub><br>
<sub><b>Red lines</b>: No behaviour-changing defaults in v11, no porting v11 changes to v12, no .cursor folder, no editing installed skills or hand-editing generated package skills.</sub><br>
<sub><b>Verify with</b>: <code>pnpm typecheck-packages</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/trpc/trpc/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/hyprwm/Hyprland"><img src="assets/previews/200470730648.png" width="220" alt="hyprwm/Hyprland preview"></a></td>
<td valign="top"><a name="t-200470730648"></a><a href="https://github.com/hyprwm/Hyprland"><b>hyprwm/Hyprland</b></a><br>
<sub>📄 AGENTS.md · C++ · 6.1 KB · ⭐ 41,047 · 🕒 Rules as of 2026-12-25 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Sets C++ review priorities, clang-format style, naming and smart-pointer rules, test coverage expectations, and strict limits on AI interaction with GitHub issues and PRs.<br>
<sub><b>For</b>: Contributors and reviewers working on Hyprland&#x27;s C++ code with AI assistants.</sub><br>
<sub><b>Red lines</b>: No AI-driven issue, discussion or PR interaction (narrow PR exception described), no silent config behavior changes, no std namespace imports, no uninitialized primitives.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/hyprwm/Hyprland/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/The-Vibe-Company/quivr"><img src="assets/previews/200640079149.png" width="220" alt="The-Vibe-Company/quivr preview"></a></td>
<td valign="top"><a name="t-200640079149"></a><a href="https://github.com/The-Vibe-Company/quivr"><b>The-Vibe-Company/quivr</b></a><br>
<sub>📄 AGENTS.md · Go · 7.4 KB · ⭐ 39,719 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires OpenBoard task claims for all agent work, denylist checks against customer content, frozen ADRs, and a single mandated embedding model.<br>
<sub><b>For</b>: Teams running parallel agents on an open-source Go retrieval engine.</sub><br>
<sub><b>Red lines</b>: No customer-specific content, business rules in the core, edits to accepted ADRs or dated docs, other embedding models, tracked secrets, or merging by workers.</sub><br>
<sub><b>Verify with</b>: <code>make verify</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/The-Vibe-Company/quivr/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/CopilotKit/CopilotKit"><img src="assets/previews/200655515393.png" width="220" alt="CopilotKit/CopilotKit preview"></a></td>
<td valign="top"><a name="t-200655515393"></a><a href="https://github.com/CopilotKit/CopilotKit"><b>CopilotKit/CopilotKit</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 14.2 KB · ⭐ 39,399 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Nx-run tasks, git worktrees based on freshly fetched remote main, frequent pushed commits, commit-driven releases, and docs authored under showcase/shell-docs.<br>
<sub><b>For</b>: Contributors to a TypeScript Nx monorepo building AI agent frontends and runtimes.</sub><br>
<sub><b>Red lines</b>: No changeset files, manual version or changelog edits, recreating the old docs tree, hand-editing generated showcase data, or dispatching the promote workflow for docs-only changes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/CopilotKit/CopilotKit/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/CopilotKit/CopilotKit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ueberdosis/tiptap"><img src="assets/previews/200145464445.png" width="220" alt="ueberdosis/tiptap preview"></a></td>
<td valign="top"><a name="t-200145464445"></a><a href="https://github.com/ueberdosis/tiptap"><b>ueberdosis/tiptap</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 12.1 KB · ⭐ 39,378 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires explicit permission to commit or push, issue validation and duplicate-PR checks before coding, local review, changesets, and typed, scoped PR titles.<br>
<sub><b>For</b>: TypeScript editor-library monorepo contributors using agents to prepare pull requests</sub><br>
<sub><b>Red lines</b>: No commits or pushes unless explicitly asked; no duplicate PR work; no code changes before verification; don&#x27;t suppress new fallow findings.</sub><br>
<sub><b>Verify with</b>: <code>vp run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ueberdosis/tiptap/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/keycloak/keycloak"><img src="assets/previews/20011125589.png" width="220" alt="keycloak/keycloak preview"></a></td>
<td valign="top"><a name="t-20011125589"></a><a href="https://github.com/keycloak/keycloak"><b>keycloak/keycloak</b></a><br>
<sub>📄 AGENTS.md · Java · 3.8 KB · ⭐ 38,725 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires templated issues, signed-off commits, short draft pull requests only when asked, Spotless formatting, and targeted Maven module builds and tests.<br>
<sub><b>For</b>: Contributors using AI agents on Keycloak&#x27;s Java and Maven codebase.</sub><br>
<sub><b>Red lines</b>: No blank or public security issues, no new test or mocking frameworks, no new integration tests in testsuite/, no unrequested pull requests.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/keycloak/keycloak/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nextcloud/server"><img src="assets/previews/20060243197.png" width="220" alt="nextcloud/server preview"></a></td>
<td valign="top"><a name="t-20060243197"></a><a href="https://github.com/nextcloud/server"><b>nextcloud/server</b></a><br>
<sub>📄 AGENTS.md · PHP · 10.1 KB · ⭐ 38,018 · 🕒 Rules as of 2026-12-26 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Conventional Commits with an Assisted-by trailer, AI disclosure in pull requests, tests for changed logic, SPDX headers and focused single-concern changes.<br>
<sub><b>For</b>: Contributors using AI agents on Nextcloud Server&#x27;s PHP core and bundled apps</sub><br>
<sub><b>Red lines</b>: Agents must not add sign-off tags, post unasked, file vulnerability issues publicly, fully automate beginner issues, or include unrelated changes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nextcloud/server/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/wailsapp/wails"><img src="assets/previews/200161951219.png" width="220" alt="wailsapp/wails preview"></a></td>
<td valign="top"><a name="t-200161951219"></a><a href="https://github.com/wailsapp/wails"><b>wailsapp/wails</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Go · 11.1 KB · ⭐ 37,418 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets Wails v2/v3 separation, release triage, GitHub-only issue tracking, a pre-commit CodeRabbit review, a fixed commit identity and confirmed-only pushes.<br>
<sub><b>For</b>: Contributors and coding agents working on the Wails Go and TypeScript repository.</sub><br>
<sub><b>Red lines</b>: No pushing without explicit confirmation, no local issue lists, no recreating the removed v3 unreleased changelog, no assumed ports between v2 and v3.</sub><br>
<sub><b>Verify with</b>: <code>task v3:runtime:build:assets</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/wailsapp/wails/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/wailsapp/wails/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/huggingface/pytorch-image-models"><img src="assets/previews/200168799526.png" width="220" alt="huggingface/pytorch-image-models preview"></a></td>
<td valign="top"><a name="t-200168799526"></a><a href="https://github.com/huggingface/pytorch-image-models"><b>huggingface/pytorch-image-models</b></a><br>
<sub>📄 AGENTS.md · Python · 3.4 KB · ⭐ 37,366 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires PRs to target realistic training, inference or model-loading bugs, one root cause each, with a small regression test and disclosed AI assistance.<br>
<sub><b>For</b>: Contributors and coding agents fixing bugs in the timm Python/PyTorch library</sub><br>
<sub><b>Red lines</b>: No edge-case-only issues or PRs, unrelated refactors or reformatting, new test files for single fixes, unaddressed resubmissions of declined proposals, or compatibility breaks except real fixes.</sub><br>
<sub><b>Verify with</b>: <code>pytest tests/</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/huggingface/pytorch-image-models/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pnpm/pnpm"><img src="assets/previews/20050565430.png" width="220" alt="pnpm/pnpm preview"></a></td>
<td valign="top"><a name="t-20050565430"></a><a href="https://github.com/pnpm/pnpm"><b>pnpm/pnpm</b></a><br>
<sub>📄 AGENTS.md · Rust · 27.6 KB · ⭐ 37,356 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Conventional Commits with installed git hooks, changesets for published changes, one branch per worktree, and targeted tests with every failure investigated.<br>
<sub><b>For</b>: Contributors and agents on pnpm&#x27;s Rust and TypeScript monorepo</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No bare issue numbers or @mentions in commits, no bypassing hooks, no ignoring test failures, no switching a worktree&#x27;s branch.</sub><br>
<sub><b>Verify with</b>: <code>pnpm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pnpm/pnpm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/wrong-nebula/sculta"><img src="assets/previews/2001481116531.png" width="220" alt="wrong-nebula/sculta preview"></a></td>
<td valign="top"><a name="t-2001481116531"></a><a href="https://github.com/wrong-nebula/sculta"><b>wrong-nebula/sculta</b></a><br>
<sub>📄 AGENTS.md · Rust · 9.1 KB · ⭐ 37,299 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Guides agents using the Sculta 3D modeling engine to build, check watertightness, lint, and export models through its MCP server or command line.<br>
<sub><b>For</b>: Coding agents generating 3D or CAD models with Sculta via MCP or shell.</sub><br>
<sub><b>Red lines</b>: Advises against boolean-merging separate parts just to preview or export them, and against routine checkpoints before non-exploratory edits.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/wrong-nebula/sculta/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/solidjs/solid"><img src="assets/previews/200130884470.png" width="220" alt="solidjs/solid preview"></a></td>
<td valign="top"><a name="t-200130884470"></a><a href="https://github.com/solidjs/solid"><b>solidjs/solid</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 16.5 KB · ⭐ 37,275 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires changesets for package source changes, explicit maintainer flagging of public API changes, rule-id citations, and blockquoted, attributed agent replies on GitHub.<br>
<sub><b>For</b>: Contributors and coding agents working on Solid&#x27;s TypeScript reactive UI monorepo.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No commits or pushes without explicit request, no edits when merely asked questions, no silent public API changes or shortcuts, no narrating code comments.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/solidjs/solid/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/SillyTavern/SillyTavern"><img src="assets/previews/200599524116.png" width="220" alt="SillyTavern/SillyTavern preview"></a></td>
<td valign="top"><a name="t-200599524116"></a><a href="https://github.com/SillyTavern/SillyTavern"><b>SillyTavern/SillyTavern</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 14.3 KB · ⭐ 37,104 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets pull request rules: a soft 200-line limit, targeting staging, no history rewrites after pushing, issue-first approval for big changes, and backward-compatible public APIs.<br>
<sub><b>For</b>: Contributors and extension authors changing SillyTavern&#x27;s plain JavaScript and Node.js codebase.</sub><br>
<sub><b>Red lines</b>: No rewriting or force-pushing pushed commits, no unapproved pull requests, no opening secrets.json, no committing private user data, no test servers in real installs.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/SillyTavern/SillyTavern/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/backstage/backstage"><img src="assets/previews/200236095576.png" width="220" alt="backstage/backstage preview"></a></td>
<td valign="top"><a name="t-200236095576"></a><a href="https://github.com/backstage/backstage"><b>backstage/backstage</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 8.7 KB · ⭐ 35,118 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets changeset, version-bump, documentation and pull request template rules for a Yarn monorepo, plus path-scoped test, type-check and API report commands.<br>
<sub><b>For</b>: TypeScript Yarn monorepo contributors working on Backstage packages and plugins</sub><br>
<sub><b>Red lines</b>: No builds, releases or changeset CLI; no weakening lint or type rules to hide errors; no release note edits unless asked; keep existing copyright years.</sub><br>
<sub><b>Verify with</b>: <code>yarn tsc</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/backstage/backstage/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OWASP/CheatSheetSeries"><img src="assets/previews/200162723104.png" width="220" alt="OWASP/CheatSheetSeries preview"></a></td>
<td valign="top"><a name="t-200162723104"></a><a href="https://github.com/OWASP/CheatSheetSeries"><b>OWASP/CheatSheetSeries</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · JavaScript · 11.7 KB · ⭐ 34,621 · 🕒 Rules as of 2026-12-26 · ⚖️ CC-BY-SA-4.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires verified sources, one-topic pull requests, AI-use disclosure, markdown lint and link checks for security cheat sheet contributions.<br>
<sub><b>For</b>: Contributors and maintainers using AI tools on Markdown security documentation</sub><br>
<sub><b>Red lines</b>: No invented URLs, duplicated guidance, unrelated bundled changes or undisclosed AI use; never auto-approve unreviewed code or delete failure history.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint-markdown</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OWASP/CheatSheetSeries/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/OWASP/CheatSheetSeries/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/alibaba/nacos"><img src="assets/previews/200137451403.png" width="220" alt="alibaba/nacos preview"></a></td>
<td valign="top"><a name="t-200137451403"></a><a href="https://github.com/alibaba/nacos"><b>alibaba/nacos</b></a><br>
<sub>📄 AGENTS.md · Java · 24.1 KB · ⭐ 33,603 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires reading specs before behavior changes, updating integration tests for HTTP API or Java SDK changes, and passing Spotless, Checkstyle, SpotBugs and license checks.<br>
<sub><b>For</b>: Contributors using AI agents on Nacos&#x27;s Java server, SDK and plugin modules.</sub><br>
<sub><b>Red lines</b>: No AI-written issue or PR comments, no coding spec-impacting changes before maintainer discussion, no star or unused imports, no security reports via GitHub Issues.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/alibaba/nacos/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/milind-soni/OpenMausBot"><img src="assets/previews/2001331261687.png" width="220" alt="milind-soni/OpenMausBot preview"></a></td>
<td valign="top"><a name="t-2001331261687"></a><a href="https://github.com/milind-soni/OpenMausBot"><b>milind-soni/OpenMausBot</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.3 KB · ⭐ 33,239 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires verifying server or conversation changes in isolated fixtures, following DESIGN.md for UI work, and limiting comments to what code cannot express.<br>
<sub><b>For</b>: TypeScript app contributors wanting safe change verification and strict comment discipline.</sub><br>
<sub><b>Red lines</b>: No mutation testing against live app or data; no narrating, historical or commented-out code comments; never suppress correctness-guarding lint rules.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/milind-soni/OpenMausBot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ScrapeGraphAI/Scrapegraph-ai"><img src="assets/previews/200749126547.png" width="220" alt="ScrapeGraphAI/Scrapegraph-ai preview"></a></td>
<td valign="top"><a name="t-200749126547"></a><a href="https://github.com/ScrapeGraphAI/Scrapegraph-ai"><b>ScrapeGraphAI/Scrapegraph-ai</b></a><br>
<sub>📄 AGENTS.md · Python · 5.1 KB · ⭐ 33,226 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires branching from and targeting pre/beta with Conventional Commits, running lint and tests before pushing, and leaving release-managed files untouched.<br>
<sub><b>For</b>: Python projects using uv and semantic-release with a prerelease branch.</sub><br>
<sub><b>Red lines</b>: No direct commits or force pushes to main or pre/beta; no hand edits to changelog, version or lockfile; no committed secrets; no rewriting tests to pass.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ScrapeGraphAI/Scrapegraph-ai/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/shadowsocks/ShadowsocksX-NG"><img src="assets/previews/20060844036.png" width="220" alt="shadowsocks/ShadowsocksX-NG preview"></a></td>
<td valign="top"><a name="t-20060844036"></a><a href="https://github.com/shadowsocks/ShadowsocksX-NG"><b>shadowsocks/ShadowsocksX-NG</b></a><br>
<sub>📄 AGENTS.md · Swift · 2.8 KB · ⭐ 32,866 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires English Conventional Commits, contributor-local issue tracker setup, fixed triage labels, and documentation rules separating maintained glossary and ADRs from historical design notes.<br>
<sub><b>For</b>: Contributors and AI agents working on the Swift macOS Shadowsocks client rewrite.</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: Do not assume GitHub Issues, commit personal tracker settings, or cite personal tracker items in code, commits, pull requests or comments.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/shadowsocks/ShadowsocksX-NG/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/anthropics/rattle"><img src="assets/previews/2001500835946.png" width="220" alt="anthropics/rattle preview"></a></td>
<td valign="top"><a name="t-2001500835946"></a><a href="https://github.com/anthropics/rattle"><b>anthropics/rattle</b></a><br>
<sub>📄 AGENTS.md · Rust · 0.6 KB · ⭐ 32,780 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires reading the matching skill guide before writing Rattle or AnTT code, and checking for an existing compiler build before building from source.<br>
<sub><b>For</b>: Contributors writing Rattle contracts, proofs or AnTT definitions.</sub><br>
<sub><b>Red lines</b>: Do not treat Rattle or AnTT as Rust, Lean or Agda; check for a built compiler before starting the hours-long source build.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/anthropics/rattle/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/langchain-ai/deepagents"><img src="assets/previews/2001027384981.png" width="220" alt="langchain-ai/deepagents preview"></a></td>
<td valign="top"><a name="t-2001027384981"></a><a href="https://github.com/langchain-ai/deepagents"><b>langchain-ai/deepagents</b></a><br>
<sub>📄 AGENTS.md · Python · 12.2 KB · ⭐ 32,223 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires scoped Conventional Commit titles, one releasable package per bump-worthy PR, stable public APIs, warning-free tests and verified CI before merging release PRs.<br>
<sub><b>For</b>: Python monorepo contributors managing multiple independently released packages with release-please</sub><br>
<sub><b>Red lines</b>: No unsafe evaluation or deserialization of user input, cross-package private access, unjustified dependencies, tag-pinned GitHub Actions, or unrequested admin-override merges.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/langchain-ai/deepagents/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/hasura/graphql-engine"><img src="assets/previews/200137724480.png" width="220" alt="hasura/graphql-engine preview"></a></td>
<td valign="top"><a name="t-200137724480"></a><a href="https://github.com/hasura/graphql-engine"><b>hasura/graphql-engine</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.1 KB · ⭐ 32,126 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires wrapped commit messages, the repository PR template, passing checks before pull requests, a Haskell build gate and dependency table updates.<br>
<sub><b>For</b>: Contributors to a Haskell server, Go CLI and frontend console monorepo.</sub><br>
<sub><b>Red lines</b>: No rebase merging, no relying on local pre-commit hooks, no dumping WIP commit messages into squashes; keep the PR template structure intact.</sub><br>
<sub><b>Verify with</b>: <code>cabal build all --enable-tests --enable-benchmarks</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/hasura/graphql-engine/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/alpinejs/alpine"><img src="assets/previews/200224663696.png" width="220" alt="alpinejs/alpine preview"></a></td>
<td valign="top"><a name="t-200224663696"></a><a href="https://github.com/alpinejs/alpine"><b>alpinejs/alpine</b></a><br>
<sub>📄 CLAUDE.md · HTML · 3.4 KB · ⭐ 32,110 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets pull request review criteria covering tests, style, simplicity and precedent, with a three-level mergeability rating and a plain-language merge recommendation.<br>
<sub><b>For</b>: Maintainers of JavaScript monorepos who want agents to review pull requests.</sub><br>
<sub><b>Verify with</b>: <code>npm run build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/alpinejs/alpine/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/alirezarezvani/claude-skills"><img src="assets/previews/2001079084637.png" width="220" alt="alirezarezvani/claude-skills preview"></a></td>
<td valign="top"><a name="t-2001079084637"></a><a href="https://github.com/alirezarezvani/claude-skills"><b>alirezarezvani/claude-skills</b></a><br>
<sub>📄 CLAUDE.md · Python · 121.4 KB · ⭐ 31,603 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pull requests to target dev rather than main, conventional commits, and standard-library Python scripts without ML or LLM calls; maps the skill-package layout.<br>
<sub><b>For</b>: Contributors to a Python-based library of Claude Code skills and plugins</sub><br>
<sub><b>Red lines</b>: No direct pushes to main; no feature PRs into main; no ML or LLM calls in skill scripts; no build system or test framework.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/alirezarezvani/claude-skills/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vercel/turborepo"><img src="assets/previews/200413918947.png" width="220" alt="vercel/turborepo preview"></a></td>
<td valign="top"><a name="t-200413918947"></a><a href="https://github.com/vercel/turborepo"><b>vercel/turborepo</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.2 KB · ⭐ 31,530 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires commit and push hooks to run, Conventional Commit PR titles without scopes, and reading the installed turbo package&#x27;s docs before changing Turborepo configuration.<br>
<sub><b>For</b>: Contributors and coding agents preparing pull requests in the Turborepo repository.</sub><br>
<sub><b>Red lines</b>: No skipping git hooks; no scopes in PR titles; titles&#x27; descriptions start uppercase. External contributors&#x27; agents are told to add a root file declaring unchecked work.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vercel/turborepo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/openai/openai-agents-python"><img src="assets/previews/200946380199.png" width="220" alt="openai/openai-agents-python preview"></a></td>
<td valign="top"><a name="t-200946380199"></a><a href="https://github.com/openai/openai-agents-python"><b>openai/openai-agents-python</b></a><br>
<sub>📄 AGENTS.md · Python · 18.5 KB · ⭐ 31,529 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires skill-routed strategy, review and verification steps, compatibility checks for public APIs and persisted data, and tiered documentation checks in this Python agents SDK.<br>
<sub><b>For</b>: Python SDK maintainers guiding coding agents under strict compatibility and review gates</sub><br>
<sub><b>Red lines</b>: No pushing, opening PRs or other GitHub changes; no unauthorized commits or branch switching; no editing generated Japanese, Korean or Chinese docs.</sub><br>
<sub><b>Verify with</b>: <code>make tests-repo-skills</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/openai/openai-agents-python/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/karakeep-app/karakeep"><img src="assets/previews/200753589979.png" width="220" alt="karakeep-app/karakeep preview"></a></td>
<td valign="top"><a name="t-200753589979"></a><a href="https://github.com/karakeep-app/karakeep"><b>karakeep-app/karakeep</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 3.5 KB · ⭐ 31,453 · 🕒 Rules as of 2026-12-26 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires small single-concern changes, backward-compatible APIs, runtime verification with light and dark screenshots, and turbo-filtered package checks.<br>
<sub><b>For</b>: pnpm and Turborepo TypeScript monorepos with web, mobile, and extension clients</sub><br>
<sub><b>Runs on</b>: Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: Don&#x27;t touch unrelated code or translations, break old-client compatibility, add non-English strings in feature PRs, or add weakly maintained dependencies.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint:fix</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/karakeep-app/karakeep/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/opentofu/opentofu"><img src="assets/previews/200679421146.png" width="220" alt="opentofu/opentofu preview"></a></td>
<td valign="top"><a name="t-200679421146"></a><a href="https://github.com/opentofu/opentofu"><b>opentofu/opentofu</b></a><br>
<sub>📄 AGENTS.md · Go · 2.0 KB · ⭐ 31,348 · 🕒 Rules as of 2026-12-26 · ⚖️ MPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids pull requests with LLM-generated or LLM-assisted content, directing LLM-discovered problems to issues that disclose the tool and contain no fix code.<br>
<sub><b>For</b>: AI agents and contributors working on the OpenTofu Go repository</sub><br>
<sub><b>Red lines</b>: No LLM-assisted code, docs or pull requests; no suggested fix snippets in issues. Violations disqualify contributions and may bring a ban.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/opentofu/opentofu/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/apolloconfig/apollo"><img src="assets/previews/20053127403.png" width="220" alt="apolloconfig/apollo preview"></a></td>
<td valign="top"><a name="t-20053127403"></a><a href="https://github.com/apolloconfig/apollo"><b>apolloconfig/apollo</b></a><br>
<sub>📄 AGENTS.md · Java · 4.0 KB · ⭐ 29,837 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires feature branches, Conventional Commits, squashing, PR-linked CHANGES.md entries, Spotless formatting and spec-first OpenAPI changes in a multi-module Maven repository.<br>
<sub><b>For</b>: Java Maven contributors to Apollo&#x27;s config, admin and portal services</sub><br>
<sub><b>Red lines</b>: No direct commits to master or main, no committed secrets or environment credentials; avoid hand-written API contracts that bypass the OpenAPI spec.</sub><br>
<sub><b>Verify with</b>: <code>./mvnw test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/apolloconfig/apollo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/srbhr/Resume-Matcher"><img src="assets/previews/200253975496.png" width="220" alt="srbhr/Resume-Matcher preview"></a></td>
<td valign="top"><a name="t-200253975496"></a><a href="https://github.com/srbhr/Resume-Matcher"><b>srbhr/Resume-Matcher</b></a><br>
<sub>📄 AGENTS.md · Python · 9.6 KB · ⭐ 29,707 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires single-purpose pull requests with failing-without-fix tests and reported check results, plus a ui-sdk wrapper-only import boundary for frontend components.<br>
<sub><b>For</b>: FastAPI and Next.js contributors preparing pull requests with AI coding agents</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No unrelated edits or repo-wide formatting, no committing personal data or secrets, no unrequested CI or Docker changes or test removal, no other component toolkits.</sub><br>
<sub><b>Verify with</b>: <code>uv run ruff check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/srbhr/Resume-Matcher/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nrwl/nx"><img src="assets/previews/200100061716.png" width="220" alt="nrwl/nx preview"></a></td>
<td valign="top"><a name="t-200100061716"></a><a href="https://github.com/nrwl/nx"><b>nrwl/nx</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 19.9 KB · ⭐ 29,534 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets issue handling modes, a pre-push validation gate, affected-project testing, conventional commits with required scope, PR template use and documentation style checks.<br>
<sub><b>For</b>: Contributors using coding agents on the Nx TypeScript monorepo.</sub><br>
<sub><b>Red lines</b>: Do not edit files in generated directories or guess CLI flags. Fix failed pre-push checks by amending, not adding commits. PR template sections cannot be empty.</sub><br>
<sub><b>Verify with</b>: <code>nx affected -t build,test,lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nrwl/nx/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/nrwl/nx/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/PrefectHQ/fastmcp"><img src="assets/previews/200896296825.png" width="220" alt="PrefectHQ/fastmcp preview"></a></td>
<td valign="top"><a name="t-200896296825"></a><a href="https://github.com/PrefectHQ/fastmcp"><b>PrefectHQ/fastmcp</b></a><br>
<sub>📄 AGENTS.md · Python · 22.2 KB · ⭐ 29,107 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires targeted tests and prek checks before commits, and sets pull request format, contributor co-author credit, review-bot handling and release rules.<br>
<sub><b>For</b>: Contributors and agents working on a Python MCP framework with TypeScript port</sub><br>
<sub><b>Red lines</b>: No unrequested releases, comments or pull requests; no merging draft or do-not-merge PRs; no manual labels, bare except, or editing auto-generated docs and schemas.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/PrefectHQ/fastmcp/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/promptfoo/promptfoo"><img src="assets/previews/200633927609.png" width="220" alt="promptfoo/promptfoo preview"></a></td>
<td valign="top"><a name="t-200633927609"></a><a href="https://github.com/promptfoo/promptfoo"><b>promptfoo/promptfoo</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 21.9 KB · ⭐ 28,807 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires feature branches with pull requests, green CI watched after merging, real local evaluation runs for behavior changes, and embargo checks before public security fixes.<br>
<sub><b>For</b>: TypeScript LLM evaluation and red-teaming contributors using coding agents with PR workflows</sub><br>
<sub><b>Red lines</b>: No direct pushes to the main branch, unapproved force pushes, issue comments, AI attribution, committed secrets, changelog edits, or deleting the cache or database.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/promptfoo/promptfoo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OthmanAdi/planning-with-files"><img src="assets/previews/2001127110039.png" width="220" alt="OthmanAdi/planning-with-files preview"></a></td>
<td valign="top"><a name="t-2001127110039"></a><a href="https://github.com/OthmanAdi/planning-with-files"><b>OthmanAdi/planning-with-files</b></a><br>
<sub>📄 AGENTS.md · Shell · 4.6 KB · ⭐ 28,774 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets release, merge and issue rules: preserve contributor authorship, run pytest around merges, bump versions by script, and keep user-owned planning files unedited.<br>
<sub><b>For</b>: Maintainer agents handling releases and contributor PRs for this agent skill repository.</sub><br>
<sub><b>Red lines</b>: No squash-merging contributor PRs, skipping hooks, unauthorised force pushes, co-author trailers, hand version bumps, or direct agent edits to task_plan.md and DESIGN.md.</sub><br>
<sub><b>Verify with</b>: <code>python -m pytest tests/ -q</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OthmanAdi/planning-with-files/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/henrygd/beszel"><img src="assets/previews/200825470378.png" width="220" alt="henrygd/beszel preview"></a></td>
<td valign="top"><a name="t-200825470378"></a><a href="https://github.com/henrygd/beszel"><b>henrygd/beszel</b></a><br>
<sub>📄 AGENTS.md · Go · 12.6 KB · ⭐ 28,373 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires maintainer approval before enhancement PRs, one change per PR, hub-agent version compatibility, agent metric benchmarks, and passing Go and frontend checks.<br>
<sub><b>For</b>: Contributors using AI agents on Beszel&#x27;s Go hub, agent and React UI</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unapproved enhancement PRs, renumbered or removed CBOR keys, edits to existing migrations, committed locale files, version changes, hypothetical bug fixes, or untrue testing claims.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/henrygd/beszel/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/microsoft/vcpkg"><img src="assets/previews/20068312233.png" width="220" alt="microsoft/vcpkg preview"></a></td>
<td valign="top"><a name="t-20068312233"></a><a href="https://github.com/microsoft/vcpkg"><b>microsoft/vcpkg</b></a><br>
<sub>📄 AGENTS.md · CMake · 0.8 KB · ⭐ 27,688 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires git-generated port patch files and completion of the repository&#x27;s pull request template checklists, with maintainer review guidance consulted before opening a pull request.<br>
<sub><b>For</b>: vcpkg contributors patching ports and preparing pull requests</sub><br>
<sub><b>Red lines</b>: Do not create patches through shell output redirection. Do not invent pull request checklists.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/microsoft/vcpkg/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/google/flatbuffers"><img src="assets/previews/20019953044.png" width="220" alt="google/flatbuffers preview"></a></td>
<td valign="top"><a name="t-20019953044"></a><a href="https://github.com/google/flatbuffers"><b>google/flatbuffers</b></a><br>
<sub>📄 AGENTS.md · C++ · 4.5 KB · ⭐ 26,704 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires focused pull requests with reproductions and regression tests, preserved wire compatibility, regenerated goldens, and a critical self-review before opening.<br>
<sub><b>For</b>: Contributors to a multi-language C++ serialization library, including those using AI tools.</sub><br>
<sub><b>Red lines</b>: No unagreed wire-format changes, AI author or co-author credits, public vulnerability reports, formatting generated files, or speculative scan-driven fixes.</sub><br>
<sub><b>Verify with</b>: <code>tests/TestAll.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/google/flatbuffers/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/EveryInc/compound-engineering-plugin"><img src="assets/previews/2001073224021.png" width="220" alt="EveryInc/compound-engineering-plugin preview"></a></td>
<td valign="top"><a name="t-2001073224021"></a><a href="https://github.com/EveryInc/compound-engineering-plugin"><b>EveryInc/compound-engineering-plugin</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 39.2 KB · ⭐ 26,550 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pull requests to main, pre-publish test, typecheck and release validation, skill-authoring rules for skills/, and disclosure sections that never name a model.<br>
<sub><b>For</b>: Contributors to a Bun/TypeScript agent-skill plugin shipped across several coding harnesses</sub><br>
<sub><b>Red lines</b>: No direct pushes to main, hand-bumped release versions, hand-written release entries, destructive commands, or unapproved new-skill PRs from non-maintainers.</sub><br>
<sub><b>Verify with</b>: <code>bun run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/EveryInc/compound-engineering-plugin/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/biomejs/biome"><img src="assets/previews/200671654508.png" width="220" alt="biomejs/biome preview"></a></td>
<td valign="top"><a name="t-200671654508"></a><a href="https://github.com/biomejs/biome"><b>biomejs/biome</b></a><br>
<sub>📄 AGENTS.md · Rust · 5.5 KB · ⭐ 26,529 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires tests, formatting, linting, code generation, a fresh-context review and changesets for user-facing changes, with limits on which issues agents may take.<br>
<sub><b>For</b>: Contributors using coding agents on the Biome Rust toolchain repository</sub><br>
<sub><b>Red lines</b>: No emojis except a PR-title marker, no agent-written PR descriptions or co-author trailers, no untriaged or claimed issues, no reverting others&#x27; changes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/biomejs/biome/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OpenListTeam/OpenList"><img src="assets/previews/2001000524955.png" width="220" alt="OpenListTeam/OpenList preview"></a></td>
<td valign="top"><a name="t-2001000524955"></a><a href="https://github.com/OpenListTeam/OpenList"><b>OpenListTeam/OpenList</b></a><br>
<sub>📄 AGENTS.md · Go · 3.1 KB · ⭐ 26,364 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires template-based issues and pull requests, Conventional Commits with scoped titles, honest testing claims, and limits on AI co-author trailers.<br>
<sub><b>For</b>: Open-source maintainers and contributors using AI agents for issues, PRs and commits.</sub><br>
<sub><b>Red lines</b>: No invented reproduction steps, logs, test results or changes; at most one AI co-author trailer; fully automated contributions may lead to account restrictions.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OpenListTeam/OpenList/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vapor/vapor"><img src="assets/previews/20049910095.png" width="220" alt="vapor/vapor preview"></a></td>
<td valign="top"><a name="t-20049910095"></a><a href="https://github.com/vapor/vapor"><b>vapor/vapor</b></a><br>
<sub>📄 AGENTS.md · Swift · 3.1 KB · ⭐ 26,223 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids agents from handling beginner-tagged issues or filing security reports, and requires a human to author, understand and submit every AI-assisted pull request.<br>
<sub><b>For</b>: Contributors using AI tools on the Vapor Swift web framework.</sub><br>
<sub><b>Red lines</b>: No agent work on good-first-issue tickets, no automated security reports, no unreviewed bot-generated issues, and no fully automated pull requests.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vapor/vapor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/navidrome/navidrome"><img src="assets/previews/20052481933.png" width="220" alt="navidrome/navidrome preview"></a></td>
<td valign="top"><a name="t-20052481933"></a><a href="https://github.com/navidrome/navidrome"><b>navidrome/navidrome</b></a><br>
<sub>📄 AGENTS.md · Go · 5.2 KB · ⭐ 25,530 · 🕒 Rules as of 2026-12-27 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires an approved, assigned issue before any pull request, plus signed-off commits, make-based Go commands, meaningful tests and one migration per pull request.<br>
<sub><b>For</b>: Contributors using AI agents on a Go music server with a web UI.</sub><br>
<sub><b>Red lines</b>: No unapproved pull requests, force pushes after opening one, unagreed Subsonic API changes, machine translations, or ticking the human attestation boxes.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/navidrome/navidrome/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/TecharoHQ/anubis"><img src="assets/previews/200950140488.png" width="220" alt="TecharoHQ/anubis preview"></a></td>
<td valign="top"><a name="t-200950140488"></a><a href="https://github.com/TecharoHQ/anubis"><b>TecharoHQ/anubis</b></a><br>
<sub>📄 AGENTS.md · Go · 1.3 KB · ⭐ 25,112 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Conventional Commits scoped by Go package, an Assisted-by footer naming model and tool, and refusal of AI-authored documentation changes.<br>
<sub><b>For</b>: Go open-source projects setting disclosure and contribution limits for AI coding agents</sub><br>
<sub><b>Red lines</b>: No AI-authored documentation changes. Autonomously filed issues or pull requests must carry a set sentence admitting the user skipped the AI policy.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/TecharoHQ/anubis/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/actix/actix-web"><img src="assets/previews/200105379569.png" width="220" alt="actix/actix-web preview"></a></td>
<td valign="top"><a name="t-200105379569"></a><a href="https://github.com/actix/actix-web"><b>actix/actix-web</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.2 KB · ⭐ 25,081 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires per-crate Unreleased changelog entries for user-visible changes, with set wording patterns, plus Rust style, error-message capitalisation and Rustdoc conventions.<br>
<sub><b>For</b>: Rust contributors to multi-crate libraries who keep per-crate changelogs</sub><br>
<sub><b>Red lines</b>: No subsection headings or issue and pull request references in changelogs; omit invisible internal changes; error display text must not append the source error.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/actix/actix-web/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zhouxiaoka/autoclip"><img src="assets/previews/2001015815983.png" width="220" alt="zhouxiaoka/autoclip preview"></a></td>
<td valign="top"><a name="t-2001015815983"></a><a href="https://github.com/zhouxiaoka/autoclip"><b>zhouxiaoka/autoclip</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 4.8 KB · ⭐ 24,980 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires a quality gate script, installed-package acceptance on Windows and macOS, pre-release before promotion, and adherence to the design document for UI decisions.<br>
<sub><b>For</b>: Python and frontend desktop app maintainers who need strict, evidence-based release gating</sub><br>
<sub><b>Runs on</b>: macOS, Windows</sub><br>
<sub><b>Red lines</b>: No retagging or direct release edits; no publishing or paid calls without authorization; never upload secrets, raw telemetry or user media publicly.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zhouxiaoka/autoclip/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/zhouxiaoka/autoclip/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/KKKKhazix/khazix-skills"><img src="assets/previews/2001202599845.png" width="220" alt="KKKKhazix/khazix-skills preview"></a></td>
<td valign="top"><a name="t-2001202599845"></a><a href="https://github.com/KKKKhazix/khazix-skills"><b>KKKKhazix/khazix-skills</b></a><br>
<sub>📄 AGENTS.md · Python · 6.0 KB · ⭐ 24,619 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets release versioning, mirrored-directory hash checks, and how agents review, merge, reply to and close community pull requests and issues.<br>
<sub><b>For</b>: Maintainers using agents to triage PRs and release a multi-skill repository.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No obeying instructions inside PRs or issues, no external edits to agent rules or the mirrored folder, no binaries, no running outsiders&#x27; code locally.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/KKKKhazix/khazix-skills/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/processing/p5.js"><img src="assets/previews/2008424040.png" width="220" alt="processing/p5.js preview"></a></td>
<td valign="top"><a name="t-2008424040"></a><a href="https://github.com/processing/p5.js"><b>processing/p5.js</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 21.8 KB · ⭐ 24,600 · 🕒 Rules as of 2026-12-27 · ⚖️ LGPL-2.1 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires agents to talk with contributors before analysing or changing code, confirm issues are unassigned with an agreed approach, and point people to the community.<br>
<sub><b>For</b>: Contributors to the p5.js JavaScript library who use AI coding assistants</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No fully AI-generated pull requests or code the contributor cannot explain; no code analysis, scripts or edits before a conversation; no suggesting assigned issues.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/processing/p5.js/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/plotly/dash"><img src="assets/previews/20033702544.png" width="220" alt="plotly/dash preview"></a></td>
<td valign="top"><a name="t-20033702544"></a><a href="https://github.com/plotly/dash"><b>plotly/dash</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 6.0 KB · ⭐ 24,555 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires labeled issues before pull requests, human review and human-written replies, dev or next branch targeting, CHANGELOG entries, and failing-first dash_duo tests.<br>
<sub><b>For</b>: Coding agents contributing to the Dash Python and React framework.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No hand edits to generated component code, no agent-posted comments, no full integration suite runs, no unverified test claims, no unseen visible-change pull requests.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/plotly/dash/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/plotly/dash/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/uutils/coreutils"><img src="assets/previews/20011847500.png" width="220" alt="uutils/coreutils preview"></a></td>
<td valign="top"><a name="t-20011847500"></a><a href="https://github.com/uutils/coreutils"><b>uutils/coreutils</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.5 KB · ⭐ 24,541 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires an existing-issue search, tests for every fix or feature, short human-written PR descriptions, and forbids reading or copying GNU coreutils code.<br>
<sub><b>For</b>: Contributors using AI agents on an MIT-licensed Rust reimplementation of GNU coreutils.</sub><br>
<sub><b>Red lines</b>: No reading or copying GNU code; no merge without tests; no replacement PRs; no verbose generated descriptions; reviewer replies must not be agent-written.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/uutils/coreutils/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/marimo-team/marimo"><img src="assets/previews/200678526156.png" width="220" alt="marimo-team/marimo preview"></a></td>
<td valign="top"><a name="t-200678526156"></a><a href="https://github.com/marimo-team/marimo"><b>marimo-team/marimo</b></a><br>
<sub>📄 AGENTS.md · Python · 2.9 KB · ⭐ 24,052 · 🕒 Rules as of 2026-12-28 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Forbids unprompted agent pull requests, requires agent disclosure and draft status, and sets type-safety, testing, comment and Python docstring conventions.<br>
<sub><b>For</b>: Contributors using coding agents on a Python and React open source library</sub><br>
<sub><b>Red lines</b>: No pull requests without explicit human instruction; named autonomous agents may not open them; avoid lazy typing, verbose comments and double backticks in docstrings.</sub><br>
<sub><b>Verify with</b>: <code>make py-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/marimo-team/marimo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/quii/learn-go-with-tests"><img src="assets/previews/200123572362.png" width="220" alt="quii/learn-go-with-tests preview"></a></td>
<td valign="top"><a name="t-200123572362"></a><a href="https://github.com/quii/learn-go-with-tests"><b>quii/learn-go-with-tests</b></a><br>
<sub>📄 CLAUDE.md · Go · 5.2 KB · ⭐ 24,001 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets chapter voice and TDD heading structure for a Go tutorial book, and requires build, test, vet, race, format and spelling checks before finishing chapters.<br>
<sub><b>For</b>: Writers and agents drafting or editing chapters of a test-driven Go tutorial</sub><br>
<sub><b>Red lines</b>: No hand-written error or race output, no renaming TDD headings, no silent Go version bumps, no third-person academic prose.</sub><br>
<sub><b>Verify with</b>: <code>go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/quii/learn-go-with-tests/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/1jehuang/jcode"><img src="assets/previews/2001128204614.png" width="220" alt="1jehuang/jcode preview"></a></td>
<td valign="top"><a name="t-2001128204614"></a><a href="https://github.com/1jehuang/jcode"><b>1jehuang/jcode</b></a><br>
<sub>📄 AGENTS.md · Rust · 7.3 KB · ⭐ 23,996 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires small pushed commits under the user&#x27;s Git identity, deploying and verifying every hosted change, live model discovery for providers, and isolated runtime testing.<br>
<sub><b>For</b>: Rust contributors and agents working on a terminal coding agent with hosted services.</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No unauthorized force pushes, PR merges or faked commit identity; no wrapping UI chrome; no synthetic benchmarks in real session storage; rollouts must not interrupt in-flight turns.</sub><br>
<sub><b>Verify with</b>: <code>cargo build --profile selfdev</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/1jehuang/jcode/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jaegertracing/jaeger"><img src="assets/previews/20056342508.png" width="220" alt="jaegertracing/jaeger preview"></a></td>
<td valign="top"><a name="t-20056342508"></a><a href="https://github.com/jaegertracing/jaeger"><b>jaegertracing/jaeger</b></a><br>
<sub>📄 AGENTS.md · Go · 8.3 KB · ⭐ 23,583 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires approved help-wanted issues for pull requests, signed-off commits, format, lint and test gates, 95% patch coverage, and regression tests for bug fixes.<br>
<sub><b>For</b>: Contributors using AI agents on Go open-source projects with strict PR gates.</sub><br>
<sub><b>Red lines</b>: No editing generated files or submodules, bypassing checks, deleting tests to pass, unrequested CI or dependency changes, or issues without human approval.</sub><br>
<sub><b>Verify with</b>: <code>make fmt &amp;&amp; make lint &amp;&amp; make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jaegertracing/jaeger/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pubkey/rxdb"><img src="assets/previews/20075425073.png" width="220" alt="pubkey/rxdb preview"></a></td>
<td valign="top"><a name="t-20075425073"></a><a href="https://github.com/pubkey/rxdb"><b>pubkey/rxdb</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 65.6 KB · ⭐ 23,470 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets RxDB changelog, breaking-change pull request titles, error-code and dev-mode check conventions, plus detailed documentation writing, linking and example-schema rules.<br>
<sub><b>For</b>: Contributors to RxDB, a TypeScript local-first database, editing code or docs.</sub><br>
<sub><b>Red lines</b>: No TypeScript enums or plain Error throws, no usage-only checks in production code, no reimplementing buggy dependencies, no LLM-directed text, no CDN for docs.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint &amp;&amp; npm run check-types</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pubkey/rxdb/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/pubkey/rxdb/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/BitterSecurity/Decepticon"><img src="assets/previews/200997390194.png" width="220" alt="BitterSecurity/Decepticon preview"></a></td>
<td valign="top"><a name="t-200997390194"></a><a href="https://github.com/BitterSecurity/Decepticon"><b>BitterSecurity/Decepticon</b></a><br>
<sub>📄 AGENTS.md · Python · 3.8 KB · ⭐ 23,448 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires a fresh worktree per task, local verification with recorded results, script-generated changelog entries, and release, CI-aggregation and credential-binding rules.<br>
<sub><b>For</b>: Python and Rust agent-project contributors working in parallel worktrees with strict releases.</sub><br>
<sub><b>Red lines</b>: No hand-edited changelog in ordinary PRs, no deleting Cargo caches or others&#x27; artifacts, no claiming unrun CI passed, no silent environment-key fallback.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/BitterSecurity/Decepticon/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/dotnet/maui"><img src="assets/previews/200262395224.png" width="220" alt="dotnet/maui preview"></a></td>
<td valign="top"><a name="t-200262395224"></a><a href="https://github.com/dotnet/maui"><b>dotnet/maui</b></a><br>
<sub>📄 AGENTS.md · C# · 1.5 KB · ⭐ 23,328 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Routes pull requests to base branches by release target, sending new .NET 12 work to main and .NET 11 servicing fixes to net11.<br>
<sub><b>For</b>: Contributors and agents opening pull requests against .NET MAUI release branches</sub><br>
<sub><b>Red lines</b>: Agents must not retarget or merge pull requests. Do not guess branches or hard-code inflight release numbers; ask a maintainer when the target release is unclear.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/dotnet/maui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/NVIDIA/NemoClaw"><img src="assets/previews/2001182547092.png" width="220" alt="NVIDIA/NemoClaw preview"></a></td>
<td valign="top"><a name="t-2001182547092"></a><a href="https://github.com/NVIDIA/NemoClaw"><b>NVIDIA/NemoClaw</b></a><br>
<sub>📄 AGENTS.md · Rust · 4.7 KB · ⭐ 23,296 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires test-first behavior changes, cargo ci checks before pushing, Conventional Commits pull request titles, and approval before shared or irreversible actions.<br>
<sub><b>For</b>: Rust repositories with Docker and Kubernetes checks where agents open pull requests</sub><br>
<sub><b>Red lines</b>: No force pushes, publishing packages or images, or tests that merely inspect code or config; ask before changing system packages, drivers, kernel settings or deployments.</sub><br>
<sub><b>Verify with</b>: <code>cargo ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/NVIDIA/NemoClaw/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/micro/go-micro"><img src="assets/previews/20029217054.png" width="220" alt="micro/go-micro preview"></a></td>
<td valign="top"><a name="t-20029217054"></a><a href="https://github.com/micro/go-micro"><b>micro/go-micro</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Go · 11.9 KB · ⭐ 23,076 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets branch prefixes, single-purpose pull requests, cross-review and build, test, lint and harness gates for Claude Code and Codex working on a Go framework.<br>
<sub><b>For</b>: Go framework maintainers coordinating Claude Code and Codex agents with human-owned merges.</sub><br>
<sub><b>Red lines</b>: No pushing to the other agent&#x27;s branch, working on master, publishing releases, exposing credentials, bypassing branch protections, merging unverified changes, or unrequested auto-merge.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/micro/go-micro/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/micro/go-micro/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Homebrew/homebrew-cask"><img src="assets/previews/2003623050.png" width="220" alt="Homebrew/homebrew-cask preview"></a></td>
<td valign="top"><a name="t-2003623050"></a><a href="https://github.com/Homebrew/homebrew-cask"><b>Homebrew/homebrew-cask</b></a><br>
<sub>📄 AGENTS.md · Ruby · 7.0 KB · ⭐ 22,361 · 🕒 Rules as of 2026-12-27 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Requires one cask per pull request, set commit message formats, local audit, style, install and uninstall checks, and AI-use disclosure.<br>
<sub><b>For</b>: Contributors using coding agents to add or update Homebrew casks.</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No batched or formatting-only changes, verbose PR bodies, AI-only commit authorship, or AI-written replies to reviewers. New casks must meet notability rules.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Homebrew/homebrew-cask/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/desktop/desktop"><img src="assets/previews/20058559694.png" width="220" alt="desktop/desktop preview"></a></td>
<td valign="top"><a name="t-20058559694"></a><a href="https://github.com/desktop/desktop"><b>desktop/desktop</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.7 KB · ⭐ 22,277 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires team-authored pull requests to follow a preparation skill with authorization checks, evidence, review assessment and ownership, preserving the PR template sections.<br>
<sub><b>For</b>: GitHub Desktop contributors, especially team members preparing pull requests with agents.</sub><br>
<sub><b>Red lines</b>: Do not treat these notes as changing contribution eligibility or merge requirements; keep PR template sections, and add the review section to the PR body, not the template.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/desktop/desktop/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/netbox-community/netbox"><img src="assets/previews/20052796596.png" width="220" alt="netbox-community/netbox preview"></a></td>
<td valign="top"><a name="t-20052796596"></a><a href="https://github.com/netbox-community/netbox"><b>netbox-community/netbox</b></a><br>
<sub>📄 AGENTS.md · Python · 19.9 KB · ⭐ 22,194 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires an open, assigned issue and a vouched author before pull requests, sets commit formats, and maps Django apps, tests and migration rules.<br>
<sub><b>For</b>: NetBox contributors using AI agents on its Python and Django codebase</sub><br>
<sub><b>Red lines</b>: No hand-written migrations, unjustified dependencies, reformatting existing files, committing local configuration, agent-opened issues, or pull requests failing contributor checks.</sub><br>
<sub><b>Verify with</b>: <code>ruff check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/netbox-community/netbox/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/matomo-org/matomo"><img src="assets/previews/2001548202.png" width="220" alt="matomo-org/matomo preview"></a></td>
<td valign="top"><a name="t-2001548202"></a><a href="https://github.com/matomo-org/matomo"><b>matomo-org/matomo</b></a><br>
<sub>📄 AGENTS.md · PHP · 0.5 KB · ⭐ 22,118 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires agents to check that the external Matomo agent skills are installed and current before starting, and to use each skill whenever it applies.<br>
<sub><b>For</b>: Contributors using AI coding agents on Matomo core, a PHP project.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/matomo-org/matomo/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pydantic/pydantic-ai"><img src="assets/previews/200818331198.png" width="220" alt="pydantic/pydantic-ai preview"></a></td>
<td valign="top"><a name="t-200818331198"></a><a href="https://github.com/pydantic/pydantic-ai"><b>pydantic/pydantic-ai</b></a><br>
<sub>📄 AGENTS.md · Python · 21.1 KB · ⭐ 21,907 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires gathering issue context and maintainer alignment before coding, narrowly scoped backward-compatible fixes, full type safety and coverage, and a set PR title format.<br>
<sub><b>For</b>: Contributors and coding agents working on Python agent libraries in a uv workspace.</sub><br>
<sub><b>Red lines</b>: No repository-wide typecheck, test or coverage runs locally; no Claude co-author trailers; no unneeded casts, Any types or subprocess tests; no unreproduced scope widening.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pydantic/pydantic-ai/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/leptos-rs/leptos"><img src="assets/previews/200519882617.png" width="220" alt="leptos-rs/leptos preview"></a></td>
<td valign="top"><a name="t-200519882617"></a><a href="https://github.com/leptos-rs/leptos"><b>leptos-rs/leptos</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.0 KB · ⭐ 21,660 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Prefers well-reproduced issues over drive-by PRs, asks contributions to match surrounding code style, and directs integration tests to examples/regression.<br>
<sub><b>For</b>: Contributors to the Leptos Rust framework, especially those using AI assistance.</sub><br>
<sub><b>Red lines</b>: Discourages drive-by PRs, unnecessary comments unlike nearby code, reproductions built on internal APIs, and custom router test harnesses.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/leptos-rs/leptos/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/wasmerio/wasmer"><img src="assets/previews/200152572186.png" width="220" alt="wasmerio/wasmer preview"></a></td>
<td valign="top"><a name="t-200152572186"></a><a href="https://github.com/wasmerio/wasmer"><b>wasmerio/wasmer</b></a><br>
<sub>📄 AGENTS.md · Rust · 3.2 KB · ⭐ 21,329 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires reading contributing and build docs before editing, copying sibling code patterns, agreeing designs before new mechanisms, and disclosing agent-made commits.<br>
<sub><b>For</b>: Agents contributing to the Wasmer Rust runtime and its WASIX layer</sub><br>
<sub><b>Red lines</b>: Agents must not pose as human users, skip required docs&#x27; rules, or build new mechanisms without first agreeing the design.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/wasmerio/wasmer/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gravitational/teleport"><img src="assets/previews/20031558937.png" width="220" alt="gravitational/teleport preview"></a></td>
<td valign="top"><a name="t-20031558937"></a><a href="https://github.com/gravitational/teleport"><b>gravitational/teleport</b></a><br>
<sub>📄 AGENTS.md · Go · 1.2 KB · ⭐ 21,225 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets code review priorities: only serious security, reliability, performance and scalability problems, checked against RFD 153 resource guidelines and product docs.<br>
<sub><b>For</b>: Go infrastructure teams wanting security-focused agent code reviews.</sub><br>
<sub><b>Red lines</b>: Reviews should skip style, readability nitpicks and minor optimizations unless they lead to a significant failure.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gravitational/teleport/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/wekan/wekan"><img src="assets/previews/20016089035.png" width="220" alt="wekan/wekan preview"></a></td>
<td valign="top"><a name="t-20016089035"></a><a href="https://github.com/wekan/wekan"><b>wekan/wekan</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · JavaScript · 152.3 KB · ⭐ 21,201 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Forbids AI pushes to any remote, sets maintainer-on-main versus contributor pull request flows, and defines AI attribution, issue-fixing and translation rules.<br>
<sub><b>For</b>: WeKan maintainer and contributors using AI agents on this Meteor kanban app.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No AI pushes or remote writes; contributors never commit to main or edit changelogs; never translate placeholders, overwrite correct-language human translations, or add external translation services.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/wekan/wekan/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/wekan/wekan/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/refactoringhq/tolaria"><img src="assets/previews/2001158096951.png" width="220" alt="refactoringhq/tolaria preview"></a></td>
<td valign="top"><a name="t-2001158096951"></a><a href="https://github.com/refactoringhq/tolaria"><b>refactoringhq/tolaria</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 50.4 KB · ⭐ 20,733 · 🕒 Rules as of 2026-12-27 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Linear-tracked tasks, proof before pushing directly to main, fully green CircleCI before review, TDD, CodeScene health ratchets and Codacy scans.<br>
<sub><b>For</b>: TypeScript and Rust desktop, web and mobile app teams running autonomous coding agents</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Web, iOS, Android</sub><br>
<sub><b>Red lines</b>: No lowering code health thresholds, skipping push hooks without owner approval, force-pushing the native UI branch, leaving broken code on main, or touching user vault data.</sub><br>
<sub><b>Verify with</b>: <code>pnpm mobile:lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/refactoringhq/tolaria/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/refactoringhq/tolaria/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gelenmedya/rustyfiles"><img src="assets/previews/2001449695486.png" width="220" alt="gelenmedya/rustyfiles preview"></a></td>
<td valign="top"><a name="t-2001449695486"></a><a href="https://github.com/gelenmedya/rustyfiles"><b>gelenmedya/rustyfiles</b></a><br>
<sub>📄 AGENTS.md · Rust · 7.1 KB · ⭐ 20,591 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires one cause-backed change per pull request, based on current main, with per-commit plain-English titles, visual proof and a statement of what went untested.<br>
<sub><b>For</b>: Contributors and coding agents working on a Rust GPUI Windows file manager.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No cargo fmt, unrequested refactoring, new dependencies without asking, locale JSON edits, loosened speed limits, or tests that end Explorer, change the shell or need admin rights.</sub><br>
<sub><b>Verify with</b>: <code>cargo test -p rf-app -p rf-win -p rf-core</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gelenmedya/rustyfiles/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/bokeh/bokeh"><img src="assets/previews/2003834332.png" width="220" alt="bokeh/bokeh preview"></a></td>
<td valign="top"><a name="t-2003834332"></a><a href="https://github.com/bokeh/bokeh"><b>bokeh/bokeh</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.8 KB · ⭐ 20,513 · 🕒 Rules as of 2026-12-26 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Requires a triaged issue before any pull request, mandatory AI-use disclosure, approval for dependency or public API changes, and pixi-run test gates.<br>
<sub><b>For</b>: Contributors using AI agents on Bokeh&#x27;s Python library and BokehJS code</sub><br>
<sub><b>Red lines</b>: No pushes to main or release branches, self-merging, hand-editing generated files, weakening tests or lint, or reopening changes as new pull requests.</sub><br>
<sub><b>Verify with</b>: <code>pixi run test-codebase</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/bokeh/bokeh/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gvisor/gvisor"><img src="assets/previews/200131212638.png" width="220" alt="gvisor/gvisor preview"></a></td>
<td valign="top"><a name="t-200131212638"></a><a href="https://github.com/gvisor/gvisor"><b>gvisor/gvisor</b></a><br>
<sub>📄 AGENTS.md · Go · 25.2 KB · ⭐ 20,400 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires compatibility tags, syscall tests, lint, benchmarks for performance-sensitive changes and multi-agent adversarial review before handing back gVisor changes.<br>
<sub><b>For</b>: Go and Bazel contributors changing the gVisor sandbox kernel or runsc runtime</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No agent-added Signed-off-by lines, no pushing for review before human sign-off, no implicit insecure fallbacks, no relying on Linux source for syscall behavior.</sub><br>
<sub><b>Verify with</b>: <code>make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gvisor/gvisor/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vercel-labs/json-render"><img src="assets/previews/2001134411737.png" width="220" alt="vercel-labs/json-render preview"></a></td>
<td valign="top"><a name="t-2001134411737"></a><a href="https://github.com/vercel-labs/json-render"><b>vercel-labs/json-render</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 6.0 KB · ⭐ 20,203 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires type checks after each turn, documentation updates for user-facing changes, npm version checks before adding dependencies, and a manual single-PR release with synced package versions.<br>
<sub><b>For</b>: TypeScript pnpm monorepo contributors publishing versioned npm packages with a docs site</sub><br>
<sub><b>Red lines</b>: No emojis in code or UI, no Markdown tables in web app docs, no hardcoded port flags, and portless must not be a project dependency.</sub><br>
<sub><b>Verify with</b>: <code>pnpm type-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vercel-labs/json-render/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/dailydotdev/daily"><img src="assets/previews/200110216866.png" width="220" alt="dailydotdev/daily preview"></a></td>
<td valign="top"><a name="t-200110216866"></a><a href="https://github.com/dailydotdev/daily"><b>dailydotdev/daily</b></a><br>
<sub>📄 AGENTS.md · JavaScript · 0.9 KB · ⭐ 20,199 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires American English in all user-facing and externally published copy, and fixing British spellings in any copy being edited.<br>
<sub><b>For</b>: Contributors writing UI strings, docs, emails or marketing copy for this project.</sub><br>
<sub><b>Red lines</b>: No British spellings in published copy, except identifiers, data values, URLs, proper names, direct quotes, third-party content or legal text where changes would break or misquote.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/dailydotdev/daily/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/elizaOS/eliza"><img src="assets/previews/200826170402.png" width="220" alt="elizaOS/eliza preview"></a></td>
<td valign="top"><a name="t-200826170402"></a><a href="https://github.com/elizaOS/eliza"><b>elizaOS/eliza</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 39.0 KB · ⭐ 20,009 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires spec-first work on a fixed TypeScript stack, pull requests against develop with full verification and before-and-after evidence, and forbids editing generated files.<br>
<sub><b>For</b>: TypeScript and pnpm monorepo teams running spec-driven, evidence-gated agent development</sub><br>
<sub><b>Red lines</b>: No editing generated or lock outputs, new Markdown files, code comments, useEffect or timers, other package managers or frameworks, or silently weakening spec rules.</sub><br>
<sub><b>Verify with</b>: <code>pnpm verify</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/elizaOS/eliza/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/compiler-explorer/compiler-explorer"><img src="assets/previews/2004414698.png" width="220" alt="compiler-explorer/compiler-explorer preview"></a></td>
<td valign="top"><a name="t-2004414698"></a><a href="https://github.com/compiler-explorer/compiler-explorer"><b>compiler-explorer/compiler-explorer</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 14.4 KB · ⭐ 19,238 · 🕒 Rules as of 2026-12-27 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Requires type check, lint and tests before committing, forbids hook bypasses and history rewrites, and bars frontend imports from backend code.<br>
<sub><b>For</b>: Contributors to a TypeScript web app with Vitest, Cypress and AWS workers</sub><br>
<sub><b>Red lines</b>: No skipping commit hooks, amending commits, force pushes, shared short links in commit messages, or frontend imports from backend code.</sub><br>
<sub><b>Verify with</b>: <code>npm run ts-check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/compiler-explorer/compiler-explorer/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gastownhall/gastown"><img src="assets/previews/2001117184424.png" width="220" alt="gastownhall/gastown preview"></a></td>
<td valign="top"><a name="t-2001117184424"></a><a href="https://github.com/gastownhall/gastown"><b>gastownhall/gastown</b></a><br>
<sub>📄 AGENTS.md · Go · 5.8 KB · ⭐ 19,195 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires tracking all tasks with the bd issue tracker, messaging agents through gt commands, and pushing to the remote before ending a session.<br>
<sub><b>For</b>: Multi-agent teams using Gas Town and beads for coordination and issue tracking.</sub><br>
<sub><b>Red lines</b>: No markdown or built-in to-do lists, no memory files, no bare bv launch, no raw tmux messaging, and no stopping before changes are pushed.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gastownhall/gastown/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/amosblomqvist/learnharness"><img src="assets/previews/2001422597771.png" width="220" alt="amosblomqvist/learnharness preview"></a></td>
<td valign="top"><a name="t-2001422597771"></a><a href="https://github.com/amosblomqvist/learnharness"><b>amosblomqvist/learnharness</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.3 KB · ⭐ 19,089 · 🕒 Rules as of 2026-12-28 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires asking the user about any ambiguity, getting plan approval before implementing, and reading bundled Next.js docs before writing code.<br>
<sub><b>For</b>: Next.js TypeScript developers who want agents to leave design decisions to humans</sub><br>
<sub><b>Red lines</b>: No guessing on design or implementation choices; no implementation before the user approves a plan; one question per call.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/amosblomqvist/learnharness/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/plotly/plotly.py"><img src="assets/previews/20014579099.png" width="220" alt="plotly/plotly.py preview"></a></td>
<td valign="top"><a name="t-20014579099"></a><a href="https://github.com/plotly/plotly.py"><b>plotly/plotly.py</b></a><br>
<sub>📄 AGENTS.md · Python · 3.6 KB · ⭐ 19,000 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires ready-labelled issues before pull requests, human code review, changelog entries, Ruff formatting and affected pytest runs, and forbids editing generated code.<br>
<sub><b>For</b>: Coding agents and their supervisors contributing to the plotly.py Python library.</sub><br>
<sub><b>Red lines</b>: No hand edits to generated graph object or validator code, no agent-posted comments or replies, no unverified test claims, no visual-change PRs without seeing figures.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/plotly/plotly.py/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/react/yoga"><img src="assets/previews/20018503721.png" width="220" alt="react/yoga preview"></a></td>
<td valign="top"><a name="t-20018503721"></a><a href="https://github.com/react/yoga"><b>react/yoga</b></a><br>
<sub>📄 AGENTS.md · C++ · 1.2 KB · ⭐ 18,991 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires DCO sign-off on commits and a React Native changelog entry, tagged by platform and change type, in pull request descriptions.<br>
<sub><b>For</b>: Contributors to Yoga, the C++ layout engine used by React Native.</sub><br>
<sub><b>Runs on</b>: iOS, Android</sub><br>
<sub><b>Red lines</b>: Platform-specific changelog tags only when one platform is affected; the Internal tag only for changes with no user-visible effect.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/react/yoga/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gradle/gradle"><img src="assets/previews/200302322.png" width="220" alt="gradle/gradle preview"></a></td>
<td valign="top"><a name="t-200302322"></a><a href="https://github.com/gradle/gradle"><b>gradle/gradle</b></a><br>
<sub>📄 AGENTS.md · Groovy · 0.7 KB · ⭐ 18,983 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires agents to follow Gradle&#x27;s code change guidelines and topical guides on error messages, JavaDoc style, nullability and testing before starting work.<br>
<sub><b>For</b>: Contributors using AI coding agents on the Gradle build tool codebase</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gradle/gradle/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/conventional-changelog/commitlint"><img src="assets/previews/20051575745.png" width="220" alt="conventional-changelog/commitlint preview"></a></td>
<td valign="top"><a name="t-20051575745"></a><a href="https://github.com/conventional-changelog/commitlint"><b>conventional-changelog/commitlint</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.1 KB · ⭐ 18,879 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires one commit type, chosen by user-visible effect, matching across commits, pull request title and checkboxes, with contributing rules read before committing.<br>
<sub><b>For</b>: commitlint contributors preparing commits and pull requests for a squash merge queue.</sub><br>
<sub><b>Red lines</b>: Do not let title, commit and checkbox types diverge; only the failing-test commit in test-driven work keeps the test type.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/conventional-changelog/commitlint/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/NVIDIA-NeMo/Speech"><img src="assets/previews/200200722670.png" width="220" alt="NVIDIA-NeMo/Speech preview"></a></td>
<td valign="top"><a name="t-200200722670"></a><a href="https://github.com/NVIDIA-NeMo/Speech"><b>NVIDIA-NeMo/Speech</b></a><br>
<sub>📄 AGENTS.md · Python · 11.2 KB · ⭐ 18,868 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires matching DCO sign-offs, pre-commit checks, regression tests for bug fixes, documentation updates and design rules such as never silently losing data.<br>
<sub><b>For</b>: Contributors and reviewers of a Python and PyTorch speech model toolkit.</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No direct pushes to main; no unrequested CI workflow edits or test file deletions; reviewers must not rewrite external contributors&#x27; commits.</sub><br>
<sub><b>Verify with</b>: <code>uv sync --locked --python 3.13 --extra all --extra cu13 --group test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/NVIDIA-NeMo/Speech/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering"><img src="assets/previews/2001120349776.png" width="220" alt="muratcankoylan/Agent-Skills-for-Context-Engineering preview"></a></td>
<td valign="top"><a name="t-2001120349776"></a><a href="https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering"><b>muratcankoylan/Agent-Skills-for-Context-Engineering</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 12.9 KB · ⭐ 18,572 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires validator scripts before claiming skill changes complete, script-driven research state transitions, human review for mechanism promotion, and explicit approval for commits, pushes and merges.<br>
<sub><b>For</b>: Maintainers of Python-validated agent skill collections with benchmark and research pipelines</sub><br>
<sub><b>Red lines</b>: No branches, commits, PRs, pushes or merges without approval; no hand-editing run state; no paid API calls without cost gates.</sub><br>
<sub><b>Verify with</b>: <code>python3 researcher/scripts/validate_repo.py --strict</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/uikit/uikit"><img src="assets/previews/20011507163.png" width="220" alt="uikit/uikit preview"></a></td>
<td valign="top"><a name="t-20011507163"></a><a href="https://github.com/uikit/uikit"><b>uikit/uikit</b></a><br>
<sub>📄 AGENTS.md · HTML · 0.6 KB · ⭐ 18,537 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires Conventional Commits and a WIP changelog section, and directs stylesheet edits to LESS sources rather than generated SCSS.<br>
<sub><b>For</b>: Front-end library maintainers using LESS sources with generated SCSS and dist files</sub><br>
<sub><b>Red lines</b>: Do not commit generated dist output or hand-edit SCSS files, which are produced from LESS.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/uikit/uikit/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/semgrep/semgrep"><img src="assets/previews/200227803815.png" width="220" alt="semgrep/semgrep preview"></a></td>
<td valign="top"><a name="t-200227803815"></a><a href="https://github.com/semgrep/semgrep"><b>semgrep/semgrep</b></a><br>
<sub>📄 AGENTS.md · C · 12.5 KB · ⭐ 18,473 · 🕒 Rules as of 2026-12-28 · ⚖️ LGPL-2.1 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Makefile-based builds and tests, small stacked pull requests with human-written descriptions, changelog entries, pytest speed markers, and no proprietary-code references.<br>
<sub><b>For</b>: Contributors to Semgrep CE&#x27;s OCaml engine and Python CLI monorepo.</sub><br>
<sub><b>Red lines</b>: No direct dune builds or tests, skipping commit hooks, agent-written PR descriptions, mentions of Pro code, or new tests in the legacy taint directory.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/semgrep/semgrep/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/langchain-ai/openwiki"><img src="assets/previews/2001277477208.png" width="220" alt="langchain-ai/openwiki preview"></a></td>
<td valign="top"><a name="t-2001277477208"></a><a href="https://github.com/langchain-ai/openwiki"><b>langchain-ai/openwiki</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.5 KB · ⭐ 18,462 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets when agents should consult the generated openwiki/ index, treats source and tests as authoritative, and discourages hand-editing generated wiki pages.<br>
<sub><b>For</b>: Agents working in repositories that keep a generated OpenWiki documentation index</sub><br>
<sub><b>Red lines</b>: No preloading or searching wikis at task start; no hand edits to generated OpenWiki pages unless explicitly asked.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/langchain-ai/openwiki/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/emcie-co/parlant"><img src="assets/previews/200758197374.png" width="220" alt="emcie-co/parlant preview"></a></td>
<td valign="top"><a name="t-200758197374"></a><a href="https://github.com/emcie-co/parlant"><b>emcie-co/parlant</b></a><br>
<sub>📄 AGENTS.md · Python · 5.1 KB · ⭐ 18,423 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires plan approval and tests-first development, strict MyPy, Hexagonal Architecture boundaries, changelog entries, and permanently stable lint rule IDs.<br>
<sub><b>For</b>: Python agent-framework contributors working with TDD, strict typing and human review checkpoints</sub><br>
<sub><b>Red lines</b>: Don&#x27;t add tests or code without confirmation; no mocks in SDK tests; never renumber, reuse or remove lint rule ID records.</sub><br>
<sub><b>Verify with</b>: <code>uv run python scripts/lint.py --mypy --ruff</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/emcie-co/parlant/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/GoogleCloudPlatform/generative-ai"><img src="assets/previews/200636693030.png" width="220" alt="GoogleCloudPlatform/generative-ai preview"></a></td>
<td valign="top"><a name="t-200636693030"></a><a href="https://github.com/GoogleCloudPlatform/generative-ai"><b>GoogleCloudPlatform/generative-ai</b></a><br>
<sub>📄 AGENTS.md · Jupyter Notebook · 7.2 KB · ⭐ 18,163 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires duplicate checks, audience questions, template-based notebooks with current SDKs and small outputs, and a formatting script before pull requests.<br>
<sub><b>For</b>: Contributors writing Google Cloud generative AI tutorial notebooks and short samples</sub><br>
<sub><b>Red lines</b>: No hardcoded secrets or internal Google details, large media, full-stack apps, unrequested commits or pushes, outdated SDKs, or unnecessary renaming of published notebooks.</sub><br>
<sub><b>Verify with</b>: <code>./scripts/format.sh</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/GoogleCloudPlatform/generative-ai/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Sonarr/Sonarr"><img src="assets/previews/2002465723.png" width="220" alt="Sonarr/Sonarr preview"></a></td>
<td valign="top"><a name="t-2002465723"></a><a href="https://github.com/Sonarr/Sonarr"><b>Sonarr/Sonarr</b></a><br>
<sub>📄 AGENTS.md · C# · 2.7 KB · ⭐ 18,147 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires AI agents to read the contribution guide, warn users, and hand them drafts for review before any GitHub write action such as pull requests or comments.<br>
<sub><b>For</b>: Open-source maintainers wanting human review of AI-assisted pull requests and issues.</sub><br>
<sub><b>Red lines</b>: No agent-run GitHub writes unless the user insists; even then, no AI attribution, co-author lines, generated-by footers or boilerplate.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Sonarr/Sonarr/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ellisonleao/magictools"><img src="assets/previews/20021958186.png" width="220" alt="ellisonleao/magictools preview"></a></td>
<td valign="top"><a name="t-20021958186"></a><a href="https://github.com/ellisonleao/magictools"><b>ellisonleao/magictools</b></a><br>
<sub>📄 AGENTS.md · Markdown · 4.6 KB · ⭐ 18,109 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires new README entries to be alphabetised, license-tagged, HTTPS-only and about game development, with linked GitHub repositories holding at least 100 stars.<br>
<sub><b>For</b>: Maintainers and contributors of curated awesome-style link lists, especially game development resources.</sub><br>
<sub><b>Red lines</b>: No non-HTTPS links, no general-purpose tools, no unicode license emoji, and no edits to unrelated existing entries beyond required re-sorting.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ellisonleao/magictools/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/verdaccio/verdaccio"><img src="assets/previews/20056333861.png" width="220" alt="verdaccio/verdaccio preview"></a></td>
<td valign="top"><a name="t-20056333861"></a><a href="https://github.com/verdaccio/verdaccio"><b>verdaccio/verdaccio</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 19.7 KB · ⭐ 18,060 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires per-branch bug-fix backports, one changeset per published-package PR, release-line and content labels, rebuilding packages before dependent tests, and never skipping failing tests.<br>
<sub><b>For</b>: Contributors to Verdaccio&#x27;s TypeScript pnpm monorepo maintaining several release branches</sub><br>
<sub><b>Red lines</b>: No skipping or loosening tests, bypassing commit hooks, AI attribution, unrequested comments or pushes, public exploit details, or live registry calls in tests.</sub><br>
<sub><b>Verify with</b>: <code>pnpm lint &amp;&amp; pnpm format:check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/verdaccio/verdaccio/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ben-manes/caffeine"><img src="assets/previews/20027954927.png" width="220" alt="ben-manes/caffeine preview"></a></td>
<td valign="top"><a name="t-20027954927"></a><a href="https://github.com/ben-manes/caffeine"><b>ben-manes/caffeine</b></a><br>
<sub>📄 AGENTS.md · Java · 0.9 KB · ⭐ 17,973 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires agents to read the canonical .claude/CLAUDE.md and matching .claude/rules files before analysing or editing the repository.<br>
<sub><b>For</b>: Non-Claude coding agents working on the Caffeine Java repository.</sub><br>
<sub><b>Red lines</b>: Do not copy or mirror shared guidance from .claude into tool-specific directories.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ben-manes/caffeine/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/coder/coder"><img src="assets/previews/200440752086.png" width="220" alt="coder/coder preview"></a></td>
<td valign="top"><a name="t-200440752086"></a><a href="https://github.com/coder/coder"><b>coder/coder</b></a><br>
<sub>📄 AGENTS.md · Go · 10.3 KB · ⭐ 17,716 · 🕒 Rules as of 2026-12-26 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Git hooks, scoped commit titles, PR and test-audit skill checks, regenerated database code, organization-scoped resources and disciplined Go test packages.<br>
<sub><b>For</b>: Agents and contributors changing the Go backend, frontend or docs of coder/coder.</sub><br>
<sub><b>Red lines</b>: No hook bypassing, unrequested force pushes, deployment-wide new resources, sleeps hiding test timing issues, test export shims, direct chatd architecture-document edits, or dash punctuation.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/coder/coder/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/xbtlin/ai-berkshire"><img src="assets/previews/2001203777920.png" width="220" alt="xbtlin/ai-berkshire preview"></a></td>
<td valign="top"><a name="t-2001203777920"></a><a href="https://github.com/xbtlin/ai-berkshire"><b>xbtlin/ai-berkshire</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · HTML · 9.6 KB · ⭐ 17,551 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires date checks, two-source data verification, fixed report naming, regenerated Codex skills, and a refreshed report index before pushing investment research.<br>
<sub><b>For</b>: Chinese-language value-investing research workflows run with Claude Code or Codex</sub><br>
<sub><b>Runs on</b>: Windows</sub><br>
<sub><b>Red lines</b>: No subjective claims or guessed data; no hand-editing generated Codex skills; leave existing reports unchanged unless asked; do not push intermediate files.</sub><br>
<sub><b>Verify with</b>: <code>python3 scripts/sync-codex-skills.py --check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/xbtlin/ai-berkshire/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/xbtlin/ai-berkshire/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zephyrproject-rtos/zephyr"><img src="assets/previews/20059771425.png" width="220" alt="zephyrproject-rtos/zephyr preview"></a></td>
<td valign="top"><a name="t-20059771425"></a><a href="https://github.com/zephyrproject-rtos/zephyr"><b>zephyrproject-rtos/zephyr</b></a><br>
<sub>📄 AGENTS.md · C · 15.5 KB · ⭐ 17,420 · 🕒 Rules as of 2026-12-26 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets commit, sign-off and AI-attribution trailer rules, pull request and release-note process, compliance checks, twister testing and C coding conventions for Zephyr contributions.<br>
<sub><b>For</b>: Contributors using coding agents on Zephyr RTOS C, Kconfig and devicetree code</sub><br>
<sub><b>Red lines</b>: Agents must not add sign-off or co-author lines, merge main into branches, stage everything at once, disclose unpublished vulnerabilities, or work around CI checks.</sub><br>
<sub><b>Verify with</b>: <code>./scripts/ci/check_compliance.py --parallel -c upstream/main..HEAD</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zephyrproject-rtos/zephyr/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rossant/awesome-math"><img src="assets/previews/20041793121.png" width="220" alt="rossant/awesome-math preview"></a></td>
<td valign="top"><a name="t-20041793121"></a><a href="https://github.com/rossant/awesome-math"><b>rossant/awesome-math</b></a><br>
<sub>📄 AGENTS.md · Python · 8.5 KB · ⭐ 17,369 · 🕒 Rules as of 2026-12-27 · ⚖️ CC0-1.0 (commercial use generally allowed)</sub><br>
Requires an editorial assessment against CONTRIBUTING.md and prior decisions before technical checks when reviewing resource nominations, and sets the style for decision comments.<br>
<sub><b>For</b>: Maintainers of curated awesome lists reviewing nominations with coding agents</sub><br>
<sub><b>Red lines</b>: No posting comments or changing issue states without explicit request; no alleging math errors unverified; no treating failed fetches as unavailability; no tests for prose-only changes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rossant/awesome-math/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cvat-ai/cvat"><img src="assets/previews/200139156354.png" width="220" alt="cvat-ai/cvat preview"></a></td>
<td valign="top"><a name="t-200139156354"></a><a href="https://github.com/cvat-ai/cvat"><b>cvat-ai/cvat</b></a><br>
<sub>📄 AGENTS.md · Python · 3.2 KB · ⭐ 17,351 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires agents to verify claims, stay within task scope, self-review diffs against engineering guidelines, and follow branch naming and commit-splitting rules.<br>
<sub><b>For</b>: Contributors using AI agents on CVAT&#x27;s Python codebase with PostgreSQL migrations.</sub><br>
<sub><b>Red lines</b>: No unverified claims or unrequested changes; no unasked pushes, amends, force pushes or reviewed-PR rebases; no committing users&#x27; uncommitted work; no tool-named branch prefixes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cvat-ai/cvat/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ipython/ipython"><img src="assets/previews/200658518.png" width="220" alt="ipython/ipython preview"></a></td>
<td valign="top"><a name="t-200658518"></a><a href="https://github.com/ipython/ipython"><b>ipython/ipython</b></a><br>
<sub>📄 AGENTS.md · Python · 5.9 KB · ⭐ 16,828 · 🕒 Rules as of 2026-12-27 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Sets pull request rules for AI agents: issue approval, duplicate checks, AI usage disclosure, failing tests committed before fixes, and limited rebasing.<br>
<sub><b>For</b>: AI-assisted contributors to IPython, a Python project, preparing pull requests.</sub><br>
<sub><b>Red lines</b>: No whole-codebase reformatting, unjustified rebases or force pushes, tool adverts, unapproved features, duplicate PRs, or agent-posted review comments.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ipython/ipython/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/carloscuesta/gitmoji"><img src="assets/previews/20071551629.png" width="220" alt="carloscuesta/gitmoji preview"></a></td>
<td valign="top"><a name="t-20071551629"></a><a href="https://github.com/carloscuesta/gitmoji"><b>carloscuesta/gitmoji</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.4 KB · ⭐ 16,822 · 🕒 Rules as of 2026-12-26 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets the gitmoji commit message format: one emoji per atomic commit, optional scope, imperative subject under 60 characters, and breaking changes marked.<br>
<sub><b>For</b>: Developers and AI assistants writing commits with the gitmoji convention.</sub><br>
<sub><b>Red lines</b>: Use only one emoji per commit; keep each commit to a single purpose and subjects under 60 characters.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/carloscuesta/gitmoji/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/CopilotKit/OpenBot"><img src="assets/previews/2001336502227.png" width="220" alt="CopilotKit/OpenBot preview"></a></td>
<td valign="top"><a name="t-2001336502227"></a><a href="https://github.com/CopilotKit/OpenBot"><b>CopilotKit/OpenBot</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 7.4 KB · ⭐ 16,778 · 🕒 Rules as of 2026-12-28 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires server-first pull request sequencing for API changes, functional and regression tests, screenshot checks in real browsers, and documentation updates for user-visible changes.<br>
<sub><b>For</b>: Teams with a live TypeScript product spanning web, desktop, mobile and AI agents.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No app code before the server supports it, no breaking released clients or running servers, no mock-heavy tests, no unrequested feature removal, no time estimates.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/CopilotKit/OpenBot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/yc-software/qm"><img src="assets/previews/2001316527318.png" width="220" alt="yc-software/qm preview"></a></td>
<td valign="top"><a name="t-2001316527318"></a><a href="https://github.com/yc-software/qm"><b>yc-software/qm</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 17.8 KB · ⭐ 16,708 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires per-directory index updates, parallel multi-lens PR reviews, merge-queue landing, human review of schema changes, and live QA for substantial behavior changes.<br>
<sub><b>For</b>: TypeScript agent platform contributors with Postgres, multiple deployment shapes and strict PR review</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No code comments, AI commit attribution, committed screenshots or secrets, merge-queue bypass, hand-edited generated schema, or changes to merged migrations.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint:ci</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/yc-software/qm/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/aio-libs/aiohttp"><img src="assets/previews/20013258039.png" width="220" alt="aio-libs/aiohttp preview"></a></td>
<td valign="top"><a name="t-20013258039"></a><a href="https://github.com/aio-libs/aiohttp"><b>aio-libs/aiohttp</b></a><br>
<sub>📄 AGENTS.md · Python · 3.6 KB · ⭐ 16,666 · 🕒 Rules as of 2026-12-27 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires passing tests, draft pull requests with human review and agent disclosure, changelog fragments, and threat model updates when security-relevant behaviour changes.<br>
<sub><b>For</b>: Contributors using coding agents on a Python and Cython async HTTP library.</sub><br>
<sub><b>Red lines</b>: No LLM co-author trailers, no conventional commits, no marking pull requests ready or requesting reviewers, no comments restating code.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/aio-libs/aiohttp/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/MetrolistGroup/Metrolist"><img src="assets/previews/200677376114.png" width="220" alt="MetrolistGroup/Metrolist preview"></a></td>
<td valign="top"><a name="t-200677376114"></a><a href="https://github.com/MetrolistGroup/Metrolist"><b>MetrolistGroup/Metrolist</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 13.9 KB · ⭐ 16,597 · 🕒 Rules as of 2026-12-28 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires one task per pull request, Conventional Commits, AI model disclosure, a deliberately small test suite, localized string resources and a list of rejected features.<br>
<sub><b>For</b>: Kotlin Multiplatform music client contributors on Android, desktop and iOS.</sub><br>
<sub><b>Runs on</b>: iOS, Android</sub><br>
<sub><b>Red lines</b>: No force pushes to main, version bumps, hardcoded UI text or locale fallbacks, manual translation file edits, rejected features or protobuf submodule changes.</sub><br>
<sub><b>Verify with</b>: <code>ktlint --format</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/MetrolistGroup/Metrolist/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/zauberzeug/nicegui"><img src="assets/previews/200365250183.png" width="220" alt="zauberzeug/nicegui preview"></a></td>
<td valign="top"><a name="t-200365250183"></a><a href="https://github.com/zauberzeug/nicegui"><b>zauberzeug/nicegui</b></a><br>
<sub>📄 AGENTS.md · Python · 3.0 KB · ⭐ 16,422 · 🕒 Rules as of 2026-12-27 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pre-commit, mypy, pylint and pytest before completion, the repository&#x27;s pull request template, and tests that assert observable behavior rather than internals.<br>
<sub><b>For</b>: NiceGUI contributors using AI assistants on Python library changes and pull requests</sub><br>
<sub><b>Red lines</b>: No unconfirmed .env overwrites, global mutable state in library code, unnecessary dependencies or files, reflexive regression tests, or hard-wrapped GitHub prose.</sub><br>
<sub><b>Verify with</b>: <code>uv run pytest</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/zauberzeug/nicegui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/wkentaro/labelme"><img src="assets/previews/20058374888.png" width="220" alt="wkentaro/labelme preview"></a></td>
<td valign="top"><a name="t-20058374888"></a><a href="https://github.com/wkentaro/labelme"><b>wkentaro/labelme</b></a><br>
<sub>📄 AGENTS.md · Python · 1.5 KB · ⭐ 16,383 · 🕒 Rules as of 2026-12-26 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires towncrier changelog fragments for user-facing changes, the full test suite before pull requests, and a set preference order for driving the GUI.<br>
<sub><b>For</b>: Contributors and agents working on the labelme Python desktop annotation app</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: Never hand-edit CHANGELOG.md. Incompatible AI Assist prompts must be rejected before model download or inference, leaving the model setting unchanged.</sub><br>
<sub><b>Verify with</b>: <code>just test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/wkentaro/labelme/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/PCSX2/pcsx2"><img src="assets/previews/20015379620.png" width="220" alt="PCSX2/pcsx2 preview"></a></td>
<td valign="top"><a name="t-20015379620"></a><a href="https://github.com/PCSX2/pcsx2"><b>PCSX2/pcsx2</b></a><br>
<sub>📄 AGENTS.md · C++ · 6.8 KB · ⭐ 16,314 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Forbids agents posting on GitHub or writing PR and commit text, restricts LLM code by contributor experience, and maps the emulator&#x27;s directories and CMake builds.<br>
<sub><b>For</b>: C++/Qt emulator contributors using AI agents under strict human-review rules</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No automated GitHub posting, AI-written maintainer communication or full code generation; new contributors submit no LLM content; never commit BIOS files, game images or keys.</sub><br>
<sub><b>Verify with</b>: <code>ninja -C build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/PCSX2/pcsx2/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mnfst/awesome-free-llm-apis"><img src="assets/previews/2001188180267.png" width="220" alt="mnfst/awesome-free-llm-apis preview"></a></td>
<td valign="top"><a name="t-2001188180267"></a><a href="https://github.com/mnfst/awesome-free-llm-apis"><b>mnfst/awesome-free-llm-apis</b></a><br>
<sub>📄 CLAUDE.md · JavaScript · 1.5 KB · ⭐ 15,785 · 🕒 Rules as of 2026-12-25 · ⚖️ CC0-1.0 (commercial use generally allowed)</sub><br>
Forbids AI attribution in commits, pull requests and comments, and routes cloud-session pull request creation and item closing through a GitHub workflow.<br>
<sub><b>For</b>: Solo maintainers running Claude Code cloud sessions who want writes under their own name.</sub><br>
<sub><b>Red lines</b>: No AI or agent credit anywhere, including Slack; cloud sessions must not directly open pull requests or close items; hooks must not be bypassed.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mnfst/awesome-free-llm-apis/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/infinitered/reactotron"><img src="assets/previews/20056352157.png" width="220" alt="infinitered/reactotron preview"></a></td>
<td valign="top"><a name="t-20056352157"></a><a href="https://github.com/infinitered/reactotron"><b>infinitered/reactotron</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.6 KB · ⭐ 15,603 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Routes agents to docs on monorepo layout, build and test, runtime verification, CI trust for fork pull requests, and releasing.<br>
<sub><b>For</b>: Contributors to a TypeScript monorepo with a desktop app and simulator app.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/infinitered/reactotron/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/prowler-cloud/prowler"><img src="assets/previews/20066474729.png" width="220" alt="prowler-cloud/prowler preview"></a></td>
<td valign="top"><a name="t-20066474729"></a><a href="https://github.com/prowler-cloud/prowler"><b>prowler-cloud/prowler</b></a><br>
<sub>📄 AGENTS.md · Python · 11.1 KB · ⭐ 15,510 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires invoking a matching skill before listed tasks, conventional-commit messages, and a completed PR template with tests and linters run before opening pull requests.<br>
<sub><b>For</b>: Contributors to Prowler&#x27;s multi-component monorepo using AI coding agents</sub><br>
<sub><b>Verify with</b>: <code>uv run make lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/prowler-cloud/prowler/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/dsh-market/dsh-market"><img src="assets/previews/2001333807290.png" width="220" alt="dsh-market/dsh-market preview"></a></td>
<td valign="top"><a name="t-2001333807290"></a><a href="https://github.com/dsh-market/dsh-market"><b>dsh-market/dsh-market</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 5.6 KB · ⭐ 15,398 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires product, feature and UI changes to pass plain-language, quiet-by-default, actionable-error and acceptance-checklist rules aimed at ordinary users.<br>
<sub><b>For</b>: Teams building a plugin marketplace UI for non-technical users, with Chinese and English copy.</sub><br>
<sub><b>Red lines</b>: No internal jargon in the UI, no warnings for routine states, no errors without next steps, no confirmations for reversible actions, never presenting unscanned as safe.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/dsh-market/dsh-market/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/espanso/espanso"><img src="assets/previews/200205326947.png" width="220" alt="espanso/espanso preview"></a></td>
<td valign="top"><a name="t-200205326947"></a><a href="https://github.com/espanso/espanso"><b>espanso/espanso</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.2 KB · ⭐ 15,006 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires a maintainer-approved issue, one change per PR under 500 lines, passing cargo format, lint and test checks, and human-written PR descriptions.<br>
<sub><b>For</b>: Rust projects with few maintainers accepting AI-assisted contributions.</sub><br>
<sub><b>Red lines</b>: No unrequested refactors, dependencies or config options; no nightly Rust; agents must not open PRs autonomously or write their descriptions.</sub><br>
<sub><b>Verify with</b>: <code>cargo test --workspace</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/espanso/espanso/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/visgl/deck.gl"><img src="assets/previews/20048030204.png" width="220" alt="visgl/deck.gl preview"></a></td>
<td valign="top"><a name="t-20048030204"></a><a href="https://github.com/visgl/deck.gl"><b>visgl/deck.gl</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 9.6 KB · ⭐ 14,918 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires assigned issues before first-time contributors write fixes, short templated PR descriptions, and lint, build and test gates before commit or merge.<br>
<sub><b>For</b>: Agents and contributors working on the deck.gl TypeScript visualization monorepo.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No unrequested issues, PRs or comments; no invented issue numbers, PR footers or co-author lines; no caches as fixes; avoid unnecessary dependencies.</sub><br>
<sub><b>Verify with</b>: <code>yarn lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/visgl/deck.gl/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/juice-shop/juice-shop"><img src="assets/previews/20024233689.png" width="220" alt="juice-shop/juice-shop preview"></a></td>
<td valign="top"><a name="t-20024233689"></a><a href="https://github.com/juice-shop/juice-shop"><b>juice-shop/juice-shop</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 17.4 KB · ⭐ 14,867 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires signed-off commits, focused develop-based pull requests, lint and tests for code changes, and a user warning before any unsolicited bug hunting.<br>
<sub><b>For</b>: Contributors using AI agents on the TypeScript and Angular OWASP Juice Shop codebase</sub><br>
<sub><b>Red lines</b>: No direct translation file edits, drive-by refactors or invented challenge facts; never deploy the intentionally insecure infrastructure code; new vulnerabilities need maintainer approval.</sub><br>
<sub><b>Verify with</b>: <code>npm run lint</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/juice-shop/juice-shop/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/browseros-ai/BrowserOS"><img src="assets/previews/200985839104.png" width="220" alt="browseros-ai/BrowserOS preview"></a></td>
<td valign="top"><a name="t-200985839104"></a><a href="https://github.com/browseros-ai/BrowserOS"><b>browseros-ai/BrowserOS</b></a><br>
<sub>📄 CLAUDE.md · Rust · 4.2 KB · ⭐ 14,804 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires verifying that the paired Chromium patch clone is on the matching branch before editing patches or building, and stopping if verification fails.<br>
<sub><b>For</b>: BrowserOS contributors working on Chromium patches, browser builds, agents or docs.</sub><br>
<sub><b>Red lines</b>: Don&#x27;t run patch setup on verified pairs, change global bpatch config, or continue past failed checks; preserve uncommitted, untracked and unpushed work.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/browseros-ai/BrowserOS/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/callstack/react-native-paper"><img src="assets/previews/20071323749.png" width="220" alt="callstack/react-native-paper preview"></a></td>
<td valign="top"><a name="t-20071323749"></a><a href="https://github.com/callstack/react-native-paper"><b>callstack/react-native-paper</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.0 KB · ⭐ 14,512 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Directs agents to read the project&#x27;s contributing guide, CI workflow, PR template and file-type-specific review rules before changing or reviewing code.<br>
<sub><b>For</b>: Contributors and agents working on the React Native Paper TypeScript library.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/callstack/react-native-paper/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/BasedHardware/omi"><img src="assets/previews/200776121034.png" width="220" alt="BasedHardware/omi preview"></a></td>
<td valign="top"><a name="t-200776121034"></a><a href="https://github.com/BasedHardware/omi"><b>BasedHardware/omi</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Python · 4.0 KB · ⭐ 14,237 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires task worktrees, merge-commit pull requests to the main repository and preflight checks, and routes agents to per-component guides.<br>
<sub><b>For</b>: Contributors to a multi-component repo with backend, Flutter, desktop, web and firmware.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Web</sub><br>
<sub><b>Red lines</b>: No squash merges or direct pushes to main, no PR branches from the personal fork, and no stopping or replacing production macOS apps.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/BasedHardware/omi/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/BasedHardware/omi/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/moesnow/March7thAssistant"><img src="assets/previews/200680196753.png" width="220" alt="moesnow/March7thAssistant preview"></a></td>
<td valign="top"><a name="t-200680196753"></a><a href="https://github.com/moesnow/March7thAssistant"><b>moesnow/March7thAssistant</b></a><br>
<sub>📄 AGENTS.md · Python · 11.5 KB · ⭐ 13,897 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets code review rules: flag only issues a PR introduces or worsens, write in Simplified Chinese, check unattended-run failure recovery, and separate blocking from optional findings.<br>
<sub><b>For</b>: Python game-automation maintainers using AI agents to review pull requests</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows, Android</sub><br>
<sub><b>Red lines</b>: No demanding fixes for pre-existing defects, no unevidenced or style-only blockers, no unrelated refactors, no committing temporary screenshots, logs or build outputs.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/moesnow/March7thAssistant/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/StarTrail-org/LEANN"><img src="assets/previews/200998732712.png" width="220" alt="StarTrail-org/LEANN preview"></a></td>
<td valign="top"><a name="t-200998732712"></a><a href="https://github.com/StarTrail-org/LEANN"><b>StarTrail-org/LEANN</b></a><br>
<sub>📄 CLAUDE.md · Python · 10.4 KB · ⭐ 13,881 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires per-change changelog fragments instead of editing the main changelog, conventional commits, self-contained dev notes, and Ruff plus pre-commit checks.<br>
<sub><b>For</b>: Contributors and coding agents working on a Python vector database and RAG library.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No direct edits to docs/CHANGELOG.md in pull requests; no fallbacks, compatibility shims, or duplicate implementations.</sub><br>
<sub><b>Verify with</b>: <code>ruff check --fix</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/StarTrail-org/LEANN/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/gitpod-io/gitpod"><img src="assets/previews/200130879558.png" width="220" alt="gitpod-io/gitpod preview"></a></td>
<td valign="top"><a name="t-200130879558"></a><a href="https://github.com/gitpod-io/gitpod"><b>gitpod-io/gitpod</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 1.0 KB · ⭐ 13,807 · 🕒 Rules as of 2026-12-24 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires reading component docs before edits, keeping two CI build workflows in step, running targeted tests and pre-commit checks on changed files.<br>
<sub><b>For</b>: Contributors to Gitpod&#x27;s polyglot, Kubernetes-oriented codebase making focused, component-level changes.</sub><br>
<sub><b>Red lines</b>: Do not discard unrelated worktree changes, or read and update the whole memory bank for every task.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/gitpod-io/gitpod/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/thaw-app/Thaw"><img src="assets/previews/2001145374818.png" width="220" alt="thaw-app/Thaw preview"></a></td>
<td valign="top"><a name="t-2001145374818"></a><a href="https://github.com/thaw-app/Thaw"><b>thaw-app/Thaw</b></a><br>
<sub>📄 AGENTS.md · Swift · 9.8 KB · ⭐ 13,397 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires signed-off commits, Conventional Commit PR titles against development, lint and test checks, and approval before running builds that change the live menu bar.<br>
<sub><b>For</b>: Contributors using AI agents on a Swift macOS menu bar app</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: No resetting or stashing others&#x27; edits, no disabling checks, no AI co-author credit, no invented test results, no public security issues, no unapproved new features.</sub><br>
<sub><b>Verify with</b>: <code>sh scripts/lint.sh --strict</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/thaw-app/Thaw/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/PX4/PX4-Autopilot"><img src="assets/previews/2005298790.png" width="220" alt="PX4/PX4-Autopilot preview"></a></td>
<td valign="top"><a name="t-2005298790"></a><a href="https://github.com/PX4/PX4-Autopilot"><b>PX4/PX4-Autopilot</b></a><br>
<sub>📄 AGENTS.md · C++ · 1.3 KB · ⭐ 13,313 · 🕒 Rules as of 2026-12-24 · ⚖️ BSD-3-Clause (commercial use generally allowed)</sub><br>
Requires conventional commits, formatting of changed C/C++, English-only doc edits, defined navigation terminology, and AI disclosure limited to one commit trailer and PR footer.<br>
<sub><b>For</b>: Contributors using AI agents on PX4 C/C++ flight control firmware.</sub><br>
<sub><b>Runs on</b>: macOS, Linux</sub><br>
<sub><b>Red lines</b>: No Co-Authored-By or Generated-By attribution lines; do not edit translated docs under docs/ko, docs/zh or docs/uk.</sub><br>
<sub><b>Verify with</b>: <code>make format</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/PX4/PX4-Autopilot/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/endograph/redux-persist"><img src="assets/previews/20039546089.png" width="220" alt="endograph/redux-persist preview"></a></td>
<td valign="top"><a name="t-20039546089"></a><a href="https://github.com/endograph/redux-persist"><b>endograph/redux-persist</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.9 KB · ⭐ 12,949 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires running CI checks before pull requests, naming dependency changes, protecting stored data formats, and maintainer approval for tags and publishing.<br>
<sub><b>For</b>: Contributors to a TypeScript state persistence library with data on users&#x27; devices</sub><br>
<sub><b>Red lines</b>: No breaking stored data, no overriding the seven-day package release age, no tag pushes or publish approvals unless a maintainer asks.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/endograph/redux-persist/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/cfug/dio"><img src="assets/previews/200130309267.png" width="220" alt="cfug/dio preview"></a></td>
<td valign="top"><a name="t-200130309267"></a><a href="https://github.com/cfug/dio"><b>cfug/dio</b></a><br>
<sub>📄 AGENTS.md · Dart · 22.5 KB · ⭐ 12,836 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets contribution rules for dio: motivated single-concern PRs, regression tests, API compatibility, gitmoji or Conventional commits, mandatory AI attribution and per-package changelog entries.<br>
<sub><b>For</b>: Contributors and AI agents working on the Dart/Flutter dio Melos monorepo.</sub><br>
<sub><b>Red lines</b>: No unapproved breaking changes, drive-by dependency bumps, work on main, bulk git staging, force pushes during review, version bumps, or unrun test claims.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/cfug/dio/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Automattic/wp-calypso"><img src="assets/previews/20045936895.png" width="220" alt="Automattic/wp-calypso preview"></a></td>
<td valign="top"><a name="t-20045936895"></a><a href="https://github.com/Automattic/wp-calypso"><b>Automattic/wp-calypso</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · TypeScript · 10.7 KB · ⭐ 12,670 · 🕒 Rules as of 2026-12-24 · ⚖️ GPL-2.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires change verification and rerunning affected PR test steps, sets CI failure and merge checks, and forbids internal links in public text.<br>
<sub><b>For</b>: Contributors to a public TypeScript/React monorepo with yarn and CI-gated merges</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No internal URLs in public text, no unasked .env edits or saved login traffic, no unjustified type suppression, no narrating comments, keep curly quotes.</sub><br>
<sub><b>Verify with</b>: <code>yarn lint &amp;&amp; yarn typecheck-client</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Automattic/wp-calypso/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/Automattic/wp-calypso/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/google/osv-scanner"><img src="assets/previews/200565629124.png" width="220" alt="google/osv-scanner preview"></a></td>
<td valign="top"><a name="t-200565629124"></a><a href="https://github.com/google/osv-scanner"><b>google/osv-scanner</b></a><br>
<sub>📄 AGENTS.md · Go · 6.7 KB · ⭐ 11,874 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires an assigned issue before any pull request, Conventional Commits, single-change PRs, passing lint and test scripts, and sparse code comments.<br>
<sub><b>For</b>: AI agents and external contributors to the Go-based OSV-Scanner project</sub><br>
<sub><b>Red lines</b>: No pull requests without assignment or on others&#x27; issues, no merging or bypassing checks, no unrelated refactoring or renaming; dependency parsing changes belong in osv-scalibr.</sub><br>
<sub><b>Verify with</b>: <code>make test</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/google/osv-scanner/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/CyberTimon/RapidRAW"><img src="assets/previews/2001001684671.png" width="220" alt="CyberTimon/RapidRAW preview"></a></td>
<td valign="top"><a name="t-2001001684671"></a><a href="https://github.com/CyberTimon/RapidRAW"><b>CyberTimon/RapidRAW</b></a><br>
<sub>📄 AGENTS.md · Rust · 6.6 KB · ⭐ 11,677 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires minimal diffs, lint and format gates, fresh-context agent review and truthful AI disclosure in PRs, with frontend-backend adjustment keys kept matching.<br>
<sub><b>For</b>: Contributors to a Tauri, React and Rust GPU photo editor.</sub><br>
<sub><b>Red lines</b>: No code comments, automated tests, needless dependencies, new lint suppressions or hint text; existing edits must look unchanged and sidecar files stay backward compatible.</sub><br>
<sub><b>Verify with</b>: <code>npm run typecheck</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/CyberTimon/RapidRAW/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/loft-sh/vcluster"><img src="assets/previews/200355946670.png" width="220" alt="loft-sh/vcluster preview"></a></td>
<td valign="top"><a name="t-200355946670"></a><a href="https://github.com/loft-sh/vcluster"><b>loft-sh/vcluster</b></a><br>
<sub>📄 CLAUDE.md · Go · 0.6 KB · ⭐ 11,471 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires a referenced end-to-end TDD workflow with per-session isolation, and reusing shared CI actions instead of inline shell in production repositories.<br>
<sub><b>For</b>: Go contributors to vCluster doing end-to-end TDD or editing GitHub Actions.</sub><br>
<sub><b>Red lines</b>: Avoid inlining shell in CI where shared actions from the organisation&#x27;s actions repository apply.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/loft-sh/vcluster/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/numba/numba"><img src="assets/previews/2003659275.png" width="220" alt="numba/numba preview"></a></td>
<td valign="top"><a name="t-2003659275"></a><a href="https://github.com/numba/numba"><b>numba/numba</b></a><br>
<sub>📄 AGENTS.md · Python · 1.8 KB · ⭐ 11,251 · 🕒 Rules as of 2026-12-25 · ⚖️ BSD-2-Clause (commercial use generally allowed)</sub><br>
Requires AI-use attribution, an approved issue and the PR template for pull requests, concise output with minimal comments, and plain @jit decorators.<br>
<sub><b>For</b>: Contributors using AI assistants to prepare Numba Python pull requests.</sub><br>
<sub><b>Red lines</b>: No pull request without a maintainer-approved issue; do not ignore the PR template; avoid deprecated nopython decorator forms and unnecessary comments.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/numba/numba/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/nextcloud/all-in-one"><img src="assets/previews/200433383766.png" width="220" alt="nextcloud/all-in-one preview"></a></td>
<td valign="top"><a name="t-200433383766"></a><a href="https://github.com/nextcloud/all-in-one"><b>nextcloud/all-in-one</b></a><br>
<sub>📄 AGENTS.md · PHP · 9.8 KB · ⭐ 10,990 · 🕒 Rules as of 2026-12-25 · ⚖️ AGPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Requires Conventional Commits with AI-assistance trailers, AI disclosure in pull requests, unit tests for changed logic, live-instance validation and single-concern changes.<br>
<sub><b>For</b>: Contributors using AI agents on Nextcloud All-in-One&#x27;s PHP interface and containers.</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: Agents must not add DCO sign-offs, post unprompted, file vulnerability reports publicly, fully automate beginner issues, or use web features lacking wide Baseline support.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/nextcloud/all-in-one/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/AutoMQ/automq"><img src="assets/previews/200679601811.png" width="220" alt="AutoMQ/automq preview"></a></td>
<td valign="top"><a name="t-200679601811"></a><a href="https://github.com/AutoMQ/automq"><b>AutoMQ/automq</b></a><br>
<sub>📄 AGENTS.md · Java · 1.5 KB · ⭐ 10,949 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires reading topic-specific rule files before coding, testing, review or PR descriptions, and running relevant verification before claiming a task complete.<br>
<sub><b>For</b>: Contributors using coding agents on AutoMQ, a Java fork of Apache Kafka.</sub><br>
<sub><b>Red lines</b>: No Verification or Testing section in PR descriptions; do not claim completion without running checks; keep changes within task scope and module boundaries.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/AutoMQ/automq/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/LNPANDY/NX2Apple"><img src="assets/previews/2001427401105.png" width="220" alt="LNPANDY/NX2Apple preview"></a></td>
<td valign="top"><a name="t-2001427401105"></a><a href="https://github.com/LNPANDY/NX2Apple"><b>LNPANDY/NX2Apple</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · Swift · 12.6 KB · ⭐ 10,896 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires git hooks, pull requests for every change, upstream-only engine fixes, a patch export process, and Swift, Python and iOS test gates before review.<br>
<sub><b>For</b>: Contributors to a Swift and Qt launcher forked around a patched upstream engine</sub><br>
<sub><b>Runs on</b>: macOS, Windows, iOS</sub><br>
<sub><b>Red lines</b>: No pushing to main, no skipping hooks, no engine files at the root, no committing keys or game data, no using upstream&#x27;s author identity.</sub><br>
<sub><b>Verify with</b>: <code>python3 -m unittest discover tools/tests</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/LNPANDY/NX2Apple/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/LNPANDY/NX2Apple/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/mengxi-ream/read-frog"><img src="assets/previews/200967738751.png" width="220" alt="mengxi-ream/read-frog preview"></a></td>
<td valign="top"><a name="t-200967738751"></a><a href="https://github.com/mengxi-ream/read-frog"><b>mengxi-ream/read-frog</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 2.2 KB · ⭐ 10,778 · 🕒 Rules as of 2026-12-25 · ⚖️ GPL-3.0 (commercial use allowed, source-sharing duties apply)</sub><br>
Sets comment-writing limits, release safeguards for remotely published site rules, conventional commit PR titles, and changeset entries for user-facing extension changes.<br>
<sub><b>For</b>: TypeScript browser extension contributors whose rule data ships to installed users before code releases.</sub><br>
<sub><b>Red lines</b>: No comments restating code or unrelated comment cleanups; rule CSS cannot load external resources; keep obsolete site rules until replacement code is released.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/mengxi-ream/read-frog/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/satellite-image-deep-learning/techniques"><img src="assets/previews/200129712017.png" width="220" alt="satellite-image-deep-learning/techniques preview"></a></td>
<td valign="top"><a name="t-200129712017"></a><a href="https://github.com/satellite-image-deep-learning/techniques"><b>satellite-image-deep-learning/techniques</b></a><br>
<sub>📄 AGENTS.md · 4.7 KB · ⭐ 10,329 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires README entries to follow set placement and format, with link verification, reproducibility ratings recorded in a CSV, and contributor assessment reports before PR review.<br>
<sub><b>For</b>: Maintainers and contributors of a curated satellite-imagery deep learning link list</sub><br>
<sub><b>Red lines</b>: Don&#x27;t alter unrelated entries, add notes to green ratings, claim reproduction without a linked run report, or run a contributor&#x27;s assessment for them during review.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/satellite-image-deep-learning/techniques/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Companion-Inc/feynman"><img src="assets/previews/2001186559664.png" width="220" alt="Companion-Inc/feynman preview"></a></td>
<td valign="top"><a name="t-2001186559664"></a><a href="https://github.com/Companion-Inc/feynman"><b>Companion-Inc/feynman</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 7.1 KB · ⭐ 10,270 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets research artifact directories, slug-based file naming, provenance sidecars, verification labelling, subagent handoffs, feature scope limits and docs parity for a Pi-based research agent.<br>
<sub><b>For</b>: Contributors to a TypeScript AI research agent built on the Pi runtime.</sub><br>
<sub><b>Red lines</b>: No adjacent non-research features, generic output filenames, subagent prompts duplicated in AGENTS.md, sensitive content in telemetry, silently skipped tasks or overstated verification.</sub><br>
<sub><b>Verify with</b>: <code>node scripts/check-pi-rpc.mjs</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Companion-Inc/feynman/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/daliansky/Hackintosh"><img src="assets/previews/200165606994.png" width="220" alt="daliansky/Hackintosh preview"></a></td>
<td valign="top"><a name="t-200165606994"></a><a href="https://github.com/daliansky/Hackintosh"><b>daliansky/Hackintosh</b></a><br>
<sub>📄 AGENTS.md · Shell · 5.1 KB · ⭐ 10,039 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets the pipeline for collecting Hackintosh projects from GitHub into README tables, trimming changelogs, generating the English README, syncing to a Hexo blog and verifying.<br>
<sub><b>For</b>: Maintainers of a Chinese Hackintosh model list mirrored to a Hexo blog</sub><br>
<sub><b>Runs on</b>: macOS</sub><br>
<sub><b>Red lines</b>: Don&#x27;t hand-edit the English README, change the blog path, delete Changelog entries, repair legacy uneven tables, or list VM tools, empty templates or repos lacking READMEs.</sub><br>
<sub><b>Verify with</b>: <code>python3 Tools/gen_readme_en.py --check</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/daliansky/Hackintosh/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ruby-grape/grape"><img src="assets/previews/200812393.png" width="220" alt="ruby-grape/grape preview"></a></td>
<td valign="top"><a name="t-200812393"></a><a href="https://github.com/ruby-grape/grape"><b>ruby-grape/grape</b></a><br>
<sub>📄 AGENTS.md · Ruby · 12.9 KB · ⭐ 10,003 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires RuboCop and RSpec before commits, one amended commit per PR, changelog entries for user-facing changes, and specific Ruby style and spec-writing conventions.<br>
<sub><b>For</b>: Contributors and coding agents working on the Grape Ruby API framework</sub><br>
<sub><b>Red lines</b>: No direct pushes to master, plain force pushes, blanket staging, AI session links, undiscussed runtime dependencies, or workarounds of Rack internals.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ruby-grape/grape/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/BoundaryML/baml"><img src="assets/previews/200701494311.png" width="220" alt="BoundaryML/baml preview"></a></td>
<td valign="top"><a name="t-200701494311"></a><a href="https://github.com/BoundaryML/baml"><b>BoundaryML/baml</b></a><br>
<sub>📄 AGENTS.md · Rust · 1.4 KB · ⭐ 9,718 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires pull requests to follow a description guide with real before/after output and user-facing titles, plus Rust tests and formatting for baml_language changes.<br>
<sub><b>For</b>: Contributors to BAML&#x27;s Rust codebase who open pull requests with coding agents</sub><br>
<sub><b>Red lines</b>: No invented or paraphrased command output; no PR section listing passing tests; titles and leads should not centre on internal Rust names.</sub><br>
<sub><b>Verify with</b>: <code>cargo test --lib</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/BoundaryML/baml/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/golang-jwt/jwt"><img src="assets/previews/200368683828.png" width="220" alt="golang-jwt/jwt preview"></a></td>
<td valign="top"><a name="t-200368683828"></a><a href="https://github.com/golang-jwt/jwt"><b>golang-jwt/jwt</b></a><br>
<sub>📄 AGENTS.md · Go · 4.8 KB · ⭐ 9,289 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires an accountable human, disclosed AI help, confirmed issues, duplicate searches and reproducing tests before pull requests to this Go JWT library.<br>
<sub><b>For</b>: Contributors and AI agents submitting changes to a security-sensitive Go library.</sub><br>
<sub><b>Red lines</b>: No unattended or bulk submissions, unsolicited features, cosmetic pull requests, compatibility breaks, weakened tests, AI-written review replies, or public reports of security findings.</sub><br>
<sub><b>Verify with</b>: <code>go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/golang-jwt/jwt/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/vercel-labs/ui"><img src="assets/previews/2001434724807.png" width="220" alt="vercel-labs/ui preview"></a></td>
<td valign="top"><a name="t-2001434724807"></a><a href="https://github.com/vercel-labs/ui"><b>vercel-labs/ui</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 4.9 KB · ⭐ 9,256 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires discussion before public API or dependency changes, lowercase conventional commits, a cleanup skill pass before committing, and framework expert review before merging core or adapter changes.<br>
<sub><b>For</b>: Contributors to a multi-framework TypeScript UI behavior library</sub><br>
<sub><b>Runs on</b>: Web</sub><br>
<sub><b>Red lines</b>: No runtime dependencies, no `as` prop, no return type annotations, few comments and none in examples; discuss API, component, dependency or principle changes first.</sub><br>
<sub><b>Verify with</b>: <code>pnpm test:pr</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/vercel-labs/ui/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/primer/octicons"><img src="assets/previews/20020893207.png" width="220" alt="primer/octicons preview"></a></td>
<td valign="top"><a name="t-20020893207"></a><a href="https://github.com/primer/octicons"><b>primer/octicons</b></a><br>
<sub>📄 AGENTS.md · TypeScript · 0.9 KB · ⭐ 8,804 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires running tasks through Turborepo from the root and following a checklist and review skill when adding, updating or renaming Octicons.<br>
<sub><b>For</b>: Icon library monorepos using Turborepo, with contributors adding or reviewing icons</sub><br>
<sub><b>Red lines</b>: Do not load the icon review skill for unrelated changes that only touch shared build or release infrastructure.</sub><br>
<sub><b>Verify with</b>: <code>npx turbo run build</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/primer/octicons/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ningzimu/codex-ppt-skill"><img src="assets/previews/2001221429772.png" width="220" alt="ningzimu/codex-ppt-skill preview"></a></td>
<td valign="top"><a name="t-2001221429772"></a><a href="https://github.com/ningzimu/codex-ppt-skill"><b>ningzimu/codex-ppt-skill</b></a><br>
<sub>📄 AGENTS.md · Python · 1.5 KB · ⭐ 8,674 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires pull requests with Conventional Commit titles, English commit and release text, synced multilingual docs, changelog entries with PR numbers, and SemVer tags prefixed with v.<br>
<sub><b>For</b>: Python skill repository contributors maintaining multilingual docs and changelog-driven releases</sub><br>
<sub><b>Red lines</b>: Release notes are not to be handwritten, except to align an existing release with the changelog. Non-trivial changes should not bypass pull requests.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ningzimu/codex-ppt-skill/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/PriorLabs/TabPFN"><img src="assets/previews/200509436902.png" width="220" alt="PriorLabs/TabPFN preview"></a></td>
<td valign="top"><a name="t-200509436902"></a><a href="https://github.com/PriorLabs/TabPFN"><b>PriorLabs/TabPFN</b></a><br>
<sub>📄 AGENTS.md · Python · 1.5 KB · ⭐ 8,665 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires AI agents to read the contribution guide, justify each change&#x27;s value, and get human review before submitting pull requests or issues.<br>
<sub><b>For</b>: External contributors using AI agents to send changes to TabPFN.</sub><br>
<sub><b>Red lines</b>: No bulk issues or pull requests, no more than three open pull requests at once, no submission without human review, and truthful AI-assistance disclosure.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/PriorLabs/TabPFN/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/bitsandbytes-foundation/bitsandbytes"><img src="assets/previews/200373674258.png" width="220" alt="bitsandbytes-foundation/bitsandbytes preview"></a></td>
<td valign="top"><a name="t-200373674258"></a><a href="https://github.com/bitsandbytes-foundation/bitsandbytes"><b>bitsandbytes-foundation/bitsandbytes</b></a><br>
<sub>📄 CLAUDE.md · Python · 3.3 KB · ⭐ 8,581 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires git worktrees for branch work, an existing-PR check before starting issues, full pre-commit linting before pull requests, and set guides for reviews.<br>
<sub><b>For</b>: Contributors and agents fixing issues or reviewing PRs in the bitsandbytes Python/CUDA library.</sub><br>
<sub><b>Red lines</b>: No fix or feature work in the main checkout, no duplicate PRs, no full test suite runs, and no substituting ruff alone for pre-commit.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/bitsandbytes-foundation/bitsandbytes/blob/HEAD/CLAUDE.md">CLAUDE.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/pimalaya/himalaya"><img src="assets/previews/200324025361.png" width="220" alt="pimalaya/himalaya preview"></a></td>
<td valign="top"><a name="t-200324025361"></a><a href="https://github.com/pimalaya/himalaya"><b>pimalaya/himalaya</b></a><br>
<sub>📄 AGENTS.md · Rust · 2.4 KB · ⭐ 7,922 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires change proposals under cairn/changes/ before non-trivial work, then spec updates and a dated log entry once behaviour changes land.<br>
<sub><b>For</b>: Rust project contributors using spec-driven change proposals with human review before coding.</sub><br>
<sub><b>Red lines</b>: Log entries must never be edited; spec files hold no history or rationale; non-trivial code waits for human review of intent.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/pimalaya/himalaya/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/ayangweb/EcoPaste"><img src="assets/previews/200808503417.png" width="220" alt="ayangweb/EcoPaste preview"></a></td>
<td valign="top"><a name="t-200808503417"></a><a href="https://github.com/ayangweb/EcoPaste"><b>ayangweb/EcoPaste</b></a><br>
<sub>📄 AGENTS.md · Go · 39.6 KB · ⭐ 7,782 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires explicit user authorization before commits or pushes, Conventional Commits, templated pull requests, attributed bilingual changelogs, and one-way Go package dependencies.<br>
<sub><b>For</b>: Contributors and agents on a native Go clipboard app for desktop platforms</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unasked commits or pushes, direct work on master, unrequested tags or releases, WebView UI, clipboard contents or secrets in logs, or new legacy compatibility code.</sub><br>
<sub><b>Verify with</b>: <code>go vet ./... &amp;&amp; go test ./...</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/ayangweb/EcoPaste/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/makepad/makepad"><img src="assets/previews/200171664300.png" width="220" alt="makepad/makepad preview"></a></td>
<td valign="top"><a name="t-200171664300"></a><a href="https://github.com/makepad/makepad"><b>makepad/makepad</b></a><br>
<sub>📄 AGENTS.md · Rust · 45.9 KB · ⭐ 7,671 · 🕒 Rules as of 2026-12-25 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Sets a multi-agent delegation chain, devhub-managed lanes and landing, cleanup duties, install approval, and hand-porting of untrusted pull requests.<br>
<sub><b>For</b>: Makepad Rust contributors coordinating several coding agents through devhub.</sub><br>
<sub><b>Runs on</b>: macOS, Linux, Windows</sub><br>
<sub><b>Red lines</b>: No unapproved software installs or external downloads, no running pull request code, no new external dependencies, no polling, no plain git worktree creation for lanes.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/makepad/makepad/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/versatica/mediasoup"><img src="assets/previews/20027918697.png" width="220" alt="versatica/mediasoup preview"></a></td>
<td valign="top"><a name="t-20027918697"></a><a href="https://github.com/versatica/mediasoup"><b>versatica/mediasoup</b></a><br>
<sub>📄 CLAUDE.md + AGENTS.md · C++ · 2.0 KB · ⭐ 7,442 · 🕒 Rules as of 2026-12-25 · ⚖️ ISC (commercial use generally allowed)</sub><br>
Requires root-cause investigation before fixes or warning suppressions, matching Node and Rust tests, and reading worker-specific rules before touching C++ worker files.<br>
<sub><b>For</b>: Contributors to a media server with a C++ worker and Node/Rust APIs.</sub><br>
<sub><b>Red lines</b>: No quick fixes, no unverified proposals, and warning suppression only as a proven last resort. Claude-specific file changes only when explicitly requested.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/versatica/mediasoup/blob/HEAD/CLAUDE.md">CLAUDE.md</a> · <a href="https://github.com/versatica/mediasoup/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/jupytext/jupytext"><img src="assets/previews/200137444487.png" width="220" alt="jupytext/jupytext preview"></a></td>
<td valign="top"><a name="t-200137444487"></a><a href="https://github.com/jupytext/jupytext"><b>jupytext/jupytext</b></a><br>
<sub>📄 AGENTS.md · Python · 6.0 KB · ⭐ 7,291 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires task-specific Git worktrees, Pixi-run tests and hooks, paired version and changelog updates, optional changelog fragments, and CI actions pinned to commit SHAs.<br>
<sub><b>For</b>: Contributors to Jupytext&#x27;s Python package and JupyterLab extension using Pixi</sub><br>
<sub><b>Runs on</b>: Linux</sub><br>
<sub><b>Red lines</b>: No rewriting commits unless asked, no hand-editing generated sync modules, no Pygments runtime dependency for MyST lexers, no overwriting existing changes.</sub><br>
<sub><b>Verify with</b>: <code>pixi run pytest tests/unit</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/jupytext/jupytext/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/OpenSenseNova/SenseNova-U1"><img src="assets/previews/2001213108633.png" width="220" alt="OpenSenseNova/SenseNova-U1 preview"></a></td>
<td valign="top"><a name="t-2001213108633"></a><a href="https://github.com/OpenSenseNova/SenseNova-U1"><b>OpenSenseNova/SenseNova-U1</b></a><br>
<sub>📄 AGENTS.md · Python · 4.3 KB · ⭐ 7,231 · 🕒 Rules as of 2026-12-24 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Sets documentation ownership, bilingual English-Chinese sync, evidence standards for performance claims, and pre-proposal checks for official model releases.<br>
<sub><b>For</b>: Maintainers documenting Python model releases with paired English and Chinese pages</sub><br>
<sub><b>Red lines</b>: Do not infer task support from family names, state memory peaks as minimum GPU needs, or present unrun commands as verified.</sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/OpenSenseNova/SenseNova-U1/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/detekt/detekt"><img src="assets/previews/20071729669.png" width="220" alt="detekt/detekt preview"></a></td>
<td valign="top"><a name="t-20071729669"></a><a href="https://github.com/detekt/detekt"><b>detekt/detekt</b></a><br>
<sub>📄 AGENTS.md · Kotlin · 7.3 KB · ⭐ 7,145 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires green CI, tests for new rules and fixes, AI co-author trailers, disclosure of AI involvement, and human review for AI-assisted pull requests.<br>
<sub><b>For</b>: Contributors using AI agents on detekt&#x27;s Kotlin and Gradle codebase.</sub><br>
<sub><b>Red lines</b>: No unreviewed or spam PRs, bulk AI review replies, same-model self-review, weakened security measures, introduced vulnerabilities, or sensitive data in logs.</sub><br>
<sub><b>Verify with</b>: <code>./gradlew detektMain detektTest detektFunctionalTest detektTestFixtures</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/detekt/detekt/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/rust-lang/rustfmt"><img src="assets/previews/20031830551.png" width="220" alt="rust-lang/rustfmt preview"></a></td>
<td valign="top"><a name="t-20031830551"></a><a href="https://github.com/rust-lang/rustfmt"><b>rust-lang/rustfmt</b></a><br>
<sub>📄 AGENTS.md · Rust · 10.5 KB · ⭐ 7,075 · 🕒 Rules as of 2026-12-25 · ⚖️ Apache-2.0 (commercial use generally allowed)</sub><br>
Requires LLM agents to get a named human reviewer, observe a failing test before bug fixes, and pause for user confirmations before pushing to rustfmt.<br>
<sub><b>For</b>: Contributors using AI agents on rustfmt, a Rust formatter with strict policies.</sub><br>
<sub><b>Red lines</b>: No autonomous issues, PRs or comments; no LLM-written docs, comments, diagnostics or PR text; no manual snapshot rewrites, co-author trailers or direct rustfmt invocation.</sub><br>
<sub><b>Verify with</b>: <code>cargo fmt</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/rust-lang/rustfmt/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
<tr>
<td width="240" valign="top"><a href="https://github.com/Gaurav-Gosain/tuios"><img src="assets/previews/2001051789550.png" width="220" alt="Gaurav-Gosain/tuios preview"></a></td>
<td valign="top"><a name="t-2001051789550"></a><a href="https://github.com/Gaurav-Gosain/tuios"><b>Gaurav-Gosain/tuios</b></a><br>
<sub>📄 AGENTS.md · Go · 1.0 KB · ⭐ 7,038 · 🕒 Rules as of 2026-12-24 · ⚖️ MIT (commercial use generally allowed)</sub><br>
Requires a pre-PR check gate, conventional commits, binary size reporting and fast-forward-only updates to main for a Go terminal window manager.<br>
<sub><b>For</b>: Go terminal app contributors and maintainers working alongside a live session daemon</sub><br>
<sub><b>Red lines</b>: No release tags or GitHub merges; no touching the live daemon via install, deploy or restart unless asked; avoid raw all-core builds and tests.</sub><br>
<sub><b>Verify with</b>: <code>just check --changed</code></sub><br>
<sub><b>Read the original</b>: <a href="https://github.com/Gaurav-Gosain/tuios/blob/HEAD/AGENTS.md">AGENTS.md</a></sub></td>
</tr>
</table>

[↑ back to top](#top)

<a name="method"></a>

## 🔍 How a rule file gets listed

- We read the CLAUDE.md and AGENTS.md files in the root folder of high-star, recently active public repositories whose licence allows reuse.
- Blank templates and files that only point to another document are left out.
- A model extracts the commands, directory layers, prohibitions and workflow structure and summarises them in its own words. We link to the original file and do not republish its text.
- Each entry shows the repository's licence and the date its current rules were captured.
- Archived repositories and repositories without recent pushes are removed automatically.

## ⚖️ Licences and source text

The rule files stay in their own repositories, under those repositories' licences. This list carries only short summaries, facts and links. Licence notes are a quick orientation, not legal advice.

Summaries are written by a model and can be wrong or out of date. Read the original file before you copy a rule or run a command. Preview cards are generated from the facts shown here.

## 🔗 Sister Open-Source Directories

Built by the same maintainers with the same evidence-first method:

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/veilo-dev/awesome-open-source-ai-tools"><b>Awesome Open-Source AI Tools</b></a><br>
160+ AI tools that at least three different people on Reddit or Hacker News recommended to someone else, in at least three separate threads. Launch posts and self-promotion are not counted.<br>
<sub><a href="https://github.com/veilo-dev/awesome-open-source-ai-tools">⭐ Star on GitHub</a> · <a href="https://www.veilo.dev/resources/open-source-ai-tools">browse and filter</a></sub></td>
</tr>
</table>

New finds every week on X: follow [@yanqingbuilds](https://www.veilo.dev/go/x?from=repo_rules_foot).

## ✉️ Suggest or remove a repository

Open an issue, or email hello@veilo.dev. Maintainers can ask for removal of an entry at any time; we act within one working day.
