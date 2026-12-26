---
title: Il duale di $C(K)$
source: content/N7-functional-analysis/03-bounded-operators/05-bop-measures.md
source_hash: "3f693a6e"
translator: agent
reviewed_by: ""
---

Nel Capitolo 14 di N3 abbiamo promesso che qui avremmo descritto il duale di $C(K)$ tramite le misure. N6 ha già fatto il lavoro necessario. Per uno spazio compatto di Hausdorff $K$, ogni funzione continua si annulla all'infinito, quindi $C(K) = C_0(K)$, e il @thm:rmk-dual dà il duale.

Ogni $f \in C(K)^*$ è della forma $f = \Lambda_\nu$ per una sola misura di Radon con segno $\nu$ su $K$, dove
$$ \Lambda_\nu(u) = \int_K u \, d\nu , \qquad \lVert \Lambda_\nu \rVert = |\nu|(K) . $$
Qui $|\nu|$ è la variazione totale di $\nu$ (@def:radn-total-variation). Le misure di Radon con segno su $K$ formano uno spazio vettoriale e $|\nu|(K)$ è una norma su questo spazio. Il teorema dice quindi che $\nu \mapsto \Lambda_\nu$ è una biiezione lineare su $C(K)^*$ che conserva le norme. Come per $c_0$, diciamo che il duale di $C(K)$ è lo spazio delle misure di Radon con segno su $K$ con la norma di variazione totale.

La lettera $K$ in questa sezione è uno spazio compatto, non l'operatore delle stringhe.

## Masse puntuali e densità

Due tipi di misure danno la maggior parte degli esempi. Una massa puntuale $\delta_c$ dà la valutazione $u \mapsto u(c)$, di norma $1$. Una densità $w \in L^1(K, \mu)$ rispetto a una misura positiva $\mu$ dà $u \mapsto \int u \, w \, d\mu$, di norma $\int |w| \, d\mu$ (@prop:radn-density-parts). Una somma dei due tipi somma le norme, quando le masse puntuali stanno in punti di $\mu$-misura $0$, poiché allora le misure sono singolari a due a due.

::: example ex:bop-two-points (La differenza di due valori)
Su $C[0, 1]$, sia $f(u) = u(0) - u(1)$. Allora $f = \Lambda_\nu$ con $\nu = \delta_0 - \delta_1$, e $|\nu| = \delta_0 + \delta_1$. Quindi $\lVert f \rVert = 2$. La norma è raggiunta: $u(x) = 1 - 2x$ ha $\lVert u \rVert_\infty = 1$ e $f(u) = 2$.
:::

I funzionali positivi sono ancora più semplici. Se $f(u) \ge 0$ per ogni $u \ge 0$, allora la misura di $f$ è positiva e $\lVert f \rVert = \nu(K) = f(1)$. La costante $1$ raggiunge la norma.

## Funzioni a variazione limitata

Su $[a, b]$ c'è una forma più antica dello stesso teorema. Riesz dimostrò nel 1909 che ogni $f \in C[a, b]^*$ è un integrale di Riemann-Stieltjes $f(u) = \int_a^b u \, d\alpha$ per una $\alpha$ a variazione limitata, con $V_a^b(\alpha) = \lVert f \rVert$ (@thm:bv-riesz, [@riesz1909]). La misura e la funzione sono legate da $\alpha(x) = \nu([a, x])$ per $x > a$ e $\alpha(a) = 0$. Quindi $\alpha$ è continua da destra all'interno di $(a, b)$. Un salto di $\alpha$ è una massa puntuale di $\nu$, e una parte dove $\alpha$ è liscia è una densità $\alpha'$.

::: example ex:bop-variation (Un salto e una pendenza)
Su $C[0, 1]$, sia $f(u) = \int_0^1 u(x) \, dx - u(\frac12)$. La sua misura è $\nu = m - \delta_{1/2}$, dove $m$ è la misura di Lebesgue, e la sua funzione è
$$ \alpha(x) = x \ \text{ per } 0 \le x < \tfrac12 , \qquad \alpha(x) = x - 1 \ \text{ per } \tfrac12 \le x \le 1 . $$
La @fig:bop-variation mostra $\alpha$. La sua variazione è $\frac12 + 1 + \frac12 = 2$, quindi $\lVert f \rVert = 2$. Questa norma non è raggiunta. Se $|u| \le 1$ e $f(u) = 2$, allora $u = 1$ quasi ovunque e $u(\frac12) = -1$, cosa che nessuna funzione continua $u$ può fare. Una funzione continua $u$ uguale a $1$ tranne su un intervallo breve attorno a $\frac12$, dove scende a $-1$, dà valori di $f(u)$ vicini a $2$.
:::

::: figure fig:bop-variation {fig=n7-bop-variation width=0.7}
La funzione $\alpha$ del funzionale $u \mapsto \int_0^1 u - u(\frac12)$ su $[0, 1]$. Cresce con pendenza $1$, la densità della misura di Lebesgue, e salta di $1$ verso il basso in $x = \frac12$, la massa puntuale $-\delta_{1/2}$. La sua variazione totale è $2$, la norma del funzionale.
:::

Un funzionale $u \mapsto \int u \, w \, dm$ con $w \in L^1[0, 1]$ raggiunge la sua norma esattamente quando esiste una funzione continua $u$ con $|u| \le 1$ che coincide con il segno di $w$ quasi ovunque sull'insieme dove $w \ne 0$. Per $w = \mathbb{1}_{[0, 1/2]} - \mathbb{1}_{(1/2, 1]}$ la norma è $1$, e una funzione continua $u$ con $|u| \le 1$ dovrebbe saltare da $1$ a $-1$ in $\frac12$.

Il duale di $C[0, 1]$ è molto più grande di $C[0, 1]$ stesso. Contiene $L^1[0, 1]$ come misure con densità, e contiene ogni massa puntuale. Due masse puntuali diverse hanno distanza $\lVert \delta_s - \delta_t \rVert = 2$. Quindi il duale ha un insieme non numerabile di punti a distanza $2$ l'uno dall'altro, e non è separabile, benché $C[0, 1]$ lo sia. Il Capitolo 7 studia la topologia debole\* su questo duale, in cui $\delta_t \to \delta_s$ per $t \to s$.

::: check chk:bop-measures
1. Trova la norma di $u \mapsto u(0) + u(\frac12) + u(1)$ su $C[0, 1]$, e una funzione $u$ che la raggiunge.
2. Trova la norma di $u \mapsto \int_0^1 x \, u(x) \, dx - u(1)$ su $C[0, 1]$. È raggiunta?
3. Sia $f$ un funzionale positivo su $C[0, 1]$. Perché $\lVert f \rVert = f(1)$?
:::
