# KAFF nyelvi csomagok

A KAFF Android app innen tölti le a nyelvi csomagot, külön app frissítés nélkül.

- Fájl: `<nyelvkód>.json`, például `en.json`
- Formátum: `{"version": 1, "language": "en", "strings": {"Magyar szöveg": "Translation"}}`
- A kulcs pontosan a magyar szöveg az appban, az érték a fordítás
- Ami nincs a fájlban, az magyarul marad
- Fordítás javításakor emeld a `version` számot, és töltsd fel a `main` ágra
- Az app induláskor és a Beállítások, Megjelenés, "Nyelvi csomag frissítése" gombra tölti le
- A tároló nyilvános kell legyen, mert az app hitelesítés nélkül olvassa a nyers fájlt
