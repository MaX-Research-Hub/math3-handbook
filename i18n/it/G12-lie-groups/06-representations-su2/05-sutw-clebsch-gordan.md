---
title: Prodotti tensoriali
source: content/G12-lie-groups/06-representations-su2/05-sutw-clebsch-gordan.md
source_hash: "bb77fb73"
translator: agent
reviewed_by: ""
---

Come si scompone $V_m \otimes V_n$? Rispondiamo con applicazioni esplicite. Il tensore $p \otimes q$ è il polinomio $p(z)q(w)$ nelle quattro variabili $z_1, z_2, w_1, w_2$. Quindi $V_m \otimes V_n$ è lo spazio dei polinomi $P(z, w)$ omogenei di grado $m$ in $z$ e di grado $n$ in $w$, con $(gP)(z, w) = P(g^{-1}z, g^{-1}w)$. Sia
$$ \Omega = \frac{\partial}{\partial z_1}\frac{\partial}{\partial w_2} - \frac{\partial}{\partial z_2}\frac{\partial}{\partial w_1} . $$ {#eq:sutw-omega}

::: lemma lem:sutw-omega (L'operatore commuta con il gruppo) {lean="none: the statement uses the operator Omega on polynomials in z and w, which this library has not defined yet"}
$\Omega(gP) = g(\Omega P)$ per ogni $g \in SL(2, \mathbb{C})$ e per ogni polinomio $P(z, w)$.
:::

::: proof
Sia $h = g^{-1}$. La regola della catena dà $\frac{\partial}{\partial z_i}P(hz, hw) = \sum_k h_{ki}\frac{\partial P}{\partial z_k}(hz, hw)$, e analogamente per $w$. Quindi
$$ \Omega(gP)(z, w) = \sum_{k,l} (h_{k1}h_{l2} - h_{k2}h_{l1}) \frac{\partial^2 P}{\partial z_k\,\partial w_l}(hz, hw) . $$
La parentesi è $0$ per $k = l$, è $\det h$ per $(k, l) = (1, 2)$ e $-\det h$ per $(2, 1)$. Poiché $\det h = 1$, la somma è $(\Omega P)(hz, hw)$.
:::

Per $0 \le r \le \min(m, n)$ applica $\Omega$ a $P$ per $r$ volte, e poi poni $w = z$:
$$ T_r \colon V_m \otimes V_n \to V_{m+n-2r} , \qquad (T_rP)(z) = (\Omega^rP)(z, z) . $$ {#eq:sutw-transvectant}
Per il lemma $T_r$ è un'applicazione di rappresentazioni di $SU(2)$. $T_0(p \otimes q) = pq$ è il prodotto, e $T_1(p \otimes q)$ è il determinante jacobiano di $p$ e $q$.

::: theorem thm:sutw-clebsch-gordan (Prodotti tensoriali) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
L'applicazione $P \mapsto (T_0P, T_1P, \dots, T_kP)$ con $k = \min(m, n)$ è un isomorfismo di rappresentazioni di $SU(2)$
$$ V_m \otimes V_n \cong V_{m+n} \oplus V_{m+n-2} \oplus \dots \oplus V_{|m-n|} . $$ {#eq:sutw-clebsch-gordan}
:::

::: proof
*Nessun $T_r$ è $0$.* Per $P = z_1^mw_2^n$ solo il primo prodotto nell'@eq:sutw-omega contribuisce. Quindi $T_rP = \frac{m!}{(m-r)!}\frac{n!}{(n-r)!}z_1^{m-r}z_2^{n-r} \ne 0$.

*L'applicazione è suriettiva.* Sia $U$ il secondo membro dell'@eq:sutw-clebsch-gordan e $J \subseteq U$ l'immagine. Supponi che $J \ne U$. Per un prodotto scalare invariante su $U$, il complementare $J^\perp$ non è $0$, quindi contiene un sottospazio irriducibile $W$. Gli addendi di $U$ hanno dimensioni diverse, quindi per la @prop:sutw-schur $W$ è uno di essi, diciamo $V_{m+n-2r}$. Per il @lem:sutw-orthogonal gli altri addendi sono ortogonali a $W$. Quindi $J$ sta nella somma degli altri, e $T_r = 0$, che è falso.

*Le dimensioni sono uguali.* La somma di $m + n - 2r + 1$ per $r = 0, \dots, k$ è $(k + 1)(m + n + 1 - k) = (m + 1)(n + 1)$. Quindi l'applicazione è biiettiva.
:::

A9 ha la decomposizione per moduli di $\mathfrak{sl}_2$ (@thm:sltw-clebsch-gordan), trovata con un conteggio di pesi. Per i caratteri il teorema dice $\chi_m\chi_n = \chi_{m+n} + \chi_{m+n-2} + \dots + \chi_{|m-n|}$.

::: example ex:sutw-three-two ($V_3 \otimes V_2$)
$V_3 \otimes V_2 \cong V_5 \oplus V_3 \oplus V_1$, e $4 \cdot 3 = 12 = 6 + 4 + 2$. I prodotti $p_i \otimes p_j$ hanno pesi $(3 - 2i) + (2 - 2j)$. I $12$ punti della @fig:sutw-product formano tre file, una per ogni componente.
:::

::: figure fig:sutw-product {fig=g12-sutw-product width=0.75}
I pesi di $V_3 \otimes V_2$. Il punto nella colonna $3 - 2i$ e nella riga $2 - 2j$ rappresenta $p_i \otimes p_j$, e il suo numero è la somma. Le tre file hanno i pesi di $V_5$, $V_3$ e $V_1$. Mostrano solo il conteggio: un vettore di peso di $V_3$ è una combinazione di più prodotti.
:::

::: example ex:sutw-one-one ($V_1 \otimes V_1$)
In termini di $p_0 = z_2$ e $p_1 = -z_1$ le componenti di $V_1 \otimes V_1$ hanno le basi ortonormali
$$ V_2 : \; p_0 \otimes p_0 , \;\; \tfrac{1}{\sqrt2}(p_0 \otimes p_1 + p_1 \otimes p_0) , \;\; p_1 \otimes p_1 ; \qquad V_0 : \; \tfrac{1}{\sqrt2}(p_0 \otimes p_1 - p_1 \otimes p_0) . $$
Quindi $V_2 = \operatorname{Sym}^2 V_1$ e $V_0 = \Lambda^2 V_1$. In generale lo scambio tra $z$ e $w$ cambia il segno di $\Omega$. Quindi su $V_m \otimes V_m$ la componente $V_{2m-2r}$ è simmetrica per $r$ pari e alternante per $r$ dispari (@exr:sutw-squares).
:::

Per $n = m$ l'ultima componente è $V_0$. Quindi esiste su $V_m$ una forma bilineare non nulla invariante per il gruppo, e a meno di un fattore è $\Omega^m(p(z)q(w))$. La Sezione 6.8 la usa.

::: pitfall pit:sutw-tensor (Non è un prodotto tensoriale dei gruppi)
$V_m \otimes V_n$ è riducibile rispetto a $SU(2)$ se $m, n \ge 1$. Il gruppo $SU(2) \times SU(2)$ agisce anch'esso su di esso, con $(g, h)(v \otimes w) = gv \otimes hw$. Questa rappresentazione è irriducibile (@exr:sutw-so4). Il teorema riguarda le coppie $(g, g)$.
:::

::: check chk:sutw-clebsch-gordan
1. Scomponi $V_4 \otimes V_2$ e verifica le dimensioni.
2. Calcola $T_1$ e $T_2$ per $P = z_1^2w_2^2$ in $V_2 \otimes V_2$.
3. Per quali $m$ e $n$ il prodotto $V_m \otimes V_n$ contiene la componente $V_0$?
:::
