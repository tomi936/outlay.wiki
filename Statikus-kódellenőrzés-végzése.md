# Statikus kódellenőrzés végzése
## FindBugs plugin beüzemelése
Első feladatom a FindBugs plugin beüzemelése volt, amelyet az Android Studio plugintelepítőjében megtaláltam és telepítettem. Újraindítás után a Tools/QAPlug menüpont alatt az Analyze-ra kattintva automatikusan elvégezte a kód vizsgálatát.
## Hibák javítása
A kód vizsgálata után megnéztem, milyen gyengeségeket fedezett fel a FindBugs. Főleg a "karbantarthatóság" kategóriákba esőket javítottam, illetve ahol soha nem hívott metódus, vagy nem használt változó, azt kommenteltem. Ezek után létrehoztam a saját branch-em, issue-t hoztam létre, miután azt lezárták commitoltam, pusholtam, illetve létrehoztam egy új pull request-et.