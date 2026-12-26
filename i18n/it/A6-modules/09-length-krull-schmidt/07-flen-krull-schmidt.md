---
title: Il teorema di Krull-Schmidt
source: content/A6-modules/09-length-krull-schmidt/07-flen-krull-schmidt.md
source_hash: "c187be14"
translator: agent
reviewed_by: ""
---

## Il teorema

Un modulo di lunghezza finita si spezza in moduli indecomponibili: se $M$ non è indecomponibile, allora $M = N \oplus K$ con $N, K \neq 0$, ed entrambi hanno lunghezza minore per il @cor:flen-length-rules. La domanda è se le parti siano uniche. Come sottomoduli non lo sono: $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ è la somma di due delle sue tre rette in tre modi diversi. Ma le parti sono uniche a meno di isomorfismo. Questo è il **teorema di Krull-Schmidt**.

::: theorem thm:flen-krull-schmidt (Krull-Schmidt) {lean="none: the Krull-Schmidt theorem is not in Mathlib"}
Sia $M$ di lunghezza finita.

1. $M$ è una somma diretta $M_1 \oplus \dots \oplus M_m$ di moduli indecomponibili, con $m \geq 0$.
2. Se inoltre $M = N_1 \oplus \dots \oplus N_n$ con $N_j$ indecomponibili, allora $m = n$ e, dopo un riordinamento degli $N_j$, $M_i \cong N_i$ per ogni $i$.
:::

La dimostrazione scambia un addendo alla volta (@fig:flen-exchange).

::: lemma lem:flen-exchange (Lemma di scambio) {lean="none: the exchange lemma needs a long induction on the summands with local endomorphism rings, which is not in Lean yet"}
Sia $M = M_1 \oplus M' = N_1 \oplus \dots \oplus N_n$, dove $\operatorname{End}_R(M_1)$ è locale e ogni $N_j$ è indecomponibile. Allora esiste un $j$ tale che $M_1 \cong N_j$ e $M = N_j \oplus M'$.
:::

::: proof
Sia $\pi : M \to M_1$ la proiezione lungo $M'$, e $q_j : M \to N_j$ la proiezione lungo gli altri $N_i$. Per $x \in M_1$, $x = \pi(x) = \sum_j \pi q_j(x)$. Quindi l'identità di $M_1$ è la somma delle applicazioni $\pi q_j|_{M_1}$, che sono endomorfismi di $M_1$. In un anello locale una somma di elementi non invertibili è non invertibile, quindi qualche $\alpha = \pi q_j |_{M_1}$ è un automorfismo di $M_1$.

Sia $\varphi = q_j|_{M_1} : M_1 \to N_j$ e $\psi = \pi|_{N_j} : N_j \to M_1$, quindi $\psi\varphi = \alpha$. Allora $e = \varphi\alpha^{-1}\psi$ è un idempotente di $\operatorname{End}_R(N_j)$, poiché $e^2 = \varphi\alpha^{-1}(\psi\varphi)\alpha^{-1}\psi = e$. Inoltre $e\varphi = \varphi \neq 0$, poiché $\alpha$ è iniettiva e $M_1 \neq 0$. Essendo $N_j$ indecomponibile, $e = 1$. Quindi $\psi$ è iniettiva, ed è suriettiva poiché $\psi(\varphi\alpha^{-1}) = 1$. Dunque $\psi : N_j \to M_1$ è un isomorfismo.

Se $y \in N_j \cap M'$, allora $\psi(y) = \pi(y) = 0$, quindi $y = 0$. Se $x \in M_1$, allora $x = \psi(y) = \pi(y)$ per un certo $y \in N_j$, e $x = y - (y - \pi(y))$ con $y - \pi(y) \in M'$. Quindi $N_j + M'$ contiene $M_1 + M' = M$, e $M = N_j \oplus M'$.
:::

::: figure fig:flen-exchange {fig=a6-flen-exchange width=0.9}
Il passo di scambio. In alto: $M = M_1 \oplus M'$. In basso: $M = N_1 \oplus N_2 \oplus N_3$. Le applicazioni $\varphi = q_j|_{M_1}$ e $\psi = \pi|_{N_j}$ sono isomorfismi inversi a meno dell'automorfismo $\alpha = \psi\varphi$, qui per $j = 2$. Allora $N_2$ prende il posto di $M_1$: $M = N_2 \oplus M'$.
:::

::: proof (Dimostrazione del @thm:flen-krull-schmidt)
Il punto 1 è il ragionamento all'inizio della sezione, per induzione su $\ell(M)$. Per il punto 2 usiamo l'induzione su $m$. Se $m = 0$, allora $M = 0$, quindi $n = 0$. Sia $m \geq 1$ e poniamo $M' = M_2 \oplus \dots \oplus M_m$. Il modulo $M_1$ ha lunghezza finita, quindi $\operatorname{End}_R(M_1)$ è locale per il @thm:flen-local-endomorphisms. Per il @lem:flen-exchange esiste un $j$ tale che $M_1 \cong N_j$ e $M = N_j \oplus M'$. Rinumeriamo gli $N_i$ in modo che $j = 1$. Allora
$$ M' \cong M/N_1 \cong N_2 \oplus \dots \oplus N_n . $$
Sia $\theta$ un isomorfismo di questo tipo. Allora $M' = M_2 \oplus \dots \oplus M_m = \theta(N_2) \oplus \dots \oplus \theta(N_n)$, due scomposizioni in moduli indecomponibili. Per induzione, $m - 1 = n - 1$, e dopo un riordinamento $M_i \cong \theta(N_i) \cong N_i$ per $i \geq 2$.
:::

La dimostrazione del punto 2 usa solo che ogni $\operatorname{End}_R(M_i)$ è locale. Azumaya dimostrò il teorema in questa forma, anche per somme dirette infinite [@azumaya1950].

::: example ex:flen-t2-columns (Le colonne di $T_2(k)$)
Sia $R = T_2(k)$, l'anello delle matrici triangolari superiori $2 \times 2$ su un campo $k$. La moltiplicazione a sinistra agisce su ciascuna colonna singolarmente. Quindi $R = C_1 \oplus C_2$ come modulo sinistro, con $C_1 = kE_{11}$ e $C_2 = kE_{12} + kE_{22}$.

$C_1$ ha dimensione $1$, quindi è semplice. In $C_2$, il prodotto di $\begin{bmatrix} p & q \\ 0 & r \end{bmatrix}$ con $bE_{12} + dE_{22}$ è $(pb + qd)E_{12} + rdE_{22}$. Una retta $k(bE_{12} + dE_{22})$ è un sottomodulo solo quando $d = 0$, poiché $E_{12}$ manda $E_{22}$ in $E_{12}$. Quindi $kE_{12}$ è l'unico sottomodulo semplice di $C_2$. Se $C_2 = N \oplus K$ con $N, K \neq 0$, allora $N$ e $K$ hanno lunghezza finita, quindi ciascuno contiene un sottomodulo semplice, e questi due sono diversi. Dunque $C_2$ è indecomponibile, ma non semplice.

La serie $R \supset C_2 \supset kE_{12} \supset 0$ dà $\ell(R) = 3$. Su $kE_{12}$ e su $C_1$ la matrice agisce come moltiplicazione per $p$, e su $C_2/kE_{12}$ agisce come moltiplicazione per $r$. Questi due moduli semplici non sono isomorfi, poiché $E_{11}$ agisce su uno come $1$ e sull'altro come $0$. Per il @thm:flen-krull-schmidt, ogni scomposizione di $R$ in due ideali sinistri indecomponibili ha un addendo isomorfo a $C_1$ e uno isomorfo a $C_2$. Per esempio $R = k(E_{11} + E_{12}) \oplus C_2$ è un'altra scomposizione di questo tipo.
:::

## Moduli su un dominio a ideali principali

::: proposition prop:flen-kx-indecomposable (Moduli indecomponibili su un dominio a ideali principali) {lean="none: the proof needs the primary decomposition with uniqueness for modules of finite length over a principal ideal domain, which is not in Lean yet"}
Sia $R$ un dominio a ideali principali che non è un campo. Un modulo $M$ di lunghezza finita è indecomponibile esattamente quando $M \cong R/(p^e)$ per un primo $p$ e un $e \geq 1$.
:::

::: proof
I sottomoduli di $R/(p^e)$ sono i $(p^i)/(p^e)$ per $0 \leq i \leq e$, per la corrispondenza, poiché gli ideali che contengono $p^e$ sono i $(p^i)$. Formano una catena, quindi due sottomoduli non nulli hanno per intersezione un sottomodulo non nullo, e $R/(p^e)$ è indecomponibile.

Viceversa, $M$ è noetheriano, quindi è finitamente generato per il @thm:noeth-equivalent. Per un primo $p$ la catena $R \supset (p) \supset (p^2) \supset \cdots$ non si arresta, quindi $R$ ha lunghezza infinita, e $M$ non ha addendi isomorfi a $R$. Per il @thm:snf-elementary, $M \cong R/(q_1) \oplus \dots \oplus R/(q_l)$ con ogni $q_i$ potenza di un primo. Se $M$ è indecomponibile, allora $l = 1$.
:::

Per $R = \mathbb{Z}$, il @thm:flen-krull-schmidt afferma che i divisori elementari di un gruppo abeliano finito sono unici. Per $R = k[x]$, dà l'unicità della forma di Jordan. Sia $A$ una matrice $n \times n$ su $k$, e supponiamo che $\chi_A$ si spezzi. Il modulo $V_A$ è $k^n$ con $x$ che agisce come $A$, e ha lunghezza finita, poiché i suoi sottomoduli sono sottospazi. I suoi addendi indecomponibili sono i $k[x]/((x - \lambda)^e)$, e su ciascuno di essi $x$ agisce tramite un blocco di Jordan $J_e(\lambda)$ (@thm:canf-jordan). Quindi i blocchi di $A$ sono unici a meno dell'ordine.

::: example ex:flen-jordan-blocks (Due blocchi)
Sia $A = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$. Allora $V_A \cong k[x]/(x^2) \oplus k[x]/(x - 1)$: il primo addendo è generato da $e_2$ con $Ae_2 = e_1$, e il secondo da $e_3$ (@fig:flen-jordan-blocks). Gli anelli di endomorfismi degli addendi sono $k[x]/(x^2)$ e $k$, entrambi locali.
:::

::: figure fig:flen-jordan-blocks {fig=a6-flen-jordan-blocks width=0.85}
La matrice $A$ dell'@ex:flen-jordan-blocks come due blocchi di Jordan. Il blocco $J_2(0)$ agisce sullo spazio generato da $e_1$ ed $e_2$, l'addendo $k[x]/(x^2)$, con $e_2 \mapsto e_1 \mapsto 0$. Il blocco $J_1(1)$ agisce sulla retta di $e_3$, l'addendo $k[x]/(x - 1)$, con $e_3 \mapsto e_3$.
:::

## Quando la lunghezza non è finita

Senza lunghezza finita gli addendi possono non essere unici. Sia $R = \mathbb{Z}[\sqrt{-5}]$, sia $I = (2, 1 + \sqrt{-5})$ l'ideale della @sec:proj-ideal, e sia $J = (3, 1 + \sqrt{-5})$.

::: proposition prop:flen-ks-fails (La scomposizione unica non vale su $\mathbb{Z}[\sqrt{-5}]$) {lean="none: the proof needs arithmetic in the ring ℤ[√-5] and a proof that an ideal is not principal, a long computation that is not in Lean yet"}
1. Ogni ideale non nullo di un dominio d'integrità è un modulo indecomponibile.
2. $IJ = (1 + \sqrt{-5})$, quindi $I \oplus J \cong R \oplus IJ \cong R \oplus R$.
3. $I$ non è isomorfo a $R$. Quindi il modulo $R^2$ ha due scomposizioni in moduli indecomponibili, $R \oplus R$ e $I \oplus J$, che non corrispondono.
:::

::: proof
Per il punto 1, siano $A$ e $B$ ideali non nulli, con $a \in A$ e $b \in B$ non nulli. Allora $ab \neq 0$, e $ab \in A \cap B$. Quindi $A \cap B \neq 0$, e un ideale non è mai la somma diretta di due ideali non nulli. Per il punto 2, $IJ$ è generato da $6$, $2(1 + \sqrt{-5})$, $3(1 + \sqrt{-5})$ e $(1 + \sqrt{-5})^2 = -4 + 2\sqrt{-5}$. Ciascuno è un multiplo di $1 + \sqrt{-5}$, poiché $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$. Viceversa $1 + \sqrt{-5} = 3(1 + \sqrt{-5}) - 2(1 + \sqrt{-5}) \in IJ$. Inoltre $3 - 2 = 1$ con $3 \in J$ e $2 \in I$, quindi $I + J = R$. L'applicazione $(a, b) \mapsto a + b$ manda $I \oplus J$ su $R$, con nucleo $\{(x, -x) : x \in I \cap J\} \cong I \cap J$. Poiché $I + J = R$, $I \cap J = (I \cap J)(I + J) \subseteq IJ$, e $IJ \subseteq I \cap J$, quindi $I \cap J = IJ$. L'applicazione $r \mapsto (-2r, 3r)$ spezza la successione, quindi $I \oplus J \cong R \oplus IJ$. Infine, $IJ \cong R$ tramite $r \mapsto r(1 + \sqrt{-5})$. Il punto 3 è il punto 2 del @thm:proj-ideal-not-free.
:::

La @fig:flen-ks-fails mostra le due scomposizioni. Il modulo $R$ è indecomponibile e noetheriano, ma non artiniano: $R \supset 2R \supset 4R \supset \cdots$. Il suo anello degli endomorfismi è $R$, che non è locale, poiché $3$ e $-2$ non sono invertibili e hanno somma $1$. Quindi il @lem:flen-exchange non si applica.

::: figure fig:flen-ks-fails {fig=a6-flen-ks-fails width=0.9}
Due scomposizioni del modulo $R^2$ per $R = \mathbb{Z}[\sqrt{-5}]$. A sinistra: $R \oplus R$. A destra: $I \oplus J$, con $I = (2, 1 + \sqrt{-5})$ e $J = (3, 1 + \sqrt{-5})$, che non sono principali. In mezzo: $I \oplus J \cong R \oplus IJ$ con $IJ = (1 + \sqrt{-5}) \cong R$. Tutti e quattro gli addendi sono indecomponibili, e $I$ non è isomorfo a $R$.
:::

::: check chk:flen-krull-schmidt
1. Scrivi $\mathbb{Z}/12 \oplus \mathbb{Z}/18$ come somma di moduli indecomponibili.
2. Sia $A = \operatorname{diag}(2, 2, 3)$ su $\mathbb{Q}$. Scrivi $V_A$ come somma di moduli indecomponibili su $\mathbb{Q}[x]$. Gli addendi sono unici come sottospazi?
3. Il $\mathbb{Z}$-modulo $\mathbb{Z}$ è la somma diretta di due dei suoi sottogruppi non nulli?
:::
