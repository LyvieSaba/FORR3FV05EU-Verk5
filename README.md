# FORR3FV05EU-Verk5 — Winter Drive

## Verkefnalýsing
Winter Drive er **stýripinni í síma** fyrir einfaldan 3D bílaleik í tölvu. Leikurinn er gerður með **Three.js** og birtist á tölvuskjá, en leikmaður stýrir bílnum með **snertistýringu** í símanum. Sími og tölva tengjast beint með **PeerJS** (WebRTC) með því að skanna QR-kóða eða slá inn fjögurra stafa kóða.

Leikmaður keyrir um lítinn vetrarbæ með litríkum húsum og snjókomu og getur driftað með handbremsunni. Leikurinn sendir hraða bílsins aftur í símann svo hann birtist á stýripinnanum í rauntíma.

## Leiðbeiningar

### Tenging
1. Opnaðu leikinn í tölvu. Upphafsskjár sýnir QR-kóða og fjögurra stafa kóða.
2. Skannaðu QR-kóðann með myndavél símans, **eða** opnaðu stýripinnann í símanum og sláðu inn kóðann.
3. Snúðu símanum á hlið og ýttu á fullskjáshnappinn efst til hægri.


### Stýripinni
| Aðgerð | Snerting |
|---|---|
| Beygja | Halda inni ◀ eða ▶ |
| Bensín | Halda inni BENSÍN |
| Bremsa / bakka | Halda inni BREMSA (bakkar ef bíllinn er stopp) |
| Drift | Halda inni HANDBREMSU og beygja á ferð (yfir ~30 km/klst) |
| Fullskjár | Hnappur efst til hægri |

## Skjáir

### Sími
| Skjár | Lýsing |
|---|---|
| Tenging | Fjórir kóðareitir, kassarnir hristast ef kóðinn er rangur |
| Akstur | Stýrihnappar, bensín, bremsa, handbremsa og hraði |
| Tenging rofin | Birtist ef samband slitnar, með „Tengjast aftur“ og „Nýr kóði“ |

### Tölva
| Skjár | Lýsing |
|---|---|
| Upphafsskjár | QR-kóði og kóði á korti ofan á leiknum |
| Leikur | Stika efst með stöðu tengingar og hraða |

## Tæknileg útfærsla

### Viðmót (SVG)
- Stýripinninn er teiknaður með **SVG** (`viewBox`) og skalast að öllum skjástærðum
- Stýrihnappar vinstra megin, pedalar og handbremsa hægra megin, litir með gradients
- Hnappar lýsast upp þegar ýtt er á þá
- Hraði bílsins birtist efst á símanum

### Kvikun (anime.js)
- Hnappar minnka þegar ýtt er á þá og skoppa til baka þegar sleppt er (`outElastic`)
- Hnapparnir skjótast inn hver á eftir öðrum þegar síðan opnast (`stagger`)
- Kóðareitir hristast ef kóðinn er rangur
- Tengiskjár rennur burt þegar tenging næst
- „Tenging rofin“ skjár birtist með skoppandi titli

### Snertistýring
- **Pointer Events með multi-touch:** hver fingur er rakinn eftir `pointerId`
- Bara einn fingur á hvern hnapp – aukafingrum er sleppt
- **Tímalengd snertingar:** beygjan eykst smám saman (~0,25 sek í botn)
- `touch-action: none`, `setPointerCapture`, `pointercancel` og `lostpointercapture` koma í veg fyrir að vafrinn trufli eða að bensín festist inni
- Langt ýtt opnar ekki valmynd vafrans (`contextmenu` og `touchstart` stöðvuð)
- Allir hnappar sleppast ef tenging rofnar eða farið er úr vafranum (`visibilitychange`)
- Fullskjár og lárétt staða (`requestFullscreen`, `screen.orientation.lock`)

### Tenging og ástand
- Síminn sendir `{ steer, gas, brake, handbrake }` ~30 sinnum á sekúndu
- Leikurinn sendir hraðann til baka 10 sinnum á sekúndu
- Villumeðhöndlun: rangur kóði, leikur finnst ekki, rofin tenging (bíllinn stoppar) og tenging aftur við PeerJS þjóninn


### Leikurinn (Three.js)
- Vetrarbær: snjór, vegir í rúðuneti og litrík hús með snjó á þakinu
- Þoka og snjókoma (2000 punktar sem fylgja bílnum)
- Bíll úr einföldum formum með ljósum og dekkjum sem snúast eftir hraða
- Bensín, bremsa, bakkgír og handbremsa
- **Drift:** handbremsa + beygja á ferð lætur bílinn beygja meira og snúast til hliðar á meðan hann rennur
- Myndavél fylgir bílnum

## Heimildir og söfn
| Heimild | Notkun |
|---|---|
| [Three.js](https://threejs.org/) | 3D leikurinn |
| [PeerJS](https://peerjs.com/) | Tenging síma og tölvu |
| [anime.js](https://animejs.com/) | Kvikun í stýripinnanum |
| [qrcodejs](https://github.com/davidshimjs/qrcodejs) | QR-kóði |
| [MDN — Pointer Events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) | Snertistýring |
## Útkoman
