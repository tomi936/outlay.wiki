# Outlay wiki!

A jelenlegi repositoryban a BUDAPESTI MŰSZAKI ÉS GAZDASÁGTUDOMÁNYI EGYETEM Villamosmérnöki és Informatikai Karán oktatott Integrációs és ellenőrzési technikák tárgy házi feladatához tartozó tartalmak találhatóak.

Elvégzendő feladatok
A feladatok két nagy csoportra bonthatóak. Az egyes feladatok mellett megadtunk eszközöket, amik segíthetnek, de természetesen lehet bármi más, kapcsolódó eszközt használni.
 
**CI és statikus ellenőrzés**
* Build keretrendszer beüzemelése, ha még nincs (Maven, Gradle...)
* CI beüzemelése, ha még nincs (Travis, AppVeyor...)
* Statikus analízis eszköz futtatása és jelzett hibák javítása (SonarQube, FindBugs, VS Code Analyzer, Codacy, Coverity Scan...). Mivel az eszközök rengeteg hibát és figyelmeztetést találhatnak, ezért elég azok egy részét megvizsgálni és javítani.
* Manuális kód átvizsgálás elvégzése az alkalmazás egy részére (GitHub, Gerrit...)
* Deployment segítése (Docker, Vagrant...)


**Tesztelés**
* Egységtesztek készítése/kiegészítése (xUnit...)
* Tesztek kódlefedettségének mérése és ez alapján tesztkészlet bővítése (JaCoCo, OpenCover, Coveralls, Codecov.io...)
* UI tesztek készítése (Selenium, Sikuli, Appium...)
* Integrációs/rendszertesztek készítése
* BDD tesztek készítése (Cucumber, Specflow...)

Mindkét csoportból legalább 2-2 feladat elvégzése kötelező. A csapat eldöntheti, hogy melyik feladatokat akarja elvégezni (a projekt adottságait és az egyéni érdeklődéseket figyelembe véve). Javasolt, hogy egy-egy feladaton többen is dolgozzanak. A feladat elvégzése után kötelező, hogy legalább egy másik, a feladaton nem dolgozó csapattag ellenőrizze a munkát (review).

**Feladatok dokumementálása**

Az elvégzett munka rövid dokumentációját a saját GitHub fork wiki oldalára kell írni. Minden egyes kiválasztott feladatról legyen egy-egy külön wiki lap.

Minden egyes kiválasztott feladathoz egy-egy issue-t kell felvenni, amiben nyomon lehet majd követni a feladat megoldásának alakulását. (Fork-olt projekten a Settings-nél külön be kell kapcsolni az Issue funkciót.) Az issue-ban egyeztessék a csapattagok, hogy ki mit csinál majd, és legyenek belinkelve a kapcsolódó főbb commit-ok, és látszódjon, hogy ki ellenőrizte a végén az adott feladatot.

A feladat elkészítői: László Tamás (tomi936), Martinkovics Krisztián (lycantroph), Varga Ádám (zsomii)