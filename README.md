# Proto katės

Lietuviškas komandinis protmūšis viename HTML faile. Galima kurti kelias lentas, sukeisti klausimus, įkelti paveikslėlius, GIF ir garso failus, skaičiuoti taškus bei rodyti nugalėtojų podiumą.

## Paleidimas kompiuteryje

Jei įdiegtas „Python 3“, projekto aplanke paleisk šią komandą.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Atverk [žaidimą](http://127.0.0.1:8000). Jei „Windows“ neatpažįsta komandos `python`, naudok `py`. Serverį sustabdysi klavišais Ctrl + C.

## Perkėlimas į „GitHub“

1. Sukurk saugyklą „proto-kates“. Jei nori laikyti kodą tik sau, rinkis „Private“.
2. Įkelk išskleistus `index.html` ir `README.md` į pagrindinį saugyklos aplanką ir patvirtink pakeitimus.
3. Jei nori publikuoti svetainę ir tavo saugykloje prieinamas „GitHub Pages“, atverk „Settings“ → „Pages“. Pasirink „Deploy from a branch“, šaką su failais ir `/(root)`. Prieš skelbdama patikrink, kam svetainė bus matoma.

## Žaidimų perkėlimas

Klausimai, komandos, įkelti failai ir rezultatai saugomi naršyklės „IndexedDB“. Skirtingi svetainių adresai turi atskiras saugyklas.

1. Sename puslapyje toje pačioje naršyklėje atverk „Mano žaidimai“ ir spausk „Atsisiųsti visus“.
2. Naujame puslapyje pasirink „Įkelti kopiją“ ir nurodyk atsisiųstą JSON failą.
3. Patikrink žaidimų skaičių ir įkeltus failus. Pakartotinai įkeliant kopiją sukuriami papildomi žaidimai.

Kopiją laikyk privačiai. Joje yra atsakymai ir visi įkelti garso failai. Pagal nuorodą pridėtiems paveikslėliams gali reikėti interneto. Žaidimai tarp įrenginių automatiškai nesinchronizuojami.
