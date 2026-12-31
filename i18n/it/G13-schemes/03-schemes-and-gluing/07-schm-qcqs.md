---
title: Funzioni con un denominatore
source: content/G13-schemes/03-schemes-and-gluing/07-schm-qcqs.md
source_hash: "8764fdd1"
translator: agent
reviewed_by: ""
---

## Due condizioni di finitezza

Su uno schema affine $\operatorname{Spec} A$ le funzioni su $D(f)$ sono le frazioni $a/f^n$. Su uno schema generale una funzione su $X_f$ ha un denominatore su ogni pezzo affine. Per trovare un denominatore unico per tutti i pezzi servono un numero finito di pezzi, e un numero finito di pezzi nelle intersezioni.

::: definition def:schm-qcqs (Quasicompatto e quasiseparato)
Uno schema $X$ è *quasicompatto* se ogni ricoprimento aperto di $X$ ammette un sottoricoprimento finito. È uno **schema quasiseparato** se l'intersezione di due qualsiasi sottoinsiemi aperti quasicompatti di $X$ è quasicompatta.
:::

::: lean def:schm-qcqs
:::

Uno schema è quasicompatto esattamente quando è un'unione finita di aperti affini (@exr:schm-quasi-compact). Uno schema affine è quasiseparato: un aperto quasicompatto di $\operatorname{Spec} A$ è un'unione finita di aperti principali $D(f)$, e $D(f) \cap D(g) = D(fg)$. Per gli altri schemi basta verificare un ricoprimento finito.

::: lemma lem:schm-qs-test (Una verifica su un solo ricoprimento) {lean="none: the proof is long and is left to a later pass"}
Sia $X = U_1 \cup \dots \cup U_r$ un ricoprimento finito per aperti affini tale che $U_i \cap U_j$ sia quasicompatto per ogni $i, j$. Allora $X$ è quasicompatto e quasiseparato.
:::

::: proof
$X$ è un'unione finita di insiemi quasicompatti, quindi è quasicompatto. Sia $V$ un aperto quasicompatto. È un'unione finita di insiemi $W$, ciascuno aperto principale di qualche $U_i$. L'insieme $U_i \cap U_j$ è quasicompatto e aperto nello schema affine $U_i$. Quindi $W \cap U_j = W \cap (U_i \cap U_j)$ è l'intersezione di due aperti quasicompatti di $U_i$, ed è quasicompatto. Perciò $V \cap U_j$ è quasicompatto per ogni $j$.

Sia $V'$ un secondo aperto quasicompatto. Allora $V \cap V'$ è l'unione degli $r$ insiemi $(V \cap U_j) \cap (V' \cap U_j)$. Ciascuno è l'intersezione di due aperti quasicompatti dello schema affine $U_j$, quindi è quasicompatto.
:::

Ogni schema localmente noetheriano è quasiseparato (@exr:schm-noetherian-qs). Gli spazi $\mathbb{P}^n_A$ sono quasicompatti e quasiseparati per ogni anello $A$, poiché i loro pezzi si intersecano in aperti affini. Uno schema che non è quasiseparato deve avere un pezzo affine il cui anello non è noetheriano, come nell'@exr:schm-two-origins-plane.

## Un denominatore per tutti i pezzi

::: lemma lem:schm-qcqs (Funzioni sull'aperto dove f è invertibile)
Sia $X$ uno schema e $f \in \Gamma(X, \mathcal{O}_X)$.

1. Sia $X$ quasicompatto e sia $a \in \Gamma(X, \mathcal{O}_X)$ con $a|_{X_f} = 0$. Allora $f^na = 0$ per qualche $n \ge 0$.
2. Sia $X$ quasicompatto e quasiseparato e sia $b \in \mathcal{O}_X(X_f)$. Allora esistono $n \ge 0$ e $c \in \Gamma(X, \mathcal{O}_X)$ con $c|_{X_f} = f^nb$.

Perciò per uno schema $X$ quasicompatto e quasiseparato l'omomorfismo
$$ \Gamma(X, \mathcal{O}_X)_f \to \mathcal{O}_X(X_f) , \qquad a/f^n \mapsto a|_{X_f} \, f^{-n} $$ {#eq:schm-qcqs}
è un isomorfismo.
:::

::: proof
Sia $X = U_1 \cup \dots \cup U_r$ con aperti affini $U_i$. L'insieme $U_i \cap X_f$ è l'aperto principale di $f|_{U_i}$ in $U_i$, quindi $\mathcal{O}_X(U_i \cap X_f) = \mathcal{O}_X(U_i)_f$.

1. La restrizione di $a$ a $U_i$ è $0$ in $\mathcal{O}_X(U_i)_f$. Quindi $f^{n_i}a = 0$ su $U_i$ per qualche $n_i$. Prendi $n$ come il massimo degli $n_i$. Allora $f^na = 0$ su tutti gli $U_i$, quindi $f^na = 0$.
2. Su $U_i \cap X_f$ si ha $b = c_i/f^m$ con $c_i \in \mathcal{O}_X(U_i)$. Prendi lo stesso $m$ per tutti gli $i$. Su $U_i \cap U_j \cap X_f$ sia $c_i$ sia $c_j$ sono uguali a $f^mb$, quindi $c_i - c_j$ lì è $0$. Lo schema $U_i \cap U_j$ è quasicompatto, poiché $X$ è quasiseparato. Per la parte 1 applicata a questo schema, $f^s(c_i - c_j) = 0$ su $U_i \cap U_j$ per qualche $s$, e prendiamo lo stesso $s$ per tutte le coppie. Quindi le funzioni $f^sc_i$ coincidono sulle intersezioni e si incollano in una funzione $c \in \Gamma(X, \mathcal{O}_X)$. Su $X_f$ essa vale $f^{s+m}b$.

Nell'@eq:schm-qcqs l'iniettività è la parte 1: se $a|_{X_f}f^{-n} = 0$, allora $f^ra = 0$ per qualche $r$, e $a/f^n = 0$. La suriettività è la parte 2.
:::

::: lean lem:schm-qcqs
:::

La quasicompattezza non si può eliminare (@exr:schm-no-qc).

## Quando uno schema è affine?

L'applicazione canonica $u_X : X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$ stabilisce se $X$ è affine (@cor:aff-canonical-map), ma può essere difficile da calcolare. Il criterio successivo richiede solo poche funzioni.

::: theorem thm:schm-affine-criterion (Un criterio per gli schemi affini)
Sia $X$ uno schema e $A = \Gamma(X, \mathcal{O}_X)$. Allora $X$ è affine esattamente quando esistono un numero finito di elementi $f_1, \dots, f_n \in A$ che generano l'ideale $A$ e per i quali tutti gli aperti $X_{f_i}$ sono affini.
:::

::: proof
Se $X$ è affine, prendi $n = 1$ e $f_1 = 1$.

Viceversa, siano dati $f_i$ di questo tipo. *Essi forniscono un ricoprimento.* Scrivi $1 = \sum_i c_if_i$ in $A$. Se un punto $x$ non appartiene a nessun $X_{f_i}$, allora $1 = \sum_i c_i(x)f_i(x) = 0$ nel campo $\kappa(x)$. Questo è impossibile. Quindi $X = X_{f_1} \cup \dots \cup X_{f_n}$.

*Lo schema $X$ è quasicompatto e quasiseparato.* L'insieme $X_{f_i} \cap X_{f_j}$ è l'aperto principale di $f_j|_{X_{f_i}}$ nello schema affine $X_{f_i}$. Quindi è affine, ed è quasicompatto. Ora usa il @lem:schm-qs-test.

*L'applicazione canonica è un isomorfismo.* Per l'@eq:aff-preimage si ha $u_X^{-1}(D(f_i)) = X_{f_i}$. La restrizione $X_{f_i} \to D(f_i) = \operatorname{Spec} A_{f_i}$ è un morfismo di schemi affini, e corrisponde all'omomorfismo $A_{f_i} \to \mathcal{O}_X(X_{f_i})$. Per il @lem:schm-qcqs questo è un isomorfismo di anelli, quindi $X_{f_i} \to D(f_i)$ è un isomorfismo (@cor:aff-duality). Gli insiemi $D(f_i)$ ricoprono $\operatorname{Spec} A$, poiché gli $f_i$ generano $A$. Quindi $u_X$ è un isomorfismo.
:::

::: lean thm:schm-affine-criterion
:::

La condizione che gli $f_i$ generino $A$ è necessaria. Nel piano privato dell'origine $U$ le funzioni $x$ e $y$ hanno insiemi affini $U_x$ e $U_y$ che ricoprono $U$. Ma $x$ e $y$ non generano $k[x, y]$, e $U$ non è affine.

::: example ex:schm-product-of-fields (Infiniti punti e un solo anello)
Sia $X = \bigsqcup_p \operatorname{Spec}\mathbb{F}_p$ su tutti i numeri primi $p$. I suoi punti sono i numeri primi, con la topologia discreta. Una funzione su $X$ è una famiglia di valori, quindi $B = \Gamma(X, \mathcal{O}_X) = \prod_p \mathbb{F}_p$. Lo spazio $X$ non è quasicompatto, quindi $X$ non è affine, e $\operatorname{Spec} B$ è uno schema diverso.

Sia $e_p \in B$ l'elemento con componente $1$ in posizione $p$ e $0$ in tutte le altre posizioni. L'immagine del punto $p$ in $\operatorname{Spec} B$ è il nucleo della proiezione $B \to \mathbb{F}_p$, e $e_p$ non vi appartiene. Le famiglie con solo un numero finito di componenti non nulle formano un ideale $I \ne B$. Sia $\mathfrak{m}$ un ideale massimale con $I \subseteq \mathfrak{m}$. Contiene tutti gli $e_p$, quindi non appartiene all'immagine di $X$. Perciò $\operatorname{Spec} B$ ha più punti di $X$.

Qual è la caratteristica di $B/\mathfrak{m}$? Per un numero primo $p$ l'elemento $p + e_p$ non ha nessuna componente $0$: in posizione $p$ vale $1$, e in posizione $q \ne p$ vale $p \ne 0$ in $\mathbb{F}_q$. Quindi è un'unità. Poiché $e_p \in \mathfrak{m}$, il numero $p$ non appartiene a $\mathfrak{m}$. Questo vale per ogni $p$, quindi $B/\mathfrak{m}$ è un campo di caratteristica $0$, costruito a partire da campi finiti.
:::

::: check chk:schm-qcqs
1. Sia $X = \mathbb{P}^1_A$. Quali aperti sono della forma $X_f$ per $f \in \Gamma(X, \mathcal{O}_X)$?
2. Sia $X$ la retta con due origini su $k$ e $f = t$. Calcola entrambi i membri dell'@eq:schm-qcqs.
3. Dove nella dimostrazione della parte 2 del @lem:schm-qcqs si usa che $X$ è quasiseparato?
4. L'unione dei due aperti affini $D(x)$ e $D(y - 1)$ in $\operatorname{Spec} k[x, y]$ è affine?
:::
