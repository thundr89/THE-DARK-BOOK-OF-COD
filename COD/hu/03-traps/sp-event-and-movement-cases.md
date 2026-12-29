# SP események és elakadások nyomkövetése

[Hibakeresési útmutató](../00-overview/debugging-workflow.md) · [Motoroldali csapdák](engine-reimplementation-traps.md) · [English](../../en/03-traps/sp-event-and-movement-cases.md)

**2026-12-29 · Training, Pathfinder és Burnville.** A gyári GSC-hivatkozások a pálya által kért viselkedést írják le. A mérési példák egy új motor kézi próbáiból származnak. Az alábbi számok közül csak a szkriptben szereplő értékeket tekintsd a pálya szabályainak. Egy megismételt tünethez több különböző ok is vezethet.

## E01 · Mikor számít egy esemény megtörténtnek?

A `maps/burnville.gsc:2199–2217` és a `maps/pathfinder.gsc:2402–2418` azonos mintát használ. A pályán definiált `flag_set(msg)` először beállítja a `level.flag[msg]` értékét, majd a `level` objektumon értesít. A `flag_wait(msg)` csak hamis állapot esetén lép be a `waittill` utasításba. A közvetlen `level waittill(msg)` nem végzi el ezt az előzetes ellenőrzést.

| Sorrend | Mit ellenőrizz? |
|---|---|
| A jelzőt előbb állítják be | A későbbi `flag_wait` azonnal továbbléphet akkor is, ha az értesítés senkit sem ébresztett fel. |
| A várakozó indul előbb | Az értesítéskor már igaz legyen a jelző. Mérd a várakozás utáni első mellékhatást is. |
| Csak `notify` történik | Egy már váró szál felébredhet, de a következő `flag_wait` még hamis jelzőt olvashat. |
| Ugyanaz a név más objektumon, más argumentummal vagy más időpontban | Naplózd a fogadót, a hívások sorrendjét azonos időbélyegen belül is, a várakozás azonosítóját és a `waittillmatch` összes összevetett értékét. Külön jelöld az `endon` miatti megszűnést. |

**Burnville indulása.** A normál kezdéskor a `start_moving` trigger szála állítja a `lets go` jelzőt (190, 321–325). Más kezdési beállításnál a katonát vezérlő kód közvetlenül beállítja ugyanezt a jelzőt, majd játékoskövetésre válthat (1889–1898). A szokásos ágban a katona előbb ellenőrzi a jelzőt, majd a célpontlánc minden tagján saját `goal` értesítésére vár (1914–1964). Jegyezd fel a `start` értékét és a mérés kezdetét. A betöltés után bekapcsolt napló kihagyhatja a kezdő eseményt.

## E02 · A Flakpanzerektől Foley beszédéig

A `maps/burnville.gsc` normál ágában az alábbi sorrenddel kereshető meg az első elmaradó lépés.

| Forrás | Feltétel és látható következmény |
|---|---|
| 858–864, 910–942 | Három `objective_wait` szál figyeli a három külön jelzést. Egy szál beállítja a megfelelő jelzőt, közös `objective` értesítést küld, majd csökkenti a számlálót. Az értesítések számolásánál ezt a sorrendet is vedd figyelembe. |
| 921–942 | Az 1-es célhely az első még aktív Flakpanzert jelöli az 1, 2, 3 sorrendben. Ha előbb a másodikat robbantod fel, a csillag maradhat az elsőn. |
| 951–976 | Az 1-es cél teljesítése után a szkript két másodpercenként ellenőrzi, van-e élő `axis` AI a játékostól legfeljebb 1800 egységre. A 2-es cél csak a ciklus után jön létre. |
| 981–992 | A 2-es csillag a `foley_finale` pozíciójához képest 150 egységgel pozitív Y irányban van. Foley magát a csomópontot kapja célul. A `level complete` jelző után még szükséges Foley `goal` eseménye, majd a játékosnak 400 egységen belülre kell érnie. |

**Ellenpróba.** Külön mérd az utolsó robbanást, az élő ellenfelek számát a körzetben, a 2-es cél aktiválását, Foley célba érését és a játékos távolságát. A második cél megjelenése már szűkíti a hibakeresést. A mért futásban Foley megkapta a végcélt, de útközben két pont között ingázott (N03).

**Pathfinder.** A `maps/pathfinder.gsc:1212–1239,2295–2296` szerint a 0-s és 1-es cél helye azonos. A 3-as cél kijelölése után a 4-es is létrejön `active` állapotban. A 4-est később jelöli ki a szkript. Célazonosítót, állapotot, pozíciót és kirajzolt ikont külön rögzíts.

## N01 · A cél elérése és a következő testhelyzet

**Training** (`maps/training.gsc:1767–1800`). A futó a `goal` után vált a `prone1..4` és `stand1..4` pontokon. A megengedett távolságon belül még lehet fölötte akadály. Mérd meg a teljes álló test ütközését az értesítés pillanatában, majd azt is, hogy eljut-e a létra aljáig. A mászást külön teszteld.

**Burnville** (`auto186 → auto187`). Két futásban ugyanaz a katona guggolva, 185 egységre a céltól állt meg az `(1062, -21458, 0)` ponton. A mozgási vizsgálat azonnal falat ért, induló átfedés nélkül. A keresés 150 pontot vizsgált, majd törölte a célt. Itt a 256-os korlátot sem érte el. **Vizsgálandó**, hogy meddig kell megtartani a hasalást. Hasonlítsd össze a hasaló és a guggoló test útját a teljes szakaszon, majd a kijutás utáni felállást. A `goprone` névből önmagában nem következik az utasítás időtartama.

**Ellenpróba.** Ugyanazt a fedezéket közvetlenül, köztes ponton át és közvetlen közelről is célozd meg. Mindhárom esetben mérd a megengedett testhelyzetet és az egyetlen végső `goal` eseményt. Próbáld ki az alacsony akadály fölötti hasra fekvést is. A kisebb test alsó széle is mozdulhat.

## N02 · Mi változott az utolsó szabad pozíció óta?

1. Naplózd külön a járást, a társak szétválasztását, a talajra igazítást és a testhelyzetváltást. Mindegyiknél rögzítsd a régi és új pozíciót, a test méretét és az ütközési maszkot. Az oldalirányú eltolás is tisztelje az AI-t blokkoló felületeket.
2. Pontos falérintkezéskor külön vizsgáld az állást, a fal menti, a kifelé és a befelé mozgást. Külön eset, ha a test már induláskor átfed a fallal. A cél törlése után is őrizd meg az elakadás okát.
3. Ellenőrizd a járható talajt a lépés végén. Próbálj ki üres teret, túl meredek lejtőt, járható rámpát és domború gerincet. A két végpont közötti egyenes a gerincbe vághat. A talajkövető szakaszokon a teljes test útját vizsgáld.
4. **Számpontossági próba.** Írd ki és olvasd vissza a pozíciót ugyanazon az útvonalon, amelyet a játék használ. Hat értékes jeggyel a 32 bites `-20866.73046875` visszaolvasva `-20866.69921875` lehet. A 0,03125 egységnyi eltérés egy ferde sík közelében számíthat. A mért futásban 9 ms múlva induló átfedés jelent meg. A kerekítés szerepét azonos geometrián, veszteségmentes visszaolvasással ellenőrizd.

## N03 · Részleges útvonal és valódi haladás

A Burnville-próbán Foley 356,027 másodpercnél állva kapta meg a végcélt. A következő 115 másodpercben 54 részleges terv született. Az első lépésként kijelölt pont 27 alkalommal `(1070, -16461)`, 27 alkalommal `(1332, -16307)` volt, felváltva. A végső `goal` elmaradt.

- Külön mérd az aktor, a következő pont és a tervezett részút végének távolságát a végcéltól. Mentsd el a teljes útvonalat és az újratervezés okát. Vizsgáld meg, kiesik-e egy összekötő pont a helyi keresési keretből, amikor az aktor elmozdul.
- Ellenpróbaként cseréld fel a pontok bejárási sorrendjét, és próbálj ki olyan kerülőt, amely először távolodik. Tartsd külön a gyalogos éleket és az irányított `node_negotiation_begin → node_negotiation_end` párokat.
- Követéskor hasonlítsd össze az eredeti cél, az alakzat szerint eltolt cél és a köztes pont távolságát. Ha az újraindítás 64, az érkezés 96 egységnél történik, a kettő között mozgás nélkül ismétlődhet a megérkezés. Sikertelen keresés után mérd az újrapróbálkozásokat is.

## A01 · Átkelés és animáció

Az `animscripts/traverse/wall_dive.gsc:9–23` guggoló pózt kér, elindítja a `jump_over_low_wall` klipet, majd a `gravity on` jelzésre visszakapcsolja a gravitációt. A guggoló póz önmagában helyes lehet. Hasonlítsd össze a klip gyökérmozgását, az aktor tényleges magasságát és a jelzések idejét. Ellenőrizd, hogy az érkezési sugár nem szakítja-e meg az ugrást. Más átkeléseknél a saját szkriptjük szerint mérd a gravitációt és az ütközést külön.

Ments felszálláskor, a tetőponton és leszálláskor. Eltolt játékidővel tölts vissza, és ellenőrizd a mozgás folytonosságát, a hátralévő animációs jelzéseket és az egyszeri végső értesítést.

## C01 · A fegyver, a találat és az ütközés külön mérhető

A Training MG42-esénél a toronyra állás után futó karakterinicializálás újra kézbe adhatja a puskát. Figyeld meg a csatolásokat toronyra állás előtt, után, a karakter inicializálásának végén és leszálláskor.

A lövés látványától a sebzésig kövesd a sugarat, az eltalált objektumot, a támadó entitás- és kliensazonosítóját, a sebzés elfogadását és az életerő változását. Ellenpróbának használj sérthetetlen célpontot. A mozgást külön teszteld játékosból AI felé, fordítva, valamint két AI között. Ellenőrizd a szerver és a kliens által érzékelt akadályokat, majd a halált, a leválasztást és a szűk átjárót is. A lövés eltalálhat egy olyan katonát is, akin a játékos át tud sétálni.

## H01 · Magasságjelző és bizonyító erejű mentésteszt

A `gfx/hud/` könyvtárban az `objective.dds`, `objective_up.dds` és `objective_down.dds` változatok közül az utóbbi kettő már tartalmazza a háromszöget. Vizsgáld a játékos helyzetét és a szemmagasságát külön, állva, guggolva és hasalva. Mozgó célhoz az aktuális célpozíciót használd.

**Példa saját motor tesztjére.** 64 egységes belépési és 48 egységes kilépési küszöbnél indulj +80-ról, majd +56-nál ments a felfelé mutató ikonnal. Friss indítás +56-nál alapikont, visszatöltés felfelé mutató ikont adjon. Ezután +40-nél az alapikon, −80-nál a lefelé mutató ikon következzen. Egyedi ikon maradjon változatlan. Ezek kísérleti küszöbök, a gyári határérték nyitott kérdés.

## W01 · Mit vigyél át a következő vizsgálatba?

Rögzítsd a pályát, a kezdési ágat, a ténylegesen betöltött modul verzióját vagy ellenőrzőösszegét, a napló kezdetét és az utolsó teljesült feltételt. Azonos nevű modul két indítási könyvtárban eltérhet. Új futáskor kezdd újra az eseménysorszámok követését. Az összesített ismétléseket ne számold még egyszer egyedi eseményként.

Használd a fenti azonosítókat a kapcsolódó eredményekhez. Például **E02 → N03** azt jelzi, hogy a finálé célját már kiadták, de Foley útvonala ismétlődik. Ha az új mérés mást mutat, őrizd meg a korábbi körülményeket és írd mellé a döntő ellenpróbát.
