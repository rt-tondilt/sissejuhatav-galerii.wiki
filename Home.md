# Sisse juhatav galerii on kodutöö aines sissejuhatus erialasse.

See on veebileht, mis võimaldab vaadata pildigaleriisid. Praegu on kaks eri disainiga lehte. Ühek lehel näidatakse pilte ülevalt alla järejest ja teisel tabelina.

## Disain.

Üldiselt lähtusime lehe tegemisel printsiibist, et leht peab olema toimiv, mõistlik välja nägema ja midagi erilist (mõttetut) pole vaja.

Seega pole meil asju nagu:
* Parallaks kerimine.
* Hero image.
* Küpsiste küsimus.
* Mõtetud pildid rakettidest, pusledest, hammasratastest, haamritest, pilvedest, "</>" jne.
* Pildid naeratavatest mitmekesise kultuuritaustaga inimestest, kes on asjaga absoluutselt mitteseotud tegelikkult modellid. 

## HTML

Kasutame lehe struktureerimiseks semantilist HTML-i nagu `<header>` ja `<main>`.

## CSS

TODO

## Javascript

Javascriptiga on on tehtud index.html lehel asuv päise liikuv ornametnika. Kasutan `<canvas>` elementi, ja `setInterval` funktsiooni, et 10 korda sekundis uus pilt joonistada. `<canvas>` kasutab protseduurilist API-d mis on pms sama, mida kasutavad PostScript, Cairo ja SVG.

## Muu

Rando plaanis teha kasutajaliidese, millega saab pilte mitmesuguste kriteeriumite järgi filtreerida ja sorteerida, aga see on keerulisem asi mille jaoks oleks mõtekas kasutada raamistikke. Rando arvates on maailma parim raamistik purescript-concur-react, aga selle siin kasutamine oleks vist halb mõte.
