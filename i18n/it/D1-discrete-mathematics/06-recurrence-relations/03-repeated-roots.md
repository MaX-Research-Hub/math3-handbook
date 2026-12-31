---
title: Radici ripetute
source: content/D1-discrete-mathematics/06-recurrence-relations/03-repeated-roots.md
source_hash: "de12843b"
translator: agent
reviewed_by: ""
---

La regola $a_n = 4a_{n-1} - 4a_{n-2}$ ha polinomio caratteristico $x^2 - 4x + 4 = (x - 2)^2$, con l'unica radice 2. La successione $2^n$ soddisfa la regola, così come i suoi multipli $b 2^n$. Ma questi non bastano per tutti i valori iniziali: $b 2^n$ ha $a_1 = 2a_0$. Ci serve una seconda soluzione. Prova $a_n = n 2^n$:
$$ n 2^n - 4(n-1) 2^{n-1} + 4(n-2) 2^{n-2} = 2^n \bigl( n - 2(n - 1) + (n - 2) \bigr) = 0 . $$
Quindi anche $n 2^n$ è una soluzione, e così pure $(b_1 + b_2 n) 2^n$. Con $a_0 = b_1$ e $a_1 = 2b_1 + 2b_2$, queste soluzioni danno qualsiasi coppia di valori iniziali. Questa sezione mostra che lo stesso vale per ogni radice ripetuta.

## Il teorema

Ricorda dall'algebra di scuola che una radice $r$ di un polinomio $p$ ha molteplicità $m$ quando $p(x) = (x - r)^m q(x)$ con $q(r) \ne 0$. Un polinomio di grado $k$ a coefficienti complessi si fattorizza in fattori $x - r$, quindi ha la forma
$$ p(x) = (x - r_1)^{m_1} (x - r_2)^{m_2} \cdots (x - r_s)^{m_s} , $$
con radici distinte $r_1, \dots, r_s$ e molteplicità $m_1 + \dots + m_s = k$. Nel teorema seguente un «polinomio di grado minore di $m$» può essere il polinomio nullo.

::: theorem thm:repeated-roots-solution (Radici ripetute)
Prendi una ricorrenza lineare omogenea il cui polinomio caratteristico ha le radici distinte $r_1, \dots, r_s$ con molteplicità $m_1, \dots, m_s$. Una successione $(a_n)$ è una soluzione se e solo se esistono polinomi $q_1, \dots, q_s$, con $q_j$ di grado minore di $m_j$, tali che
$$ a_n = q_1(n) r_1^n + q_2(n) r_2^n + \dots + q_s(n) r_s^n \qquad \text{per ogni } n \ge 0 . $$
:::

::: lean thm:repeated-roots-solution
:::

Quando tutte le radici sono semplici, ogni $q_j$ è una costante e il teorema diventa il @thm:distinct-roots-solution. Per la regola $a_n = 4a_{n-1} - 4a_{n-2}$ dà le soluzioni $(b_1 + b_2 n) 2^n$ che abbiamo trovato a mano. I $q_j$ hanno in tutto $m_1 + \dots + m_s = k$ coefficienti, uno per ogni valore iniziale.

::: example ex:rec-double-root (Una radice doppia)
Risolvi $a_n = 6a_{n-1} - 9a_{n-2}$ con $a_0 = 2$ e $a_1 = 3$. Il polinomio caratteristico è $x^2 - 6x + 9 = (x - 3)^2$. Quindi $a_n = (b_1 + b_2 n) 3^n$, e i valori iniziali danno $b_1 = 2$ e $3(b_1 + b_2) = 3$, quindi $b_2 = -1$ e $a_n = (2 - n) 3^n$. Verifica: la regola dà $a_2 = 18 - 18 = 0$, e la formula dà lo stesso.
:::

::: example ex:rec-polynomial-solutions (La radice 1 tre volte)
La regola $a_n = 3a_{n-1} - 3a_{n-2} + a_{n-3}$ ha polinomio caratteristico $x^3 - 3x^2 + 3x - 1 = (x - 1)^3$. Poiché $1^n = 1$, le sue soluzioni sono esattamente i polinomi $q(n)$ di grado al più 2. Supponi che una successione segua questa regola e che i suoi primi tre termini siano 1, 3 e 6. Allora è la successione dei numeri triangolari $\binom{n+2}{2}$, poiché questi seguono la regola e hanno gli stessi primi termini.
:::

La @fig:rec-growth confronta soluzioni con radici semplici e ripetute. Una radice $r > 1$ dà una crescita esponenziale, e la radice più grande prevale. Una radice ripetuta 1 dà un polinomio, che cresce più lentamente di qualsiasi potenza $r^n$ con $r > 1$.

::: figure fig:rec-growth {fig=d1-recurrence-growth width=0.85}
Quattro soluzioni di ricorrenze lineari su una scala di potenze di 2: $2^n$ (radice 2), $F_{n+1}$ (radici $\phi$ e $\psi$), $(n + 1)^2$ (radice 1 tre volte) e $n + 1$ (radice 1 due volte). Una successione geometrica $r^n$ è una retta di pendenza $\log_2 r$ su questa scala, e un polinomio si incurva verso il basso.
:::

## La dimostrazione

La dimostrazione lavora su una radice alla volta. Per un numero $r$ e una successione $a = (a_n)$, scrivi $\Delta_r a$ per la successione con termini
$$ (\Delta_r a)_n = a_{n+1} - r a_n . $$
Per un polinomio $p(x) = e_0 + e_1 x + \dots + e_k x^k$, scrivi $L_p a$ per la successione con termini
$$ (L_p a)_n = e_0 a_n + e_1 a_{n+1} + \dots + e_k a_{n+k} , $$
e di' che $a$ soddisfa $p$ quando $L_p a$ è la successione nulla. Una successione soddisfa la ricorrenza omogenea con polinomio caratteristico $p$ esattamente quando soddisfa $p$: questa è la regola @eq:rec-linear con $n + k$ al posto di $n$. Sia $\Delta_r$ sia $L_p$ rispettano somme e multipli di successioni.

::: lemma lem:rec-peel (Staccare una radice)
Sia $p(x) = (x - r) p_1(x)$. Per ogni successione $a$,
$$ L_p a = L_{p_1} (\Delta_r a) = \Delta_r (L_{p_1} a) . $$
In particolare, $a$ soddisfa $p$ se e solo se $\Delta_r a$ soddisfa $p_1$.
:::

::: proof
Scrivi $p_1(x) = g_0 + g_1 x + \dots + g_{k-1} x^{k-1}$. Allora
$$ p(x) = \sum_{i=0}^{k-1} g_i x^{i+1} - r \sum_{i=0}^{k-1} g_i x^i , $$
quindi il termine $n$ di $L_p a$ è $\sum_i g_i a_{n+i+1} - r \sum_i g_i a_{n+i}$. Questo è $\sum_i g_i (\Delta_r a)_{n+i}$, il termine $n$ di $L_{p_1} (\Delta_r a)$. È anche $(L_{p_1} a)_{n+1} - r (L_{p_1} a)_n$, il termine $n$ di $\Delta_r (L_{p_1} a)$.
:::

::: lean lem:rec-peel
:::

Vediamo ora che cosa fa $\Delta_r$ a una successione $q(n) s^n$, con un polinomio $q$ e un numero $s \ne 0$. Per definizione,
$$ \Delta_r \bigl( q(n) s^n \bigr) = \bigl( s \, q(n+1) - r \, q(n) \bigr) s^n . $$ {#eq:rec-delta}

::: lemma lem:rec-step (Un passo)
Siano $r, s \ne 0$, e sia $Q$ un polinomio di grado $d$.

1. Se $s \ne r$, allora $\Delta_r$ manda ogni $q(n) s^n$ con $\deg q = d$ in un $Q'(n) s^n$ con $\deg Q' = d$. Ogni $Q(n) s^n$ è $\Delta_r$ di un certo $q(n) s^n$ con $\deg q = d$.
2. Se $s = r$, allora $\Delta_r$ manda ogni $q(n) r^n$ con $\deg q = d$ in un $Q'(n) r^n$ con $\deg Q' < d$. Ogni $Q(n) r^n$ è $\Delta_r$ di un certo $q(n) r^n$ con $\deg q = d + 1$.
:::

::: proof
Sia $q$ con termine principale $c n^d$. Per l'@eq:rec-delta, $\Delta_r (q(n) s^n) = Q'(n) s^n$ con $Q'(n) = s q(n+1) - r q(n)$. Il termine principale di $q(n+1)$ è anch'esso $c n^d$, per il teorema binomiale.

1. Se $s \ne r$, il termine principale di $Q'$ è $(s - r) c n^d \ne 0$, quindi $\deg Q' = d$. Per la seconda affermazione usiamo l'induzione forte su $d$. Sia $Q$ con termine principale $e n^d$, e poni $q_0(n) = \frac{e}{s - r} n^d$. Allora $\Delta_r (q_0(n) s^n) = Q_0(n) s^n$, dove $Q_0$ ha lo stesso termine principale di $Q$. Quindi $Q - Q_0$ ha grado minore di $d$, oppure è nullo. Per l'ipotesi induttiva $(Q - Q_0)(n) s^n$ è $\Delta_r$ di qualche $q_1(n) s^n$ con $\deg q_1 < d$, e $q = q_0 + q_1$ funziona, poiché $\Delta_r$ rispetta le somme.
2. Se $s = r$, allora $Q'(n) = r \bigl( q(n+1) - q(n) \bigr)$, e i termini $c n^d$ si cancellano. Quindi $\deg Q' < d$. Per la seconda affermazione, $(n+1)^{d+1} - n^{d+1}$ ha termine principale $(d + 1) n^d$. Quindi $q_0(n) = \frac{e}{(d+1) r} n^{d+1}$ dà un $Q_0$ con termine principale $e n^d$, e l'induzione procede come nella parte 1.
:::

::: lean lem:rec-step
:::

::: proof (Dimostrazione del teorema sulle radici ripetute)
Usiamo l'induzione sull'ordine $k$. Per $k = 1$ la regola è $a_{n+1} = r_1 a_n$, le sue soluzioni sono le successioni $a_0 r_1^n$, e il teorema vale. Sia $k \ge 2$ e scrivi $p(x) = (x - r) p_1(x)$, dove $r = r_s$. Il polinomio $p_1$ ha le stesse radici e molteplicità di $p$, tranne che $r$ ha molteplicità $m_s - 1$, e sparisce quando $m_s = 1$. Il teorema vale per $p_1$ per ipotesi induttiva.

Sia $a_n = \sum_j q_j(n) r_j^n$ con $\deg q_j < m_j$. Per il @lem:rec-step, $\Delta_r a = \sum_j Q_j(n) r_j^n$ con $\deg Q_j < m_j$ per $j < s$ e $\deg Q_s < m_s - 1$. Per il teorema per $p_1$, $\Delta_r a$ soddisfa $p_1$, e per il @lem:rec-peel $a$ soddisfa $p$.

Viceversa, supponi che $a$ soddisfi $p$. Per il @lem:rec-peel, $\Delta_r a$ soddisfa $p_1$, quindi $\Delta_r a = \sum_j Q_j(n) r_j^n$ con i gradi indicati sopra. Per il @lem:rec-step esiste una successione $u_n = \sum_j q_j(n) r_j^n$ con $\Delta_r u = \Delta_r a$, $\deg q_j = \deg Q_j < m_j$ per $j < s$ e $\deg q_s \le \deg Q_s + 1 < m_s$. Allora $\Delta_r (a - u) = 0$, cioè $a_{n+1} - u_{n+1} = r (a_n - u_n)$ per ogni $n$. Quindi $a_n - u_n = c r^n$ con $c = a_0 - u_0$. Allora $a_n = u_n + c r^n$, che ha la forma del teorema: aggiungi $c$ al termine costante di $q_s$.
:::

Questa dimostrazione completa anche la dimostrazione del @thm:distinct-roots-solution per ogni ordine $k$. Nel linguaggio di A1, le soluzioni formano uno spazio vettoriale di dimensione $k$, e le successioni $n^i r_j^n$ con $i < m_j$ sono una base. Il Capitolo 7 trova le stesse formule in un altro modo, con le funzioni generatrici e i fratti semplici.

::: check chk:rec-repeated
1. Trova la soluzione di $a_n = 4a_{n-1} - 4a_{n-2}$ con $a_0 = 0$ e $a_1 = 2$.
2. Una ricorrenza ha polinomio caratteristico $(x - 1)^2 (x + 2)$. Scrivi la forma delle sue soluzioni.
3. È $a_n = n^2 2^n$ una soluzione di $a_n = 4a_{n-1} - 4a_{n-2}$?
:::
