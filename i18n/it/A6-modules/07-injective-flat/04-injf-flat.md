---
title: Moduli piatti
source: content/A6-modules/07-injective-flat/04-injf-flat.md
source_hash: "9350e71b"
translator: agent
reviewed_by: ""
---

## Il prodotto tensoriale conserva le applicazioni iniettive

Nel Capitolo 5 abbiamo preso il prodotto tensoriale dell'applicazione iniettiva $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ con $\mathbb{Z}/2$ (@fig:tnsm-not-left-exact). Il risultato è la moltiplicazione per $2$ su $\mathbb{Z}/2$, cioè l'applicazione nulla, che non è iniettiva. Con il prodotto tensoriale per $\mathbb{Q}$, la stessa applicazione diventa la moltiplicazione per $2$ su $\mathbb{Q}$, che è iniettiva. Con il prodotto tensoriale per $\mathbb{Z}^n$, diventa la moltiplicazione per $2$ su $\mathbb{Z}^n$, che è anch'essa iniettiva. La @fig:injf-flat mostra i primi due casi.

::: definition def:injf-flat (Modulo piatto)
Sia $R$ un anello. Un $R$-modulo sinistro $N$ è un **modulo piatto** se per ogni applicazione iniettiva $f: A \to B$ di $R$-moduli destri, l'applicazione $f \otimes 1: A \otimes_R N \to B \otimes_R N$ è iniettiva.
:::

::: lean def:injf-flat
:::

Per il @thm:tnsm-right-exact, $N$ è piatto esattamente quando $- \otimes_R N$ trasforma ogni successione esatta breve in una successione esatta breve.

::: figure fig:injf-flat {fig=a6-injf-flat width=0.9}
L'applicazione iniettiva $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ dopo il prodotto tensoriale. In alto: con $\mathbb{Q}$ diventa $\mathbb{Q} \xrightarrow{2} \mathbb{Q}$, e punti distinti restano distinti. In basso: con $\mathbb{Z}/2$ diventa l'applicazione nulla $\mathbb{Z}/2 \to \mathbb{Z}/2$, che manda $1 \otimes 1$ in $2 \otimes 1 = 1 \otimes 2 = 0$.
:::

::: proposition prop:injf-projective-flat (I moduli proiettivi sono piatti)
Sia $R$ un anello.

1. L'$R$-modulo sinistro $R$ è piatto.
2. Una somma diretta $\bigoplus_j N_j$ di $R$-moduli sinistri è piatta esattamente quando ogni $N_j$ è piatto.
3. Ogni modulo libero e ogni modulo proiettivo è piatto.
:::

::: proof
1. Per la @prop:tnsm-unit, $A \otimes_R R \cong A$ tramite $a \otimes r \mapsto ar$. Poiché $f(a) r = f(ar)$, questo isomorfismo trasforma $f \otimes 1$ in $f$.

2. Per la @prop:tnsm-direct-sums, $A \otimes \bigoplus_j N_j \cong \bigoplus_j (A \otimes N_j)$, e questo trasforma $f \otimes 1$ nell'applicazione $(f \otimes 1_{N_j})_j$, che agisce in ogni coordinata. Tale applicazione è iniettiva esattamente quando l'applicazione in ogni coordinata è iniettiva.

3. Un modulo libero è una somma diretta di copie di $R$, e un modulo proiettivo è un addendo diretto di un modulo libero (@thm:proj-equivalent). Applichiamo i punti 1 e 2.
:::

::: lean prop:injf-projective-flat
:::

## Moduli piatti su un dominio a ideali principali

Sia $R$ un dominio d'integrità, $N$ un $R$-modulo, e $rn = 0$ con $r \neq 0$ e $n \neq 0$. La moltiplicazione per $r$ è iniettiva su $R$. Con il prodotto tensoriale per $N$, diventa la moltiplicazione per $r$ su $N$, che annulla $n$. Quindi un modulo piatto su un dominio d'integrità non ha torsione. Questo spiega $\mathbb{Z}/2$. Per mostrare che $\mathbb{Q}$ è piatto, ci riduciamo ai sottomoduli finitamente generati.

::: lemma lem:injf-finite (Piattezza da pezzi finitamente generati) {lean="none: the proof needs that each element of a tensor product comes from a finitely generated submodule, a flatness lemma that Mathlib does not have in this form"}
Sia $N$ un $R$-modulo sinistro tale che ogni sottomodulo finitamente generato di $N$ sia contenuto in un sottomodulo piatto di $N$. Allora $N$ è piatto.
:::

::: proof
Sia $f: A \to B$ iniettiva, e sia $u = \sum_i a_i \otimes n_i$ in $A \otimes N$ con $(f \otimes 1)(u) = 0$. Scriviamo $B \otimes N = F/K$ come nella @def:tnsm-tensor-product. Allora $\sum_i [f(a_i), n_i] \in K$, quindi è una combinazione lineare a coefficienti interi dei generatori dell'@eq:tnsm-relations. Questi generatori coinvolgono solo un numero finito di elementi di $N$. Sia $N'$ un sottomodulo piatto di $N$ che li contiene insieme agli $n_i$. Gli stessi generatori stanno nel sottogruppo $K'$ per $B \otimes N'$. Quindi $\sum_i f(a_i) \otimes n_i = 0$ in $B \otimes N'$. Poiché $N'$ è piatto, $u' = \sum_i a_i \otimes n_i$ è $0$ in $A \otimes N'$. L'applicazione $A \otimes N' \to A \otimes N$ data dall'inclusione manda $u'$ in $u$, quindi $u = 0$.
:::

::: theorem thm:injf-flat-torsion-free (Piatto significa privo di torsione)
Sia $R$ un dominio d'integrità e $N$ un $R$-modulo.

1. Se $N$ è piatto, allora $N$ non ha elementi di torsione tranne $0$.
2. Se $R$ è un dominio a ideali principali e $N$ non ha elementi di torsione tranne $0$, allora $N$ è piatto.
:::

::: proof
Il punto 1 è il ragionamento fatto sopra. Per il punto 2, sia $N_0$ un sottomodulo finitamente generato di $N$. È finitamente generato e privo di torsione, quindi è libero per il @cor:snf-torsion-free e piatto per la @prop:injf-projective-flat. Per il @lem:injf-finite, con $N' = N_0$, $N$ è piatto.
:::

::: lean thm:injf-flat-torsion-free
:::

::: proposition prop:injf-q-not-projective (I razionali sono piatti, non proiettivi)
Su $\mathbb{Z}$, il gruppo $\mathbb{Q}$ è piatto e iniettivo, ma non è proiettivo.
:::

::: proof
$\mathbb{Q}$ non ha torsione, quindi è piatto per il @thm:injf-flat-torsion-free, ed è divisibile, quindi è iniettivo (@ex:injf-divisible-groups). Supponiamo che $\mathbb{Q}$ sia proiettivo. Per il @thm:proj-equivalent è un addendo diretto di un gruppo libero $F$ con una base $(e_k)$. Almeno una funzione coordinata $F \to \mathbb{Z}$ è non nulla su $\mathbb{Q}$, e questo dà un omomorfismo non nullo $\mathbb{Q} \to \mathbb{Z}$. Ma $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$ (@ex:injf-first).
:::

::: lean prop:injf-q-not-projective
:::

L'@exr:proj-q-not-projective ha dato una seconda dimostrazione. Per il @thm:injf-flat-torsion-free, il gruppo $\mathbb{Z}^{\mathbb{N}}$ delle successioni di interi è anch'esso piatto. Non è libero (@thm:pidm-baer-specker), e quindi nemmeno proiettivo (@sec:injf-table).

## Il criterio del modulo dei caratteri

I moduli piatti e iniettivi sono legati dai caratteri. Per un anello commutativo $R$ e un $R$-modulo $N$, il modulo dei caratteri $N^+$ è un $R$-modulo con $(r\varphi)(n) = \varphi(rn)$.

::: proposition prop:injf-lambek (Il criterio del modulo dei caratteri)
Sia $R$ un anello commutativo e $N$ un $R$-modulo. Allora $N$ è piatto esattamente quando $N^+$ è un $R$-modulo iniettivo.
:::

::: proof
Sia $f: A \to B$ iniettiva. Poiché $R$ è commutativo, $a \otimes n \mapsto n \otimes a$ è un isomorfismo $A \otimes N \cong N \otimes A$, per il @thm:tnsm-universal applicato in entrambe le direzioni, e trasforma $f \otimes 1$ in $1 \otimes f$. Applichiamo il @thm:hadj-adjunction con $S = \mathbb{Z}$, il bimodulo $N$ e $P = \mathbb{Q}/\mathbb{Z}$:
$$ (N \otimes_R A)^+ = \operatorname{Hom}_{\mathbb{Z}}(N \otimes_R A, \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}_R(A, N^+) . $$
Per il punto 3 di tale teorema, gli isomorfismi trasformano $(1 \otimes f)^+$ in $f^*: \operatorname{Hom}_R(B, N^+) \to \operatorname{Hom}_R(A, N^+)$. Per il punto 2 della @prop:injf-character, $1 \otimes f$ è iniettiva esattamente quando $(1 \otimes f)^+$ è suriettiva, cioè quando $f^*$ è suriettiva. Quindi $1 \otimes f$ è iniettiva per ogni $f$ iniettiva esattamente quando ogni $f^*$ è suriettiva, cioè quando $N^+$ è iniettivo.
:::

::: lean prop:injf-lambek
:::

Per $N = \mathbb{Z}$, $N^+ = \mathbb{Q}/\mathbb{Z}$ è iniettivo, e $\mathbb{Z}$ è piatto. Per $N = \mathbb{Z}/n$, $N^+ \cong \mathbb{Z}/n$ non è iniettivo, e $\mathbb{Z}/n$ non è piatto. Per $N = \mathbb{Q}$, il criterio dice che $\mathbb{Q}^+ = \operatorname{Hom}(\mathbb{Q}, \mathbb{Q}/\mathbb{Z})$ è divisibile. Questo è facile da verificare direttamente: per $\varphi \in \mathbb{Q}^+$ e $n \geq 1$, l'applicazione $\psi(x) = \varphi(x/n)$ soddisfa $n\psi = \varphi$. Per un anello non commutativo, la stessa dimostrazione mostra che un modulo sinistro $N$ è piatto esattamente quando il modulo destro $N^+$ è iniettivo [@lambek1964].

::: check chk:injf-flat
1. Trova un'applicazione iniettiva $f$ di gruppi abeliani tale che $f \otimes 1$ non sia iniettiva dopo $- \otimes (\mathbb{Z} \oplus \mathbb{Z}/3)$.
2. Quali tra $\mathbb{Z}[1/2]$, $\mathbb{Q}/\mathbb{Z}$ e $\mathbb{Z}^3 \oplus \mathbb{Q}$ sono piatti su $\mathbb{Z}$?
3. Su $R = \mathbb{Z}/4$, fai il prodotto tensoriale dell'applicazione iniettiva $\mathbb{Z}/2 \to \mathbb{Z}/4$, $1 \mapsto 2$, con $\mathbb{Z}/2$. $\mathbb{Z}/2$ è un $\mathbb{Z}/4$-modulo piatto?
:::
