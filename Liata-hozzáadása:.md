# A szűrőlista Adblock Plus és uBlock programmal is működik.

## Lista hozzáadása az Adblock Plus-hoz:
* Böngészőben ABP ikonra kattintva válaszd ki az "Options" menüpontot.
* Nyomj az "Add filter subscription" gombra, majd válaszd ki a legördülő menüpontből az "Add a different subscription"
* Válassz tetszőleges nevet a szűrőlistának (ANB)
* Végezetül pedig add hozzá a lista hivatkozását a "Filter list location:" résznél: 

`https://raw.githubusercontent.com/csgerg/alternativenewsblocker/master/anb_filterlist.txt`

***
## Lista hozzáadása az uBlockhoz:
* uBlock telepítése: [link](https://github.com/gorhill/uBlock#installation)
* jobb gomb a piros ikonon, majd options
* 3rd-party filters fül kiválasztása
* Lista alján levő szövegdobozba szűrőlista közvetlen hivatkozásának beillesztése:

`https://raw.githubusercontent.com/csgerg/alternativenewsblocker/master/anb_filterlist.txt`
* Apply changes (jobb felső sarokban)

### (uBlock gyorsabb és kevesebb memóriára van szüksége)

***
### Egyéni oldalak hozzáadása a listához:
A lista alapján egyéni szabályokat hozhatsz létre az "Add your own filters" fülön.
pl:
 `##a[href*="tudnodkell.info"]`

