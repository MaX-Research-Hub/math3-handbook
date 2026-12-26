---
title: Soluzioni
source: content/A6-modules/14-morita-equivalence/solutions.md
source_hash: "c94df2df"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mrt-matrices
1. Il modulo $R$ stesso: il modulo delle colonne $R^3$ è $M^3$ con $M = R$.
2. Sei. Per l'@ex:mrt-lattices ci sono $q + 3$ ideali sinistri per $q = 3$: $0$, l'anello intero, e uno per ciascuna delle quattro rette di $\mathbb{F}_3^2$.
3. Con $M = R^2$, il modulo $M^2$ è l'insieme delle matrici $2 \times 2$ con righe in $R^2$, quindi è $M_2(R)$ come modulo sinistro su se stesso.
:::

::: answer chk:mrt-equivalences
1. $GF(f) = \eta_{M'} f \eta_M^{-1}$, quindi $F(f) = 0$ dà $f = 0$.
2. Semplice e finitamente generato sono invarianti di Morita, per il @thm:mrt-keeps. Libero non lo è, per la @prop:mrt-free-not-kept. Dimensione $2$ non lo è: $k^2$ va in $M_2(k)$, di dimensione $4$.
3. Il modulo $(k^3)^3$, che è $M_3(k)$ come modulo sinistro su se stesso.
:::

::: answer chk:mrt-progenerators
1. No. Ogni applicazione $\mathbb{Z}/3 \to \mathbb{Z}$ è $0$, poiché $\mathbb{Z}$ non ha elementi di ordine $3$. Quindi nessuna somma di copie di $\mathbb{Z}/3$ ha un'applicazione suriettiva su $\mathbb{Z}$.
2. Sì: $E_{ij} = E_{i2}E_{22}E_{2j}$ per ogni $i, j$.
3. $\operatorname{End}_R(R) \cong (1R1)^{\mathrm{op}} = R^{\mathrm{op}}$, che è il @thm:lmod-end-of-r.
:::

::: answer chk:mrt-theorem
1. $\operatorname{End}_R(R^2)^{\mathrm{op}} \cong M_2(R^{\mathrm{op}})^{\mathrm{op}} \cong M_2(R)$.
2. Passo 1: $\operatorname{Hom}_R(P, -)$ commuta con somme dirette infinite perché $P$ è finitamente generato.
3. No. L'anello è commutativo, quindi $ReR = Re = k \times 0$, che non contiene $(0, 1)$.
:::

::: answer chk:mrt-invariants
1. No. I loro centri $\mathbb{Q} \times \mathbb{Q}$ e $\mathbb{Q}$ non sono isomorfi, poiché $\mathbb{Q}$ non ha idempotenti diversi da $0$ e $1$. Usiamo il @thm:mrt-center.
2. $M_3(\mathbb{Q} \times \mathbb{Q}) \sim \mathbb{Q} \times \mathbb{Q}$, quindi il centro è isomorfo a $\mathbb{Q} \times \mathbb{Q}$: le matrici scalari con elementi in $\mathbb{Q} \times \mathbb{Q}$.
3. Quattro, tanti quanti ne ha $\mathbb{Z}/6$, per la @prop:mrt-ideals: $0$, $2\mathbb{Z}/6$, $3\mathbb{Z}/6$ e $\mathbb{Z}/6$.
:::

::: answer chk:mrt-basic
1. $\mathbb{H}$: con $e = E_{11}$, l'anello $eM_4(\mathbb{H})e$ è $\mathbb{H}E_{11}$.
2. Sì. I moduli $(k \times k)e_1$ e $(k \times k)e_2$ non sono isomorfi, poiché $e_1$ agisce come $1$ sul primo e come $0$ sul secondo.
3. Sì, $M_1(M_2(\mathbb{H})) \cong M_2(\mathbb{H})$; sono anche equivalenti secondo Morita su $\mathbb{R}$ per il @thm:mrt-matrix.
:::

## Esercizi

::: solution exr:mrt-simple-modules
Per il @thm:mrt-matrix ogni modulo è $M^3$ con $M$ uno spazio vettoriale su $\mathbb{Q}$, e $M^3$ è semplice esattamente quando lo è $M$, cioè quando $\dim M = 1$. Quindi $\mathbb{Q}^3$ è l'unico modulo semplice. Come modulo sinistro, $M_3(\mathbb{Q}) = M^3$ con $M = \mathbb{Q}^3$, le matrici con righe in $\mathbb{Q}^3$. I suoi sottomoduli sono gli $L^3$, le matrici con righe in un sottospazio $L$. Quindi gli ideali sinistri semplici sono gli insiemi $\{cv^{\mathsf{T}} : c \in \mathbb{Q}^3\}$, uno per ciascuna retta $\mathbb{Q}v^{\mathsf{T}}$ di vettori riga, e ce ne sono infiniti.
:::

::: solution exr:mrt-center-matrix
La matrice $AE_{ij}$ ha la colonna $j$ uguale alla colonna $i$ di $A$ e $0$ altrove, e $E_{ij}A$ ha la riga $i$ uguale alla riga $j$ di $A$. Se sono uguali per ogni $i, j$, allora $a_{ki} = 0$ per $k \neq i$ e $a_{ii} = a_{jj}$. Quindi il centro è l'insieme delle $aI$ con $a \in \mathbb{Z}$, isomorfo a $\mathbb{Z} = Z(\mathbb{Z})$, come prevede il @thm:mrt-center per $M_n(\mathbb{Z}) \sim \mathbb{Z}$.
:::

::: solution exr:mrt-z2-columns
Il modulo delle colonne $\mathbb{Z}^2$ è $SE_{11}$, le matrici con seconda colonna $0$, per $S = M_2(\mathbb{Z})$. Per l'@ex:mrt-matrix-progenerator, $E_{11}$ è pieno, quindi $SE_{11}$ è un progeneratore, e $\operatorname{End}_S(SE_{11}) \cong (E_{11}SE_{11})^{\mathrm{op}} \cong \mathbb{Z}$. Un $S$-modulo libero $S^{(I)}$ è un gruppo abeliano libero di rango $4|I|$, o di rango infinito. Il gruppo $\mathbb{Z}^2$ ha rango $2$, quindi non è libero su $S$.
:::

::: solution exr:mrt-count-f3
$N = M^2$ con $M = \mathbb{F}_3^3$, il modulo delle righe, quindi per il @thm:mrt-matrix i suoi sottomoduli sono gli $L^2$ per i sottospazi $L$ di $\mathbb{F}_3^3$. Ce ne sono $1 + 13 + 13 + 1 = 28$: lo spazio $0$, le $(27 - 1)/2 = 13$ rette, i $13$ piani e lo spazio intero.
:::

::: solution exr:mrt-two-units
$e$ è un idempotente, e $E_{11} = E_{11}eE_{11}$ appartiene a $SeS$. Per l'@ex:mrt-matrix-progenerator, $SE_{11}S = S$, quindi $SeS = S$. L'anello $eSe$ è l'insieme delle matrici con elementi $0$ fuori dal blocco $2 \times 2$ in alto a sinistra, che è $M_2(R)$. Il @cor:mrt-corner dà $M_3(R) \sim M_2(R)$ tramite $N \mapsto eN$. Per $N = R^3$, $eN$ è l'insieme delle colonne $(a, b, 0)$, il modulo delle colonne $R^2$ su $M_2(R)$.
:::

::: solution exr:mrt-basic-product
Gli idempotenti primitivi $(E_{ii}, 0)$ danno tutti il modulo delle colonne $k^2$, e i $(0, E_{jj})$ danno $k^3$; i due non sono isomorfi, poiché $(1, 0)$ agisce come $1$ sul primo e $0$ sul secondo. Quindi prendiamo $e = (E_{11}, E_{11})$. Allora $eRe = kE_{11} \times kE_{11} \cong k \times k$.
:::

::: solution exr:mrt-k-kk
Un'equivalenza $F$ manda moduli semplici in moduli semplici (@thm:mrt-keeps). Se $FM \cong FM'$, allora $M \cong GFM \cong GFM' \cong M'$, e ogni $S$-modulo semplice $N$ è l'immagine secondo $F$ del modulo semplice $G(N)$, a meno di isomorfismo. Quindi $F$ induce una biiezione tra le classi di moduli semplici. Un $k$-modulo semplice ha dimensione $1$, quindi c'è una sola classe. Un $(k \times k)$-modulo semplice $M$ è $e_1M \oplus e_2M$, quindi è $k \times 0$ oppure $0 \times k$, e questi non sono isomorfi, poiché $e_1$ agisce come $1$ sul primo e come $0$ sul secondo. Quindi ci sono due classi, e $k \not\sim k \times k$.
:::

::: solution exr:mrt-z6
Per la @prop:proj-crt-summands, $R = 3R \oplus 4R$ con $3R \cong \mathbb{Z}/2$ e $4R \cong \mathbb{Z}/3$. Quindi $\mathbb{Z}/2$ è un addendo diretto di $R$, finitamente generato e proiettivo. Ogni applicazione $(\mathbb{Z}/2)^n \to R$ ha immagine negli elementi $x$ con $2x = 0$, cioè in $\{0, 3\}$. Quindi non è suriettiva, e $\mathbb{Z}/2$ non è un generatore. L'anello $R \cong \mathbb{F}_2 \times \mathbb{F}_3$ è semisemplice, e per la @prop:mrt-semisimple e la sua dimostrazione i progeneratori sono $(\mathbb{Z}/2)^a \oplus (\mathbb{Z}/3)^b$ con $a, b \geq 1$. Per $a = 2$, $b = 1$, l'anello è $M_2(\mathbb{F}_2) \times \mathbb{F}_3$, poiché ogni applicazione tra $\mathbb{Z}/2$ e $\mathbb{Z}/3$ è $0$.
:::

::: solution exr:mrt-t3
Il passo principale è $E_{ai}E_{ii}E_{ib} = E_{ab}$, dove $E_{ai} \in \Lambda$ richiede $a \leq i$ e $E_{ib} \in \Lambda$ richiede $i \leq b$. Quindi $\Lambda E_{ii}\Lambda$ è generato dagli $E_{ab}$ con $a \leq i \leq b$:

- $\Lambda E_{11}\Lambda$: $E_{11}, E_{12}, E_{13}$, la prima riga;
- $\Lambda E_{22}\Lambda$: $E_{12}, E_{13}, E_{22}, E_{23}$;
- $\Lambda E_{33}\Lambda$: $E_{13}, E_{23}, E_{33}$, la terza colonna;
- $\Lambda(E_{11} + E_{33})\Lambda = \Lambda E_{11}\Lambda + \Lambda E_{33}\Lambda$, generato da tutti gli $E_{ab}$ tranne $E_{22}$.

Per $e = \sum_{i \in I} E_{ii}$, ogni $E_{ii} = E_{ii}eE_{ii}$ con $i \in I$ appartiene a $\Lambda e\Lambda$, quindi $\Lambda e\Lambda = \sum_{i \in I} \Lambda E_{ii}\Lambda$. Contiene $E_{jj}$ solo per $j \in I$, quindi solo $e = 1$ è pieno. I moduli $\Lambda E_{jj}$ hanno dimensioni $1$, $2$, $3$, quindi sono a due a due non isomorfi. Ciascuno è indecomponibile, poiché $\operatorname{End}(\Lambda E_{jj}) \cong (E_{jj}\Lambda E_{jj})^{\mathrm{op}} = k$ non ha idempotenti diversi da $0$ e $1$. Quindi $\Lambda$ è basico.
:::

::: solution exr:mrt-converse
$S$ è un $S$-modulo proiettivo finitamente generato, quindi $P = G(S)$ è finitamente generato e proiettivo per il @thm:mrt-keeps. Il modulo $F(R)$ è finitamente generato e proiettivo, quindi è un addendo diretto di un $S^n$. Allora $R \cong GF(R)$ è un addendo diretto di $G(S^n) \cong P^n$, per il punto 5 del @thm:mrt-keeps, e $P$ è un generatore. Poiché $F$ è pieno e fedele, $\operatorname{End}_R(P) \cong \operatorname{End}_S(FG(S)) \cong \operatorname{End}_S(S) \cong S^{\mathrm{op}}$, per $\varepsilon_S$ e il @thm:lmod-end-of-r. Infine
$$ \operatorname{Hom}_R(GS, M) \cong \operatorname{Hom}_S(FGS, FM) \cong \operatorname{Hom}_S(S, FM) \cong FM , $$
tramite $f \mapsto F(f)\varepsilon_S^{-1}(1)$. Ogni passo è naturale in $M$, ed è $S$-lineare rispetto all'azione di $S$ tramite $S \cong \operatorname{End}_R(P)^{\mathrm{op}}$.
:::

::: solution exr:mrt-artinian
Siano $F$, $G$ un'equivalenza tra $R\text{-Mod}$ e $S\text{-Mod}$, e sia $R$ artiniano a sinistra. Il modulo $G(S)$ è finitamente generato e proiettivo (@thm:mrt-keeps), quindi è un addendo diretto di un $R^n$. Allora $S \cong FG(S)$ è un addendo diretto di $F(R^n)$. Il modulo $R^n$ è artiniano, quindi $F(R^n)$ è artiniano per il @thm:mrt-keeps, e lo è anche il suo addendo diretto $S$. Quindi $S$ è artiniano a sinistra. Gli stessi passi valgono per il noetheriano.
:::

::: solution exr:mrt-local
Per il @thm:mrt-morita e l'@exr:mrt-converse, gli anelli equivalenti secondo Morita a $R$ sono gli anelli $\operatorname{End}_R(P)^{\mathrm{op}}$ con $P$ un progeneratore. Il passo principale: per la @prop:jrad-local-free, $P$ è libero, $P \cong R^n$, e $n \geq 1$ poiché $0$ non è un generatore. Quindi il @thm:lmod-end-free e la trasposta danno $\operatorname{End}_R(R^n)^{\mathrm{op}} \cong M_n(R^{\mathrm{op}})^{\mathrm{op}} \cong M_n(R)$.
:::

::: solution exr:mrt-trace
1. L'immagine di un'applicazione $R$-lineare $f \colon P \to R$ è un ideale sinistro, e $x \mapsto f(x)r$ è $R$-lineare con immagine $f(P)r$. Quindi $\tau(P)$ è un ideale bilatero. Se $P$ è un generatore, un'applicazione suriettiva $P^n \to R$ ha immagine in $\tau(P)$, quindi $\tau(P) = R$. Se $\tau(P) = R$, allora $1 = \sum_{i=1}^n f_i(p_i)$, e $(x_i) \mapsto \sum_i f_i(x_i)$ manda $P^n$ su tutto $R$. Quindi $P$ è un generatore per il @lem:mrt-generator.
2. $P$ è un addendo diretto di un modulo libero $R^{(I)}$. Siano $f_i \colon P \to R$ le coordinate dell'inclusione, e $p_i \in P$ la proiezione del vettore base $e_i$. Allora $x = \sum_i f_i(x)p_i$ per $x \in P$, una somma finita, con ogni $f_i(x) \in \tau(P)$. Quindi $P \subseteq \tau(P)P \subseteq P$.
3. $\mathbb{Z}/2 \cong Re$ con l'idempotente $e = 3$, poiché $9 = 3$ in $\mathbb{Z}/6$. Le applicazioni $Re \to R$ sono $x \mapsto xc$ con $c \in eR$, per la @prop:mrt-full-idempotent, quindi $\tau(\mathbb{Z}/2) = ReR = 3R = \{0, 3\}$.
:::

::: solution exr:mrt-basic-unique
L'anello $R$ ha lunghezza finita per il @thm:jrad-hopkins-levitzki. Per il @thm:flen-krull-schmidt, due scomposizioni $R = \bigoplus Re_i = \bigoplus Rf_j$ in moduli indecomponibili principali hanno le stesse classi con le stesse molteplicità. Quindi per due scelte $e$ ed $e'$, i moduli $Re$ e $Re'$ sono entrambi somme di un modulo per ciascuna classe, e $Re \cong Re'$. Per la @prop:mrt-full-idempotent, $eRe \cong \operatorname{End}_R(Re)^{\mathrm{op}} \cong \operatorname{End}_R(Re')^{\mathrm{op}} \cong e'Re'$.

Sia $F \colon R\text{-Mod} \to S\text{-Mod}$ un'equivalenza tra anelli artiniani a sinistra. Su un anello artiniano a sinistra, che ha lunghezza finita per il @thm:jrad-hopkins-levitzki, i moduli proiettivi finitamente generati indecomponibili sono i moduli indecomponibili principali a meno di isomorfismo, per il @thm:flen-krull-schmidt applicato agli addendi diretti di $R^n$. Per il @thm:mrt-keeps, $F$ manda i moduli di questo tipo su $R$ in quelli su $S$, ed è una biiezione sulle classi, come nell'@exr:mrt-k-kk. Quindi $F(Re) \cong Sf$, dove $f$ è una scelta di idempotente per $S$ come nel @thm:mrt-basic. Allora $eRe \cong \operatorname{End}_R(Re)^{\mathrm{op}} \cong \operatorname{End}_S(Sf)^{\mathrm{op}} \cong fSf$.
:::

::: solution exr:mrt-morita1958
Per un $R$-modulo sinistro $M$, $\operatorname{Hom}_R(M, P)$ è un $S$-modulo destro con $(f \cdot s)(m) = s(f(m))$. Qui $\operatorname{Hom}_R(R, P) \cong P_S$ tramite $f \mapsto f(1)$, e $\operatorname{Hom}_R(P, P) = S_S$.

1. $R$ è un addendo diretto di $P^n$, quindi $P_S = \operatorname{Hom}_R(R, P)$ è un addendo diretto di $\operatorname{Hom}_R(P^n, P) \cong S^n$: finitamente generato e proiettivo. $P$ è un addendo diretto di $R^m$, quindi $S_S = \operatorname{Hom}_R(P, P)$ è un addendo diretto di $\operatorname{Hom}_R(R^m, P) \cong P^m$, e $P_S$ è un generatore.
2. Il passo principale è l'applicazione $\alpha_M \colon M \to \operatorname{Hom}_S(\operatorname{Hom}_R(M, P), P)$, $m \mapsto (f \mapsto f(m))$. È naturale e additiva in $M$, e $\alpha_R$ è $r \mapsto (p \mapsto rp)$ tramite $\operatorname{Hom}_R(R, P) \cong P$. Per $M = P$ il codominio è $\operatorname{Hom}_S(S_S, P_S) \cong P$ tramite $\varphi \mapsto \varphi(1)$, e $\alpha_P(p)$ va in $p$; quindi $\alpha_P$ è biiettiva. Allora $\alpha$ è biiettiva su $P^n$ e su ogni addendo diretto di $P^n$, in particolare su $R$. L'applicazione $r \mapsto (p \mapsto rp)$ è moltiplicativa, quindi è un isomorfismo di anelli.
:::

::: solution exr:mrt-bass1968
1. L'applicazione è ben definita, poiché $(p \cdot s, f)$ e $(p, sf)$ vanno entrambi in $f(s(p))$, ed è un'applicazione di $(R, R)$-bimoduli. La sua immagine è $\tau(P) = R$ per l'@exr:mrt-trace. Per l'iniettività, scriviamo $1 = \sum_j g_j(q_j)$ con $g_j \in Q$, $q_j \in P$. Sia $s_{ij} \in S$ l'applicazione $x \mapsto f_i(x)q_j$. Allora $f_i g_j(q_j) = s_{ij}g_j$, e se $\sum_i f_i(p_i) = 0$,
$$ \sum_i p_i \otimes f_i = \sum_{i,j} p_i \otimes s_{ij}g_j = \sum_{i,j} p_i \cdot s_{ij} \otimes g_j = \sum_j \Bigl(\sum_i f_i(p_i)\Bigr)q_j \otimes g_j = 0 . $$
2. $P$ è un addendo diretto di un $R^m$; siano $\iota$ e $\pi$ l'inclusione e la proiezione, $f_k$ la $k$-esima coordinata di $\iota$ e $p_k = \pi(e_k)$. Allora $x = \sum_k f_k(x)p_k$ per ogni $x \in P$. Quindi $1_P$ è l'immagine di $\sum_k f_k \otimes p_k$, e l'immagine, un ideale bilatero di $S$, è $S$. Se $\sum_i f_i(x)p_i = 0$ per ogni $x$, allora
$$ \sum_i f_i \otimes p_i = \sum_{i,k} f_i f_k(p_i) \otimes p_k = 0 , $$
poiché $\sum_i f_i(x)f_k(p_i) = f_k\bigl(\sum_i f_i(x)p_i\bigr) = 0$ per ogni $x$.
3. Il prodotto tensoriale è associativo, per le applicazioni bilanciate sui tensori puri. Quindi $Q \otimes_R (P \otimes_S N) \cong (Q \otimes_R P) \otimes_S N \cong S \otimes_S N \cong N$ e $P \otimes_S (Q \otimes_R M) \cong R \otimes_R M \cong M$, naturalmente, per 1, 2 e la @prop:tnsm-unit.
:::

::: solution exr:mrt-compute-basic
Il programma dà:

| $p$ | dimensioni | $\dim R$ | $\dim ReR$ | $\dim eRe$ |
|---|---|---|---|---|
| $2$ | $2, 2, 3$ | $17$ | $17$ | $3$ |
| $3$ | $1, 2, 2$ | $9$ | $9$ | $3$ |
| $5$ | $3, 1, 1, 2$ | $15$ | $15$ | $4$ |

Qui $\dim R = \sum_i n_i^2$. L'anello $eRe$ è il prodotto degli anelli $E_{11}M_{n_i}(\mathbb{F}_p)E_{11} = \mathbb{F}_pE_{11}$, quindi è $\mathbb{F}_p^r$, di dimensione $r$, e $ReR = R$ come nell'@ex:mrt-matrix-progenerator. Per $e = 1$, $eRe = R$ non è commutativo quando un $n_i$ è maggiore di $1$, poiché $E_{12}E_{21} \neq E_{21}E_{12}$; allora $R$ non è basico, e la verifica che $eRe$ sia commutativo fallisce.
:::

::: solution exr:mrt-lean
Il prodotto delle matrici elementari è `Matrix.single_mul_single_same`, e poi $1 \cdot 1 = 1$.

```lean
example : IsIdempotentElem (Matrix.single (0 : Fin 2) (0 : Fin 2) (1 : ℚ)) := by
  rw [IsIdempotentElem, Matrix.single_mul_single_same, mul_one]
```
:::
