---
title: "La curva normale standard"
source: content/S22-statistics/04-normal-curve/02-nor-standard.md
source_hash: "dd432ee7"
translator: agent
reviewed_by: ""
---

La campana della @fig:nor-opening è centrata sul punto 50 e la sua ampiezza dipende dalla deviazione standard 5. In questa sezione prendiamo la campana più semplice, centrata sul punto 0 e con ampiezza 1. Tutte le altre campane si ottengono da questa nella @sec:nor-any.

## La formula

::: definition def:nor-standard (Curva normale standard)
La **curva normale standard** è il grafico della funzione
$$ \varphi(z) = \frac{1}{\sqrt{2\pi}} \, e^{-z^2/2} $$ {#eq:nor-phi}
per ogni numero reale $z$. Il simbolo $\varphi$ è la lettera greca phi.
:::

La variabile è $z$, non $x$, perché nel Capitolo 5 la variabile di questa curva è un punteggio z. Per calcolare $\varphi(z)$, eleva $z$ al quadrato, dimezza il risultato, calcola l'[[natural-exponential|esponenziale naturale]] dell'opposto di questo numero e dividi per $\sqrt{2\pi} \approx 2.5066$. Per esempio,
$$ \varphi(1) = \frac{e^{-1/2}}{\sqrt{2\pi}} \approx \frac{0.6065}{2.5066} \approx 0.2420 . $$

::: remark rem:nor-area-one
Due fatti su questa curva richiedono l'analisi e la probabilità di P1, e questo libro li usa senza dimostrazione. Primo, l'area totale sotto la curva è esattamente 1, quindi è una curva di densità. Secondo, è la curva seguita dalle barre della @fig:nor-opening e di molte altre distribuzioni binomiali. Il numero $\sqrt{2\pi}$ nella formula serve a rendere l'area uguale a 1. Puoi verificare il primo fatto con i rettangoli: gli 80 rettangoli di larghezza 0.1 su $[-4, 4]$, ciascuno con l'altezza della curva nel suo punto medio, hanno area totale 0.99994.
:::

## La forma

| $z$ | 0 | 0.5 | 1 | 1.5 | 2 | 2.5 | 3 | 4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\varphi(z)$ | 0.3989 | 0.3521 | 0.2420 | 0.1295 | 0.0540 | 0.0175 | 0.0044 | 0.0001 |

La tabella mostra che la curva decresce rapidamente. Per $z = 3$ la sua altezza è circa l'1% dell'altezza in 0. La @fig:nor-standard mostra la curva da $-4$ a 4. Dimostriamo ora la forma che la figura mostra.

::: figure fig:nor-standard {fig=s22-nor-standard width=0.95}
La curva normale standard. Il massimo è in $z = 0$, all'altezza 0.399. Decresce da entrambe le parti nello stesso modo e oltre $z = \pm 3$ è quasi sull'asse. I punti contrassegnano le altezze in $z = \pm 1$ e $z = \pm 2$.
:::

::: theorem thm:nor-shape (La forma della curva normale standard)
1. $\varphi(z) > 0$ per ogni $z$.
2. $\varphi(-z) = \varphi(z)$ per ogni $z$: la curva è simmetrica rispetto all'asse $y$.
3. $\varphi$ decresce per $z \ge 0$: se $0 \le a < b$, allora $\varphi(a) > \varphi(b)$. Cresce per $z \le 0$.
4. Il valore massimo di $\varphi$ è $\varphi(0) = \frac{1}{\sqrt{2\pi}} \approx 0.3989$, e $\varphi(z) < \varphi(0)$ per ogni $z \ne 0$.
:::

::: proof
Il numero $e$ è maggiore di 1, poiché $2 < e < 3$. Quindi il @thm:expf-shape si applica alla base $b = e$: la funzione $x \mapsto e^x$ assume solo valori positivi ed è crescente.

1. $e^{-z^2/2} > 0$ e $\sqrt{2\pi} > 0$, quindi il loro rapporto è positivo.

2. $(-z)^2 = z^2$, quindi gli esponenti $-\frac{(-z)^2}{2}$ e $-\frac{z^2}{2}$ sono uguali, e lo sono anche i valori.

3. Sia $0 \le a < b$. Moltiplichiamo $a < b$ per $a \ge 0$ e per $b > 0$: $a^2 \le ab < b^2$. Quindi $-\frac{a^2}{2} > -\frac{b^2}{2}$. Poiché $e^x$ è crescente, $e^{-a^2/2} > e^{-b^2/2}$, e dividere per $\sqrt{2\pi} > 0$ mantiene l'ordine. Ora sia $a < b \le 0$. Allora $0 \le -b < -a$, quindi $\varphi(-b) > \varphi(-a)$ da quanto abbiamo dimostrato. Per il punto 2 questo dice $\varphi(b) > \varphi(a)$, quindi $\varphi$ cresce per $z \le 0$.

4. Sia $z \ne 0$. Se $z > 0$, il punto 3 con $a = 0$ e $b = z$ dà $\varphi(0) > \varphi(z)$. Se $z < 0$, allora $\varphi(z) = \varphi(-z) < \varphi(0)$ per il punto 2 e il caso $-z > 0$. Infine $e^0 = 1$, quindi $\varphi(0) = \frac{1}{\sqrt{2\pi}}$.
:::

Per la @prop:nor-symmetric-median e il punto 2, la mediana della curva normale standard è 0. Anche la sua media è 0, come per ogni curva simmetrica (@rem:nor-mean).

La curva non tocca mai l'asse, per il punto 1. Ma lontano da 0 è così vicina all'asse che l'area che resta là è trascurabile. Nella @sec:nor-areas vedremo che meno dello 0.3% dell'area si trova fuori da $[-3, 3]$.

::: example ex:nor-compare (Confronto di altezze della curva)
Senza calcolatrice, mettiamo in ordine $\varphi(-1.5)$, $\varphi(0.4)$ e $\varphi(1.2)$. Per il punto 2, $\varphi(-1.5) = \varphi(1.5)$. Per il punto 3, $\varphi$ decresce per $z \ge 0$, e $0.4 < 1.2 < 1.5$. Quindi $\varphi(0.4) > \varphi(1.2) > \varphi(-1.5)$. La tabella e una calcolatrice confermano: $0.3683 > 0.1942 > 0.1295$.
:::

::: pitfall pit:nor-not-every-bell (Non ogni campana è normale)
Molte curve hanno la forma di una campana. La curva $y = \frac{1}{\pi(1 + z^2)}$ è simmetrica, ha il massimo in 0 e decresce da entrambe le parti. Ma decresce molto più lentamente: per $z = 4$ ha altezza 0.0187, circa 140 volte l'altezza della curva normale in quel punto. Quindi «a forma di campana» non basta. Una curva normale è la curva della formula @eq:nor-phi, traslata e dilatata.
:::

::: check chk:nor-standard
1. Calcola $\varphi(2)$ con una calcolatrice, con quattro cifre decimali.
2. Senza calcolatrice, qual è maggiore, $\varphi(-0.7)$ o $\varphi(0.9)$? Spiega perché.
3. Esiste un numero $z$ tale che $\varphi(z) = 0.5$? Usa il punto 4 del @thm:nor-shape.
:::
