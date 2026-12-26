---
title: Dimensione finita
source: content/N7-functional-analysis/01-banach-spaces/03-bsp-finite-dim.md
source_hash: "7165e87a"
translator: agent
reviewed_by: ""
---

In dimensione finita la scelta della norma non conta molto. N3 ha dimostrato questo fatto, e questa sezione raccoglie i risultati, perché il resto del libro li usa spesso.

Tutte le norme su uno spazio di dimensione finita sono [[equivalent-norms|equivalenti]] (@prop:nsp-norms-equivalent): per due norme esistono costanti $a, b > 0$ tali che $a \lVert x \rVert \le \lVert x \rVert' \le b \lVert x \rVert$. N2 lo ha dimostrato su $\mathbb{R}^n$. Dunque uno spazio normato di dimensione finita è completo, un sottospazio di dimensione finita di uno spazio normato qualsiasi è chiuso, e ogni applicazione lineare da uno spazio di dimensione finita è limitata (@cor:nsp-finite-dim). Su $\mathbb{R}^n$ le disuguaglianze $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty$ danno direttamente le costanti.

::: example ex:bsp-quadratics (Due norme sui polinomi di secondo grado)
Sia $P_2$ lo spazio dei polinomi $p(x) = a_0 + a_1 x + a_2 x^2$, con la norma del sup $\lVert p \rVert_\infty$ su $[0, 1]$ e con la norma $N(p) = \max(|a_0|, |a_1|, |a_2|)$. Lo spazio ha dimensione $3$, quindi le due norme sono equivalenti. Troviamo le costanti migliori. Per $x \in [0, 1]$ si ha $|p(x)| \le |a_0| + |a_1| + |a_2| \le 3 N(p)$, e $p = 1 + x + x^2$ dà l'uguaglianza in $x = 1$. Per l'altra disuguaglianza, scriviamo i coefficienti in funzione dei valori in $0$, $\frac12$ e $1$:
$$ a_0 = p(0) , \qquad a_1 = -3 p(0) + 4 p(\tfrac12) - p(1) , \qquad a_2 = 2 p(0) - 4 p(\tfrac12) + 2 p(1) . $$
Ogni valore ha valore assoluto al più $\lVert p \rVert_\infty$, quindi $N(p) \le 8 \lVert p \rVert_\infty$. Il polinomio $q(x) = 1 - 8 x (1 - x) = 1 - 8x + 8x^2$ assume i valori $1$, $-1$, $1$ in $0$, $\frac12$, $1$. Poiché $0 \le 8 x (1 - x) \le 2$ su $[0, 1]$, si ha $\lVert q \rVert_\infty = 1$, mentre $N(q) = 8$. Dunque
$$ \tfrac18 N(p) \le \lVert p \rVert_\infty \le 3 N(p) \quad \text{per ogni } p \in P_2 , $$
e nessuna delle due costanti può essere migliorata. Nello spazio di tutti i polinomi, con $N(p)$ il massimo valore assoluto di un coefficiente, le due norme non sono equivalenti. Il polinomio $(1 - x)^n$ ha norma del sup $1$ su $[0, 1]$, e il suo coefficiente più grande $\binom{n}{\lfloor n/2 \rfloor}$ è almeno $2^n/(n + 1)$, poiché i $n + 1$ coefficienti $\binom{n}{k}$ hanno somma $2^n$.
:::

In dimensione infinita ognuna di queste affermazioni è falsa. Su $c_{00}$ con la norma del sup, il funzionale lineare $f(x) = \sum_k k x_k$ ha $f(e_k) = k$ e $\lVert e_k \rVert_\infty = 1$, quindi non è limitato. Le norme $\lVert \cdot \rVert_1$ e $\lVert \cdot \rVert_\infty$ su $c_{00}$ non sono equivalenti, poiché $x = e_1 + \dots + e_n$ ha $\lVert x \rVert_1 = n$ e $\lVert x \rVert_\infty = 1$. Inoltre $c_{00}$ è un sottospazio di $c_0$ che non è chiuso.

## Lemma di Riesz

Sia $M$ un sottospazio chiuso di $X$ con $M \ne X$, e sia $0 < \theta < 1$. Il lemma di Riesz dà un vettore unitario $x$ a distanza almeno $\theta$ da $M$ (@thm:nsp-riesz-lemma). La @fig:bsp-riesz-lemma mostra il lemma nel piano con la norma $\lVert (a, b) \rVert_1 = |a| + |b|$ e la retta $M$ per $(2, 1)$. La distanza da $(a, b)$ a $M$ è il valore minimo di $|a - 2t| + |b - t|$. Questa funzione convessa di $t$ ha punti angolosi in $t = a/2$ e $t = b$, quindi la distanza è $|a - 2b|/2$.

::: figure fig:bsp-riesz-lemma {fig=n7-bsp-riesz-lemma width=0.5}
La sfera unitaria di $\lVert (a, b) \rVert_1 = |a| + |b|$ e la retta $M$ passante per $(2, 1)$. La striscia in ombra contiene i punti a distanza minore di $\theta = 0.9$ da $M$. Gli archi spessi della sfera stanno fuori dalla striscia. I vettori unitari $x = (0, 1)$ e $-x$ hanno distanza $1$ da $M$.
:::

Gli archi spessi della figura sono i vettori unitari che vanno bene nel lemma per $\theta = 0.9$. In dimensione finita la sfera unitaria è compatta, quindi esiste un vettore unitario a distanza esattamente $1$, come mostra $x = (0, 1)$. In dimensione infinita il lemma porta al teorema sulla palla compatta: la palla unitaria chiusa è compatta esattamente quando la dimensione è finita (@cor:nsp-compact-ball). In $\ell^p$ con $p < \infty$ si vede subito: $\lVert e_n - e_m \rVert_p = 2^{1/p}$ per $n \ne m$, quindi i vettori unitari non hanno sottosuccessioni convergenti.

::: example ex:bsp-hats-ball (Funzioni a cappello in $C[0, 1]$)
Per $n \ge 1$ sia $f_n$ la funzione che vale $0$ fuori da $[2^{-n}, 2^{1-n}]$, vale $1$ nel punto medio di questo intervallo ed è lineare su ciascuna delle due metà. Ogni $f_n$ è un vettore unitario di $C[0, 1]$. Per $n \ne m$ i due intervalli si incontrano al più in un estremo, dove entrambe le funzioni valgono $0$, quindi $\lVert f_n - f_m \rVert_\infty = 1$. Nessuna sottosuccessione è una successione di Cauchy, quindi la palla unitaria chiusa di $C[0, 1]$ non è compatta. In ogni punto $x$, $f_n(x) = 0$ per ogni $n$ abbastanza grande. Dunque $f_n \to 0$ puntualmente, ma non in norma.
:::

In dimensione infinita il lemma può non valere per $\theta = 1$, come mostra l'esempio seguente.

::: example ex:bsp-riesz-sharp (Nessun vettore unitario a distanza $1$)
Sia $X = \{ f \in C[0, 1] : f(0) = 0 \}$ con la norma del sup, e sia $\varphi(f) = \int_0^1 f$. Allora $|\varphi(f)| \le \lVert f \rVert_\infty$, quindi $\varphi$ è limitato, e il suo nucleo $M$ è un sottospazio chiuso con $M \ne X$. La distanza da $f \in X$ a $M$ è $|\varphi(f)|$.

1. Per $m \in M$, $|\varphi(f)| = |\varphi(f - m)| \le \lVert f - m \rVert_\infty$.
2. Sia $h_n(x) = \min(n x, 1)$. Allora $h_n \in X$, $\lVert h_n \rVert_\infty = 1$ e $\varphi(h_n) = 1 - \frac1{2n}$. La funzione $m = f - (\varphi(f)/\varphi(h_n)) \, h_n$ appartiene a $M$, e $\lVert f - m \rVert_\infty = |\varphi(f)|/(1 - \frac1{2n})$. Sia $n \to \infty$.

Ora sia $f \in X$ un vettore unitario. Poiché $f(0) = 0$, esiste $\eta > 0$ con $|f| \le \frac12$ su $[0, \eta]$. Quindi $|\varphi(f)| \le \int_0^1 |f| \le 1 - \frac{\eta}2 < 1$. Ogni vettore unitario di $X$ ha distanza minore di $1$ da $M$. Per ogni $\theta < 1$, il vettore unitario $h_n$ con $1 - \frac1{2n} \ge \theta$ ha distanza almeno $\theta$, come dice il lemma.
:::

## Nessuna base di Hamel numerabile

Una [[hamel-basis|base di Hamel]] scrive ogni vettore come una combinazione lineare finita in modo unico. In uno spazio di Banach di dimensione infinita, una base di Hamel non è mai numerabile (@exr:baire-hamel). La dimostrazione usa il teorema di Baire: se $e_1, e_2, \ldots$ fossero una base di Hamel, lo spazio sarebbe unione numerabile degli sottospazi chiusi generati da $e_1, \dots, e_n$, e ciascuno ha interno vuoto. Quindi $c_{00}$, con la sua base di Hamel $(e_n)$, non ha norme complete, e le basi utili di uno spazio di Banach sono di un altro tipo (@sec:bsp-bases).

::: check chk:bsp-finite-dim
1. Trova le costanti migliori $a$, $b$ con $a \lVert x \rVert_2 \le \lVert x \rVert_1 \le b \lVert x \rVert_2$ su $\mathbb{R}^n$.
2. Nel piano con $\lVert \cdot \rVert_1$, trova la distanza da $(1, 1)$ alla retta $M$ passante per $(2, 1)$.
3. Perché la dimostrazione che $c_{00}$ non ha norme complete non funziona per $\ell^2$?
:::
