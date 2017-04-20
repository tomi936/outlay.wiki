A Travis beüzemeléséhez egy .travis.yml nevű fájlt kell létrehozni a projekt gyökerében, ebben kell megadni a konfigurációs adatokat. 
Ehhez a Travis support oldalán található mintát, illetve a korábbi munkám során használt .yml fájlt használtam fel. 
Először az android studio segítségével hoztam létre a fájl és azon keresztül pusholtam fel gitre, de ez nem volt jó, mert az android projekt egy almappában van és itt nem találta meg a Travis a config fájlt.
Ezek után Git Bash-sal áthelyeztem a gyökér mappába a fájl. Ekkor már elindult a fordítás, csak nem találta az android projektet.
Interneten való kereséssel sikerült megtalálni a megoldást, a fordítás megkezdése előtt be kell léptetni az adott mappába a CI-t.Ezt az alábbi kódrészlettel sikerült megoldani:
> 
before_install:
  - cd outlay
> 
Ezek után gond nélkül elindult a fordítás. 
Így az ennek létrehozott branch-et a review után mergeltük a master branch-be. 
 
Elkészítette: László Tamás (github: tomi936)