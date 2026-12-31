---
title: Ripartizioni
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/06-cdiv-repartitions.md
source_hash: "73c322c6"
translator: agent
reviewed_by: ""
---

## Prescrivere i poli

Vogliamo trovare il termine mancante nel teorema di Riemann. Poniamo una domanda sui poli delle funzioni. In un numero finito di punti $p$ di $C$ prescriviamo la parte polare di una funzione. Esiste una funzione in $k(C)$ con esattamente queste parti polari e nessun altro polo?

Sulla retta la risposta è sempre sì. Scegli le parti polari $\sum_{j \ge 1} c_{a,j}(t - a)^{-j}$ in un numero finito di punti $a$, e un polinomio senza termine costante come parte polare in $\infty$. La somma di tutte queste espressioni è la funzione (@fig:cdiv-repartition). Questa è la decomposizione in elementi semplici.

::: figure fig:cdiv-repartition {fig=g7-cdiv-repartition width=0.95}
Parti polari nei quattro punti $0$, $1$, $3$ e $4$ della retta, e una funzione che le ha tutte. È la somma $\frac{1}{t} - \frac{1}{t - 1} + \frac{1}{(t - 3)^2} - \frac{1}{t - 4}$. Su una curva di genere positivo una funzione di questo tipo può non esistere.
:::

Sulla cubica la risposta può essere no. Nessuna funzione ha la parte polare $1/w$ in $O$ e nessun altro polo, dove $w = x/y$ è l'uniformizzante.

::: definition def:cdiv-repartition (Ripartizione)
Una **ripartizione** su $C$ è una famiglia $r = (r_p)_{p \in C}$ di funzioni $r_p \in k(C)$ tale che $r_p \in \mathcal{O}_{C,p}$ per tutti tranne un numero finito di $p$. L'insieme delle ripartizioni è $\mathcal{R}$. Per un divisore $D$ sia
$$ \mathcal{R}(D) = \{ r \in \mathcal{R} : \operatorname{ord}_p r_p \ge -n_p(D) \ \text{per ogni } p \in C \} . $$ {#eq:cdiv-repartition-space}
:::

::: lean def:cdiv-repartition
:::

Le ripartizioni si sommano e si moltiplicano punto per punto. Una funzione $f \in k(C)$ ha solo un numero finito di poli, quindi la famiglia costante $r_p = f$ è una ripartizione. In questo modo $k(C) \subseteq \mathcal{R}$, e $\mathcal{R}$ è uno spazio vettoriale su $k(C)$. Vale $\mathcal{R}(D) \cap k(C) = L(D)$.

Prendi $D = 0$. Due ripartizioni hanno le stesse parti polari se differiscono per un elemento di $\mathcal{R}(0)$. Quindi le parti polari di $r$ sono quelle di una funzione se e solo se $r \in \mathcal{R}(0) + k(C)$. Il quoziente $\mathcal{R}/(\mathcal{R}(0) + k(C))$ misura quanto la risposta alla nostra domanda è lontana da un sì.

::: definition def:cdiv-index (Indice di specialità)
Sia $C$ di genere $g$. L'**indice di specialità** di un divisore $D$ è $i(D) = l(D) - \deg D - 1 + g$.
:::

::: lean def:cdiv-index
:::

Per il teorema di Riemann $i(D) \ge 0$ per ogni $D$, e $i(D) = 0$ se $\deg D$ è grande. Un divisore con $i(D) > 0$ si dice *speciale*.

::: lemma lem:cdiv-index-step (Due divisori) {lean="none: Mathlib has no finiteness of the quotients of repartitions, so the dimension formula for two divisors has no statement there"}
Se $D \le E$, allora
$$ \dim_k \frac{\mathcal{R}(E) + k(C)}{\mathcal{R}(D) + k(C)} = i(D) - i(E) . $$ {#eq:cdiv-index-step}
:::

::: proof
Prima di tutto $\dim_k \mathcal{R}(E)/\mathcal{R}(D) = \deg E - \deg D$. Contano solo i punti, in numero finito, con $n_p(D) < n_p(E)$. In un punto così le funzioni $t^{-j}$ con $n_p(D) < j \le n_p(E)$ e un uniformizzante $t$ danno una base.

L'applicazione da $\mathcal{R}(E)/\mathcal{R}(D)$ al quoziente nell'@eq:cdiv-index-step è suriettiva. Il suo nucleo è formato dalle classi delle $r \in \mathcal{R}(E)$ della forma $r = r' + f$ con $r' \in \mathcal{R}(D)$ e $f \in k(C)$. Allora $f = r - r'$ appartiene a $\mathcal{R}(E) \cap k(C) = L(E)$. Quindi il nucleo è $(\mathcal{R}(D) + L(E))/\mathcal{R}(D) \cong L(E)/L(D)$. La dimensione in questione è
$$ (\deg E - \deg D) - (l(E) - l(D)) = i(D) - i(E) . $$
:::

::: proposition prop:cdiv-index (L'indice è una dimensione) {lean="none: Mathlib has no finiteness of l(D) and of the quotients of repartitions, so the index as a dimension has no statement there"}
Per ogni divisore $D$ su $C$
$$ \dim_k \mathcal{R}/(\mathcal{R}(D) + k(C)) = i(D) . $$ {#eq:cdiv-index}
:::

::: proof
Scegli $E \ge D$ di grado abbastanza grande che $i(E') = 0$ per ogni $E' \ge E$ (@thm:cdiv-riemann). Per il lemma $\mathcal{R}(E') + k(C) = \mathcal{R}(E) + k(C)$ per ogni $E' \ge E$. Ogni ripartizione appartiene a $\mathcal{R}(E')$ per qualche $E' \ge E$. Quindi $\mathcal{R} = \mathcal{R}(E) + k(C)$. Ora il lemma per $D \le E$ dà la dimensione $i(D) - i(E) = i(D)$.
:::

Per $D = 0$ abbiamo $i(0) = 1 - 0 - 1 + g = g$. *Il genere è il numero di condizioni indipendenti sulle parti polari di una funzione.* Sulla retta non c'è nessuna condizione.

::: example ex:cdiv-cubic-condition (La condizione sulla cubica)
Su $y^2 = x^3 - x$ c'è una condizione. Nessuna funzione ha la parte polare $1/w$ in $O$ e nessun altro polo. Quindi la ripartizione $r^O$ con l'elemento $1/w$ in $O$ e $0$ altrove genera lo spazio $\mathcal{R}/(\mathcal{R}(0) + k(C))$. Prendi il punto $p = (0, 0)$ con l'uniformizzante $y$. La funzione $y/x = 1/w$ ha un polo di ordine $1$ in $O$ e un polo di ordine $1$ in $p$. Intorno a $p$ vale $(x^2 - 1)/y$, quindi la sua parte polare è $-1/y$. Quindi le parti polari $a/w$ in $O$ e $b/y$ in $p$ sono quelle di una funzione se e solo se $a + b = 0$. La Sezione 8.8 spiega questa regola: $a$ e $b$ sono, a meno di un fattore comune, i residui di un differenziale.
:::

## Forme lineari sulle ripartizioni

Una condizione sulle parti polari è una forma lineare su $\mathcal{R}$ che vale $0$ su $\mathcal{R}(D) + k(C)$. Sia $\Omega(D)$ lo spazio delle applicazioni $k$-lineari $\omega : \mathcal{R} \to k$ con $\omega = 0$ su $\mathcal{R}(D) + k(C)$. Per la @prop:cdiv-index
$$ \dim_k \Omega(D) = i(D) . $$ {#eq:cdiv-omega-dimension}
Se $D \le E$, allora $\Omega(E) \subseteq \Omega(D)$. Sia $\Omega$ l'unione di tutti gli $\Omega(D)$. La somma di una forma in $\Omega(D)$ e una in $\Omega(E)$ appartiene a $\Omega(\min(D, E))$, dove il minimo è preso in ogni punto. Quindi $\Omega$ è uno spazio vettoriale su $k$. Per $f \in k(C)$ e $\omega \in \Omega$ poni
$$ (f\omega)(r) = \omega(fr) . $$ {#eq:cdiv-omega-product}
Se $\omega \in \Omega(D)$ e $f \ne 0$, allora $f\omega \in \Omega(D + \operatorname{div} f)$. Infatti sia $r \in \mathcal{R}(D + \operatorname{div} f)$. Allora $\operatorname{ord}_p(fr_p) \ge -n_p(D)$, quindi $fr \in \mathcal{R}(D)$ e $\omega(fr) = 0$. Inoltre $f \cdot k(C) = k(C)$. Quindi $\Omega$ è uno spazio vettoriale su $k(C)$.

::: example ex:cdiv-line-form (Una forma sulla retta)
Sia $C = \mathbb{P}^1$ e $u = 1/t$. Per una ripartizione $r$ esiste $f \in k(t)$ tale che $r_a - f$ sia regolare in ogni $a \ne \infty$. È unica a meno di aggiungere un polinomio. Scrivi $r_\infty - f = \sum_j c_ju^j$ a meno di termini di ordine alto in $u$, e poni $\omega(r) = c_1$. Un polinomio in $t = u^{-1}$ non modifica $c_1$, quindi $\omega$ è ben definita. È $0$ su $k(t)$ e su $\mathcal{R}(-2[\infty])$. Non è $0$, poiché la ripartizione con elemento $u$ in $\infty$ e $0$ altrove ha $\omega(r) = 1$. Quindi $\omega \in \Omega(-2[\infty])$.
:::

::: proposition prop:cdiv-dual (Dimensione uno) {lean="none: Mathlib has no space of the linear forms on repartitions that vanish on some R(D) + k(C), so its dimension over k(C) has no statement there"}
Lo spazio vettoriale $\Omega$ su $k(C)$ ha dimensione $1$.
:::

::: proof
*Lo spazio non è $0$.* Per un divisore $D$ di grado $-2$ abbiamo $l(D) = 0$ e $i(D) = 0 + 2 - 1 + g = g + 1 \ge 1$. Quindi $\Omega(D) \ne 0$.

*La dimensione non è maggiore.* Supponi che $\omega_1, \omega_2 \in \Omega$ siano linearmente indipendenti su $k(C)$. Esiste un divisore $D$ con $\omega_1, \omega_2 \in \Omega(D)$. Sia $q \in C$ e $n \ge 1$. Per $f \in L(nq)$ non nulla abbiamo $D + \operatorname{div} f \ge D - nq$, quindi $f\omega_j \in \Omega(D - nq)$. L'applicazione
$$ L(nq) \times L(nq) \to \Omega(D - nq) , \qquad (f_1, f_2) \mapsto f_1\omega_1 + f_2\omega_2 $$ {#eq:cdiv-dual-map}
è iniettiva. Quindi $2 \, l(nq) \le i(D - nq)$. A sinistra usiamo il teorema di Riemann. A destra $l(D - nq) = 0$ se $n > \deg D$. Quindi per ogni $n$ grande
$$ 2(n + 1 - g) \le n - \deg D - 1 + g . $$ {#eq:cdiv-dual-count}
Per $n$ grande è falso.
:::

## La classe canonica

::: lemma lem:cdiv-form-divisor (Il più grande divisore di una forma) {lean="none: Mathlib has no divisors of the linear forms on repartitions, so the largest divisor of a form has no statement there"}
Sia $\omega \in \Omega$ con $\omega \ne 0$. Tra i divisori $D$ con $\omega \in \Omega(D)$ ce n'è uno più grande di tutti. Lo chiamiamo $\operatorname{div} \omega$. Per $f \in k(C)$ con $f \ne 0$ abbiamo $\operatorname{div}(f\omega) = \operatorname{div} f + \operatorname{div} \omega$.
:::

::: proof
Se $\omega \in \Omega(D)$, allora $i(D) \ge 1$, quindi $\deg D$ è limitato superiormente per il @thm:cdiv-riemann. Scegli $D$ di grado massimo con $\omega \in \Omega(D)$. Sia anche $\omega \in \Omega(E)$, e sia $M = \max(D, E)$ il massimo in ogni punto. Allora $\mathcal{R}(M) = \mathcal{R}(D) + \mathcal{R}(E)$, poiché in ogni punto una delle due condizioni è la più debole. Quindi $\omega \in \Omega(M)$. Per la scelta di $D$, $\deg M \le \deg D$. Poiché $M \ge D$, si ha $M = D$ e $E \le D$.

Abbiamo visto sopra che $f\omega \in \Omega(\operatorname{div}\omega + \operatorname{div} f)$. Quindi $\operatorname{div}(f\omega) \ge \operatorname{div} f + \operatorname{div}\omega$. La stessa disuguaglianza per $1/f$ e la forma $f\omega$ dà la direzione opposta.
:::

::: definition def:cdiv-canonical (Divisore canonico) {lean="none: Mathlib has no divisors of the linear forms on repartitions, so canonical divisors have no statement there"}
Un divisore $K = \operatorname{div}\omega$ con $\omega \in \Omega$ non nulla è un *divisore canonico* di $C$. Per la @prop:cdiv-dual e il @lem:cdiv-form-divisor i divisori canonici formano esattamente una classe in $\operatorname{Cl}(C)$. Questa è la **classe canonica di una curva**.
:::

Per la forma nell'@ex:cdiv-line-form abbiamo $\operatorname{div}\omega = -2[\infty]$. È almeno questo divisore. Non può essere maggiore, poiché sulla retta $i(D) = l(D) - \deg D - 1 = 0$ se $\deg D \ge -1$. Quindi su $\mathbb{P}^1$ i divisori canonici sono i divisori di grado $-2$.

::: check chk:cdiv-repartitions
1. Su $\mathbb{P}^1$ trova una funzione con la parte polare $t^2$ in $\infty$, la parte polare $3/t$ in $0$, e nessun altro polo. Quante sono queste funzioni?
2. Sulla cubica dell'@ex:cdiv-cubic-condition, può una funzione avere la parte polare $1/w^2$ in $O$ a meno di un multiplo di $1/w$, e nessun altro polo?
3. Sia $\omega \in \Omega(D)$ e $\omega \in \Omega(E)$ con $\omega \ne 0$. Perché $i(\max(D, E)) \ge 1$?
:::
