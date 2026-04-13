Atol (Atoll) - Implementacija strateške igre i AI engine-a
Ovaj projekat predstavlja kompletnu implementaciju strateške društvene igre "Atol" na heksagonalnoj mreži, razvijenu u okviru predmeta Veštačka inteligencija na Elektronskom fakultetu u Nišu. Fokus projekta je na razvoju inteligentnog bota koji koristi algoritamsku pretragu za donošenje optimalnih odluka u realnom vremenu.

Tehničke karakteristike:

1. Modelovanje problema i grafika
Heksagonalni koordinatni sistem: Za upravljanje tablom korišćen je aksijalni koordinatni sistem (Axial Coordinates). Ovakav pristup omogućava jednostavnu implementaciju susedstva i izračunavanje rastojanja između polja na šestougaonoj mreži.
Grafički korisnički interfejs: GUI je razvijen pomoću Python biblioteke Tkinter. Omogućava podešavanje veličine table (n=5 do n=9), izbor režima igre (čovek protiv čoveka ili čoveka protiv računara), kao i vizuelni prikaz toka partije.

2. Veštačka inteligencija i algoritmi
Min-Max algoritam sa alfa-beta odsecanjem: Srž AI engine-a je Min-Max pretraga. Implementirano je alfa-beta odsecanje kako bi se smanjio broj evaluiranih stanja, što omogućava dublju pretragu stabla poteza u kraćem vremenskom intervalu.
Heuristička procena stanja: Pošto je stablo pretrage veliko, implementirana je funkcija za procenu stanja (heuristic). Funkcija analizira trenutni progres igrača ka cilju (povezivanju ostrva) i istovremeno procenjuje pretnje od strane protivnika, balansira između ofanzivnog i defanzivnog stila igre.
Poredak poteza (Move Ordering): Kako bi se maksimizovao efekat alfa-beta odsecanja, potezi se pre same pretrage sortiraju pomoću "Quick Score" logike. Prioritet imaju polja u centru table i polja koja su blizu već postavljenih figura.

3. Optimizacije i teorija grafova
BFS (Breadth-First Search): Za proveru pobednika i analizu povezanosti ostrva koristi se BFS algoritam. Provera se vrši dinamički nakon svakog odigranog poteza.
Memoizacija (Caching): Da bi se ubrzala pretraga, korišćen je dekorator lru_cache za funkcije koje računaju putanje. Ovo drastično smanjuje vreme izvršavanja jer se izbegava ponovno računanje istih putanja u različitim granama stabla pretrage.
Efikasne strukture podataka: Korišćenje deque strukture za BFS i setova za brzu proveru posećenih čvorova omogućava stabilne performanse i na većim dimenzijama table.

Korišćene tehnologije:

Jezik: Python 3.x

Biblioteke: Tkinter (GUI), Collections (Deque), Math, Functools (lru_cache).
