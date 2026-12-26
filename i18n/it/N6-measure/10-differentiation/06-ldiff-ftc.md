---
title: Il teorema fondamentale del calcolo
source: content/N6-measure/10-differentiation/06-ldiff-ftc.md
source_hash: "197dfa63"
translator: agent
reviewed_by: ""
---

Per una funzione continua $f$ il teorema fondamentale del calcolo afferma due cose: $F(x) = \int_a^x f$ ha $F' = f$, e $\int_a^b F' = F(b) - F(a)$ quando $F'$ è continua. Per l'integrale di Lebesgue la prima vale quasi ovunque. La seconda richiede una condizione su $F$ più forte della continuità.

::: definition def:ldiff-absolutely-continuous (Funzione assolutamente continua)
Sia $F : [a, b] \to \mathbb{R}$ una funzione su un intervallo chiuso e limitato. È una **funzione assolutamente continua** se per ogni $\varepsilon > 0$ esiste $\delta > 0$ tale che
$$ \sum_{i=1}^{k} |F(b_i) - F(a_i)| < \varepsilon $$
per ogni famiglia finita di intervalli disgiunti $(a_i, b_i) \subseteq [a, b]$ con $\sum_i (b_i - a_i) < \delta$.
:::

Con $k = 1$, una funzione assolutamente continua è uniformemente continua. Una funzione di Lipschitz con $|F(x) - F(y)| \le L |x - y|$ è assolutamente continua, con $\delta = \varepsilon / L$. Per $f \in L^1[a, b]$ la funzione $F(x) = \int_a^x f$ è assolutamente continua: prendi $\delta$ dal @thm:lint-absolute-continuity per $|f|$ e per l'unione degli intervalli. Somme e multipli di funzioni assolutamente continue sono assolutamente continue.

::: proposition prop:ldiff-cantor (La funzione di Cantor)
La funzione di Cantor $c$ è continua e crescente su $[0, 1]$, e $c' = 0$ quasi ovunque. Non è assolutamente continua, e
$$ \int_0^1 c'(x) \, dx = 0 < 1 = c(1) - c(0) . $$
:::

::: proof
Ogni $x \in [0, 1] \setminus C$ appartiene a un intervallo aperto rimosso da $[0, 1]$ in una certa tappa, e $c$ è costante in quell'intervallo (@prop:bv-cantor-function), quindi $c'(x) = 0$. L'insieme di Cantor $C$ ha misura nulla (@ex:leb-cantor-null). La tappa $C_j$ è un'unione di $2^j$ intervalli chiusi disgiunti $[s_i, t_i]$ di lunghezza totale $(2/3)^j$. Poiché $c$ è costante sui vuoti tra questi intervalli, $\sum_i (c(t_i) - c(s_i)) = c(1) - c(0) = 1$. La lunghezza totale tende a $0$ mentre la somma resta $1$, quindi nessun $\delta$ funziona per $\varepsilon = 1$ (@fig:ldiff-cantor).
:::

::: figure fig:ldiff-cantor {fig=n6-ldiff-cantor width=0.95}
A sinistra: la funzione di Cantor $c$ (in nero), con gli intervalli di $C_3$ sull'asse (a colori). La funzione cresce solo su questi intervalli. A destra: per $j = 0, \dots, 8$, la lunghezza totale $(2/3)^j$ degli intervalli di $C_j$ (a colori) e l'incremento totale $1$ di $c$ su questi intervalli (in nero).
:::

::: theorem thm:ldiff-ftc (Teorema fondamentale del calcolo per l'integrale di Lebesgue)
Sia $a < b$.

1. Se $f \in L^1[a, b]$ e $F(x) = \int_a^x f$, allora $F'(x) = f(x)$ in ogni punto di Lebesgue $x \in (a, b)$ di $f$, quindi quasi ovunque.
2. Una funzione $F : [a, b] \to \mathbb{R}$ è assolutamente continua esattamente quando è derivabile quasi ovunque, $F' \in L^1[a, b]$ e
$$ F(x) = F(a) + \int_a^x F'(t) \, dt \qquad \text{per ogni } x \in [a, b] . $$ {#eq:ldiff-ftc}
:::

::: proof
Per la parte 1, poni $f = 0$ fuori da $[a, b]$. Per $h > 0$,
$$ \Big| \frac{F(x + h) - F(x)}{h} - f(x) \Big| = \Big| \frac1h \int_x^{x + h} (f(y) - f(x)) \, dy \Big| \le \frac{1}{h} \int_{x - h}^{x + h} |f(y) - f(x)| \, dy , $$
che è il doppio della media su $B(x, h)$ e tende a $0$. Il caso $h < 0$ è analogo.

Nella parte 2, la funzione dell'@eq:ldiff-ftc è assolutamente continua, come abbiamo visto. Ora sia $F$ assolutamente continua. Ha variazione limitata (@exr:ldiff-ac-bv), quindi la sua funzione di variazione $v(x) = V_a^x(F)$ è definita. Prendi intervalli disgiunti $(a_i, b_i)$ di lunghezza totale minore di $\delta$, e una partizione $P_i$ di ciascun $[a_i, b_i]$. Nel complesso i pezzi di tutte le $P_i$ sono di nuovo intervalli disgiunti di lunghezza totale minore di $\delta$, quindi $\sum_i V(F, P_i) < \varepsilon$. Passando agli estremi, $\sum_i (v(b_i) - v(a_i)) \le \varepsilon$. Dunque $v$ è assolutamente continua, e lo sono anche le funzioni crescenti $F_+$ e $F_-$ del @thm:bv-jordan, con $F = F(a) + F_+ - F_-$.

Sia $G$ crescente e assolutamente continua su $[a, b]$. Poni $G = G(a)$ a sinistra di $a$ e $G = G(b)$ a destra di $b$, e sia $\mu_G$ la sua misura di Lebesgue-Stieltjes (@thm:omeas-stieltjes). Poiché $G$ è continua, $\mu_G((s, t)) = G(t) - G(s)$. Sia $m(A) = 0$, e prendi $\delta$ per $\varepsilon$. Esistono intervalli aperti $I_1, I_2, \dots$ che ricoprono $A$ con lunghezza totale minore di $\delta$ (@def:omeas-lebesgue-outer). Per ogni $k$, $I_1 \cup \dots \cup I_k$ è un'unione disgiunta di intervalli aperti $(c_j, d_j)$ di lunghezza totale minore di $\delta$. Restringendoli a $[a, b]$ gli incrementi $G(d_j) - G(c_j)$ non cambiano, quindi $\mu_G(I_1 \cup \dots \cup I_k) < \varepsilon$. Al crescere di $k$, $\mu_G(A) \le \varepsilon$. Dunque $\mu_G \ll m$, e il @thm:radn-radon-nikodym dà $g \ge 0$ con $\mu_G = g \cdot m$. Allora $G(x) - G(a) = \mu_G((a, x]) = \int_a^x g$, con $\int_a^b g = G(b) - G(a)$.

Applica questo a $F_+$ e $F_-$, con densità $g_+$ e $g_-$. Allora $F(x) = F(a) + \int_a^x f$ con $f = g_+ - g_- \in L^1[a, b]$. Per la parte 1, $F' = f$ quasi ovunque, e si ottiene l'@eq:ldiff-ftc.
:::

Quindi una funzione assolutamente continua è l'integrale della sua derivata, e la funzione di Cantor mostra che la continuità e $F' = 0$ quasi ovunque non bastano. Il Capitolo 1 chiedeva l'integrale di una derivata limitata.

::: corollary cor:ldiff-bounded-derivative (Derivate limitate)
Sia $F$ derivabile in ogni punto di $[a, b]$, con derivate unilaterali in $a$ e $b$, e sia $|F'| \le L$. Allora $F'$ è integrabile e $\int_a^b F' = F(b) - F(a)$.
:::

::: proof
Per il teorema di Lagrange $|F(x) - F(y)| \le L |x - y|$, quindi $F$ è di Lipschitz, e dunque assolutamente continua. La parte 2 del @thm:ldiff-ftc dà il risultato. La derivata è misurabile: su $[a, b)$ è il limite delle funzioni continue $k (F(x + \frac1k) - F(x))$, con $F = F(b)$ a destra di $b$, e un solo punto non cambia la misurabilità.
:::

Indichiamo con $W$ la funzione di Volterra dell'@rem:riem-volterra. Ha derivata limitata su $[0, 1]$, quindi $\int_0^1 W' = W(1) - W(0)$ per l'integrale di Lebesgue, mentre l'integrale di Riemann di $W'$ non esiste.

::: check chk:ldiff-ftc
1. Sia $f = \mathbf{1}_{[0, 1/2]}$ su $[0, 1]$ e $F(x) = \int_0^x f$. In quali punti vale $F' = f$?
2. Perché una funzione con un salto non è assolutamente continua?
3. La funzione di Cantor è di Lipschitz?
:::
