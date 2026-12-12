MY GYM – osobní offline tréninkový deník

Obsah:
- index.html: aplikace
- manifest.webmanifest: instalace jako aplikace
- sw.js: offline cache
- icon-192.png a icon-512.png: ikony

Nasazení:
1. Nahraj všechny soubory do jednoho adresáře statického HTTPS hostingu.
2. Otevři adresu v Safari na iPhonu a nech ji jednou kompletně načíst.
3. Safari → Sdílet → Přidat na plochu.
4. Spusť MY GYM z ikony. Po prvním načtení je shell aplikace dostupný offline.

Data:
- Záznamy jsou ukládány do localStorage tohoto Safari původu.
- Aplikace neposílá tréninková data na server.
- Pravidelně použij Nastavení → Vyexportovat zálohu.
- Při smazání dat webu / Safari nebo změně zařízení může dojít ke ztrátě dat bez zálohy.

Důležité:
- Instalace PWA vyžaduje HTTPS a první připojení k internetu.
- Tento balíček je připravený k nasazení, ale zatím není publikovaný na veřejné adrese.
