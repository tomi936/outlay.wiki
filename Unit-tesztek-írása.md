Első sorban a Unit tesztek írásával foglalkoztam, illetve a git repo karbantartásával. 
Létrehoztam egy új branchet a unit test-tek létrehozásának. 
Jelenleg még nem merge-eltük a masterre, mert a kód lefedettség mérő szoftvert nem működik maradéktalanul. 

Teszteket Martinkovics Krisztiánnal megosztva írtuk. 
Az egyszerűbb fv-ek teszteléséhez sima JUnit4-et használtunk, míg a bonyolultabb, interface implementációk teszteléshez pedig felhasználtuk a laboron is tanult Mockito plugint. 
Teszteket elsősorban két package-ben lévő osztályokhoz írtunk( domain/model és  data/repository). Ezekben az osztályokban találtunk a legnagyobb mennyiségű tesztelhető logikát. Továbbá ezen osztályok alapját képzik a program szinte összes funkciójának, így különösen fontosnak találtuk, hogy velük kezdjük a teszteket írását.
Határidőig összesen 68 tesztet sikerült megírnunk, amik közel 100%-ban lefedik a model package-ben lévő osztályokat, a repository package osztályait pedig 40%-ban. Az utóbbi azért lett ilyen alacsony, mert sok privát fv-e van, amit nem tudunk tesztekkel lefedni, továbbá tömör és összetett logikát tartalmaz.

Készítette: László Tamás