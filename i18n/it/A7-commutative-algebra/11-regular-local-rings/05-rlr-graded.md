---
title: L'anello graduato
label: sec:rlr-graded
source: content/A7-commutative-algebra/11-regular-local-rings/05-rlr-graded.md
source_hash: "64d365bc"
translator: agent
reviewed_by: ""
---

Il Capitolo 9 associa a un anello locale l'anello graduato $\operatorname{gr}_{\mathfrak{m}}(A) = \bigoplus_{i \ge 0} \mathfrak{m}^i/\mathfrak{m}^{i+1}$. Per un'ipersuperficie con forma iniziale $f_s$ è $k[x_1, \dots, x_n]/(f_s)$ (@lem:hsam-lowest-form), l'anello del cono tangente. Lo spazio cotangente è la sua componente di grado $1$. Per un anello locale regolare questa componente determina tutte le altre.

## Si ottengono anelli di polinomi

::: theorem thm:rlr-graded (L'anello graduato di un anello locale regolare)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano di dimensione $d$. Allora $A$ è regolare se e solo se $\operatorname{gr}_{\mathfrak{m}}(A) \cong k[X_1, \dots, X_d]$ come $k$-algebre graduate, dove ogni $X_i$ ha grado $1$.

Se $A$ è regolare e $x_1, \dots, x_d$ generano $\mathfrak{m}$, allora si ottiene un isomorfismo di questo tipo mandando $X_i$ nella classe di $x_i$ in $\mathfrak{m}/\mathfrak{m}^2$.
:::

::: proof
Se $\operatorname{gr}_{\mathfrak{m}}(A) \cong k[X_1, \dots, X_d]$, confrontiamo le componenti di grado $1$. Otteniamo $\operatorname{edim} A = \dim_k \mathfrak{m}/\mathfrak{m}^2 = d$, quindi $A$ è regolare.

Viceversa, sia $\mathfrak{m} = (x_1, \dots, x_d)$ e $S = k[X_1, \dots, X_d]$. Le classi degli $x_i$ generano $\operatorname{gr}_{\mathfrak{m}}(A)$ come $k$-algebra (@lem:hsam-associated-graded). Quindi l'applicazione $\varphi : S \to \operatorname{gr}_{\mathfrak{m}}(A)$ del teorema è suriettiva e conserva i gradi. Mostriamo che una relazione renderebbe $A$ troppo piccolo rispetto alla sua dimensione.

Per $d = 0$ entrambi gli anelli sono $k$. Sia $d \ge 1$ e supponiamo che $\varphi$ non sia iniettiva. Il suo nucleo è un ideale graduato, quindi contiene una forma non nulla $g$. Il suo grado $s$ è almeno $1$, poiché $\varphi$ è l'identità sulle costanti $k$. Il nucleo contiene $gS$, e la moltiplicazione per $g$ è iniettiva su $S$. Le forme di grado $i$ in $S$ hanno dimensione $\binom{i+d-1}{d-1}$. Quindi per $i \ge s$
$$ \dim_k \mathfrak{m}^i/\mathfrak{m}^{i+1} \le \binom{i+d-1}{d-1} - \binom{i-s+d-1}{d-1} , $$
e per $i < s$ la dimensione non supera il primo termine. Sommiamo su $i < n$, come nella @prop:hsam-hypersurface-lengths. Per $n \ge s$
$$ \ell(A/\mathfrak{m}^n) \le \binom{n+d-1}{d} - \binom{n-s+d-1}{d} . $$ {#eq:rlr-too-small}
Entrambi i coefficienti binomiali sono polinomi in $n$ con termine direttore $n^d/d!$, quindi il secondo membro è un polinomio di grado al più $d - 1$. Dunque il grado $d(A)$ del polinomio di Hilbert-Samuel di $A$ (Capitolo 9) è al più $d - 1$, contro $d(A) = \dim A = d$ (@thm:hsam-dimension). Quindi $\varphi$ è un isomorfismo.
:::

::: lean thm:rlr-graded
:::

La dimostrazione non usa il @thm:rlr-domain. Anzi, porta a una seconda dimostrazione di quel teorema, poiché le forme iniziali si moltiplicano in un anello di polinomi (@exr:rlr-domain).

::: corollary cor:rlr-lengths (Lunghezze in un anello locale regolare)
Sia $(A, \mathfrak{m}, k)$ un anello locale regolare di dimensione $d$. Allora $\ell(A/\mathfrak{m}^n) = \binom{n+d-1}{d}$ per ogni $n \ge 1$, e $A$ ha molteplicità $1$.
:::

::: proof
Il livello $\mathfrak{m}^i/\mathfrak{m}^{i+1}$ ha la dimensione $\binom{i+d-1}{d-1}$ delle forme di grado $i$. Sommando su $i < n$ si ottiene la lunghezza, con termine direttore $n^d/d!$. Per $d = 0$ la lunghezza è $1$.
:::

::: lean cor:rlr-lengths
:::

Quindi, se si guardano solo le lunghezze, un anello locale regolare di dimensione $d$ è uguale allo spazio affine di dimensione $d$, qualunque sia l'anello. Per $\mathbb{Z}[x]_{(p, x)}$ e $\mathbb{F}_p[x, y]_{(x, y)}$ le lunghezze coincidono. Il viceversa della seconda affermazione non vale. L'anello locale di $k[x, y]/(x^2, xy)$ ha molteplicità $1$ e non è regolare.

## Il cono tangente in un punto regolare

Per il @thm:rlr-graded il cono tangente in un punto regolare è uno spazio lineare di dimensione $d$. Per un'ipersuperficie $f = 0$ passante per l'origine questo dice che la forma iniziale di $f$ è lineare, e il cono tangente è l'iperpiano su cui questa forma si annulla. La @fig:rlr-graded mostra due punti del nodo.

::: figure fig:rlr-graded {fig=a7-rlr-graded width=0.92}
Due punti del nodo $y^2 = x^2 + x^3$ con i loro coni tangenti. A sinistra, il punto liscio $(-1, 0)$: la forma iniziale è $-u$ con $u = x + 1$, e il cono è una retta. A destra, l'origine: la forma iniziale è $y^2 - x^2$, e il cono è formato da due rette.
:::

In $(-1, 0)$ poniamo $u = x + 1$. Allora $y^2 - x^2(1 + x) = y^2 - (u - 1)^2u$ ha forma iniziale $-u$, e l'anello graduato è $k[u, y]/(u) \cong k[y]$. Nell'origine l'anello graduato è $k[x, y]/(y^2 - x^2)$, che non è un anello di polinomi.

::: check chk:rlr-graded
1. Qual è la dimensione di $\mathfrak{m}^2/\mathfrak{m}^3$ in un anello locale regolare di dimensione $3$?
2. Per quali $c \in k$ l'anello graduato di $y^2 = cx + x^3$ nell'origine è un anello di polinomi?
3. Un anello locale di dimensione $1$ ha $\dim_k \mathfrak{m}^i/\mathfrak{m}^{i+1} = 2$ per ogni $i \ge 1$. È regolare?
:::
