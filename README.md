# Llibre de lectura — Biblioteca màgica

<!-- fitxa-projecte 2026-12-19 -->
> **What:** Reading game in Catalan (1r-2n ESO): public-domain classics in 3 levels, with audio  
> **Status:** published  
> **Where:** `_Claude projects\web-jocs\biblioteca-magica` (personal Drive). Before 2026-12-19: `llibre-de-lectura` in personal Drive  
> **Published:** https://robertpotau.github.io/games/biblioteca-magica/
<!-- /fitxa-projecte -->

Joc de lectura per a alumnat de **1r i 2n d'ESO**: capítols de llibres clàssics en **domini públic**, traduïts al català i adaptats a tres nivells, amb veu, vocabulari marcat i cartes col·leccionables. La portada és una biblioteca en 3D plena de llibres.

**Versió actual: v1.21.0 (2026-12-24)** · disset llibres: ***Alícia al País de les Meravelles*** (Lewis Carroll, 12 capítols, amb àudio als capítols 1–7), ***El Príncep Feliç i altres contes*** (Oscar Wilde), ***Contes perquè sí*** (*Just So Stories*, Rudyard Kipling), ***Alícia a l'altra banda del mirall*** (Lewis Carroll), ***La Dorothy i el mag d'Oz*** (L. Frank Baum), ***Històries de la jungla*** (Rudyard Kipling), ***Peter Pan i la Wendy*** (J. M. Barrie), ***L'illa del tresor*** (R. L. Stevenson), ***En Pinotxo, el titella de fusta*** (Carlo Collodi), ***Una nadala de fantasmes*** (*A Christmas Carol*, Charles Dickens), ***Anna de les Teules Verdes*** (*Anne of Green Gables*, L. M. Montgomery), ***El jardí amagat*** (*The Secret Garden*, Frances Hodgson Burnett), ***La reina de les neus i altres contes*** (Hans Christian Andersen), ***En Nils i les oques salvatges*** (*The Wonderful Adventures of Nils*, Selma Lagerlöf), ***La Heidi i les muntanyes*** (*Heidi*, Johanna Spyri), ***La Irene i els follets de la mina*** (*The Princess and the Goblin*, George MacDonald) i ***La volta al món en vuitanta dies*** (*Le tour du monde en quatre-vingts jours*, Jules Verne). Els capítols sense àudio es poden escoltar amb la veu de l'ordinador.

> *English summary:* a Catalan-language reading game for lower-secondary students. Public-domain classics (now sixteen books, from *Alice's Adventures in Wonderland* to *Treasure Island*, *Pinocchio*, *A Christmas Carol*, *Anne of Green Gables*, *The Secret Garden*, Andersen's *The Snow Queen* and other tales, *The Wonderful Adventures of Nils*, *Heidi* and *The Princess and the Goblin*), translated into Catalan in three levels, with narration (synthetic voices on some chapters, the browser voice elsewhere), highlighted vocabulary, mini-challenges and collectible word cards. Runs entirely in the browser, no server and no data collection. All rights reserved (see [LICENSE](LICENSE)).

## Què inclou

- **Tres nivells de text:** *Prudent* (frases més curtes i vocabulari molt habitual), *Valent* (la traducció de referència) i *Temerari* (vocabulari més ric, frases fetes i expressions literàries).
- **Lector en forma de llibre obert**, amb pàgines que es giren, text justificat, marcapàgines automàtic, mode «Text llarg» i vista d'una pàgina per a mòbil. Opció de tipografia per a lectors principiants.
- **Narració en veu alta** amb dues veus (Joana i Enric), amb **ressalt de la frase que sona**. Clic a una frase per saltar-hi. Control de volum de la veu independent del de la música.
- **Vocabulari marcat amb colors** i targetes de paraula (sinònim més senzill, exemple i botó per escoltar-la).
- **Mini-repte** al final del capítol, també en forma de llibre obert: cinc preguntes amb pistes i un joc per aparellar paraules.
- **Cartes col·leccionables** i àlbum: es guanyen amb els reptes i la lectura.
- **Música i so de pàgina** generats per codi, sense cap enregistrament de tercers.

## Com jugar

No cal instal·lar res ni tenir servidor:

1. Descarrega el repositori (o clona'l).
2. Obre **`index.html`** a l'arrel (o fes doble clic a **`Obrir el joc.bat`** a Windows). S'obre `src/index.html` al navegador.
3. Un navegador modern (Chrome, Edge, Firefox) és suficient. La música i la veu comencen amb el primer clic, com exigeixen els navegadors.

La biblioteca en 3D fa servir WebGL; si l'ordinador va lent, el joc ofereix el **mode lleuger**.

## Estructura

```
index.html          redirigeix a src/index.html
src/                el joc (HTML, CSS, JavaScript, tipografies i three.js)
audio/alice/c01/    narració (mp3): <nivell>/<fem|masc>/pNNN.mp3 i les cartes
LICENSE             drets i material de tercers
```

## Crèdits i material de tercers

- **Textos originals (domini públic, de [Project Gutenberg](https://www.gutenberg.org/)):** *Alice's Adventures in Wonderland* (1865, ebook #11) i *Through the Looking-Glass* (1871, #12), de Lewis Carroll; *The Happy Prince and Other Tales*, d'Oscar Wilde (1888, #902); *Just So Stories* (1902, #2781) i *The Jungle Book* (1894, #236), de Rudyard Kipling; *The Wonderful Wizard of Oz*, de L. Frank Baum (1900, #55); *Peter and Wendy*, de J. M. Barrie (1911, #16); *Treasure Island*, de Robert Louis Stevenson (1883, #120); *Le avventure di Pinocchio*, de Carlo Collodi (edició de 1902, #52484, traduït de l'italià); *A Christmas Carol*, de Charles Dickens (1843, #46); *Anne of Green Gables*, de Lucy Maud Montgomery (1908, #45); *The Secret Garden*, de Frances Hodgson Burnett (1911, #113).
- **Il·lustracions (domini públic a Espanya; detall per capítol a `docs/DRETS.md`):** John Tenniel (1865, 1871); Walter Crane i George Percy Jacomb-Hood (1888); Joseph M. Gleeson (1912) i dibuixos del mateix Rudyard Kipling (1902); W. W. Denslow (1900); John Lockwood Kipling, W. H. Drake i Paul Frenzeny (1894) i John Charles Dollman (1903); Oliver Herford (1907) i Arthur Rackham (1906); Georges Roux (1885–86) i Walter Paget (1899); Carlo Chiostri (1902); John Leech (1843) i Arthur Rackham (1915); George Fort Gibbs (1908), Gustave Doré (1867) i pintures i gravats antics de George Inness, James McNeill Whistler, John Singer Sargent, Winslow Homer, Mary Cassatt, Vincent van Gogh i Paul Cézanne; Maria Louise Kirk (1911) i Charles Robinson (1912), i obres antigues de Marianne North, Augustus Egg, Edmund Wimperis, Archibald Thorburn, John Singer Sargent i Gustav Klimt. La **traducció al català, les adaptacions per nivells, el glossari, els reptes i les cartes** són obra original de Robert Potau Nuñez (amb Claude Code, Anthropic), i estan sota la reserva de drets. El text està encara **en revisió (esborrany)**.
- **Racó de lectura del mode lleuger** (paisatge de la finestra, gata i espelma, `src/img/raco/`): il·lustracions **generades amb IA** (Google Gemini, 2026-11-19), retallades i adaptades per Robert Potau Nuñez. Les imatges generades per IA no tenen autoria humana pròpia; s'indica als [Termes d'ús](https://robertpotau.github.io/termes.html).
- **Veus:** les narracions són **veus sintètiques**, generades amb **Azure AI Speech** (Microsoft): `ca-ES-JoanaNeural` i `ca-ES-EnricNeural`. No són enregistraments de persones.
- **Tipografies** (llicència SIL Open Font 1.1, fitxers de llicència a `src/fonts/`): Merriweather, Alice i Andika.
- **three.js** (llicència MIT, `src/vendor/`).
- **Música i so de pàgina:** generats per codi en aquest joc.

## Llicència i ús

**© 2026 Robert Potau Nuñez. Tots els drets reservats.** Aquest no és programari de codi obert. Es pot veure el codi, però **no es permet copiar, modificar, redistribuir, tornar a publicar, extreure'n recursos ni fer-ne obres derivades** sense permís escrit, tampoc mitjançant eines automàtiques o assistents d'IA, ni usar-lo per entrenar models. Jugar-hi és gratuït i es pot fer servir als centres educatius si s'accedeix per la via oficial. Detall a [LICENSE](LICENSE) i als [Termes d'ús](https://robertpotau.github.io/termes.html).

Les traduccions, adaptacions i versions a mida (per exemple amb el logo d'un centre) són possibles **només com a encàrrec retribuït**, per correu.

## Contribucions

No s'accepten contribucions de codi ni de contingut sense acord previ. Si has trobat un error o tens una proposta, escriu per correu (vegeu més avall). Per a incidències de seguretat, mira [SECURITY.md](SECURITY.md).

## Contacte

Robert Potau Nuñez · robertpotau@gmail.com
