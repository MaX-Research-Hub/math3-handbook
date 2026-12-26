---
title: Il teorema di Fubini su una scatola
source: content/N2-multivariable-calculus/10-multiple-integrals/04-mult-fubini.md
source_hash: "375de7e7"
translator: agent
reviewed_by: ""
---

Per calcolare il volume di un filone di pane, lo tagliamo in fette sottili e sommiamo le aree delle fette, ciascuna moltiplicata per il suo spessore. La @fig:mult-fubini-slices mostra questo per il solido sotto un grafico su un rettangolo. La fetta a un $x$ fissato è la regione sotto la curva $y \mapsto f(x, y)$, quindi la sua area è l'integrale $A(x) = \int_c^d f(x, y) \, dy$ in una variabile. Il volume dovrebbe essere $\int_a^b A(x) \, dx$, di nuovo un integrale in una variabile. Il teorema di Fubini dice che questo è corretto.

::: figure fig:mult-fubini-slices {fig=n2-fubini-slices width=0.95}
(a) Il solido sotto il grafico di $f(x, y) = 1.2 + 0.4x - 0.6y^2$ su $[0, 2] \times [0, 1]$, con la sua fetta a $x = 1.2$. (b) L'area della fetta a $x$ è $A(x) = \int_0^1 f(x, y) \, dy = 1 + 0.4x$. Il volume del solido è $\int_0^2 A(x) \, dx = 2.8$, l'area sotto la retta in (b).
:::

Scriviamo un punto di $\mathbb{R}^{m+k}$ come $(\mathbf{x}, \mathbf{y})$ con $\mathbf{x}$ in $\mathbb{R}^m$ e $\mathbf{y}$ in $\mathbb{R}^k$. Se $A$ è una scatola in $\mathbb{R}^m$ e $B$ è una scatola in $\mathbb{R}^k$, allora $A \times B$ è una scatola in $\mathbb{R}^{m+k}$, e $v(A \times B) = v(A) \, v(B)$. Una partizione $P_A$ di $A$ e una partizione $P_B$ di $B$ formano insieme una partizione $P$ di $A \times B$. Le sue sottoscatole sono i prodotti $S \times T$ di una sottoscatola $S$ di $P_A$ e una sottoscatola $T$ di $P_B$. Ogni partizione di $A \times B$ è di questa forma.

::: theorem thm:fubini-box (Il teorema di Fubini su una scatola)
Siano $A \subseteq \mathbb{R}^m$ e $B \subseteq \mathbb{R}^k$ delle scatole, e sia $f \colon A \times B \to \mathbb{R}$ integrabile. Supponiamo che per ogni $\mathbf{x}$ in $A$ la funzione $\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$ sia integrabile su $B$, e sia
$$ F(\mathbf{x}) = \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} . $$
Allora $F$ è integrabile su $A$, e
$$ \int_{A \times B} f = \int_A F = \int_A \Big( \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} \Big) d\mathbf{x} . $$ {#eq:mult-fubini}
Se $f$ è continua, le ipotesi sono soddisfatte, $F$ è continua, e lo stesso vale con i ruoli di $\mathbf{x}$ e $\mathbf{y}$ scambiati:
$$ \int_A \Big( \int_B f(\mathbf{x}, \mathbf{y}) \, d\mathbf{y} \Big) d\mathbf{x} = \int_B \Big( \int_A f(\mathbf{x}, \mathbf{y}) \, d\mathbf{x} \Big) d\mathbf{y} . $$
:::

::: proof
Sia $P$ una partizione di $A \times B$ formata da $P_A$ e $P_B$. Fissiamo una sottoscatola $S$ di $P_A$ e un punto $\mathbf{x}$ in $S$. Per ogni sottoscatola $T$ di $P_B$ e ogni $\mathbf{y}$ in $T$, il punto $(\mathbf{x}, \mathbf{y})$ appartiene a $S \times T$, quindi $f(\mathbf{x}, \mathbf{y}) \ge m_{S \times T}(f)$. Dunque l'estremo inferiore di $\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$ su $T$ è almeno $m_{S \times T}(f)$, e
$$ F(\mathbf{x}) \ge L\big(f(\mathbf{x}, \cdot), P_B\big) \ge \sum_T m_{S \times T}(f) \, v(T) . $$
Il secondo membro non dipende da $\mathbf{x}$, quindi è anche una limitazione inferiore per $m_S(F)$. Moltiplichiamo per $v(S)$ e sommiamo su $S$:
$$ L(F, P_A) = \sum_S m_S(F) \, v(S) \ge \sum_S \sum_T m_{S \times T}(f) \, v(S) \, v(T) = L(f, P) . $$
 Allo stesso modo $U(F, P_A) \le U(f, P)$. Insieme,
$$ L(f, P) \le L(F, P_A) \le U(F, P_A) \le U(f, P) . $$ {#eq:mult-fubini-chain}
Poiché $f$ è integrabile, per ogni $\varepsilon > 0$ esiste una partizione $P$ con $U(f, P) - L(f, P) < \varepsilon$, e allora $U(F, P_A) - L(F, P_A) < \varepsilon$. Quindi $F$ è integrabile per la @prop:mult-riemann-criterion. Sia $\int_A F$ sia $\int_{A \times B} f$ sono compresi tra $L(f, P)$ e $U(f, P)$, quindi differiscono per meno di $\varepsilon$, e sono uguali.

Ora sia $f$ continua. Allora $f$ è integrabile su $A \times B$, e ogni funzione $\mathbf{y} \mapsto f(\mathbf{x}, \mathbf{y})$ è continua su $B$, quindi è integrabile, per il @thm:continuous-integrable-box. Per il @thm:uniform-continuity-rn, per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $|f(\mathbf{x}, \mathbf{y}) - f(\mathbf{x}', \mathbf{y})| < \varepsilon$ quando $\lVert \mathbf{x} - \mathbf{x}' \rVert < \delta$, poiché i due punti distano $\lVert \mathbf{x} - \mathbf{x}' \rVert$. Allora $|F(\mathbf{x}) - F(\mathbf{x}')| \le \varepsilon \, v(B)$ per il @thm:mult-integral-properties, quindi $F$ è continua. La dimostrazione per l'altro ordine è identica, con i ruoli di $\mathbf{x}$ e $\mathbf{y}$ scambiati.
:::

::: lean thm:fubini-box
:::

Gli integrali a destra dell'@eq:mult-fubini sono **integrali iterati**. Spesso omettiamo le parentesi e scriviamo $\int_a^b \int_c^d f(x, y) \, dy \, dx$; l'integrale interno appartiene alla coppia interna $\int_c^d \dots dy$. Applicato ripetutamente, il teorema riduce ogni integrale di una funzione continua su una scatola a $n$ integrali in una variabile.

::: corollary cor:mult-iterated (Integrali iterati) {lean="none: the statement has n nested integrals, and this library states Fubini's theorem only for a box split into two factors"}
Sia $f$ continua su $Q = [a_1, b_1] \times \dots \times [a_n, b_n]$. Allora
$$ \int_Q f = \int_{a_1}^{b_1} \Big( \int_{a_2}^{b_2} \cdots \Big( \int_{a_n}^{b_n} f(x_1, \dots, x_n) \, dx_n \Big) \cdots dx_2 \Big) dx_1 , $$
e gli $n$ integrali possono essere calcolati in qualsiasi ordine.
:::

::: proof
Per induzione su $n$. Per $n = 1$ non c'è nulla da dimostrare. Per $n \ge 2$, applichiamo il @thm:fubini-box con $\mathbf{x} = (x_1, \dots, x_{n-1})$ e $y = x_n$. La funzione $F(\mathbf{x}) = \int_{a_n}^{b_n} f(\mathbf{x}, x_n) \, dx_n$ è continua su una scatola in $\mathbb{R}^{n-1}$, quindi le si può applicare l'ipotesi induttiva. Una scatola, le sue partizioni e il suo volume non cambiano quando si elencano le coordinate in un altro ordine, quindi lo stesso ragionamento funziona per ogni ordine.
:::

::: example ex:mult-fubini-exp (L'ordine cambia il lavoro)
Calcoliamo $\iint_Q x e^{xy} \, dA$ su $Q = [0, 2] \times [0, 1]$. Con $y$ all'interno, l'integrale interno è facile, perché $x$ è un fattore costante:
$$ \int_0^1 x e^{xy} \, dy = \big[ e^{xy} \big]_{y=0}^{y=1} = e^x - 1 , \qquad \int_0^2 (e^x - 1) \, dx = e^2 - 3 \approx 4.389 . $$
Con $x$ all'interno, l'integrale interno richiede l'integrazione per parti, e dà $\frac{2e^{2y}}{y} - \frac{e^{2y} - 1}{y^2}$ per $y > 0$. Questa è la derivata di $(e^{2y} - 1)/y$, quindi l'integrale esterno è $(e^2 - 1) - 2 = e^2 - 3$, essendo il limite per $y = 0$ pari a 2. Entrambi gli ordini danno lo stesso numero, come dice il teorema, ma un ordine è molto più breve.
:::

::: example ex:mult-product (Prodotti)
Se $f(x, y) = g(x) h(y)$ con $g$ continua su $[a, b]$ e $h$ continua su $[c, d]$, allora $g(x)$ è un fattore costante nell'integrale interno, e
$$ \iint_{[a,b] \times [c,d]} g(x) h(y) \, dA = \int_a^b g(x) \Big( \int_c^d h(y) \, dy \Big) dx = \Big( \int_a^b g \Big) \Big( \int_c^d h \Big) . $$
Quindi $\iint_{[0,1]^2} e^{x+y} \, dA = \big( \int_0^1 e^x \, dx \big)^2 = (e - 1)^2$, il valore usato nell'@ex:mult-midpoint-sum.
:::

::: pitfall pit:mult-fubini-unbounded
Il teorema richiede una funzione integrabile e limitata, e senza di essa i due integrali iterati possono differire. Sia
$$ f(x, y) = \frac{x^2 - y^2}{(x^2 + y^2)^2} $$
sul quadrato unitario privo dell'origine. La derivata di $y/(x^2 + y^2)$ rispetto a $y$ è $f(x, y)$, quindi per $x > 0$
$$ \int_0^1 f(x, y) \, dy = \frac{1}{1 + x^2} , \qquad \int_0^1 \frac{dx}{1 + x^2} = \arctan 1 = \frac{\pi}{4} . $$
Ma $f(y, x) = -f(x, y)$, quindi nell'altro ordine lo stesso calcolo dà $-\pi/4$. La @fig:mult-fubini-failure mostra il perché. La funzione è positiva sotto la diagonale e negativa sopra di essa, e vicino all'origine assume valori enormi di entrambi i segni: $f(x, 0) = 1/x^2$. Non è limitata, quindi non è integrabile sul quadrato, e il teorema non dice nulla.
:::

::: figure fig:mult-fubini-failure {fig=n2-fubini-failure width=0.95}
(a) Le curve di livello $f = \pm 1, \pm 2, \pm 4, \pm 8$ di $f(x, y) = (x^2 - y^2)/(x^2 + y^2)^2$ nel quadrato unitario. Sono lacci che passano per l'origine, e $f$ è non limitata vicino a essa. (b) Gli integrali interni: $\int_0^1 f(t, y) \, dy = 1/(1 + t^2)$ e $\int_0^1 f(x, t) \, dx = -1/(1 + t^2)$. I loro integrali su $[0, 1]$ sono $\pi/4$ e $-\pi/4$.
:::

::: check chk:mult-fubini
1. Calcola $\iint_{[0,1] \times [1,2]} (x^2 + y) \, dA$ in entrambi gli ordini.
2. Calcola $\iiint_{[0,1]^3} xyz \, dV$ e $\iiint_{[0,1]^3} (x + yz) \, dV$.
:::
