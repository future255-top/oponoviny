# OPONOVINY – produkčný most pre TikTok

Samostatný projekt. TikTok: @future.255 cez Metricool. Repozitár je verejný, preto sem ukladaj iba schválené obrázky určené na distribúciu a nedôverné technické súbory. Žiadne tokeny, osobné údaje, súkromné zdroje ani prihlasovacie údaje.

## Rozhranie produkcie
- ID: YYYY-MM-DD-NN, najviac 3 komiksy za lokálny deň Europe/Bratislava.
- `assets/<id>/01-pred-oponou.jpg`, `02-za-oponou.jpg`, `03-logo.jpg` v poradí, 1080 × 1920.
- Autorské ilustrácie musia prejsť jazykovou a vizuálnou kontrolou. Jasné označenie satiry a fiktívnych scén; pri AI obsahu pravdivé označenie. Technické testy sa nikdy nepovažujú za komiksy.
- Ak je k dispozícii skutočný HTTPS odkaz na originálny export, možno ho zapísať do `ingest/<id>.json` podľa príkladu v `ingest/SCHEMA.md`. Workflow ho načíta, skontroluje formát/rozmery a uloží JPG do verejných assets. Odkazy musia byť dostupné bez autentifikácie; nedávaj do manifestu tajné alebo časovo obmedzené podpisy. Alternatíva: GitHub blob API s originálnymi base64 bajtmi, ak ich tvorivé prostredie poskytuje.
- Metricool prijíma verejné HTTPS URL, napr. `https://raw.githubusercontent.com/future255-top/oponoviny/main/assets/<id>/01-pred-oponou.jpg`. Pred odoslaním over HTTP 200 a všetky tri skutočné obrázky.
- V Metricool najprv skontroluj duplicity podľa ID a textu. Testovací režim: draft=true, autoPublish=false, výhradne TikTok. Verejné automatické publikovanie až po samostatnom potvrdení používateľom a úspešnom teste; nikdy nepublikuj technické testy.
- Eviduj stav tvorba → QA → assets → draft → schválenie → publikácia. Nepovažuj vytvorený scenár, neoverený odkaz alebo naplánovaný post za publikovaný.
- Žiadne platené generovanie bez výslovného schválenia. Pokiaľ nie je dostupný strojový prenos skutočných ilustrácií, nepoužívaj náhradnú kresbu a nezverejňuj.

## Technický test
Workflow vytvorí tri jasne označené testovacie JPG na overenie prenosu do Metricool. Nie sú umeleckým carouselom. Systém je pripravený na príjem originálnych exportov, ale samotná dostupnosť takýchto exportov z obrazového generátora musí byť overená.
