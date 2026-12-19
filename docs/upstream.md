# Upstream

What changed in Omarchy since Winarchy last reviewed it, newest first. Written by the daily upstream workflow (lib/upstream.ps1); porting a change is a reviewed step (agents/skills/upstream-sync.md).

## 2026-12-19

2760 new commit(s) on omacom/omarchy@quattro, [454b67d...9623d41](https://github.com/omacom/omarchy/compare/454b67d95fd63c269c5315836a098038a0c61716...quattro).

Only the first 250 commits and 300 files fit in one comparison: follow the link for the rest.

**New Omarchy release: v4.6.1** (Winarchy tracked v4.0.4). Themes and backgrounds follow it; check its notes: https://github.com/omacom/omarchy/releases/tag/v4.6.1

| Area | Upstream files | Winarchy files to review |
|---|---|---|
| Other | `.github/CODEOWNERS`<br>`.github/ci-qemu/Dockerfile`<br>`.github/dependabot.yml`<br>`.github/pull_request_template.md`<br>`.github/workflows/actions.lock`<br>`.github/workflows/ci-qemu-image.yml`<br>and 80 more | - |
| Conventions | `AGENTS.md` | `AGENTS.md`<br>`docs/` |
| Manual | `README.md` | `README.md` |
| CLI | `bin/omarchy` | `bin/winarchy.ps1`<br>`lib/cli.ps1` |
| Coding agents | `bin/omarchy-agent`<br>`bin/omarchy-agent-browser`<br>`bin/omarchy-agent-computer`<br>`bin/omarchy-agent-cpu-supported`<br>`bin/omarchy-agent-crash`<br>`bin/omarchy-agent-instructions`<br>and 13 more | `lib/agents.ps1` |
| Agent accounts | `bin/omarchy-agent-account-add`<br>`bin/omarchy-agent-account-copy`<br>`bin/omarchy-agent-account-dispatch`<br>`bin/omarchy-agent-account-exec`<br>`bin/omarchy-agent-account-home`<br>`bin/omarchy-agent-account-list`<br>and 7 more | `lib/accounts.ps1` |
| Agent usage | `bin/omarchy-agent-usage-agy`<br>`bin/omarchy-agent-usage-claude`<br>`bin/omarchy-agent-usage-codex`<br>`bin/omarchy-agent-usage-copilot`<br>`bin/omarchy-agent-usage-cursor`<br>`bin/omarchy-agent-usage-deepseek`<br>and 18 more | `lib/agents/` |
| Other commands | `bin/omarchy-apply-bluetooth-privacy`<br>`bin/omarchy-apply-fingerprint-pam`<br>`bin/omarchy-apply-gpu-memory`<br>`bin/omarchy-apply-hardware`<br>`bin/omarchy-apply-high-memory`<br>`bin/omarchy-apply-hp-omnibook-x14-kr1-sleep`<br>and 142 more | `lib/` |
| Launchers | `bin/omarchy-cmd-browser-handoff`<br>`bin/omarchy-cmd-browser-prewarm-stop`<br>`bin/omarchy-cmd-complete`<br>`bin/omarchy-cmd-default-browser`<br>`bin/omarchy-cmd-editor-mimetypes`<br>`bin/omarchy-cmd-run`<br>and 1 more | `ahk/launchers.ahk`<br>`ahk/menu.ahk` |

Commits:

- [753aae6](https://github.com/omacom/omarchy/commit/753aae68f8c21d69e7e3cdc2818ce3ed3f5e529a) Enroll Secure Boot keys on Audit-only firmware (#21745)
- [fc85e1b](https://github.com/omacom/omarchy/commit/fc85e1b3a640baea07b0afdd8d11ae8c4aec62e9) Update translations (#23376)
- [9a9e911](https://github.com/omacom/omarchy/commit/9a9e9115611dd793daf981fb741c5a111685acd0) Ask for fresh confirmation before irreversible destruction
- [9bb32c8](https://github.com/omacom/omarchy/commit/9bb32c87fe2c82c8a26203db9d90114c3d28765e) Pull in .NET 10 for Pinta when the update moves dotnet-runtime to 11 (#23375)
- [b0d8803](https://github.com/omacom/omarchy/commit/b0d88036de295150b5030ed6a185a115c1af6477) Keep the stand-in desktop processes' arguments for the whole test (#23377)
- [aa2b653](https://github.com/omacom/omarchy/commit/aa2b653588ad8841eebd558bbbcf59ad50dc27ce) Merge remote-tracking branch 'origin/quattro' into computer-amazing-confirm-destruction
- [3c7cb85](https://github.com/omacom/omarchy/commit/3c7cb85298c270093dc8aeea6563d4f2c99d72fd) Update translations (#23379)
- [34bf663](https://github.com/omacom/omarchy/commit/34bf663759cecef8191836773d151f987dc20c06) Skip redundant waits and script setup in browser presses
- [099f447](https://github.com/omacom/omarchy/commit/099f447d459900a3b3bb868decd48ac2123a99ea) Read Hyprland state without spawning hyprctl
- [addb60d](https://github.com/omacom/omarchy/commit/addb60dc61aa44c0fec37e321591b0c4bb255a34) Merge remote-tracking branch 'origin/quattro' into computer-amazing-confirm-destruction
- [b9fe5b4](https://github.com/omacom/omarchy/commit/b9fe5b41bdc8855621785706079a0eb6e335abd0) Save browser downloads to a named folder
- [bc23225](https://github.com/omacom/omarchy/commit/bc23225a6fd665197b4893472734cb6a82ee4b33) Run a sequence of actions in one desktop window
- [b2ecd87](https://github.com/omacom/omarchy/commit/b2ecd8720a927e9880fe53e39f8f26448364de26) Choose a desktop combo box option by name
- [8aca33a](https://github.com/omacom/omarchy/commit/8aca33a11ec785150f6fb524a64e784ba3821e98) Map clicks from zoomed window screenshots
- [1eb5eb2](https://github.com/omacom/omarchy/commit/1eb5eb28499a7349fc25ed65abdaa94054facef1) Find and reveal offscreen desktop controls
- [ada549e](https://github.com/omacom/omarchy/commit/ada549e88f0a312c1320c00a4551155c211ad3c5) Scroll to controls clipped inside a browser container
- [3d7d85d](https://github.com/omacom/omarchy/commit/3d7d85dbacd93bcbd335e446f24d4c70bce50c62) Preserve desktop mode and report partially completed sequences
- [92bc898](https://github.com/omacom/omarchy/commit/92bc89868270effa293cbfef5596fe0e03e9b5b3) Revalidate screenshot geometry and window coverage before a click
- [6770fbf](https://github.com/omacom/omarchy/commit/6770fbfec030107f32f3e70e09f351c15fa7cb26) Preflight desktop sequences and guard each window action
- [c7aea2b](https://github.com/omacom/omarchy/commit/c7aea2bc48c1adb59242b329829206b62f7683a8) Save downloads across filesystems and recheck the final click target
- [92741ae](https://github.com/omacom/omarchy/commit/92741ae20ee6e4777d3a18bb8b0acc86dd8ae424) Restore piped input and guard sequence press fallbacks
- [9207950](https://github.com/omacom/omarchy/commit/9207950300eda5e109ca5cbcc0bcc752fbd6e149) Reveal clipped controls whose centers lie inside the window
- [62103bb](https://github.com/omacom/omarchy/commit/62103bb4809b84167b8ab302bd56517169537895) Cover successful, ambiguous and unreported combo box choices
- [769f9c0](https://github.com/omacom/omarchy/commit/769f9c068258b263fe4577c3b6685854b71947e0) Move file naming out of the browser relay event loop
- [336ddb3](https://github.com/omacom/omarchy/commit/336ddb3534ece00e7234007163324cbcbc965a32) Keep sequence keys in their pinned window
- [de76e93](https://github.com/omacom/omarchy/commit/de76e9363f72d17d2524e663aea7322ec01416e3) Skip crash notifications for CMake runtime probes
- [df3ae58](https://github.com/omacom/omarchy/commit/df3ae583accabd8b0ab2072f7ee75afb4388bbd9) Tell MSI users to enable maximum security mode (#21723)
- [fdc6e28](https://github.com/omacom/omarchy/commit/fdc6e286eff7574f2ffff691369e31c41d5105ed) Inherit port-rule cm in last-rule-wins desc: order
- [410b1be](https://github.com/omacom/omarchy/commit/410b1be8f6c8629a1b5541f8f3d334b8a7c02997) Update translations (#23391)
- [8e36e81](https://github.com/omacom/omarchy/commit/8e36e816fd4209629379f03c0d7573a4ef1dc061) Share the first-update marker across accounts
- [92e60c2](https://github.com/omacom/omarchy/commit/92e60c2680222f391ee4629d181c130d0381dd2a) Report window gaps correctly when toggling them
- [bb654d5](https://github.com/omacom/omarchy/commit/bb654d5eb5889a5128ccaef1f5ae3fc782293130) Allow bare invocation when a command's first alternative is optional
- [a0ee7e9](https://github.com/omacom/omarchy/commit/a0ee7e9a783f74a7efaa75fe8c85fb8e7b0223d5) Reject a third argument in tdl, tdlm, hdl and hdlm
- [3138a5b](https://github.com/omacom/omarchy/commit/3138a5bb5715f5f2b7665ed1d3b48c16ac0cfc6c) Require exactly one channel argument in omarchy-channel-set
- [43339cd](https://github.com/omacom/omarchy/commit/43339cde3d79a696472c5df5a3d3aebc64e52b82) Show prefix help when --help follows a command prefix
- [01b9021](https://github.com/omacom/omarchy/commit/01b90212b50e59696a713f41d6ffa14ecd006923) Reject rsw when the source is not a directory
- [b36c54e](https://github.com/omacom/omarchy/commit/b36c54ede4fd2aaa67c91e644452f4920cf0bff4) Refuse Tailscale sends cleanly when the tailscale CLI is missing
- [2e1eb50](https://github.com/omacom/omarchy/commit/2e1eb50969546f7b3a8a2a1fd43455dc917b9e9a) Stop omarchy-refresh-limine when sudo fails or is cancelled
- [fd68481](https://github.com/omacom/omarchy/commit/fd6848166ffbdbdf6e90d9fff5838523cd088d85) Reject extra arguments to omarchy refresh pacman
- [cfd88bb](https://github.com/omacom/omarchy/commit/cfd88bb5217cb1b6e10383199e958d0ea66cfe9b) Handle help and reject invalid arguments in argumentless toggles and nightlight
- [2d733b4](https://github.com/omacom/omarchy/commit/2d733b48ffbbb5b123ab0dba763d7b79625568f4) Exit 1 from omarchy-menu-images when the image picker is cancelled
- [3c4bbcb](https://github.com/omacom/omarchy/commit/3c4bbcb90023403ff80cdd4ce79f498a0973f301) Translate Esc in git setup prompts to exit 130
- [f4a1549](https://github.com/omacom/omarchy/commit/f4a154927226b9283315300bb5a5dff1620c4d22) Reject extra arguments in omarchy-update-pkg-prune
- [4a442bb](https://github.com/omacom/omarchy/commit/4a442bb87b6d79381236de2a695b12e8748ca4e8) Stop a failed terminal or editor install from changing the default
- [eb7c9b0](https://github.com/omacom/omarchy/commit/eb7c9b0872c55ae3a4a1331f1db71b3de88fe528) Test both monitor rule orders in one Lua process
- [e688758](https://github.com/omacom/omarchy/commit/e68875891f31ca4939129e9def58b07e2430dede) Merge pull request #21142 from ThePrimeagen/fix/6323ca78-4af2-4abe-9045-a54c35bfaab8
- [ccfcac0](https://github.com/omacom/omarchy/commit/ccfcac0fcf752ad2e4c14bbd8d8bcff3bc5881b7) Update translations (#23400)
- [cc35ce8](https://github.com/omacom/omarchy/commit/cc35ce89e56e7676ba8f9f0ac267282c3602fc41) Leave NVMe disks on the kernel default I/O scheduler (#23398)
- [71f8737](https://github.com/omacom/omarchy/commit/71f8737a9c6fae9e7cf809201a5d71a7cace5cfa) Merge pull request #20849 from ThePrimeagen/fix/97aa4ec5-e7c4-4514-ba9c-fe7919f4f94b
- [9e445dc](https://github.com/omacom/omarchy/commit/9e445dc5ce8e3cc319d85c8298894c0b6e0d407b) Reuse the sudo fixture in the prune regression test
- [f6bbe1b](https://github.com/omacom/omarchy/commit/f6bbe1b8704043f9998b565468f397f042a2e45b) Keep Limine refresh cases in the boot-backend suite
- [a3f0af3](https://github.com/omacom/omarchy/commit/a3f0af38d654fcaffbf28be32a9bcd096dc2c481) Merge pull request #23378 from omacom/computer-amazing-confirm-destruction
- [523f21d](https://github.com/omacom/omarchy/commit/523f21dbe518fc3e2368f43e1b6a9862db9db53f) Merge pull request #23380 from omacom/computer-amazing-browser-speed
- [4b8441e](https://github.com/omacom/omarchy/commit/4b8441eaa62be13e4bbadcb1d572f7b06142603b) Merge pull request #23381 from omacom/computer-amazing-hypr-ipc
- [4a75acb](https://github.com/omacom/omarchy/commit/4a75acb54bc7dc734e74657bfebe018343c5e2de) Merge pull request #23382 from omacom/computer-amazing-desktop-choice
- [41f5783](https://github.com/omacom/omarchy/commit/41f57833ecad4ae48d97450ef030ccff62d7e45c) Merge pull request #23385 from omacom/computer-amazing-desktop-capture
- [2bb165d](https://github.com/omacom/omarchy/commit/2bb165d07cecc8df997238983ed13900014e346a) Merge quattro to preserve desktop row reveal and combo help
- [72f9d96](https://github.com/omacom/omarchy/commit/72f9d96beb36e1e2acc1b8c49e27c5ab0c983b80) Merge quattro to preserve fast presses and recheck named downloads
- [f3fbe0f](https://github.com/omacom/omarchy/commit/f3fbe0ffedd940253548d06384cb8ef001000b1f) Merge quattro to preserve screenshot mapping and guard sequence actions
- [efbc221](https://github.com/omacom/omarchy/commit/efbc2219234ab56f505e9cab16fc3f65febafbee) Merge pull request #23383 from omacom/computer-amazing-desktop-rows
- [58d480e](https://github.com/omacom/omarchy/commit/58d480eb77e86707e58415b51144bfde0207b408) Merge pull request #23384 from omacom/computer-amazing-browser-download
- [6a19474](https://github.com/omacom/omarchy/commit/6a19474df6ce35842f1ce0f1d7fc581f525aec98) Stream desktop changes with agent computer watch
- [750b86b](https://github.com/omacom/omarchy/commit/750b86b0d9683bd65174f84ed2409413efc785cf) Focus text fields before falling back to a click
- [759e716](https://github.com/omacom/omarchy/commit/759e716e71a3eb57f0ac5db12cd94b09f9776959) Keep the click fallback when accessibility focus does not stick
- [00c2982](https://github.com/omacom/omarchy/commit/00c298237c28bbe397bb220bf169e3b6dad46859) Confirm consequential controls before activating them
- [68c3416](https://github.com/omacom/omarchy/commit/68c34160badb1d4b7f61eee8a25ef23795253d17) Mark foreground computer targets and yield a moved pointer
- [85de644](https://github.com/omacom/omarchy/commit/85de64478023d8ef51bc163b779cab5b3055092f) Drive desktop controls through local Omarchy Voice
- [64ab090](https://github.com/omacom/omarchy/commit/64ab09095b3c328f1a99884ba6e021810108b362) Feed desktop watch events into a local Pi turn
- [977be1e](https://github.com/omacom/omarchy/commit/977be1eccf3fc68ecdd0db1ceb0402b0f88fce13) Render the foreground action caption as plain text
- [3cbbe1f](https://github.com/omacom/omarchy/commit/3cbbe1f24ba657549c833d1fd3a8333c8100f8c2) Keep desktop voice progress to the verified action
- [b3e35da](https://github.com/omacom/omarchy/commit/b3e35da57dc8cc4c95922468705bcb97aec2b03f) Report a sent desktop press separately from its outcome
- [d5d3e8c](https://github.com/omacom/omarchy/commit/d5d3e8ce914b05a09b70f72fd78d2318ebbb30c8) Merge pull request #23310 from crkva/fix/refuse-iwd-wifi-band-pinning
- [66a2a08](https://github.com/omacom/omarchy/commit/66a2a08c0902bdd3e0b1287287072ce5bc6bc6e9) Merge pull request #23397 from omacom/fix/issue-23396
- [942634a](https://github.com/omacom/omarchy/commit/942634a45c58cde99c24de962201ab85df9531fc) Merge pull request #23389 from omacom/fix/issue-23387
- [348b65c](https://github.com/omacom/omarchy/commit/348b65c3e77db7ac8b19d57e34a79d046fa8bbfa) Merge pull request #23366 from omacom/fix/issue-23364
- [229138e](https://github.com/omacom/omarchy/commit/229138e07dbe4efa072b3c341331b641e46f1101) Merge pull request #23361 from omacom/fix/issue-23356
- [747b377](https://github.com/omacom/omarchy/commit/747b3771bbbe7d8f2fff64062a3fc1362ffd970c) Merge pull request #23360 from omacom/fix/issue-23358
- [05f0bbd](https://github.com/omacom/omarchy/commit/05f0bbd05c01d21d9ee6f3f153651829d20bc8c9) Merge pull request #23346 from omacom/fix/issue-23344
- [299a6be](https://github.com/omacom/omarchy/commit/299a6beb3052e06c90a0eda43a7465abff9855c7) Merge pull request #23342 from omacom/fix/issue-23335
- [e86869c](https://github.com/omacom/omarchy/commit/e86869c21d2c19a780355c46353bf187cdbf670e) Merge pull request #23341 from omacom/fix/issue-23321
- [869d3c3](https://github.com/omacom/omarchy/commit/869d3c3a926a7ae9d70486c2943ba894f31c865d) Merge pull request #23313 from omacom/fix/issue-23312
- [cf0f33b](https://github.com/omacom/omarchy/commit/cf0f33b766010598d65f07c8022db56fe0ea6fb6) Merge pull request #23306 from omacom/fix/issue-23298
- [b6e7127](https://github.com/omacom/omarchy/commit/b6e7127649e6953b654b21357f502cb39e107fb2) Merge pull request #23297 from omacom/fix/issue-23296
- [e9889d4](https://github.com/omacom/omarchy/commit/e9889d4d55387c118d1fc7f66629649d5070c8fa) Merge pull request #23215 from omacom/fix/issue-23214
- [2a88aa6](https://github.com/omacom/omarchy/commit/2a88aa63b393d9561bda9a92566a5c3fd5a31090) Merge pull request #23213 from omacom/fix/issue-23208
- [6b9387d](https://github.com/omacom/omarchy/commit/6b9387d5afc33a3471265b28ac0222a3a0695848) Merge pull request #23129 from omacom/android-phone-scrcpy
- [b79779d](https://github.com/omacom/omarchy/commit/b79779de24b2952cc4dd477587216ae0a0c31a8f) Merge pull request #23138 from omacom/phone-agent
- [3b78e4c](https://github.com/omacom/omarchy/commit/3b78e4ce0d10684ea9e9e256ad77f4709e8819bd) Update translations (#23435)
- [3f085b4](https://github.com/omacom/omarchy/commit/3f085b49afda8f9c016938fdc3117a09f069f4ca) Merge pull request #19660 from scottjones/fix/wide-gamut-apple-only
- [39de843](https://github.com/omacom/omarchy/commit/39de843f6c3af01c31681e16232188355bc19dd6) Merge pull request #19439 from scottjones/fix/power-key-no-menu-while-locked
- [4a30c49](https://github.com/omacom/omarchy/commit/4a30c49d92c3fbd31baa91575831c8e1c4d8628b) Merge pull request #19336 from satchlj/lock-wake-on-any-input
- [bcb92bc](https://github.com/omacom/omarchy/commit/bcb92bcc55c9a4b7059a970e6ea27ac5e60a922e) Fix curated app installs over SSH (#23172)
- [33c5f94](https://github.com/omacom/omarchy/commit/33c5f9487dcf7f8e795eea907718084c6e98230b) feat(ollama): pick ollama-vulkan on Apple Silicon Macs
- [007f56c](https://github.com/omacom/omarchy/commit/007f56cdf42421c9b805c42f10b8b39e0827deb5) Keep tests off the live desktop and fix the ones failing on quattro (#23438)
- [a05da58](https://github.com/omacom/omarchy/commit/a05da58ac80855b66088d9e425c69c1e7f8d0c2f) Distinguish app confirmations from fresh desktop approval
- [0974f26](https://github.com/omacom/omarchy/commit/0974f2672720347ffc1b19323fd3eedff18c9c42) Merge pull request #20840 from ThePrimeagen/fix/a91daa4a-d263-498b-b91f-19fd19ec547f
- [1f5e8cc](https://github.com/omacom/omarchy/commit/1f5e8ccd8a1a1ffdf130da202bed68ba60cef474) Merge pull request #20837 from ThePrimeagen/fix/f3f42425-6ae7-4c5a-9187-1fa598c1e348
- [b7e0332](https://github.com/omacom/omarchy/commit/b7e0332a454853dc309783006871838108449292) Merge pull request #19488 from ThePrimeagen/fix/38bbdeef-ad09-4677-9b87-9fdf2877d00c
- [44cb3cc](https://github.com/omacom/omarchy/commit/44cb3cca45a36aa679935ca5b0e71c419c389943) Merge pull request #19454 from ThePrimeagen/fix/36d68882-47b4-4155-b563-adb5d2889bbb
- [fb14af6](https://github.com/omacom/omarchy/commit/fb14af6fa56674963986953b7093c45e90085698) Merge pull request #19453 from ThePrimeagen/fix/c3473dde-3e03-4b8f-a2fc-dcc9006859ab
- [d815d7b](https://github.com/omacom/omarchy/commit/d815d7bcb95b1631a2a7545b6619d6b6f4cccb0d) Merge pull request #17899 from ThePrimeagen/fix/install-cancel-defaults
- [47e52fd](https://github.com/omacom/omarchy/commit/47e52fdf5d1508245a01aec94baf93e8bb693b66) Merge pull request #22362 from omacom/fix/issue-22356
- [f01772f](https://github.com/omacom/omarchy/commit/f01772f8183a7b1f0610568878c093355ef0f9bb) Merge pull request #19482 from ThePrimeagen/fix/38d3d482-ca08-482a-88d1-d68c951995cc
- [471aa34](https://github.com/omacom/omarchy/commit/471aa3489b870ac19f5fbf2ceb2f4346b663f53b) Merge pull request #20949 from ThePrimeagen/fix/d019efde-18af-444c-98c8-f74478a2e85f
- [a2719a8](https://github.com/omacom/omarchy/commit/a2719a84badee622eba2c07c9dc253f05c522fa6) Merge pull request #20951 from ThePrimeagen/fix/2c4b927f-101b-469d-b1f9-ad4c3f3c064a
- [b34d0f9](https://github.com/omacom/omarchy/commit/b34d0f9a9e0a5ccabe824e8eeffcd17fb22314b8) Merge pull request #21141 from ThePrimeagen/fix/a94d4ae4-3172-4613-a4b2-59f9f3490dc6
- [308f729](https://github.com/omacom/omarchy/commit/308f729008116cf2ffa4fc2b822124152df0606a) Update translations (#23470)
- [5157a31](https://github.com/omacom/omarchy/commit/5157a3101e9863c7e40113e5ae2c6bc64111049f) Merge pull request #20838 from ThePrimeagen/fix/54fac12c-c1b3-46cb-802b-4efe9efe45c3
- [c9b5951](https://github.com/omacom/omarchy/commit/c9b595124ab496cd0211e2593ecc34ef4fcf7079) Resolve every sequence key before acting
- [df243ce](https://github.com/omacom/omarchy/commit/df243ce0e71d48cf6349921b0f5e2dc91afcab0c) Verify foreground drag motion and translate action captions
- [0a1bcd1](https://github.com/omacom/omarchy/commit/0a1bcd176b6861974e1a12d13396dc43a734174d) Scope desktop watch events to the mapped frame
- [4437068](https://github.com/omacom/omarchy/commit/4437068bc26d7f77ce8e48d885b2cc7851341842) Merge commit '0a1bcd176b' into HEAD
- [3b648d8](https://github.com/omacom/omarchy/commit/3b648d8b6c3575d5704e373a47e9f564fb2ea309) Warn when the Pi desktop watcher is killed
- [5edb784](https://github.com/omacom/omarchy/commit/5edb7848379905676c36f58f96da1b96ad687914) Bind keyboard and browser approval to the intended action
- [9dc3ea0](https://github.com/omacom/omarchy/commit/9dc3ea0c7616caaf27c5391df365dadc877457fb) Keep Voice app launches and approvals on the selected desktop
- [ace950f](https://github.com/omacom/omarchy/commit/ace950fcf135c9e14bab831cd09d87b4b49aa8c8) Merge commit '5edb784837' into HEAD
- [a705941](https://github.com/omacom/omarchy/commit/a705941fa09072b215de92f7a5b250c4cafcada7) Preflight sequence input for the target’s keyboard path
- [daf2294](https://github.com/omacom/omarchy/commit/daf2294389ddd43c9685ac4f14dd5f52068bafe7) Simplify foreground marking after review
- [8554701](https://github.com/omacom/omarchy/commit/85547015be7605635e5a0c3bccacc688b6c8b8f9) Use the saved control numbers for Voice presses
- [2427554](https://github.com/omacom/omarchy/commit/2427554bdf7047f1877f3548e569c6aa3a37a482) Preserve existing bar namespace matching
- [29239a5](https://github.com/omacom/omarchy/commit/29239a5bd91041f408aa17ce07e92cb4f918c2bb) Merge pull request #20839 from ThePrimeagen/fix/460c91ff-739d-40a4-8d48-19698ffe3ca9
- [a9923b1](https://github.com/omacom/omarchy/commit/a9923b101117656856cdf36159f54f5560bf8c74) Bind desktop approval to field values and planned keys
- [27afb43](https://github.com/omacom/omarchy/commit/27afb43ea10556cea39271680214b733006b94e4) Merge pull request #23416 from omacom/skydive-chromium-focus
- [f7d18ca](https://github.com/omacom/omarchy/commit/f7d18ca7cebad83f2e3b3d115d1fab4c9f3a5310) Merge pull request #23414 from omacom/skydive-computer-watch
- [b67e36d](https://github.com/omacom/omarchy/commit/b67e36d6a32916c265ea60723971219ae68ceac4) Merge pull request #23422 from omacom/skydive-pi-watch
- [2b5167c](https://github.com/omacom/omarchy/commit/2b5167c28479cd57a3baacc27937ec04d7139264) Integrate quattro with foreground pointer markers
- [ed90a85](https://github.com/omacom/omarchy/commit/ed90a852f4887194791e32ad18498d37a487c66a) Integrate quattro with consequential action confirmations
- [842fde3](https://github.com/omacom/omarchy/commit/842fde31637b99db8a9c571ff54a18205819f3c5) Keep sequence guards with Chromium focus-first fill
- [ef3b249](https://github.com/omacom/omarchy/commit/ef3b249e8082beb6747ed94c4c68198c41cb21a2) Preserve URL escapes in private web-app launches
- [997dadc](https://github.com/omacom/omarchy/commit/997dadc272d0cca739a5e1184dd2e25485b3c748) Remove redundant pointer marker defaults
- [7760cbd](https://github.com/omacom/omarchy/commit/7760cbde3ec6c5cf375fc1b182ccffeebc31c8b7) Respect desktop approval for editable combos and moved windows
- [f547af8](https://github.com/omacom/omarchy/commit/f547af8b2118ad089c1279c6dc3f0b692b639ea6) Keep Voice control numbers with desktop approval rechecks
- [676c76f](https://github.com/omacom/omarchy/commit/676c76f060fb2af5d37555e1ffc7708cbbdab39c) test(ollama): isolate PATH in Apple install test
- [0ce2787](https://github.com/omacom/omarchy/commit/0ce2787f2ba638e6f6a09ed2ebca1d4646b03508) Merge pull request #23386 from omacom/computer-amazing-desktop-sequence
- [fee3b04](https://github.com/omacom/omarchy/commit/fee3b042d06360b7c4634a8728e7c193ab5f1863) Keep private Voice history local and launch terminal apps
- [27b1e7a](https://github.com/omacom/omarchy/commit/27b1e7a868d434e3172af88768af1d4f6926b904) Keep consent checks in window sequences
- [b7574fa](https://github.com/omacom/omarchy/commit/b7574faa0e694a8c10894c5522990e0cbdf0107e) Bring pointer markers onto window sequences and consent
- [9154ed3](https://github.com/omacom/omarchy/commit/9154ed3758f2be6d0286b4d408e6d86a6411b0ab) Bring Voice onto consent and pointer markers
- [eb033d7](https://github.com/omacom/omarchy/commit/eb033d72d1b4652d9524256d0d35b37701c59363) Recheck the sequence window as input is sent
- [59e684f](https://github.com/omacom/omarchy/commit/59e684f292cbc98f4aa6e01acda1c1cadf34df8f) Keep the sequence guard after the pointer marker
- [449e424](https://github.com/omacom/omarchy/commit/449e424479e0e98018b64f28eb480c0b98e07917) Carry the pinned window recheck into Voice
- [03aa952](https://github.com/omacom/omarchy/commit/03aa95214f34474f83ca1409954e939fe4008960) Use the fixture JSON import for the sequence input
- [fde97c8](https://github.com/omacom/omarchy/commit/fde97c88a14f6ad5ba6006d866ed4a5368a31f82) Include the sequence regression fixture correction
- [1bf9fc1](https://github.com/omacom/omarchy/commit/1bf9fc19004eae2536a14e320339c30d5f61380f) Keep the Voice stack on the final pointer candidate
- [cfa2519](https://github.com/omacom/omarchy/commit/cfa25192c709f7e94c033352cecff43ee649238d) Recheck addressed sequence keys between batches
- [5d9f43f](https://github.com/omacom/omarchy/commit/5d9f43fde01f4ba083b16bf0a6c3c360d7f426c5) Carry guarded addressed input through Pointer
- [691282d](https://github.com/omacom/omarchy/commit/691282dc917019abedce21196ed9b9b980e145d7) Carry guarded addressed input through Voice
- [a052959](https://github.com/omacom/omarchy/commit/a0529596a7e0f2b857f4c80b99e5a3d08df158e1) Exercise readiness in the addressed dispatch fixture
- [9f30ef4](https://github.com/omacom/omarchy/commit/9f30ef486ee51b0bcbfaed22d30cc616549047af) Use the updated addressed dispatch fixture on Pointer
- [7033819](https://github.com/omacom/omarchy/commit/703381941d28e32345fe5582c769298ee90e3246) Use the updated addressed dispatch fixture on Voice
- [b0454bc](https://github.com/omacom/omarchy/commit/b0454bce4c1fd6b3008a57f47114317b05051f61) Keep routed screen history private and pin listed windows
- [4d75d99](https://github.com/omacom/omarchy/commit/4d75d999e8d33b508c701dae93f5f58d550aedf9) Keep approval visible and recheck keys before dispatch
- [04e9f17](https://github.com/omacom/omarchy/commit/04e9f17cd5fea64da43a68b23ba365f68919c109) Carry visible approval through Pointer
- [9be0179](https://github.com/omacom/omarchy/commit/9be0179a5eb435d36e4a3607607c356f12e0b428) Carry visible approval through Voice
- [980f172](https://github.com/omacom/omarchy/commit/980f172fa0dd2ab7aa559cf44d7acc91bb9c755a) Check the resident notification’s updated action
- [b24d73c](https://github.com/omacom/omarchy/commit/b24d73cec963c9bd5e50abfd9b5e2025d9455279) Use the resident notification regression on Pointer
- [d65ddca](https://github.com/omacom/omarchy/commit/d65ddca6882ae1eb613c1aaa904a34d51684f225) Use the resident notification regression on Voice
- [65613d8](https://github.com/omacom/omarchy/commit/65613d80b91e81c32d300d93c10d097f7ee23704) Give the keyboard approval fixtures a window identity
- [5b5393c](https://github.com/omacom/omarchy/commit/5b5393c71cf84e0b9c8f34844d22bea423e984bf) Keep Pointer on the verified approval fixture
- [71a9c6e](https://github.com/omacom/omarchy/commit/71a9c6ea09cbbf1b329985a4cf8375eb1dad0c84) Keep Voice on the verified approval fixture
- [53caae0](https://github.com/omacom/omarchy/commit/53caae0fe109683469db222ddfa947944374d2eb) Keep submission keys out of fallback drafts
- [0a5bc4f](https://github.com/omacom/omarchy/commit/0a5bc4f10a3437b84b7739766c876c3cf923c907) Keep tailscale connection rows the same height while switching (#23515)
- [54654cf](https://github.com/omacom/omarchy/commit/54654cfb34d220c4e0934fa0ac5e29ae229be1e9) Merge commit '96759327afb064b6e3516a2a02cc09c41e8cc6d9' into HEAD
- [9675932](https://github.com/omacom/omarchy/commit/96759327afb064b6e3516a2a02cc09c41e8cc6d9) Share dispatch and approval paths for computer actions
- [a66dec9](https://github.com/omacom/omarchy/commit/a66dec91fb88289bdc8e6b9b05a46e876ea82dfd) Merge commit '37a3a84c2491e24a596e04b8099b2d6cbfa56625' into HEAD
- [37a3a84](https://github.com/omacom/omarchy/commit/37a3a84c2491e24a596e04b8099b2d6cbfa56625) Check pointer ownership in one place
- [87e9c3f](https://github.com/omacom/omarchy/commit/87e9c3f33bfd3ebb45731e5b6ec1c8e273c21e99) Simplify Voice intent and preview handoff
- [f6403e2](https://github.com/omacom/omarchy/commit/f6403e21ac4abcb575871ccec8e81f29d7d6a2b4) Keep Pointer on the current Consent head
- [fe67031](https://github.com/omacom/omarchy/commit/fe670313d0900dce37a5b47d259adacb2c81b373) Bring Consent up to date with quattro
- [2f4d78b](https://github.com/omacom/omarchy/commit/2f4d78b3ff9d3971bac2bbbb4b8bf328cd82407d) Keep Voice on the current Pointer head
- [8af7366](https://github.com/omacom/omarchy/commit/8af7366fe6a56df9f6fd2418ea9196270fbbcc3b) Verify pointer moves and recheck screenshots after drawing the marker
- [cfc8ee0](https://github.com/omacom/omarchy/commit/cfc8ee0e23c8feebcc224994229b5ac1d99cec18) Check drag destinations and takeovers through release
- [039a74c](https://github.com/omacom/omarchy/commit/039a74c10aa59b8afff73950a540cc269be78957) Keep Pointer on the current Consent head
- [8b02f0b](https://github.com/omacom/omarchy/commit/8b02f0b70a80662993c6f94c23fe6d8d8d185bfe) Carry approvals through addressed input and downloads
- [97dc6b9](https://github.com/omacom/omarchy/commit/97dc6b95318cc2855e728cdbe27cb6f23e364255) List current Voice windows and refuse unsupported private launches
- [b865796](https://github.com/omacom/omarchy/commit/b8657966b64c83aef75297f12e11cb17e56c075a) Cover drag refusal before input at a monitor gap
- [a6088ef](https://github.com/omacom/omarchy/commit/a6088ef3b9dfdd82ec756a7d0e0eea97b709517f) Keep Voice on the current Pointer head
- [14ed132](https://github.com/omacom/omarchy/commit/14ed132c9ceda70e2f02eed7e86ccf69cd3a471a) Use the reviewed Consent fixture
- [c891b16](https://github.com/omacom/omarchy/commit/c891b16baaa1f11aef7e3c09ec53e728fe998daf) Use the reviewed Pointer stack fixture
- [99a8b70](https://github.com/omacom/omarchy/commit/99a8b700eba2d434a8a831357c1bd03dd1a99974) Check the exact prompt arguments for shortcut approval
- [0e5805d](https://github.com/omacom/omarchy/commit/0e5805d13af51a97930f20215a686037efbab586) Recheck accessibility click targets inside the pointer driver
- [0759533](https://github.com/omacom/omarchy/commit/075953332745f63e7a7052048d0fe495ac4198fe) Keep Voice on the guarded Pointer head
- [68aa502](https://github.com/omacom/omarchy/commit/68aa502c33b59aaa72d4a459db1ba856be0a17c3) Route Space aliases and foreground typing through consent checks
- [a679327](https://github.com/omacom/omarchy/commit/a6793274e953f5ba7b859c93ceb3c05f35f26123) Keep Pointer on the final Consent checks
- [f7ea1dd](https://github.com/omacom/omarchy/commit/f7ea1dd87e181db7fb47c08328dcd8fb4ecd43ab) Keep Voice on the final Pointer stack
- [af7920f](https://github.com/omacom/omarchy/commit/af7920f1fac867d6d9b2567dae0bd0f558c57c8b) Cancel dismissed approvals and pin select names
- [895824f](https://github.com/omacom/omarchy/commit/895824fbc60457a50a82b168d351492b93abf684) Carry the latest Consent fixes into Pointer
- [51e13cf](https://github.com/omacom/omarchy/commit/51e13cf54d880b69b9baf0221d8cc8e2e754b11b) Carry the latest Pointer stack into Voice
- [d0e6477](https://github.com/omacom/omarchy/commit/d0e64775043018f4aae9c4c71c7b2099914b1a90) Wait for nested-desktop fixture processes before reading procfs
- [a9e0041](https://github.com/omacom/omarchy/commit/a9e0041398253ca59af8c4a1f35e71cbfa70678b) Use the synchronized Consent fixture
- [b0cde36](https://github.com/omacom/omarchy/commit/b0cde36ec72bb0baee47430ec35dc358a8631dc5) Use the synchronized Pointer stack fixture
- [ee62bb3](https://github.com/omacom/omarchy/commit/ee62bb3b0850f55d4124b0d151b6a23f9730be2c) Set the Wi-Fi regulatory country from the time zone
- [662479a](https://github.com/omacom/omarchy/commit/662479ad086c3e45188af38fc76ae71085e58de6) Resolve geographic time zone aliases for Wi-Fi
- [077a2e0](https://github.com/omacom/omarchy/commit/077a2e02fc370470939d926c5f59352f40470039) Apply the Wi-Fi country migration without prompting
- [73a9cb0](https://github.com/omacom/omarchy/commit/73a9cb057aa79d23830d2659e0f8ff658305cc4e) Enable Wi-Fi autoconnect after successful manual joins
- [4f55c74](https://github.com/omacom/omarchy/commit/4f55c7445b15798edd046d64f70c13f380c0e0cb) Merge pull request #23530 from omacom/wifi-autoconnect-after-manual-connect
- [ff0cf2e](https://github.com/omacom/omarchy/commit/ff0cf2e563a24afd6aebf97d853c70a3a84248e4) Merge pull request #23419 from omacom/skydive-consequential-actions
- [58ada7b](https://github.com/omacom/omarchy/commit/58ada7b2eaed68e941823a6ea17990638f5b63ce) Merge pull request #23420 from omacom/skydive-visible-pointer
- [0f2187b](https://github.com/omacom/omarchy/commit/0f2187b410931cc78bf7e0e65d7f5f45482e17a5) Merge pull request #23421 from omacom/skydive-voice-computer
- [f012f14](https://github.com/omacom/omarchy/commit/f012f1487327aeb0ff997462974a71365a957572) Update translations (#23535)
- [69228f7](https://github.com/omacom/omarchy/commit/69228f7872910300376b465f50a3a42792565caa) Simplify time zone Wi-Fi country lookup and persistence
- [0da725a](https://github.com/omacom/omarchy/commit/0da725ab93a216e7b1368ee4fe5bed7921149395) Split Wi-Fi country application from the time zone setter
- [e7cb9e4](https://github.com/omacom/omarchy/commit/e7cb9e4fa5d452aab171a99622df2b9907254010) Sign added Gemini accounts in privately and keep to agy's keyring entry
- [078dd81](https://github.com/omacom/omarchy/commit/078dd81b2c3c904000cb7d5fb90ea95484ba1bcf) Merge pull request #22967 from NocturnusCoder/agy-accounts
- [e1c914a](https://github.com/omacom/omarchy/commit/e1c914a2ccac5b430f568d99ec7966cf214a7e63) Update translations (#23542)
- [9d91001](https://github.com/omacom/omarchy/commit/9d9100164401858a711720fbbe4cd352339d125b) Revert "Merge pull request #22967 from NocturnusCoder/agy-accounts"
- [168a383](https://github.com/omacom/omarchy/commit/168a3832124a179d193950a993c4cb9f6b8c54ff) Re-authenticate Tailscale from the panel via LocalAPI (#23543)
- [4ebaa81](https://github.com/omacom/omarchy/commit/4ebaa81f63dc2344c41aa23b5ca8faaa63dc19b3) Support several Gemini accounts by seating agy's one sign-in
- [3cb8b61](https://github.com/omacom/omarchy/commit/3cb8b6154069e5bb56817fae84330ec78421e4b1) Bridge other tailnets so their machines answer over ssh (#23520)
- [55b6d95](https://github.com/omacom/omarchy/commit/55b6d956f026d864a6781c9beb9ad25cecf51be4) Update translations (#23547)
- [9c5e934](https://github.com/omacom/omarchy/commit/9c5e93422f2f44125dcd8b355e1c5fa918cf9ab6) Address review: probe each Gemini account as itself, keep alerts and copies
- [c56ce4f](https://github.com/omacom/omarchy/commit/c56ce4fd8bd9d02ec6678cbb731368846cf74831) Address Codex review: never move a Gemini sign-in that can't be read surely
- [da4541a](https://github.com/omacom/omarchy/commit/da4541a29f22f4d9a82134a1d904d03ffe41d841) Read each Gemini keyring entry once, and tell entries apart by account
- [3069452](https://github.com/omacom/omarchy/commit/30694528d22ddc208be02c415ebd46fa92e79996) Merge pull request #23545 from omacom/simple-agy-accounts
- [f8b80c2](https://github.com/omacom/omarchy/commit/f8b80c269146d5603a89d29b08479601de6baea0) Roll back a failed account copy before releasing the lock
- [4d0d9b5](https://github.com/omacom/omarchy/commit/4d0d9b534afc6c4979ba71c3f58aa83bc979d09a) Merge pull request #23549 from omacom/fix-account-import-rollback-lock
- [d4874e7](https://github.com/omacom/omarchy/commit/d4874e78e2dc50a9b02a7ae5a6cd385407bab6ce) Update translations (#23550)
- [b763ff7](https://github.com/omacom/omarchy/commit/b763ff78356efb39c46bf7ea9efbaef2c93c19bd) Allow bridging another tailnet directly from the Tailscale panel (#23555)
- [55e4f0c](https://github.com/omacom/omarchy/commit/55e4f0c2f1d9f6edc252b5187100c197e043b5f1) Update translations (#23559)
- [59bd8f7](https://github.com/omacom/omarchy/commit/59bd8f71fa2fb096e07ecff784be9399489bb568) Switch Gemini accounts while agy is running (#23558)
- [6aa9062](https://github.com/omacom/omarchy/commit/6aa906272b6d7877b3c97a804afe557d957fbb46) Update translations (#23561)
- [ddab1e0](https://github.com/omacom/omarchy/commit/ddab1e0aa4d5619550b8a6ceeb5f64db662911f0) Read Gemini accounts from the sign-ins agy actually writes
- [c537d4f](https://github.com/omacom/omarchy/commit/c537d4f430e08106e227adc17f52a394d24d5f8f) Make the folder agy saves an added Gemini sign-in in
- [b55f5c6](https://github.com/omacom/omarchy/commit/b55f5c6c47de24d7784ba8bd401d6ae905e4e152) Read the file agy 1.6 saves a sign-in to
- [605e540](https://github.com/omacom/omarchy/commit/605e540b92cf5ac52a3fd8587f05bde3810b5cbe) Pick agy's sign-in file in the collector as switching does
- [8ae5752](https://github.com/omacom/omarchy/commit/8ae575269285a2cf9ac8d164db0186e5efaf4fe8) Merge pull request #23521 from omacom/wifi-country-from-timezone
- [2ac35e4](https://github.com/omacom/omarchy/commit/2ac35e42ecd8d0a4ae3095c8d056473ffd149ca6) Keep Gemini usage aligned with the selected sign-in
- [120ba58](https://github.com/omacom/omarchy/commit/120ba581262ab2de7e780e83e798896f88d3c431) Treat empty theme colors as missing in gradient resolution (#19467)
- [641bb1b](https://github.com/omacom/omarchy/commit/641bb1bbd67d65d724e44461a69177544f2cf5a7) Preview legacy themes that only have alacritty.toml (#19481)
- [61211e2](https://github.com/omacom/omarchy/commit/61211e2ccbda56708722c63a27f91fcf27a0e1df) Resolve theme display names to on-disk directories and reject unknown themes (#19485)
- [afa5842](https://github.com/omacom/omarchy/commit/afa5842c89dfd2ea2248f1af4996d06538a15a50) Handle Ctrl+C on the first-boot greeter as a reboot offer (#19490)
- [e90ced9](https://github.com/omacom/omarchy/commit/e90ced9af1caabfe421b4d1a5f2a9b7a0580ab00) Validate share paths in omarchy-menu-share before launching LocalSend (#19492)
- [662e6f5](https://github.com/omacom/omarchy/commit/662e6f55fdd4ea233d90760626f134e85eccc134) Refuse unknown harnesses in agent instructions (#20841)
- [0e9f603](https://github.com/omacom/omarchy/commit/0e9f6037c3452fcd1bc8eb3c29630b10e160ffcc) Validate iso2sd input and output before sudo dd (#20948)
- [ed32395](https://github.com/omacom/omarchy/commit/ed323953f5dd22ead60a16a7f48442814b1aebce) Refuse square layouts when hunk or opencode is missing (#20963)
- [9d46988](https://github.com/omacom/omarchy/commit/9d46988d4db1c8bae3257bc45013e0c5589e089d) Update translations (#23564)
- [9be588d](https://github.com/omacom/omarchy/commit/9be588d2f70ccd423913a6d55f7580a643e1c174) Check that a model is set up before setting up SSH to share it (#20842)
- [3c1bf53](https://github.com/omacom/omarchy/commit/3c1bf53482ae70a7faaac2846899f5e227a0c7c5) Drop unused stat setup from the Ollama install test
- [2346d40](https://github.com/omacom/omarchy/commit/2346d40cd0bf09daa329260fc7dd38a59d298d19) Merge pull request #23562 from omacom/agy-same-account-entries
- [f1a0b40](https://github.com/omacom/omarchy/commit/f1a0b40f085ef0ead9deddd9205b1e916ca2c20c) Disable spurious PCIe Wi-Fi and ADSP GLINK sleep wakeups on Zenbook 14 UX3480QA (#23630)
- [e9c385f](https://github.com/omacom/omarchy/commit/e9c385f2b7fa72b4f049db1ce3f00c259f3ab821) Let git reach https remotes over Tailscale bridges (#23615)
- [94e09f0](https://github.com/omacom/omarchy/commit/94e09f0f6a71cba0e4b9137696afcdb798de67b7) Update translations (#23635)
- [882c109](https://github.com/omacom/omarchy/commit/882c10928fea09260583178c4689cc7c25c226b5) Drop Pinta and dotnet-runtime from Omarchy (#23644)
- [b7e2b60](https://github.com/omacom/omarchy/commit/b7e2b6069b5c3aba1d474ce1a6b86db57fb2612e) Update translations (#23645)
- [7412676](https://github.com/omacom/omarchy/commit/7412676c53b5336198e68dd789fb5d3ac1b7d36e) Disable spurious PCIe Wi-Fi and ADSP GLINK sleep wakeups across Qualcomm laptops (#23634)
- [8c31a0d](https://github.com/omacom/omarchy/commit/8c31a0dee981bf08fc5e1be055cb5dded17bff59) Switch away from the current theme before removing it (#19493)
- [0f51a87](https://github.com/omacom/omarchy/commit/0f51a87d296cc63c7ff83ebe4f4bc6fe67dc559b) Make the root menu and dock app grid mutually exclusive (#20844)
- [be4bf56](https://github.com/omacom/omarchy/commit/be4bf5620ad69ca132a78f13349dca96d231567a) Report invalid OSD payloads instead of claiming success (#20846)
- [12aab4e](https://github.com/omacom/omarchy/commit/12aab4e9ccaf62b907d13be356c881f7afa251e9) Let a failed bridge sign-in be retried instead of locking the button (#23560)
- [9623d41](https://github.com/omacom/omarchy/commit/9623d416d69cca1d4c3429ab9a5e3a58e4eb9f17) Merge pull request #22268 from malik-na/ollama-vulkan-apple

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
