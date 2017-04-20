A kezdetben kapott projekt nem volt teljes, hiszen a Regisztrációhoz/Bejelentkezéshez minden egyes felhasználóhoz egy saját fiókot használ, amely adatbázisban van tárolva egy szerveren, nem a készüléken. Annak érdekében, hogy a megfelelő adatbázissal kommunikáljon a szoftver, létre kellett hoznunk egy Firebase alapú bejelentkezést segítő fiókot. 

Mivel egyikünk sem foglalkozott még ilyen mélyen az Android alapú szoftverfejlesztéssel, ezért ez egy kicsit munkásabb volt, utána kellett járni, hogy miért is találkozunk a hibával a kód fordításakor (google-service.json hiánya) illetve hogy ezt hogyan is lehet elkészíteni, milyen alapokon működik.

A kód átvizsgálása után nyilvánvaló volt, hogy a szükséges kódelemek megtalálhatóak a fork-olt projektben, így nekünk ténylegesen csak a fájl előállításával volt dolgunk ebben a fázisban.

A végső megoldás Firebase alapokon nyugszik, ahol engedélyeztünk az Email/Password alapú authentikációt, így már nem volt gond a bejelentkezésnél és a regisztrációnál.


Elkészítette: Varga Ádám (github: zsomii) 