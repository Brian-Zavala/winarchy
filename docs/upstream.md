# Upstream

What changed in Omarchy since Winarchy last reviewed it, newest first. Written by the daily upstream workflow (lib/upstream.ps1); porting a change is a reviewed step (agents/skills/upstream-sync.md).

## 2027-01-02

3495 new commit(s) on omacom/omarchy@quattro, [454b67d...5d3f9ff](https://github.com/omacom/omarchy/compare/454b67d95fd63c269c5315836a098038a0c61716...quattro).

Only the first 250 commits and 300 files fit in one comparison: follow the link for the rest.

**New Omarchy release: v4.6.3** (Winarchy tracked v4.0.4). Themes and backgrounds follow it; check its notes: https://github.com/omacom/omarchy/releases/tag/v4.6.3

| Area | Upstream files | Winarchy files to review |
|---|---|---|
| Other | `.github/CODEOWNERS`<br>`.github/ci-qemu/Dockerfile`<br>`.github/dependabot.yml`<br>`.github/pull_request_template.md`<br>`.github/workflows/actions.lock`<br>`.github/workflows/ci-qemu-image.yml`<br>and 85 more | - |
| Conventions | `AGENTS.md` | `AGENTS.md`<br>`docs/` |
| Manual | `README.md` | `README.md` |
| CLI | `bin/omarchy` | `bin/winarchy.ps1`<br>`lib/cli.ps1` |
| Coding agents | `bin/omarchy-agent`<br>`bin/omarchy-agent-app-id`<br>`bin/omarchy-agent-browser`<br>`bin/omarchy-agent-computer`<br>`bin/omarchy-agent-cpu-supported`<br>`bin/omarchy-agent-crash`<br>and 17 more | `lib/agents.ps1` |
| Agent accounts | `bin/omarchy-agent-account-add`<br>`bin/omarchy-agent-account-copy`<br>`bin/omarchy-agent-account-dispatch`<br>`bin/omarchy-agent-account-exec`<br>`bin/omarchy-agent-account-home`<br>`bin/omarchy-agent-account-list`<br>and 7 more | `lib/accounts.ps1` |
| Agent usage | `bin/omarchy-agent-usage-agy`<br>`bin/omarchy-agent-usage-claude`<br>`bin/omarchy-agent-usage-codex`<br>`bin/omarchy-agent-usage-copilot`<br>`bin/omarchy-agent-usage-cursor`<br>`bin/omarchy-agent-usage-deepseek`<br>and 18 more | `lib/agents/` |
| Other commands | `bin/omarchy-apply-app-setup`<br>`bin/omarchy-apply-bluetooth-privacy`<br>`bin/omarchy-apply-fingerprint-pam`<br>`bin/omarchy-apply-gpu-memory`<br>`bin/omarchy-apply-hardware`<br>`bin/omarchy-apply-high-memory`<br>and 133 more | `lib/` |
| Launchers | `bin/omarchy-cmd-browser-handoff`<br>`bin/omarchy-cmd-browser-prewarm-stop`<br>`bin/omarchy-cmd-complete`<br>`bin/omarchy-cmd-default-browser`<br>`bin/omarchy-cmd-editor-mimetypes`<br>`bin/omarchy-cmd-run`<br>and 1 more | `ahk/launchers.ahk`<br>`ahk/menu.ahk` |

Commits:

- [0dc0f4f](https://github.com/omacom/omarchy/commit/0dc0f4f140eb693cdc38f4996c0c63f8bba4383b) Save upscaled images with long filenames (#25369)
- [06ccfbf](https://github.com/omacom/omarchy/commit/06ccfbff355d1be428c3de3c192c4fac2fd400dd) Fix typo in the plugin clone notification (#24530)
- [1fba23d](https://github.com/omacom/omarchy/commit/1fba23d562138f696443e878e313f8e245ed2af0) Report clipboard failures when pasting Hex dictation (#25409)
- [7696f79](https://github.com/omacom/omarchy/commit/7696f791b75552b232539cf83ccd0206a4715ec9) Retry unavailable DDC displays after the clock moves backwards (#25424)
- [53cc439](https://github.com/omacom/omarchy/commit/53cc4390e4c73a81860b7e2de1d1226677ca5216) Keep restart flag cleanup independent of the power worker’s directory (#25514)
- [051a09e](https://github.com/omacom/omarchy/commit/051a09e77887ffdad13c40d49244b1e521155a8d) Fix awkward Indonesian wording in cli.json (#25683)
- [bfe246f](https://github.com/omacom/omarchy/commit/bfe246f95591a7c077a969d9d45295af7f40fce7) Accept background filenames beginning with a dash (#24065)
- [a7bd239](https://github.com/omacom/omarchy/commit/a7bd23961620eadccc3768dd8480ee776f3fc907) Keep the window list's hover and tooltip on the button under the pointer (#25239)
- [c975a9b](https://github.com/omacom/omarchy/commit/c975a9b75d0ca3cd043f3798a30a682d9ec3fc53) Preserve RubyGems settings when removing Ruby (#25461)
- [52d3366](https://github.com/omacom/omarchy/commit/52d3366058980956b64e12334e6922a72e67f906) Read zero-padded volume steps as decimal numbers (#24665)
- [c5bdd9c](https://github.com/omacom/omarchy/commit/c5bdd9cdfee155e7de1797b3d484157387d641fc) Synchronize Shop account prefetch and command timeout (#25761)
- [596dba7](https://github.com/omacom/omarchy/commit/596dba7f5e5bcd66be94caedb4ce1ae2c09e67bc) Bring a listed theme's btop, browser and keyboard colors along (#25368)
- [60a48b1](https://github.com/omacom/omarchy/commit/60a48b1003106dd334928a89590fb70e51cea922) Ignore absent batteries when choosing Wi-Fi power save (#25383)
- [f214051](https://github.com/omacom/omarchy/commit/f21405165238506d8aa8b22ec194d3f941e002b4) Reject trailing arguments before changing a crash mute (#25470)
- [c1716a6](https://github.com/omacom/omarchy/commit/c1716a677c6295b30db6014f3e15d782d04c244e) Keep unlocked encrypted volumes in the drive mount picker (#25483)
- [cbee2ef](https://github.com/omacom/omarchy/commit/cbee2ef57d5f4520d64a995d8a8be9d952fe7334) Keep browser codec preloads out of yt-dlp downloads (#25578)
- [3d6ea86](https://github.com/omacom/omarchy/commit/3d6ea86aeba4b453967c0de9c84644311afc123a) Avoid double-counting guest CPU time in system stats (#23363)
- [0cda23d](https://github.com/omacom/omarchy/commit/0cda23d29974a058a2f07c837c8f7a8baf5996aa) Track theme background jobs and prevent child leaks (#25770)
- [86d7b60](https://github.com/omacom/omarchy/commit/86d7b6059b2028b4f21d93878f84ca722e6f284c) Fix agent usage subprocess cleanup and provider store locking (#25769)
- [0b60164](https://github.com/omacom/omarchy/commit/0b60164c17292e80fd428f5cf4228f710ee67b18) Ignore disabled providers when selecting the limits refresh interval (#23741)
- [12c13a7](https://github.com/omacom/omarchy/commit/12c13a7db1ad751b4ee022428347d27b78ff98a1) Keep emoji intact at the voice caption limit (#24789)
- [a0db829](https://github.com/omacom/omarchy/commit/a0db82947266a0a4a2cc41aa7ae8ebf67738c9bd) Report LocalSend launch errors when sharing files (#24835)
- [7175373](https://github.com/omacom/omarchy/commit/7175373830ccd39ae89a9ca4b61e16252e05295b) Keep saved monitor positions when hyprctl eval fails (#25036)
- [cdf970d](https://github.com/omacom/omarchy/commit/cdf970df21e19d68f6839d1c7562395641a9ea39) Keep voice timers on time across sleep (#25243)
- [8142446](https://github.com/omacom/omarchy/commit/8142446f2cd7c2fc4a628bebabd9ad1dac98c6b3) Keep a volume slider in hand when another app starts playing (#25261)
- [a6a7e6d](https://github.com/omacom/omarchy/commit/a6a7e6d9f4f402192b1f4f33c12c603460fcdeaa) Report the shell exit status when an installer dies from a signal (#25397)
- [3516d32](https://github.com/omacom/omarchy/commit/3516d32e9090331d8ab9d809137e2dc6cb947ed3) Keep linked keyboard settings when replacing old top-row defaults (#25431)
- [ab6fc42](https://github.com/omacom/omarchy/commit/ab6fc42bd06ad29718f22b66fe59dbb927e9db94) Wrap the lock screen's fingerprint notice on narrow screens (#25508)
- [a8184c0](https://github.com/omacom/omarchy/commit/a8184c0773e6636b2ecf86bdeabf17fa7f9a982f) Only announce theme sync changes when the toggle succeeds (#24719)
- [a965867](https://github.com/omacom/omarchy/commit/a96586710a4130f1c9a6656adc64117534bc4742) Choose speech presets for the locale resolved by the server (#24832)
- [9ccf614](https://github.com/omacom/omarchy/commit/9ccf6149c7a2e10a02fc599fa4e5871c44050076) Keep Exa search replies through SSE notifications and CR line breaks (#24856)
- [d84f361](https://github.com/omacom/omarchy/commit/d84f36148d49363e58875fa610093ddfed043153) Match the retired Arch Linux ARM mirror by hostname during Mac updates (#24910)
- [1de8282](https://github.com/omacom/omarchy/commit/1de8282a16eb78cb564066b73101145d1c024a71) Keep the VM panel's cursor in place through a poll (#25256)
- [57f22c9](https://github.com/omacom/omarchy/commit/57f22c914be106d189ee9affaf07173cf4439ea1) Preserve literal transcript text in WebVTT subtitles (#25371)
- [3baba86](https://github.com/omacom/omarchy/commit/3baba861a86f8054aea628cbd19d58f3ccec3add) Update translations (#25779)
- [77e114b](https://github.com/omacom/omarchy/commit/77e114bdd15e75160c5987461eab2f4fc3720db5) Point Framework Secure Boot setup at deleting the PK, not Erase all (#24743)
- [6223039](https://github.com/omacom/omarchy/commit/6223039a0c05c3de8c3cad26b524c89b46bfe2b2) Fix data races in computer mail cache and test bridge (#25767)
- [9d031e4](https://github.com/omacom/omarchy/commit/9d031e45970e104e5b6fadb0263cabbd9347191f) Update translations (#25781)
- [74642c6](https://github.com/omacom/omarchy/commit/74642c6d5c50dc244474bcf2e74978c2343467a7) Update translations (#25785)
- [b2d88d9](https://github.com/omacom/omarchy/commit/b2d88d9650f18ad062062773a0e80ad41c6a23d7) Bypass dm-crypt workqueues on existing NVMe installs (#24423)
- [07e4847](https://github.com/omacom/omarchy/commit/07e484746c27c27e86f308e84c44dedceef1f924) Keep Claude open while you talk to Omi (#25780)
- [09262c0](https://github.com/omacom/omarchy/commit/09262c0498a6549be296b23e7f4961a696b0cd2d) Move boot sync, boot switch, LUKS/TPM2, and Secure Boot to Go (#24938)
- [765d05c](https://github.com/omacom/omarchy/commit/765d05c96c738a3e95f2737749fdb475b6c4b23d) Add a toggle for live dictation (#25788)
- [f696e55](https://github.com/omacom/omarchy/commit/f696e55b385a19f06ec7c31755a0b4ce7607346a) Update translations (#25791)
- [4565412](https://github.com/omacom/omarchy/commit/456541201c7d7da8d7c1f609bf65670be6a9328e) Show only Omi's effect, without words beside it (#25789)
- [af0efde](https://github.com/omacom/omarchy/commit/af0efdead1503255f62dd0bbbe529a543e59a67e) Let a theme's unlock and shutdown pictures move (#25773)
- [4722b01](https://github.com/omacom/omarchy/commit/4722b01fba6e581fdeafd6ed7a2532e6895d41a8) Update translations (#25797)
- [3bb4045](https://github.com/omacom/omarchy/commit/3bb4045950d5d7d476295912c3ee306acb59a776) Update translations (#25799)
- [7f12166](https://github.com/omacom/omarchy/commit/7f121664a7ddc1ca5fb11896b7a3d7d7ff79490d) Let themes give Omi their own effect (#25794)
- [0d6a2bc](https://github.com/omacom/omarchy/commit/0d6a2bc82b9c2289fbfa5cb4cd07d79c28aca93c) Update translations (#25801)
- [f6aa943](https://github.com/omacom/omarchy/commit/f6aa943914759303dd62ff91c9c845462f7fc343) Have live dictation off by default (#25796)
- [3413fac](https://github.com/omacom/omarchy/commit/3413fac9ce77a8b5585f101b45a1b8a34de4f30f) Update translations (#25812)
- [892783c](https://github.com/omacom/omarchy/commit/892783cb3a9e7b28fa094085f42421c303f34c35) End the tests' hidden Hyprland with a killed run (#25811)
- [34bcc27](https://github.com/omacom/omarchy/commit/34bcc27bee4298e3767ea56baff6152bb304a260) Gather dictation's settings under Setup > Dictation (#25813)
- [a47c6f6](https://github.com/omacom/omarchy/commit/a47c6f610af73f1320f66d589f47ddd45f1e8ce6) Update translations (#25820)
- [7069871](https://github.com/omacom/omarchy/commit/7069871c986485aa67fcce2c22fbc3f3dde4a9e6) Let a theme style the widgets on the user's own bar (#25816)
- [611b7ce](https://github.com/omacom/omarchy/commit/611b7cecdc3a79776d0b3e65c9bd9077bb24f09f) Redraw Omi's bars and orb (#25818)
- [048bf5a](https://github.com/omacom/omarchy/commit/048bf5aee78cd4f35097315ff0fc8137dd75b68b) Update translations (#25822)
- [3592a45](https://github.com/omacom/omarchy/commit/3592a454522c48d4b1f18565bd222bce54d9c110) HP OmniBook Ultra 14: enable eDP PSR2 (msm.psr_enabled=1) (#25815)
- [9306339](https://github.com/omacom/omarchy/commit/93063398379c01d5b9fa3e21bb6b31f39112235f) Explain Claude's two sign-ins as they happen (#25883)
- [cce27cc](https://github.com/omacom/omarchy/commit/cce27cc970072d4ce3c7fadcbd8b51e1b1cc5964) Update translations (#25908)
- [1d2e524](https://github.com/omacom/omarchy/commit/1d2e5248b2bf5d21181cdead98e6f73efde58594) Let dictation get the names in the focused window right (#25827)
- [82ab691](https://github.com/omacom/omarchy/commit/82ab691fd7cf7d4f282251b414093d6382c3b208) Update translations (#25944)
- [4164b6d](https://github.com/omacom/omarchy/commit/4164b6d5882efba7a34fc094cac3f72ec048e1b4) Install Superwhisper the first time it's used (#25938)
- [9779009](https://github.com/omacom/omarchy/commit/977900972f9012f07defde2331da6a39b492aa9d) Update translations (#25945)
- [7179d79](https://github.com/omacom/omarchy/commit/7179d79cde0703f586bbb883932c4b5f267f9a37) Add Bound as a default theme (#25940)
- [6b2641d](https://github.com/omacom/omarchy/commit/6b2641d917b68ac0c6de3092c03851b94d27dfa4) Update translations (#25947)
- [2de947f](https://github.com/omacom/omarchy/commit/2de947f82f97b83ac4ff55edd090ccfdfb886034) Put Bound's bar at the bottom (#25946)
- [d054cb8](https://github.com/omacom/omarchy/commit/d054cb8f9dec488eddff71b655afc709a7bac4b8) Stop boot switch and revert on invalid cmdline backup (#25917)
- [3cc0f04](https://github.com/omacom/omarchy/commit/3cc0f043e1fd0ef59e880fae7b4487ea3df1fddb) Run cryptsetup status under LC_ALL=C in luks_workqueue.py (#25941)
- [7317beb](https://github.com/omacom/omarchy/commit/7317beb18413a3a3a668f1743685c1e871a4d7d2) Ignore empty or blank Voice confirmation payloads (#25942)
- [f9b3963](https://github.com/omacom/omarchy/commit/f9b39636956e20291ab9c6a4cead118c9056b782) Keep unverified LUKS keyslots during TPM2 enroll and rotate (#25918)
- [3725310](https://github.com/omacom/omarchy/commit/3725310305a5663fbbbcfc47bfd5eae9cc68de23) Add the Giants theme (#25934)
- [a4d0bf9](https://github.com/omacom/omarchy/commit/a4d0bf90266bec41162d5336ed03434a68a6e33d) Update translations (#25950)
- [f24a5ff](https://github.com/omacom/omarchy/commit/f24a5ffeaec1083e9cb10aaa689ce425b33c6a9f) Keep Secure Boot previous kernel modules bootable across upgrades (#25921)
- [2da635d](https://github.com/omacom/omarchy/commit/2da635d4b025cf71a5752dd7231eb527595beb52) Let a theme put the dock in the bar, and do so in Bound (#25949)
- [a3d7bb0](https://github.com/omacom/omarchy/commit/a3d7bb05cda1f837904f19340841e32f82e8050b) Fix Go boot sync, switch, TPM2, and hook edge cases (#25939)
- [50148d6](https://github.com/omacom/omarchy/commit/50148d638f7c0296b5dd5787bdaa2b7b6592c420) Call Omi's looks Appearance > Omi (#25821)
- [b98646f](https://github.com/omacom/omarchy/commit/b98646fedd5307f4cdc42326f7bc269df3f97363) Update translations (#25951)
- [1a3a724](https://github.com/omacom/omarchy/commit/1a3a72474d9f375ccd178eacf877703e526ec68e) Show off the wallpaper in the Giants preview (#25953)
- [46d52fa](https://github.com/omacom/omarchy/commit/46d52fabb064939c38bf833352c371c31f946d42) Stop ARM package selection when the x86-only list cannot be read (#25412)
- [d5c9951](https://github.com/omacom/omarchy/commit/d5c99510250fee65f552ae574d21fa70b26b14b2) Preserve uki.conf when a Qualcomm device tree block is unfinished (#25422)
- [e5b9a55](https://github.com/omacom/omarchy/commit/e5b9a55bafc537648a66a2ad9cb4ea132db1b2fd) Preserve browser flags when Snapdragon video setup cannot read them (#25449)
- [eac31c1](https://github.com/omacom/omarchy/commit/eac31c1b84b2c0813c745f67ee9e9821c2fe80b9) Verify systemd-boot images during omarchy update before offering reboot (#25943)
- [deba451](https://github.com/omacom/omarchy/commit/deba4518e324725549f5be53cb806601edc17d2d) Load zram after restoring stashed previous-kernel modules (#25962)
- [e0d982e](https://github.com/omacom/omarchy/commit/e0d982ee8b61cc8bfafe9e1d2fa59569540fd779) Have every Omi voice say Omarchy as oh-mah-chee (#25964)
- [ae740ff](https://github.com/omacom/omarchy/commit/ae740ff854c4fc774b41644ca884433ca79ca0e9) Keep Wi-Fi rows and the passphrase prompt in place while scans come in (#24571)
- [045aa1b](https://github.com/omacom/omarchy/commit/045aa1b5eb28bf2b31ced8caa776730c8ae97c2c) Add a welcome tour of the desktop with Omi (#25965)
- [ca52f2b](https://github.com/omacom/omarchy/commit/ca52f2b4643337196279b219faa3cc170864103c) List omarchy tour in the help (#25972)
- [33bad82](https://github.com/omacom/omarchy/commit/33bad82dcbd5bd748a56c61ddb014e4baa0e5abd) Update translations (#25973)
- [340db6b](https://github.com/omacom/omarchy/commit/340db6b23ea46c6676f6b8dc34717b6eab6edc71) Make Bound's icons a set any theme can use (#25977)
- [191c2b5](https://github.com/omacom/omarchy/commit/191c2b5269575bca7fd6d33b5dcdd760d0ea85b2) Include qcom-va-driver in Snapdragon default packages (#25980)
- [66c87ae](https://github.com/omacom/omarchy/commit/66c87aec388377f797bdb1128fa18f7674d9632f) Add visible hotkeys for screencasts (#25976)
- [763a335](https://github.com/omacom/omarchy/commit/763a33507388b591ae28fbaaf1df9558c8cff9ae) Update translations (#25986)
- [d1d1735](https://github.com/omacom/omarchy/commit/d1d1735864c5306879298cfc4461e8ecde041c24) Update translations (#25987)
- [bc5dba3](https://github.com/omacom/omarchy/commit/bc5dba38bc0b80b5c6b941e175f01d691d21968d) Install packaged browsers directly from Omarchy repos (#23261)
- [546b07d](https://github.com/omacom/omarchy/commit/546b07df7bef77727d4bc9304d655d520f94e0fb) Update translations (#25991)
- [e95a03c](https://github.com/omacom/omarchy/commit/e95a03c9bd6ce960de55a81896b6c4135bd0aac7) Update translations (#26005)
- [b86d2df](https://github.com/omacom/omarchy/commit/b86d2df9df3971f312563c5c9c6552edde939dd4) Acer Swift Spin 14 AI (SFSP14-Q51T): boot, webcam, audio, and sleep setup (#25966)
- [91d1f93](https://github.com/omacom/omarchy/commit/91d1f93b45956d9c722c04488adf615d6a09c77c) Keep the voice test's notifications off the desktop (#25985)
- [0f93b15](https://github.com/omacom/omarchy/commit/0f93b159b4624c835269777e4c3726464ae4ba25) Let people add their own spoken commands to Omi (#25983)
- [ccd22d3](https://github.com/omacom/omarchy/commit/ccd22d368c31472ad45b08ae35388946a2177de4) Let the Claude Code service reconnect after a crash or power loss (#25957)
- [02d2ac6](https://github.com/omacom/omarchy/commit/02d2ac686cc3cf9e4839b9d568d94086baaa7cad) Enable Turbo permissions for the Antigravity remote-control service (#25793)
- [741639e](https://github.com/omacom/omarchy/commit/741639e8edb17fea822c11ca565c3f821722d7a3) Ramp up Neon Swarm and redraw the arena, ship and enemies (#24443)
- [e902707](https://github.com/omacom/omarchy/commit/e902707eaf16e3a6ef689d43d923bebb3721cd6b) Ignore wall-clock jumps in battery usage history (#24142)
- [9c30a04](https://github.com/omacom/omarchy/commit/9c30a0400c18e7dbcf2ff89afa816647917c50f3) Start XWayland lazily on first X11 client (#23553)
- [1bffebb](https://github.com/omacom/omarchy/commit/1bffebb3ecc64b4ba6b5c4cf18a55ebf80bff12b) Turn on WebRTC noise suppression for Omarchy Voice's mic (#22886)
- [2767fad](https://github.com/omacom/omarchy/commit/2767fadd160a48c10aa74418690f4d26a3f5db3d) Wake straight up from idle when passwordless login is on (#23511)
- [a863f07](https://github.com/omacom/omarchy/commit/a863f07893af4d1fb37889ed4bbe08eabd0c4bd7) Update translations (#26018)
- [11f7e1d](https://github.com/omacom/omarchy/commit/11f7e1daa2f48a66b61a839030b4cbdeb04804f7) Keep Omi's conversation in one saved Claude session (#26014)
- [d94589b](https://github.com/omacom/omarchy/commit/d94589b59dd269ce02166cb666a85fe3302c3da7) Dell XPS 13 9345: front camera relay and 4-speaker crossover tuning (#26015)
- [b94c08f](https://github.com/omacom/omarchy/commit/b94c08f243dc9364513d78be4e86b571c10d386c) Update translations (#26020)
- [dcd60db](https://github.com/omacom/omarchy/commit/dcd60db044bf9b67a01f044a3751afe0e3b5bedd) Keep Codex and Gemini open between Omi's questions (#26019)
- [3c2b491](https://github.com/omacom/omarchy/commit/3c2b491feca02bbb7112609b44f9326c01309abf) Update supported Snapdragon models in manual (#26022)
- [3008731](https://github.com/omacom/omarchy/commit/300873161e13791ae202c251f9228ad1a212b5dd) Update translations (#26023)
- [abc07cd](https://github.com/omacom/omarchy/commit/abc07cd206c873d04577cfed7f16fba32e8be1af) Update translations (#26025)
- [ed9dd1f](https://github.com/omacom/omarchy/commit/ed9dd1f7ed58b499132ee4df4b642fe8e3da3445) Keep what users lay over a stock theme.toml (#26021)
- [30888e0](https://github.com/omacom/omarchy/commit/30888e05f70eed66c561207bf613fbc6005c50f4) Update translations (#26027)
- [27e56f9](https://github.com/omacom/omarchy/commit/27e56f9f58af099fab542b051e166cf5d7f143c3) Resync every WallClock on wake, timezone change, and unlock (#26026)
- [42b69bd](https://github.com/omacom/omarchy/commit/42b69bd17e6975c73c4c7c67c9dcb09ef0ba8e90) Drop Voxtype, and leave it working for those who set it up their own way (#26032)
- [a5ff704](https://github.com/omacom/omarchy/commit/a5ff70448c7a0481b89f8b3e0070ba987bcbdc1e) Update translations (#26035)
- [3348f6f](https://github.com/omacom/omarchy/commit/3348f6fd768d1930dce529fe48a5ec2a462ea6b3) Add Lenovo IdeaPad Slim 5 15Q8Y11 hardware support (#26036)
- [867b61a](https://github.com/omacom/omarchy/commit/867b61a7ec6e7a011cf00cb73d5b0ffe18b71ccd) Update translations (#26071)
- [79f3a4a](https://github.com/omacom/omarchy/commit/79f3a4a32cc65881325a022ef0558289ddd72fb1) Add Snapdragon laptop compatibility and bring-up guide (#26070)
- [3ea055a](https://github.com/omacom/omarchy/commit/3ea055a040c9dc3ebec37f5dd8cba709b38cd486) Automatically resolve Go via mise when building dev Go cores (#26076)
- [a23bc0e](https://github.com/omacom/omarchy/commit/a23bc0e47a530e6d511cb1395da7d74c6edc51e9) Document 2011 13-inch MacBook Pro (A1278) in Mac support table
- [c2260c3](https://github.com/omacom/omarchy/commit/c2260c3ddd377a6a0566a7c8f0cd27c64b03207e) Install Muse web app without opening a terminal (#26083)
- [5c321fe](https://github.com/omacom/omarchy/commit/5c321fe1a0a931194e80bbe36603adfba7303093) Keep /tmp on disk instead of in memory (#24521)
- [e8e0d2d](https://github.com/omacom/omarchy/commit/e8e0d2dc7e97891cda859ba26b78a997b9540b13) Open the theme browser with an empty search and close it after an install (#26098)
- [9e57289](https://github.com/omacom/omarchy/commit/9e57289cee89ee7f92e47328183b7618981f6ff0) Mix downloadable fonts into the main font list (#26097)
- [8b3e21f](https://github.com/omacom/omarchy/commit/8b3e21fbdf68fca28f75512d18d93f09e4960230) Update translations (#26101)
- [9425e04](https://github.com/omacom/omarchy/commit/9425e04bdbbcf6c4e0f78f5125ff5548a1309a45) Stop offering Hex for dictation (#26063)
- [c5c0bf5](https://github.com/omacom/omarchy/commit/c5c0bf592927991f975a1651de3c78d9ce41ae75) Update translations (#26105)
- [994ddf7](https://github.com/omacom/omarchy/commit/994ddf7c8ccfbb893b6a1d1acc24979242b4b0ab) Have Omi greet you when you say nothing (#26099)
- [93643a3](https://github.com/omacom/omarchy/commit/93643a3d39a9c65ccc525402ff4a320133d3d76b) Update translations (#26109)
- [7cc07c0](https://github.com/omacom/omarchy/commit/7cc07c0209ada9b0cabef23ad8910e3f80521bde) Open the tour's apps as Omi names them (#26100)
- [74e6efe](https://github.com/omacom/omarchy/commit/74e6efe03ded960a986c792f31ee77b69ab01ad9) Add a Clippy effect for Omi, and use it in Omarchy 95 (#26103)
- [f0a9106](https://github.com/omacom/omarchy/commit/f0a9106f1bdfbe52f9ae150adb26a41dd5a28df6) Update translations (#26110)
- [fed4436](https://github.com/omacom/omarchy/commit/fed44368af3e6dc4c3dbb010aedf6d13a10361aa) Update translations (#26111)
- [3be3a61](https://github.com/omacom/omarchy/commit/3be3a61d7c8a4cf581d4d7d8fdee86f71c4933ba) Keep VM commands running when their monitor disconnects (#25759)
- [a218f04](https://github.com/omacom/omarchy/commit/a218f044b051a20b7022c5d33371ee0fc7d67f1d) Give Omi a command model that comes with Omarchy (#26102)
- [5416d77](https://github.com/omacom/omarchy/commit/5416d775eb5189c1ab6182e987cf9296035e034a) Update translations (#26114)
- [b59c597](https://github.com/omacom/omarchy/commit/b59c597d95f8bf060618ef7c5518aac128395e96) Give existing machines Omi's command model (#26112)
- [b78e970](https://github.com/omacom/omarchy/commit/b78e9704bfb5fbf9ba3d1e02e1aaf249cb0a212d) Add an Omi effect that puts a face on the Omarchy logo (#26113)
- [6f062cf](https://github.com/omacom/omarchy/commit/6f062cf0755a084afe8c2bfe597e7f560207b2ce) Update translations (#26118)
- [021345e](https://github.com/omacom/omarchy/commit/021345e3c0a838a54405ce6a12239236a1d4d9ff) Pause system-update, notification clock, keyboard layout, and VM polling while locked (#26038)
- [e7b3252](https://github.com/omacom/omarchy/commit/e7b3252e505c4eaf1d29081de67393843bad2721) Pick a full theme in Theme Studio with a switch instead of a checkbox (#26119)
- [1dba76e](https://github.com/omacom/omarchy/commit/1dba76eeedfa642565b3cbcd1a66459601796df3) Open Omi's conversation in a terminal with a double-click (#26129)
- [e7f703c](https://github.com/omacom/omarchy/commit/e7f703ca4d8ba83cec14e3a4107975647f522092) Keep Theme Studio's preview in view while you change the theme (#26130)
- [c33254e](https://github.com/omacom/omarchy/commit/c33254e497f2b088f3aa04c703881e6311235136) Keep a session program's STOPPING=1 from ending the session (#23492)
- [edc2f6f](https://github.com/omacom/omarchy/commit/edc2f6fb6872a4c698270ea4b6c271bd609b918e) Let the tour run with a window on a hidden workspace (#26134)
- [653ecc6](https://github.com/omacom/omarchy/commit/653ecc6c8631f418f19319177c40bd0998f5b738) Measure the alias dispatch test in processor time (#26122)
- [c713b35](https://github.com/omacom/omarchy/commit/c713b3509a99435f2c7660c12a798c5f26c40dee) Update translations (#26136)
- [05d494f](https://github.com/omacom/omarchy/commit/05d494f764fb564ce453b76a620f837c852ed929) Update translations (#26138)
- [aa3be03](https://github.com/omacom/omarchy/commit/aa3be0302ddd65a44ded6f51877370b555e0aae7) Share a computer, with your password saying who you are (#24764)
- [3bffed8](https://github.com/omacom/omarchy/commit/3bffed87f5cca1204ec7edf08c4d7e9c82163e70) Update translations (#26151)
- [ceabec8](https://github.com/omacom/omarchy/commit/ceabec84eafeb3dd6d1424b98ddbdc5000ab0cfc) Order the first-login notifications by importance (#26152)
- [d7b0822](https://github.com/omacom/omarchy/commit/d7b08224bad389297951b320ba7b6b2560b343d1) Avoid clipboard sensitive test pipe race (#23570)
- [b7817c7](https://github.com/omacom/omarchy/commit/b7817c76681dfe8440e03dec3d703d1b88aae926) Bind Copilot key to Omi instead of Omarchy menu (#26081)
- [675a50d](https://github.com/omacom/omarchy/commit/675a50d92064b0d43fa33229a2036b8c9b6f53a2) Update translations (#26158)
- [117c15e](https://github.com/omacom/omarchy/commit/117c15e8abf8ff0cc14af9081588a9c27c5c60f9) Update translations (#26159)
- [592d495](https://github.com/omacom/omarchy/commit/592d4952c09693532127b7b1e059f4748a4374ef) Don't offer or start Omi with less than 4GB of memory (#26157)
- [c1e238c](https://github.com/omacom/omarchy/commit/c1e238c9945fae84b78787d2130b9667684fbc85) Update translations (#26179)
- [381bccf](https://github.com/omacom/omarchy/commit/381bccffd27ffa099110e7ef86c0b56b2042d188) Keep other tests' Hyprland events out of the polling test (#26173)
- [76fc419](https://github.com/omacom/omarchy/commit/76fc4196f8ddcb5f5a00d7dbfd9f975a2d9eb1b6) Run Omi as an app, outside the desktop's protected memory (#26176)
- [fe6f1a8](https://github.com/omacom/omarchy/commit/fe6f1a83638ddc954657da6111ba2f40763d1bf8) Polish the Omi voice effect and its animation (#26155)
- [56eeccf](https://github.com/omacom/omarchy/commit/56eeccf8c138222c91bb659a1f102d16ad5d6788) Sign back in to a lone expired agent account instead of naming another (#26177)
- [2e426fc](https://github.com/omacom/omarchy/commit/2e426fcc3e10c3f90ad9396390b257f5f9f7d235) Don't count a dead mise shim as an installed agent CLI (#26184)
- [afb2f75](https://github.com/omacom/omarchy/commit/afb2f75f447d09c7bf945a39fdee55f97cb5dd2f) Manual updates after the rewrite (#21839)
- [cba39d5](https://github.com/omacom/omarchy/commit/cba39d5dc14156157235c8f5ae64f4c566aff2c1) Keep Omi's speech worker on fast physical cores (#25664)
- [ad24343](https://github.com/omacom/omarchy/commit/ad243436e944c062dc2ea7379179b10e7891c919) Keep Omi's glow in the theme's own colors (#26059)
- [50e8d4f](https://github.com/omacom/omarchy/commit/50e8d4fe7d3692df7366670444f34d80b834f05f) Keep joined letters together in spaced labels (#25661)
- [d0b8f43](https://github.com/omacom/omarchy/commit/d0b8f43b992d8ea300dc351b95acb02e465373d8) Keep a dollar sign in reminders, prompts and file names (#24225)
- [2c293ad](https://github.com/omacom/omarchy/commit/2c293ade8bf0e04428f783fa67f7fa1f434f5c90) Keep voice status readable when state or brain selection is empty (#24803)
- [6aaa2e3](https://github.com/omacom/omarchy/commit/6aaa2e37b9604e5547abdbe26217241c2792c59d) Show a command with many escapes at once when Omi asks about it (#25652)
- [faa29ae](https://github.com/omacom/omarchy/commit/faa29ae24ce5d59640fb8272a4f26159b0e63879) Resolve Voice launch requests against XDG apps and preserve URL targets (#24855)
- [7399871](https://github.com/omacom/omarchy/commit/7399871b1b97ad67e0a0aafaabb06c2daa2570ac) Keep speaking after a code fence closes in the same chunk (#25058)
- [2d4e9de](https://github.com/omacom/omarchy/commit/2d4e9dee00e43dd24ceb7d8a1a6cd76c250f70af) Encode Wikipedia titles as a single path segment in Voice (#25059)
- [6c394ff](https://github.com/omacom/omarchy/commit/6c394ffa2a3f765b3dfbdffb6ea6f6c5ef40dd11) Recognize German and Greek requests to start a new Omi conversation (#26087)
- [289195f](https://github.com/omacom/omarchy/commit/289195fdff65dc462f4b265c50e53bdd7bf4b997) Update translations (#26193)
- [0d1f111](https://github.com/omacom/omarchy/commit/0d1f111b69bc63e619d74c8036e7ccb5eebe306c) Open Grok Build's agents window rather than Grok Bot for Grok (#26186)
- [996132a](https://github.com/omacom/omarchy/commit/996132ae692888dd33a56469bf82e6b7b9754d73) Recognize systemd-networkd Ethernet in first-run and network bar panel (#26185)
- [7208690](https://github.com/omacom/omarchy/commit/7208690ac539da7d13a1b8beaa30889602b36773) Update translations (#26201)
- [8381aa7](https://github.com/omacom/omarchy/commit/8381aa75d21a16749e1e9b64239cbb376da66d15) Control media in Voice with the shell instead of playerctl (#23776)
- [6fc2d85](https://github.com/omacom/omarchy/commit/6fc2d85a6c24f2db9e1f16ec08417c85359612d1) Keep decimal precision in Voice arithmetic replies (#24918)
- [7bbd0d6](https://github.com/omacom/omarchy/commit/7bbd0d61ef09650ac7ee1862b2198e21a261f9a8) Use the same recognition language for Voice previews and final turns (#25077)
- [c333ae1](https://github.com/omacom/omarchy/commit/c333ae1dbbf51c9461e5aa79468a5af3eb20d3d4) Prefer the requested region when local Omi voices are equally ready (#25656)
- [343a11e](https://github.com/omacom/omarchy/commit/343a11ed2b3cf35311ae1f34fac2bc7d46c9c974) Keep the Omi tour from crashing on special and named workspaces (#25982)
- [6392e3c](https://github.com/omacom/omarchy/commit/6392e3c75e47d96179e6b87ed1c5b25667cac6cf) Fall back to /usr/share/omarchy when dev-linked checkout is unreachable (#26188)
- [da9395c](https://github.com/omacom/omarchy/commit/da9395cddccd4abd2df69a4ad9c392c9333730f0) Add full-screen Add User panel (#26187)
- [3340ccc](https://github.com/omacom/omarchy/commit/3340ccc388878f287c1b5b59b6a76cd5ed3b85b9) Update translations (#26203)
- [d35051a](https://github.com/omacom/omarchy/commit/d35051ae7e53e7d7461f69f1772e1fe9412a642d) Harden multi-user login screen isolation, handoff, and UX (#26189)
- [655b135](https://github.com/omacom/omarchy/commit/655b135fd15ff7cdd7dca7e68aae21f6b127df46) Update translations (#26204)
- [4053d49](https://github.com/omacom/omarchy/commit/4053d4963d18a0f1657d78196ee000d1cb95c5ac) Merge pull request #26085 from LeoLin990405/docs/mac-support-a1278-2011
- [088484a](https://github.com/omacom/omarchy/commit/088484af3d9669b5d64d06a357d91425c838a0ed) Update translations (#26244)
- [ad7e0e6](https://github.com/omacom/omarchy/commit/ad7e0e65f47f8ef4abf56f7ab29c1f2c1fc4f009) Keep Omi's ducking out of an app's saved volume (#24024)
- [439f78f](https://github.com/omacom/omarchy/commit/439f78fe67354dbb85274acfdd38d062f80aaee5) Stream voice replies past short opening sentences (#24486)
- [886dda3](https://github.com/omacom/omarchy/commit/886dda32634a2dd0724eb5dd0f2dcadf442e25ed) Recognize localized Voice stop phrases across transcription variants (#24881)
- [270bdff](https://github.com/omacom/omarchy/commit/270bdffd220e8571510e1eaad495a6ddf51a9fdd) Add omarchy debug hw audit/stress tool and Snapdragon soak-testing guide (#26281)
- [35f9980](https://github.com/omacom/omarchy/commit/35f99800559930708df2f9a229d66823b5921142) Reconcile restore journal image state across boot syncs (#25999)
- [cfedb66](https://github.com/omacom/omarchy/commit/cfedb6627883c6911fb113716140d0f0c81705ed) Install Grok Build and Grok Bot when the Grok agent is added (#26308)
- [88f96c1](https://github.com/omacom/omarchy/commit/88f96c1ed8b95dfa66947dde8517195dd4c5f17f) Let Omi answer with Grok (#26306)
- [4fa05ac](https://github.com/omacom/omarchy/commit/4fa05ac321ff902d3c2a5891ecb2ac1ca1e7c91d) Update translations (#26315)
- [329fd08](https://github.com/omacom/omarchy/commit/329fd08531f852247cadc2db6af82bb1f89f2672) Ensure dev updates have a boot core before upgrading kernels (#26302)
- [8258939](https://github.com/omacom/omarchy/commit/82589391c9cd18c10748b96df05eb21c1df26e63) Update translations (#26318)
- [3812063](https://github.com/omacom/omarchy/commit/3812063ffaddc0f7d17c6973f68ead60e3d81769) Skip SVG icon lookup for synthetic More entries in agents panel (#26312)
- [bc32544](https://github.com/omacom/omarchy/commit/bc3254405d59b7e902ef56164b37b4b1ba277b99) Update translations (#26320)
- [21f6612](https://github.com/omacom/omarchy/commit/21f66126fec7043a2d93c95b34cf8c0cee533767) Support desktop GUI apps in omarchy agent resume (#26311)
- [785675d](https://github.com/omacom/omarchy/commit/785675d9e447433718f4bf8745f110df296b0dc4) Show a theme's terminal font after another font was picked (#26300)
- [e9c6f6b](https://github.com/omacom/omarchy/commit/e9c6f6ba67e9aa669098147d39a138c05afc2c7b) Keep Voice audio detection working with localized pactl output (#25060)
- [3d83115](https://github.com/omacom/omarchy/commit/3d8311552fcb3db87d0504ddc6ccb548e80e29b3) Keep the signs in a sum or comparison Omi reads out (#25653)
- [378ee61](https://github.com/omacom/omarchy/commit/378ee61005af1cca0ba8da7db7f6c524b1e5e14a) Run your own Omi commands in every language (#26239)
- [bf431c1](https://github.com/omacom/omarchy/commit/bf431c1e54ad7554255f6542c9fa45a77fa29434) Stop Omi from treating arithmetic as a workspace number (#26247)
- [7cd9512](https://github.com/omacom/omarchy/commit/7cd951200523765b6a0f1c76786b5227e46b5d2c) Keep streaming Omi replies after empty SSE data events (#26250)
- [802ebac](https://github.com/omacom/omarchy/commit/802ebac18fd6e39e421be65f1679424c129974e3) Keep mixed-case HTTP schemes intact in Omi’s URL tool (#26261)
- [527adfa](https://github.com/omacom/omarchy/commit/527adfa51e41bdb4fd9b2582cb059049d86e6ac0) Handle non-finite volume and brightness arguments in Omi (#26265)
- [107db74](https://github.com/omacom/omarchy/commit/107db7444355e2989d31fe5751c89238122152fd) Let Voice follow a language change when notification delivery fails (#25513)
- [e829422](https://github.com/omacom/omarchy/commit/e829422982faeb875cf76904a3cc63dd2351e211) Start each scripted computer benchmark without replaying learned actions (#26149)
- [59d6ec0](https://github.com/omacom/omarchy/commit/59d6ec062bab034c7ab63d18bf16d8f161c27e76) Stop TestOrphans from failing on a busy machine (#25629)
- [e9d4eae](https://github.com/omacom/omarchy/commit/e9d4eae9adcb89679215971826dd3649ceacbc7b) Update translations (#26324)
- [b1dd113](https://github.com/omacom/omarchy/commit/b1dd1132dd98adf71a9bedb6950e4a8a25025986) Share OWE Wi-Fi networks by QR code (#25593)
- [b37c621](https://github.com/omacom/omarchy/commit/b37c6216872b77e6e10687f5951eae60043e4711) Accept computer requests at exactly 1 MiB with or without a newline (#25063)
- [0ac5d3f](https://github.com/omacom/omarchy/commit/0ac5d3fe36ccf8a415d4c55a0217c2b20cefba87) Don't start agy until Omi is asked a question (#26269)
- [11d02fa](https://github.com/omacom/omarchy/commit/11d02fa3b2c8cdc15b4469e8c2b43e5337d5edeb) Wait for a new tab to answer before sending it to a page (#26220)
- [8ab5505](https://github.com/omacom/omarchy/commit/8ab5505febf696661b59a79398c19d5795f8d5bc) Keep a confirmation link as the mail wrote it (#25576)
- [e9cfd4a](https://github.com/omacom/omarchy/commit/e9cfd4a129cbb873719733f8365371f37b0a9a22) Keep Voxtype for existing users during the Quattro upgrade (#14654)
- [07e254e](https://github.com/omacom/omarchy/commit/07e254e7ea94d35dcf4bef5c561575ed34c7ff6a) Turn off Hyprland's update and donation screens on the agent's desktop (#25810)
- [7dfb64b](https://github.com/omacom/omarchy/commit/7dfb64b63d94eca51e47cd9f4e7681d04db5cb1b) Add the Omarchy XP theme (#26326)
- [16e49d9](https://github.com/omacom/omarchy/commit/16e49d91ecf817efd178e6eded332b7d2dd95808) Isolate agent desktop AT-SPI runtime dir so it never clobbers host bus_0 (#25687)
- [f67a2e8](https://github.com/omacom/omarchy/commit/f67a2e859855456a9008b5ae4c1a6da00fddff74) Read mail from senders whose name lacks its quotes (#25577)
- [35f32a1](https://github.com/omacom/omarchy/commit/35f32a13b3f91a1fd0de4e05ef4f70ea870b37d1) Read version numbers with a v prefix consistently in Omi (#26254)
- [60cc37c](https://github.com/omacom/omarchy/commit/60cc37c140de262fef8def85bc4ecb53ae13edcd) Update translations (#26332)
- [7459387](https://github.com/omacom/omarchy/commit/745938775eef9cbcdd406a786fccbde090e11ce5) Add user removal and administrator role management (#26321)
- [7f680d9](https://github.com/omacom/omarchy/commit/7f680d92a18c5890aea9d1288bd67708e87318b2) Swap lingering release packages to -dev during dev updates (#26330)
- [7d5adaf](https://github.com/omacom/omarchy/commit/7d5adaf9187afa7287ed26c797a3694efbb9f92a) Update translations (#26333)
- [ed90598](https://github.com/omacom/omarchy/commit/ed90598991ead9aefc47a38b778fd323f56b52fb) Offer the desktop apps and the CLI after a first Claude or Grok sign-in (#26325)
- [6ab8066](https://github.com/omacom/omarchy/commit/6ab806640c737b952e5baeb1e98184072af6455d) Drop the omarchy.vm bar panel (#26350)
- [bf8b8af](https://github.com/omacom/omarchy/commit/bf8b8af2fc0aedba91ed0d1d6855e81548e2a84c) Make Omarchy XP's desktop icons open what people need (#26351)
- [2f7fa91](https://github.com/omacom/omarchy/commit/2f7fa917518e679efe38bca26bdd33d4b2353e8b) Update translations (#26352)
- [824efd2](https://github.com/omacom/omarchy/commit/824efd20e4a55dda5ec2e720d7137840e6cdbc29) Update translations (#26353)
- [eb864d1](https://github.com/omacom/omarchy/commit/eb864d128dcc8521ce4d00c82d97dd08c20055db) Write Omarchy XP's name in capitals (#26356)
- [ebf7b9b](https://github.com/omacom/omarchy/commit/ebf7b9b4c75c35faf5d7b963090da77f837d0bd1) Let apps on the agent's desktop use your keyring (#25814)
- [a8b1e69](https://github.com/omacom/omarchy/commit/a8b1e69502ed38836b40de19eebc82ce9903b236) Find Snapdragon CL5 by its PSCI suspend parameter in omarchy debug hw (#26293)
- [3f7a519](https://github.com/omacom/omarchy/commit/3f7a519810b7c54bf896a5e4936eeddba604cde4) Support UFS storage and MemorySleepMode=s2idle in omarchy debug hw (#26357)
- [03bbf18](https://github.com/omacom/omarchy/commit/03bbf18897ade0af918c45a23797274601bffe53) Fall back to sudo -n for omarchy-system reboot and shutdown (#26358)
- [de5e0c6](https://github.com/omacom/omarchy/commit/de5e0c642f8d4921c6d8b46e52d69d6f47c3ea48) Ship Aurora camera denoise by default on Apple Silicon (#17487)
- [51c14f9](https://github.com/omacom/omarchy/commit/51c14f9b1609bd11647747d9a3fda19459273eb7) Use pkexec for user role changes (#26346)
- [8d9d355](https://github.com/omacom/omarchy/commit/8d9d355920a1b18a831a16c451efc5ed004f3b8d) Update translations (#26389)
- [ff3dfb2](https://github.com/omacom/omarchy/commit/ff3dfb2760518aba2368d4cbf4938a8e9e0a8ba8) Warn against irqchip.gicv3_pseudo_nmi=1 on EL1/Gunyah Snapdragon laptops (#26388)
- [5d3f9ff](https://github.com/omacom/omarchy/commit/5d3f9ffa98a62e7b6a8106354e7a649e5bd4e40f) Declutter the People bar panel user list (#26390)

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
