# Lietuviškosios programavimo kalbos trumpa dokumentacija
### PILDOMA 2018.04.16

Kalba parašyta su JavaScript bei jQuery biblioteka, perkurta remiantis [Mark'o Asgaard'o LOLCODE interpretatoriumi](http://asgaard.co.uk/misc/loljs/).

# Funkcijos



Contents
Comments and Whitespace 
IO 
Variables and Types 
Arrays 
Control 
Looping 
Operators 
Functions 
Escape sequences
BTW: Sorry but your back and forward buttons won't work :( I did my best but the window breaks with 'real' links in the contents

Komentarai ir tuščios vietos(whitespace)

Tuščia vieta dažniausiai ignoruojama. 
Komentarus galima parašyti įvairiai. Galima naudoti `TA PRASME` arba `NORIU PASIREIKSTI` vienos eilutėms komentarams. Kelių eilučių komentarams patartina naudoti `NESAMONES` komentaras `NESVARBU`

I/O (Įvestis/Išvestis)

Galima įvesti naudojant komandą `IVESK KINTAMASIS` arba `DUOK MAN KINTAMASIS`, kur `KINTAMASIS` yra kintamojo, kurį norite gauti, pavadinimas.

Galima naudoti `PARASYK KINTAMASIS` norint į ekraną išvesti išvestį, kur KINTAMASIS yra kintamasis, kurį norite išvesti. Taip pat galima išvesti ir string ar integer tipo rašmenis, `PARASYK "String"` `PARASYK 5`. 

Yra įmanoma sulieti išvestį su funkcija `SUKISTI`: `PARASYK SUKISTI KINTAMASIS "String"`

Norint išvestimi neišvesti `\n` reikia padėti šauktuką(!): `PARASYK "Išvestis"!`

Kintamieji ir tipai

Kintamieji deklaruojami `AŠ TURIU KINTAMASIS` be pradinės reikšmės arba su `PAS MANE YRA KINTAMASIS KURIS YRA KINTAMASIS`. `KURIS YRA` deklaruoja kintamojo būseną.

Kintamųjų tipai

Yra keletas kintamųjų tipų, tačiau jie dar nelabai veikia 

Ciklai

Ciklai gali būti rašomi keliais būdais
Baigtinis ciklas:
`AS ESU CIKLE <ciklo pavadinimas> <MAZINU/DIDINU> <kintamasis> KOL <ATRODO KAD/MAZESNIS IS/DIDESNIS IS> <KINTAMASIS> IR <KINTAMASIS nr2> /* kodas */ ISEINAME IS CIA <ciklo pavadinimas>`

Begalinis ciklas:
`DABAR PRADESIME SUKTIS RATUKU /* kodas */ ISEINAME IS CIA`

Ciklus taip pat galima nutraukti su `BAIGIAM`


Operatoriai

Yra keli operatoriai kalboje 

SUMA IS
SKIRTUMAS IS
SANDAUGA IS
LIEKANA IS
DALYBA IS
SKIRIASI
DIDESNIS IS
MAZESNIS IS

kurie reiškia +, -, *, /, % (modulus), max arba min paeiliui. 

Loginiai operatoriai

ATRODO KAD (==)
,
SKIRIASI(!=)
,
ABUDU IS(&&)
,
VIENAS IS(||)

Operatoriai naudojami dažniausiai tokiu pavyzdžiu: 
`PARASYK SUMA IS 1 IR 2 `
`NORIU PASIREIKST bus lygu 3`

**Sakinys skaitomas iš kairės į dešinę**
Galima padaryti ir sunkiau, pvz.:
`PARASYK SUMA IS DAUGYBA IS 1 IR 2 IR SKIRTUMAS IS 5 IR 4`
Veiksmai atrodys maždaug (1*2)+(5-4)

Palyginimai

Galima parašyti palyginimą įvairiais būdais:
`ATRODO KAD KINTAMASIS IR <DIDESNIS/MAZESNIS> IS X IR Y`
arba
`JEIGU X DIDESNIS NEGU Y?`
abu reikia uzdaryti su `VISKAS`


Procedūros/Funkcijos

Galima parašyti funkcijas taip:
`DABAR DARYK TAIP <funkcijos pavadinimas> PARAMETRAS <parametro kintamasis> IR PARAMETRAS <parametro kintamasis>
     PAS MANE YRA DESRAINIS KURIS YRA SUMA IS <parametro kintamasis> IR <parametro kintamasis>
     RADAU YRA DESRAINIS TA PRASME grazins suma
TAI VA TAIP DARYK`

Funkcijas kviesti galima su
`PAS MANE YRA SUMA KURIS YRA <funkcijos pavadinimas> <param. #1> <param. #2>`

Taip pat, funkcijos gali neturėti parametrų:
`DABAR DARYK TAIP <funkcijos pavadinimas> 
     PAS MANE YRA PI KURIS YRA 3
     RADAU YRA PI TA PRASME grąžins π = 3
TAI VA TAIP DARYK`

ir išvedame rezultatus
`PARASYK  <funkcijos pavadinimas>`

Tolesnė `strings` manipuliacija 


":""    TA PRASME `"` netraktuojamas
":)"    TA PRASME nauja eilutė
":>"    TA PRASME tab
"::"    TA PRASME dvitaškis
":{KNT}"  TA PRASME kintamųjų interpoliacija (įdeda KNT `string` reikšmę)
":(HEX)"  TA PRASME įdeda Unicode raidę pagal duotą šešioliktainę reikšmę