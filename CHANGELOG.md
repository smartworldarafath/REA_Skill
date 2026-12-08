# Changelog

All notable changes to **REA_Skill** are documented in this file.

## [2.6.0] - 2026-12-08

### Added
- Morluto REA v7.0.0 Core Expansion: Added two new official REA engineering skills (rea-artifact-format and rea-bug-fix), synced reverse-engineer-anything (v63 + references/desktop-build.md), rea-analysis-optimization, rea-changelog-update, rea-ci-tests-audit, and rea-tool-design while preserving local rea-anti-evasion and preflight hooks.
- Anti-Slop v4.1.0 and Pixel Fidelity Gate: Added antislop-pixel (Python Playwright screenshot capture, calibrated structural/zoom/diff gates, and design.md extractor) and synced all 6 existing antislop skills (antislop, antislop-code, antislop-copywriting, antislop-human, antislop-layoutmobile, antislop-ui).
- UI-Craft Modes, Impeccable v4.13.1, and TasteSkill v2.5.1: Added three specialized ui-craft modes (ui-craft-dense-dashboard, ui-craft-editorial, ui-craft-minimal) and synced all 34 ui-craft reference docs; synced impeccable v4.13.1 (reference docs, agent TOMLs, font-index and live-browser scripts); upgraded design-taste-frontend to tasteskill 2.5.1 including 22 reference docs, 12 validation scripts, and library templates.
- Understand-Anything MCP and New Agents: Synced understand-anything-plugin with new packages/mcp server, code-lesson-writer and container-namer agents, session-start-stale-check.mjs, normalize-tour.mjs, prune-code-lessons.mjs, and updated understand, understand-dashboard, and understand-domain skills.
- PayloadsAllTheThings 64th Domain: Added payloads-dos (Denial of Service) under payloads-web and refreshed payloads-file-upload, payloads-prompt-injection, payloads-ssrf, and payloads-xs-leak from upstream README.md.

### Changed
- REA v7.0.0 Format Routing: Updated rea-universal-orchestrator, rea-web-bundle-recovery, rea-firmware-iot-extension, rea-game-asset-recovery, rea-database-storage-recovery, and rea-protocol-api-recovery to route Node.js SEA, Deno standalone (d3n0l4nd), WeChat wxapkg, uClinux bFLT, HTTP/3 QUIC, Playwright trace v10, GPU asset headers (DDS/GLB/KTX/KTX2), inspect_gpu_code_objects (CUDA/CUBIN/PTX/HIP), inspect_model_artifact (GGUF/safetensors/PyTorch/pickle), inspect_erlang_beam, Ghidra GameCube/Wii DOL and PowerPC ELFv2, and Desktop Build Computer workflows.
- Counter-Anti-REA v2.6.0 (ANTI-REA V20.0 and BLA v3.8.1): Upgraded rea-anti-evasion, scripts/rea-preflight-sanitize.mjs, and scripts/test-preflight.mjs to detect ANTI-REA V20.0 (_mm_unpackhi_epi64, portable_simd128, sample_vault_ciphertext_digest, antirea_resolve_symbol_by_hash, rewrite_llvm_ir_mba) and BLA v3.8.1 (.bunfs-snapshot, 0x40000100 self-seal sentinel, single-transaction SQLite honey-schemas/canaries, plaintext-scan-truncated, bidi/zero-width spoofing).
- Ecosystem Tool Updates: Updated agent-reach (v1.6.1), claude-mem (v17.3.0), brightdata-mcp (v4.12.0), playwright-mcp (v0.0.86), lightpanda, strix (v1.8.0), apktool, and surfsense (v2.3.0).
- Release Scale and Verification: Synchronized all mirrors (skills/<category>/, .agents/skills/, global IDE skills), manifests (package.json, .claude-plugin/plugin.json, .claude-plugin/marketplace.json, claude-skills.json), and documentation (README.md, MINDMAP.md, AGENTS.md, docs/index.html, docs/llms.txt) to v2.6.0 (549 skills across 42 categories).

## [2.5.0] - 2026-11-28

### Added
- New Core Skill rea-anti-evasion (skills/rea-core/rea-anti-evasion/): Complete 4-phase Counter-Anti-REA detection, deobfuscation, and runtime evidence verification engine built by analyzing and defeating anti-reverse-engineering countermeasures from Afloat16/anti-rea-forge, davepartner/anti-reverse-engineer-anything (AREA), chldbwnstm/ANTI-REA, qybaihe/bla (BLA), and zhcalvin/DeRea.
- Added 10 specialized Counter-Anti-REA deep reference guides in .agents/skills/rea-anti-evasion/references/ covering JavaScript AST budget bombs, a-p XOR string splitters, number-theoretic opaque predicates, VLQ v3 honey SourceMaps, $00_AAA_ prompt poisoning, >16 MiB ASAR inflation, >32 Electron fuse sentinels, WASM decoy export bloat, antirea-rust-v20 polymorphic VMs (W^X pre-wipe memory capture), Tarjan SCC labyrinths, anti-Frida port 27042/proc-maps detection, Frida 64-depth/32 KiB capture saturation, SQLite GENERATED ALWAYS AS VIRTUAL traps, XML Plist DOCTYPE internal subset aborts, Safetensors/GGUF >32 nesting traps, .NET metadata floods, Android DEX/IL2CPP/Dart snapshot spoofing, CDP depth traps, and Python weave_decoys + sidecar_entangle.
- Added executable preflight trap scanner scripts/rea-preflight-sanitize.mjs and automated unit test suite scripts/test-preflight.mjs (6 test cases wired into npm test).

### Changed
- Hardened 8 existing core skills (rea-universal-orchestrator, rea-web-bundle-recovery, rea-binary-disassembly, rea-mobile-app-recovery, rea-database-storage-recovery, rea-performance-crash-triage, rea-full-code-recovery, reverse-engineer-anything) plus all mirrors and .clinerules / .cursor/rules / .windsurf/rules / AGENTS.md with mandatory Counter-Anti-REA preflight and dynamic witness correlation.
- Updated manifests, README, MINDMAP, website docs/index.html, and docs/llms.txt to v2.5.0 (542 skills across 42 categories).

## [2.4.2] - 2026-11-27

### Security
- Merged Dependabot Pull Request #5: Bumped nanoid from 3.3.11 to 3.3.20 in understand-anything-plugin/pnpm-lock.yaml to remediate high-severity integer overflow / wraparound advisory.
- Merged Dependabot Pull Request #6: Bumped browserslist from 4.28.1 to 4.29.6 in understand-anything-plugin/pnpm-lock.yaml to remediate high-severity unbounded cache memory growth and normalizeStats prototype crash advisories.
- Reviewed Dependabot Pull Request #7 (@babel/core 7.29.0 to 7.29.13): Triggered Dependabot rebase after PR #5 and #6; Dependabot automatically closed PR #7 after determining @babel/core was constrained cleanly under the updated dependency graph.

### Changed
- Version synchronized to 2.4.2 across package.json, .claude-plugin/plugin.json, and claude-skills.json.
- Verified all 541 skills via npm test (check-skills.mjs) with 0 errors and 0 warnings.

## [2.4.1] - 2026-11-27

### Added
- Merged Pull Request #4 contributed by Bartosz Wojcik (PELock): Added Resource Cracker alongside Resource Hacker as an optional PE resource extraction and inspection tool in Windows reverse engineering rule definitions.
- Synchronized Resource Cracker reference across Windsurf rules (.windsurf/rules/rea-universal-orchestrator.md), Universal Orchestrator skill (rea-universal-orchestrator/SKILL.md), and Binary Disassembly skill (rea-binary-disassembly/SKILL.md) across .agents/skills/, skills/, and skills/rea-core/.
- Integrated ecosystem documentation link in README.md for the Reverse Engineering Wi-Fi Router hardware and firmware framework.

### Fixed
- Added docs/.nojekyll to disable Jekyll Liquid template processing on static documentation directories and resolve GitHub Pages build failures caused by JavaScript object braces inside markdown planning files.

### Changed
- Version synchronized to 2.4.1 across package.json, .claude-plugin/plugin.json, and claude-skills.json.
- Verified all 541 skills via npm test (check-skills.mjs) with 0 errors and 0 warnings.

## [2.4.0] - 2026-11-20

### Added
- Superpowers Agent Reasoning Suite (15 skills across new superpowers category): Integrated the complete agent reasoning and planning discipline from obra/superpowers including using-superpowers, brainstorming, writing-plans, executing-plans, systematic-debugging, test-driven-development, subagent-driven-development, using-git-worktrees, verification-before-completion, requesting-code-review, receiving-code-review, finishing-a-development-branch, diagnosing-superpowers, dispatching-parallel-agents, and writing-skills.
- Apktool Android Binary Reverse Engineering Toolchain (apktool in mobile category): Integrated the industry-standard reverse engineering toolchain from iBotPeaches/Apktool. Decodes binary XMLs and resources.arsc to human-readable form, disassembles classes.dex into Smali bytecode, enables manifest permission patching, rebuilds modified APKs with aapt2, and signs with zipalign and apksigner.
- Expanded Everything Claude Code (ECC) Engineering Suite: Added 282 new specialized software engineering skills from affaan-m/ecc, expanding the ECC collection to 328 skills covering framework design patterns (React, Next.js, Angular, Vue, Django, Spring Boot, Quarkus, Laravel, Go, Rust, C#, .NET), observability, security audits, database query tuning, and autonomous testing.
- Optimized Agent Reach Internet Intelligence: Updated agent-reach from Panniantong/agent-reach with dedicated parsers for Reddit comment trees, LinkedIn company profiles, Instagram bios and posts, Zhihu discussions, and Substack publication feeds.
- Total library scale: 541 skills across 42 categories.

### Changed
- Version synchronized to 2.4.0 across package.json, .claude-plugin/plugin.json, and claude-skills.json.
- Updated documentation across README.md, MINDMAP.md, AGENTS.md, docs/index.html, and docs/llms.txt.
- Specification test suite check-skills.mjs verified with 0 errors and 0 warnings across all 541 skills.

## [2.3.0] - 2026-11-20

### Added
- Anti-Slop Clean Output Suite (6 skills across anti-slop category): Integrated from miqdadbadjuber/anti-slop to stop generic AI interfaces, robotic comments, and marketing hyperbole (antislop, antislop-code, antislop-copywriting, antislop-human, antislop-layoutmobile, antislop-ui).
- Design Vocabulary and Craft Systems (3 skills across design-taste category): Integrated 24-command design vocabulary from pbakaus/impeccable, gallery-distilled frontend art direction from Leonxlnx/taste-skill (design-taste-frontend), and 10-item designer acceptance gates from educlopez/ui-craft (ui-craft).
- Writing Quality and Anti-AI-Slop (1 skill in writing-quality category): Integrated from jalaalrd/anti-ai-slop-writing to eliminate 50+ robotic words, formulaic transitions, and rule-of-three sentence structures (anti-ai-slop-writing).
- Cross-Session Persistent Memory Compression (1 skill in agent-memory category): Integrated from thedotmack/claude-mem for transcript-based memory snapshots surviving across coding sessions (claude-mem).
- High-Performance Headless Browser (1 skill in browser-automation category): Integrated from lightpanda-io/browser with Zig-based engine consuming 16x less memory and running 9x faster than Chromium (lightpanda).
- Official Community Skills Catalog (1 skill in resources category): Integrated from VoltAgent/awesome-agent-skills (awesome-agent-skills).
- 5 New REA Core Additions: rea-analysis-optimization, rea-changelog-update, rea-ci-tests-audit, rea-tool-design, and reverse-engineer-anything.
- 47 New Everything Claude Code (ECC) skills.
- Total library scale: 243 skills across 41 categories.

## [2.2.0] - 2026-11-19

### Added
- Understand Anything Codebase Understanding and Knowledge Graph Suite (9 skills + 10 analysis agents across codebase-understanding category): Integrated from Egonex-AI/Understand-Anything for AST repository analysis, interactive React/xyflow dashboard with Louvain community detection, codebase Q&A, git diff impact prediction, domain flow mapping, and developer onboarding walkthroughs.
- Total library scale: 178 skills across 35 categories.

## [2.1.0] - 2026-10-28

### Added
- **Full PayloadsAllTheThings Integration (63 Payload Skills across 4 New Categories):** Integrated the complete [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/payloadsallthethings) library as structured `SKILL.md` files with operational workflows, full payload content, and REA MCP integration hooks.
  - `payloads-injection` (18 skills): SQL, XSS, XXE, SSRF, SSTI, Command, LDAP, NoSQL, GraphQL, XPath, XSLT, LaTeX, SAML, SSI, HPP, CSV, Prototype Pollution, Prompt Injection
  - `payloads-web` (29 skills): CORS, CRLF, CSRF, Open Redirect, LFI/RFI, Path Traversal, Deserialization, File Upload, Request Smuggling, Cache Deception, OAuth, JWT, IDOR, Race Conditions, WebSocket, CSS Injection, Clickjacking, Type Juggling, Mass Assignment, Dep Confusion, Account Takeover, Brute Force, Business Logic, API Key Leaks, CVE Exploits, Reverse Proxy, vHosts, Hidden Params, ORM Leak
  - `payloads-research` (15 skills): DOM Clobbering, Encoding, ReDoS, DNS Rebinding, Tabnabbing, XS-Leak, Headless Browser, CSPT, GWT, Ext Variable, Java RMI, Insecure Randomness, Mgmt Interface, SCM Exposure, Zip Slip
  - `payloads-resources` (1 skill): Pentest Methodology & Resources
- **Total: 163 skills across 29 categories** (up from 100 across 25)
- **Integration Script:** Added `scripts/integrate-payloads.mjs` for automated PATT skill generation
- **Updated `scripts/build-manifests.mjs`** with 4 new PATT categories
- **Updated `AGENTS.md`** with the full PATT integration directive
- **Updated `README.md`** with full PATT skill index (63 skills) and category table

### Changed
- Package version bumped to `2.1.0`
- Plugin description updated to reflect 163-skill suite
- Claude-skills.json regenerated with 29 categories and 163 skills

## [2.0.0] - 2026-10-28

### Added
- **Full `claude-red` Integration (79 Security Assessment Skills across 23 Categories):** Integrated the complete categorized skill tree (`web`, `auth`, `active-directory`, `wireless`, `cloud`, `mobile`, `iot`, `infrastructure`, `exploit-dev`, `fuzzing`, `recon`, `api`, `container`, `cicd`, `crypto`, `privesc`, `post-exploitation`, `forensics`, `supply-chain`, `social-engineering`, `network`, `ai`, `utility`) alongside our **REA Core (12 skills)** and **Agent Ecosystem (9 skills)** — totaling **100 skills across 25 categories**.
- **Matt Pocock Agent Skills Standard & Claude Plugin Packaging:** Added `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.agents/invocation.md`, `.agents/adr/0001..0004`, and `agents/openai.yaml` descriptors for all 100 skills.
- **Interactive REA Grilling Protocol (`rea-grill-me` & `rea-grilling`):** Frontier-question scoping interview before complex reverse-engineering and security audit tasks.
- **CLI Installer & Manifest Tooling:** Added `install.sh`, `tools/build_manifest.py`, `claude-skills.json`, `MINDMAP.md`, `SECURITY.md`, and `CONTRIBUTING.md`.
- **Technical SEO & AI Discovery:** Added JSON-LD structured data, `docs/sitemap.xml`, `docs/robots.txt`, and `docs/llms.txt`.
