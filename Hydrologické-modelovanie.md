#### 1. Metóda SCS CN 

__Teoretické východiská__

Ide o výpočet odtokovej straty z povodia. Metóda bola vypracovaná _Soil Conservation Service_ v USA. Objem zrážok je na objem odtoku prevedený na základe čísel odtokových kriviek _CN_, ktoré sú tabelizované na základe hydrologických vlastností pôd _HydrSk_. Metóda zohľadňuje závislosť retencie od hydrologických vlastností pôd, počiatočné nasýtenie a spôsob využívania pôdy. Číslo _CN_ krivky reprezentuje teda vlastnosť povodia. Obvykle nadobúda hodnoty 30, t.j. veľké straty až 100.

Základné symboly:
<br> A  ...  maximálna potenciálna strata z povodia, t.j. retencia
<br> I<sub>a</sub> ... počiatočná strata z povodia, keď ešte nedochádza k odtoku
<br> H<sub>s</sub> ... návrhová výška zrážky v mm
<br> H<sub>o</sub> ... výška priameho odtoku
<br> P<sub>p</sub> ... výmera elementárnej plochy v m<sup>2</sup>
<br> O<sub>p</sub> ... objem priameho odtoku

Platí, že pomer medzi skutočnou a maximálnou stratou z povodia je rovnaký ako pomer odtoku a zrážky, ktorá je redukovaná o počiatočné straty

![equation](http://www.sciweavers.org/tex2img.php?eq=%5Cfrac%7BO_%7Bp%7D%7D%7BA%7D%20%3D%20%5Cfrac%7BH_%7Bo%7D%7D%7BH_%7Bs%7D-I_%7Ba%7D%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=modern&edit=0)

__Vstupné dáta:__

* `hpj` - hlavné pôdne jednotky
* `kpj` - komplexný prieskum pôd
* `hpj_hydrsk.dbf`, `sum_kpp2hydrsk.dbf` - pomocné číselníky s hydrologickými skupinami pôd
* `Land_Use` - využitie územia
* `A07_Povodi_IV` - povodia IV. rádu s návrhovými zrážkami H<sub>s</sub> (doba opakovania 5, 10, 20, 50 a 100 rokov)

__Navrhovaný postup:__

1. príprava potrebných dát pre výpočet v prostredí GIS (CN, H<sub>s</sub>, výmera P<sub>p</sub> pre elementárne plochy v m<sup>2</sup>) 
2. výpočet parametra A, ktorý je funkciou CN
3. výpočet parametra I<sub>a</sub>, ktorý je funkciou A
4. výpočet parametra H<sub>o</sub>, ktorý je funkciou H<sub>s</sub> a A
5. výpočet parametra O<sub>p</sub>, ktorý je funkciou P<sub>p</sub> a H<sub>o</sub>

_Grafická schéma postupu:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/schema.PNG?raw=true" align="center" width="650" alt="schema">

__Postup spracovania v GRASS GIS__:

**1.**

- [x] zjednotenie hlavných pôdnych jednotiek a komplexného prieskumu pôd  (union)

`v.overlay ainput=hpj binput=kpp operator=or output=hpj_kpp`

- [x] import čiselníkov
```
db.in.ogr input=hpj_hydrsk.dbf output=hpj_hydrsk
db.in.ogr input=sum_kpp2hydrsk.dbf output=kpp_hydrsk
```

- [x] prezretie obsahu importovaných číselníkov (tabuliek) v prostredí GRASS GIS, prípadne ich stĺpcov
```
db.select table=hpj_hydrsk
db.select table=kpp_hydrsk

db.columns table=hpj_hydrsk 
db.columns table=kpp_hydrsk
```

- [x] v atribútovej tabuľke hlavných pôdnych jednotiek `hpj_hydrsk` je po importe dátový typ atribútu _HPJ_ ako _type:DOUBLE PRECISION_ (príkaz `db.describe table=hpj_hydrsk`); je potrebné prekonvertovať ho na celočíselný typ, t.j. _type:INTEGER_ (kvôli spájaniu tabuliek a číselníkov pomocou _v.db.join_) - použitie __ALTER__ na vytvorenie atribútu _HPJ_key_ a __UPDATE__ na naplnenie hodnôt atribútu
```
db.execute sql="alter table hpj_hydrsk add column HPJ_key int"
db.execute sql="update hpj_hydrsk set HPJ_key = cast(HPJ as int)"
```

- [x] spojenie tabuliek pomocou kľúča, t.j. atribútu _HPJ_key_

`v.db.join map=hpj_kpp column=a_HPJ other_table=hpj_hydrsk other_column=HPJ_key`

- [X] kontrola atribútov v tabuľke `hpj_kpp` po spojení (pri pohľade na atribútovú tabuľku vidíme, že obsahuje stĺpce z číselníka)

- [x] doplnenie chýbajúcich informácií o hydrologickej skupine (_HydrSk_) pomocou `kpp_hydrsk`; doplnenie zo stĺpca _First_Hydr_

```
db.execute sql="UPDATE hpj_kpp_1 SET HydrSk = (
SELECT b.First_hydr FROM hpj_kpp_1 AS a JOIN kpp_hydrsk as b 
ON a.b_KPP = b.KPP) WHERE HydrSk IS NULL"
```

- [x] prezretie informácií v atribútovej tabuľke `hpj_kpp` (SQL Query BUILDER, kontrola či všetky hodnoty o hydrologickej skupine sú vyplnené)

`SELECT cat,HydrSk FROM hpj_kpp_1 WHERE hydrSk = "NULL"` 

- [x] nastavenie farebnosti pre jednotlivé skupiny (kódy nemôžu byť použité, lebo modul v.colors podporuje iba celočíselné hodnoty, preto je potrebné vytvoriť nový atribút s jedinečnými hodnotami pre kódy - `HydrSk_key`)

```
v.db.addcolumn map=hpj_kpp columns=HydrSk_key int

db.execute sql="update hpj_kpp_1 set HydrSk_key = 1 where HydrSk = 'A';
update hpj_kpp_1 set HydrSk_key = 2 where HydrSk = 'AB';
update hpj_kpp_1 set HydrSk_key = 3 where HydrSk = 'B';
update hpj_kpp_1 set HydrSk_key = 4 where HydrSk = 'BC';
update hpj_kpp_1 set HydrSk_key = 5 where HydrSk = 'C';
update hpj_kpp_1 set HydrSk_key = 6 where HydrSk = 'CD';
update hpj_kpp_1 set HydrSk_key = 7 where HydrSk = 'D'"
```
- [x] príprava vlastnej farebnej stupnice pre jednotlivé kategórie; textový súbor `colors.txt`:

```
1 red
2 green
3 yellow
4 blue
5 brown
6 orange
7 purple
```

- [x] nastavenie výpočtového regiónu (napr. `hpj_kpp`), konverzia 
vektorovej vrstvy na rastrovú, priradenie farebnej škály a doplnenie mimorámových údajov: legenda a mierka (_pozn.: vektorovú vrstvu konvertujeme kvôli tomu, lebo zobraziť legendu je možné len pre rastrové dáta_)

```
g.region vector=hpj_kpp@SCS_CN
v.to.rast input=hpj_kpp@SCS_CN output=hpj_kpp_rst use=attr attribute_column=HydrSk_key

```

_Hydrologické skupiny pôd (1:A, 2:AB, 3:B, 4:BC, 5:C, 6:CD a 7:D) pre časť záujmového územia:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/1.png?raw=true" align="center" width="700" alt="1">

- [x] pridanie informácií o využití územia pre každú plochu pomocou prieniku (_intersection_) s dátovou vrstvou o krajinnej pokrývke `Land_Use` 

`v.overlay ainput=hpj_kpp binput=land_use operator=and output=hpj_kpp_land`

- [x] pridanie stĺpca `LU_HydrSk` s informáciami o využití územia a hydrologickej skupine pre každú elementárnu plochu (hodnoty budú v tvare "VyužitieÚzemia_KodHydrologickejSkupiny")

`v.db.addcolumn map=hpj_kpp_land columns="LU_HydrSk text"`
`db.execute sql="update hpj_kpp_land_1 set LU_HydrSk = b_LandUse || '_' || a_HydrSk"`

- [x] výpis počtu všetkých kombinácií v stĺpci `LU_HydrSk`

`db.select sql="select count(*) as comb_count from (select LU_HydrSk from hpj_kpp_land_1 group by LU_HydrSk)"`

_Zobrazenie časti atribútovej tabuľky a výpis počtu kombinácií krajinnej pokrývky a hydrologickej skupiny:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/2.png?raw=true" align="center" width="700" alt="2">
 
- [x] určenie odpovedajúcej hodnoty CN (import a následné pripojenie pomocou `v.db.join`)
 
```
db.in.ogr input=LU_CN.xls output=lu_cn
v.db.join map=hpj_kpp_land column=LU_HydrSk other_table=lu_cn other_column=LU_HydrSk
```

- [x] výsledné informácie v atribútovej tabuľke (kód hydrologickej skupiny, kód krajinnej pokrývky a kód CN):

`SELECT cat,a_HydrSk,b_LandUse,CN FROM hpj_kpp_land_1`

- [x] vytvorenie rastrovej vrstvy s kódmi CN
```
g.region vector=hpj_kpp_land
v.to.rast input=hpj_kpp_land output=hpj_kpp_land_rst use=attr attribute_column=CN
r.colors -e map=hpj_kpp_land_rst color=aspectcolr
d.legend raster=hpj_kpp_land_rst lines=25,thin=2 at=0,85,0,0

```
_Kódy CN pre každú elementárnu plochu krajinnej pokrývky v záujmovom území:_ 
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/3.png?raw=true" width="700" alt="3">

- [x] porovnanie s existujúcimi údajmi `CN`

_Histogram existujúcej a vytvorenej rastrovej vrstvy s kódmi CN:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/4.png?raw=true" width="500" alt="4">

Atribútová tabuľka vrstvy povodí obsahuje údaje o návrhových zrážkach s dobou opakovania 5, 10, 20, 50 a 100 rokov. Je potrebné pridať tieto informácie ku každej elementárnej ploche.

_Atribúty súvisiace s návrhovými zrážkami s rôznou dobou opakovania:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/5.png?raw=true" width="500" alt="5">

- [x] zjednotenie vrstvy `hpj_kpp_land` s vrstvou povodí `A07_Povodi_IV` 
`v.overlay ainput=hpj_kpp_land binput=A07_Povodi_IV operator=or output=hpj_kpp_land_pov`

Po zjednotíme vidíme, že došlo k rozdeleniu územia na menšie plochy (87 237, 91 449). Presný počet možno 
zistiť (overiť) použitím
 
```
db.select sql="select count (*) as elem_pocet from hpj_kpp_land_1"
db.select sql="select count (*) as elem_pocet from hpj_kpp_land_pov_1"
```
_Počet elementárnych plôch pred a po zjednotení s vrstvou povodí:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/6.png?raw=true" width="500" alt="6">

**2.** a **3.**

Pre každú elementárnu plochu vypočítame jej výmeru, parameter A (maximálna strata) a parameter I<sub>a</sub> (počiatočná strata, čo je 5% z A)

- [x]  pridanie nových stĺpcov do atribútovej tabuľky `hpj_kpp_land_pov`, výpočet výmery, 
parametra A a parametra I<sub>a</sub>

```
v.db.addcolumn map=hpj_kpp_land_pov columns="vymera double,A double,I_a double"

v.to.db map=hpj_kpp_land_pov option=area columns=vymera
v.db.update map=hpj_kpp_land_pov column=A value="24.5 * (1000 / a_CN - 10)"
v.db.update map=hpj_kpp_land_pov column=I_a value="0.2 * A"
```

**4.** a **5.**

_Pozn._ V ďalších krokoch budeme uvažovať priemerný úhrn návrhovej zrážky (H<sub>s</sub> = 32 mm)
Pri úhrne s dobou opakovania 2 roky (atribút H_002_120) či doby 5, 10, 20, 50 alebo 100 rokov by bol postup obdobný.  

Je potrebné overiť či každá návrhová výška zrážky H<sub>s</sub> je väčšia ako počiatočná strata I<sub>a</sub>. Výsledok dotazu by mal byť rovný nule. Inak bude výsledný objem odtoku pre povodie nulový.

`db.select sql="select count(*) as pocet from hpj_kpp_land_pov_1 where ((32 < I_a) or (b_H_002_120 < I_a))"`

__???__

- [x]  pridanie nových stĺpcov do atribútovej tabuľky `hpj_kpp_land_pov`, výpočet H<sub>o</sub> a následne O<sub>p</sub> 

```
v.db.addcolumn map=hpj_kpp_land_pov columns="HO double, OP double"

v.db.update map=hpj_kpp_land_pov column=HO value="((32 - 0.2 * A) * (32 - 0.2 * A)) / (32 + 0.8 * A)"
v.db.update map=hpj_kpp_land_pov column=OP value="vymera * (HO / 1000)"
```

- [x] zobrazenie výsledkov

```
v.to.rast input=hpj_kpp_land_pov output=HO use=attr attribute_column=HO
v.to.rast input=hpj_kpp_land_pov output=OP use=attr attribute_column=OP
```

_Výška v mm (vľavo) a objem v m<sup>3</sup> (vpravo) priameho odtoku pre elementárne plochy:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/7.png?raw=true" width="700" alt="7">

- [x] výpočet a zobrazenie priemerných hodnôt priameho odtoku pre jednotlivé povodia (potrebné nastaviť rozlíšenie výpočtového regiónu, prekopírovať mapu povodí do aktuálneho mapsetu a nastaviť vhodnú farebnosť výsledku)

```
g.region vector=kpp@PERMANENT res=10
g.copy vector=A07_Povodi_IV,A07_Povodi_IV
v.rast.stats map=A07_Povodi_IV raster=HO column_prefix=ho
v.to.rast input=A07_Povodi_IV output=HO_pov use=attr attribute_column=ho_average
r.colors map=HO_pov color=bcyr

v.rast.stats map=A07_Povodi_IV raster=OP column_prefix=op
v.to.rast input=A07_Povodi_IV output=OP_pov use=attr attribute_column=op_average
r.colors map=OP_pov color=bcyr
```

_Výpočet štatistických údajov pre každé povodie:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/8.png?raw=true" width="500" alt="8">

_Priemerná výška odtoku v mm a priemerný objem odtoku v m<sup>3</sup> povodí v záujmovom území:_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/9.png?raw=true" width="700" alt="9">

__Výstupné dáta:__

* `hpj_kpp` - zjednotenie `hpj` a `kpp` (atribúty aj z číselníka `hpj`)
* `hpj_kpp_land` - prienik `hpj_kpp` a `LandUse`
* `hpj_kpp_rst` - raster s kódmi _HydrSk_ 
* `hpj_kpp_land_rast` - raster s kódmi _CN_
* `HO`/`HO_pov` - raster s hodnotami výšky odtoku v mm pre elementárne plochy/pre povodia
* `OP`/`OP_pov` - raster s hodnotami objemu odtoku v m<sup>3</sup> pre elementárne plochy/pre povodia

***

__Postup spracovania v Quantum GIS, verzia 2.10__:




__Použité zdroje__:

* [Školení GRASS GIS pro pokročilé](http://training.gismentors.eu/grass-gis-pokrocily/hydrologie/scs-cn.html)
* [Index of /~landa/gis-zp-skoleni](http://geo102.fsv.cvut.cz/~landa/gis-zp-skoleni/)
* Wikipédia : [Metóda CN kriviek](https://cs.wikipedia.org/wiki/Metoda_CN_k%C5%99ivek)
* [HYDRO.upol.cz](http://hydro.upol.cz/?page_id=15)