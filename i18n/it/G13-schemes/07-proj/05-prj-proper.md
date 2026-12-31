---
title: Lo spazio proiettivo è proprio
source: content/G13-schemes/07-proj/05-prj-proper.md
source_hash: "cc25b9c0"
translator: agent
reviewed_by: ""
---

## La dimostrazione con punti mobili

::: theorem thm:prj-space-proper (Lo spazio proiettivo è proprio) {lean="none: Mathlib has no projective space over a scheme"}
Sia $S$ uno schema e $n \ge 0$. Il morfismo $\mathbb{P}^n_S \to S$ è proprio.
:::

::: proof
Questo è il ragionamento dell'@ex:vlc-projective-space. Come lì, possiamo supporre $S = \operatorname{Spec}\mathbb{Z}$, e il morfismo è di tipo finito. È separato per la @prop:prj-separated. Per il @thm:vlc-proper dobbiamo estendere un punto $(a_0 : \dots : a_n)$ di $\mathbb{P}^n_{\mathbb{Z}}$ a valori nel campo delle frazioni di un anello di valutazione $R$ a esattamente un punto a valori in $R$. Ce n'è al più uno, perché il morfismo è separato.

Sia $a_i$ una coordinata di valore minimo. Allora $a_i \ne 0$, e tutti i $b_j = a_j/a_i$ appartengono a $R$. Poiché $b_i = 1$, il vettore $b$ è unimodulare. Il morfismo $[b]$ del @lem:schm-vector-map estende il punto dato.
:::

Questa è la regola della @sec:prj-opening, ora per tutti gli anelli di valutazione (@fig:prj-proper). Per $\mathbb{A}^n$ il punto $(a_1, \dots, a_n)$ è fisso, non si può dividere, e una coordinata con $v(a_i) < 0$ non ha limite.

::: figure fig:prj-proper {fig=g13-prj-proper width=0.95}
Il sollevamento del punto $(2/3 : 5/7 : 6)$ sopra $\mathbb{Z}_{(3)}$. Le barre mostrano i valori $3$-adici $-1$, $0$ e $1$ delle coordinate. Dividendo per la coordinata di valore minimo tutte le barre si spostano di $1$ verso l'alto. Allora nessun valore è negativo e una coordinata è un'unità.
:::

## La dimostrazione per eliminazione

La seconda dimostrazione non usa anelli di valutazione. Mostra direttamente che le immagini dei chiusi sono chiuse, e le calcola. L'idea è che un sistema di equazioni omogenee non ha uno zero comune in $\mathbb{P}^n$ sopra un campo esattamente quando le equazioni generano tutte le forme di un certo grado. Questo è un enunciato sul rango di una matrice.

Sia $A$ un anello, $S_\bullet = A[x_0, \dots, x_n]$ e $I$ un ideale omogeneo. Per $m \ge 0$ sia $N_m$ il numero dei monomi di grado $m$, così $S_m$ è un $A$-modulo libero di rango $N_m$. Scegli generatori omogenei $F_\lambda$ di $I$, in numero finito o infinito. I prodotti $x^\alpha F_\lambda$ di grado $m$ con monomi $x^\alpha$ generano l'$A$-modulo $I \cap S_m$. I loro coefficienti sono le colonne di una matrice $M_m$ con $N_m$ righe. Sia $J_m \subseteq A$ l'ideale generato dai minori di $M_m$ di ordine $N_m$.

::: theorem thm:prj-elimination (L'immagine di un chiuso) {lean="none: the proof is long and is left to a later pass"}
Sia $\pi : \mathbb{P}^n_A \to \operatorname{Spec} A$ la proiezione. L'immagine di $V_+(I)$ è chiusa, e
$$ \pi(V_+(I)) = V\Big( \sum_m J_m \Big) = V(I^{\mathrm{sat}} \cap A) . $$ {#eq:prj-image}
:::

::: proof
Sia $\mathfrak{p}$ un primo di $A$ e $\kappa = \kappa(\mathfrak{p})$. Per la @prop:prj-base-change la fibra di $V_+(I)$ sopra $\mathfrak{p}$ è $\operatorname{Proj} T_\bullet$ con $T_\bullet = (S_\bullet/I) \otimes_A \kappa$. È vuota esattamente quando ogni $x_i$ è nilpotente in $T_\bullet$ (@lem:prj-radical con $I = 0$). Poiché gli $x_i$ sono in numero finito e generano $T_\bullet$, questo significa $T_m = 0$ per qualche $m$.

*Minori.* Abbiamo $T_m = \kappa^{N_m}/(\text{colonne di } M_m)$. Quindi $T_m = 0$ esattamente quando $M_m$ ha rango $N_m$ su $\kappa$, cioè quando un minore di ordine $N_m$ non appartiene a $\mathfrak{p}$. Perciò $\mathfrak{p}$ appartiene all'immagine esattamente quando tutti i $J_m$ sono contenuti in $\mathfrak{p}$.

*Annullatori.* Sia $Q_m = S_m/(I \cap S_m)$, un $A$-modulo finitamente generato, e sia $\mathfrak{c}_m \subseteq A$ il suo annullatore. Per il lemma di Nakayama $T_m = Q_m \otimes_A \kappa$ è $0$ esattamente quando $(Q_m)_{\mathfrak{p}} = 0$. Poiché $Q_m$ è finitamente generato, questo vale esattamente quando qualche $c \in A \setminus \mathfrak{p}$ annulla $Q_m$, cioè quando $\mathfrak{c}_m \not\subseteq \mathfrak{p}$. Gli $x_i$ generano $Q_{m + 1}$ da $Q_m$, quindi $\mathfrak{c}_m \subseteq \mathfrak{c}_{m + 1}$. L'unione di questi ideali è formata dai $c \in A$ con $c\,S_m \subseteq I$ per qualche $m$. Questo è $I^{\mathrm{sat}} \cap A$, perché $S_m$ genera $S_+^m$. Quindi l'immagine è $V(I^{\mathrm{sat}} \cap A)$.
:::

*La seconda dimostrazione del @thm:prj-space-proper.* Il morfismo è separato e di tipo finito, come prima. Sia $S' \to S$ un morfismo e $Z$ un sottoinsieme chiuso di $\mathbb{P}^n_{S'}$. Un sottoinsieme di $S'$ è chiuso se le sue intersezioni con gli elementi $\operatorname{Spec} A$ di un ricoprimento aperto affine sono chiuse. Sopra $\operatorname{Spec} A$ l'insieme $Z$ ha la forma $V_+(I)$, e la sua immagine è chiusa per il @thm:prj-elimination. Quindi il morfismo è universalmente chiuso. $\square$

L'ideale $I^{\mathrm{sat}} \cap A$ dice più dell'insieme. L'elemento $c \in A$ è $0$ sul sottoschema chiuso $\operatorname{Proj} S_\bullet/I$ esattamente quando $c/1 \in I_{(i)}$ per ogni $i$, cioè quando $c \in I^{\mathrm{sat}}$ (@eq:prj-sat-test). Quindi è l'ideale dell'immagine schematica (@prop:fpr-image). Per le varietà la dimostrazione con le matrici è il @thm:mrat-complete.

::: example ex:prj-image (Due immagini)
1. Sia $A = k[a, b, c, d]$ e $I = (ax + by, cx + dy)$ in $A[x, y]$. Per $m = 1$ la matrice $M_1$ è $2 \times 2$, e $J_1$ è generato da $ad - bc$. Se $ad - bc$ è $0$ in un campo $\kappa(\mathfrak{p})$, allora le due forme hanno uno zero comune in $\mathbb{P}^1$. Quindi l'immagine è $V(ad - bc)$, le matrici senza inversa.
2. Sia $A = \mathbb{Z}$ e $I = (x^2 + y^2, x - 3y)$. In grado $2$ i prodotti sono $x^2 + y^2$, $x^2 - 3xy$ e $xy - 3y^2$, e
$$ \det \begin{pmatrix} 1 & 1 & 0 \\ 0 & -3 & 1 \\ 1 & 0 & -3 \end{pmatrix} = 9 + 1 = 10 . $$ {#eq:prj-determinant}
Quindi l'immagine è contenuta in $\{ (2), (5) \}$. Sopra tutti e due i primi $(3 : 1)$ è uno zero, poiché $3^2 + 1 = 10$. Nella retta affine il sottoschema chiuso $3u = 1$ sopra $\mathbb{Z}$ ha immagine $\operatorname{Spec}\mathbb{Z} \setminus \{ (3) \}$, che non è chiuso. La sua chiusura in $\mathbb{P}^1$ ha un punto sopra $3$, all'infinito.
:::

::: check chk:prj-proper
1. Solleva il punto $(4 : 6 : 10)$ sopra $\mathbb{Z}_{(2)}$ e sopra $\mathbb{Z}_{(3)}$. Esiste un vettore valido per entrambi?
2. Sia $I = (tx, y) \subseteq k[t][x, y]$. Trova $J_1$, $I^{\mathrm{sat}} \cap k[t]$ e l'immagine di $V_+(I)$.
3. Perché il modulo $S_m/(I \cap S_m)$ è finitamente generato anche se $I$ non lo è?
4. Sia $I = (ax^2 + bxy + cy^2, 2ax + by, bx + 2cy)$ sopra $\mathbb{Z}[a, b, c]$. Per quali punti di $\operatorname{Spec}\mathbb{Z}[a, b, c]$ la fibra di $V_+(I)$ non è vuota? Considera separatamente i campi residui di caratteristica $2$.
:::
