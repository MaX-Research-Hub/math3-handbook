---
title: Esercizi
source: content/A8-representations-of-finite-groups/07-burnside-paqb/exercises.md
source_hash: "d5027699"
translator: agent
reviewed_by: ""
---

::: exercise exr:bpq-golden {level=1}
Dimostra che $(1 + \sqrt 5)/2$ è un intero algebrico, e che $\frac12$ e $(1 + \sqrt 5)/4$ non lo sono.
:::

::: exercise exr:bpq-order-15 {level=1}
Usa i gradi per dimostrare che un gruppo di ordine $15$ ha $15$ caratteri lineari, e quindi che è abeliano.
:::

::: exercise exr:bpq-order-8 {level=1}
Usa il @cor:bpq-order-p2 per determinare i gradi dei caratteri irriducibili di un gruppo di ordine $8$ non abeliano, e confrontali con le tabelle di $D_4$ e $Q_8$ nel Capitolo 4.
:::

::: exercise exr:bpq-determinant {level=2}
Dimostra che il punto 3 della @prop:bpq-module-criterion implica il punto 1 senza la teoria dei moduli su $\mathbb{Z}$. Siano $m_1, \dots, m_r$ generatori di $M$, scrivi $\alpha m_i = \sum_j a_{ij}m_j$ con $a_{ij} \in \mathbb{Z}$, e usa il determinante di $\alpha I - A$.
:::

::: exercise exr:bpq-rational-root {level=2}
Dimostra direttamente il punto 2 della @prop:bpq-rational. Scrivi la radice razionale come $a/b$ ridotta ai minimi termini e moltiplica l'equazione per $b^n$.
:::

::: exercise exr:bpq-order-p3 {level=2}
Sia $G$ un gruppo di ordine $p^3$ non abeliano. Dimostra che $|Z(G)| = p$. Poi dimostra che $\chi(1)^2 \le [G : Z(G)]$ per ogni $\chi \in \operatorname{Irr}(G)$, e usa il @cor:bpq-center-degree per dare una seconda dimostrazione che ogni grado è $1$ o $p$.
:::

::: exercise exr:bpq-mobius {level=2}
Dimostra che $r_n(1)$ della @prop:bpq-primitive-sums è $0$ se $p^2 \mid n$ per un primo $p$, ed è $(-1)^r$ se $n$ è prodotto di $r$ primi distinti. Dimostra prima che $r_{ab}(1) = r_a(1)r_b(1)$ quando $\gcd(a, b) = 1$.
:::

::: exercise exr:bpq-pq {level=2}
Siano $p < q$ primi con $p \nmid q - 1$. Dimostra con i caratteri che ogni gruppo di ordine $pq$ è abeliano, e quindi ciclico.
:::

::: exercise exr:bpq-half-sums {level=2}
Siano $\varepsilon$ e $\eta$ radici $n$-esime dell'unità. Dimostra che $(\varepsilon + \eta)/2$ è un intero algebrico esattamente quando $\eta = \pm\varepsilon$. Scrivilo come $\eta\beta$ con $\beta = (1 + \xi)/2$, e dimostra che ogni compagna di $\beta$ appartiene a $\mathbb{Z}[\beta]$.
:::

::: exercise exr:bpq-frobenius-count {level=2}
Sia $G$ un gruppo di Frobenius con complemento $H$ e nucleo $N$. Dimostra che nessun elemento di $H$ diverso da $1$ commuta con un elemento di $N$ diverso da $1$. Deduci che $|H|$ divide $|N| - 1$, e verifica ciò per $S_3$, $A_4$ e $F_{20}$.
:::

::: exercise exr:bpq-compute {level=2 compute=true}
Con il pacchetto `examples/A8/algint`, calcola i caratteri centrali di $S_5$ e di $\mathrm{GL}_2(\mathbb{F}_3)$, ed elenca le caselle delle loro tabelle in cui si applica il @thm:bpq-class-lemma, escludendo la classe di $1$ e i caratteri lineari. Verifica che la somma di classe dei $5$-cicli di $S_5$ agisca come $4$ nella rappresentazione di grado $6$.
:::

::: exercise exr:bpq-lean {level=2 lean=true}
Mathlib dimostra la @prop:bpq-character-values come `Representation.isIntegral_character`, e il @thm:bpq-ring come `IsIntegral.add` e `IsIntegral.mul`. Dimostra che $\chi(g)\chi(h) + \chi(gh)$ è un intero algebrico.

```lean
import Mathlib.RepresentationTheory.Character

example {k G V : Type*} [Field k] [Group G] [Finite G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) (g h : G) :
    IsIntegral ℤ (ρ.character g * ρ.character h + ρ.character (g * h)) := by
  sorry
```
:::

::: lean exr:bpq-lean
:::

::: exercise exr:bpq-kronecker {level=3}
Sia $\alpha = c(\zeta)$ con $c \in \mathbb{Q}[x]$ e $\zeta = e^{2\pi i/n}$, con $\alpha \ne 0$. Supponi che ogni $c(\zeta^j)$ con $j$ primo rispetto a $n$ sia un intero algebrico di valore assoluto al più $1$. Dimostra che $\alpha$ è una radice dell'unità. Usa i polinomi $\prod_j (x - c(\zeta^j)^m)$ per $m \ge 1$.
:::

::: exercise exr:bpq-class-center {level=3}
Sia $\chi \in \operatorname{Irr}(G)$ con nucleo $K$, e sia $C$ una classe con $\gcd(|C|, \chi(1)) = 1$ e $\chi(g) \ne 0$ per $g \in C$. Dimostra che $gK$ appartiene al centro di $G/K$. Deduci che in un gruppo semplice non abeliano, $\chi(g) = 0$ ogni volta che $\chi \ne 1$, $g \ne 1$ e $\gcd(|C|, \chi(1)) = 1$. Verifica ciò sulla tabella di $A_5$.
:::

::: exercise exr:bpq-minimal-normal {level=3}
Sia $G$ di ordine $p^aq^b$, e sia $N$ un sottogruppo normale minimale di $G$. Dimostra che $N$ è abeliano, che $N$ è un $p$-gruppo o un $q$-gruppo, e che ogni elemento di $N$ diverso da $1$ ha ordine primo.
:::

::: exercise exr:bpq-frobenius-abelian {level=3}
Sia $G$ un gruppo di Frobenius con complemento abeliano $H$ e nucleo $N$. Dimostra che ogni $\theta_\psi$ del @thm:bpq-frobenius-kernel è lineare, che $\psi \mapsto \theta_\psi$ conserva i prodotti, e che $G/N \cong H$. Determina i quattro $\theta_\psi$ per $F_{20}$.
:::

::: exercise exr:bpq-tate {level=4 source=serre1977}
Dimostra il @cor:bpq-center-degree. Sia $\rho$ una rappresentazione di carattere $\chi$ di grado $d$, e sia $Z = Z(G)$. Per $m \ge 1$, fai agire $G^m$ su $V^{\otimes m}$ tramite $\rho(g_1) \otimes \dots \otimes \rho(g_m)$. Dimostra che questa rappresentazione è irriducibile, che il sottogruppo dei $(z_1, \dots, z_m) \in Z^m$ con $z_1 \cdots z_m = 1$ agisce come identità, e deduci che $d^m$ divide $[G : Z]^m|Z|$ per ogni $m$.
:::

::: exercise exr:bpq-matsuyama {level=4 source=matsuyama1973}
Questo esercizio avvia una dimostrazione del @thm:bpq-burnside senza caratteri, come in [@goldschmidt1970] e [@matsuyama1973]. Sia $G$ un gruppo di ordine $p^aq^b$ non risolubile, di ordine minimo.

1. Dimostra che ogni sottogruppo proprio di $G$ è risolubile, e che $G$ è semplice, non abeliano, con $a, b \ge 1$.
2. Siano $P$ e $Q$ un $p$-sottogruppo di Sylow e un $q$-sottogruppo di Sylow. Dimostra che $G = PQ$ come insieme.
3. Sia $g \in Z(Q)$ con $g \ne 1$, di classe $C$. Dimostra che $|C| = p^k$ con $k \ge 1$, e che $P$ agisce transitivamente su $C$ per coniugio.
4. Dimostra che $G$ è generato dai coniugati $xgx^{-1}$ con $x \in P$, e che $C_G(g)$ è un sottogruppo proprio risolubile che contiene $Q$.

Gli articoli dimostrano poi che un gruppo di questo tipo non può esistere.
:::
