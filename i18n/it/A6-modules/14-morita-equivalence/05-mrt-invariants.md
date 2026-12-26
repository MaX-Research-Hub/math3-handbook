---
title: Invarianti di Morita degli anelli
source: content/A6-modules/14-morita-equivalence/05-mrt-invariants.md
source_hash: "8cf1c9d3"
translator: agent
reviewed_by: ""
---

Una proprietà degli anelli è un invariante di Morita quando da $R \sim S$ e $R$ ha la proprietà segue che anche $S$ ha la proprietà.

## Il centro

::: lemma lem:mrt-center-functor (Il centro dalla categoria dei moduli) {lean="none: the proof needs the natural transformations of the identity functor of a module category, a long argument that is not in Lean yet"}
Sia $\mathcal{Z}(R)$ l'insieme delle trasformazioni naturali $\alpha$ dal funtore identità di $R\text{-Mod}$ a se stesso, un anello rispetto alla somma e alla composizione. Allora $a \mapsto (m \mapsto am)$ è un isomorfismo di anelli $Z(R) \to \mathcal{Z}(R)$, con inverso $\alpha \mapsto \alpha_R(1)$.
:::

::: proof
Per $a$ centrale, l'applicazione $m \mapsto am$ è $R$-lineare e commuta con ogni applicazione $R$-lineare, quindi è naturale. Viceversa, sia $\alpha$ naturale e sia $a = \alpha_R(1)$. Per $m \in M$, l'applicazione $\rho_m \colon R \to M$, $x \mapsto xm$, è $R$-lineare, e la naturalità dà $\alpha_M(m) = \alpha_M(\rho_m(1)) = \rho_m(\alpha_R(1)) = am$. Per $b \in R$, l'applicazione $x \mapsto xb$ su $R$ è $R$-lineare, quindi $\alpha_R(b) = \alpha_R(1)b = ab$. Inoltre $\alpha_R(b) = b\alpha_R(1) = ba$, poiché $\alpha_R$ è $R$-lineare. Dunque $a$ è centrale. Le due applicazioni sono inverse e i prodotti vanno nelle composizioni.
:::

::: theorem thm:mrt-center (Il centro è un invariante di Morita) {lean="none: the proof rests on the center as the natural transformations of the identity functor, which is not in Lean yet"}
Se $R$ e $S$ sono equivalenti secondo Morita, allora $Z(R) \cong Z(S)$.
:::

::: proof
Siano $F$, $G$, $\eta$, $\varepsilon$ un'equivalenza. Per $\alpha \in \mathcal{Z}(R)$ poniamo $\beta_N = \varepsilon_N F(\alpha_{GN})\varepsilon_N^{-1}$. È naturale in $N$, poiché $\varepsilon$ e $\alpha$ sono naturali, e $\alpha \mapsto \beta$ è un omomorfismo di anelli $\mathcal{Z}(R) \to \mathcal{Z}(S)$. Allo stesso modo, $\beta \mapsto \alpha'$ con $\alpha'_M = \eta_M^{-1}G(\beta_{FM})\eta_M$ è un omomorfismo di anelli inverso. Mostriamo che $\alpha' = \alpha$; l'altra composizione è l'identità con lo stesso ragionamento.

La naturalità di $\alpha$ per $\eta_M \colon M \to GFM$ dà $\alpha_{GFM} = \eta_M\alpha_M\eta_M^{-1}$. Dunque $\beta_{FM} = \theta^{-1}F(\alpha_M)\theta$ con $\theta = (\varepsilon_{FM}F(\eta_M))^{-1}$, un automorfismo di $FM$. Poiché $F$ è pieno e fedele, $\theta = F(c)$ per un automorfismo $c$ di $M$. La naturalità di $\alpha$ per $c$ dà $c\alpha_M = \alpha_Mc$, quindi $\theta$ commuta con $F(\alpha_M)$, e $\beta_{FM} = F(\alpha_M)$. Allora $\alpha'_M = \eta_M^{-1}GF(\alpha_M)\eta_M = \alpha_M$ per la naturalità di $\eta$. Con il @lem:mrt-center-functor, $Z(R) \cong \mathcal{Z}(R) \cong \mathcal{Z}(S) \cong Z(S)$.
:::

::: theorem thm:mrt-commutative (Anelli commutativi) {lean="none: the proof rests on the Morita invariance of the center, which is not in Lean yet"}
Due anelli commutativi sono equivalenti secondo Morita esattamente quando sono isomorfi.
:::

::: proof
Per anelli commutativi $Z(R) = R$ e $Z(S) = S$, quindi il @thm:mrt-center dà $R \cong S$. Due anelli isomorfi sono equivalenti secondo Morita.
:::

Dunque $\mathbb{Z}$ è equivalente secondo Morita a ogni $M_n(\mathbb{Z})$, ma tra gli anelli commutativi solo a $\mathbb{Z}$, a meno di isomorfismo.

## Ideali

Un ideale bilatero $I$ di $R$ dà la classe $\mathcal{C}_I$ dei moduli sinistri $M$ tali che $IM = 0$, i moduli su $R/I$.

::: proposition prop:mrt-ideals (Gli ideali sono invarianti di Morita) {lean="none: the classes of modules killed by an ideal and their closure properties need a long argument with annihilators, which is not in Lean yet"}
1. Una classe $\mathcal{C}$ di $R$-moduli sinistri è una classe $\mathcal{C}_I$ esattamente quando è chiusa rispetto a sottomoduli, quozienti e prodotti. Allora $I$ è unico, e $I \subseteq J$ esattamente quando $\mathcal{C}_J \subseteq \mathcal{C}_I$.
2. Se $R \sim S$, esiste una biiezione dagli ideali bilateri di $R$ a quelli di $S$ che conserva le inclusioni. In particolare, $R$ è un anello semplice esattamente quando lo è $S$.
:::

::: proof
1. $\mathcal{C}_I$ è chiusa nel modo richiesto. Viceversa, sia $\mathcal{C}$ chiusa e sia $I$ l'insieme degli $a$ tali che $aM = 0$ per ogni $M \in \mathcal{C}$, un ideale bilatero. Per ogni $a \notin I$ scegliamo $X_a \in \mathcal{C}$ e $y_a \in X_a$ con $ay_a \neq 0$. L'applicazione $R \to \prod_{a \notin I} X_a$, $x \mapsto (xy_a)_a$, ha nucleo $I$: annulla $I$ e non annulla nessun $a \notin I$. Dunque $R/I$ è un sottomodulo di un prodotto e appartiene a $\mathcal{C}$. Ogni modulo su $R/I$ è un quoziente di una somma diretta di copie di $R/I$, che è un sottomodulo di un prodotto, quindi $\mathcal{C}_I \subseteq \mathcal{C}$. Inoltre $\mathcal{C} \subseteq \mathcal{C}_I$ per la scelta di $I$. L'ideale $I$ è l'insieme degli $a$ con $a(R/I) = 0$, quindi è unico, e l'ultima affermazione segue.

2. Un'equivalenza conserva le applicazioni iniettive e suriettive per il @thm:mrt-keeps. Conserva i prodotti, poiché un prodotto è un modulo con proiezioni $\pi_i$ tali che le applicazioni verso di esso sono le famiglie di applicazioni verso i fattori, e $F$ è pieno e fedele. Ogni $S$-modulo è isomorfo a un $FM$. Dunque $F$ e $G$, a meno di isomorfismo delle immagini, danno biiezioni inverse tra le classi chiuse di $R\text{-Mod}$ e di $S\text{-Mod}$. Allora il punto 1 completa la dimostrazione.
:::

## Anelli semisemplici

::: proposition prop:mrt-semisimple (La classe di Morita di un anello semisemplice) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
Sia $R = M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$ con $D_i$ anelli a divisione. Gli anelli equivalenti secondo Morita a $R$ sono, a meno di isomorfismo, gli anelli $M_{m_1}(D_1) \times \dots \times M_{m_r}(D_r)$ con tutti gli $m_i \geq 1$.
:::

::: proof
Per il @thm:mrt-morita e il suo inverso, gli anelli $S$ con $R \sim S$ sono gli anelli $\operatorname{End}_R(P)^{\mathrm{op}}$ con $P$ un progeneratore. Sia $V_i = D_i^{n_i}$ il modulo semplice del fattore $M_{n_i}(D_i)$, con $\operatorname{End}_R(V_i) \cong D_i^{\mathrm{op}}$ per il @thm:artw-matrix-simple. Ogni modulo è semisemplice per il @thm:ssm-ring-modules. Un modulo semplice $U$ è $e_iU$ per uno degli idempotenti centrali $e_i$ dei fattori, quindi $U \cong V_i$ per il @thm:artw-matrix-simple. Dunque ogni modulo finitamente generato è $P = V_1^{m_1} \oplus \dots \oplus V_r^{m_r}$, ed è proiettivo poiché $R$ è semisemplice. Poiché $R \cong V_1^{n_1} \oplus \dots \oplus V_r^{n_r}$, il @thm:flen-krull-schmidt mostra che $R$ è un addendo diretto di un $P^n$ esattamente quando tutti gli $m_i \geq 1$. Quindi questi sono i generatori. Per il @thm:ssm-end-isotypic, $\operatorname{End}_R(P) \cong \prod_i M_{m_i}(D_i^{\mathrm{op}})$, e la trasposta dà $\operatorname{End}_R(P)^{\mathrm{op}} \cong \prod_i M_{m_i}(D_i)$.
:::

::: check chk:mrt-invariants
1. $\mathbb{Q} \times \mathbb{Q}$ e $M_2(\mathbb{Q})$ sono equivalenti secondo Morita?
2. Qual è il centro di $M_3(\mathbb{Q} \times \mathbb{Q})$?
3. Quanti ideali bilateri ha $M_5(\mathbb{Z}/6)$?
:::
