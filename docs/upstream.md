# Upstream

What changed in Omarchy since Winarchy last reviewed it, newest first. Written by the daily upstream workflow (lib/upstream.ps1); porting a change is a reviewed step (agents/skills/upstream-sync.md).

## 2026-12-26

3021 new commit(s) on omacom/omarchy@quattro, [454b67d...9535cd2](https://github.com/omacom/omarchy/compare/454b67d95fd63c269c5315836a098038a0c61716...quattro).

Only the first 250 commits and 300 files fit in one comparison: follow the link for the rest.

**New Omarchy release: v4.6.3** (Winarchy tracked v4.0.4). Themes and backgrounds follow it; check its notes: https://github.com/omacom/omarchy/releases/tag/v4.6.3

| Area | Upstream files | Winarchy files to review |
|---|---|---|
| Other | `.github/CODEOWNERS`<br>`.github/ci-qemu/Dockerfile`<br>`.github/dependabot.yml`<br>`.github/pull_request_template.md`<br>`.github/workflows/actions.lock`<br>`.github/workflows/ci-qemu-image.yml`<br>and 83 more | - |
| Conventions | `AGENTS.md` | `AGENTS.md`<br>`docs/` |
| Manual | `README.md` | `README.md` |
| CLI | `bin/omarchy` | `bin/winarchy.ps1`<br>`lib/cli.ps1` |
| Coding agents | `bin/omarchy-agent`<br>`bin/omarchy-agent-app-id`<br>`bin/omarchy-agent-browser`<br>`bin/omarchy-agent-computer`<br>`bin/omarchy-agent-cpu-supported`<br>`bin/omarchy-agent-crash`<br>and 15 more | `lib/agents.ps1` |
| Agent accounts | `bin/omarchy-agent-account-add`<br>`bin/omarchy-agent-account-copy`<br>`bin/omarchy-agent-account-dispatch`<br>`bin/omarchy-agent-account-exec`<br>`bin/omarchy-agent-account-home`<br>`bin/omarchy-agent-account-list`<br>and 7 more | `lib/accounts.ps1` |
| Agent usage | `bin/omarchy-agent-usage-agy`<br>`bin/omarchy-agent-usage-claude`<br>`bin/omarchy-agent-usage-codex`<br>`bin/omarchy-agent-usage-copilot`<br>`bin/omarchy-agent-usage-cursor`<br>`bin/omarchy-agent-usage-deepseek`<br>and 18 more | `lib/agents/` |
| Other commands | `bin/omarchy-apply-app-setup`<br>`bin/omarchy-apply-bluetooth-privacy`<br>`bin/omarchy-apply-fingerprint-pam`<br>`bin/omarchy-apply-gpu-memory`<br>`bin/omarchy-apply-hardware`<br>`bin/omarchy-apply-high-memory`<br>and 137 more | `lib/` |
| Launchers | `bin/omarchy-cmd-browser-handoff`<br>`bin/omarchy-cmd-browser-prewarm-stop`<br>`bin/omarchy-cmd-complete`<br>`bin/omarchy-cmd-default-browser`<br>`bin/omarchy-cmd-editor-mimetypes`<br>`bin/omarchy-cmd-run`<br>and 1 more | `ahk/launchers.ahk`<br>`ahk/menu.ahk` |

Commits:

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
- [625ca61](https://github.com/omacom/omarchy/commit/625ca61222187195eafdede6e687e390b226177f) Merge quattro into the video handoff fix
- [6960d8e](https://github.com/omacom/omarchy/commit/6960d8e8781dcabbfd62f373ec0fe253917997ba) Wait for the wallpaper handoff in its regression test
- [9623d41](https://github.com/omacom/omarchy/commit/9623d416d69cca1d4c3429ab9a5e3a58e4eb9f17) Merge pull request #22268 from malik-na/ollama-vulkan-apple
- [9458c02](https://github.com/omacom/omarchy/commit/9458c020e66017d47fa35eb14210412c30c5044f) Skip window refocus when lid close leaves no active monitor
- [950c0ec](https://github.com/omacom/omarchy/commit/950c0ec740fa023cdb3b80f6a5c368bf39a17cb0) Show the lock screen reacting the moment the fingerprint reader is touched (#19537)
- [e57e225](https://github.com/omacom/omarchy/commit/e57e225d2179a23f1d6ca14abb424a4a3310e528) Use normal browser for Antigravity account sign-in (#23888)
- [60e48dc](https://github.com/omacom/omarchy/commit/60e48dc4c39b957f37abcb1ec4e3b816cb02bc4d) Update translations (#23890)
- [bc71329](https://github.com/omacom/omarchy/commit/bc71329e0b3206868eb04493504afdd78ba36868) Apply the theme picked in the terminal theme switcher (#23875)
- [0e68d4f](https://github.com/omacom/omarchy/commit/0e68d4fc9ed82fa72a229e6df9521f23cb70f506) Enable battery-only Wi-Fi power save on Intel Panther Lake BE211 (8086:e440) (#23894)
- [a0b18be](https://github.com/omacom/omarchy/commit/a0b18be7c722188643b9c94ca4a76bc546a87855) Wrap xdg-open so Antigravity sign-in uses the normal browser (#23892)
- [1bc13ea](https://github.com/omacom/omarchy/commit/1bc13eab92e3adeff5169de9f6781a31ce6b36f8) Print usage for -h and --help across webapp and TUI install/remove commands (#20950)
- [6662cd4](https://github.com/omacom/omarchy/commit/6662cd42be095abad9d0a96fbb0a8bcd51a444cc) Allow theme deletion from the generic theme picker (#21143)
- [5827a9b](https://github.com/omacom/omarchy/commit/5827a9bc59d372a9bb65ac1628d1f2127f98231a) Set up Omavoice the first time it starts (#23699)
- [d133b31](https://github.com/omacom/omarchy/commit/d133b31ac0af80b0672c2fad82529ccf513383c0) Update translations (#23929)
- [a47227b](https://github.com/omacom/omarchy/commit/a47227bf1ca1e5b7724b42fe71faa54303d86451) Open Tailscale bridge and account sign-in in the normal browser (#23925)
- [d1bc7be](https://github.com/omacom/omarchy/commit/d1bc7be7e34836e49d8fa85e0527cd64446aa2af) Combine Tailscale bridge notifications into one (#23930)
- [2aee2f5](https://github.com/omacom/omarchy/commit/2aee2f513598f8e509d107839e3b510441b7bbb9) Update translations (#23940)
- [cc30f34](https://github.com/omacom/omarchy/commit/cc30f345e253afb3f5abdf30844d22ab5813c5fd) Reject empty app names in require_plain_name (#23941)
- [cfaa38a](https://github.com/omacom/omarchy/commit/cfaa38a7169e68739651ddcfe1d422e81177254d) Let Escape and Q leave a game whose WebGL failed to start (#23942)
- [622bf39](https://github.com/omacom/omarchy/commit/622bf390a77c3b3e999712b6629b9f3c0965ca2f) Close shell overlays when closing all windows (#23943)
- [88171d0](https://github.com/omacom/omarchy/commit/88171d0507e8d63e6f3069ac84e434e41f6bf23d) Enable Panel Self Refresh on the ASUS Zenbook A14 (UX3407NA) (#23954)
- [5e6f0e2](https://github.com/omacom/omarchy/commit/5e6f0e2deac6e0895a6f81d323c027e65a872025) Prevent async hyprctl probe from clobbering Style.reduceMotion in tests (#23966)
- [b138f8a](https://github.com/omacom/omarchy/commit/b138f8af841b95330e81515f4c502400e6f8df40) Fix sudo-keepalive and ssh-reconnect shell test races (#23967)
- [7701b5b](https://github.com/omacom/omarchy/commit/7701b5b501794bee6d318a442febeb8c72290d0d) Reject non-numeric --width and --maxheight values in menu commands (#20843)
- [e82480c](https://github.com/omacom/omarchy/commit/e82480ce1d015ccdde2efc087ebaba3c1c364cbb) Reject hidden or symlinked web app launchers (#24008)
- [4d9abe8](https://github.com/omacom/omarchy/commit/4d9abe893904c4145fd7f2a7f99479f9401629ef) Repair untrusted Arch and Omarchy keyrings on update (#23616)
- [06c4b7a](https://github.com/omacom/omarchy/commit/06c4b7aeb1ec90ba05de04a92393fb48a7006331) Scope Kyber I/O scheduler udev rule to non-rotational disks (#23302)
- [4595006](https://github.com/omacom/omarchy/commit/4595006159189b4a96e0fa6b6279343f6c1622a4) Make brightness keys work on external displays with a kernel backlight (#14323)
- [d69d037](https://github.com/omacom/omarchy/commit/d69d037444173c6ada50aa0ce821bd15d1da81e4) Update translations (#24112)
- [8ba88f2](https://github.com/omacom/omarchy/commit/8ba88f23c2055e4631ddac6426bf867e5cd6f3d3) Don't run a full wake for every key on the lock
- [c31e3ef](https://github.com/omacom/omarchy/commit/c31e3efb8acbd53da6bddca2de20b24fe1b5edfb) Give the Lenovo Yoga Slim 7 14Q8Y11 and Slim 7x Gen 11 working speakers and microphones (#24135)
- [d7fd1fb](https://github.com/omacom/omarchy/commit/d7fd1fb6b7615d89fe3530184e0efed1b1141604) Enable PSR, USB runtime PM, and s2idle deep sleep on Lenovo Yoga Slim 7 14Q8Y11 (#24129)
- [f5c7d39](https://github.com/omacom/omarchy/commit/f5c7d395a7a3415923a2e9308df005ab1372682f) Merge remote-tracking branch 'origin/quattro' into pr-17549-20261222
- [832a10b](https://github.com/omacom/omarchy/commit/832a10bcc26277b1bf4fba30814b524cbe2d1ab0) Enable OV08X40 front camera relay and tuning on Lenovo Yoga Slim 7 14Q8Y11 (#24149)
- [32e1f3b](https://github.com/omacom/omarchy/commit/32e1f3b4ff05817907a86931eef3ead7d46cbbfc) Restore floating geometry when unpopping a window (#19451)
- [f36fc31](https://github.com/omacom/omarchy/commit/f36fc31070495d05484be9ffbe992251d0c4add0) Defer the Superwhisper migration while its service is in transition (#24141)
- [97310cb](https://github.com/omacom/omarchy/commit/97310cbd20a1ca624c6a8c8eceef83b08eb2735d) Open empty files in the default editor (#24193)
- [e51e1f0](https://github.com/omacom/omarchy/commit/e51e1f0475b54be2d075565c7da35daec9760122) Refuse Tailscale bridge adds clearly when Tailscale is not installed (#24191)
- [4c19ecc](https://github.com/omacom/omarchy/commit/4c19ecce33e99f250604e1a1283c48ef5b0d0b95) Update translations (#24216)
- [3845323](https://github.com/omacom/omarchy/commit/384532311759392da734495b0d4063a764f8954b) Split the bar's center sections around a display notch of known width (#17744)
- [3f32059](https://github.com/omacom/omarchy/commit/3f32059a6ade3509b3e567d1cbdca3ee9ef2ff87) Keep GlobalShortcuts registered when default/omarchy/shortcuts is unlinked during package swaps (#24224)
- [6b81869](https://github.com/omacom/omarchy/commit/6b818695629e1aa9eaa1fef2db220227a6dbd9c2) Keep the channel package swap alive through desktop teardown (#23673)
- [30b046f](https://github.com/omacom/omarchy/commit/30b046fdd3a764408b52a33658c985136d413f1e) Keep live desktop session alive when omarchy-channel-set downgrades off native session units (#24233)
- [8259386](https://github.com/omacom/omarchy/commit/8259386872aa0a409c34b0451722f4f6fd40e86a) Track pending monitor removals per connector in monitor-workspaces
- [65f94e7](https://github.com/omacom/omarchy/commit/65f94e7c0fd0d8dc1a2b0c894603d08fa9452984) Ignore stale deferred monitor removal timers
- [65db70a](https://github.com/omacom/omarchy/commit/65db70a0d1c44237ac91ea7e219391919d7d73ed) Cancel pending monitor removal when a display arrives on the same connector
- [d50bbb2](https://github.com/omacom/omarchy/commit/d50bbb216bccf86127705eb4ee228c09d0fbed3d) Test replacing an external display on the same connector
- [965d1ba](https://github.com/omacom/omarchy/commit/965d1ba5678af64ebc4ca473587d45c180eec70b) Test replacing an external display on a different connector
- [24d3a80](https://github.com/omacom/omarchy/commit/24d3a801c453738fd7dee0514e170a0e32f01e4c) fix(monitors): keep mirroring when Hyprland cannot report outputs
- [36dd24b](https://github.com/omacom/omarchy/commit/36dd24b9b6235c33b74edaad78e5705467553bd2) Prove stale workspace removal callbacks do not reconcile
- [dfa1f5d](https://github.com/omacom/omarchy/commit/dfa1f5dcf1481cdcb59f7059bb1d14503cee6f02) Restore disk unlock on the Samsung Galaxy Book4 Edge 16 (#22912)
- [31386c5](https://github.com/omacom/omarchy/commit/31386c5c10feed15a2b8e2a94107870a1ce7d36c) Use prevent_aoss_sleep instead of prevent_cx_collapse on ASUS Zenbook 14 (UX3480QA) (#23794)
- [96a847e](https://github.com/omacom/omarchy/commit/96a847eef61a59c842c38262a802d74e7a932920) Add manual Background Loops and Intros switches to Appearance menu (#24319)
- [988f36e](https://github.com/omacom/omarchy/commit/988f36e184a16477a1cb58ed2f8a6c652938036e) Update translations (#24321)
- [37d7e94](https://github.com/omacom/omarchy/commit/37d7e9495dfeeef96275df7b09fc29ac3ff3b515) Replace the 1.6x display scale preset with 1.5x (#24333)
- [85b8e36](https://github.com/omacom/omarchy/commit/85b8e363f620bb7e4df24e8439eadc67220dec42) Update translations (#24336)
- [974ddd6](https://github.com/omacom/omarchy/commit/974ddd6243dd4d4093d43cd9441abb01a5381cef) Add Muse web app to Install > AI > Desktop (#24337)
- [10fc312](https://github.com/omacom/omarchy/commit/10fc3121adeb049ce221a565ffffc327f6d43c92) Update translations (#24342)
- [ce88782](https://github.com/omacom/omarchy/commit/ce88782a6ce47457c4a0b1580f21f9d26cf99988) Replace Retro 82 with Afterglow (#24340)
- [2a1a97f](https://github.com/omacom/omarchy/commit/2a1a97f47ccc103a6b164dab4e9130e5b5fd75a0) Update translations (#24354)
- [f105568](https://github.com/omacom/omarchy/commit/f105568fe04ca3816d1a25e006cb69eb709b91f9) Ask local voice models for their lightest reasoning effort (#24352)
- [130c364](https://github.com/omacom/omarchy/commit/130c3645c62d92f3ad88724b0e791f842d1c2365) Add Install > Media and Remove > Media menus (#24347)
- [2e9b80d](https://github.com/omacom/omarchy/commit/2e9b80d165b10a192459b0104b4c415e37f3ca03) Update translations (#24358)
- [4015f0e](https://github.com/omacom/omarchy/commit/4015f0e20b6726da2d451e004a80acd357b4c502) Remove Install > Gaming > Gaming Tools (#24356)
- [7c7b67e](https://github.com/omacom/omarchy/commit/7c7b67e217becbe20d8c94b16a1ba1fd8f96edac) Update translations (#24365)
- [e04be10](https://github.com/omacom/omarchy/commit/e04be1087969e6a0aef535b5b34b8a7e668aeece) Resolve notification icons by desktop entry Name= (#24367)
- [a94a472](https://github.com/omacom/omarchy/commit/a94a472823b6f334c217f71c0738389373dc6786) Install the Samsung Galaxy Book4 Edge 16's support package (#24368)
- [39012be](https://github.com/omacom/omarchy/commit/39012be5ed7f7554e46d302cd269458cd53ddeb1) Keep the Galaxy Book4 Edge keyboard usable in libinput (#23782)
- [d5d5415](https://github.com/omacom/omarchy/commit/d5d5415288a3e3202f45f2f10d723985839a2356) Keep Wi-Fi power save off on Qualcomm QCC2072 (#24370)
- [a6e9146](https://github.com/omacom/omarchy/commit/a6e9146ba8f030330890b7a3a975dbc74650f4fb) Keep Wi-Fi power save off on Intel BE211 (#24397)
- [8ede556](https://github.com/omacom/omarchy/commit/8ede5561a7fcd018d955f3a731f11ba2dcc9cde4) Cut camera relay CPU by eliminating redundant NV12 conversion and add resolution toggle (#24405)
- [9b86703](https://github.com/omacom/omarchy/commit/9b867036ea93b1007d682eab8109340c4b2d2509) Default agents to GUI with per-account memory, multi-account isolation, and Make deep links (#24021)
- [f51fcf4](https://github.com/omacom/omarchy/commit/f51fcf4441622534f07281b384737b3a1e022769) Keep the boot splash moving until the login takes it down (#24415)
- [60218e8](https://github.com/omacom/omarchy/commit/60218e8173cae21d6bcc3e3146223216e6e00ef8) Update translations (#24416)
- [70eab5e](https://github.com/omacom/omarchy/commit/70eab5ef5c578af96bf9db4c6b0a0777584914a9) Lock the session even when no screen is connected
- [b7c23ab](https://github.com/omacom/omarchy/commit/b7c23abfa5bbab05999b65ebc5eb5d9563a3ea5a) Drop redundant Desktop suffix from AI desktop menu labels (#24418)
- [a29e75b](https://github.com/omacom/omarchy/commit/a29e75b7b7626334dcc76262f28028e1058e84ee) Add themeable mouse cursors (#24343)
- [340cec0](https://github.com/omacom/omarchy/commit/340cec0e4b37fae5ab4260ab3eb001545970da9a) Make the camera panel keyboard-driven (#24406)
- [39b6587](https://github.com/omacom/omarchy/commit/39b658733ad17d44a2445ff7fe9ffcccaca358c5) Add the missing Chromium icon to the install and remove menus (#24425)
- [3f159d9](https://github.com/omacom/omarchy/commit/3f159d9a15057d9e904c56a42397b7eb3e086c8e) Make Kite the default mouse cursor (#24422)
- [8172f1b](https://github.com/omacom/omarchy/commit/8172f1bb90e7cbf0b51dee68832d82e180292af7) Set Hermes up with the installer its 1.x releases ship (#24426)
- [62651e5](https://github.com/omacom/omarchy/commit/62651e518aa49b0010c845e1c1b37e1037b93b1e) Update translations (#24435)
- [e23ea2e](https://github.com/omacom/omarchy/commit/e23ea2e7a1baa336fc6cb76e72d5d80a4c78fc66) Make passwordless sudo and login plain on/off toggles (#24430)
- [1d4e2fa](https://github.com/omacom/omarchy/commit/1d4e2fae9d515f72407b4d1579e27fae67e90950) Enable VA-API hardware video flags for Google Chrome on Qualcomm (#24428)
- [2e2b790](https://github.com/omacom/omarchy/commit/2e2b790e9302e395be9dd4f79cc38b1d5142c661) Update translations (#24438)
- [39a2936](https://github.com/omacom/omarchy/commit/39a2936539ebdb5e0df461649e761a10b6d0b4f4) Put the user's Hermes command back when Hermes doesn't write its own (#24437)
- [9e96dd6](https://github.com/omacom/omarchy/commit/9e96dd6c98cf37ca418502a4bbb87385f14f6a04) Update translations (#24439)
- [1668fb6](https://github.com/omacom/omarchy/commit/1668fb62660710d0cc1a699b18904d3e9b32b71d) Update translations (#24440)
- [ea8862c](https://github.com/omacom/omarchy/commit/ea8862cf79042b8f0341662a918a5964f344ee57) Add Busting Blocks to Game Vibes (#24427)
- [49219b8](https://github.com/omacom/omarchy/commit/49219b8ef4d105793ca712626a3fd13ca9445866) Stop the unsupported flag warning in the agent's browser (#24442)
- [a4c78be](https://github.com/omacom/omarchy/commit/a4c78be62b7c7b1bde84ac54359a66ccf4c8d5a1) Keep the laptop window in view when closing a mirrored panel
- [7603b11](https://github.com/omacom/omarchy/commit/7603b11dea52c10f495652700c309bcceed1c965) Drop the lock timer that polled for a screen
- [3151a41](https://github.com/omacom/omarchy/commit/3151a414903eb3ed5e98520965c42a7055e8615a) Keep a screen on its own workspaces with the laptop lid closed
- [25f1cbf](https://github.com/omacom/omarchy/commit/25f1cbf0e926f33f414e5b88e2117f667af2d97a) Keep a workspace moved to a full monitor on that monitor
- [e576be7](https://github.com/omacom/omarchy/commit/e576be78d959e02e5a9c877e3eaa7d54ac060e5b) Enable the Samsung Galaxy Book4 Edge 16's front camera (#24382)
- [7a14176](https://github.com/omacom/omarchy/commit/7a14176846f5edd3a3a353bf55f53cb480007848) Show a clean message when Tailscale is missing from clipboard send (#24351)
- [5c7bdc3](https://github.com/omacom/omarchy/commit/5c7bdc34c4090d6caeba13feedee4f1ea3aa3152) Let urgency decide how long notifications stay (#24503)
- [6d6c25d](https://github.com/omacom/omarchy/commit/6d6c25dff3ee0cb4a2056ecf52fbc9955eaf4b57) Add Theme Studio (#24502)
- [22f19fe](https://github.com/omacom/omarchy/commit/22f19febdfa1c1e26693c1ac009ed109624ec9ac) Update translations (#24509)
- [ccc3695](https://github.com/omacom/omarchy/commit/ccc369592ddb0d26681a3fdfbb15252e96947479) Give the Game Vibes launcher themes, and drop its loader (#24506)
- [dae8afe](https://github.com/omacom/omarchy/commit/dae8afec0bf3aa333605fe5d89f15edccad31289) Update translations (#24510)
- [d4bc8cb](https://github.com/omacom/omarchy/commit/d4bc8cbebecb6e1bfa5cb49cb7d9c76102aaf40c) Remove Android phone control and mirroring for now (#24516)
- [686ddcf](https://github.com/omacom/omarchy/commit/686ddcf03c1149244cfff27e2c2b85289426f019) Update translations (#24518)
- [c4cb0b7](https://github.com/omacom/omarchy/commit/c4cb0b7725e4716e3867d4e05391a569449277df) Install qcom-va-driver on existing Snapdragon laptops (#24519)
- [402f1fd](https://github.com/omacom/omarchy/commit/402f1fd75c429d8ec73128d290f15212afe7a8f0) Rename the TPM menu entry to Disk Lock and give it a panel (#24523)
- [b501ba6](https://github.com/omacom/omarchy/commit/b501ba6f360066a2d700aecd9c073b60344069c4) Update translations (#24527)
- [d109b7a](https://github.com/omacom/omarchy/commit/d109b7ae5ac4f51fd6f0a2b8354752ca7a537c17) Add SSH terminal button to Tailscale panel machines (#24515)
- [b6413bf](https://github.com/omacom/omarchy/commit/b6413bf0e495ca4b321fd1ff1fce80f9d1dea262) Validate OSD progress, clamp negative values, and drop dead progressText (#24350)
- [870a6bf](https://github.com/omacom/omarchy/commit/870a6bf42cddba6efc766984f6cc91e7fb359c5a) Update translations (#24529)
- [e0ed33b](https://github.com/omacom/omarchy/commit/e0ed33be2297617812e1bb9d1a88e89743b61ce1) Find menu rows by path, and keep each kind of thing in one place (#24524)
- [9548c20](https://github.com/omacom/omarchy/commit/9548c20059f8467a85ccdaa58bb935fa69adb2d7) Open the hardware panels from Setup > Hardware (#24531)
- [e98edfd](https://github.com/omacom/omarchy/commit/e98edfda7e6c464f5203a82e521680408e73791e) Install from the menu without sudo or a terminal (#24513)
- [acb903d](https://github.com/omacom/omarchy/commit/acb903dd7e5bf08560844453dfc517ab1f86e2f7) Update translations (#24539)
- [09483a4](https://github.com/omacom/omarchy/commit/09483a4820728601778c3d071747fc850910f003) Update translations (#24544)
- [3676af9](https://github.com/omacom/omarchy/commit/3676af9b0fd40ff4f49155e4afad52a74c2a4892) Retry a pending lock after another plugin releases the session
- [2d55935](https://github.com/omacom/omarchy/commit/2d559351aefb1ada1036f01ca5e14b2d12c0fdb5) Read pacman's progress in one place (#24535)
- [867247c](https://github.com/omacom/omarchy/commit/867247cffffbd46406a2ac9403bc25f636891568) Update translations (#24551)
- [b16409e](https://github.com/omacom/omarchy/commit/b16409e78c78b614934f08535f256a46a9cfdd15) Read the US keyboard test expectation from systemd
- [71571ab](https://github.com/omacom/omarchy/commit/71571abe334c1b1d93901d2d3d1c8022bfbebfd4) Clarify the Czech keymap precedence assertion
- [9354163](https://github.com/omacom/omarchy/commit/9354163b8d65a49fcc605343da9830bf0646e592) Delegate Secure Boot hardware preflight to omarchy-boot-secure (#22650)
- [36cba66](https://github.com/omacom/omarchy/commit/36cba663613266767cc59130cf627df086554b5e) Ask for the OEM's agreement and change nothing else in setup
- [97e352b](https://github.com/omacom/omarchy/commit/97e352b1ba1354f31f44f8d23c5aa8ee452b6908) Merge pull request #24556 from omacom/oem-eula-only
- [6211761](https://github.com/omacom/omarchy/commit/621176146c698b0eebd4fef6c3e02d4245fb4a34) Show video downloads and agent installs in the progress notification (#24542)
- [0cc2837](https://github.com/omacom/omarchy/commit/0cc2837aca968f3c354ebdcac229ca6722b06a92) Fix open review concerns in install progress (#24557)
- [b6231bc](https://github.com/omacom/omarchy/commit/b6231bc78768b4b2c14f46d5bd31bad56b59d2d3) Update translations (#24561)
- [a5e26bb](https://github.com/omacom/omarchy/commit/a5e26bba99b0cd2e7c9db05c1b8a07387d01893a) Carry the release pair in a stable or rc downgrade so the ignored -dev pair cannot block it (#19975)
- [36cf5b8](https://github.com/omacom/omarchy/commit/36cf5b8abd4ea29d85408292cc45c54b5ac3e3a7) Take a download's thumbnail from further into the video (#24568)
- [e1c7efe](https://github.com/omacom/omarchy/commit/e1c7efe5263fa0b2934d2657b4723172ebc8228c) Follow agent installs from the panel in the install notification (#24569)
- [24f1897](https://github.com/omacom/omarchy/commit/24f1897a6d7e824edf53ebe17799d7cb36f74f0b) Update translations (#24578)
- [777a1ee](https://github.com/omacom/omarchy/commit/777a1eeee7649a4c22b0c00c7a56734c1fbddbc9) Add screensavers to pick from, and a skill for making them (#20822)
- [f553c2f](https://github.com/omacom/omarchy/commit/f553c2f2df4c3207c4c5364045bd52143a60a9d8) Update translations (#24580)
- [f3b9526](https://github.com/omacom/omarchy/commit/f3b952648adf9b7a43de56910718026df42f27a6) Add icons and proper names to removal notifications (#24576)
- [1974bd9](https://github.com/omacom/omarchy/commit/1974bd9179608e6371bc52809f80a50da8313a39) Refuse camera resolution switch while a stream is active (#24574)
- [fbea03c](https://github.com/omacom/omarchy/commit/fbea03cccfe28341800ebc75feb89e45d8786723) Update translations (#24584)
- [6c79b0d](https://github.com/omacom/omarchy/commit/6c79b0d6a34a46dee0086cc932113b0d95cb6cd9) Collapse idle notification overlay to 1x1 to avoid empty Glassy blur
- [237a63e](https://github.com/omacom/omarchy/commit/237a63e28ade66c18bbd4c624eb3b7a1d72c27fb) Show Meta's mark for Muse local models (#24588)
- [1f626a8](https://github.com/omacom/omarchy/commit/1f626a8a193cd27cc57ca8b5d04e85ed0895565d) Merge remote-tracking branch 'origin/quattro' into HEAD
- [f5848a7](https://github.com/omacom/omarchy/commit/f5848a7e08a9b53da6116c6a003f6d0ca267e9cf) Keep the Intel BE200 connected after sleep on the Lenovo Yoga Pro 7 14IAH10 (#24484)
- [c108a26](https://github.com/omacom/omarchy/commit/c108a26e5cfeaab01c4f8b04db7d65d5fef2f3b1) Drop HP ZBook Ultra G3a 16 from Secure Boot exclusions (#24573)
- [fea2783](https://github.com/omacom/omarchy/commit/fea278329ffaf72ca67fe2d3f967f874de1effc7) Update translations (#24615)
- [e7ed59e](https://github.com/omacom/omarchy/commit/e7ed59e2103f91625cb939b661734ec216bc6207) Prefer the notification sender's PID when matching urgent windows
- [49161bd](https://github.com/omacom/omarchy/commit/49161bd3bf3c1a411e23f542cb350afac2a2460b) Match urgent windows by the notification's desktop entry
- [207778c](https://github.com/omacom/omarchy/commit/207778c9dd0ca0e0d01eea6bb8970ff525d656a0) Rename the agents panel's "Make something cool" header to "Vibe Studios" (#24651)
- [fc75a66](https://github.com/omacom/omarchy/commit/fc75a661afe79ca3815c5cfbd7589654d0b2951b) Update translations (#24672)
- [12ac45b](https://github.com/omacom/omarchy/commit/12ac45b9efe715bf5ee4486480670fce8daeac31) Open a requested account's desktop app without switching to it (#24671)
- [6e71181](https://github.com/omacom/omarchy/commit/6e71181d714da977bca2c6437dc3baed378293ab) Update translations (#24678)
- [953f67e](https://github.com/omacom/omarchy/commit/953f67e3129ed3a94fcd8f484b2da1fc3b4a426e) Ignore GPU cap rounding in omarchy system stats memory (#24673)
- [e6581bf](https://github.com/omacom/omarchy/commit/e6581bf487c43a63af6790688e4c56970cb7d267) Count free carved-out VRAM in omarchy system stats memory (#24674)
- [4c7ded4](https://github.com/omacom/omarchy/commit/4c7ded43ab819e25f49ff75378b959c848994971) Update translations (#24679)
- [bab5449](https://github.com/omacom/omarchy/commit/bab54499665b4fdc1c899ff8f858f0aab0c30852) Add AirPods listening modes and battery to the audio panel (#24676)
- [c7eaf92](https://github.com/omacom/omarchy/commit/c7eaf921d669a45e4ccf5a43fe403bbe60932290) Uninstall from the menu without a terminal (#24654)
- [038a6bc](https://github.com/omacom/omarchy/commit/038a6bcb95c012aca09d65a6322e665b6f7858f5) Update translations (#24690)
- [d034ad8](https://github.com/omacom/omarchy/commit/d034ad8d5f96200f46c6263074ca4d26bb069a47) Move the Google web apps to Install > Service > Google, and add Gmail, Meet and more (#24648)
- [49f6fd5](https://github.com/omacom/omarchy/commit/49f6fd508873c73a3defe0fd64d30a67e3be0980) Update translations (#24692)
- [11b5baa](https://github.com/omacom/omarchy/commit/11b5baaa0e7d58523ccead591bb1bbb604e161eb) Update translations (#24695)
- [ec6f603](https://github.com/omacom/omarchy/commit/ec6f603f45ae8ca474ea60793d7e6739ccb05ea2) Show Mistral's mark for Mistral local models (#24691)
- [28a6604](https://github.com/omacom/omarchy/commit/28a6604f0537141304416775c67f97e2240bd0c8) Move desktop app launching into omarchy agent desktop (#24694)
- [38b1e22](https://github.com/omacom/omarchy/commit/38b1e229e9926b2893698c2cb09beeeae35923ec) Update translations (#24706)
- [1e117a4](https://github.com/omacom/omarchy/commit/1e117a474c49d1ecce94403198de820eba7e982a) Pin a new AI subscription's desktop app to the dock, without a terminal launcher beside it (#24659)
- [912667d](https://github.com/omacom/omarchy/commit/912667d9c5d864047731e66bf7bf22513bc11e1e) Update translations (#24709)
- [e0aac9e](https://github.com/omacom/omarchy/commit/e0aac9e9d34bf3fc6a9fac95932cd5c387094051) Shorten the message when no local model fits
- [e5708d8](https://github.com/omacom/omarchy/commit/e5708d8b7fb652d7efea29c77281455449a99b9e) Update translations (#24710)
- [cbaa069](https://github.com/omacom/omarchy/commit/cbaa0693a664644b7c0ed985f01b76da4a114d6a) Bring the manual's local model picks up to date
- [03ffe59](https://github.com/omacom/omarchy/commit/03ffe599db5d2b83f27c283f97240e0a79ea64e1) Say how much memory a local model is short in the agents panel
- [f0f2c5a](https://github.com/omacom/omarchy/commit/f0f2c5af1f80d106491323cfc145a22da37d419b) Say when Omavoice downloads its local brain
- [396babc](https://github.com/omacom/omarchy/commit/396babc74e4fffca33e8bfe9a284a00e1cd6155e) Merge pull request #24712 from omacom/local-ai-memory-reason
- [5d2ad20](https://github.com/omacom/omarchy/commit/5d2ad207b04e4071849110f91e034ad17ad80be4) Merge pull request #24713 from omacom/voice-brain-download
- [e2ae52b](https://github.com/omacom/omarchy/commit/e2ae52b9b75166714d9751de92f4b7a9de2de3ad) Merge pull request #24714 from omacom/local-ai-manual
- [d75fca2](https://github.com/omacom/omarchy/commit/d75fca2a27d12b5bd9e68b25f54a908ea7a7a9d5) Merge pull request #22643 from avillagran/fix/notifications-idle-blur-size
- [f6524dc](https://github.com/omacom/omarchy/commit/f6524dcc8cbb509556d204d7f162df0d03959c0f) Update translations (#24725)
- [61fbe38](https://github.com/omacom/omarchy/commit/61fbe38093f396fe7e689f690cd80a93d92fe162) Cover Claude's notifications, which send no PID and a name unlike its class
- [b3c771c](https://github.com/omacom/omarchy/commit/b3c771c0d5425897c7880ce7329b6474cf7e3ea5) Merge pull request #24618 from tntmarket/fix/notification-urgent-desktop-entry
- [e284725](https://github.com/omacom/omarchy/commit/e28472524fedd3f957e4e42671c7e3d239246c69) Merge branch 'quattro' into fix/notification-image-scale
- [12bb2f7](https://github.com/omacom/omarchy/commit/12bb2f7773fc06976ecd3c6a7c9de01a839cbd8d) Merge branch 'quattro' into fix/issue-22044
- [f4a50af](https://github.com/omacom/omarchy/commit/f4a50af510f3602aa84f5bf89608a649e06092e2) Merge branch 'quattro' into fix/stop-recording-without-output-dir
- [82b2815](https://github.com/omacom/omarchy/commit/82b281507eed38ca904d2a939ac074445ae3b4c8) Merge branch 'quattro' into fix/overlay-scale-ready-loop
- [84a9446](https://github.com/omacom/omarchy/commit/84a9446c2731a416ed981780a4adf679caff6657) Merge branch 'quattro' into perf/lock-wake-per-key
- [d66e67d](https://github.com/omacom/omarchy/commit/d66e67d1406e6c00129089f5a5c0862925a494df) Merge branch 'quattro' into lock-without-outputs
- [bc83d73](https://github.com/omacom/omarchy/commit/bc83d7382dc6f958fbb72160fd65948ebfa5f0bc) Merge branch 'quattro' into fix-monitor-set-workspace-057
- [9a0213c](https://github.com/omacom/omarchy/commit/9a0213c8800feb3450768bf1bed535616235bfba) Merge branch 'quattro' into fix/18269-workspace-monitor-swap
- [9ec29dc](https://github.com/omacom/omarchy/commit/9ec29dc741cc1030fa8c6a2077c984e4311a80b8) Merge branch 'quattro' into fix/opencode-usage-sqlite-index
- [cee67cd](https://github.com/omacom/omarchy/commit/cee67cde0c7d8832672a7929373d9bf874b8d01a) Merge branch 'quattro' into fix-video-to-video-cover
- [3d252e8](https://github.com/omacom/omarchy/commit/3d252e81d1ce35b97e37c2fb28b72fe5cd3b2e05) Keep saved glass settings from turning blur back on in Tiny
- [eb98635](https://github.com/omacom/omarchy/commit/eb98635e82c4719f65221bc80ef5a4e5ee6fb705) Keep overlay geometry checks in the non-compositor suite
- [8cacf4f](https://github.com/omacom/omarchy/commit/8cacf4fdd89a82174f027469f7619b25a7ab85b7) Keep valid OpenCode counts beside non-finite token values
- [303f822](https://github.com/omacom/omarchy/commit/303f822d064049f56ad3a853e720796f8d825156) Merge branch 'quattro' into fix/issue-21816
- [6f71beb](https://github.com/omacom/omarchy/commit/6f71beb565ff97b930e6a932afc9ca5e5bbb9dda) Merge branch 'quattro' into fix/issue-21919-monitor-settings
- [4ca5da7](https://github.com/omacom/omarchy/commit/4ca5da7f4b0cb677fffc830ae0e60c5076e1efb5) Merge branch 'quattro' into fix/23751-skip-focus-without-monitor
- [4350f86](https://github.com/omacom/omarchy/commit/4350f86a821769d8a4d84613433942623b059bb4) Merge branch 'quattro' into settle-off-closed-lid
- [f2ae162](https://github.com/omacom/omarchy/commit/f2ae162719816f62c278111e1fed584046e8537b) Merge branch 'quattro' into fix/mirror-recovery-unknown
- [90cc789](https://github.com/omacom/omarchy/commit/90cc78940e90b9185255691d1cd72337de15f1f3) Merge branch 'quattro' into fix/headless-output-workspace-blocks
- [8a645eb](https://github.com/omacom/omarchy/commit/8a645ebfca8c4406a650e5ebfea1829e7d410174) Document the video handoff and exercise it in the background intro tests
- [f5749d5](https://github.com/omacom/omarchy/commit/f5749d5e9d46b35b92764ef90272874b5fcb03de) Merge pull request #17015 from sanjyay/fix/notification-image-scale
- [086b830](https://github.com/omacom/omarchy/commit/086b830e9a40f4dc916f66766d3f43e98d16f0fc) Merge pull request #17318 from yamz8/fix/stop-recording-without-output-dir
- [f85ffe8](https://github.com/omacom/omarchy/commit/f85ffe86661295fc64b189e9521721647f62d5de) Merge pull request #24114 from namespaceMarcello/perf/lock-wake-per-key
- [536a934](https://github.com/omacom/omarchy/commit/536a9348c6035d2731a30b74a91bc951610e45ee) Merge pull request #24420 from catlee/lock-without-outputs
- [3534001](https://github.com/omacom/omarchy/commit/3534001aa06de3e69cb6f436c6c801975942af12) Merge pull request #17549 from trukhinyuri/fix-monitor-set-workspace-057
- [5cceb33](https://github.com/omacom/omarchy/commit/5cceb333605c021a566b7550d6f31be7a017565b) Merge pull request #24275 from chessing234/fix/18269-workspace-monitor-swap
- [495bb95](https://github.com/omacom/omarchy/commit/495bb9577046c493132f46f571bd53fbc8bed6a2) Merge pull request #22047 from omacom/fix/issue-22044
- [46dc2f5](https://github.com/omacom/omarchy/commit/46dc2f57c1c58c5a210dede48219c19796eee694) Merge pull request #22767 from drsh4dow/fix/opencode-usage-sqlite-index
- [7c58518](https://github.com/omacom/omarchy/commit/7c58518be0e4e08539d4e51c340be7a49b5c9311) Merge branch 'quattro' into fix/23751-skip-focus-without-monitor
- [485b534](https://github.com/omacom/omarchy/commit/485b53410153d49f5a6ca5ec442e999df4c9fff6) Merge branch 'quattro' into fix/headless-output-workspace-blocks
- [be6a83c](https://github.com/omacom/omarchy/commit/be6a83c4262fe00e2edbea2b115443eeb933638d) Avoid redundant state-dir mkdir and assert backend classification
- [3b2c385](https://github.com/omacom/omarchy/commit/3b2c385a56c24455c81f6f3f186346838e2311c6) Merge pull request #20892 from grold/fix/overlay-scale-ready-loop
- [b952fe7](https://github.com/omacom/omarchy/commit/b952fe7ed343da5fa4a7f2e514f34ca34f869e62) Merge pull request #21820 from omacom/fix/issue-21816
- [cd16af4](https://github.com/omacom/omarchy/commit/cd16af43ed0a7c99ca381707410478df18a2287b) Merge pull request #19616 from AndreasAdi/fix-video-to-video-cover
- [e7a20d8](https://github.com/omacom/omarchy/commit/e7a20d80eec07d6f0b4e2e4a79c1d36f95549d47) Merge pull request #24468 from balousen/settle-off-closed-lid
- [b8594c4](https://github.com/omacom/omarchy/commit/b8594c493c1d488ea24643c64d7d92aa59f824bf) Save temporary workspace marks once after assignment
- [69fcbc7](https://github.com/omacom/omarchy/commit/69fcbc73773c7b2db1fc76a625ebdd83077a1b2d) Merge pull request #21937 from omacom/fix/issue-21919-monitor-settings
- [164143c](https://github.com/omacom/omarchy/commit/164143c54c24665c7d23d6780b431aa31e5ccd45) Merge pull request #23808 from chessing234/fix/23751-skip-focus-without-monitor
- [f77c8c2](https://github.com/omacom/omarchy/commit/f77c8c232e70e65e03b1028320e9e8f4c00c8a02) Bring the latest quattro monitor fixes into the workspace branch
- [cb5b675](https://github.com/omacom/omarchy/commit/cb5b675ba302a06c333273a74327ab684446bb4c) Wait for the icon index before asking for themed icons
- [2ab805c](https://github.com/omacom/omarchy/commit/2ab805c777a72bd72159351ee54bf18eb0bc3909) Merge pull request #24284 from vincentkoc/fix/mirror-recovery-unknown
- [e62a4c2](https://github.com/omacom/omarchy/commit/e62a4c2b928853a6c929b7a44fbf72aa7248806a) Count themed lookups in the icon index test
- [afdfd70](https://github.com/omacom/omarchy/commit/afdfd703d3ebacf006edbfbf019d8b14fd5004ec) Merge pull request #18334 from anandude/fix/headless-output-workspace-blocks
- [a2ff6a0](https://github.com/omacom/omarchy/commit/a2ff6a04124b1f9bdce0e78c045a31089b6e6621) Run verify-lockfile on Namespace for repo PRs
- [c0491fa](https://github.com/omacom/omarchy/commit/c0491fa9a0855bfaeb4c4744c7925b93762a4be5) Merge pull request #24747 from omacom/ci/verify-lockfile-namespace
- [9805634](https://github.com/omacom/omarchy/commit/9805634550a457b1a2c21896a8bc3b3e0adf1180) Merge pull request #24741 from omacom/fix-icon-lookup-crash
- [e996967](https://github.com/omacom/omarchy/commit/e9969677f1dca3eacffcd7c57ec92f23479215a3) Reject surplus arguments in disk speedtest (#24534)
- [c799b49](https://github.com/omacom/omarchy/commit/c799b4927fd9c3fd74fbf31625e880a28650e6b5) Align the audio panel on one row inset (#24754)
- [1a7edf9](https://github.com/omacom/omarchy/commit/1a7edf9678710e3e215945a73f958475636566e1) Let the balanced CPU floor follow the smallest core (#19590)
- [79890e7](https://github.com/omacom/omarchy/commit/79890e73ad4bff1a57739b0edfc105e110dd56e7) Enable battery-only Wi-Fi power save on Apple Silicon BCM4388 (14e4:4434) (#24220)
- [a4edeeb](https://github.com/omacom/omarchy/commit/a4edeebb42b217e9eb3d83ddfb7ccd8c931477cd) Honor the recording size limit with wf-recorder (#24322)
- [8b3efdb](https://github.com/omacom/omarchy/commit/8b3efdbe02d55fbbbb80ecd52c6bbaf933d4c075) Match translated picture-in-picture window titles (#23932)
- [510d753](https://github.com/omacom/omarchy/commit/510d753117952ac1f548bf67e3468aaeec0a0c87) Restore returning workspaces into empty persistent workspaces (#24200)
- [8579f3a](https://github.com/omacom/omarchy/commit/8579f3a228018b8b0886401c96c2094294d9e143) Reanchor Bar and Dock layer-shell surfaces across orientation flips (#23968)
- [d102d33](https://github.com/omacom/omarchy/commit/d102d33c5fa989713c4c6c64da9cdc5d9a392948) Raise Glassy popup blur alpha cutoff to avoid Chromium shadow halos (#22189)
- [589af33](https://github.com/omacom/omarchy/commit/589af3386cb484a0851bca6489bbee01324c13b5) Exclude covered windows from the screen-recording picker (#12512)
- [37a4a57](https://github.com/omacom/omarchy/commit/37a4a5771043da9f62279b8ce4d20dab10e16d78) Replace deprecated Qt.atob calls with a pure-JS base64 decoder (#24762)
- [3153eb4](https://github.com/omacom/omarchy/commit/3153eb45c40590cf244f6216e0c51060143d4119) Mirror lock screen on LockView instead of WlSessionLockSurface.contentItem (#20634)
- [ab26ae1](https://github.com/omacom/omarchy/commit/ab26ae19cc4381334f0804b5849f6383fc06baf8) Fix notifications placements binding loop (#20926)
- [7d11658](https://github.com/omacom/omarchy/commit/7d1165894221a49c5e782c08a7d9d616e40e4512) Keep the region picker's take markers out of /tmp (#14590)
- [8dab8cf](https://github.com/omacom/omarchy/commit/8dab8cf32447401be18d276760d4dee1747e1d85) Cancel Omarchy desktop Polkit requests when locking (#19052)
- [9535cd2](https://github.com/omacom/omarchy/commit/9535cd2573f799a49f45fb17ed01da76dcc0f89c) Update translations (#24816)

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
