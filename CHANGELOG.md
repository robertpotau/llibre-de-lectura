# Registre de canvis

Format: `vMAJOR.MINOR.PATCH`. Cada canvi publicat puja la versió.

## v1.21.1 — 2026-12-26

- **Repàs dels llibres antics:** 291 cartes de 7 llibres (201 d'*En Nils*) deien «Nom» encara que fossin verbs, adjectius, frases fetes o paraules d'autor.
- «pertot arreu» → «per tot arreu» i «haig de» → «he de» (14 capítols), punts suspensius unificats («…») i mitja dotzena d'expressions millorades.
- `tools/revisa_llibre.py` dona moltes menys falses alarmes. Detall a `CANVIS_2026-12-26_v1.21.1.md`.

## v1.21.0 — 2026-12-24

- **Dissetè llibre: *La volta al món en vuitanta dies*** (Jules Verne, *Le tour du monde en quatre-vingts jours*, 1873), **traduït directament del francès** (Gutenberg #46541, domini públic). Edició escolar en 19 capítols (c2201–c2219) amb trams sencers de 33 dels 37 capítols. Tres nivells, 699 cartes (124 de frase feta), repte per capítol, repte final de 19 preguntes i carta especial. Un gravat de l'edició Hetzel (Alphonse de Neuville i Léon Benett) a cada capítol. Sense àudio (veu de l'ordinador).
- **Arreglat a *La Heidi* i a *Els follets*:** «pertot arreu», «haig de», «picar de mans» per l'ensurt i alguna expressió més.
- **Protocol nou (versió 2)** i eines: `tools/diccionari.py`, `tools/text_revisio.py`, `tools/prova_3d.py` i més comprovacions a `tools/revisa_llibre.py`.
- Detall a `CANVIS_2026-12-24_v1.21.md`.

## v1.20.0 — 2026-12-24

- **Setzè llibre: *La Irene i els follets de la mina*** (George MacDonald, *The Princess and the Goblin*, 1872; Gutenberg #708, domini públic). Edició escolar en 16 capítols (c2001–c2016). Tres nivells, 608 cartes (122 de frase feta), cançons amb rima pròpia, repte per capítol, repte final de 16 preguntes i carta especial. Títol propi. Il·lustracions antigues a 15 capítols (Jessie Willcox Smith, Maria Louise Kirk, Arthur Hughes, Carl Johan Fahlcrantz i Abraham Pether). Sense àudio (veu de l'ordinador).
- **Arreglat a 12 llibres:** «vés» → «ves» (Ortografia de l'IEC de 2016), 85 casos, a més dels d'aquest llibre nou. `tools/diacritics.py` ara també ho detecta.
- **Arreglat a *La Heidi*:** 133 cartes deien «Nom» encara que fossin adjectius, verbs o adverbis.
- Detall a `CANVIS_2026-12-24_v1.20.md`.

## v1.19.0 — 2026-12-24

- **Quinzè llibre: *La Heidi i les muntanyes*** (Johanna Spyri, *Heidi*, 1880–1881), **traduït directament de l'alemany** (Gutenberg #7500 i #7512, domini públic). Edició escolar en 16 capítols (c1901–c1916), de l'arribada a l'Alm fins que la Clara camina. Tres nivells, 643 cartes (134 de frase feta), repte per capítol, repte final de 16 preguntes i carta especial. Títol propi. Il·lustracions antigues a tots els capítols (Maria Louise Kirk, Jessie Willcox Smith i Ludwig Halauska). Sense àudio (veu de l'ordinador). Detall a `CANVIS_2026-12-24_v1.19.md`.

## v1.18.0 — 2026-12-23

- **Biblioteca 3D amb materials nous**, dibuixats amb un shader propi (`src/materials-3d.js`, cap imatge ni codi de tercers): fusta amb veta diferent a cada post, paret de pedra i llibres enquadernats (llom corbat, nervis, teixuets, títols i filets daurats, pàgines vistes per dalt, alguns de recolzats).
- **Arreglat:** els llibres jugables s'encavalcaven amb els de farciment (l'espai reservat era per a 7 i n'hi ha 16). Ara es calcula segons quants n'hi ha.
- Si l'ordinador va just (menys de 40 fps), el 3D baixa sol la resolució abans de proposar el mode lleuger. `?materials=classics` mostra els materials d'abans. Detall a `CANVIS_2026-12-23_v1.18.md`. Marca de versió dels CSS/JS a `?v=1.18.0`.

## v1.17.0 — 2026-12-22

- **Catorzè llibre: *En Nils i les oques salvatges*** (Selma Lagerlöf, 1906–1907; traducció anglesa de Velma Swanston Howard, Gutenberg #10935, domini públic). Edició escolar en 14 capítols (c1801–c1814), del follet que encanta en Nils fins al comiat de les oques. Tres nivells, 568 cartes (130 de frase feta), repte per capítol, repte final de 14 preguntes i carta especial. Títol propi. Il·lustracions antigues a tots els capítols (John Bauer, Bruno Liljefors, Oscar Bojesen, Märta Améen i un gravat del Rijksmuseum). Sense àudio (veu de l'ordinador).
- 14 agents traductors, 25 paràgrafs del Temerari enriquits i **2 voltes de revisió**; registre a `data/nils/revisio/`. Detall a `CANVIS_2026-12-22_v1.17.md`. Motius de carta nous. Marca de versió dels CSS/JS a `?v=1.17.0`.

## v1.16.0 — 2026-12-21

- **Tretzè llibre: *La reina de les neus i altres contes*** (H. C. Andersen; traducció anglesa de H. B. Paull, 1872, Gutenberg #27200, domini públic). 14 capítols (c2101–c2114): *La reina de les neus* sencera i set contes més (*L'aneguet lleig*, *El soldadet de plom*, *El vestit nou de l'emperador*, *La princesa i el pèsol*, *La nena dels llumins*, *El rossinyol* i *La Polzeta*). Tres nivells, 505 cartes (92 de frase feta), repte per capítol, repte final de 14 preguntes i carta especial. Il·lustracions antigues a tots els capítols (W. Heath Robinson, Vilhelm Pedersen, Hans Tegner). Sense àudio (veu de l'ordinador).
- **2 voltes de revisió** (≈ 130 + 19 correccions verificades). Detall a `CANVIS_2026-12-21_v1.16.md`. Marca de versió dels CSS/JS a `?v=1.16.0`.

## v1.15.1 — 2026-12-15

- **Racó de lectura (mode lleuger): els llibres ja no surten dels prestatges.** Amb 12 llibres disponibles, tots anaven a la lleixa de dalt i els últims quedaven fora de la fusta, «flotant». Ara els disponibles es reparteixen entre les dues lleixes (els d'«aviat» van al final de la de baix) i cada lleixa ajusta l'amplada de les tapes perquè no passi de 420 px, de manera que hi caben més llibres en el futur. Provat en horitzontal i en mòbil, sense errors a la consola. Marca de versió dels CSS/JS a `?v=1.15.1`.

## v1.15.0 — 2026-12-13

- **Dotzè llibre: *El jardí amagat*** (F. H. Burnett, *The Secret Garden*, 1911; Gutenberg #113, domini públic). Edició escolar en 13 capítols del joc (c1101–c1113; 11 capítols de l'original), tres nivells, 583 cartes (123 de frase feta), repte per capítol, repte final de 13 preguntes i carta especial. Títol propi. Il·lustracions de domini públic a 11 capítols: Maria Louise Kirk (1911), Charles Robinson (1912) i obres d'època (North, Egg, Wimperis, Thorburn, Sargent, Klimt). Sense àudio (veu de l'ordinador).
- 13 agents traductors, Temerari enriquit al c1111 i **2 voltes de revisió** (≈ 130 + 9 correccions verificades); registre a `data/jardi/revisio/`. Detall a `CANVIS_2026-12-13_v1.15.md`.
- Eines: `tools/prova_reptes.py` (prova completa de reptes per a qualsevol llibre); `tools/prova_llibre.py` en mode lleuger. Motius de carta nous (llavor, heura, landa, pit-roig, guineu, flauta…). Marca de versió dels CSS/JS a `?v=1.15.0`.

## v1.14.0 — 2026-12-12

- **Onzè llibre: *Anna de les Teules Verdes*** (L. M. Montgomery, *Anne of Green Gables*, 1908; Gutenberg #45, domini públic). Edició escolar en 13 capítols del joc (c1401–c1413; 11 capítols de l'original), tres nivells, 417 cartes (97 de frase feta), repte per capítol, repte final de 13 preguntes i carta especial. Títol escollit per Robert. Il·lustracions antigues de domini públic a 10 capítols (coberta de George Gibbs 1908, gravats de Doré i Homer, pintures d'Inness, Whistler, Sargent, Homer, Cassatt, Van Gogh i Cézanne). Sense àudio (veu de l'ordinador).
- 13 agents traductors, nivell Prudent reescrit a 9 capítols (era idèntic al Valent) i **2 voltes de revisió**; registre a `data/anne/revisio/`. Detall a `CANVIS_2026-12-12_v1.14.md`.
- **Il·lustracions noves en altres llibres:** *Peter Pan i la Wendy* passa de 2 a 14 capítols il·lustrats (dibuixos d'Oliver Herford de *The Peter Pan Alphabet*, 1907, i Arthur Rackham, 1906); *Històries de la jungla* c506 (J. C. Dollman, 1903) i c507 (J. L. Kipling, 1895). Crèdits de gravat actualitzats (també *Una nadala de fantasmes*, amb Rackham).
- Motius de carta nous (llacet, pastanaga, gerd, lliri, narcís…). Marca de versió dels CSS/JS a `?v=1.14.0`.

## v1.13.0 — 2026-12-11

- **Desè llibre: *Una nadala de fantasmes*** (Charles Dickens, *A Christmas Carol*, 1843; Gutenberg #46, domini públic). Llibre sencer: les 5 «staves» en 11 capítols del joc (c1701–c1711), tres nivells, 511 cartes (94 de frase feta), repte per capítol, repte final d'11 preguntes i carta especial. Il·lustracions de John Leech (1843) i, als capítols 4, 7 i 9, d'Arthur Rackham (1915). Sense àudio (veu de l'ordinador).
- 11 agents traductors i **2 voltes de revisió** amb verificació de cada troballa: ≈ 85 + 22 correccions; registre a `data/nadal/revisio/`. Detall a `CANVIS_2026-12-11_v1.13.md`.
- *Històries de la jungla* c507: «enmudir» → «emmudir». Motius de carta nous (fantasma, cadena, neu, indiot, púding…). Marca de versió dels CSS/JS a `?v=1.13.0`.

## v1.12.0 — 2026-12-10

- **Novè llibre: *En Pinotxo, el titella de fusta*** (Carlo Collodi, *Le avventure di Pinocchio*, 1883; Gutenberg #52484, ed. Bemporad 1902, domini públic). **Primer llibre traduït directament de l'italià.** Llibre sencer: els 36 capítols originals en 21 capítols del joc (c1601–c1621), tres nivells, 805 cartes (203 de frase feta), repte per capítol, repte final de 21 preguntes i carta especial. Il·lustracions de Carlo Chiostri (1902). Sense àudio (veu de l'ordinador).
- 21 agents traductors en paral·lel i **3 voltes de revisió** (llengua, fidelitat a l'italià, cartes) amb verificació de cada troballa: 146 + 40 + 29 correccions de substància; registre a `data/pinotxo/revisio/`. Detall a `CANVIS_2026-12-10_v1.12.md`.
- El lector mostra «Original (IT)» i `lang="it"` quan el llibre té `idioma: "it"` a `src/llibres.js`. `revisa_llibre.py` accepta diàlegs amb guió llarg a l'original. Motius de carta nous (nas, fusta, grill, ruc, tauró, circ…).
- Marca de versió dels CSS/JS a `?v=1.12.0`.

## v1.11.0 — 2026-11-22

- **Vuitè llibre: *L'illa del tresor*** (R. L. Stevenson, *Treasure Island*, Gutenberg #120, domini públic): edició escolar en 15 capítols en tres nivells (c701–c715; 15 dels 34 capítols de l'original, sencers), 598 cartes (113 de frase feta), repte per capítol, repte final de 15 preguntes i carta especial. Il·lustracions de Georges Roux (1885) i Walter Paget (1899); c711 sense il·lustració. Sense àudio (veu de l'ordinador).
- 15 agents traductors, Temerari enriquit i 3 voltes de revisió (llengua, fidelitat, cartes) amb ≈ 120 correccions verificades: detall a `CANVIS_2026-11-22_v1.11.md` i `data/tresor/REVISIO.md`.
- Marca de versió dels CSS/JS a `?v=1.11.0`.

## v1.10.0 — 2026-11-20

- **Setè llibre: *Peter Pan i la Wendy*** (J. M. Barrie, *Peter and Wendy*, Gutenberg #16, domini públic): edició escolar en 14 capítols en tres nivells (c601–c614; s'ometen els capítols VII–X de l'original), 644 cartes, repte per capítol, repte final de 14 preguntes i carta especial. Estereotips d'època adaptats (la tribu, sense mots racistes). Dos dibuixos d'Oliver Herford (1907).
- 14 agents traductors i 2 voltes de revisió (llengua, fidelitat, cartes) amb ≈ 150 correccions verificades: detall a `CANVIS_2026-11-20_v1.10.md` i `data/peterpan/REVISIO.md`.
- `tools/desmarca_carta.py` esborra entrades de glossari de diverses línies; eina nova `tools/substitueix_aparellar.py`.
- Marca de versió dels CSS/JS a `?v=1.10.0`.

## v1.9.0 — 2026-11-20

- ***Històries de la jungla* completes** (Rudyard Kipling, *The Jungle Book*, Gutenberg #236, domini públic): els tres relats d'en Mowgli i «Rikki-Tikki-Tavi» en 12 capítols en tres nivells (c501–c512; abans només c501–c504), 503 cartes (88 de frase feta), repte per capítol, **repte final de 12 preguntes** i carta especial. Sense àudio (veu de l'ordinador). Esborrany pendent de revisió humana.
- Fet en mode autònom (rutina programada): 8 agents traductors, 2 voltes de revisió (llengua, fidelitat, cartes) amb ≈ 110 correccions verificades: detall a `CANVIS_2026-11-20_v1.9.md` i `data/jungla/REVISIO.md`.
- Marca de versió dels CSS/JS a `?v=1.9.0`.

## v1.8.2 — 2026-11-19

- Racó del mode lleuger **centrat** vertical i horitzontalment a l'espai lliure entre el títol i el peu (abans quedava enganxat a baix); al mòbil ja no toca els botons.
- El crèdit «il·lustrat amb IA (Gemini)» passa de la portada als Termes d'ús (apartat de components de tercers) i al README.
- Marca de versió dels CSS/JS a `?v=1.8.2`.

## v1.8.1 — 2026-11-19

- **Mode lleuger nou: racó de lectura.** La prestatgeria 2D deixa de partir-se en dues files: ara és un racó amb una finestra de nit (lluna, turons i un poblet), una gata calicó adormida i una espelma a l'ampit, i dues lleixes (dalt els llibres per llegir, baix els que arribaran). L'escena s'escala sencera a qualsevol pantalla; en mòbil vertical, els prestatges van a dalt i la finestra a sota.
- **Més lleuger:** la brillantor dels llibres disponibles ja no redibuixa cada fotograma (només canvia l'opacitat d'una capa). Les tres il·lustracions pesen 37 KB en total (WebP).
- Il·lustracions del racó generades amb IA (Google Gemini) i indicades al peu de la pantalla; originals i eina de retall a `tools/raco/`. Detall a `CANVIS_2026-11-19_v1.8.1.md`.
- *Històries de la jungla* es publica a mig fer, a petició de Robert: només els capítols c501–c504 (esborrany); la resta arribarà més endavant.

## v1.8.0 — 2026-11-14

- **Cinquè llibre: *La Dorothy i el mag d'Oz*** (L. Frank Baum, *The Wonderful Wizard of Oz*, Gutenberg #55, domini públic): el llibre sencer (24 capítols originals) en 17 capítols en tres nivells (c401–c417), 643 cartes (111 de frase feta), repte per capítol, repte final de 17 preguntes i carta especial. Sense àudio (veu de l'ordinador). Esborrany pendent de revisió humana.
- Il·lustracions de W. W. Denslow (1900), domini públic. Biblioteca 3D: llibre «Wizard of Oz» disponible.
- Fet en mode autònom amb el protocol de llibre nou (17 agents traductors, 3 voltes de revisió verificades, ≈ 130 correccions aplicades): detall a `CANVIS_2026-11-14_v1.8.md` i `data/oz/REVISIO.md`.

## v1.7.0 — 2026-11-14

- **Quart llibre: *Alícia a l'altra banda del mirall*** (Lewis Carroll, *Through the Looking-Glass*, Gutenberg #12, domini públic): el llibre sencer en 12 capítols en tres nivells (c301–c312), 528 cartes (85 de frase feta), repte per capítol, repte final de 12 preguntes i carta especial. Sense àudio (veu de l'ordinador). Esborrany pendent de revisió humana.
- Poema *Jabberwocky* recreat en català («Xerrafera», amb mots inventats propis que en Humpty Dumpty explica a c306); jocs de paraules reinventats; acròstic final ALICE PLEASANCE LIDDELL com a l'original.
- Gravats de John Tenniel (1871), domini públic. Biblioteca 3D: llibre «Looking-Glass» disponible.
- Fet en mode autònom amb el protocol de llibre nou (12 agents traductors, 2 voltes de revisió verificades, 26 correccions aplicades): detall a `CANVIS_2026-11-14_v1.7.md` i `data/mirall/REVISIO.md`.

## v1.6.3 — 2026-11-13

- **Revisió de gramàtica dels 33 capítols** amb l'agent `revisor-catala` (Haiku), cada troballa verificada: ≈ 30 correccions (concordances, tracte, castellanismes, cartes i pistes dels reptes) i ≈ 45 falses alarmes descartades i afegides a la guia. Resum: `data/revisio-gramatica/RESUM.md`.
- **Príncep c104:** l'original anglès (botó «Original (EN)») anava desfasat dos paràgrafs; arreglat. `revisa_llibre.py` ara detecta aquests desfasaments.

## v1.6.2 — 2026-11-13

- **Accents diacrítics segons l'Ortografia de l'IEC (2016)** als tres llibres: 187 grafies antigues corregides (*sóc* → *soc*, *dóna* → *dona*, *adéu* → *adeu*, *vénen* → *venen*, *fóra* → *fora*, *bóta* → *bota*). Només queden els 15 diacrítics vigents.
- Comprovació automàtica nova `tools/diacritics.py` (llista completa, també derivats i compostos); `revisa_llibre.py` ara ho compta com a **error**.
- Guia de gramàtica per a revisors (`docs/REVISIO-GRAMATICA.md`: normativa, errors trobats, falses alarmes) i agent revisor Haiku `revisor-catala` (provat en dos capítols; 4 correccions més a c105: tracte, temps verbal, una carta i una pista del repte).
- Protocol de llibre nou, guia d'estil i instruccions del projecte actualitzats amb aquestes comprovacions.

## v1.6.1 — 2026-11-13

- *El Príncep Feliç*: arreglades les 9 cartes que sortien repetides en dos capítols (murmurar, claveguera, escarlata, distingit, alcalde, polsos, passerell, xemeneia, gelada); cada una queda només al primer capítol on surt i l'aparellar dels reptes afectats (c103, c104, c105) s'ha refet. `revisa_llibre.py princep`: 0 errors.
- La fitxa de la web esmenta els tres llibres i «més de 1.000 cartes».

## v1.6.0 — 2026-11-13

- **Tercer llibre: *Contes perquè sí*** (Rudyard Kipling, *Just So Stories*, Gutenberg #2781, domini públic): 13 capítols en tres nivells (c201–c213), 529 cartes (100 de frase feta), repte per capítol, repte final de 13 preguntes i carta especial. Sense àudio (veu de l'ordinador). Esborrany pendent de revisió humana.
- Il·lustracions de Joseph M. Gleeson (1912) i dibuixos de Kipling (1902), domini públic. Conte del Lleopard saltat (racisme d'època).
- Fet amb el protocol de llibre nou (agents traductors en paral·lel i dues voltes de revisió verificades): detall a `CANVIS_2026-11-13_v1.6.md` i `data/justso/REVISIO.md`.

## v1.5.3 — 2026-11-13

- **7 cartes de frase feta més** al Príncep: posar-se bo (c101); al capdavall, a canvi d'or, trencar-se el cor (c103); a l'instant (c104); anar a parar (c106); val més que (c107). Total: 276 cartes, 26 de frase feta; ja no en queda cap de coneguda sense carta.

## v1.5.2 — 2026-11-13

- **9 cartes noves de frase feta** al Príncep: ben mirat, no tenir ni cèntim (c101); de cop, per fi (c104); tenir barra, a bots i barrals, fer un cop de cua, de debò (c106); plorar sobre la llet vessada (c107). Total: 269 cartes, 19 de frase feta.
- Lliçons per fer els capítols bé a la primera: `docs/NOU-CAPITOL.md` (última secció).

## v1.5.1 — 2026-11-13

- **Temerari enriquit** a tots els capítols d'*El Príncep Feliç* (c101–c108): vocabulari i sintaxi més rics en 10–19 paràgrafs per capítol (`tools/princep/cNNN_ric.py`); Prudent i Valent no canvien.
- **Revisió gramatical dels 8 capítols** (agents Haiku + verificació manual contra l'original): «Era daurada de cap a peus», concordances, preposicions, accents i una mala traducció («com t'anava»).
- **Cartes noves de frase feta**: de cap a peus, anar de dret al gra, a mitja veu (c101), ni piu, com soques (c108). Total: 260 cartes al llibre.
- **Animació d'obertura** també per al llibre del Príncep des del prestatge 3D (abans només s'animava el llibre actiu).
- **Publicat** a la còpia pública i a la web (Biblioteca màgica), amb els dos llibres; encara sense àudio al Príncep.

## v1.5 — 2026-11-13

- **Segon llibre: *El Príncep Feliç i altres contes*** (Oscar Wilde, Gutenberg #902, domini públic): 8 capítols en tres nivells (c101–c108: El Príncep Feliç en 2 parts, El Rossinyol i la Rosa, El Gegant Egoista, El Fidel Amic en 2 parts, El Coet Extraordinari en 2 parts), amb glossari/cartes (≈300 paraules en total), repte per capítol (5 preguntes + aparellar 6/8/8), **repte final del llibre** (8 preguntes) i carta especial del llibre. **Sense àudio encara** (es llegeix amb la veu del navegador). Esborrany pendent de revisió.
- **Il·lustracions de Walter Crane i G. P. Jacomb-Hood (1888, domini públic)** a l'obertura de cada capítol.
- **Fase 0 multillibre**: `src/llibres.js` (manifest), selecció de llibre amb `?llibre=princep` (o des del prestatge 3D), capítols carregats per llibre, claus de desament separades per llibre, «Capítol N» per camp `numero`. Alícia no canvia.
- El selector de capítol manté el mode de lectura en canviar de capítol.
- Eines noves: `tools/genera_capitol.py <llibre> <cap>` i `tools/princep/`.

## v1.4 — 2026-11-06

- **Àudio dels capítols 5, 6 i 7** (Joana i Enric, F0, 48 kbps): 1.560 mp3 de text i 538 de cartes. Ara tenen àudio real els capítols 1 a 7; els 8 a 12, a partir del desembre (quota F0).

## v1.3 — 2026-11-06

- **Tot el llibre en text: capítols 4 a 12** d'*Alice's Adventures in Wonderland* en tres nivells, amb glossari (≈80–95 paraules per capítol), repte (5 preguntes + aparellar 6/8/8) i cartes. Poemes en versions rimades pròpies i jocs de paraules adaptats al català (llista a `docs/PLA-ACABAR-ALICIA.md` i als `CANVIS_*`). Esborrany pendent de revisió.
- **Àudio** del capítol 4 generat (Joana i Enric, F0, ara a 48 kbps). Els capítols 5–12 es generen per tandes (quota F0 mensual); mentrestant es llegeixen amb la veu del navegador.
- **Gravats de John Tenniel** (1865, domini públic) a l'obertura de cada capítol.
- **Repte final del llibre** (12 preguntes, una per capítol) i pantalla «Has acabat el llibre!» amb una carta especial nova a l'àlbum.
- Capítol 2: «Duquesa» corregit a «Duquessa» (text i àudio d'aquell paràgraf).
- La biblioteca indica «tots els capítols».

## v1.2 — 2026-11-01

- **Capítol 3** (*Una cursa sense guanyador*, la cursa Caucus i la història del Ratolí): traducció en tres nivells (48 paràgrafs, un poema), glossari de 87 paraules (inclosos tres jocs de paraules adaptats: «sec», «tenir cua» i «no / nus»), repte (5 preguntes + aparellar 6/8/8) i cartes. **Àudio generat** amb Joana i Enric (F0).
- Pronunciacions noves per a Edwin, Morcar, Stigand, Canterbury i Atheling.
- La biblioteca indica «capítols 1, 2 i 3».

## v1.1 — 2026-10-26

- **Capítol 2** (*Un bassal de llàgrimes*): traducció en tres nivells, glossari de 96 paraules, repte (5 preguntes + aparellar) i 97 cartes. **Àudio generat** (Joana i Enric, F0): 156 mp3 de text + 192 de cartes. La frase en francès es diu en català («On és la meva gata?»).
- **Selector de capítol** a la barra; l'àlbum recull les cartes de tots els capítols (filtre per capítol).
- Suport per a **poemes** (versos amb salts de línia).
- **Arxivador de l'àlbum** a la biblioteca: la caixa ara arriba fins a dalt i conté el calaix superior i la placa «Àlbum de paraules» (abans en sobresortien).
- Eines per capítol (`--cap`, `build_audio_data.js cNN`) i guies a `docs/`.

## v1.0 — 2026-10-24

Primera versió numerada. Capítol 1 d'*Alice's Adventures in Wonderland* en català.

- **Contingut:** tres nivells (Prudent, Valent, Temerari), glossari de 107 paraules, mini-repte (5 preguntes amb pistes i aparellar paraules) i àlbum de 108 cartes.
- **Lector:** llibre obert de dues pàgines amb gir 3D, text justificat, marcapàgines automàtic, mode «Text llarg» i vista d'una pàgina per a mòbil.
- **Mini-repte** en forma de llibre obert (pregunta a l'esquerra, respostes a la dreta) que gira la fulla entre vistes; el sobre de cartes s'ha de descobrir sencer abans de continuar.
- **Narració** en tres nivells i dues veus sintètiques (Joana i Enric, Azure AI Speech), amb ressalt de la frase que sona i àudio de cada carta.
- **Música generativa** (7 peces) i **so de pàgina** generats per codi.
- **Biblioteca 3D** amb lluernes i obertura del llibre coherent amb el lector.
- **Drets i versió:** `LICENSE`, avís de drets al codi, peu legal i número de versió visibles.
