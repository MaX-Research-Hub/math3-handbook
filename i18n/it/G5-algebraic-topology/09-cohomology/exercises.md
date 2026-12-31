---
title: Esercizi
source: content/G5-algebraic-topology/09-cohomology/exercises.md
source_hash: "79797865"
translator: agent
reviewed_by: ""
---

::: exercise exr:coh-tensor-zero {level=1}
Dimostra a partire dalla @def:coh-tensor che $\mathbb{Z}/2 \otimes \mathbb{Z}/3 = 0$: scrivi $a \otimes b = 3 (a \otimes b) - 2 (a \otimes b)$. Poi dimostra che $\mathbb{Z}/m \otimes \mathbb{Z}/n = 0$ ogni volta che $\gcd(m, n) = 1$.
:::

::: exercise exr:coh-h0 {level=1}
Sia $X$ uno spazio e $G$ un gruppo abeliano. Dimostra che $H^0(X; G)$ è il gruppo delle funzioni dall'insieme delle componenti per archi di $X$ a $G$. Per il sottospazio $X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$ di $\mathbb{R}$, dimostra che $H^0(X; \mathbb{Z})$ è non numerabile, mentre $H_0(X)$ è numerabile.
:::

::: exercise exr:coh-delta-squared {level=1}
Sia $f$ una funzione sui vertici di un triangolo $[0, 1, 2]$. Calcola $\delta f$ sui tre lati e $\delta \delta f$ sul triangolo, e verifica che $\delta \delta f = 0$. Poi dimostra $\delta \delta = 0$ per le cocatene di un complesso di catene.
:::

::: exercise exr:coh-lean-hom {level=1 lean=true}
Dimostra in Lean che ogni omomorfismo da $\mathbb{Z}/2$ a $\mathbb{Z}$ è $0$. In Mathlib un omomorfismo additivo è un termine di tipo `ZMod 2 →+ ℤ`.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic

example (f : ZMod 2 →+ ℤ) : f = 0 := by
  sorry
```
:::

::: exercise exr:coh-sphere-wedge {level=1}
Calcola $H^n(S^2 \vee S^4)$ e $H^n(S^1 \times S^1)$ per ogni $n$ usando la @prop:coh-free-case. Questi gruppi distinguono $S^2 \vee S^4$ da $\mathbb{C}P^2$?
:::

::: exercise exr:coh-ext-tor-cyclic {level=2}
Sia $d = \gcd(m, n)$. Dimostra che $\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$ e $\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$ sono ciclici di ordine $d$, e dai un generatore di ognuno. Poi dimostra che $\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z})$ è il sottogruppo di torsione di $A$ per ogni gruppo abeliano finitamente generato $A$.
:::

::: exercise exr:coh-klein {level=2}
Calcola $H^n(K; \mathbb{Z}/2)$ per la bottiglia di Klein $K$ in due modi: dal complesso Delta @eq:coh-klein-boundary con coefficienti in $\mathbb{Z}/2$, e da $H_n(K)$ usando il @thm:coh-uct. Dai dei cocicli che rappresentano le classi di $H^1(K; \mathbb{Z}/2)$.
:::

::: exercise exr:coh-lens {level=2}
Sia $k \ge 2$ e $d = \gcd(m, k)$. Dimostra che $H^n(L(m, r); \mathbb{Z}/k)$ è $\mathbb{Z}/k$ per $n = 0, 3$, e $\mathbb{Z}/d$ per $n = 1, 2$. Fallo una volta dalle cocatene cellulari e una volta con il @thm:coh-uct.
:::

::: exercise exr:coh-hom-z2-z {level=2}
Dimostra che $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$ e $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2$. Usa il primo gruppo e l'applicazione $\operatorname{ev}$ del @thm:coh-uct per dimostrare che $H^1(\mathbb{R}P^2) = 0$. Dimostra che $H^2(\mathbb{R}P^2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$. Usa il secondo gruppo per calcolare $H^n(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z})$ per ogni $n$.
:::

::: exercise exr:coh-mv-torus {level=2}
Ricopri il toro $T$ con due corone circolari aperte $A$ e $B$ la cui intersezione è fatta di due corone circolari disgiunte. Usa la successione di Mayer-Vietoris del @thm:coh-cohomology-axioms per calcolare $H^n(T)$, e confronta con la @prop:coh-free-case.
:::

::: exercise exr:coh-ext-compute {level=2 compute=true}
Scrivi un programma che riceve una matrice a coefficienti interi $P$ e restituisce $A = \mathbb{Z}^m / P \mathbb{Z}^k$ e $\operatorname{Ext}(A, \mathbb{Z})$ con la forma normale di Smith di $P$ e di $P^T$, e $\operatorname{Ext}(A, \mathbb{Z}/q)$ e $\operatorname{Tor}(A, \mathbb{Z}/q)$ con le regole del massimo comun divisore. Testalo con $q = 4$ sulla matrice con righe $(2, 4)$ e $(6, 8)$, e sulla matrice con righe $(2, 0)$, $(0, 3)$ e $(0, 0)$.
:::

::: exercise exr:coh-cohomology-compute {level=2 compute=true}
Scrivi un programma che calcola $H^n(X; \mathbb{Z})$ e $H^n(X; \mathbb{Z}/p)$ per un complesso Delta finito a partire dalle trasposte delle sue matrici di bordo (@alg:coh-coboundary), e calcola gli stessi gruppi da $H_n(X)$ usando l'@alg:coh-uct. Verifica che i due metodi coincidono sul toro, su $\mathbb{R}P^2$, sulla bottiglia di Klein, su $S^1 \vee S^1$ e sugli spazi proiettivi $\mathbb{R}P^n$ con $n \le 6$.
:::

::: exercise exr:coh-uct-proof {level=3}
Dimostra il @thm:coh-uct in un secondo modo, per un complesso di catene $C$ di gruppi abeliani liberi di rango finito che è $0$ in tutti i gradi tranne un numero finito. Usa la forma normale di Smith per scrivere $C$ come somma diretta di complessi di due tipi: $\mathbb{Z}$ in un grado, e $\mathbb{Z} \xrightarrow{d} \mathbb{Z}$ in due gradi adiacenti con $d \ge 1$. Verifica il teorema per ogni tipo, e dimostra che tutti e due i membri dell'@eq:coh-uct mandano somme dirette in somme dirette.
:::

::: exercise exr:coh-hom-ext-sequence {level=3}
Sia $0 \to G' \to G \to G'' \to 0$ una successione esatta breve di gruppi abeliani, e sia $A$ un gruppo abeliano. Dimostra che esiste una successione esatta
$$ 0 \to \operatorname{Hom}(A, G') \to \operatorname{Hom}(A, G) \to \operatorname{Hom}(A, G'') \to \operatorname{Ext}(A, G') \to \operatorname{Ext}(A, G) \to \operatorname{Ext}(A, G'') \to 0 , $$
e che le sue applicazioni non dipendono dalla risoluzione libera di $A$ che definisce $\operatorname{Ext}$. Usa il @thm:coh-ext-well-defined. Applicalo a $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$.
:::

::: exercise exr:coh-h1-direct {level=3}
Dimostra la @prop:coh-h1-hom per $G = \mathbb{Z}$ senza il teorema dei coefficienti universali. Per un $1$-cociclo $\varphi$ di uno spazio connesso per archi $X$, dimostra che $[\gamma] \mapsto \varphi(\gamma)$ è un omomorfismo ben definito $\pi_1(X, x_0) \to \mathbb{Z}$. Poi dimostra che ogni omomorfismo si ottiene in questo modo da esattamente una classe di $H^1(X)$.
:::

::: exercise exr:coh-circle-graphs {level=3}
Sia $X$ un grafo finito connesso con $V$ vertici ed $E$ lati. Scegli un albero massimale $T$ e i lacci $\gamma_e$ del @thm:svk-graph-free, uno per ognuno degli $E - V + 1$ lati $e$ fuori da $T$. Dimostra direttamente che $f \mapsto (\deg (f \circ \gamma_e))_e$ è un isomorfismo $[X, S^1] \to \mathbb{Z}^{E - V + 1}$. Confronta con il @thm:coh-circle-maps e con $H^1(X)$ calcolato dalle cocatene del grafo.
:::

::: exercise exr:coh-alexander {level=4 source=alexander1936}
Alexander e Kolmogorov definirono la coomologia con funzioni su tuple di punti. Per uno spazio $X$ e un gruppo abeliano $G$, sia $\bar{C}^n(X; G)$ il gruppo di tutte le funzioni $\varphi \colon X^{n+1} \to G$, con
$$ (\delta \varphi)(x_0, \dots, x_{n+1}) = \sum_{i=0}^{n+1} (-1)^i \varphi(x_0, \dots, \hat{x}_i, \dots, x_{n+1}) . $$
Chiama $\varphi$ localmente nulla se esiste un ricoprimento aperto $\mathcal{U}$ di $X$ tale che $\varphi$ si annulla su ogni tupla che sta in un insieme di $\mathcal{U}$. Dimostra che le funzioni localmente nulle formano un sottocomplesso, e sia $H^n_{AS}(X; G)$ la coomologia del quoziente. Dimostra che $H^0_{AS}(X; G)$ è il gruppo delle funzioni localmente costanti $X \to G$. Per il sottospazio $X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$ di $\mathbb{R}$, confronta $H^0_{AS}(X; \mathbb{Z})$ con $H^0(X; \mathbb{Z})$.
:::

::: exercise exr:coh-group-extensions {level=4 source=eilenbergmaclane1942}
Un'estensione di $A$ per $G$ è una successione esatta breve $0 \to G \to E \to A \to 0$ di gruppi abeliani. Due estensioni sono equivalenti se esiste un isomorfismo dei gruppi intermedi che è l'identità su $G$ e su $A$. Sia $0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$ una risoluzione libera. Data un'estensione, solleva l'applicazione $F_0 \to A$ a $F_0 \to E$, e restringila a $F_1$, dove assume valori in $G$. Dimostra che questo induce una biiezione dalle classi di equivalenza delle estensioni su $\operatorname{Ext}(A, G)$, e che l'estensione che si spezza va in $0$. Elenca le estensioni di $\mathbb{Z}/p$ per $\mathbb{Z}/p$ per un primo $p$.
:::
