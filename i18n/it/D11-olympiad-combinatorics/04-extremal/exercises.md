---
title: Esercizi
source: content/D11-olympiad-combinatorics/04-extremal/exercises.md
source_hash: "6e34dba5"
translator: agent
reviewed_by: ""
---

::: exercise exr:xtr-choose {level=1}
Per ciascun enunciato, indica un oggetto estremale che lo dimostra e fornisci la dimostrazione. (a) Ogni albero con almeno due vertici ha un vertice di grado 1. (b) In un insieme finito di punti del piano, non tutti su una retta, ci sono tre punti tali che il triangolo da essi formato non contiene altri punti dell'insieme all'interno né sui lati. (c) Nessun insieme non vuoto di interi positivi ha la proprietà che ciascuno dei suoi elementi è la somma di due elementi minori.
:::

::: exercise exr:xtr-integer-board {level=1}
Nell'@ex:xtr-board, supponi che le caselle contengano interi anziché numeri naturali. (a) Dimostra che il risultato vale ancora se ogni numero è almeno $-10$. (b) Dai un'etichettatura con interi diversa da quella nel testo, in cui nessuna riga e nessuna colonna sia costante, e indica quale passo della dimostrazione non funziona.
:::

::: exercise exr:xtr-path-length {level=1}
Sia $G$ un grafo con $\delta(G) = d \ge 1$. Dimostra che $G$ ha un cammino con almeno $d$ archi. Dai un grafo con $\delta(G) = d$ in cui nessun cammino ha più di $d$ archi.
:::

::: exercise exr:xtr-imo1988-chain {level=1}
Verifica che $(240, 27)$ soddisfa $a^2 + b^2 = k(ab + 1)$ per un intero $k$, e trova $k$. Esegui a partire da esso la discesa della Sezione 4, e verifica che termina in $(0, \sqrt k)$ oppure in $(\sqrt k, 0)$.
:::

::: exercise exr:xtr-rearrange-small {level=1}
Per $a = (1, 2, 3, 4)$, trova il minimo e il massimo di $a_1 c_1 + a_2 c_2 + a_3 c_3 + a_4 c_4$ su tutte le disposizioni $c$ dei numeri $1, 2, 3, 4$. Quante disposizioni danno il valore minimo?
:::

::: exercise exr:xtr-pie-even {level=1}
Dimostra che con un numero pari di persone nella battaglia di torte dell'@ex:xtr-pie può accadere che tutti siano colpiti.
:::

::: exercise exr:xtr-descent-three {level=2}
Dimostra che l'equazione $x^2 + y^2 = 3z^2$ non ha soluzioni in interi diverse da $x = y = z = 0$. (Guarda i quadrati modulo 3, e prendi una soluzione con il minor valore positivo di $\lvert z \rvert$.)
:::

::: exercise exr:xtr-sqrt-three {level=2}
Dimostra che $\sqrt3$ è irrazionale per discesa nello stile della Sezione 4: da $\sqrt3 = a/b$, costruisci una frazione per $\sqrt3$ con denominatore positivo più piccolo.
:::

::: exercise exr:xtr-pie-five {level=2}
Nella battaglia di torte dell'@ex:xtr-pie, dimostra che nessuno è colpito da più di cinque torte. (Se $A$ e $B$ lanciano entrambi contro $P$, guarda l'angolo $APB$.)
:::

::: exercise exr:xtr-polygon {level=2}
Un numero finito di punti sta nel piano, almeno tre, a tre a tre non allineati. Dimostra che esiste un poligono i cui vertici sono esattamente questi punti e i cui lati non si intersecano. (Parti dal punto più basso.)
:::

::: exercise exr:xtr-max-principle {level=2}
Ogni casella di una scacchiera $m \times n$ contiene un numero reale. Ogni numero che non si trova sul bordo della scacchiera è la media dei suoi quattro vicini. Dimostra che il numero massimo sulla scacchiera si trova sul bordo.
:::

::: exercise exr:xtr-rearrange-max {level=2}
Nell'@ex:xtr-rearrange, dimostra che la somma $a_1 c_1 + \dots + a_n c_n$ è massima quando $c_1 \le c_2 \le \dots \le c_n$. Deduci che $a_1 b_1 + a_2 b_2 + \dots + a_n b_n \ge a_1 b_n + a_2 b_{n-1} + \dots + a_n b_1$ quando entrambe le successioni sono ordinate in modo crescente.
:::

::: exercise exr:xtr-matching-code {level=2 compute=true}
Usa il programma examples/D11/uncross. Per insiemi casuali di $n$ punti rossi e $n$ punti blu con $n$ da 3 a 7, determina quante volte il processo che elimina gli incroci, avviato da un accoppiamento casuale, si ferma all'accoppiamento di lunghezza minima. Trova anche il numero massimo di scambi che incontri.
:::

::: exercise exr:xtr-lean {level=2 lean=true}
In Lean 4 con Mathlib, usa `Finset.exists_max_image` per dimostrare che un insieme finito non vuoto di numeri reali ha un elemento che è almeno ogni altro elemento. Poi usa `WellFounded.min` per enunciare che ogni insieme non vuoto di numeri naturali ha un elemento minimo, e confronta i due enunciati con il passo 2 della @def:xtr-extremal-principle.
:::

::: exercise exr:xtr-area-four {level=3}
Un numero finito di punti sta nel piano, non tutti su una retta, e ogni triangolo con vertici tra essi ha area al più 1. Dimostra che tutti i punti stanno in un triangolo di area al più 4. (Prendi un triangolo di area massima.)
:::

::: exercise exr:xtr-de-bruijn-erdos {level=3}
Sia $S$ un insieme di $n \ge 3$ punti nel piano, non tutti su una retta. Dimostra che $S$ ha almeno $n$ rette. (Usa il @thm:xtr-sylvester-gallai e induzione su $n$: togli un punto di una retta ordinaria.)
:::

::: exercise exr:xtr-empty-circle {level=3}
Un numero finito di punti sta nel piano, almeno tre e non tutti su una retta. Dimostra che esiste una circonferenza passante per tre dei punti senza alcun altro punto dell'insieme al suo interno. (Prendi una coppia di punti più vicini $A$, $B$, e poi un punto $C$ che rende l'angolo $ACB$ massimo.)
:::

::: exercise exr:xtr-even-cycle {level=3}
Sia $G$ un grafo con $\delta(G) \ge 3$. Dimostra che $G$ ha un ciclo di lunghezza pari. (Prendi un cammino di lunghezza massima e tre vicini del suo primo vertice.)
:::

::: exercise exr:xtr-imo2007 {level=3}
Siano $a$ e $b$ interi positivi tali che $4ab - 1$ divide $(4a^2 - 1)^2$. Dimostra che $a = b$. È il Problema 5 dell'IMO 2007 [@imo2007].
:::

::: exercise exr:xtr-hesse {level=4 source=kelly1986}
Un punto del piano proiettivo complesso è una terna $(x, y, z)$ di numeri complessi, non tutti nulli, dove terne multiple l'una dell'altra danno lo stesso punto. Tre punti sono allineati quando il determinante $3 \times 3$ delle loro terne è 0. Sia $\omega = e^{2\pi i/3}$, e prendi i nove punti $(0, 1, -\zeta)$, $(-\zeta, 0, 1)$ e $(1, -\zeta, 0)$ per $\zeta$ in $\{1, \omega, \omega^2\}$. Dimostra che ogni retta per due dei nove punti ne contiene un terzo, così che il teorema di Sylvester-Gallai non vale sui numeri complessi. Trova il numero di rette.
:::

## Approfondimento

- I tre passi del principio dell'estremo sono scegliere una quantità, verificare che esista un oggetto estremale e usarlo. Prendi tre dimostrazioni di questo capitolo, e discuti con un amico quale passo è stato il più difficile in ciascuna e quali quantità sbagliate avreste provato per prime.
- La Sezione 5 ha presentato una stessa dimostrazione in due modi: un accoppiamento minimo, e un processo che abbassa la lunghezza. Trova un'altra dimostrazione di questo capitolo o del Capitolo 3 che si possa esporre in entrambi i modi, e discuti che cosa dà ciascun modo che l'altro non dà.
- Insegna a un amico la dimostrazione di Kelly del teorema di Sylvester-Gallai. Prima di mostrare la scelta di un punto e una retta, chiedigli di provare con la coppia di punti più vicini, e lascialo scoprire perché non funziona.
- Un piccolo progetto: scrivi un programma che prende un insieme casuale di punti, trova tutte le rette determinate e conta le rette ordinarie. Confronta i conteggi con $n/2$ per molti insiemi di $n$ punti, e cerca insiemi con poche rette ordinarie, come punti su due rette.
