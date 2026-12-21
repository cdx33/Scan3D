# Evidence and further reading

Checked 21 December 2026. The priorities, time targets, formulas for ranking views, thresholds and release sequence in this kit are design proposals. The references support underlying capabilities and research precedents.

## Codex and UX

- [Choosing models and effort in Codex](https://learn.chatgpt.com/docs/models) · model picker, CLI names, availability and effort tradeoffs.
- [Codex commands](https://learn.chatgpt.com/docs/developer-commands?surface=app) and [planning long tasks](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex) · plan versus implementation.
- [Codex changelog](https://learn.chatgpt.com/docs/changelog) and [CLI setup](https://learn.chatgpt.com/docs/codex/cli) · client versions change. Use the picker you actually see.
- [Using skills with Codex](https://learn.chatgpt.com/docs/build-skills) · optional selection and project scope.
- [Design with Intent](https://designwithintent.ai/#install), [skill catalogue](https://designwithintent.ai/skills/), [worked example](https://designwithintent.ai/how-to-use/) and [source repository](https://github.com/ghaida/intent) · design principles and working methods adapted in docs/UX.md.
- [Installer documentation](https://skills.sh/docs/cli) · optional external installer behaviour.
- [Apple AR design](https://developer.apple.com/design/human-interface-guidelines/augmented-reality) and [accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) · movement guidance, control sizes, accessible feedback and recovery.

## Native frameworks

- [Selecting the Xcode developer directory](https://developer.apple.com/documentation/xcode/configuring-command-line-tools-settings) · verify the actual active tools.
- [ARKit tracking](https://developer.apple.com/documentation/arkit/understanding-world-tracking) and [relocalisation](https://developer.apple.com/documentation/arkit/managing-session-life-cycle-and-tracking-quality) · movement, scene understanding and resume limitations.
- [RoomPlan availability](https://developer.apple.com/documentation/RoomPlan/RoomCaptureSession/isSupported) and [multi-room capture](https://developer.apple.com/documentation/roomplan/scanning-the-rooms-of-a-single-structure) · structure and supported hardware.
- [ARDepthData](https://developer.apple.com/documentation/arkit/ardepthdata) · depth and reading quality.
- [Foreground selection](https://developer.apple.com/documentation/vision/vngenerateforegroundinstancemaskrequest) · optional 2D subject assistance.
- [Photogrammetry requirements](https://developer.apple.com/documentation/realitykit/creating-3d-objects-from-photographs), [capture guidance](https://developer.apple.com/documentation/realitykit/capturing-photographs-for-realitykit-object-capture) and [area mode](https://developer.apple.com/videos/play/wwdc2024/10107/) · verify real capture and reconstruction support separately.
- [COLMAP geometry tutorial](https://colmap.github.io/tutorial.html) · multiple views and dense recovery as a reference. No library is preselected for embedding in iOS.
- [Audio measurement mode](https://developer.apple.com/documentation/avfaudio/avaudiosession/mode-swift.struct/measurement) and [TrueDepth](https://developer.apple.com/documentation/avfoundation/capturing-photos-with-depth) · available sensor interfaces, subject to device tests.

## Experimental precedents

- [BatMapper](https://zhoubinwy.github.io/pdf/batmapper.pdf) and [Luo et al.](https://pure.tudelft.nl/ws/portalfiles/portal/218893988/Indoor_Smartphone_SLAM_With_Acoustic_Echoes.pdf) · distinguish an individual range estimate from room geometry.
- [EchoCNN](https://www.cs.unc.edu/~wilson/EchoCNN/_IROS_22__AV_Depth_and_Material_using_Reflecting_Sounds.pdf) and [AV-Twin](https://arxiv.org/abs/2512.10778) · audio-visual research with limited tasks and specific hardware.
- [Stereo flash and no-flash photography](https://fokura.jp/publication/2022_ijcv_cao/) · a separate controlled pass merits testing.
- [iOS Wi-Fi APIs](https://developer.apple.com/documentation/technotes/tn3111-ios-wifi-api-overview), [Nearby Interaction](https://developer.apple.com/documentation/nearbyinteraction), [Wiffract](https://web.ece.ucsb.edu/~ymostofi/papers/PallaproluKoranyMostofi_MobiCom2022.pdf) and [mmNorm](https://www.mit.edu/~fadel/papers/mmNorm-paper.pdf) · separate phone APIs from external laboratory setups.
