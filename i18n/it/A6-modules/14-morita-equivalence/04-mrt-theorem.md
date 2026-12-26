---
title: Il teorema di Morita
source: content/A6-modules/14-morita-equivalence/04-mrt-theorem.md
source_hash: "ac15d075"
translator: agent
reviewed_by: ""
---

Un progeneratore $P$ dà un'equivalenza, e ogni equivalenza proviene da un progeneratore.

## I funtori di un modulo

Sia $P$ un $R$-modulo sinistro, e siano $E =  \operatorname{End}_R(P)$ e $S = E^{\mathrm{op}}$. Allora $P$ è un $(R, S)$-[[bimodule|bimodulo]] (@def:lmod-bimodule) con $p \cdot s = s(p)$: in $S$ il prodotto $st$ è l'applicazione $t \circ s$, quindi $p \cdot (st) = t(s(p)) = (p \cdot s) \cdot t$. Per un $R$-modulo sinistro $M$, il gruppo $\operatorname{Hom}_R(P, M)$ è un $S$-modulo sinistro con $(sf)(p) = f(s(p))$. Questo dà due funtori additivi
$$ H = \operatorname{Hom}_R(P, -) \colon R\text{-Mod} \to S\text{-Mod}, \qquad T = P \otimes_S - \colon S\text{-Mod} \to R\text{-Mod} , $$
e due applicazioni naturali
$$ \mu_M \colon P \otimes_S \operatorname{Hom}_R(P, M) \to M, \ p \otimes f \mapsto f(p), \qquad \nu_N \colon N \to \operatorname{Hom}_R(P, P \otimes_S N), \ \nu_N(n)(p) = p \otimes n . $$ {#eq:mrt-unit-counit}
L'applicazione $\mu_M$ è ben definita, poiché $(p \cdot s, f)$ e $(p, sf)$ vanno entrambi in $f(s(p))$. L'applicazione $\nu_N$ è $S$-lineare, poiché $\nu_N(sn)$ e $s\nu_N(n)$ mandano entrambi $p$ in $p \cdot s \otimes n$.

## Il teorema

::: theorem thm:mrt-morita (Il teorema di Morita) {lean="none: the Morita theorem for a progenerator is not in Mathlib"}
Sia $P$ un [[progenerator|progeneratore]] di $R\text{-Mod}$ e sia $S = \operatorname{End}_R(P)^{\mathrm{op}}$. Allora le applicazioni $\mu$ e $\nu$ dell'@eq:mrt-unit-counit sono isomorfismi naturali $TH \to 1$ e $1 \to HT$. Quindi $H = \operatorname{Hom}_R(P, -)$ e $T = P \otimes_S -$ sono equivalenze, con $\eta = \mu^{-1}$ e $\varepsilon = \nu^{-1}$ nella @def:mrt-equivalence. Quindi $R$ e $S$ sono equivalenti secondo Morita. Se $R$ è un'algebra su un anello commutativo $k$, allora $R$ e $S$ sono equivalenti secondo Morita su $k$.
:::

::: proof
**Passo 1: esattezza.** Poiché $P$ è proiettivo, $H$ è esatto: conserva le successioni esatte. Poiché $P$ è finitamente generato, $H$ commuta con le somme dirette. L'applicazione naturale $\bigoplus_i \operatorname{Hom}_R(P, M_i) \to \operatorname{Hom}_R(P, \bigoplus_i M_i)$ è iniettiva, ed è suriettiva perché l'immagine di ogni $f \colon P \to \bigoplus_i M_i$ è generata dalle immagini dei generatori di $P$, quindi appartiene a una somma finita. Il funtore $T$ è esatto a destra per il @thm:tnsm-right-exact e commuta con le somme dirette per la @prop:tnsm-direct-sums. Quindi $TH$ e $HT$ sono esatti a destra e commutano con le somme dirette.

**Passo 2: i casi liberi.** L'$S$-modulo sinistro $\operatorname{Hom}_R(P, P)$ è $S$ stesso, poiché $(sf)(p) = f(s(p))$ significa $sf = f \circ s$, il prodotto in $S$. Quindi $\mu_P$ è l'applicazione $P \otimes_S S \to P$, $p \otimes s \mapsto p \cdot s$, un isomorfismo per la @prop:tnsm-unit. Con lo stesso isomorfismo $P \otimes_S S \cong P$, l'applicazione $\nu_S$ manda $s$ nell'applicazione $p \mapsto p \cdot s$, che è $s$. Quindi $\nu_S$ è l'identità. Per il passo 1 e per la naturalità, $\mu$ è un isomorfismo su ogni somma diretta $P^{(I)}$, e $\nu$ su ogni modulo libero $S^{(I)}$.

**Passo 3: tutti i moduli.** Sia $M$ un $R$-modulo sinistro. Poiché $P$ è un generatore, esiste un'applicazione suriettiva $P^{(I)} \to M$ per il @lem:mrt-generator, e un'applicazione suriettiva da $P^{(J)}$ al suo nucleo. Si ha così una successione esatta $P^{(J)} \to P^{(I)} \to M \to 0$. Applichiamo $TH$ e usiamo $\mu$ per mandare la nuova riga in quella vecchia:
$$ \begin{array}{ccccccc} TH(P^{(J)}) & \to & TH(P^{(I)}) & \to & TH(M) & \to & 0 \\ \downarrow \mu & & \downarrow \mu & & \downarrow \mu_M & & \\ P^{(J)} & \to & P^{(I)} & \to & M & \to & 0 \end{array} $$
I quadrati commutano poiché $\mu$ è naturale, e le righe sono esatte per il passo 1. Aggiungiamo due moduli nulli a destra di ciascuna riga. Le prime due applicazioni verticali sono isomorfismi per il passo 2, quindi $\mu_M$ è un isomorfismo per il [[five-lemma|lemma dei cinque]] (@thm:exsq-five). Per un $S$-modulo $N$, una presentazione $S^{(J)} \to S^{(I)} \to N \to 0$ e il funtore esatto a destra $HT$ mostrano che $\nu_N$ è un isomorfismo nello stesso modo.

Se $R$ è una $k$-algebra, allora $E$ e $S$ sono $k$-algebre, e $H$ e $T$ sono $k$-lineari sulle applicazioni.
:::

Per $P = Re$ con un idempotente pieno $e$, la @prop:mrt-full-idempotent dà $S = eRe$ e $H(M) \cong eM$.

::: corollary cor:mrt-corner (Anelli angolari) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
Sia $e$ un idempotente pieno di $R$. Allora $R$ ed $eRe$ sono equivalenti secondo Morita, con $M \mapsto eM$ e $N \mapsto Re \otimes_{eRe} N$.
:::

Con $R = M_n(R')$ e $e = E_{11}$ questo dà di nuovo il @thm:mrt-matrix. La @fig:mrt-theorem mostra i due funtori.

::: figure fig:mrt-theorem {fig=a6-mrt-theorem width=0.9}
Il teorema di Morita per un progeneratore $P$ con $S = \operatorname{End}_R(P)^{\mathrm{op}}$. Il funtore $\operatorname{Hom}_R(P, -)$ manda $P$ in $S$, e $P \otimes_S -$ rimanda $S$ in $P$.
:::

::: example ex:mrt-product (Un progeneratore di $k \times k$)
Sia $R = k \times k$ con $e_1 = (1, 0)$ e $e_2 = (0, 1)$, e sia $P = Re_1 \oplus Re_1 \oplus Re_2$. È finitamente generato e proiettivo, ed è un generatore poiché contiene $Re_1 \oplus Re_2 = R$ come addendo. L'unica applicazione da $Re_1$ a $Re_2$ è $0$, poiché $e_1x = x$ su $Re_1$ e $e_1Re_2 = 0$, e lo stesso vale nell'altro verso. Quindi $\operatorname{End}_R(P) \cong \operatorname{End}_R(Re_1^2) \times \operatorname{End}_R(Re_2) \cong M_2(k) \times k$, e per trasposizione il suo opposto è di nuovo isomorfo a $M_2(k) \times k$. Così $k \times k \sim M_2(k) \times k$.
:::

Vale anche il viceversa. Sia $F \colon R\text{-Mod} \to S\text{-Mod}$ un'equivalenza con $G$, e poniamo $P = G(S)$. Allora $P$ è un progeneratore, $\operatorname{End}_R(P) \cong \operatorname{End}_S(S) \cong S^{\mathrm{op}}$, e $F \cong \operatorname{Hom}_R(P, -)$, poiché $\operatorname{Hom}_R(P, M) \cong \operatorname{Hom}_S(S, FM) \cong FM$. L'@exr:mrt-converse chiede i dettagli.

::: check chk:mrt-theorem
1. Quale anello dà il progeneratore $R^2$?
2. Quale passo della dimostrazione richiede che $P$ sia finitamente generato?
3. $e = (1, 0)$ è un idempotente pieno di $k \times k$?
:::
