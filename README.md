# ŐRPONT offline szolgálatnapló

Internet nélkül is rögzíthető vele a szolgálat, a feltöltés később történik.

## Beállítás

1. A `config.js`-ben írd be a saját ŐRPONT telepítésed `/exec` címét.
2. Az `offline` mappa fájljait tedd ki egy HTTPS tárhelyre (például GitHub Pages).
3. A webalkalmazás telepítésénél a hozzáférés „Bárki” legyen, különben
   az offline program nem éri el a szervert.
4. Nyisd meg a tableten, és válaszd a „Hozzáadás a kezdőképernyőhöz” lehetőséget.

A `config.js` és a többi fájl módosítása után növeld a `sw.js` elején a
`CACHE` verzióját, hogy az eszközök letöltsék a frisset.
