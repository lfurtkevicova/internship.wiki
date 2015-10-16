__Zdroje__:

* [Školení GRASS GIS pro pokročilé](http://training.gismentors.eu/grass-gis-pokrocily/hydrologie/scs-cn.html)
* [Index of /~landa/gis-zp-skoleni](http://geo102.fsv.cvut.cz/~landa/gis-zp-skoleni/)

#### 1. Metóda SCS CN 

__Teoretické východiská__

__Vstupné dáta:__

* `povodi_IV` - povodia IV. rádu
* `land_use` - využitie územia
* `hpj` - hlavné pôdne jednotky
* `kpj` - komplexný prieskum pôd
* `hpj_hydrsk.dbf`,`sum_kpp2hydrsk.dbf` - pomocné číselníky s hydrologickými skupinami pôd

__Postup spracovania v GRASS GIS__:

- [x] zjednotenie hlavných pôdnych jednotiek a komplexného prieskumu pôd  (union)

`v.overlay ainput=hpj binput=kpp operator=or output=hpj_kpp`

- [x] import čiselníkov
```
db.in.ogr input=hpj_hydrsk.dbf output=hpj_hydrsk
db.in.ogr input=sum_kpp2hydrsk.dbf output=kpp_hydrsk
```

- [x] prezretie importovaných číselníkov (tabuliek) v prostredí GRASS GIS
```
db.select table=hpj_hydrsk
db.select table=kpp_hydrsk
```

- [x] v atribútovej tabuľke hlavných pôdnych jednotiek `hpj_hydrsk` je po importe dátový typ atribútu _HPJ_ ako _type:DOUBLE PRECISION_ (príkaz `db.describe table=hpj_hydrsk`); 
je potrebné prekonvertovať ho na celočíselný typ, t.j. _type:INTEGER_ (kvôli spájaniu tabuliek a číselníkov pomocou _v.db.join_) - použitie __ALTER__ na vytvorenie atribútu _HPJ_key_ a __UPDATE__ na naplnenie hodnôt atribútu
```
db.execute sql="alter table hpj_hydrsk add column HPJ_key int"
db.execute sql="update hpj_hydrsk set HPJ_key = cast(HPJ as int)"
```

- [x] spojenie tabuliek pomocou kľúča, t.j. atribútu _HPJ_key_

`v.db.join map=hpj_kpp column=a_HPJ other_table=hpj_hydrsk other_column=HPJ_key`

- [X] kontrola atribútov v tabuľke `hpj_kpp` po spojení (obsahuje stĺpce z číselníka)

- [x] doplnenie chýbajúcich informácií o hydrologickej skupine (_HPJ_) pomocou `kpp_hydrsk`

```
db.execute sql="UPDATE hpj_kpp_1 SET HydrSk = (
SELECT b.First_hydr FROM hpj_kpp AS a JOIN kpp_hydrsk as b ON a.b_KPP = b.KPP
) WHERE HydrSk IS NULL"
```

- [x] prezretie informácií v atribútovej tabuľke `hpj_kpp` (SQL Query BUILDER)

`SELECT cat,a_HPJ,b_KPP,HydrSk FROM hpj_kpp_1` 

- [] nastavenie farebnosti pre jednotlivé skupiny (kódy nemôžu byť použité, lebo modul v.colors podporuje iba celočíselné hodnoty, preto je potrebné vytvoriť nový atribút s jedinečnými hodnotami pre kódy)

```
v.db.addcolumn map=hpj_kpp columns=HydrSk_key int

update hpj_kpp_1 set HydrSk_key = 1 where HydrSk = 'A';
update hpj_kpp_1 set HydrSk_key = 2 where HydrSk = 'AB';
update hpj_kpp_1 set HydrSk_key = 3 where HydrSk = 'B';
update hpj_kpp_1 set HydrSk_key = 4 where HydrSk = 'BC';
update hpj_kpp_1 set HydrSk_key = 5 where HydrSk = 'C';
update hpj_kpp_1 set HydrSk_key = 6 where HydrSk = 'CD';
update hpj_kpp_1 set HydrSk_key = 7 where HydrSk = 'D';
```

`v.colors map=hpj_kpp use=attr column=HydrSk_key rules=colors.txt`

`v.overlay ainput=hpj_kpp binput=land_use operator=and output=hpj_kpp_land`

`v.db.addcolumn map=hpj_kpp_land columns="LU_HydrSk text"`

`db.execute sql="update hpj_kpp_land_1 set LU_HydrSk = b_LandUse || '_' || a_HydrSk"`

`db.select sql="select LU_HydrSk from hpj_kpp_land_1 group by LU_HydrSk"`


```
db.in.ogr input=LU_CN.xls output=lu_cn
v.db.join map=hpj_kpp_land column=LU_HydrSk other_table=lu_cn other_column=LU_HydrSk
```
4. 

__Výstupné dáta:__

* `hpj_kpp` - zjednotenie `hpj` a `kpp`
* ``
*
*
*


_Poznámky:_
  - [ ] pomenovať vstupné dáta
  - [ ] 
  - [ ] 