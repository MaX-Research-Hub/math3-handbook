---
title: Il comportamento al bordo e la funzione di Koebe
source: content/N5-complex-analysis/10-riemann-mapping/07-rmt-boundary.md
source_hash: "37cf7706"
translator: agent
reviewed_by: ""
---

Il teorema di rappresentazione conforme non dice nulla sul bordo. Questa sezione dice che cosa accade al bordo quando il bordo è una curva, e poi dà una stima per la dimensione dell'immagine di un'applicazione iniettiva.

## Regioni di Jordan

Sia $J$ una curva di Jordan. Per il teorema della curva di Jordan (@thm:jordan-curve) il suo complementare ha due componenti, una interna limitata, $U$, e una esterna non limitata, e $J$ è il bordo di ciascuna. Il complementare di $U$ è $J$ insieme all'esterno. Questo insieme è chiuso, connesso e non limitato, quindi $U$ è semplicemente connessa per l'@ex:rmt-complement. Dunque l'interno di una curva di Jordan ammette un'applicazione di Riemann.

::: theorem thm:rmt-caratheodory (Carathéodory) {lean="none: the theorem of Caratheodory on the boundary is not in Mathlib; the proof is long"}
Sia $U$ l'interno di una curva di Jordan $J$ e sia $f \colon U \to \mathbb{D}$ conforme. Allora $f$ si estende a un omeomorfismo di $\bar U = U \cup J$ sul disco chiuso $\bar{\mathbb{D}}$.
:::

Non dimostriamo il teorema qui. Il passo principale mostra che $f^{-1}$ è uniformemente continua su $\mathbb{D}$, con una stima sulle lunghezze delle immagini di piccoli archi di circonferenza, e l'@exr:rmt-caratheodory guida attraverso questo passo.

L'estensione manda $J$ sulla circonferenza unitaria e conserva l'ordine dei punti. Dunque un'applicazione di Riemann di una regione di Jordan è determinata da tre valori al bordo. Scegli tre punti di $J$ in ordine positivo e tre punti della circonferenza unitaria in ordine positivo. Esiste esattamente un'applicazione conforme di $U$ su $\mathbb{D}$ che manda la prima terna sulla seconda, poiché gli automorfismi del disco agiscono sulle terne di punti del bordo come le trasformazioni di Möbius nel @thm:conf-disc-automorphisms.

Per un poligono $P$ il teorema fornisce l'ipotesi della formula di Schwarz-Christoffel (@thm:conf-schwarz-christoffel). Componi un'applicazione di Riemann di $P$ con l'inversa della trasformazione di Cayley. Il risultato è un'applicazione conforme dell'interno di $P$ su $\mathbb{H}$ che si estende al bordo, e la sua inversa manda alcuni punti $x_1 < \dots < x_n$ della retta reale sui vertici. Dunque ogni poligono è l'immagine di $\mathbb{H}$ tramite un integrale di Schwarz-Christoffel. Il teorema dimostra che esistono prevertici opportuni $x_k$, ma non li calcola.

## La funzione di Koebe

La dimensione di una regione semplicemente connessa, vista da un punto, è misurata dal raggio conforme. Per le regioni convesse limitate questo numero è vicino alla distanza dal bordo. La funzione seguente mostra quanto le due possono differire.

::: definition def:rmt-koebe-function (Funzione di Koebe)
La **funzione di Koebe** è
$$ k(z) = \frac{z}{(1 - z)^2} = \sum_{n=1}^{\infty} n z^n, \qquad z \in \mathbb{D}. $$ {#eq:rmt-koebe}
:::

::: lean def:rmt-koebe-function
:::

::: proposition prop:rmt-koebe-image (L'immagine della funzione di Koebe)
La funzione di Koebe è iniettiva su $\mathbb{D}$, con $k(0) = 0$ e $k'(0) = 1$, e $k(\mathbb{D}) = \mathbb{C} \setminus (-\infty, -\frac14]$.
:::

::: proof
Per $z \in \mathbb{D}$ si ha
$$ k(z) = \frac14 \left( \left( \frac{1 + z}{1 - z} \right)^2 - 1 \right). $$
La trasformazione di Möbius $z \mapsto \frac{1 + z}{1 - z}$ manda $\mathbb{D}$ biiettivamente sul semipiano destro $\{ \operatorname{Re} w > 0 \}$. L'applicazione $w \mapsto w^2$ manda il semipiano destro biiettivamente su $\mathbb{C} \setminus (-\infty, 0]$. L'ultimo passo $v \mapsto \frac14 (v - 1)$ manda $\mathbb{C} \setminus (-\infty, 0]$ su $\mathbb{C} \setminus (-\infty, -\frac14]$. Una composizione di applicazioni iniettive è iniettiva. La serie di potenze dà $k(0) = 0$ e $k'(0) = 1$.
:::

::: lean prop:rmt-koebe-image
:::

La @fig:rmt-koebe-function mostra l'immagine di circonferenze e raggi. Le circonferenze vicine al bordo si piegano attorno al taglio, e il raggio da $0$ a $-1$ termina nell'estremo $-\frac14$ del taglio.

::: figure fig:rmt-koebe-function {fig=n5-rmt-koebe-function width=1}
La funzione di Koebe manda le circonferenze $|z| = 0.2, 0.4, 0.6, 0.8$ e dodici raggi del disco unitario sul piano privato della semiretta $(-\infty, -\frac14]$. La circonferenza tratteggiata ha raggio $\frac14$; l'immagine del raggio da $0$ a $-1$ termina nel suo punto $-\frac14$.
:::

Dunque la funzione di Koebe è un'applicazione iniettiva normalizzata la cui immagine contiene $D(0, \frac14)$ e nessun disco più grande centrato in $0$. Il teorema seguente afferma che questo è il caso peggiore.

::: theorem thm:rmt-koebe-quarter (Teorema del quarto di Koebe) {lean="none: the area theorem and the bound of Bieberbach are not in Mathlib; the proof is long"}
Sia $f$ iniettiva su $\mathbb{D}$ con $f(0) = 0$ e $f'(0) = 1$. Allora $f(\mathbb{D}) \supseteq D(0, \frac14)$. La funzione di Koebe mostra che la costante $\frac14$ non si può rendere più grande.
:::

Chiamiamo il @thm:rmt-koebe-quarter **teorema del quarto di Koebe**. Koebe dimostrò che una costante esiste, e Bieberbach trovò il valore $\frac14$. La dimostrazione usa una stima di area per i coefficienti delle applicazioni iniettive, e l'@exr:rmt-quarter la guida passo per passo. Usiamo il teorema solo nel corollario seguente.

::: corollary cor:rmt-conformal-radius (Raggio conforme e distanza) {lean="none: rests on thm:rmt-koebe-quarter"}
Sia $U \ne \mathbb{C}$ semplicemente connessa, $a \in U$, $d$ la distanza da $a$ a $\mathbb{C} \setminus U$ e $f$ l'applicazione di Riemann di $U$ con punto base $a$. Allora
$$ \frac{1}{4d} \le f'(a) \le \frac{1}{d}. $$ {#eq:rmt-conformal-radius}
Dunque il raggio conforme $R = 1/f'(a)$ soddisfa $d \le R \le 4d$.
:::

::: proof
Il disco $D(a, d)$ è contenuto in $U$. L'applicazione $z \mapsto f(a + dz)$ manda $\mathbb{D}$ in $\mathbb{D}$ e $0$ in $0$, quindi la sua derivata $d f'(a)$ in $0$ è al più $1$ per il lemma di Schwarz (@thm:conf-schwarz-lemma). Questo dà $f'(a) \le 1/d$.

L'inversa $g = f^{-1}$ manda $\mathbb{D}$ su $U$, con $g(0) = a$ e $g'(0) = R$. L'applicazione $(g - a)/R$ è iniettiva e normalizzata, quindi la sua immagine contiene $D(0, \frac14)$ per il @thm:rmt-koebe-quarter. Dunque $U$ contiene $D(a, \frac{R}{4})$, e $d \ge \frac{R}{4}$.
:::

Entrambe le stime sono raggiunte. Per un disco centrato in $a$ si ha $R = d$. Per il piano tagliato $\mathbb{C} \setminus (-\infty, 0]$ e $a = 1$ si ha $d = 1$, e l'applicazione di Riemann $\frac{\sqrt{z} - 1}{\sqrt{z} + 1}$ ha derivata $\frac14$ in $1$, quindi $R = 4 = 4d$.

::: check chk:rmt-boundary
Un'applicazione iniettiva $f$ su $\mathbb{D}$ ha $f(0) = 0$ e $f'(0) = 2$. Quale disco centrato in $0$ deve contenere $f(\mathbb{D})$?
:::
