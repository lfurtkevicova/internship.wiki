__Zdroje__:

* [Školení GRASS GIS pro pokročilé](http://training.gismentors.eu/grass-gis-pokrocily/hydrologie/scs-cn.html)
* [Index of /~landa/gis-zp-skoleni](http://geo102.fsv.cvut.cz/~landa/gis-zp-skoleni/)

#### 1. Metóda SCS CN 

__Teoretické východiská__

Wikipédia : [Metóda CN kriviek](https://cs.wikipedia.org/wiki/Metoda_CN_k%C5%99ivek)

- výpočty odtoku z povodia 
- číslo CN krivky reprezentuje vlastnosť povodia (pôdne pomery, využitie územia 
a predchádzajúce vlahové podmienky) a nadobúda hodnoty 30 (veľké straty) až 100
- základné symboly:
<br> A =  maximálna potenciálna strata na povodí - retencia (S)
<br> Ia = počiatočná strata na povodí, keď ešte nedochádza k odtoku
<br> Hs = zrážková výška (P) 
<br> Ho = odtoková výška (R)
  
__Vstupné dáta:__

* `hpj` - hlavné pôdne jednotky
* `kpj` - komplexný prieskum pôd
* `hpj_hydrsk.dbf`, `sum_kpp2hydrsk.dbf` - pomocné číselníky s hydrologickými skupinami 
pôd
* `Land_Use` - využitie územia
* `povodi_IV` - povodia IV. rádu

__Postup spracovania v GRASS GIS__:

- [x] zjednotenie hlavných pôdnych jednotiek a komplexného prieskumu pôd  (union)

`v.overlay ainput=hpj binput=kpp operator=or output=hpj_kpp`

- [x] import čiselníkov
```
db.in.ogr input=hpj_hydrsk.dbf output=hpj_hydrsk
db.in.ogr input=sum_kpp2hydrsk.dbf output=kpp_hydrsk
```

- [x] prezretie obsahu importovaných číselníkov (tabuliek) v prostredí GRASS GIS, 
prípadne ich stĺpcov
```
db.select table=hpj_hydrsk
db.select table=kpp_hydrsk

db.columns table=hpj_hydrsk 
db.columns table=kpp_hydrsk
```

- [x] v atribútovej tabuľke hlavných pôdnych jednotiek `hpj_hydrsk` je po importe dátový 
typ atribútu _HPJ_ ako _type:DOUBLE PRECISION_ (príkaz `db.describe table=hpj_hydrsk`); 
je potrebné prekonvertovať ho na celočíselný typ, t.j. _type:INTEGER_ (kvôli spájaniu 
tabuliek a číselníkov pomocou _v.db.join_) - použitie __ALTER__ na vytvorenie atribútu 
_HPJ_key_ a __UPDATE__ na naplnenie hodnôt atribútu
```
db.execute sql="alter table hpj_hydrsk add column HPJ_key int"
db.execute sql="update hpj_hydrsk set HPJ_key = cast(HPJ as int)"
```

- [x] spojenie tabuliek pomocou kľúča, t.j. atribútu _HPJ_key_

`v.db.join map=hpj_kpp column=a_HPJ other_table=hpj_hydrsk other_column=HPJ_key`

- [X] kontrola atribútov v tabuľke `hpj_kpp` po spojení 
  (pri pohľade na atribútovú tabuľku vidíme, že obsahuje stĺpce z číselníka)

- [x] doplnenie chýbajúcich informácií o hydrologickej skupine (_HydrSk_) pomocou 
  `kpp_hydrsk`; doplnenie zo stĺpca _First_Hydr_

```
db.execute sql="UPDATE hpj_kpp_1 SET HydrSk = (
SELECT b.First_hydr FROM hpj_kpp_1 AS a JOIN kpp_hydrsk as b 
ON a.b_KPP = b.KPP) WHERE HydrSk IS NULL"
```

- [x] prezretie informácií v atribútovej tabuľke `hpj_kpp` (SQL Query BUILDER,
 kontrola či všetky hodnoty o hydrologickej skupine sú vyplnené)

`SELECT cat,HydrSk FROM hpj_kpp_1 WHERE hydrSk = "NULL"` 

- [x] nastavenie farebnosti pre jednotlivé skupiny (kódy nemôžu byť použité, 
lebo modul v.colors podporuje iba celočíselné hodnoty, preto je potrebné 
vytvoriť nový atribút s jedinečnými hodnotami pre kódy - `HydrSk_key`)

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
- [x] príprava vlastnej farebnej stupnice pre jednotlivé kategórie; textový 
súbor `colors.txt`:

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
vektorovej vrstvy na rastrovú, priradenie farebnej škály a doplnenie 
mimorámových údajov: legenda a mierka (_pozn.: vektorovú vrstvu konvertujeme kvôli tomu, 
lebo zobraziť legendu je možné len pre rastrové dáta_)

```
g.region vector=hpj_kpp@SCS_CN
v.to.rast input=hpj_kpp@SCS_CN output=hpj_kpp_rst use=attr attribute_column=HydrSk_key

```

_Obr. 1: Hydrologické skupiny pôd (1:A, 2:AB, 3:B, 4:BC, 5:C, 6:CD a 7:D) pre časť záujmového územia_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/1.png?raw=true" align="center" width="900">

- [x] pridanie informácií o využití územia pre každú plochu pomocou prieniku 
(_intersection_) s dátovou vrstvou o krajinnej pokrývke `Land_Use` 

`v.overlay ainput=hpj_kpp binput=land_use operator=and output=hpj_kpp_land`

- [x] pridanie stĺpca `LU_HydrSk` s informáciami o využití územia a hydrologickej 
skupine pre každú elementárnu plochu (hodnoty budú v tvare "VyužitieÚzemia_KodHydrologickejSkupiny")

`v.db.addcolumn map=hpj_kpp_land columns="LU_HydrSk text"`
`db.execute sql="update hpj_kpp_land_1 set LU_HydrSk = b_LandUse || '_' || a_HydrSk"`

- [x] výpis počtu všetkých kombinácií v stĺpci `LU_HydrSk`

`db.select sql="select count(*) as comb_count from (select LU_HydrSk from hpj_kpp_land_1 group by LU_HydrSk)"`

_Obr. 2: Zobrazenie časti atribútovej tabuľky a výpis počtu kombinácií krajinnej pokrývky a hydrologickej skupiny_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/2.png?raw=true" align="center" width="900">
 
- [x] určenie odpovedajúcej hodnoty CN (import a následné pripojenie pomocou `v.db.join`)
 
```
db.in.ogr input=LU_CN.xls output=lu_cn
v.db.join map=hpj_kpp_land column=LU_HydrSk other_table=lu_cn other_column=LU_HydrSk
```

- [x] výsledné informácie v atribútovej tabuľke (kód hydrologickej skupiny, kód
krajinnej pokrývky a kód CN):

`SELECT cat,a_HydrSk,b_LandUse,CN FROM hpj_kpp_land_1`

- [x] vytvorenie rastrovej vrstvy s kódmi CN
```
g.region vector=hpj_kpp_land
v.to.rast input=hpj_kpp_land output=hpj_kpp_land_rst use=attr attribute_column=CN
r.colors -e map=hpj_kpp_land_rst color=aspectcolr
d.legend raster=hpj_kpp_land_rst lines=25,thin=2 at=0,85,0,0

```
_Obr. 3: Kódy CN pre každú elementárnu plochu krajinnej pokrývky v záujmovom území_ 
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/3.png?raw=true" align="center" width="900">

- [x] porovnanie s údajmi `CN@PERMANENT`

_Obr. 4: Histogram existujúcej a vytvorenej rastrovej vrstvy s kódmi CN_
<p><img src="https://github.com/lfurtkevicova/internship/blob/master/images/hydrology/4.png?raw=true" width="700">

- [?] import a zjednotenie vrstvy povodí s vrstvou `hpj_kpp_land`

- [x]  výpočet výmery, parametra `A` (maximálna strata) a parametra `I_a` (počiatočná 
strata) pre každú elementárnu plochu

```
v.db.addcolumn map=hpj_kpp_land columns="vymera double"
v.to.db map=hpj_kpp_land option=area columns=vymera

v.db.addcolumn map=hpj_kpp_land columns="A double"
v.db.update map=hpj_kpp_land column=A value="24.5 * (1000 / CN - 10)"

v.db.addcolumn map=hpj_kpp_land columns="I_a double"
v.db.update map=hpj_kpp_land column=I_a value="0.2 * A"
```


__Výstupné dáta:__

* `hpj_kpp` - zjednotenie `hpj` a `kpp` (atribúty aj z číselníka `hpj`)
* `hpj_kpp_land` - prienik `hpj_kpp` a `LandUse`
* `hpj_kpp_rst` - raster s kódmi _HydrSk_ 
* `hpj_kpp_land_rast` - raster s kódmi _CN_
