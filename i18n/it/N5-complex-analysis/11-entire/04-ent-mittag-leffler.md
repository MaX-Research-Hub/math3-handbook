---
title: Il teorema di Mittag-Leffler
source: content/N5-complex-analysis/11-entire/04-ent-mittag-leffler.md
source_hash: "aefb4647"
translator: agent
reviewed_by: ""
---

Il teorema di Weierstrass prescrive gli zeri. La stessa domanda per i poli richiede una funzione meromorfa con poli dati e parti principali date. La risposta ha la stessa forma: una somma delle parti principali, ciascuna corretta da un polinomio in modo che la serie converga.

## Parti principali date

Una [[principal-part|parte principale]] in un punto $b$ è una somma finita $\sum_{k=1}^{m} c_k (z - b)^{-k}$, un polinomio senza termine costante in $\frac{1}{z - b}$.

::: theorem thm:ent-mittag-leffler (Teorema di Mittag-Leffler) {lean="none: the theorem of Mittag-Leffler for meromorphic functions is not in Mathlib; the proof is long"}
Siano $b_1, b_2, \dots$ punti distinti con $|b_n| \to \infty$, e sia $h_n(z)$ una parte principale in $b_n$ per ogni $n$. Allora esistono polinomi $q_n$ tali che
$$ f(z) = \sum_{n=1}^{\infty} \big( h_n(z) - q_n(z) \big) $$ {#eq:ent-mittag-leffler}
converge localmente uniformemente su $\mathbb{C}$ privato dei punti $b_n$. La funzione $f$ è meromorfa su $\mathbb{C}$, i suoi poli sono i punti $b_n$, e la sua parte principale in $b_n$ è $h_n$. Ogni funzione meromorfa su $\mathbb{C}$ con questi poli e queste parti principali è $f + \varphi$ con $\varphi$ intera.
:::

::: proof
Se qualche $b_n$ è $0$, poni $q_n = 0$ per esso. Per $b_n \ne 0$, la funzione $h_n$ è olomorfa sul disco $D(0, |b_n|)$, quindi la sua serie di Taylor in $0$ converge uniformemente sul disco più piccolo $|z| \le |b_n|/2$ (per il @thm:cif-analytic). Sia $q_n$ una somma parziale di questa serie con
$$ |h_n(z) - q_n(z)| \le 2^{-n} \qquad \text{per } |z| \le |b_n|/2 . $$
Fissa $r > 0$. Solo un numero finito di $n$ ha $|b_n| < 2r$. Per gli altri $n$, i termini dell'@eq:ent-mittag-leffler sono olomorfi su $D(0, 2r)$ e limitati da $2^{-n}$ su $|z| \le r$. Per il criterio di Weierstrass la loro somma converge uniformemente su $|z| \le r$ e per il @thm:cif-weierstrass è olomorfa su $D(0, r)$. I termini con $|b_n| < 2r$, in numero finito, sono meromorfi, e $h_n - q_n$ ha parte principale $h_n$ in $b_n$ e nessun altro polo. Quindi su $D(0, r)$ la funzione $f$ è meromorfa con i poli e le parti principali dati. Poiché $r$ è arbitrario, ciò vale su $\mathbb{C}$.

Se $F$ è un'altra funzione con queste proprietà, allora $F - f$ ha parte principale $0$ in ogni $b_n$. Quindi le sue singolarità sono eliminabili, e si estende a una funzione intera $\varphi$.
:::

Il **teorema di Mittag-Leffler** è il gemello additivo del teorema di Weierstrass. I polinomi $q_n$ svolgono il ruolo degli esponenziali nei fattori elementari. Se $\sum_n \sup_{|z| \le r} |h_n(z)| < \infty$ per ogni $r$, nessuna correzione è necessaria, e $q_n = 0$ funziona.

La @fig:ent-mittag-leffler mostra il caso più semplice in cui servono correzioni: un polo semplice con residuo $1$ in ogni intero positivo. La somma $\sum_{n \ge 1} \frac{1}{z - n}$ diverge in ogni $z$, poiché i suoi termini sono vicini a $-\frac{1}{n}$. Il primo termine di Taylor di $\frac{1}{z - n}$ in $0$ è la costante $-\frac{1}{n}$, e con $q_n = -\frac{1}{n}$ i termini diventano
$$ \frac{1}{z - n} + \frac{1}{n} = \frac{z}{n (z - n)} , $$
che sono al più $\frac{2r}{n^2}$ su $|z| \le r$ per $n \ge 2r$.

::: figure fig:ent-mittag-leffler {fig=n5-ent-mittag-leffler width=0.84 panels=2}
(a) La funzione $f(x) = \sum_{n \ge 1} \big( \frac{1}{x - n} + \frac{1}{n} \big)$ per $-1 < x < 4.6$, con i suoi poli in $1$, $2$, $3$ e $4$ (linee tratteggiate) e $f(0) = 0$. (b) Le somme parziali in $x = 0.3$ per $N = 1, \dots, 40$ termini, senza i termini $\frac{1}{n}$ (punti vuoti) e con essi (pieni). I primi decrescono come $-\log N$, i secondi si stabilizzano a $f(0.3) = -0.643$.
:::

## Due serie

La cotangente dell'@eq:ent-cotangent è di questa forma, con poli in tutti gli interi e parti principali $\frac{1}{z - n}$:
$$ \pi \cot \pi z = \frac{1}{z} + \sum_{n \ne 0} \Big( \frac{1}{z - n} + \frac{1}{n} \Big) . $$
Raggruppando $n$ con $-n$ le correzioni si cancellano, e si ritrova l'@eq:ent-cotangent. I quadrati non richiedono correzioni.

::: example ex:ent-sine-squares (Il quadrato inverso del seno)
Per $z \in \mathbb{C} \setminus \mathbb{Z}$,
$$ \frac{\pi^2}{\sin^2 \pi z} = \sum_{n \in \mathbb{Z}} \frac{1}{(z - n)^2} . $$ {#eq:ent-sine-squares}
La dimostrazione della @prop:ent-cotangent ricavava questa formula dal Capitolo 6. Ecco una seconda dimostrazione, con il metodo che identifica la maggior parte delle serie di questo tipo. Sia $g$ la differenza tra il primo e il secondo membro. Il secondo membro converge localmente uniformemente fuori da $\mathbb{Z}$, per confronto con $\sum 1/n^2$.

In primo luogo, $g$ è intera. Entrambi i membri hanno periodo $1$. In $0$, la serie @eq:res-cot-series dà $\pi \cot \pi z = \frac{1}{z} - \frac{\pi^2}{3} z + \cdots$. Poiché la derivata di $\pi \cot \pi z$ è $-\pi^2/\sin^2 \pi z$, il primo membro è $\frac{1}{z^2} + \frac{\pi^2}{3} + \cdots$, con parte principale $\frac{1}{z^2}$. Il secondo membro ha la stessa parte principale. Per il periodo, lo stesso vale in ogni intero, quindi tutte le singolarità di $g$ sono eliminabili.

In secondo luogo, $g$ è limitata. Sia $z = x + iy$ con $0 \le x \le 1$. Allora $|\sin \pi z|^2 = \sin^2 \pi x + \sinh^2 \pi y$, quindi il primo membro tende a $0$ al crescere di $|y|$. Per $n \ne 0$ il termine di indice $n$ nel secondo membro è al più $\frac{1}{(|n| - 1)^2 + y^2}$, mentre per $n = 0$ è al più $\frac{1}{y^2}$. Così anche il secondo membro tende a $0$. Dunque $g$ è limitata sulla striscia $0 \le x \le 1$ per $|y| \ge 1$, e sulla parte compatta con $|y| \le 1$ per continuità. Per il periodo, $g$ è limitata su $\mathbb{C}$.

Per il [[liouville-theorem|teorema di Liouville]], $g$ è costante, e il limite per $y \to \infty$ mostra che la costante è $0$.
:::

## Rapporti di funzioni intere

Una funzione meromorfa su $\mathbb{C}$ può avere infiniti poli, come $\pi \cot \pi z$. È pur sempre un rapporto di due funzioni intere.

::: theorem thm:ent-quotient (Le funzioni meromorfe sono rapporti) {lean="none: rests on thm:ent-weierstrass"}
Sia $f$ meromorfa su $\mathbb{C}$. Allora $f = g/h$ con $g$ e $h$ intere, e $h$ può essere scelta con zeri esattamente nei poli di $f$, con gli stessi ordini.
:::

::: proof
I poli di $f$ non hanno punto di accumulazione in $\mathbb{C}$, quindi sono finiti in ogni disco, e si possono elencare come $b_n$ con $|b_n| \to \infty$. Per il @thm:ent-weierstrass esiste una funzione intera $h$ i cui zeri sono i $b_n$, con gli ordini dei poli. Allora $g = fh$ è olomorfa fuori dai $b_n$. In $b_n$, il polo di ordine $k$ di $f$ incontra lo zero di ordine $k$ di $h$, quindi la singolarità di $g$ è eliminabile. Dunque $g$ è intera e $f = g/h$.
:::

Lo stesso vale su qualsiasi regione, con funzioni olomorfe sulla regione al posto delle funzioni intere (@exr:ent-quotient-region). Per $f = \pi \cot \pi z$ si può prendere $h = \sin \pi z$ e $g = \pi \cos \pi z$.

::: check chk:ent-mittag-leffler
1. Dai una funzione meromorfa su $\mathbb{C}$ con un polo doppio e parte principale $\frac{1}{(z - n)^2}$ in ogni intero $n \ge 1$, e nessun altro polo.
2. Perché i termini $\frac{1}{z - n}$ per $n \ge 1$ richiedono correzioni, mentre i termini $\frac{1}{(z - n)^2}$ non le richiedono?
3. Scrivi $\tan z$ come rapporto di funzioni intere, ed elencane i poli.
:::
