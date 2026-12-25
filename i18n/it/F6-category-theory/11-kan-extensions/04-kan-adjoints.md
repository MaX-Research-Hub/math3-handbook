---
title: Aggiunti come estensioni di Kan
source: content/F6-category-theory/11-kan-extensions/04-kan-adjoints.md
source_hash: "a8225472"
translator: agent
reviewed_by: ""
---

Questa sezione mostra che gli aggiunti sono estensioni di Kan e che gli aggiunti sinistri conservano le estensioni di Kan sinistre.

## Aggiunti

::: theorem thm:kan-adjoints (Gli aggiunti sono estensioni di Kan)
Sia $F \colon \mathcal{C} \to \mathcal{D}$ aggiunto sinistro di $G \colon \mathcal{D} \to \mathcal{C}$, con unità $\eta \colon 1_{\mathcal{C}} \Rightarrow G F$ e counità $\varepsilon \colon F G \Rightarrow 1_{\mathcal{D}}$. Per ogni funtore $A \colon \mathcal{C} \to \mathcal{E}$, la coppia $(A G, A \eta)$ è un'estensione di Kan sinistra di $A$ lungo $F$. In particolare,
$$ G \cong \operatorname{Lan}_F 1_{\mathcal{C}} , \qquad F \cong \operatorname{Ran}_G 1_{\mathcal{D}} , $$ {#eq:kan-adjoints}
con unità $\eta$ e counità $\varepsilon$.
:::

::: proof
Sia $S \colon \mathcal{D} \to \mathcal{E}$ un funtore e sia $\alpha \colon A \Rightarrow S F$. La trasformazione $\beta$ tale che $\beta F \circ A \eta = \alpha$ è $\beta_Y = S(\varepsilon_Y) \circ \alpha_{G(Y)}$. Le due identità triangolari del @thm:adj-unit-counit mostrano che soddisfa l'@eq:kan-left e che è l'unica, e l'@exr:kan-prove-adjoints lo scrive per esteso. Per $A = 1_{\mathcal{C}}$ questa è la prima metà dell'@eq:kan-adjoints. La seconda metà è l'enunciato duale per l'aggiunzione $G^{\mathrm{op}} \dashv F^{\mathrm{op}}$.
:::

::: lean thm:kan-adjoints
:::

Un'estensione di Kan che ogni funtore $A$ conserva, come nel teorema, si dice assoluta. Un viceversa vale per la seconda metà dell'@eq:kan-adjoints. Un funtore $G \colon \mathcal{D} \to \mathcal{C}$ ha un aggiunto sinistro esattamente quando esiste $\operatorname{Ran}_G 1_{\mathcal{D}}$ e $G$ lo conserva, e allora l'aggiunto sinistro è $\operatorname{Ran}_G 1_{\mathcal{D}}$ [@maclane1998, Sezione X.7].

In un insieme parzialmente ordinato visto come categoria, un colimite è un estremo superiore. Quindi l'@eq:kan-pointwise e l'@eq:kan-adjoints danno la formula $G(y) = \max \{ x : F(x) \le y \}$ per l'aggiunto destro di una connessione di Galois (@def:adj-galois). La @fig:kan-adjoints la calcola per un $F$.

::: figure fig:kan-adjoints {fig=f6-kan-adjoints width=0.95}
Un aggiunto destro come estensione di Kan sinistra, per la connessione di Galois $F(x) = \lceil x/3 \rceil$. A sinistra: le catene $P = \{0, 1, 2, 3, 4, 5, 6\}$ e $Q = \{0, 1, 2\}$, con $F \colon P \to Q$ in nero e il suo aggiunto destro $G(y) = 3 y$ nel colore d'accento. A destra: la categoria comma $(F \downarrow 1) = \{x : F(x) \le 1\} = \{0, 1, 2, 3\}$. Il suo elemento massimo è $3$, quindi il suo colimite in $P$ è $3 = G(1)$. Tra le $84$ applicazioni monotone $L \colon Q \to P$, $G$ è la più piccola con $x \le L(F(x))$ per ogni $x$, il che è la proprietà universale di $\operatorname{Lan}_F(1_P)$. Tra le $36$ applicazioni monotone $R \colon P \to Q$, $F$ è la più grande con $R(G(y)) \le y$ per ogni $y$, quindi $F = \operatorname{Ran}_G(1_Q)$.
:::

Altre due aggiunzioni danno altri due esempi.

1. *Monoidi liberi.* Sia $F \colon \mathsf{Set} \to \mathsf{Mon}$ il funtore che manda un insieme nel monoide libero delle sue parole, e sia $U$ il funtore dimenticante. Allora $U \cong \operatorname{Lan}_F 1_{\mathsf{Set}}$, e l'unità $X \to U F(X)$ manda una lettera nella parola di lunghezza $1$.
2. *Esponenziali.* Per la @prop:adj-exponential, $- \times Y \dashv (-)^Y$ su $\mathsf{Set}$. Quindi $(-)^Y \cong \operatorname{Lan}_{- \times Y} 1_{\mathsf{Set}}$ e $- \times Y \cong \operatorname{Ran}_{(-)^Y} 1_{\mathsf{Set}}$.

## Gli aggiunti sinistri conservano le estensioni di Kan sinistre

::: proposition prop:kan-preserve (Gli aggiunti sinistri conservano le estensioni di Kan sinistre)
Sia $(L, \eta)$ un'estensione di Kan sinistra di $F \colon \mathcal{C} \to \mathcal{E}$ lungo $K \colon \mathcal{C} \to \mathcal{D}$ e sia $A \colon \mathcal{E} \to \mathcal{E}'$ un funtore aggiunto sinistro. Allora $(A L, A \eta)$ è un'estensione di Kan sinistra di $A F$ lungo $K$. Dualmente, gli aggiunti destri conservano le estensioni di Kan destre.
:::

::: proof
Sia $B$ l'aggiunto destro di $A$, con unità $\nu$ e counità $\mu$. Per un funtore $S \colon \mathcal{D} \to \mathcal{E}'$, componi tre biiezioni: $\beta \mapsto B \beta \circ \nu L$ da $A L \Rightarrow S$ a $L \Rightarrow B S$, poi l'@eq:kan-left per $(L, \eta)$ fino a $F \Rightarrow B S K$, poi $\gamma \mapsto \mu S K \circ A \gamma$ fino ad $A F \Rightarrow S K$. Il composto manda $\beta$ in
$$ \mu S K \circ A B \beta K \circ A \nu L K \circ A \eta = \beta K \circ \mu A L K \circ A \nu L K \circ A \eta = \beta K \circ A \eta , $$
per la naturalità di $\mu$ e per l'identità triangolare $\mu A \circ A \nu = 1$. Quindi $\beta \mapsto \beta K \circ A \eta$ è una biiezione, che è l'@eq:kan-left per $(A L, A \eta)$.
:::

::: lean prop:kan-preserve
:::

Seguono tre casi.

1. *Colimiti.* Con la @prop:kan-limits, la proposizione dice che un funtore aggiunto sinistro conserva i colimiti, come nel @thm:adj-preserves-limits.
2. *Prodotti in $\mathsf{Set}$.* Il funtore $- \times Y$ è aggiunto sinistro. Quindi $(\operatorname{Lan}_K F) \times Y$ è un'estensione di Kan sinistra di $F \times Y$ lungo $K$, per ogni $F \colon \mathcal{C} \to \mathsf{Set}$.
3. *Gruppi abeliani liberi.* Il funtore $\mathbb{Z}[-] \colon \mathsf{Set} \to \mathsf{Ab}$ è aggiunto sinistro del funtore dimenticante. Quindi, per un $H$-insieme $X$, il modulo di permutazione $\mathbb{Z}[G \times_H X]$ è l'estensione di Kan sinistra di $\mathbb{Z}[X]$ lungo $\mathsf{B}H \to \mathsf{B}G$, che è la rappresentazione indotta.

## Tutti i concetti sono estensioni di Kan

Mac Lane ha intitolato una sezione del suo libro «Tutti i concetti sono estensioni di Kan» [@maclane1998, Sezione X.7]. Questo libro ne ha già incontrati cinque.

1. Colimiti e limiti sono le estensioni di Kan lungo $\mathcal{C} \to \mathsf{1}$ (@prop:kan-limits).
2. Gli aggiunti sono estensioni di Kan dei funtori identità (@thm:kan-adjoints).
3. Funtori rappresentabili e lemma di Yoneda. Un oggetto $c$ di una categoria $\mathcal{C}$ localmente piccola è un funtore $c \colon \mathsf{1} \to \mathcal{C}$, e $(c \downarrow d)$ è la categoria discreta su $\mathcal{C}(c, d)$. Quindi l'@eq:kan-pointwise dà $\operatorname{Lan}_c \{\ast\} = \operatorname{Hom}(c, -)$, e l'@eq:kan-left dice che le trasformazioni $\operatorname{Hom}(c, -) \Rightarrow S$ corrispondono agli elementi di $S(c)$, il che è il lemma di Yoneda covariante (@cor:yon-covariant).
4. I $G$-insiemi indotti e coindotti sono le estensioni di Kan lungo $\mathsf{B}H \to \mathsf{B}G$ (@sec:kan-induced).
5. Il teorema di densità della @sec:kan-density dice che il funtore identità dei prefasci è un'estensione di Kan dell'immersione di Yoneda lungo sé stesso.

::: check chk:kan-adjoints
1. Per la connessione di Galois della @fig:kan-adjoints, calcola $(\operatorname{Ran}_G 1_Q)(4)$ con la formula puntuale e confrontalo con $F(4)$.
2. Il funtore diagonale $\Delta \colon \mathsf{Set} \to \mathsf{Set} \times \mathsf{Set}$ è aggiunto sinistro del funtore prodotto. Scrivi il funtore prodotto come estensione di Kan sinistra di $1_{\mathsf{Set}}$ lungo $\Delta$ e dai la sua unità.
3. Sia $\mathcal{C}$ l'insieme parzialmente ordinato $0 < 1$ e sia $c = 1$. Calcola $\operatorname{Lan}_c \{\ast\}$ in entrambi gli oggetti.
:::
