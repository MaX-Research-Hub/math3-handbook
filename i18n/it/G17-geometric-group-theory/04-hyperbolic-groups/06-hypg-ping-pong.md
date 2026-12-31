---
title: Ping-pong
source: content/G17-geometric-group-theory/04-hyperbolic-groups/06-hypg-ping-pong.md
source_hash: "b2006b1d"
translator: agent
reviewed_by: ""
---

Per dimostrare che due elementi $a, b$ formano una base di un gruppo libero, devi esaminare ogni parola ridotta in $a$ e $b$. Il prossimo lemma lo fa con un'azione e due insiemi. Gli elementi lanciano un punto da un insieme all'altro, come una palla tra due giocatori.

::: lemma lem:hypg-ping-pong (Lemma del ping-pong)
Un gruppo agisca su un insieme $X$, e siano $a, b$ due suoi elementi. Siano $A, B \subseteq X$ disgiunti e non vuoti, con
$$ a^n(B) \subseteq A \quad \text{e} \quad b^n(A) \subseteq B \qquad \text{per ogni } n \neq 0 . $$
Allora $a$ e $b$ formano una base di un gruppo libero di rango $2$.
:::

Questo è il **lemma del ping-pong** per due elementi.

::: proof
Sia $w$ una parola ridotta non vuota in $a, b$. Mostriamo che $w \neq 1$. Supponi dapprima che $w = a^{n_1}b^{n_2}a^{n_3} \cdots a^{n_k}$ cominci e finisca con una potenza di $a$, con tutti gli $n_i \neq 0$. L'ultima potenza manda $B$ in $A$, quella precedente la manda in $B$, e così via. Quindi $w(B) \subseteq A$, e $w \neq 1$. Se $w$ ha un'altra forma, prendi $n$ maggiore dei valori assoluti di tutti gli esponenti in $w$. Allora $a^nwa^{-n}$ ha la prima forma, quindi non è $1$, e $w \neq 1$.
:::

::: example ex:hypg-sanov (Due matrici)
Le matrici $a = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ e $b = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$ generano un gruppo libero di rango $2$. Agiscono su $\mathbb{R}^2$ con $a^n(x, y) = (x + 2ny, y)$ e $b^n(x, y) = (x, y + 2nx)$. Sia $A$ l'insieme di tutti gli $(x, y)$ con $|x| > |y|$ e $B$ l'insieme con $|x| < |y|$. Per $(x, y) \in B$ e $n \neq 0$ si ha $|x + 2ny| \geq 2|y| - |x| > |y|$, quindi $a^n(B) \subseteq A$. Allo stesso modo $b^n(A) \subseteq B$. Su $\mathbb{H}^2$ le matrici agiscono con $z \mapsto z + 2$ e $z \mapsto \frac{z}{2z + 1}$ (@fig:hypg-pingpong).
:::

::: figure fig:hypg-pingpong {fig=g17-hypg-pingpong width=0.62}
I moti $a$ e $b$ dell'@ex:hypg-sanov nel disco. Quattro semidischi si toccano nei quattro punti ideali $-1, 0, 1, \infty$. $a$ manda l'esterno di $A_-$ sull'esterno di $A_+$, e $b$ manda l'esterno di $B_-$ sull'esterno di $B_+$. La parte fra i due è mandata da ogni $a^n$ con $n \neq 0$ in $A_- \cup A_+$, e da $b^n$ in $B_- \cup B_+$.
:::

::: pitfall (Attenzione)
L'ipotesi deve valere per ogni $n \neq 0$, quindi $a$ e $b$ hanno ordine infinito. Per elementi di ordine finito puoi richiedere che valga per ogni $a^n \neq 1$ e $b^n \neq 1$. Così ottieni il prodotto libero di $\langle a \rangle$ e $\langle b \rangle$ se uno dei due ordini è almeno $3$. Per due elementi di ordine $2$ non funziona. Siano $a$ e $b$ tutti e due lo scambio di due punti $1$ e $2$, con $A = \{ 1 \}$ e $B = \{ 2 \}$. Le inclusioni valgono, ma $ab = 1$.
:::

## Sottogruppi liberi di gruppi iperbolici

::: theorem thm:hypg-free-subgroup (Sottogruppi liberi)
Sia $G$ un gruppo iperbolico, sia $g \in G$ di ordine infinito, sia $x \in G$ con $x \notin E(g)$, e sia $h = xgx^{-1}$. Allora $g^N$ e $h^N$ formano una base di un gruppo libero di rango $2$ per ogni $N$ sufficientemente grande. Quindi un gruppo iperbolico o è finito, oppure ha un sottogruppo di indice finito isomorfo a $\mathbb{Z}$, oppure contiene un gruppo libero di rango $2$.
:::

::: proof
Fissa $\delta$, e sia $R$ il numero del @thm:hypg-morse per le quasi-geodetiche $s \mapsto g^{\lfloor s \rfloor}$ e $s \mapsto h^{\lfloor s \rfloor}$.

*I numeri $(g^i \mid h^j)_1$ con $i, j \neq 0$ sono limitati.* Supponi il contrario. Allora sono illimitati per un fissato segno di $i$ e $j$. Supponi che siano tutti e due positivi, poiché gli altri casi sono analoghi. Sia $l \geq 0$. Scegli $i, j > 0$ tali che $(g^i \mid h^j)_1$ sia maggiore di $|h^{j'}|$ per ogni $j' \leq l$ e maggiore di $2|x| + |g^l| + R + 2\delta$. Allora $j > l$, poiché $(g^i \mid h^j)_1 \leq |h^j|$. La quasi-geodetica $x, xg, \dots, xg^j$ passa per $xg^l$, quindi qualche $u \in [x, xg^j]$ è a distanza al più $R$ da $xg^l$. Nel quadrilatero $1, x, xg^j, h^j$ due lati hanno lunghezza $|x|$, poiché $h^j = xg^jx^{-1}$. Quindi $u$ è a distanza al più $|x| + 2\delta$ da qualche $u' \in [1, h^j]$. Ora $|u'| \leq |x| + 2\delta + R + |xg^l| < (g^i \mid h^j)_1$. Per il @lem:hypg-product $u'$ è a distanza al più $4\delta$ da un punto di $[1, g^i]$, che è a distanza al più $R$ da una potenza di $g$. Quindi $xg^l$ è a distanza al più $T_0 = 2R + |x| + 6\delta$ da $\langle g \rangle$.

Quindi per ogni $l \geq 0$ esistono un intero $a_l$ e $b_l \in B(T_0)$ con $xg^l = g^{a_l}b_l$. Poiché la palla è finita, $b_l = b_{l'}$ per qualche $l < l'$. Allora $xg^{l' - l}x^{-1} = (xg^{l'})(xg^l)^{-1} = g^{a_{l'} - a_l}$. Non è $1$, poiché $g$ ha ordine infinito. Quindi $x \in E(g)$, una contraddizione.

*Il gruppo libero.* Sia $m \geq R$ una maggiorazione per tutti i $(g^i \mid h^j)_1$ con $i, j \neq 0$. Per $i > 0$ il punto $1$ è a distanza al più $R$ da ogni geodetica da $g^{-i}$ a $g^i$, quindi $(g^{-i} \mid g^i)_1 \leq R \leq m$ per il @lem:hypg-product, e lo stesso vale per $h$. Per la parte 1 del @thm:hypg-centralizer, $|g^N|$ e $|h^N|$ sono maggiori di $2m + 6\delta$ per ogni $N$ sufficientemente grande. Sia $w = s_1s_2 \cdots s_n$ con $n \geq 1$ una parola ridotta in $g^N$ e $h^N$, dove ogni $s_i$ è uno di questi due elementi o il suo inverso. I punti $x_i = s_1 \cdots s_i$ soddisfano
$$ (x_{i-1} \mid x_{i+1})_{x_i} = (s_i^{-1} \mid s_{i+1})_1 \leq m , $$
poiché $s_{i+1} \neq s_i^{-1}$. Per il @lem:hypg-broken con $\eta = 3\delta$ si ha $x_n \neq x_0$, quindi $w \neq 1$.

*I tre casi.* Se $G$ è infinito, prendi $g$ dalla @prop:hypg-infinite-order. Se $E(g) = G$, allora $\langle g \rangle$ ha indice finito in $G$ (@thm:hypg-centralizer). Altrimenti esiste un $x$ come sopra.
:::

Le potenze di $g$ restano vicino a una geodetica, e allo stesso modo quelle di $h$. La condizione $x \notin E(g)$ dice che le due rette sono vicine solo in una parte limitata (@fig:hypg-axes).

::: figure fig:hypg-axes {fig=g17-hypg-axes width=0.62}
Due moti del gruppo dell'ottagono e i loro assi nel disco. Ogni moto trasla il proprio asse lungo se stesso. Gli assi terminano in quattro punti diversi. I due dischi ombreggiati agli estremi dell'asse di $u$ mostrano dove ogni $u^n$ con $n \neq 0$ manda il resto del disco.
:::

::: check chk:hypg-ping-pong
1. Le matrici $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$ generano un gruppo libero di rango $2$? Calcola $ab^{-1}a$ e le sue potenze.
2. Quale dei tre casi del @thm:hypg-free-subgroup vale per $\mathbb{Z}/2 * \mathbb{Z}/2$, e quale per $\pi_1(M_2)$?
:::
