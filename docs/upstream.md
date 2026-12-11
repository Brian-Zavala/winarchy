# Upstream

What changed in Omarchy since Winarchy last reviewed it, newest first. Written by the daily upstream workflow (lib/upstream.ps1); porting a change is a reviewed step (agents/skills/upstream-sync.md).

## 2026-12-11

2239 new commit(s) on omacom/omarchy@quattro, [454b67d...a596c92](https://github.com/omacom/omarchy/compare/454b67d95fd63c269c5315836a098038a0c61716...quattro).

Only the first 250 commits and 300 files fit in one comparison: follow the link for the rest.

**New Omarchy release: v4.6.1** (Winarchy tracked v4.0.4). Themes and backgrounds follow it; check its notes: https://github.com/omacom/omarchy/releases/tag/v4.6.1

| Area | Upstream files | Winarchy files to review |
|---|---|---|
| Other | `.github/CODEOWNERS`<br>`.github/ci-qemu/Dockerfile`<br>`.github/dependabot.yml`<br>`.github/pull_request_template.md`<br>`.github/workflows/actions.lock`<br>`.github/workflows/ci-qemu-image.yml`<br>and 80 more | - |
| Conventions | `AGENTS.md` | `AGENTS.md`<br>`docs/` |
| Manual | `README.md` | `README.md` |
| CLI | `bin/omarchy` | `bin/winarchy.ps1`<br>`lib/cli.ps1` |
| Coding agents | `bin/omarchy-agent`<br>`bin/omarchy-agent-cpu-supported`<br>`bin/omarchy-agent-crash`<br>`bin/omarchy-agent-instructions`<br>`bin/omarchy-agent-integrate-herdr`<br>`bin/omarchy-agent-launcher`<br>and 11 more | `lib/agents.ps1` |
| Agent accounts | `bin/omarchy-agent-account-add`<br>`bin/omarchy-agent-account-copy`<br>`bin/omarchy-agent-account-dispatch`<br>`bin/omarchy-agent-account-exec`<br>`bin/omarchy-agent-account-home`<br>`bin/omarchy-agent-account-list`<br>and 7 more | `lib/accounts.ps1` |
| Agent usage | `bin/omarchy-agent-usage-agy`<br>`bin/omarchy-agent-usage-claude`<br>`bin/omarchy-agent-usage-codex`<br>`bin/omarchy-agent-usage-copilot`<br>`bin/omarchy-agent-usage-cursor`<br>`bin/omarchy-agent-usage-deepseek`<br>and 18 more | `lib/agents/` |
| Other commands | `bin/omarchy-apply-bluetooth-privacy`<br>`bin/omarchy-apply-fingerprint-pam`<br>`bin/omarchy-apply-gpu-memory`<br>`bin/omarchy-apply-hardware`<br>`bin/omarchy-apply-high-memory`<br>`bin/omarchy-apply-hp-omnibook-x14-kr1-sleep`<br>and 144 more | `lib/` |
| Launchers | `bin/omarchy-cmd-browser-handoff`<br>`bin/omarchy-cmd-browser-prewarm-stop`<br>`bin/omarchy-cmd-complete`<br>`bin/omarchy-cmd-default-browser`<br>`bin/omarchy-cmd-editor-mimetypes`<br>`bin/omarchy-cmd-run`<br>and 1 more | `ahk/launchers.ahk`<br>`ahk/menu.ahk` |

Commits:

- [d38a1c5](https://github.com/omacom/omarchy/commit/d38a1c522d3f22fd020916cf7a6535d3579382d0) Play the Omarchy welcome tune the first time cliamp opens (#20983)
- [255bb00](https://github.com/omacom/omarchy/commit/255bb001ae275268ba7b4b19984fc48c4eb57811) Speed up omarchy-splash initramfs builds (#21190)
- [152819e](https://github.com/omacom/omarchy/commit/152819e0c53362818b2972afebe014b06aeec0cd) Show blank slate in Game Vibes Studio when no models are available (#21198)
- [72f4b8d](https://github.com/omacom/omarchy/commit/72f4b8d04db23c512984724b746036f94b7ac974) Revert "Use Qt6 VCL backend for LibreOffice (#20391)" (#21208)
- [24d65aa](https://github.com/omacom/omarchy/commit/24d65aa194a2c9659661a15592a92e90464ff9ec) Improve snapshot menu readability (#21207)
- [8337222](https://github.com/omacom/omarchy/commit/8337222b108fb0b4d19b07c3ea249d4173f896b9) Wake the display and lock screen when opening the laptop lid (#21163)
- [f8cd14d](https://github.com/omacom/omarchy/commit/f8cd14d8d2a668d7cf7064b4ec34ca0ce0e6e907) Disable Epic Games Launcher minimize-to-tray by default (#21212)
- [9d36c95](https://github.com/omacom/omarchy/commit/9d36c95445ef86c6a0bafce22db9ab32e09823fa) Add opt-in Secure Boot Type 1 publishing in omarchy-boot-sync (#21201)
- [a63cb72](https://github.com/omacom/omarchy/commit/a63cb723e074608748227f5fbc990d1b026ae449) Stop scanning out every fullscreen window directly (#21211)
- [ba71279](https://github.com/omacom/omarchy/commit/ba7127995a38ac81ba4b9bf5252496549933b1f7) Draw the Epic Games Launcher menu entries with Epic's real logo (#21209)
- [214f452](https://github.com/omacom/omarchy/commit/214f452aef599498caf24d4054e5ad8c859e82f0) Update translations (#21213)
- [8428490](https://github.com/omacom/omarchy/commit/8428490d60fdfa6f8211dc74da3bccb760d2cc59) Stop the boot splash at once on fresh installs (#21114)
- [7bdd566](https://github.com/omacom/omarchy/commit/7bdd566fbf123db40325da83b858bc0be0f33e0b) Rebuild pre-built initramfs in the background after first boot (#21210)
- [f95ebf6](https://github.com/omacom/omarchy/commit/f95ebf639acb2e005614e139916e21b8c63035ec) Centre menu icons by their ink, not their advance (#21214)
- [d5ffccc](https://github.com/omacom/omarchy/commit/d5ffccc53736af884c817ec393e5febfc4cbd7ef) Name the Epic rows Epic Games again, since the longer name does not fit (#21217)
- [1d64259](https://github.com/omacom/omarchy/commit/1d64259776a7e473362cfa5043c6c54c38616999) Update translations (#21222)
- [4db764e](https://github.com/omacom/omarchy/commit/4db764e8b9da56c8a46e5e7368694a8c5d8051a5) Use prebuilt linux-omarchy-nvidia-580xx modules (#21228)
- [75f3e08](https://github.com/omacom/omarchy/commit/75f3e08bcc9da9110bd02f579ec408ec3f3f9ea4) Document opt-in UEFI Secure Boot in manual and docs (#21231)
- [23d2f56](https://github.com/omacom/omarchy/commit/23d2f56556326153b48ffbb6d084941e0f229159) Update translations (#21242)
- [9bc01e7](https://github.com/omacom/omarchy/commit/9bc01e7ce6f1b1f30fde9605acc64a86fe11b08b) Update translations (#21246)
- [80d88d5](https://github.com/omacom/omarchy/commit/80d88d53c86af26582562923fc387c9be05fe257) Insert Secure Boot kernel switches before -- (#21252)
- [f0dc841](https://github.com/omacom/omarchy/commit/f0dc841c9926b495d07fe6abfa725425179f903f) Keep trial entry in BootOrder and finalize on stale BootCurrent (#21261)
- [3563cc9](https://github.com/omacom/omarchy/commit/3563cc9e028fa088c5b4e2b8931abb2ac52429ca) Enable Apple Silicon GPU support in btop (#21186)
- [d6497e8](https://github.com/omacom/omarchy/commit/d6497e8f1dc4cfefe5936dc11dd6d138c5592fc6) Dual boot Windows on systemd-boot with Omarchy's images on an XBOOTLDR partition (#21250)
- [35a994f](https://github.com/omacom/omarchy/commit/35a994f32124d84be5633a7d731f96bc94daebfb) Fix boot-sync signing with ukify 262 (#21084)
- [8210b67](https://github.com/omacom/omarchy/commit/8210b67b7f0d59d8944e60382fe652d77dcd9061) Make the dock glassy by default, set like the bar's background (#21224)
- [952b9dd](https://github.com/omacom/omarchy/commit/952b9dd3115968358154d1a0ed71a9eb24c6c8e2) Tag Proton games launched outside Steam, and keep every game from idling (#21283)
- [be7119c](https://github.com/omacom/omarchy/commit/be7119ce19664c8fbd5dee17afb709d0c775c479) Update translations (#21297)
- [765a40c](https://github.com/omacom/omarchy/commit/765a40cc43b69d7ce83683554e7511097a32d6e3) Give a KEYMAP-only console its XKB layout while the splash's hooks wait on a .pacnew (#21290)
- [b918a78](https://github.com/omacom/omarchy/commit/b918a78db0764ee1d215d66a609f8bc3df49517e) Quit Steam before removing it (#21309)
- [b117026](https://github.com/omacom/omarchy/commit/b1170260ce80826fc8287bd02dd5d77a404a82d3) Call the Cursor editor Grok Build, with Grok's mark (#21307)
- [e6079f6](https://github.com/omacom/omarchy/commit/e6079f6725aff883ffec14d965e3b0b9c6da476c) Update translations (#21317)
- [a900c1f](https://github.com/omacom/omarchy/commit/a900c1f706e4b87bc901044e5e15c02fd521e720) Make agent notifications consistent: ready again, title and description, agent logos (#21128)
- [5742de2](https://github.com/omacom/omarchy/commit/5742de23cc307c79b37f25e5b6b5134882035ba3) Add Auto Dock: a glassy shelf only once the workspace has a window (#21145)
- [b6127f6](https://github.com/omacom/omarchy/commit/b6127f6c0914cd48a83ccea000af2d5e72c39332) Fix T2 repo migration for providers and included files (#21281)
- [70a06cf](https://github.com/omacom/omarchy/commit/70a06cf45b6b4d53529478ea4b0d7a40aaeb8ebb) Quiet T2 Mac fan curve under bursty loads (#21316)
- [639b13a](https://github.com/omacom/omarchy/commit/639b13a5c1b6359f8f79316d705ed2de5ec7aed3) Update translations (#21318)
- [b063791](https://github.com/omacom/omarchy/commit/b06379149f71ddf04210418c4128732a5d282b4a) Keep agent dispatchers out of the package tree (#21109)
- [10fd49c](https://github.com/omacom/omarchy/commit/10fd49cba37102cd8daf991ccd5ad0e17fa20dc6) Skip NVIDIA DRM devices in omarchy-splash-hold (#21280)
- [10fcf81](https://github.com/omacom/omarchy/commit/10fcf81879d6a640bc28c5fbad7100c3f0a7e2d5) Retry mounting a freshly unlocked drive until UDisks2 allows it (#21151)
- [ead317f](https://github.com/omacom/omarchy/commit/ead317fb5461efe10f349606b6c7ed85fc0181d5) Update translations (#21319)
- [4ec0b8c](https://github.com/omacom/omarchy/commit/4ec0b8c8dc510fccbce3af9c4033d4dedfa225ba) Wait for a connected native display before leaving firmware splash (#21279)
- [a072450](https://github.com/omacom/omarchy/commit/a072450ce49391bfbdcfd0a609c99dca1fd8e207) Keep KillMode=process intact and wait for network in omarchy-agent-resume (#21296)
- [0985624](https://github.com/omacom/omarchy/commit/0985624a956de9330661d7371f0bbbe4c2af7d13) Keep terminals alive when a child process hits the OOM cap (#21315)
- [9cbb906](https://github.com/omacom/omarchy/commit/9cbb9068269bf3c5db79b8a6e34c9db561e7d0b8) Give the HP OmniBook Ultra 14 working speakers and microphones (#21328)
- [2ac6b0f](https://github.com/omacom/omarchy/commit/2ac6b0f9450d79c765b2213f57c137db0b36e15d) Update translations (#21331)
- [4d0085b](https://github.com/omacom/omarchy/commit/4d0085be342243ad8c67a902b73c50ffe05d8b87) Defer app-graphical.slice MemorySwapMax cap from #21315 (#21332)
- [dbc2c90](https://github.com/omacom/omarchy/commit/dbc2c902f5322caf933469c38120215b421b55da) Recover device trees a snapshot restore left behind (#20861)
- [874548a](https://github.com/omacom/omarchy/commit/874548a37e5b0da0846db7f80f3f3011a6f9bcd4) Wait for the next track's title before showing the media skip OSD (#19556)
- [73d9734](https://github.com/omacom/omarchy/commit/73d9734780be44073226235e3848efcc54638dbc) Keep Antigravity usage refreshes from opening sign-in tabs (#21313)
- [149315c](https://github.com/omacom/omarchy/commit/149315c3e686334de462043a89abeed0f358df21) Add --local-model, --provider, and --every-login to omarchy agent resume (#21372)
- [2847263](https://github.com/omacom/omarchy/commit/2847263b515d2a1871aaf200c247ff21d4bca3dd) Add Tiny: lean Hyprland session and Ctrl+Reboot menu variant (#20674)
- [f21ee85](https://github.com/omacom/omarchy/commit/f21ee8558720871b39fb51070cb3afe66bb9c426) Update translations (#21379)
- [7783a24](https://github.com/omacom/omarchy/commit/7783a2466660e66fc3a107d81631f292d20c7bf5) Fix multi-kernel ESP exhaustion and duplicate hook rebuilds during systemd-boot sync and switch finalize (#21377)
- [157f6a4](https://github.com/omacom/omarchy/commit/157f6a4a9d4e17eef69de6b55392183aca96e63d) Keep 95-omarchy-boot-trial.hook on disk until pacman -U finishes (#21383)
- [38a1483](https://github.com/omacom/omarchy/commit/38a1483139022390eaee2b95cb60a3f79de81b80) Add omarchy system stats memory for real memory and model headroom (#21385)
- [44b06cf](https://github.com/omacom/omarchy/commit/44b06cf9dd6484fb60754124602d3844038c8234) Start the document portal only where Flatpak or Snap is installed (#21387)
- [6bf049b](https://github.com/omacom/omarchy/commit/6bf049bc9171a6746b2cb1a98d0c2d002a407904) Count per-CPU free pagesets as free in omarchy system stats memory (#21388)
- [d75c481](https://github.com/omacom/omarchy/commit/d75c48196a648e1de1197a6b60ee765cbafcf03d) Keep dictation and the crash watcher off in Tiny (#21386)
- [322523c](https://github.com/omacom/omarchy/commit/322523c11279ed36451049859d56d5b9c048b9ad) Keep weather units accurate when wttr.in is unavailable (#21397)
- [87788b5](https://github.com/omacom/omarchy/commit/87788b5d532b6aa42ea76d9f5a95264f03e6198b) Update translations (#21398)
- [625fb38](https://github.com/omacom/omarchy/commit/625fb38289229b5f797e5fd95d96be9258fe8f90) Select V4L2 video decoder in Chromium on Snapdragon laptops (#21353)
- [12955d1](https://github.com/omacom/omarchy/commit/12955d194b6634b047d2e776c6a0ed6cf231d158) Enable s2idle deep sleep and USB power management on HP OmniBook Ultra 14 (#21408)
- [a454c84](https://github.com/omacom/omarchy/commit/a454c84ce6b8f7e960ca76503888d6d504927631) Stub omarchy-theme-set-splash in platform-setup-test (#21450)
- [de46768](https://github.com/omacom/omarchy/commit/de46768fbcee21d3dbe97088f15242f126a3fa15) Harden Greptile review config (#21453)
- [dcdb274](https://github.com/omacom/omarchy/commit/dcdb27440dd9f86917729a4b453e7144debc59df) Migrate existing IPU7 installs to the signed kernel modules (#21357)
- [951a765](https://github.com/omacom/omarchy/commit/951a765f644d298b4eaa294eb4750b68764980c5) Add o alias for omarchy (#21462)
- [9a1ed02](https://github.com/omacom/omarchy/commit/9a1ed02c9aaf65b25e0e7ec268739600458f187f) Lock GitHub Actions dependencies with actions.lock (#21465)
- [48de021](https://github.com/omacom/omarchy/commit/48de021e50e36855fabacb17d66a84b39dc955ca) Wait for WirePlumber to persist speaker tuning as default sink (#21392)
- [861c2cf](https://github.com/omacom/omarchy/commit/861c2cf1cafc901d18f5b2bc5358736ec913a17f) Add Dependabot config for GitHub Actions with 7-day cooldown (#21467)
- [b4619be](https://github.com/omacom/omarchy/commit/b4619be0d86675e76629b26179d8c00794e67f9b) Add CODEOWNERS for workflow and CI paths (#21468)
- [66392e2](https://github.com/omacom/omarchy/commit/66392e2e34ef25010491709b512ed9faa649aa7b) Ship omarchy-boot-secure by default on x86_64 (#21472)
- [b164127](https://github.com/omacom/omarchy/commit/b1641276aee9a277741a852c0f401af96169ffa7) Install xpadneo prebuilt and signed on linux-omarchy (#21448)
- [1bdef8e](https://github.com/omacom/omarchy/commit/1bdef8e0501a8cb6d6fa93167b3f76be61bc33fe) Enable intel-lpmd on Arrow Lake-H Intel laptops (#21457)
- [eeffd6d](https://github.com/omacom/omarchy/commit/eeffd6df51ebec6fe95c72c7f876ed7eb63de039) Stub _package_dir_modes_repair in passwordless grant lifecycle test (#21484)
- [6762142](https://github.com/omacom/omarchy/commit/676214259f999387261897e981833b2a465c2065) Keep Intel i915 on DRM in kmscon (#21460)
- [28d0d07](https://github.com/omacom/omarchy/commit/28d0d073d1ec12e2c3080222c3677108de0ad225) Discover packaged commands in dev-linked omarchy CLI (#21478)
- [e169d6e](https://github.com/omacom/omarchy/commit/e169d6e77e38089b9b770f92148b5904e9fa2381) Stream thinking, activity, and network models in Game Vibes Studio (#21489)
- [cdded80](https://github.com/omacom/omarchy/commit/cdded80de5203a62793cb7dfa08aaa6c2b65805a) Keep wired Xbox controllers working with xpadneo (#8489)
- [4c13dc3](https://github.com/omacom/omarchy/commit/4c13dc3e0709dde5eaf3244b34441f8b3e774d76) Don't add controller users to the input group (#12895)
- [76efc81](https://github.com/omacom/omarchy/commit/76efc8148cc015824c7d150c23542407cee8c4af) Enable battery-only Wi-Fi power save for verified low-latency radios (#21495)
- [dfe16c2](https://github.com/omacom/omarchy/commit/dfe16c262730173e07173e5a20068534e35476b7) Ask pacman whether the kernel is pinned before moving xpadneo off DKMS (#21486)
- [6d85619](https://github.com/omacom/omarchy/commit/6d856199265924f9a44b2e4c711ea56d46bba2e5) Enable Bluetooth privacy so BLE Xbox controllers keep their pairing (#21258)
- [6c4485a](https://github.com/omacom/omarchy/commit/6c4485ae1634cdf1e4f956a2a81f99df38c10454) Make Bluetooth Xbox controllers work out of the box on linux-omarchy (#21477)
- [13c9bbf](https://github.com/omacom/omarchy/commit/13c9bbf45ead91a1659575a8f8f1549231eca785) Run zoxide add and herdr tab rename asynchronously on cd (#21510)
- [15a2294](https://github.com/omacom/omarchy/commit/15a2294c645f4726d03354e2a4add8f4f7c5915a) Tab-complete theme, font, and icon names (#21511)
- [b05efe0](https://github.com/omacom/omarchy/commit/b05efe0395d8f60e8c335b8519b3fa3918736f99) Show a tiny status bar in Tiny (#21517)
- [48daa9b](https://github.com/omacom/omarchy/commit/48daa9bd84cea85b19757a349646e5d87fa7fa04) Recognize the boot splash's processes beside a cgroup v1 hierarchy (#20609)
- [7e4aeb1](https://github.com/omacom/omarchy/commit/7e4aeb1df27c5c55c142d50f37548b6339f398d4) Don't start the shell when restarting it in Tiny (#21526)
- [85c690e](https://github.com/omacom/omarchy/commit/85c690eb623ecea8c8402e57b60a8879015c81a6) Show Tiny's background in the theme's colors (#21521)
- [b230c16](https://github.com/omacom/omarchy/commit/b230c1667128774c4ead8db4f90b0d5e04d5e627) Add omarchy bluetooth start and stop (#21522)
- [2d89c7b](https://github.com/omacom/omarchy/commit/2d89c7b355accd7819f9ad292b903cf76c420dc8) Park audio on sockets and stop Bluetooth and shell units in Tiny (#21523)
- [cb2febc](https://github.com/omacom/omarchy/commit/cb2febca749b1d5d73f1186b7c44c18696c69893) fix(chromium): exclude runtime singleton directories from tmpfiles cleanup (#20811)
- [a170818](https://github.com/omacom/omarchy/commit/a170818a2d08f6141d714e24f5ddfd44ccaad8ba) Stop asking for a volume another unlock agent opened (#20638)
- [82d87a9](https://github.com/omacom/omarchy/commit/82d87a99d18f8862860c5ca1544626cf66cbd807) Drop notifications quietly in Tiny instead of failing their caller (#21534)
- [65affab](https://github.com/omacom/omarchy/commit/65affab8454e80d0b148ee9fdcfdffdc63683b96) Keep uwsm app-daemon, gvfs/dconf, and drive automount off in Tiny (#21525)
- [d5ef005](https://github.com/omacom/omarchy/commit/d5ef00596b7f42bf7c181a5b8b3f69aaf260c2d3) Add omarchy drive mount and unmount (#21530)
- [39809aa](https://github.com/omacom/omarchy/commit/39809aa71199042ece06dfa439ca83d73c332cda) Open apps and run commands in Tiny with a tiny launcher on Super+Space (#21536)
- [ee7dfbc](https://github.com/omacom/omarchy/commit/ee7dfbc1c15f95ccabe7767d0bb13074ddb1a9e5) Don't launch a terminal by default in Tiny (#21542)
- [c2cbb5f](https://github.com/omacom/omarchy/commit/c2cbb5f06d446dc9a85449a0bfc2404d7391e1da) Rename omarchy system reboot tiny to omarchy system tiny (#21545)
- [e52b69d](https://github.com/omacom/omarchy/commit/e52b69d3b3b6991ccdd434e1ef6e6f02ed62bb1a) Update translations (#21548)
- [cb15b75](https://github.com/omacom/omarchy/commit/cb15b75c4fa5bd18455b0d95198c510543cedc37) Add Microsoft Surface Pro 12th Edition hardware setup (#21559)
- [577bb36](https://github.com/omacom/omarchy/commit/577bb369a6edc91f371afb827f02ebbb89863fee) Swap stock Mesa/vulkan-asahi to mesa-aurora/vulkan-aurora on linux-aurora 7.3+ updates (#21454)
- [75c3a62](https://github.com/omacom/omarchy/commit/75c3a62bf896e627594651584759400a3e814a6f) Migrate legacy Apple Silicon voxtype and share-picker AUR builds to Omarchy packages (#21456)
- [932f3e1](https://github.com/omacom/omarchy/commit/932f3e138621e4359f39cce245d224e04a3712d0) Update translations (#21564)
- [30796ff](https://github.com/omacom/omarchy/commit/30796ff2ab1c1eb20c98287c2f4244e0c07466de) Warn during omarchy update when legacy Omarchy Mac repos are configured (#21455)
- [c82aef5](https://github.com/omacom/omarchy/commit/c82aef5ea06b0bb53757085c5d377517be7c702b) Update translations (#21565)
- [c7e5070](https://github.com/omacom/omarchy/commit/c7e50702995442e6e9da86185e90d774eaef5972) Open a terminal for launcher commands only on output or failure (#21552)
- [6d8bbe6](https://github.com/omacom/omarchy/commit/6d8bbe64c48b604d5c947c2e0c1a362aaf10fdf6) Treat app word prefixes as label prefixes in menu search (#10457)
- [4f6d4a8](https://github.com/omacom/omarchy/commit/4f6d4a855f9b77dfe2250885f9cfdc3ee45af8f5) Grant local seat access to DRM accelerator devices (Intel NPU) (#21605)
- [9d08b1b](https://github.com/omacom/omarchy/commit/9d08b1bcc840e6c36653bd7b99cf3d2ad8ab0df0) Sign out before suspend in Tiny (#21601)
- [04b97e9](https://github.com/omacom/omarchy/commit/04b97e984e5d16b8bb238c7d95583a5e1a601c27) Complete a command's arguments beside its subcommands, and alias routes (#17714)
- [a81b43d](https://github.com/omacom/omarchy/commit/a81b43d6adb5b36cd769997eff96457e5e6e91fb) Keep Bluetooth selection stable and group repeated discovery names (#21603)
- [2dbce66](https://github.com/omacom/omarchy/commit/2dbce6685ce945bc87a90e1a20012c64d1cd7ad4) Add system suspend/hibernate, capture color, and fill remaining CLI completion gaps (#21617)
- [d756cd8](https://github.com/omacom/omarchy/commit/d756cd8dcf6e9f839e4587483de325792b345ddd) Share clipboard history entries over Taildrop (#21602)
- [a55a4e5](https://github.com/omacom/omarchy/commit/a55a4e5db5117986fb9aa479b55e49cf930f2bc8) Keep all CPU cores available across sleep/wake on intel-lpmd laptops (#21606)
- [7f322c4](https://github.com/omacom/omarchy/commit/7f322c455b8e33de533f24e99df58cb7fba9dbf1) Update translations (#21618)
- [03326da](https://github.com/omacom/omarchy/commit/03326da510832d78357f678c7162dcdeccf86ba0) Let important menu entries win search ties (#21612)
- [a0ccccd](https://github.com/omacom/omarchy/commit/a0ccccd532391511ac035d6dc9fff273d43127f5) Wire GNOME Keyring into omarchy-login PAM stack (#20542)
- [037b883](https://github.com/omacom/omarchy/commit/037b883be41abcecc018a212297643da2ef8c305) Give Snapper cleanup time to finish Limine sync (#21599)
- [8831519](https://github.com/omacom/omarchy/commit/8831519fd7d91ecdf7d4984915930c195d63ac33) Let Hyprland default to unblurred special workspaces (#21505)
- [088544a](https://github.com/omacom/omarchy/commit/088544af585406f4454e1589341411c6b21b1561) Let dock slots receive clicks at the screen edge (#21346)
- [2dea86d](https://github.com/omacom/omarchy/commit/2dea86d1dc51befb78164e60cd18289f9a75e29a) Fix layout switching for dash-prefixed keyboards (#21384)
- [a60bd27](https://github.com/omacom/omarchy/commit/a60bd2719b1880c00accf17fef07a10f7420b66d) Ask the hidden browser to quit before its service stops (#20977)
- [62016a1](https://github.com/omacom/omarchy/commit/62016a139079ea3edb21d690a75f944fca618053) Report when the running kernel disables hibernation (#21266)
- [690a5f8](https://github.com/omacom/omarchy/commit/690a5f8806e6cb9140a3b9f666c99418d6462501) Skip sof-firmware on legacy Intel HD Audio controllers (#21554)
- [f16e924](https://github.com/omacom/omarchy/commit/f16e924a0acdd5f7336802b8de30b5aad06ec328) Hide an idle cursor while a game has focus (#21619)
- [e1edeec](https://github.com/omacom/omarchy/commit/e1edeec64ca12b0506788dda29ce928660f4f2c7) Give RetroArch a Sunset Grid menu that follows the theme (#21620)
- [d38eeb7](https://github.com/omacom/omarchy/commit/d38eeb767730ae2126f8b712172f1dcc0ee11db7) Update translations (#21627)
- [5dbc2cd](https://github.com/omacom/omarchy/commit/5dbc2cd3e9e132215727f65939c9f449956785c4) Sync 90-omarchy-mac.conf test fixture and cover Asahi ALARM hooks (#21576)
- [60669ab](https://github.com/omacom/omarchy/commit/60669abc74372a59638076e1c11a7523e2eabaf8) Ignore OSC 3008 metadata in omarchy-cmd-run output detection (#21624)
- [3c69e46](https://github.com/omacom/omarchy/commit/3c69e460be3915af3033fdf017047fea3423122f) Update translations (#21628)
- [fefec46](https://github.com/omacom/omarchy/commit/fefec46ce9b9d341918d5ac4ec8874de6ae1d1d8) Update translations (#21629)
- [c212b3c](https://github.com/omacom/omarchy/commit/c212b3c9586a724baef4d2395d6879f4a2472e34) Count an Apple Silicon Mac as a Limine machine only once it activated Limine (#20896)
- [7bd5bb5](https://github.com/omacom/omarchy/commit/7bd5bb5fab2168476bf4a86dc45ee1ceae4cd207) Gate Apple-reachable Limine migrations on omarchy-boot-backend (#21575)
- [3a0c6c2](https://github.com/omacom/omarchy/commit/3a0c6c2b0f9fe6907650aa48f70ed99d92e76089) Install AMD's GPU tools by default, so btop shows AMD GPUs (#21622)
- [917d859](https://github.com/omacom/omarchy/commit/917d859e94ebefe9f7b810bdd9ee0d0d415aeb01) Preserve the fallback bar when editing dock pins (#21203)
- [9d4db78](https://github.com/omacom/omarchy/commit/9d4db7841d0ebae9a4986bbeacd664140c5d00b7) Preserve speaker balance when adjusting output volume (#21172)
- [2b1eb23](https://github.com/omacom/omarchy/commit/2b1eb23c3f14e26e50753d7257861baf1f1bd7a1) Add Setup > Security > Secure Boot guided flow (#21479)
- [e7e4c3d](https://github.com/omacom/omarchy/commit/e7e4c3d7edcb770e3aec7418ab5a87ec747f5a5b) Update translations (#21643)
- [5c97558](https://github.com/omacom/omarchy/commit/5c97558439703cc4a54a8a7c7757f66b2fef1e87) Skip vulkan-intel on pre-Gen7 Intel GPUs (#21555)
- [d788fd3](https://github.com/omacom/omarchy/commit/d788fd3ee81551af99f69c9fdf7903422dd6c3e4) Carry browser profile locks over a hostname change (#21634)
- [f536b2c](https://github.com/omacom/omarchy/commit/f536b2c260a06094629eb35941eb890edda849e8) Update Secure Boot, Fortnite, and bootloader docs (#21471)
- [05e0f55](https://github.com/omacom/omarchy/commit/05e0f55672fe9657cb84647db04e19467142a6e9) Migrate multi-kernel NVIDIA installs to prebuilt modules (#21394)
- [aad0bdf](https://github.com/omacom/omarchy/commit/aad0bdf316e83c23a4060d76d9652cf70a851b96) Update translations (#21646)
- [df5acf7](https://github.com/omacom/omarchy/commit/df5acf711376433c38ca93331e39f1409bf53943) Fold the boot loader switch into Setup > Security > Secure Boot (#21645)
- [554da1c](https://github.com/omacom/omarchy/commit/554da1c92e50a89367a37baafa69eb29fe4f4844) Update translations (#21651)
- [5ca317c](https://github.com/omacom/omarchy/commit/5ca317c2c66b61656ea606caf749b10fdf1d2bfa) Stop the boot loader switch from looping on reboots (#21663)
- [8b52200](https://github.com/omacom/omarchy/commit/8b52200efbf126755fba5319f49b6a378bff4085) Update translations (#21666)
- [ad3a0a2](https://github.com/omacom/omarchy/commit/ad3a0a241e26d1ece43e20a163e3c0c37ea06ada) Switch the power profile between AC and battery in Tiny (#21664)
- [9c08e99](https://github.com/omacom/omarchy/commit/9c08e99ed6bb8b8670d35798a996dada61d92118) Bring the manual in line with Omarchy 4.6 (#21695)
- [1c7bfcc](https://github.com/omacom/omarchy/commit/1c7bfcc439e880ccad1879388d4dfaa17929e7a4) Update translations (#21699)
- [214239a](https://github.com/omacom/omarchy/commit/214239acbd9e4c21f1605ad6d2f09c4408e90b68) Add aarch64 UEFI Secure Boot support to omarchy-boot-sync (#21412)
- [851c554](https://github.com/omacom/omarchy/commit/851c554427591c96bc6e113f9712c473aaf59e63) Update translations (#21704)
- [9ea58b8](https://github.com/omacom/omarchy/commit/9ea58b85a5f77c8ac2472a32324026b5df0f068c) Hold the state lock when reading lazy thumbnail counters in tests (#21711)
- [2898423](https://github.com/omacom/omarchy/commit/2898423976d596c49128a8038b9e8131fa60964e) Resync the clock when a network connection comes up (#15019)
- [e4d74ab](https://github.com/omacom/omarchy/commit/e4d74ab5fc785fd4cc45b2b0cc7db7336428409c) Update translations (#21757)
- [b2b38a2](https://github.com/omacom/omarchy/commit/b2b38a2b2afe6641240b5baef336bb8d37be023a) Let plugin add take a placement (#21783)
- [45d2137](https://github.com/omacom/omarchy/commit/45d2137c3a54cfcc798a1a783224bccecd9ac1e3) Update translations (#21784)
- [cdc02fb](https://github.com/omacom/omarchy/commit/cdc02fb78dc26711e0fb50d06f219a77d597fa1e) Keep locally patched nvidia-open-dkms when lockdown is off (#21751)
- [c0019dd](https://github.com/omacom/omarchy/commit/c0019dd90e87288d03c06e165ed56c061c698fa7) Migrate GTK bookmarks into Folio's app-owned bookmarks.json (#21781)
- [3fe4620](https://github.com/omacom/omarchy/commit/3fe46209e7acc8d9af747a268a7903ce535b3a01) Rewrite the manual for readers, fill its gaps, and put installing first (#21698)
- [2a8d481](https://github.com/omacom/omarchy/commit/2a8d4812be0ab8525f0b4049ac28eb70c6258a14) Wait for the skipped player to play again before showing the media skip OSD (#21832)
- [e4c0a95](https://github.com/omacom/omarchy/commit/e4c0a9536c9b36026910a252c11484223716238c) Update translations (#21844)
- [36b5608](https://github.com/omacom/omarchy/commit/36b5608db9b8008045a9689d2b54f4bb272733d6) Update translations (#21845)
- [82159a3](https://github.com/omacom/omarchy/commit/82159a3e3d0dabbdeb89f54c57522517b2bc8cb8) Follow the player through quick skips in a row for the media skip OSD (#21837)
- [b458878](https://github.com/omacom/omarchy/commit/b45887858e53191ad4d5e7e6f7f2595318a6500d) Make the Dropbox and Tailscale removal commands executable (#21859)
- [39224b7](https://github.com/omacom/omarchy/commit/39224b74bdf535467b6231dd701949877d67758f) Update translations (#21863)
- [697b951](https://github.com/omacom/omarchy/commit/697b9518da7754908b24b5f7d26b4111fa1e5640) Delete 1Password's local data when removing it (#21860)
- [07a39ec](https://github.com/omacom/omarchy/commit/07a39ecda999278b0f2d561be83e8cc9aac8a966) Turn a laptop's display off after ten idle minutes in Tiny (#21848)
- [d46c374](https://github.com/omacom/omarchy/commit/d46c3743cdebca62634974493bb469de4a70ffa8) Update translations (#21884)
- [40fcf0f](https://github.com/omacom/omarchy/commit/40fcf0ff5053329f4055ec46fe2986936f1f5ab7) Ship omarchy-boot-secure by default on non-Apple aarch64 (#21760)
- [b4694ba](https://github.com/omacom/omarchy/commit/b4694bafb635763e7facf1a276d62f5cc1b1d154) Update translations (#21904)
- [0bf2df8](https://github.com/omacom/omarchy/commit/0bf2df860eea9c5f87a257795ee09c64c62fa1b7) Carry over all SDDM autologin configs to greetd (#21746)
- [ac7ea1e](https://github.com/omacom/omarchy/commit/ac7ea1ea12feaaa77a281d6e1aa79fe29b60b258) Update translations (#21939)
- [b0365a6](https://github.com/omacom/omarchy/commit/b0365a626c283aa0c5d32333de205538142ec902) Re-authenticate sudo when update authorization expires (#21879)
- [0828a87](https://github.com/omacom/omarchy/commit/0828a87ece05caea259416c29f4fdba92c0f0a71) Update translations (#21949)
- [79174f4](https://github.com/omacom/omarchy/commit/79174f40fe7e78a8195bde0bed1f21c549d0f499) Silence jq when theme set runs without a Hyprland instance signature (#21965)
- [1fd6f3d](https://github.com/omacom/omarchy/commit/1fd6f3dced80c0e916107361417219770f9b231a) docs: update boot and Secure Boot docs for verified ARM64 support (#21975)
- [35f3e12](https://github.com/omacom/omarchy/commit/35f3e12f2eed36c56cb41d041ca7d61e4b413ac8) Pause wkd-sync during updates and repair stray pubring.kbx (#21719)
- [54c7ab7](https://github.com/omacom/omarchy/commit/54c7ab75fbc6865d4c6cfc5ca9302654bc725012) Update translations (#21983)
- [bcf1ec8](https://github.com/omacom/omarchy/commit/bcf1ec892e62c52974d7db613dfac6996c87e9e6) Flag TOCTOU races in review rules and testing docs (#21986)
- [0cd9503](https://github.com/omacom/omarchy/commit/0cd95031ac150326732677862d760eb00cbc98b1) Stop mock sudo -n from recreating the dropped cache (#21985)
- [d458292](https://github.com/omacom/omarchy/commit/d45829224cfe13e33287e1fdc403fd00cabb54db) Isolate boot backend in snapshot and factory-reset tests (#21992)
- [c517c7c](https://github.com/omacom/omarchy/commit/c517c7cd555de1ae104c7b245356b6f9cc1cd5fa) Bind lid close/open on device-tree laptops' gpio-keys switch (#19313)
- [55c7264](https://github.com/omacom/omarchy/commit/55c726481e4ca05a8244d0f2fb34ce382e4d8724) Name Qwen4 35B-A3B where the manual and examples named Qwen3.8 27B (#21922)
- [ab4e27f](https://github.com/omacom/omarchy/commit/ab4e27f7364566fd322ad363b43bcc7e1ae08e00) Update translations (#22038)
- [8351a14](https://github.com/omacom/omarchy/commit/8351a1450706e34b63ed70e0e21b2e004aac9573) Strip symbol table from omarchy-splash ICU stub (#22042)
- [1b8b901](https://github.com/omacom/omarchy/commit/1b8b9018f1e6548152ef5d8648d8862ecd29a472) Raise the GPU memory cap only where no discrete AMD card shares it (#22049)
- [cbc96b0](https://github.com/omacom/omarchy/commit/cbc96b066e53d114b553b8f3ad2157828832bd04) Fast boot: native DRM splash, slim initramfs hwdb, parallel shell startup, and pure-black logo reveal (#21888)
- [6f1671a](https://github.com/omacom/omarchy/commit/6f1671a0521509f920f430aa5b7f0871b174cd84) Gather the security commands under omarchy security (#21459)
- [5167e7b](https://github.com/omacom/omarchy/commit/5167e7b83fe1d89f1ec2f24e55a2d1e476fb7aaa) Update translations (#22097)
- [1e9aa00](https://github.com/omacom/omarchy/commit/1e9aa00227c9d4d78e055fcd6f6cad64d6bc8034) Grant active desktop user access to Qualcomm Hexagon NPU (#21464)
- [93954aa](https://github.com/omacom/omarchy/commit/93954aa5e170041ab04f52c3d737892b1f59cae0) Update translations (#22133)
- [e650c3c](https://github.com/omacom/omarchy/commit/e650c3c96f71e465b73f155aaa97d91f03d75ddb) Install the right audio package on the HP OmniBook 3 16-ct0 (#22130)
- [7830876](https://github.com/omacom/omarchy/commit/7830876238a1ae646bb78b4584bc01de869efb47) Detect N1x GPUs with PCI ID 10de:2e03 (#16354)
- [8b80f1d](https://github.com/omacom/omarchy/commit/8b80f1df796d9910519db8431268635602d7e657) Tune USB/PCIe sleep wakeup on HP OmniBook 5 14-he0 (#21582)
- [e0ae523](https://github.com/omacom/omarchy/commit/e0ae52369b831cfa1522391112ae68fdb85bd8a9) Keep the NVIDIA stack off on the Surface Laptop Ultra without a carveout memmap (#15888)
- [257af3e](https://github.com/omacom/omarchy/commit/257af3eb06dd0e379daa5e3354415105bd8b57e3) Add front camera tuning and support hook for ASUS Zenbook A14 (UX3407NA) (#21026)
- [ffb94f5](https://github.com/omacom/omarchy/commit/ffb94f5c8bd7ab6300a784c26f021d957ae0c86f) Include Adreno X2 AQE microcode in Snapdragon X2 initramfs (#21429)
- [fa4795d](https://github.com/omacom/omarchy/commit/fa4795d3e0d51f4730f4c3705bb21dcf045a73a2) Boot the LCD ASUS Vivobook S 14 S3407QA on its own device tree (#21989)
- [15c3d58](https://github.com/omacom/omarchy/commit/15c3d588dd495264a5ffc55075c9d4ac08e7cfb3) Run the Windows VM on aarch64 hosts as Windows 11 on ARM (#20648)
- [df0fb8e](https://github.com/omacom/omarchy/commit/df0fb8e757f505f90a722c48dcf5bcd91e5d5c1a) Count rollcall audio that PipeWire keeps behind a DSP filter (#22081)
- [769adaf](https://github.com/omacom/omarchy/commit/769adaf17211ed3e614ed486c0a52d12b9367f76) Update translations (#22166)
- [781b6b7](https://github.com/omacom/omarchy/commit/781b6b7291ead4234097f9e282f16efa78704c9e) Add Radxa Orion O6 and O6N board, Mali Vulkan, and CIX Sky1 audio support (#20090)
- [dcd54b0](https://github.com/omacom/omarchy/commit/dcd54b07bd90018b87a146921f821d218e2133a2) Show the disk unlock prompt on the HP OmniBook 3 16-ct0 (#22129)
- [9a8c3d2](https://github.com/omacom/omarchy/commit/9a8c3d2f174c93f1e6854996edc3bbd3b1456159) Match MBR boot entries in boot-switch and factory reset (#22170)
- [f15016c](https://github.com/omacom/omarchy/commit/f15016ce58f7314f4e1a1af10b2f76ae3e2d8a3b) Wait for Snapdragon camera sensors to bind before WirePlumber starts (#21271)
- [6e64537](https://github.com/omacom/omarchy/commit/6e6453765afdf0606873f5828df292d601134a66) Give the ASUS ProArt P16 (N1x) the ProArt P14's room for USB4 docks (#16667)
- [a902efb](https://github.com/omacom/omarchy/commit/a902efbdb292797013be2081a2ef10de08d0b423) Install ASUS's speaker amplifier tuning on the ASUS ProArt P16 (N1x) (#16663)
- [a31cf3f](https://github.com/omacom/omarchy/commit/a31cf3f3b3d9e8c7ce71ea84099c706e51277238) Load Surface Pro 12 keyboard modules before disk unlock (#20263)
- [39d35ba](https://github.com/omacom/omarchy/commit/39d35ba4f451ed784453e6ce96ef1be256a07e3f) Hold the Zenbook A16's NVMe link at PCIe Gen3 (#22132)
- [196bf5d](https://github.com/omacom/omarchy/commit/196bf5d06e3062f5b7107e8dfba27ce4a4dba081) Restore themed boot splash background and migrate existing installs to omarchy-splashd (#22198)
- [415a76c](https://github.com/omacom/omarchy/commit/415a76c0ae0d54f834e1e900af4544579b8b3a1f) Add automatic hardware-bound TPM2+PIN LUKS2 unlock and recovery-key overlay (#21887)
- [48acf78](https://github.com/omacom/omarchy/commit/48acf783dd4a13826cefbd115aec5f929a057131) Update translations (#22212)
- [0b21a49](https://github.com/omacom/omarchy/commit/0b21a490f180f85a3019af4acb02eac73be9f440) Show Deep sleep and Stand-by in battery history, fix usage flush, and add omarchy-battery-usage (#22209)
- [ca97fa8](https://github.com/omacom/omarchy/commit/ca97fa8ef658bd8f7d5726f14c35379d27e9e5e0) Update translations (#22217)
- [1cf7bf1](https://github.com/omacom/omarchy/commit/1cf7bf1dd43711f3429865a90800c3130ce9f786) Revert "Match MBR boot entries in boot-switch and factory reset" (#22223)
- [8e493c9](https://github.com/omacom/omarchy/commit/8e493c910ab4a1d5d4fdcc10fd7439f268c252fd) Require GPT partition table in omarchy-boot-switch (#22225)
- [d100f54](https://github.com/omacom/omarchy/commit/d100f54ef3d845f6cc4e4ae84b7faa1c2118cdb8) Drop dangling BootOrder entries before setting the boot order (#22162)
- [a5874a3](https://github.com/omacom/omarchy/commit/a5874a35ffd4c5ce111ed113776f858789504d98) Update translations (#22229)
- [b4036b7](https://github.com/omacom/omarchy/commit/b4036b753a7655748669bcbfd9e5485627edeb3c) Use linear 55-80 C T2 Mac fan curve (#22208)
- [7efcaf1](https://github.com/omacom/omarchy/commit/7efcaf1359c8d35720708692a5b4d3c2297a2489) Reboot to UEFI settings when Secure Boot is off in User Mode (#22344)
- [4ee5742](https://github.com/omacom/omarchy/commit/4ee57426895d47fe9d802aacf6d4c12605a9a7e2) Deduplicate disk recovery-key reminder across logins and dismissals (#22381)
- [76469aa](https://github.com/omacom/omarchy/commit/76469aa16dc74fbb043dc6de2fea3f6dfc7b3f32) Add Setup > Security > SSH with per-computer TPM SSH keys (#22435)
- [ffa4cfa](https://github.com/omacom/omarchy/commit/ffa4cfa5cc5d30eb84179e8934f8c9f9e26f843a) Style gum with ANSI palette colors instead of per-theme hex (#22472)
- [c870243](https://github.com/omacom/omarchy/commit/c8702433f21d4ba6049d7b281c96ff6d21e4de2a) Update translations (#22476)
- [9c067ea](https://github.com/omacom/omarchy/commit/9c067ea8d2ecc1e8de13ea82d8c509b20db9118d) Only offer Revoke SSH Key on GitHub when the computer has a TPM (#22479)
- [d10a208](https://github.com/omacom/omarchy/commit/d10a20835bf00ea3b1ad68135ab534b06b1261a7) Update translations (#22483)
- [4470ca3](https://github.com/omacom/omarchy/commit/4470ca3ab4c35516b2395b5003b25d237e5ae606) Add Omarchy Voice full-duplex desktop assistant and V4 router support (#22028)
- [e828d50](https://github.com/omacom/omarchy/commit/e828d50c00739abde15ceeb8d783971447ce324f) Update translations (#22529)
- [a688bef](https://github.com/omacom/omarchy/commit/a688bef4f55af2dd865d34ee76b531ceb31d531f) Guard Btrfs fstab migration against empty writes (#22158)
- [ab176ba](https://github.com/omacom/omarchy/commit/ab176ba29a25af894b77b41da145a67385bb1847) Offer linear buffers on GFX6-8 AMD GPUs to stop Chromium crashing (#21834)
- [970fe28](https://github.com/omacom/omarchy/commit/970fe2870a69ceef888723cc787b2b48fda0bf9e) Note Secure Boot requirement when installing Epic Games (#22392)
- [9dcc09c](https://github.com/omacom/omarchy/commit/9dcc09c3cf3aa26f4f94f6b351484709f5b534af) Clean leftover unowned NVIDIA DKMS modules in migration 1796247972 (#22145)
- [014225f](https://github.com/omacom/omarchy/commit/014225f4b1e45b1d728dff39a538463f85db34f8) Refresh theme previews with Folio (#22171)
- [29f4330](https://github.com/omacom/omarchy/commit/29f4330ce9cfcabd2812e6d0dce875b4f0ebfda0) Close Secure Boot setup window when Done is chosen (#22393)
- [4749883](https://github.com/omacom/omarchy/commit/47498830676cf8bf9d3ab117e89be55b63377ea3) Redraw Secure Boot header before setup prompts (#22394)
- [70a1063](https://github.com/omacom/omarchy/commit/70a1063c4f0184e467b6dc121ae8bf58cebb4a40) Capture theme previews at desktop scale (#22648)
- [014774a](https://github.com/omacom/omarchy/commit/014774ab14cd943b3292dbbd651c92b9b4c11bcd) Reorder World Clock cities without visual jank (#22707)
- [050b988](https://github.com/omacom/omarchy/commit/050b988402458bc2e364c855e2bf6566c4ab7b30) Configure fwupd for Omarchy Secure Boot (#22702)
- [e802a4c](https://github.com/omacom/omarchy/commit/e802a4c8c335b7d68d6d9797f04c488c584c4a3c) Restart-shell over SSH: recover the session display and skip the cover with none (#21743)
- [cc2cd97](https://github.com/omacom/omarchy/commit/cc2cd9724c6f94ef49ae2ffc03b10c1b418e582b) Block packaged Bun agents on x86-64 CPUs lacking SSE4.2 (#22795)
- [bffab22](https://github.com/omacom/omarchy/commit/bffab22703fb6265fb432265c59abd5f5d6cdb42) Install Intel VAAPI by PCI generation on hybrid GPUs (#8514)
- [b631a2b](https://github.com/omacom/omarchy/commit/b631a2b4f1e5a3dda50f339ee52c74767344ce0d) Abort in-flight Wi-Fi scans before running network speed tests (#22808)
- [dfd2437](https://github.com/omacom/omarchy/commit/dfd243718edfdef9ed68b83b43bc81b75a2f04ec) Export XDG_RUNTIME_DIR before launching the restart cover (#22819)
- [ad00e9a](https://github.com/omacom/omarchy/commit/ad00e9aa14723ed9b3aede0ccd7f93e18b17d8ee) Add Surface Laptop 8 front camera tuning (#22668)
- [03142da](https://github.com/omacom/omarchy/commit/03142da94cb400ca9fb5f0bfa35dbe6f82b07a43) Show the Surface Pro 11's battery cycle count from the Surface EC (#20484)
- [0030d06](https://github.com/omacom/omarchy/commit/0030d06a800452f8fe93a87a52e038fbb5882bbb) Configure s2idle sleep on HP OmniBook X 14-kr1xxx (#21276)
- [a596c92](https://github.com/omacom/omarchy/commit/a596c920856f2967d7b41daa30abcb70d8f12493) audio: tune the Lenovo Yoga Slim 7x 14Q8X9 speakers (#22309)

## 2026-10-04

72 new commit(s) on omacom/omarchy@quattro, [b421b1b...454b67d](https://github.com/omacom/omarchy/compare/b421b1b479ee9ea0863792282eee4ffeb50923dc...quattro).

| Area | Upstream files | Winarchy files to review |
|---|---|---|
| CLI | `bin/omarchy` | `bin/winarchy.ps1`<br>`lib/cli.ps1` |
| Coding agents | `bin/omarchy-agent`<br>`bin/omarchy-default-agent` | `lib/agents.ps1` |
| Agent accounts | `bin/omarchy-agent-account-add`<br>`bin/omarchy-agent-account-home`<br>`bin/omarchy-agent-account-list`<br>`bin/omarchy-agent-account-mode`<br>`bin/omarchy-agent-account-remove`<br>`bin/omarchy-agent-account-rename`<br>and 2 more | `lib/accounts.ps1` |
| Agent usage | `bin/omarchy-agent-usage-claude`<br>`bin/omarchy-agent-usage-codex`<br>`bin/omarchy-agent-usage-fireworks`<br>`bin/omarchy-agent-usage-grok`<br>`bin/omarchy-agent-usage-update` | `lib/agents/` |
| Other commands | `bin/omarchy-audio-output-sink`<br>`bin/omarchy-openclaw-onboard`<br>`bin/omarchy-provision-first-run`<br>`bin/omarchy-provision-owner`<br>`bin/omarchy-provision-user`<br>`bin/omarchy-restart-shell`<br>and 5 more | `lib/` |
| Install / Remove | `bin/omarchy-install-ai-openclaw`<br>`bin/omarchy-install-gaming-gpu-lib32`<br>`bin/omarchy-install-gaming-steam`<br>`bin/omarchy-install-openclaw-cli`<br>`bin/omarchy-remove-ai-openclaw` | `lib/catalog.ps1` |
| Menu | `bin/omarchy-menu-images` | `zebar/omarchy/menu.json`<br>`zebar/omarchy/menu.js`<br>`ahk/menu.ahk` |
| Other | `default/agents/skills/omarchy-app/SKILL.md`<br>`default/agents/skills/omarchy-app/templates.md`<br>`default/bash/fns/agent-accounts`<br>`default/sddm/hyprland.lua` | - |
| Theming | `default/themed/neovim.lua.tpl` | `lib/render.ps1`<br>`lib/themes.ps1`<br>`lib/targets.ps1` |
| Upstream only | `install/omarchy-base.packages`<br>`install/user/mise.sh`<br>`migrations/1788256455.sh`<br>`migrations/1790397381.sh`<br>`migrations/1790702362.sh`<br>`migrations/1790702606.sh`<br>and 38 more | - |
| Manual | `manual/14-omarchy-cli.md`<br>`manual/17-ai.md` | `manual/14-winarchy-cli.md`<br>`manual/17-ai.md` |
| Shell (bar, menu, OSD) | `shell/Ui/PanelKeyCatcher.qml`<br>`shell/plugins/README.md`<br>`shell/plugins/agents/Agent.qml`<br>`shell/plugins/agents/Main.qml`<br>`shell/plugins/agents/Panel.qml`<br>`shell/plugins/agents/README.md`<br>and 9 more | `zebar/omarchy/` |
| Top bar | `shell/plugins/bar/Bar.qml`<br>`shell/plugins/bar/widgets/Indicators.qml` | `zebar/omarchy/bar.html`<br>`zebar/omarchy/bar.css` |
| Bar panels | `shell/plugins/panels/audio/Model.js`<br>`shell/plugins/panels/audio/Panel.qml`<br>`shell/plugins/panels/monitor/Panel.qml`<br>`shell/plugins/panels/network/Model.js`<br>`shell/plugins/panels/network/Panel.qml` | `zebar/omarchy/` |

Commits:

- [c9faea7](https://github.com/omacom/omarchy/commit/c9faea7c55c560107d8c0172173db054c5359e69) Keep PwNode objects out of the audio panel's Repeater models
- [6e15d76](https://github.com/omacom/omarchy/commit/6e15d76a624762d8332322e3d2cd605f3c56fbbb) Drop key auto-repeat in the lock screen password field
- [8a13eac](https://github.com/omacom/omarchy/commit/8a13eac872988c722be4cb4765211593b61d6de9) Defer to system-auth in the polkit stack written by fingerprint/FIDO2 setup
- [21e7975](https://github.com/omacom/omarchy/commit/21e7975352da486e2ff30820a9abab4c020fa28e) Harden the polkit migration: exact-layout match, retry on failure, and tests
- [6df574c](https://github.com/omacom/omarchy/commit/6df574cbb472340ba55b7c283e1df43466124159) fix(shell): keep __sourceDir on third-party plugin manifests
- [bce0f51](https://github.com/omacom/omarchy/commit/bce0f512e080df078a2c012c2ade7a44e54faa51) Clear setgid when hardening Windows VM directories
- [45fd98f](https://github.com/omacom/omarchy/commit/45fd98f34408e02a0c07da185aeb40e5100246bc) Report why Windows VM directory hardening failed
- [14921a9](https://github.com/omacom/omarchy/commit/14921a956ea998362e82b82fac4b092d9bcdfe02) Treat idle timeout 0 as disabled, not immediate
- [4c5f363](https://github.com/omacom/omarchy/commit/4c5f363df79d7a0b41716912664511b723d86eac) Install lib32 graphics drivers before Steam
- [92f9864](https://github.com/omacom/omarchy/commit/92f9864c72976b388075be4015006296eff40449) Prevent lid closure from interrupting shutdown
- [65883c3](https://github.com/omacom/omarchy/commit/65883c389082650edb14db012466397afff8ac8b) Keep the lib32 driver helper from failing when no GPU is detected
- [eaaca77](https://github.com/omacom/omarchy/commit/eaaca77efb1d1b6cfda37a2b60c6a26772562fd6) Report shutdown failures and test blocked window closing
- [be18b32](https://github.com/omacom/omarchy/commit/be18b324f8e952523a0f94f8357b29e5c7eb5334) Install OpenClaw as the self-updating copy under ~/.openclaw
- [24d591d](https://github.com/omacom/omarchy/commit/24d591da14ca5bbd2013450006f912bdbd502318) Refuse before touching anything, and move an old gateway cleanly
- [44f5fd8](https://github.com/omacom/omarchy/commit/44f5fd8f0e53380cdd360066208ce885b6113364) Stop an old gateway before seeding, and refuse before installing
- [d2305ad](https://github.com/omacom/omarchy/commit/d2305add6a0ff88fe129cb473548f4fa3eceb459) Keep the OpenClaw that can open the state when removal keeps the state
- [8d25d6a](https://github.com/omacom/omarchy/commit/8d25d6aef3cc56df36f26fd5b979d1457aa20daf) Require a moved OpenClaw service to be running again
- [abf2f75](https://github.com/omacom/omarchy/commit/abf2f756f265ece1a9df476d142d3fcd4f6bcbc1) Judge a service by its program, and name any service left stopped
- [91fd24c](https://github.com/omacom/omarchy/commit/91fd24c2b1bc86ea458f0f6a3bf0ac83ab46ef31) Resolve the audio output sink through EasyEffects 8
- [64e102a](https://github.com/omacom/omarchy/commit/64e102aaf2386427a77c323fdabf80ce29566e55) Keep OpenClaw's gateway probes off the wizard's terminal
- [b71b905](https://github.com/omacom/omarchy/commit/b71b905548fd584dda0d23472f81bca4d7676d8d) Revert "Keep OpenClaw's gateway probes off the wizard's terminal"
- [bedc2a3](https://github.com/omacom/omarchy/commit/bedc2a39792d0af05f80446af4806f7482c38327) Keep shutdown worker on the same script path
- [8942b0c](https://github.com/omacom/omarchy/commit/8942b0cd4c249ff760872cb6e96361e84526fd23) Keep a moved OpenClaw gateway on the runtime's own Node
- [72da1ec](https://github.com/omacom/omarchy/commit/72da1ec851132c0ba0d5162c77c78c32ec04674c) Move only services still on the old package's script or Node
- [9f0d464](https://github.com/omacom/omarchy/commit/9f0d4641bd121a9d49a36ef8c9b08e6617f56d21) Know the runtime's OpenClaw by its own script
- [de86454](https://github.com/omacom/omarchy/commit/de8645490b49f6476e53d2526914e2bac9d3d2de) Leave a moved OpenClaw service stopped or disabled if it was
- [9ace84e](https://github.com/omacom/omarchy/commit/9ace84e6c3d47d3a04acdf8ac806837c8adeabbe) Keep OpenClaw's gateway probes off the wizard's terminal
- [92e1a27](https://github.com/omacom/omarchy/commit/92e1a27618d07530bb9dc18437bbe1fdf91a4708) Make the audio row test fail when a row is the node itself
- [a383e3e](https://github.com/omacom/omarchy/commit/a383e3efcb275c5b14018db0e520ea4682bc6b6f) Say what nodeFor resolves a row to after PipeWire recreates its node
- [1095f73](https://github.com/omacom/omarchy/commit/1095f73aa65778800f6b068bbf642f445138efe3) Fix Display panel display toggle using rejected hyprctl keyword
- [199ac6f](https://github.com/omacom/omarchy/commit/199ac6fc282e0b30852f9fa6d2026d7a7cfebcd9) Change the aether nvim part to the omacom org
- [8b4eae6](https://github.com/omacom/omarchy/commit/8b4eae66da2938ba9559f103b18dbf85cdf28a70) Merge pull request #13771 from omacom/fix-aether-nvim-path
- [146fe5d](https://github.com/omacom/omarchy/commit/146fe5d368966560affe3a7e79f64c9c3c366d14) Say only what is true in the __sourceDir comment
- [84e88b4](https://github.com/omacom/omarchy/commit/84e88b4a8e44c33692e3561d3a94f2b2306daa8b) Guard third-party manifests keeping __sourceDir
- [377b15b](https://github.com/omacom/omarchy/commit/377b15be4b4ad7e88a3bac47f49059e45a954644) Don't fire a pending idle action whose timeout was set to 0
- [3839d0b](https://github.com/omacom/omarchy/commit/3839d0b4e0054c292d93ce143f39d91dce88f1dd) Keep a pending idle action on its deadline when the timings change
- [3cebdc3](https://github.com/omacom/omarchy/commit/3cebdc3412e6bb53dbffc57c36edff29b9c0446f) End a running idle cycle when both timeouts are set to 0
- [c05d901](https://github.com/omacom/omarchy/commit/c05d90196fc0dd5c21e2e797d80ffcc60d5e39fa) Switch between several Claude and Codex subscriptions, and build apps the Omarchy way (#13770)
- [f45461a](https://github.com/omacom/omarchy/commit/f45461a38f2b0a12ba39837eb41b08c012051780) Bring Grok up to par with Claude and Codex in the agents panel (#13992)
- [60c7386](https://github.com/omacom/omarchy/commit/60c73865e4732eb8717fae8f960d2c786e8f387d) Rewrite polkit-1 in place with sed -i so an interrupted migration cannot truncate it
- [d95c68f](https://github.com/omacom/omarchy/commit/d95c68f9fbd1d05bad37dfaba5cd62bfdf72833d) Match only active include lines when deciding polkit-1 is already fixed
- [821ae58](https://github.com/omacom/omarchy/commit/821ae589059ffdadc970315f866c94b55d268af7) Reorder the agents in the panel, count Grok's tokens, and install Grok through mise (#14004)
- [75250d3](https://github.com/omacom/omarchy/commit/75250d37acdf19121efe2af85b3732b8cf248980) Fix Codex limits, Claude counting, and agent usage reliability from community PRs (#14049)
- [0537ae1](https://github.com/omacom/omarchy/commit/0537ae121b7a777db1c705649216580a2fb41ea8) Merge pull request #11925 from joewinke/fix/plugin-thirdparty-sourcedir
- [a85e29a](https://github.com/omacom/omarchy/commit/a85e29abb556816f4644cf975e98da694b486aa8) Merge pull request #13296 from omacom/openclaw-self-updating
- [357d84f](https://github.com/omacom/omarchy/commit/357d84f17a8c6d133ee201a44ea6563204930a8e) Follow EasyEffects' links to Bluetooth sinks too
- [63c31bc](https://github.com/omacom/omarchy/commit/63c31bc68e9a1f1a2fdee82024e092568510a94b) Give the audio output sink test the standard header
- [2ba1015](https://github.com/omacom/omarchy/commit/2ba1015ef26486b940c68943e72295329856e0ce) Keep image picker work bounded for large theme collections
- [a8e09b9](https://github.com/omacom/omarchy/commit/a8e09b9ce2938bdab35e4bd7e827adcd0765c1c2) Keep refreshed image picker selection inside the active filter
- [520e4bc](https://github.com/omacom/omarchy/commit/520e4bca5bd0bc7388357b8bcfe50d14f70ee388) Retain lazy thumbnail jobs across concurrent refreshes
- [e0b0f34](https://github.com/omacom/omarchy/commit/e0b0f349f8717fdbbc1a19aede53e2331b1381ca) Escape the output name in the Display panel's hl.monitor eval
- [393a43d](https://github.com/omacom/omarchy/commit/393a43d469d2256f517cdce3b4f74115daed929a) Pin root= before the packages that can drop it (#6951)
- [dccd88b](https://github.com/omacom/omarchy/commit/dccd88b6c97f3b7b8ae6168bd110a872237bf673) Merge pull request #14117 from keylimesoda/fix/image-picker-large-collections
- [e5663c7](https://github.com/omacom/omarchy/commit/e5663c7e3a3bed93db557d7ab218d3aa46f27014) Keep image picker previews sharp on HiDPI displays
- [8e02fc8](https://github.com/omacom/omarchy/commit/8e02fc84f5bdc511ed102e2a14f8935bba4f92bd) Merge pull request #14156 from bjarneo/fix/image-picker-hidpi
- [1832855](https://github.com/omacom/omarchy/commit/18328559b9e2f283b4272f034689e3166ddf62a6) Keep the Wi-Fi icon steady on OWE transition-mode networks (#14133)
- [75b327b](https://github.com/omacom/omarchy/commit/75b327bc28dcb8bf4fe1df2aa1495384168b9242) Apply the system keyboard layout to the SDDM greeter (#6896)
- [5c4da02](https://github.com/omacom/omarchy/commit/5c4da021469517449770579793b37ce26d0a0d48) Merge pull request #7783 from omacom/fix/issue-6952
- [1f100bd](https://github.com/omacom/omarchy/commit/1f100bdf3fc43fcc7c2576348ac3b099f1763b64) Stop advertising forced user-setup reruns (#14194)
- [d21e581](https://github.com/omacom/omarchy/commit/d21e5810b19ab17055c5a7ce74df38fe446f85ad) Reset elapsed agent usage and show stale ages on hover
- [6809987](https://github.com/omacom/omarchy/commit/68099878922c0168315552f982b55979f333166a) Align panel underlines with native bar icons
- [7f91a8d](https://github.com/omacom/omarchy/commit/7f91a8d49edbcc0a50f2e49eb2819aa0be6a8ce9) Show recovery guidance when paused usage has no cache
- [4a568a1](https://github.com/omacom/omarchy/commit/4a568a138840943a69f277951f4b10cf007a0217) Merge pull request #14225 from omacom/fix/agents-usage-display
- [cb865c2](https://github.com/omacom/omarchy/commit/cb865c2fa4779b2176a18bd2385e92c390ef11b2) Merge pull request #9873 from Wheel-Smith/fix/polkit-faillock-system-auth
- [58aa857](https://github.com/omacom/omarchy/commit/58aa85721dd50b0fb5d8273ceb3a0fd1e70250ca) Merge pull request #13076 from chemineer1/codex/shutdown-lid-inhibit
- [ea5e438](https://github.com/omacom/omarchy/commit/ea5e438f4f989ad07f5ebed54f7d6547e876762c) Merge pull request #13396 from stefanoverna/easyeffects-sink-resolver
- [7901d7d](https://github.com/omacom/omarchy/commit/7901d7d0b6f80530e10b4be560f9eae1bcff1524) Merge pull request #12538 from paulogeyer/fix/10860-idle-timeout-zero
- [35a0d59](https://github.com/omacom/omarchy/commit/35a0d59053f57b097c7398dabab5cb3208766862) Merge pull request #12323 from atoslins/fix-windows-vm-setgid
- [00cee6d](https://github.com/omacom/omarchy/commit/00cee6d319bffd883814ab9d2d2a02cf8978ca58) Merge pull request #7806 from berndb/lock-ignore-autorepeat
- [dda5b40](https://github.com/omacom/omarchy/commit/dda5b40820d61eefee28d9acb37171d54896a45a) Merge pull request #12569 from selfcrypto/install-gpu-drivers-before-steam
- [2b2d462](https://github.com/omacom/omarchy/commit/2b2d462652f2789668a8252724be16f4f6c6ae84) Merge pull request #13725 from houz42/fix/monitor-panel-display-toggle
- [454b67d](https://github.com/omacom/omarchy/commit/454b67d95fd63c269c5315836a098038a0c61716) Fix the bar startup stall and the shell restart race (#11015)
