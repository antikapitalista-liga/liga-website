# Projektútmutató

- Astro-projekt: kövesd a meglévő komponenseket, stílusokat és tartalmi forrásokat; a fejlesztői szerver és az Astro-dokumentáció útmutatása az `AGENTS.md` fájlban található.
- Minden, tartalmi célból beillesztett képnél legyen kényelmes térköz a kép fölött és alatt, vékony keret a bal oldali sötétebb színnel, valamint körben egy szélesebb belső keretsáv a középső tartalmi oszlop alapszínével; a színeket az oldal aktív témájához igazítsd.
- Minden új, felhasználó által feltöltött, weboldali tartalomként használt képre publikálás előtt illeszd rá a `public/antikapitalista_liga_qr_transparent.png` QR-jelet. Az eredeti feltöltött fájlt hagyd változatlanul, az átfedéssel külön képfájlt készíts.
- A QR-jelet arányosan, visszafogott, de beolvasható méretre kicsinyítsd (a kép szélességének kb. 15–20%-ára). Alapesetben a jobb alsó sarok közelébe tedd kis margóval; ha fontos tartalmat takarna, helyezd másik sarokba.
- Őrizd meg az átlátszóságot és ügyelj a kellő kontrasztra; csak ha a háttér miatt nem olvasható, használj diszkrét kontrasztos hátteret. Magára a QR-jelre ne illessz QR-t.
- A weboldalon megjelenő szöveget semmilyen módon ne módosítsd a felhasználó kifejezett, arra vonatkozó felkérése nélkül; ez a helyesírási, nyelvhelyességi és formázási javításokra is vonatkozik.
- Az oldalak HTML-struktúrájának és egyéb kódjának minden szerkesztésekor külön kérés nélkül írj kommenteket arról, hogy az adott kód mit, hol és hogyan csinál.
- Őrizd meg a már meglévő, más által végzett módosításokat, beleértve a staged és mentetlen változtatásokat is.
- A `develop` ágon dolgozz; a `main` ágra történő push éles GitHub Pages deployt indít. Commit, push, merge és élesítés előtt legyen egyértelmű felhatalmazás.
- A localhost és az éles oldal eltérésének vizsgálatakor külön ellenőrizd az ágakat, a staged és munkakönyvtári módosításokat, valamint a deploy állapotát.
- A változtatásokhoz illő ellenőrzést futtasd; a teljes build parancsa `npm run build`. A helyi Pagefind keresőindex is ebből frissül.
- Ha a felhasználó látni szeretné a parancsokat, lehetőség szerint a VS Code integrált terminálját használd. Ha ez nem biztonságos vagy nem lehetséges, jelezd, mielőtt másik módszerre váltasz.
- Magyar nyelvű kérdésekre magyarul, röviden válaszolj; jelezd az elvégzett ellenőrzéseket és a fennmaradó problémákat.
