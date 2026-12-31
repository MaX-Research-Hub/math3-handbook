---
title: Rappresentazioni unitarie
source: content/G12-lie-groups/07-peter-weyl-theorem/07-pewe-unitary.md
source_hash: "daf7bba9"
translator: agent
reviewed_by: ""
---

$L^2(G)$ è una somma di rappresentazioni di dimensione finita. Lo stesso vale per ogni spazio di Hilbert separabile su cui un gruppo compatto agisce per applicazioni unitarie.

::: definition def:pewe-unitary (Rappresentazione unitaria)
Una [rappresentazione unitaria]{.idx} di $G$ su uno spazio di Hilbert $H$ è un omomorfismo da $G$ al gruppo degli operatori unitari di $H$ tale che $g \mapsto gv$ è continua per ogni $v \in H$.
:::

::: lean def:pewe-unitary
:::

La continuità nella norma operativa sarebbe troppo chiedere. Nella rappresentazione regolare della circonferenza sia $a = e^{i\pi/m}$. Allora $R_a$ manda $e^{imt}$ nel suo opposto, quindi $\lVert R_a - I \rVert = 2$, benché $a \to 1$ per $m \to \infty$.

$H$ è la somma ortogonale degli sottospazi chiusi $H_1, H_2, \dots$ se questi sono a due a due ortogonali e le somme finite dei loro elementi sono densi in $H$. Allora ogni $v \in H$ è una somma convergente $\sum_j v_j$, dove $v_j$ è la proiezione ortogonale di $v$ su $H_j$.

::: lemma lem:pewe-subspace (Sottospazi di dimensione finita) {lean="none: the proof needs the spectral theorem for compact self-adjoint operators, which Mathlib does not have"}
Sia $H \ne \{0\}$ una rappresentazione unitaria di un gruppo compatto $G$. Allora $H$ ammette un sottospazio invariante di dimensione finita diverso da $\{0\}$.
:::

::: proof
Per $k \in C(G)$ e $v \in H$ sia $\pi(k)v \in H$ il vettore tale che
$$ \langle u, \pi(k)v \rangle = \int_G k(g)\,\langle u, gv \rangle \, dg \qquad \text{for all } u \in H . $$ {#eq:pewe-integrated}
Esiste per il @thm:hilb-riesz-frechet, poiché l'integrale è lineare in $u$ dopo coniugio e ha in valore assoluto a più $\lVert k \rVert_\infty\lVert u \rVert\,\lVert v \rVert$. Quindi $\lVert \pi(k)v \rVert \le \lVert k \rVert_\infty\lVert v \rVert$. La sostituzione $g \to a^{-1}g$ dà $a\,\pi(k)v = \pi(L_ak)v$.

Fissa $v$ con $\lVert v \rVert = 1$. Esiste un intorno di $e$ su cui $\operatorname{Re}\langle v, gv \rangle > \frac12$. Prendi una funzione continua $k \ge 0$ di integrale $1$ che si annulla all'esterno. Allora $\operatorname{Re}\langle v, \pi(k)v \rangle \ge \frac12$, quindi $\pi(k)v \ne 0$. Per il @thm:pewe-peter-weyl esiste $\varphi \in \mathcal{R}(G)$ con $\lVert k - \varphi \rVert_\infty < \frac12$. Allora $\lVert \pi(k)v - \pi(\varphi)v \rVert < \frac12$, e $\pi(\varphi)v \ne 0$.

Scrivi $\varphi(g) = \langle p, gq \rangle$ con $p, q$ in una rappresentazione $U$. Allora $L_a\varphi$ è $g \mapsto \langle ap, gq \rangle$. Quindi i vettori $\pi(\psi)v$, dove $\psi(g) = \langle p', gq \rangle$ con $p' \in U$, formano un sottospazio invariante di $H$. La sua dimensione è al più $\dim U$, e contiene $\pi(\varphi)v \ne 0$.
:::

::: theorem thm:pewe-unitary (Rappresentazioni unitarie di gruppi compatti) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
Sia $H$ una rappresentazione unitaria di un gruppo compatto $G$ su uno spazio di Hilbert separabile.

1. $H$ è la somma ortogonale di un numero finito o numerabile di sottospazi invarianti irriducibili di dimensione finita.
2. Per $V \in \widehat G$ il numero di questi sottospazi isomorfi a $V$ è la dimensione dello spazio $\operatorname{Hom}_G(V, H)$ delle applicazioni $G$-equivarianti $V \to H$. Quindi non dipende dalla scelta della somma.
:::

::: proof
1\. Sia $S$ la somma di tutti i sottospazi invarianti di dimensione finita di $H$. La chiusura di $S$ è invariante, così come il suo complementare ortogonale. Se questo complementare non fosse $\{0\}$, conterrebbe un sottospazio invariante di dimensione finita $\ne \{0\}$ per il @lem:pewe-subspace. Questa è una contraddizione, quindi $S$ è denso.

$H$ è separabile, quindi esiste una successione $s_1, s_2, \dots$ in $S$ densa in $H$. Ciascun $s_n$ appartiene a un sottospazio invariante di dimensione finita $F_n$. Sia $E_0 = \{0\}$ e $E_n = F_1 + \dots + F_n$. Il complementare ortogonale di $E_{n-1}$ in $E_n$ è un sottospazio invariante di dimensione finita, quindi è una somma ortogonale di sottospazi irriducibili (@sec:pewe-orthogonality). Tutti questi sottospazi per $n = 1, 2, \dots$ sono a due a due ortogonali, e le loro somme finite contengono ogni $s_n$.

2\. Siano $H_1, H_2, \dots$ i sottospazi, e sia $T \colon V \to H$ un'applicazione $G$-equivariante. La sua composizione con la proiezione su $H_j$ è un'applicazione $G$-equivariante. Per il lemma di Schur essa è $0$ se $H_j \not\cong V$, e un multiplo $c_jS_j$ di un isometria fissata $S_j \colon V \to H_j$ se $H_j \cong V$. Quindi $\lVert Tv \rVert^2 = \sum_j |c_j|^2\lVert v \rVert^2$. Se ci sono solo un numero finito di tali $j$, i numeri $c_j$ sono arbitrari, e la dimensione è il loro numero. Se ce ne sono infiniti, allora le $S_j$ sono indipendenti, e la dimensione è infinita.
:::

Chiamiamo questo numero la moltiplicità di $V$ in $H$.

::: example ex:pewe-regular (La rappresentazione regolare)
Fissa $V \in \widehat G$ e $v \in V$. La funzione $\varphi_{v,w}$ soddisfa $R_a\varphi_{v,w} = \varphi_{v,aw}$. Quindi $w \mapsto \varphi_{v,w}$ è un'applicazione $G$-equivariante da $V$ a $L^2(G)$. Per una base ortonormale $e_1, \dots, e_d$ di $V$, le immagini per $v = e_1, \dots, e_d$ sono le righe del blocco di $V$ nella @fig:pewe-blocks. Sono ortogonali, e ognuna è isomorfa a $V$. Quindi $V$ ha moltiplicità $d_V$ nella rappresentazione regolare.
:::

Per i gruppi che non sono compatti il teorema è falso. Il gruppo $\mathbb{R}$ agisce su $L^2(\mathbb{R})$ con $(R_ah)(x) = h(x + a)$. Un sottospazio invariante di dimensione finita $\ne \{0\}$ conterrebbe un autovettore comune $h$ degli $R_a$, poiché questi operatori commutano. Gli autovalori di un operatore unitario hanno valore assoluto $1$, quindi $|h|$ sarebbe costante quasi dappertutto. Ma una costante diversa da $0$ non appartiene a $L^2(\mathbb{R})$.

::: check chk:pewe-unitary
1. Quante volte compare la rappresentazione banale in $L^2(G)$, e dove?
2. Sia $U(1)$ che agisce su $L^2(\mathbb{R}^2)$ per rotazione. Descrivi lo spazio di tutte le $f$ con $f(R_t^{-1}x) = e^{imt}f(x)$, dove $R_t$ è la rotazione di angolo $t$.
3. Dove nella dimostrazione del @lem:pewe-subspace si usa che $G$ è compatto?
:::
