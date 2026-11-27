# Cast-any · AnyCast Mirror

Ingyenes, reklám- és előfizetésmentes segédprogram AnyCast vevőkhöz.

## Webalkalmazás

A projekt gyökérkönyvtárában található PWA alap:
- `index.html` – magyar felület;
- `styles.css` – reszponzív sötét téma;
- `app.js` – lapváltás, helyi videóelőnézet, közvetlen videó-URL-lejátszás és beállítóoldal megnyitása;
- `manifest.webmanifest`, `sw.js` – PWA telepíthetőség és alap offline gyorsítótár.

A webapp jelenlegi változata még **nem küld DLNA-videót az AnyCastról**, és nem indít teljes képernyőtükrözést. A böngészők biztonsági okokból nem adnak teljes körű SSDP/UPnP hálózati hozzáférést, a Miracast rendszerfunkció. A felület nem színlel csatlakozást.

## Android APK – tervezett következő modul

A natív Android-változat szükséges a megbízható DLNA eszközkereséshez és SOAP AVTransport vezérléshez. A következő fejlesztési lépések:
1. SSDP M-SEARCH és UPnP MediaRenderer leírások feldolgozása.
2. AVTransport SOAP: SetAVTransportURI, Play, Pause, Stop.
3. Hangerő-szabályozás RenderingControl-lal, ha a vevő támogatja.
4. Elérhető HTTP videó-URL átadása a vevőnek.
5. Helyi fájlhoz ideiglenes HTTP kiszolgáló és URI jogosultságkezelés.
6. Foreground service és szükség esetén PARTIAL_WAKE_LOCK a kapcsolat életben tartásához.

A tablet kijelzője csak akkor kapcsolható ki úgy, hogy a videó tovább fusson, ha az AnyCast önállóan, közvetlenül tölti le és játssza le a médiát. A Miracast teljes képernyőtükrözés kikapcsolt kijelzővel nem ígérhető.

## Tesztelendő eszköz

- AnyCast SSID: `Anycast-62F3`
- Beállítóoldal a felhasználó képernyőképe alapján: `http://192.168.64.10`
- Kijelzett firmware: `MZ 3.8.0 W11RF0.1`

Ezek a paraméterek csak a felhasználó konkrét vevőjén tesztelendők; más AnyCast klónok eltérhetnek.

## Webapp futtatása

GitHub Pages bekapcsolása: Repository → Settings → Pages → Deploy from a branch → main → /(root). Alternatívaként bármely statikus HTTPS tárhely használható. PWA telepítéshez HTTPS szükséges.

## Biztonság és adatvédelem

A jelenlegi webes alap nem tölt fel fájlt, nem kér fiókot, és nincs fizetés vagy analitika. Kizárólag saját, megbízható hálózaton próbálj helyi DLNA-eszközökhöz csatlakozni. Ismeretlen videó-URL-eket csak megbízható forrásból használj.

## Állapot

- [x] Első webes PWA felület
- [x] Helyi videóelőnézet és közvetlen URL-lejátszás a böngészőben
- [x] AnyCast csatlakozási útmutató
- [ ] Natív Android SSDP/UPnP kliens
- [ ] DLNA AVTransport vezérlés
- [ ] Helyi média HTTP-kiszolgálás
- [ ] APK build és fizikai eszközteszt
