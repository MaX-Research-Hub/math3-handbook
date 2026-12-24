---
title: Triangoli congruenti
source: content/S16-euclidean-geometry/02-congruent-triangles/index.md
source_hash: "87b0d75b"
translator: agent
reviewed_by: ""
---

Unisci tre aste di legno alle loro estremi con dei perni, in modo che possano ruotare. Spingi e tira la struttura come vuoi: conserva la sua forma. Unisci quattro aste in un quadrato nello stesso modo, e il quadrato si piega subito in un rombo, come nella @fig:cgr-opening. I costruttori lo sanno bene: una gru, un ponte e il tetto di un fienile sono fatti di triangoli, e un cancello di quattro barre ha bisogno di una quinta barra in diagonale.

::: figure fig:cgr-opening {fig=s16-cgr-opening width=0.83}
(a) Un triangolo di tre aste mantiene la sua forma. (b) Quattro aste della stessa lunghezza formano un quadrato, e le stesse quattro aste formano anche molti rombi.
:::

Perché un triangolo è rigido e un quadrilatero no? Le tre aste fissano i tre lati. Quindi la domanda è: tre lati determinano l'intero triangolo, anche i suoi angoli? Questo capitolo risponde di sì e lo dimostra come teorema LLL nella @sec:cgr-sss. Lungo la strada dimostra altri due criteri, LAL e ALA, che dicono che tre parti ben scelte di un triangolo determinano le altre tre.

## Obiettivi

Dopo questo capitolo saprai:

1. dire quando due triangoli sono congruenti, e scrivere la congruenza con i vertici nell'ordine corretto;
2. spiegare perché LAL è un assioma, e usarlo nelle dimostrazioni;
3. dimostrare che gli angoli alla base di un triangolo isoscele sono uguali;
4. dimostrare i criteri ALA e LLL a partire da LAL e dagli assiomi del Capitolo 1;
5. dimostrare fatti su lunghezze e angoli con i triangoli congruenti, su due colonne e in forma discorsiva;
6. mostrare con un esempio che LLA non è un criterio, e individuare l'errore in una dimostrazione che si basa su un disegno.

## Che cosa ti serve

Dal Capitolo 1 ti servono gli assiomi del righello, della delle due parti di una retta e del goniometro, e il teorema sugli angoli opposti al vertice. Da S12 Geometria e trasformazioni, Capitolo 5, ti serve l'idea di figure congruenti: due figure sono congruenti quando un movimento del piano trasforma una nell'altra. Questo capitolo sostituisce quell'idea con una definizione che usa solo lunghezze e angoli.

::: note {for=teachers}
Il capitolo si fonda su un solo assioma, LAL (@def:cgr-axiom-sas). Ogni altro criterio è dimostrato a partire da questo, così gli studenti vedono tutta la catena che porta dagli assiomi a uno strumento di lavoro. La dimostrazione di LLL nella @sec:cgr-sss ha tre casi, e una classe può fare insieme il primo caso e leggere gli altri. L'errore più frequente è una congruenza scritta con i vertici nell'ordine sbagliato (@pit:cgr-letter-order). Chiedi la corrispondenza prima della conclusione, come fa la maggior parte degli esercizi. Il secondo errore è usare LLA come criterio (@pit:cgr-ssa). Il @pit:cgr-all-isosceles mostra una falsa dimostrazione il cui errore sta nel disegno. Merita una lezione tutta per sé, perché mostra perché una dimostrazione non può leggere l'ordine di un punto da una figura. Le Sezioni 1-3 richiedono due lezioni, le Sezioni 4 e 5 altre due, e la Sezione 6 una.
:::
