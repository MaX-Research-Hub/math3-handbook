---
title: Due sfere che sembrano uguali
source: content/G9-differential-topology/10-exotic-spheres/01-exot-opening.md
source_hash: "f300f206"
translator: agent
reviewed_by: ""
---

Una varietà chiusa con una funzione di Morse che ha esattamente due punti critici è omeomorfa a una sfera (@thm:mrse-reeb). La dimostrazione incolla due dischi lungo il loro bordo. L'applicazione di incollaggio è un diffeomorfismo $\varphi$ di $S^{n-1}$. Un omeomorfismo dal risultato a $S^n$ manda ogni raggio del secondo disco in un raggio, come nell'@eq:hcob-cone. In generale questa applicazione non è liscia nel centro del disco.

Quindi la dimostrazione lascia aperta una domanda. Forse un'altra applicazione è liscia, e forse nessuna applicazione lo è. Nel 1956 Milnor trovò varietà di dimensione $7$ con una funzione di questo tipo che non sono diffeomorfe a $S^7$ [@milnor1956].

::: definition def:exot-exotic-sphere (Sfera esotica) {lean="none: Mathlib has no example of two smooth structures on one manifold that are proved to be different"}
Una **sfera esotica** di dimensione $n$ è una varietà liscia omeomorfa a $S^n$ e non diffeomorfa a $S^n$ con la sua struttura liscia usuale.
:::

## Che cosa c'è di diverso?

La @fig:exot-opening mostra la situazione per quanto si può mostrare in un disegno in dimensione bassa. Prendi una sfera topologica con due atlanti. Ogni atlante è buono da solo, ma una funzione che è liscia per uno di essi non è liscia per l'altro. Una sfera esotica è una sfera topologica con un secondo atlante di questo tipo. Le carte si accordano in modo liscio tra loro. Ma non si accordano con le carte della sfera usuale, e nessun omeomorfismo della sfera in sé rimedia.

Il disegno può mostrare solo la prima metà. Nelle dimensioni $1$, $2$ e $3$ ogni varietà omeomorfa a $S^n$ è anche diffeomorfa ad essa. Per $n = 1$ questo segue dalla @prop:pou-one-manifolds e per $n = 2$ dal @thm:hndl-surfaces. Per $n = 3$ Moise dimostrò che due 3-varietà omeomorfe sono anche isomorfe come varietà lineari a pezzi [@moise1977]. I teoremi di Munkres e di Whitehead danno poi il diffeomorfismo. Quindi i primi esempi si trovano in dimensioni che non possiamo disegnare.

Le parole richiedono un po' di attenzione. Se $\psi \colon \mathbb{R} \to \mathbb{R}$ è $\psi(x) = x^3$, allora $\{\psi\}$ è un atlante di $\mathbb{R}$ che non si accorda con quello usuale. Ma $\psi$ è un diffeomorfismo da questa nuova retta alla retta usuale. Quindi i due atlanti sono diversi, e le due varietà sono diffeomorfe. Per una sfera esotica chiediamo di più: non deve esistere nessun diffeomorfismo.

## Come possiamo dimostrarlo?

Per dimostrare che due varietà sono diffeomorfe, scriviamo un'applicazione. Per dimostrare che non lo sono, dobbiamo escludere tutte le applicazioni in una volta sola. Per questo ci serve un numero che dipende solo dalla varietà liscia e che assume due valori diversi.

I gruppi di omologia non possono aiutare. Sono gli stessi per spazi omeomorfi, così come il gruppo fondamentale e il prodotto cup. Il numero deve vedere le derivate. Proviene da tre passi.

1. La nostra varietà $M$ di dimensione $7$ è il bordo di una varietà compatta $W$ di dimensione $8$, che conosciamo bene.
2. Supponi che $M$ sia diffeomorfa a $S^7$. Allora possiamo chiudere $W$ con un disco $D^8$ e ottenere una varietà *liscia* chiusa $N$. Se $M$ è solo omeomorfa a $S^7$, otteniamo solo una varietà topologica.
3. Una varietà chiusa liscia di dimensione $8$ soddisfa un'equazione tra interi, il teorema della segnatura @eq:cobd-l-genus. Se $N$ non la soddisfa, allora $M$ non è diffeomorfa a $S^7$.

Quindi cerchiamo una 8-varietà che potrebbe esistere solo come varietà topologica. La @sec:exot-bundles e la @sec:exot-reeb costruiscono dei candidati per $M$ e mostrano che sono sfere topologiche. La @sec:exot-invariant rende precisi i passi 2 e 3, e trova un numero modulo $7$. Una seconda costruzione nella @sec:exot-plumbing parte dalla matrice $E_8$. Poi guardiamo tutte le sfere esotiche di una data dimensione. Insieme alla sfera standard formano un gruppo (@sec:exot-group), e in molte dimensioni il suo ordine è noto (@sec:exot-table).

::: check chk:exot-opening
1. Sia $M$ omeomorfa a $S^7$ con un'applicazione $g$. Dimostra che $S^7$ ha un atlante per cui $g$ è un diffeomorfismo. Perché questo atlante è formato da carte che si accordano in modo liscio tra loro?
2. Quale tra i numeri $\chi(M)$, $\sigma(M)$ e il rango di $H_3(M)$ può distinguere una sfera esotica da $S^n$?
3. Nel passo 2, perché $W \cup D^8$ è ancora una varietà topologica se $\partial W$ è solo omeomorfa a $S^7$?
:::
