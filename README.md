# Arc Alternatives Register

An open register of browsers built to carry on from [Arc](https://arc.net), which stopped working on 22 December 2026. It lists <!-- count -->81<!-- /count --> browsers, with the facts anyone can check: engine, platforms, licence, status, website and source code.

It records facts, not opinions. There are no scores or rankings here. Sites that compare browsers can build their own on top of it.

## Use the data

- [`browsers.csv`](browsers.csv) opens as a searchable table on GitHub, or in any spreadsheet.
- [`browsers.json`](browsers.json) is the same list for code.
- [`data/browsers/`](data/browsers) has one file per browser. That's the source, and the two files above are built from it.
- [`data/leads.json`](data/leads.json) lists browsers seen elsewhere that haven't been checked yet.

The data is in the public domain ([CC0 1.0](LICENSE-DATA.md)). Use it for anything, no credit needed, though a link back helps others find it.

## Add or correct a browser

Open a pull request that adds or edits one file in `data/browsers/`. Every value needs a public source, listed in `sources`. [CONTRIBUTING.md](CONTRIBUTING.md) explains each field. A check runs on every pull request and says what to fix.

Not sure, or no time for a pull request? [Open an issue](../../issues/new/choose) instead.

## The register

<!-- table:start -->
| Browser | Engine | Platforms | Licence | Status | Website | Source code |
| --- | --- | --- | --- | --- | --- | --- |
| Acira | Chromium (Electron) | Windows, macOS, Linux | AGPL-3.0 | active | [acirabrowser.com](https://acirabrowser.com/) | [Acira-dev/AciraBrowser](https://github.com/Acira-dev/AciraBrowser) |
| Arbalete | Chromium 156 (CEF 156.0.7, with proprietary codecs) | macOS | MPL-2.0 | active | [arbalete.co](https://arbalete.co/) | [amenophis/arbalete](https://github.com/amenophis/arbalete) |
| Arc Reborn | Chromium (CEF) | macOS | MPL-2.0 | active | [arc-reborn.com](https://www.arc-reborn.com/) | [tiff75009/arcreborn](https://github.com/tiff75009/arcreborn) |
| Arcium | Chromium (fork) | macOS | GPL-3.0 | active |  | [dr-baker/Arcium-macOS](https://github.com/dr-baker/Arcium-macOS) |
| Ardia | Chromium + WebKit | macOS | GPL-3.0 | active | [ardia.dev](https://ardia.dev/) | [ardia-browser/ardia](https://github.com/ardia-browser/ardia) |
| Argus | WebKit (unconfirmed) | Not stated | Proprietary | unknown | [argusbrowser.io](https://argusbrowser.io/) |  |
| Arko | Chromium, with a native interface in Rust and GPUI | macOS, Windows, Linux, iOS, Android | GPL-3.0 | active | [mistbreak.github.io/arko](https://mistbreak.github.io/arko/) | [MistBreak/arko](https://github.com/MistBreak/arko) |
| Arx | Chromium (fork) | macOS | GPL-3.0 | active | [arxbrowser.net](https://arxbrowser.net/) | [capturecontext/arx-browser](https://github.com/capturecontext/arx-browser) |
| Aside | Chromium (fork) | Windows, macOS | Proprietary | active | [aside.com](https://aside.com/) |  |
| Astraia | Chromium | macOS, iOS, Windows, Android | Proprietary | active | [astraia-browser.com](https://astraia-browser.com/) |  |
| Bay | Chromium 154 (CEF 8037, ungoogled patches) with WebKit for streaming sites | macOS, Windows, Linux | Apache-2.0 | active | [baybrowser.in](https://baybrowser.in/) | [krishkalaria12/bay](https://github.com/krishkalaria12/bay) |
| Blanc | Chromium (Electron) | Windows, macOS, Linux, iOS | MIT | active | [blanc.day](https://blanc.day/) | [bnfy/blanc](https://github.com/bnfy/blanc) |
| brow | Chromium (fork), built on Helium | macOS | GPL-3.0 | active | [brow-app.github.io](https://brow-app.github.io/) | [brow-app/brow](https://github.com/brow-app/brow) |
| camber | Chromium (Electron) | Windows, macOS, Linux | GPL-3.0 | active | [yuvrajangadsingh.com/camber](https://www.yuvrajangadsingh.com/camber) | [yuvrajangadsingh/camber](https://github.com/yuvrajangadsingh/camber) |
| Clair Browser | Chromium (ungoogled-chromium), with a native Swift and AppKit interface | macOS | GPL-3.0 | active | [clairbrowser.com](https://clairbrowser.com/) | [clairbrowser/clair](https://github.com/clairbrowser/clair) |
| Click | WebKit | macOS | Unknown | unknown | [clickbrowser.app](https://clickbrowser.app/) |  |
| Compass | Chromium 157 (full Chromium fork) | macOS, Windows, Linux, iOS, Android | BSD-3-Clause | active | [compassbrowser.org](https://compassbrowser.org/) | [Compass-Browser/Compass](https://github.com/Compass-Browser/Compass) |
| Covenant | Gecko (Firefox ESR) on desktop, GeckoView on Android, WebKit on iOS | macOS, Windows, Linux, iOS, Android | Proprietary | active | [covenantbrowser.com](https://covenantbrowser.com/) |  |
| Cra | Chromium (CEF) | macOS, iOS | MIT | active | [crabrowser.app](https://crabrowser.app/) | [VictorKildahl/cra](https://github.com/VictorKildahl/cra) |
| Crescent Browser | Chromium (fork) on macOS, WebKit on iOS and iPadOS | macOS, iOS, Windows, Linux, Android | MIT | active | [crescentbrowser.com](https://crescentbrowser.com/) | [Crescent-Browser/crescent-browser](https://github.com/Crescent-Browser/crescent-browser) |
| Crest | Chromium + WebKit | macOS, iOS | MPL-2.0 | active | [crestbrowser.com](https://crestbrowser.com/) | [crest-browser/Crest](https://github.com/crest-browser/Crest) |
| Darni | Chromium (fork) | macOS | Apache-2.0 | active | [darni.imara.ae](https://darni.imara.ae/) | [judioo/darni](https://github.com/judioo/darni) |
| Dew | WebKit + Chromium, side by side | macOS, Windows, Linux | Proprietary | active | [dewbrowser.com](https://www.dewbrowser.com/) |  |
| Dia | Chromium | Windows, macOS | Proprietary | active | [diabrowser.com](https://www.diabrowser.com/) |  |
| Faro | Chromium on macOS, WebKit on iPhone and iPad | macOS, iOS | Unknown | active | [intrapixel.com/faro](https://intrapixel.com/faro/) |  |
| Firn | WebKit | macOS, iOS | Unknown | active | [firnbrowser.com](https://firnbrowser.com/) |  |
| Flecha | Chromium (fork) | macOS | MIT | active | [flecha.dev](https://flecha.dev/) | [lucianodiisouza/flecha-browser](https://github.com/lucianodiisouza/flecha-browser) |
| Flux | Chromium (fork) | macOS | MPL-2.0 | active | [flux-browser.com](https://flux-browser.com/) | [steeven-th/flux](https://github.com/steeven-th/flux) |
| Halo | Chromium (fork) | macOS | Proprietary | active | [oxyism.com](https://oxyism.com/) |  |
| Helium | Chromium (fork) | Windows, macOS, Linux | GPL-3.0 | active | [helium.computer](https://helium.computer/) | [imputnet/helium](https://github.com/imputnet/helium) |
| ilo | Chromium 157 (ungoogled-chromium), with WebKit for protected video on Mac | macOS, Windows, Linux | GPL-3.0-or-later | active | [ilobrowser.com](https://ilobrowser.com/) | [MartinPTielemans/ilo](https://github.com/MartinPTielemans/ilo) |
| Keystone | Chromium (CEF) | macOS | MPL-2.0 | active |  | [insacc/keystone](https://github.com/insacc/keystone) |
| Lake | WebKit (iOS) | iOS | Unknown | active | [browselake.com](https://browselake.com/) |  |
| Lar | Unknown | iOS | Unknown | active |  |  |
| Lilo | WebKit | macOS | MIT | unknown | [getlilo.app](https://getlilo.app/) | [Alexays/Lilo](https://github.com/Alexays/Lilo) |
| Magnetite | Chromium (CEF) | Windows, macOS, Linux | EUPL-1.2 | active | [magnetitebrowser.org](https://magnetitebrowser.org/) | [magnetite-browser/magnetite](https://github.com/magnetite-browser/magnetite) |
| Melon | Chromium (ungoogled-chromium) with a native Swift and AppKit interface on macOS, WebKit on iPhone | macOS, iOS | Apache-2.0 | active | [melon.surf](https://melon.surf) | [ybouane/melon](https://github.com/ybouane/melon) |
| Meridian | Chromium (fork) | Windows, macOS | MIT | active | [meridianbrowser.app](https://meridianbrowser.app) | [Undermove/meridian-browser](https://github.com/Undermove/meridian-browser) |
| Mise | Chromium (Electron) | Windows, macOS, Linux | GPL-3.0 | active | [rakosn1cek.github.io/Mise-browser](https://rakosn1cek.github.io/Mise-browser) | [Rakosn1cek/Mise-browser](https://github.com/Rakosn1cek/Mise-browser) |
| Murshid | Chromium (Electron) | macOS, Windows, Linux | GPL-3.0-or-later | active | [murshid.one](https://murshid.one/) | [webbrain-one/webbrain/tree/main/apps/murshid](https://github.com/webbrain-one/webbrain/tree/main/apps/murshid) |
| myArc | Chromium on macOS and Linux, WebKit on iPadOS | macOS, Linux, iOS, Windows | GPL-3.0 | active | [myarc.dev](https://myarc.dev/) | [bitbonsai/myarc](https://github.com/bitbonsai/myarc) |
| Nez | Chromium (ungoogled-chromium) | Windows | Unknown | active | [nezbrowser.com](https://nezbrowser.com/) |  |
| Nook | WebKit | macOS | GPL-3.0 | unknown | [browsewithnook.com](https://browsewithnook.com/) | [nook-browser/Nook](https://github.com/nook-browser/Nook) |
| Nova Browser | Chromium on Mac (per its maker on Reddit), WebKit on iPhone and iPad | iOS, macOS, Windows, Linux, Android | Unknown | active | [browser.novaai.surf](https://browser.novaai.surf/) |  |
| Open Arc | Chromium (Electron) | macOS, Windows, Linux | MIT | active | [jaskirat1616.github.io/open-arc](https://jaskirat1616.github.io/open-arc/) | [jaskirat1616/open-arc](https://github.com/jaskirat1616/open-arc) |
| OpenArch | Chromium 158 (Chrome's own framework, CEF dropped in 0.4.0), WebKit for DRM streaming | macOS, iOS | MIT | active | [openarch.app](https://openarch.app/) | [dpfaffenbauer/OpenArch](https://github.com/dpfaffenbauer/OpenArch) |
| Ora | WebKit | macOS | GPL-3.0 | unknown |  | [the-ora/browser](https://github.com/the-ora/browser) |
| Oriel | Chromium (Electron) | Windows | MIT | active | [oriel.charstudio.app](https://oriel.charstudio.app) | [carpaaaaa/oriel](https://github.com/carpaaaaa/oriel) |
| Orion | WebKit | macOS, iOS | Proprietary | unknown | [orionbrowser.com](https://orionbrowser.com/) |  |
| Ortix | WebKit | macOS | Proprietary | unknown | [systembionic.com/ortix](https://systembionic.com/ortix) |  |
| Phi | Chromium (fork) | Windows, macOS | Apache-2.0 | active | [phibrowser.com](https://phibrowser.com/) | [phibrowser/phibrowser-mac](https://github.com/phibrowser/phibrowser-mac) |
| Pi | Chromium (fork), built on Cra | macOS | MIT | active | [pi-browser.chrisss.me](https://pi-browser.chrisss.me/) | [ChrisCoder9000/pi-for-mac](https://github.com/ChrisCoder9000/pi-for-mac) |
| Plop | Unknown | iOS, macOS | Unknown | active | [plopbrowser.com](https://plopbrowser.com/) |  |
| Point | WebKit | macOS | Unknown | unknown | [baculinivan-web.github.io/point-browser-landing](https://baculinivan-web.github.io/point-browser-landing/) | [baculinivan-web/Point](https://github.com/baculinivan-web/Point) |
| Polar | Chromium | Windows, macOS | Unknown | active | [polarbrowser.com](https://polarbrowser.com/) |  |
| Portelon | Unknown | macOS, Windows, Linux | Unknown | active | [portelon.com](https://portelon.com/) |  |
| Project B | Chromium content layer, unpatched | macOS, Android, Linux | MIT | active | [projectb.debkosh.com](https://projectb.debkosh.com/) | [debkosh/project-b](https://github.com/debkosh/project-b) |
| Quicksilver | Chromium (Electron) on Windows and macOS, WebKit (WebKitGTK) on Linux | Windows, macOS, Linux | Unknown | active | [mercprojects.github.io/quicksilver](https://mercprojects.github.io/quicksilver/) | [MercProjects/Quicksilver](https://github.com/MercProjects/Quicksilver) |
| Quo | WebKit | macOS, iOS | MIT | unknown | [quobrowser.com](https://quobrowser.com/) | [razegrowth/Quo](https://github.com/razegrowth/Quo) |
| Refrax | WebKit (WKWebView) with a Chromium 155 option (ungoogled-chromium) | macOS | GPL-3.0 | active | [kagerou.glass/refrax](https://kagerou.glass/refrax/) | [kageroumado/refrax-browser](https://github.com/kageroumado/refrax-browser) |
| Sailfish | Chromium (fork) | macOS, iOS | Apache-2.0 | active | [sail.fish](https://www.sail.fish/) | [SailfishBrowser/macOS](https://github.com/SailfishBrowser/macOS) |
| Search | WebKit | macOS, iOS | MIT | unknown | [searchbrowser.app](https://searchbrowser.app/) | [driceroland/Search](https://github.com/driceroland/Search) |
| SigmaOS | WebKit | macOS | Proprietary | unknown | [sigmaos.com](https://sigmaos.com/) |  |
| Stedding | Chromium (fork) | Windows, macOS | BSD-3-Clause | active | [stedding.dev](https://stedding.dev/) | [ysalitrynskyi/stedding-browser](https://github.com/ysalitrynskyi/stedding-browser) |
| Surf | Chromium (Electron) | Windows, macOS, Linux | Apache-2.0 | active | [deta.surf](https://deta.surf/) | [deta/surf](https://github.com/deta/surf) |
| Swell | Firefox (Gecko) | macOS, Linux | MPL-2.0 | unknown | [ivantacca.github.io/swell](https://ivantacca.github.io/swell/) | [ivantacca/swell](https://github.com/ivantacca/swell) |
| Tangent | Chromium (fork) | Not stated | Unknown | unknown | [tangent.place](https://tangent.place/) |  |
| Tarn | WebKit, Chromium | macOS, Windows, Linux, iOS, Android | GPL-3.0 | active | [tarnbrowser.com](https://tarnbrowser.com/) | [Quavon-dev/tarn-browser](https://github.com/Quavon-dev/tarn-browser) |
| Trailboard | Chromium (CEF), Rust | Linux | Apache-2.0 | active | [ayushkr2003.github.io/trailboard](https://ayushkr2003.github.io/trailboard/) | [AyushKr2003/trailboard](https://github.com/AyushKr2003/trailboard) |
| Vane | WebKit | macOS | MIT | unknown | [vane.so](https://vane.so/) | [notnaki/vane](https://github.com/notnaki/vane) |
| Vimma | Firefox (Gecko) | Linux, macOS | MPL-2.0 | active | [vimma.dev](https://vimma.dev) | [vimma-browser/vimma](https://github.com/vimma-browser/vimma) |
| Viola | Chromium | Windows, macOS, Linux, iOS, Android | Unknown | active | [violabrowser.com](https://violabrowser.com/) |  |
| Wren | Chromium 158 (Wren Runtime 0.6.1, a native wrapper, not Electron) | macOS | MPL-2.0 | active | [wrenbrowser.com](https://wrenbrowser.com/) | [MultiboxLabs/wren-browser](https://github.com/MultiboxLabs/wren-browser) |
| Xelium | Chromium (fork) | macOS | GPL-3.0 | active |  | [minervanet/xelium-macos](https://github.com/minervanet/xelium-macos) |
| Yab | WebKit + Chromium | macOS, iOS, Android | Apache-2.0 | active | [yetanotherbrowser.com](https://yetanotherbrowser.com/) | [yetanotherbrowser/yab](https://github.com/yetanotherbrowser/yab) |
| Yalqen | Chromium (Electron) | macOS, Windows, Linux | MIT | active | [yalqen.com](https://yalqen.com/) | [YSamed/yalqen](https://github.com/YSamed/yalqen) |
| YARC | Chromium (Electron) | Windows, macOS, Linux | GPL-3.0 | active | [yenebeb.nl/yarc](https://yenebeb.nl/yarc) | [yenebeb/yarc](https://github.com/yenebeb/yarc) |
| Zen | Firefox (Gecko) | Windows, macOS, Linux | MPL-2.0 | unknown | [zen-browser.app](https://zen-browser.app/) | [zen-browser/desktop](https://github.com/zen-browser/desktop) |
| Zephium | WebKit (macOS) + Chromium (Windows) | Windows, macOS | MPL-2.0 | unknown | [zephium.app](https://zephium.app) | [zephium-browser/Zephium](https://github.com/zephium-browser/Zephium) |
| Zepper | Chromium (Electron) | macOS, Linux | GPL-3.0 | active | [mrdsa.dev/zepper](https://mrdsa.dev/zepper) | [imdewan/zepper-browser](https://github.com/imdewan/zepper-browser) |
| Zigzag | WebKit | macOS | Apache-2.0 | unknown | [zigzagbrowser.com](https://zigzagbrowser.com/) | [ZigaoWang/zigzag](https://github.com/ZigaoWang/zigzag) |
<!-- table:end -->

## Where it started

The first entries came from [awesome-arc-alternatives](https://github.com/igorsyrbu/awesome-arc-alternatives) (CC0). Browsers found on other lists go into `data/leads.json` until someone checks them against their own website or repository.

## Who keeps it

It's maintained by people who make [Darni](https://github.com/judioo/darni), one of the browsers listed. Darni is held to the same rules as every other entry, and anyone can correct it.

"Arc" is a trademark of The Browser Company of New York, Inc. This register isn't affiliated with or endorsed by The Browser Company.
