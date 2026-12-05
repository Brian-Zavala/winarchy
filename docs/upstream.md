# Upstream

What changed in Omarchy since Winarchy last reviewed it, newest first. Written by the daily upstream workflow (lib/upstream.ps1); porting a change is a reviewed step (agents/skills/upstream-sync.md).

## 2026-12-05

2153 new commit(s) on omacom/omarchy@quattro, [454b67d...e4c0a95](https://github.com/omacom/omarchy/compare/454b67d95fd63c269c5315836a098038a0c61716...quattro).

Only the first 250 commits and 300 files fit in one comparison: follow the link for the rest.

**New Omarchy release: v4.5.0** (Winarchy tracked v4.0.4). Themes and backgrounds follow it; check its notes: https://github.com/omacom/omarchy/releases/tag/v4.5.0

| Area | Upstream files | Winarchy files to review |
|---|---|---|
| Other | `.github/CODEOWNERS`<br>`.github/ci-qemu/Dockerfile`<br>`.github/dependabot.yml`<br>`.github/pull_request_template.md`<br>`.github/workflows/actions.lock`<br>`.github/workflows/ci-qemu-image.yml`<br>and 80 more | - |
| Conventions | `AGENTS.md` | `AGENTS.md`<br>`docs/` |
| Manual | `README.md` | `README.md` |
| CLI | `bin/omarchy` | `bin/winarchy.ps1`<br>`lib/cli.ps1` |
| Coding agents | `bin/omarchy-agent`<br>`bin/omarchy-agent-crash`<br>`bin/omarchy-agent-instructions`<br>`bin/omarchy-agent-integrate-herdr`<br>`bin/omarchy-agent-launcher`<br>`bin/omarchy-agent-logo`<br>and 10 more | `lib/agents.ps1` |
| Agent accounts | `bin/omarchy-agent-account-add`<br>`bin/omarchy-agent-account-copy`<br>`bin/omarchy-agent-account-dispatch`<br>`bin/omarchy-agent-account-exec`<br>`bin/omarchy-agent-account-home`<br>`bin/omarchy-agent-account-list`<br>and 7 more | `lib/accounts.ps1` |
| Agent usage | `bin/omarchy-agent-usage-agy`<br>`bin/omarchy-agent-usage-claude`<br>`bin/omarchy-agent-usage-codex`<br>`bin/omarchy-agent-usage-copilot`<br>`bin/omarchy-agent-usage-cursor`<br>`bin/omarchy-agent-usage-deepseek`<br>and 18 more | `lib/agents/` |
| Other commands | `bin/omarchy-apply-bluetooth-privacy`<br>`bin/omarchy-apply-fingerprint-pam`<br>`bin/omarchy-apply-gpu-memory`<br>`bin/omarchy-apply-hardware`<br>`bin/omarchy-apply-high-memory`<br>`bin/omarchy-apply-lock`<br>and 145 more | `lib/` |
| Launchers | `bin/omarchy-cmd-browser-handoff`<br>`bin/omarchy-cmd-browser-prewarm-stop`<br>`bin/omarchy-cmd-complete`<br>`bin/omarchy-cmd-default-browser`<br>`bin/omarchy-cmd-editor-mimetypes`<br>`bin/omarchy-cmd-run`<br>and 1 more | `ahk/launchers.ahk`<br>`ahk/menu.ahk` |

Commits:

- [db2a412](https://github.com/omacom/omarchy/commit/db2a412824a3aa25a2ca38945fa349c5a153e197) Speed up first-boot LUKS re-key (#20908)
- [9525d81](https://github.com/omacom/omarchy/commit/9525d8199fbfe85b47d991f33bf698ebb2879bce) Use agy CLI for Antigravity usage limits to include weekly quotas (#20916)
- [687475e](https://github.com/omacom/omarchy/commit/687475eb02732307a8aa144961370e157a8ede1d) End launch feedback when a bar panel opens (#20923)
- [934f7a7](https://github.com/omacom/omarchy/commit/934f7a723ace5b3e1b6f86b44b2471acfc8563db) Keep the browser running hidden on 8 GB machines too (#20928)
- [1304d78](https://github.com/omacom/omarchy/commit/1304d78fea324611ebf2063f0e7e202272a22ac0) Give Update > Process > Browser the generic globe icon (#20929)
- [6350cad](https://github.com/omacom/omarchy/commit/6350cadd1d6361e8b93dea0ec4c1cf432dfc5d9f) Speed up hardware setup and hybrid NVIDIA UKI builds (#20931)
- [a036a69](https://github.com/omacom/omarchy/commit/a036a69ebf5e35d932da4d2b0a8ed0404a2ba402) Disable Hyprland allow_tearing by default (#20932)
- [d07721d](https://github.com/omacom/omarchy/commit/d07721d437273e5298d2f2ee64045466457c6398) Switch between the China and global editions under Setup > Region > Edition (#20924)
- [49cf7b5](https://github.com/omacom/omarchy/commit/49cf7b55c634af83b378350a95a983bf3faffea8) Update translations (#20935)
- [aa27c3f](https://github.com/omacom/omarchy/commit/aa27c3fcd8d55c5bd9c896c3420106aff1c4a72e) Enable nvidia-powerd Dynamic Boost on supported NVIDIA laptops (#20937)
- [f72858e](https://github.com/omacom/omarchy/commit/f72858ea31f952104db565c87a60aa233339377a) Tag game windows and keep the touchpad live while typing in them (#20938)
- [a1b596f](https://github.com/omacom/omarchy/commit/a1b596f64faf1134e6bacacb5eca581452595538) Download ARM packages from Omarchy's China mirrors on installs in China (#20936)
- [6c4608f](https://github.com/omacom/omarchy/commit/6c4608f24276c01f1d81a9d0b18e51d2524c67c3) Update translations (#20940)
- [1b05ef5](https://github.com/omacom/omarchy/commit/1b05ef5604119e57628eecef571e9ad6474fc552) Show passwordless login and sudo indicators only while active (#20941)
- [9432d38](https://github.com/omacom/omarchy/commit/9432d3867e4dd69ed668c868f75da125a6104c29) Continue where you left off in Chrome by default (#20942)
- [1a339e5](https://github.com/omacom/omarchy/commit/1a339e5f7025b73c8acc67a710e41cec77a2fb32) Invite trying a different theme at first run (#20943)
- [65b6d01](https://github.com/omacom/omarchy/commit/65b6d01b49c86e4df40e6c8e39fc614fb8e51e01) Update translations (#20946)
- [ab8f6d2](https://github.com/omacom/omarchy/commit/ab8f6d230b967b5e34f2a6247e09f3e9026cb9a3) Offer the Chrome switch at the login after the update (#20385)
- [8734e6c](https://github.com/omacom/omarchy/commit/8734e6c67c855bd9d9b712bb7acb6f88c91151eb) Keep setup's finished maze on screen until the desktop after owner setup (#20939)
- [81a9b77](https://github.com/omacom/omarchy/commit/81a9b77632068a0ad40e839ef34aa5e95abb58b0) Start China installs on Maple Mono NF CN, and let the font picker offer it (#20944)
- [9c0ccf5](https://github.com/omacom/omarchy/commit/9c0ccf548d44b536dbaf86918b490c40e8a25a0c) Update translations (#20954)
- [956df5a](https://github.com/omacom/omarchy/commit/956df5a31eaae83dc323e86ebb2603656b79cea0) Scale boot splash on simpledrm HiDPI displays (#20925)
- [5ecadc6](https://github.com/omacom/omarchy/commit/5ecadc62fedf1914985a1a10904962cebfa0fc1d) Start an install on its language's font, beginning with Simplified Chinese (#20956)
- [80924a7](https://github.com/omacom/omarchy/commit/80924a7af1829cd7cd9aa7fd5dcf06d26e3b0c4e) Update translations (#20960)
- [8265a54](https://github.com/omacom/omarchy/commit/8265a54909d46fde3b4cf59ca9bdad25a66c44bc) Don't stall splash stop for 3s when seatd lingers after simpledrm unbind (#20959)
- [c976422](https://github.com/omacom/omarchy/commit/c97642227b095d17b4f2240283aac65ca9b3154b) Always show prompt launcher icon on default agent rows (#20967)
- [b0c05c7](https://github.com/omacom/omarchy/commit/b0c05c72700c59de60a401456f216286c53a8f71) Start Chromium-family browsers on the New Tab page by default (#20971)
- [3556346](https://github.com/omacom/omarchy/commit/355634609c7e443da91ea9d7ebb09b8a034e18c8) Show only the reason on the fingerprint setup polkit prompt (#20972)
- [74a3a25](https://github.com/omacom/omarchy/commit/74a3a256da6d45f63c084b4d858002433ee664d1) Drop cpuidle.governor=teo from boot defaults (#20973)
- [4fc6c73](https://github.com/omacom/omarchy/commit/4fc6c73b7056b6662b0b1ed2d803d9d9d7bc29af) Remove agent launchers the 4.6 upgrade left for agents that are not installed (#20432)
- [5b024bd](https://github.com/omacom/omarchy/commit/5b024bd9a1ccf20cfaa444e2c357f014ac14732e) Move the dock off a bottom bar, and hide it on desktops that tile by default (#20981)
- [a312732](https://github.com/omacom/omarchy/commit/a312732dfa9cdc500e6767b65610f34dd982681b) Restart the browser after installing 1Password so the extension loads (#20979)
- [c587bba](https://github.com/omacom/omarchy/commit/c587bba2a8558fdee2078aaa7a5c6aeadcb6e794) Gather running checks under omarchy-runs-* (#20985)
- [2b2ef0a](https://github.com/omacom/omarchy/commit/2b2ef0a78053ad77676be4f4366819f767705da5) Install the Claude extension on Claude sign-in, without a password (#20984)
- [885482a](https://github.com/omacom/omarchy/commit/885482ad0c17a54e8fdc4f4fe7998a21a911f14a) Enable Panel Self Refresh on the Microsoft Surface Pro 11 OLED (#20477)
- [b57422b](https://github.com/omacom/omarchy/commit/b57422b36d47ac4d4accde8470c0f9a72b4b4dd5) Stop World Clock from crashing the shell and hiding avatars (#21000)
- [8f3b589](https://github.com/omacom/omarchy/commit/8f3b589668e00cb9dda6bfa220e183afc269cd3c) Finish omarchy update when an AUR package fails to update (#18279)
- [0d649d8](https://github.com/omacom/omarchy/commit/0d649d8d8c9ee410ea5685709788e0e559a42867) Update translations (#21009)
- [b654591](https://github.com/omacom/omarchy/commit/b65459116f09926b916c4680e94eca8e0b7c3d70) Stop calling disk encryption optional at setup (#21029)
- [2d3d773](https://github.com/omacom/omarchy/commit/2d3d77368aa1a825e44596ee14f83e841a2f372f) Update translations (#21031)
- [f03edf8](https://github.com/omacom/omarchy/commit/f03edf861f9b453ea259fc1db3a2e26a07893fb8) Take the Apple Silicon packages from Omarchy instead of Asahi ALARM (#19261)
- [60088d9](https://github.com/omacom/omarchy/commit/60088d94c0c19de79e048dba28e5cb51e380eb0c) Retry T3 Code downloads that GitHub answers with 618 (#21032)
- [2b52f59](https://github.com/omacom/omarchy/commit/2b52f59f4a45443d263b21bcae5e61d9af87f26d) Update translations (#21035)
- [2190eb0](https://github.com/omacom/omarchy/commit/2190eb0a9aa55027b2a0984b833db1c725ca5594) Point the Mac manual at omarchy.org instead of the newest installer release (#21033)
- [186d84d](https://github.com/omacom/omarchy/commit/186d84d2589e75cdd3c47a4260372b70a3ec3e31) Update translations (#21040)
- [1b2249d](https://github.com/omacom/omarchy/commit/1b2249dc6ea5d159fe189eb559fc7968c499676f) Keep installed AUR Grok Build during the CLI migration (#21036)
- [d14629f](https://github.com/omacom/omarchy/commit/d14629f90eaa2286c0604b5c2ab3eeb900f4c79f) Let Greptile read the installer and package repos (#21048)
- [dfc140f](https://github.com/omacom/omarchy/commit/dfc140fddf9347b2216a2645449a6fc2678dc58d) Skip a retired platform keyring and drop the Apple Silicon GitHub note (#21038)
- [e785eec](https://github.com/omacom/omarchy/commit/e785eec3ad92d17531f2e7fd18f7d19907b50f6d) Update translations (#21049)
- [a895a06](https://github.com/omacom/omarchy/commit/a895a06f2eed1b61f4dd4db24a394d95572b7c2f) Light the agents icon only when a plan's own window is nearly out (#20987)
- [5a0f266](https://github.com/omacom/omarchy/commit/5a0f266d381ad385c7ad0a7831a4652e27d15c57) Keep resumed Game Vibes Studio sessions in their original cwd (#21067)
- [6501897](https://github.com/omacom/omarchy/commit/650189769615110c821b80afc7dc9e2169a32793) Keep the muted MV7+ bar icon in the normal foreground color (#21069)
- [3b24d14](https://github.com/omacom/omarchy/commit/3b24d142ace7f5cc7810ef701d54cb018ebb72df) Draw the agents panel's delete button as a ringed X (#21078)
- [08e3e3d](https://github.com/omacom/omarchy/commit/08e3e3d9f90db24b2e1b40126529f9a32de5c6d1) Show an unframed terminal icon in Foot's titlebar and normalize titlebar logo sizes (#21079)
- [8d1feb9](https://github.com/omacom/omarchy/commit/8d1feb9b57303c0de171f20b5880fe45fe627fd1) Show an unframed pulse icon in Activity Monitor's titlebar (#21081)
- [0ccf30f](https://github.com/omacom/omarchy/commit/0ccf30f1f0ae5fc5f567fd554aff1f6dd7728104) Add Papercraft and Arcade icons for local models and desktop AI apps (#21092)
- [c777b9b](https://github.com/omacom/omarchy/commit/c777b9b3f5a07d6902e8923bad78663b2f6a0bc1) Add Papercraft and Arcade icons for remaining default and optional apps (#21094)
- [03ac65c](https://github.com/omacom/omarchy/commit/03ac65cb86b5b8f21db4b990086e3b2e195da81c) Restore root in the Urdu password hint (#21097)
- [e100add](https://github.com/omacom/omarchy/commit/e100addcaca2eea7dd261c38015d9408ef4c315e) Say unattended installs are always encrypted (#21096)
- [3906f5e](https://github.com/omacom/omarchy/commit/3906f5e58bb3bb81e0100c5c2cdcf41f56aaeb2a) Update translations (#21102)
- [e5a6cdd](https://github.com/omacom/omarchy/commit/e5a6cdd5419dc5f6dedd09fe45b04bcdd12adc97) Enable alternate-screen rendering by default for Antigravity CLI (#21095)
- [f417a1a](https://github.com/omacom/omarchy/commit/f417a1a718727576052b51fc1b40e5563b1f4ed0) Say machines set up for others are encrypted (#21104)
- [f8c8891](https://github.com/omacom/omarchy/commit/f8c8891099b6b45737beba0f188264154aa8501a) Update translations (#21110)
- [c0f16f3](https://github.com/omacom/omarchy/commit/c0f16f36ec1d2d4acaace26d1d6f330c95bfe7bc) Give titlebar buttons no face of their own (#21091)
- [5d79012](https://github.com/omacom/omarchy/commit/5d790126afb334e81a0f2e14e6c2f0e9c905af2b) Mist a clear bar for speckle behind its widgets, and hold it through switches (#21089)
- [bf59c51](https://github.com/omacom/omarchy/commit/bf59c512321944c91397f0c4a7427dd596f2fa30) Replace the dock's mist with an optional blurred backdrop (#21098)
- [53a5d3d](https://github.com/omacom/omarchy/commit/53a5d3dd56d48dc98ae95c1e000c9c415092bcdf) Keep active icon set intact on Herdr install and notification toasts (#21101)
- [acfaaa5](https://github.com/omacom/omarchy/commit/acfaaa54373079f72b102d56c7093c278492c544) Update translations (#21124)
- [323d85e](https://github.com/omacom/omarchy/commit/323d85e63bc27f76c358ca1e56080b26522f9ab3) Persist in-progress state in omarchy-make-game skill and template (#21082)
- [2200cf5](https://github.com/omacom/omarchy/commit/2200cf5e71ef3b60d447081544101b33285ae6dd) Improve Game Vibes Studio for larger game libraries and live agent visibility (#21083)
- [96cd52e](https://github.com/omacom/omarchy/commit/96cd52e36da30cf6fb8d472a83d25ec08b5788cc) Check host ram_gib against free RAM for discrete-GPU local model offers (#21126)
- [08e42f4](https://github.com/omacom/omarchy/commit/08e42f4f2f63870da454d4c035f6bd3471cebcf7) Focus the window a notification's sender raises after a click (#21125)
- [d51f261](https://github.com/omacom/omarchy/commit/d51f2611a4fe7665971292023cf7fd554845a717) Match OpenRazer to the kernel by its dependency (#21132)
- [2e78168](https://github.com/omacom/omarchy/commit/2e7816829b015f6fdde1d4a683b14552a560673d) Flag migrations that can wait forever in review (#21133)
- [045d640](https://github.com/omacom/omarchy/commit/045d640c3c96b7cf6815d5a7aa1ab3bb5a0bf2d1) Close recovery gaps in the switch to systemd-boot (#21140)
- [0b5e56f](https://github.com/omacom/omarchy/commit/0b5e56f717003dac0192cce18a0d461ebb509f5d) Build an empty ICU data library into the splash initramfs (#21144)
- [88b4d14](https://github.com/omacom/omarchy/commit/88b4d142cc32394e335ed277834a45f9b932bdac) Add Update > Secure Bootloader to move a Limine machine to systemd-boot (#21127)
- [b042b70](https://github.com/omacom/omarchy/commit/b042b70f3e1c1cc16d861952ebda54453876f00d) Update translations (#21153)
- [31e1a0c](https://github.com/omacom/omarchy/commit/31e1a0c32cf1e542606b4596efaf633f9b036060) Fix stale loader.conf default after kernel downgrade/update (#21087)
- [802b883](https://github.com/omacom/omarchy/commit/802b88300a653fc08044c2c5b181f08ea8014a94) Disable Hyprland VRR by default (#21178)
- [a325477](https://github.com/omacom/omarchy/commit/a325477751bcbe4ae4df68533449d1f4966e6ea9) Flag blocking Hyprland startup commands in review (#21184)
- [5059f28](https://github.com/omacom/omarchy/commit/5059f28dc57d97ade22446e45cc79fc019391141) Load apple-gmux and i915 early with force_igd on the MacBookPro16,1 (#20856)
- [63ec596](https://github.com/omacom/omarchy/commit/63ec59696e3ea1a643d84712dddc97b6a1c22767) Allow keyboard selection of delete button in Agents panel (#21191)
- [c3a09da](https://github.com/omacom/omarchy/commit/c3a09da5b5740e1f29ac2da5f07c3b29394b6f74) Offer the Epic Games Launcher under Steam (#21194)
- [9af57ed](https://github.com/omacom/omarchy/commit/9af57ed9796c39ba4a7aeba6315e486416ffefac) Update translations (#21196)
- [efdf07d](https://github.com/omacom/omarchy/commit/efdf07dae1abbf064735efc5ed3069507b3f54f1) Confirm systemd-boot trial when BootCurrent is stale (#21188)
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
