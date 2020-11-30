# Sisse juhatav galerii on kodutöö aines sissejuhatus erialasse.

See on veebileht, mis võimaldab vaadata pildigaleriisid. Praegu on kaks eri disainiga lehte. Ühel lehel näidatakse pilte ülevalt alla järejest ja teisel tabelina.

## Vaata

Lehed on kättesaadavad aadressitel

http://www.kommentaarid.ee/sissejuhatuse-projekt (Ülevalt alla galerii.)

http://www.kommentaarid.ee/sissejuhatuse-projekt2 (Tabeliga)

Lehed tuli sinna ülesse laadimiseks ümber teha ja panna HTML-i failid `templates` kausta. Seetõttu pole leht enam kodu.ut.ee-ga ühilduv. Randol pole aimugi miks.

## Probleemid

Lehed pole omavahel lingitud.

## Disain.

Üldiselt lähtusime lehe tegemisel printsiibist, et leht peab olema toimiv, mõistlik välja nägema ja midagi erilist (mõttetut) pole vaja.

Seega pole meil asju nagu:
* Parallaks kerimine.
* Hero image.
* Küpsiste küsimus.
* Mõtetud pildid rakettidest, pusledest, hammasratastest, haamritest, pilvedest, "</>" jne.
* Pildid naeratavatest mitmekesise kultuuritaustaga inimestest, kes on tegelikult asjaga absoluutselt mitteseotud modellid.

Paraku on meil mõttetud animatsioonid ja ornamentika, mille eesmärk on leht viisakamalt ilusamaks teha, teistest lehtedest erineda ja muuta leht keerulisemaks, et rohkem punkte saada.

## HTML

Kasutame lehe struktureerimiseks semantilist HTML-i nagu `<header>` ja `<main>`.

## CSS

Pealehel näitame pilte ülevalt alla lihtsalt järjest. Pealehe päisel on ornamendiline animatsioon, mis asub päise taga kasutades `z-index`it.

Teisel lehel saab pilte vaadata tabelis. Tabel on tegelikult CSS-i `grid`, kuna DOM-i struktuuri mõttes pole tegu tabeliga.
Tabelivaade teisel lehel toetab väikeseid ekraane ja muudab CSS-i `@media` abil tulpade arvu (kasutades koodi `grid-template-columns: repeat(X, 1fr) ;`). Kasutasin aritmeetikat, et teha kindlaks, mittu tulpa võiks mahtuda ja kui laiad nad tuleksid.

## Javascript

Javascriptiga on on tehtud index.html lehel asuv päise liikuv ornametnika. Kasutan `<canvas>` elementi, ja `setInterval` funktsiooni, et 10 korda sekundis uus pilt joonistada. `<canvas>` kasutab protseduurilist API-d mis on pms sama, mida kasutavad PostScript, Cairo ja SVG.

JavaScripti animatsioonid on väga segaselt programmeeritud, sel teemal kommenteerib Rando Tõnso: "See võiks lehel enam vähem talutav välja näha. Kuna see pole lehe puhul oluline osa, siis ma ei viitsi seda koodi viimistleda. Öeldakse et: "Do not fix if it is not broken.""

## Muu

Rando plaanis teha kasutajaliidese, millega saab pilte mitmesuguste kriteeriumite järgi filtreerida ja sorteerida, aga see on keerulisem asi mille jaoks oleks mõtekas kasutada raamistikke. Rando arvates on maailma parim raamistik purescript-concur-react, aga selle siin kasutamine polnud lubatud. Kunagi kui Rando isiklik pildigalerii läheb liiga suureks ja ta on läbi lugenud kümneid blogipostitusi ja kasutusjuhendeid ja leiab, et ükski galeriitarkvara talle ei sobi, siis arendab ta seda lehte edasi.
