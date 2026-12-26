---
title: Soluzioni
source: content/G1-topology/11-complete-baire/solutions.md
source_hash: "e1ab0858"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cplt-recall
1. No: la successione $1/n$ è una successione di Cauchy senza limite in $(0, \infty)$. Lo spazio è completamente metrizzabile, poiché $\log$ è un omeomorfismo su $\mathbb{R}$.
2. Sì. La metrica $|\arctan x - \arctan y|$ su $\mathbb{R}$ non è completa, mentre $\mathbb{R}$ con la metrica usuale è completo.
3. Se $(x_k, f(x_k)) \to (x, y)$, allora nel limite $y \, x (1 - x) = 1$, quindi $0 < x < 1$ e $y = f(x)$. Il grafico di $1/x$ su $(0, 1)$ non è chiuso: i suoi punti $(x, 1/x)$ tendono a $(1, 1)$ per $x \to 1$, quindi l'estremo in $1$ resta un punto mancante.
:::

::: answer chk:cplt-gdelta
1. $[0, 1) = \bigcap_n (-1/n, 1)$.
2. Qui $F = (-\infty, 0]$ e $d(x, F) = x$, quindi $\rho(x, y) = |x - y| + |1/x - 1/y|$.
3. Gli irrazionali in $[0, 1]$ sono l'intersezione degli insiemi aperti $[0, 1] \setminus \{ q \}$ dello spazio completo $[0, 1]$, quindi sono completamente metrizzabili per il @thm:cplt-alexandrov. I razionali in $[0, 1]$ non lo sono: gli insiemi che trovi togliendo un razionale alla volta sono una quantità numerabile di aperti densi con intersezione vuota, contro il @cor:cplt-baire.
:::

::: answer chk:cplt-polish
1. La prima differenza è all'indice $2$, quindi $d(x, y) = 2^{-2} = 1/4$.
2. No. I punti $(2, 5, m, 0, 0, \dots)$ con $m \in \mathbb{N}$ distano $1/4$ l'uno dall'altro, quindi nessuna sottosuccessione converge.
3. $1/x = (7 + \sqrt{2})/3 \approx 2.80$, quindi $a_1 = 2$. Poi $1/x - 2 = (1 + \sqrt{2})/3$ e il suo inverso è $3/(1 + \sqrt{2}) = 3 (\sqrt{2} - 1) \approx 1.24$, quindi $a_2 = 1$.
:::

::: answer chk:cplt-baire
1. Sì. È uno spazio di Hausdorff e ogni punto $\alpha$ appartiene all'aperto compatto $[0, \alpha]$, quindi è localmente compatto e vale il @thm:cplt-baire-lch. Non è metrizzabile, quindi il @cor:cplt-baire qui non serve.
2. Nella scelta di $V_{n + 1}$: l'insieme $V_n \cap U_{n + 1}$ deve essere aperto per contenere un aperto la cui chiusura stia al suo interno.
3. L'insieme $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ in $\mathbb{R}$. Ogni punto $1/n$ è isolato, mentre $0$ non lo è.
:::

::: answer chk:cplt-uniform
1. Contiene $U_1$, poiché $|x - y| < 1$ implica $|x - y| < 1 + |x|$, e un insieme che contiene un intorno uniforme è un intorno uniforme.
2. $U_V = \{ (x, y) : |y - x| < 1 \}$, cioè l'insieme $U_1$ della metrica $|x - y|$.
3. Sì, per $X$ non vuoto. La famiglia è un filtro su $X \times X$. Ogni suo elemento contiene $\Delta_X$, l'inverso di un suo elemento contiene $\Delta_X$, e per $V = \Delta_X$ vale $V \circ V = \Delta_X$. Poiché $\Delta_X[x] = \{ x \}$, la topologia è discreta.
:::

## Esercizi

::: solution exr:cplt-which-gdelta
1. $[0, 1) = \bigcap_n (-1/n, 1)$ è un insieme $G_\delta$, quindi è completamente metrizzabile per il @thm:cplt-alexandrov.
2. $\mathbb{Z}$ è chiuso, quindi è un insieme $G_\delta$, ed è completo.
3. La chiusura $K = \{ 0 \} \cup \{ 1/n \}$ è chiusa, e l'insieme è $K \cap (\mathbb{R} \setminus \{ 0 \})$, intersezione di un insieme $G_\delta$ e di un aperto. Quindi è un insieme $G_\delta$. La sua topologia è discreta e la metrica discreta è completa.
4. L'insieme è numerabile e nessuno dei suoi punti è isolato. La dimostrazione della @prop:baire-rationals nello spazio completo $[0, 1]$ mostra che non è un insieme $G_\delta$, e il @thm:cplt-gdelta-converse mostra allora che non è completamente metrizzabile.
:::

::: solution exr:cplt-sqrt2
Poiché $(\sqrt{2} - 1)(\sqrt{2} + 1) = 1$, vale $1/(\sqrt{2} - 1) = 2 + (\sqrt{2} - 1)$. Quindi $a_1 = 2$ e l'algoritmo prosegue con lo stesso numero. Tutti i quozienti parziali sono $2$, e $\Phi(x) = \sqrt{2} - 1$ per $x = (1, 1, 1, \dots)$.
:::

::: solution exr:cplt-discrete-uniformity
Un filtro $\mathcal{F}$ è un filtro di Cauchy quando contiene un insieme $A$ con $A \times A \subseteq \Delta_X$, quindi un insieme $A = \{ x \}$. Allora $\mathcal{F}$ è il filtro degli insiemi che contengono $x$. Converge a $x$, poiché la topologia è discreta. Quindi $X$ è completo.
:::

::: solution exr:cplt-interval-metric
Qui $F = (-\infty, 0] \cup [1, \infty)$ e $d(x, F) = \min(x, 1 - x)$, quindi
$$ \rho(x, y) = |x - y| + \left| \frac{1}{\min(x, 1 - x)} - \frac{1}{\min(y, 1 - y)} \right| . $$
Per $n \ge 1$ tutti e due i punti sono al massimo $1/2$, quindi $\rho(2^{-n}, 2^{-n - 1}) = 2^{-n - 1} + |2^n - 2^{n + 1}| = 2^{-n - 1} + 2^n$. Questo vale almeno $2$, quindi la successione non è una successione di Cauchy per $\rho$.
:::

::: solution exr:cplt-closed-polish
Un sottoinsieme chiuso di uno spazio metrico completo è completo, e un sottoinsieme aperto è completamente metrizzabile per il @thm:cplt-open-subset. Un sottospazio di uno spazio metrico separabile è separabile, poiché lo spazio è secondo numerabile (@prop:metz-necessary). Sia $X = \{ x_1, x_2, \dots \}$ numerabile e non vuoto, senza punti isolati. Gli insiemi $X \setminus \{ x_n \}$ sono aperti e densi, e la loro intersezione è vuota, contro il @cor:cplt-baire.
:::

::: solution exr:cplt-product-polish
Sia $(x^{(m)})$ una successione di Cauchy per $D$. Poiché $D \ge 2^{-n} \min(d_n, 1)$, ogni successione delle coordinate $(x^{(m)}_n)_m$ è una successione di Cauchy per $d_n$ e converge a un certo $x_n$. Quindi $x^{(m)} \to x$ in ogni coordinata, cioè nella topologia prodotto, e quindi anche per $D$ per il @thm:metz-countable-product. Per la separabilità, prendi insiemi densi numerabili $Q_n \subseteq X_n$ e punti $a_n \in X_n$. I punti con $x_n \in Q_n$ per $n \le k$ e $x_n = a_n$ per $n > k$, al variare di $k$, formano un insieme numerabile. Incontra ogni aperto della base, poiché un aperto così vincola solo un numero finito di coordinate.
:::

::: solution exr:cplt-open-baire
Sia $V$ un aperto di uno spazio di Baire $X$ e siano $U_n$ aperti densi di $V$. Poni $W_n = U_n \cup (X \setminus \overline{V})$. Ogni $W_n$ è aperto. È denso: un aperto $O$ che incontra $V$ incontra $U_n$, e un aperto che non incontra $V$ non incontra $\overline{V}$, quindi sta in $W_n$. Quindi $\bigcap_n W_n$ è denso in $X$. Un aperto non vuoto $O \subseteq V$ lo incontra, e i punti di $V$ in $W_n$ stanno in $U_n$. Quindi $\bigcap_n U_n$ è denso in $V$.

Un sottospazio chiuso può non essere uno spazio di Baire. Sia $X = (\mathbb{Q} \times \{ 0 \}) \cup (\mathbb{R} \times (0, 1))$. L'aperto $D = \mathbb{R} \times (0, 1)$ è completamente metrizzabile e denso in $X$. Se $U_n$ sono aperti densi di $X$, allora gli insiemi $U_n \cap D$ sono aperti e densi in $D$, quindi la loro intersezione è densa in $D$ e quindi in $X$. Quindi $X$ è uno spazio di Baire. Il suo sottospazio chiuso $\mathbb{Q} \times \{ 0 \}$ è una copia di $\mathbb{Q}$, che non è uno spazio di Baire.
:::

::: solution exr:cplt-lean
Mathlib contiene il teorema di Baire per ogni `BaireSpace` come `dense_iInter_of_isOpen` e il teorema sui sottoinsiemi $G_\delta$ degli spazi polacchi come `IsGδ.polishSpace`.

```lean
import Mathlib

open Topology

theorem cplt_baire {X : Type*} [TopologicalSpace X] [BaireSpace X] (U : ℕ → Set X)
    (ho : ∀ n, IsOpen (U n)) (hd : ∀ n, Dense (U n)) : Dense (⋂ n, U n) :=
  dense_iInter_of_isOpen ho hd

theorem cplt_gdelta_polish {X : Type*} [TopologicalSpace X] [PolishSpace X] {s : Set X}
    (hs : IsGδ s) : PolishSpace s :=
  hs.polishSpace

#print axioms cplt_baire
#print axioms cplt_gdelta_polish
```

Le ultime due righe stampano:

```text
'cplt_baire' depends on axioms: [propext, Classical.choice, Quot.sound]
'cplt_gdelta_polish' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Tutte e due le dimostrazioni usano `Classical.choice`. La dimostrazione del teorema di Baire sceglie un aperto a ogni passo, e la dimostrazione del @thm:cplt-alexandrov sceglie gli aperti $U_n$ con intersezione $G$ e una metrica completa $d$.
:::

::: solution exr:cplt-uniform-topology
1. L'insieme vuoto e $X$ sono aperti. Un'unione di aperti è un aperto. Se $U_1[x] \subseteq O_1$ e $U_2[x] \subseteq O_2$, allora $(U_1 \cap U_2)[x] \subseteq O_1 \cap O_2$ e $U_1 \cap U_2$ è un intorno uniforme.
2. Sia $O$ l'insieme dei punti $y$ tali che $W[y] \subseteq U[x]$ per qualche intorno uniforme $W$. Ogni $y \in O$ appartiene a $U[x]$, poiché $y \in W[y]$. L'insieme $O$ è aperto: se $W[y] \subseteq U[x]$ e $W' \circ W' \subseteq W$, allora ogni $z \in W'[y]$ soddisfa $W'[z] \subseteq W[y] \subseteq U[x]$, quindi $W'[y] \subseteq O$. Infine, $x \in O$ con $W = U$. Quindi $x$ appartiene all'aperto $O \subseteq U[x]$.
3. Un aperto che contiene $x$ contiene qualche $U[x]$. Viceversa, ogni insieme $N \supseteq U[x]$ contiene l'aperto $O$ del punto 2, che contiene $x$. Quindi le due nozioni di intorno coincidono.
:::

::: solution exr:cplt-nn-sigma-compact
1. Sia $K$ compatto. È chiuso, poiché $\mathcal{N}$ è uno spazio di Hausdorff. La proiezione sulla coordinata $n$ è continua, quindi manda $K$ su un sottoinsieme compatto dello spazio discreto $\mathbb{N}$, che è finito; sia $b_n$ il suo elemento massimo. Viceversa, se $K$ è chiuso e limitato da $b$, allora $K$ è un sottoinsieme chiuso di $\prod_n \{ 0, \dots, b_n \}$, che è compatto per il @thm:tych-tychonoff. Quindi $K$ è compatto.
2. Un aperto non vuoto contiene un cilindro $N_s$ con $s$ di lunghezza $k$, e la coordinata $k$ non è limitata su $N_s$. Quindi un compatto ha interno vuoto ed è chiuso, cioè è un insieme raro. Se $\mathcal{N} = \bigcup_n K_n$ con ogni $K_n$ compatto, gli insiemi $\mathcal{N} \setminus K_n$ sono aperti e densi con intersezione vuota, contro il @cor:cplt-baire.
:::

::: solution exr:cplt-irrationals-nn
Gli insiemi $\mathbb{P} \cap (k, k + 1)$ con $k \in \mathbb{Z}$ sono aperti in $\mathbb{P}$ e lo ricoprono. Su ognuno $\lfloor x \rfloor = k$ è costante, quindi l'applicazione $x \mapsto (\lfloor x \rfloor, x - \lfloor x \rfloor)$ è continua. La sua inversa $(k, t) \mapsto k + t$ è continua. Quindi $\mathbb{P} \cong \mathbb{Z} \times (\mathbb{P} \cap (0, 1)) \cong \mathbb{Z} \times \mathcal{N}$, per il @thm:cplt-nn-irrationals. Una biiezione $\mathbb{Z} \to \mathbb{N}$ è un omeomorfismo tra spazi discreti, e $(k, x) \mapsto (k, x_0, x_1, \dots)$ è un omeomorfismo $\mathbb{N} \times \mathcal{N} \to \mathcal{N}$: manda gli insiemi della base $\{ k \} \times N_s$ sui cilindri $N_{k s}$.
:::

::: solution exr:cplt-cantor-nn
Per ogni $N$, l'insieme degli $y \in C$ con $y_n = 1$ per qualche $n \ge N$ è unione di cilindri, quindi è aperto, e $C_\infty$ è l'intersezione di questi insiemi. Chiama $\psi$ l'applicazione. Ogni $y \in C_\infty$ si spezza in un modo solo in blocchi $0^{k} 1$, quindi $\psi$ è una biiezione su $C_\infty$. I primi $k + 1$ termini di $x$ fissano i primi $x_0 + \dots + x_k + k + 1$ termini di $\psi(x)$. Quindi $\psi$ è continua. Viceversa, i primi $k + 1$ termini di $\psi^{-1}(y)$ dipendono solo dalla parte di $y$ fino al suo $(k + 1)$-esimo termine $1$. Ogni $z \in C_\infty$ che coincide con $y$ su questa parte ha gli stessi primi $k + 1$ blocchi. Quindi $\psi^{-1}$ è continua.
:::

::: solution exr:cplt-alexandroff-paper
La nota mostra che un sottoinsieme $G_\delta$ di uno spazio metrico completo e separabile è omeomorfo a uno spazio metrico completo. Con le parole di questo capitolo, un sottoinsieme $G_\delta$ di uno spazio polacco è polacco. La dimostrazione del @thm:cplt-alexandrov non usa la separabilità, e il suo risultato è la forma generale del teorema di Hausdorff. Il risultato non vale per gli insiemi $F_\sigma$. L'insieme $\mathbb{Q}$ è unione numerabile degli insiemi chiusi $\{ q \}$, quindi è un insieme $F_\sigma$ di $\mathbb{R}$, e non è completamente metrizzabile per la @prop:cplt-rationals.
:::

::: solution exr:cplt-weil-paper
Sia $F$ chiuso in uno spazio uniforme completo $X$; i suoi intorni uniformi sono gli insiemi $U \cap (F \times F)$. Sia $\mathcal{G}$ un filtro di Cauchy su $F$. Gli insiemi $A \subseteq X$ che contengono un elemento di $\mathcal{G}$ formano un filtro di Cauchy su $X$, che converge a un certo $x$. Ogni intorno di $x$ contiene un elemento di $\mathcal{G}$, quindi incontra $F$, e $x \in \overline{F} = F$. Quindi $\mathcal{G} \to x$ in $F$.

Sia $A$ completo, in uno spazio la cui topologia è di Hausdorff, e sia $x \in \overline{A}$. Gli insiemi $N \cap A$, con $N$ intorno di $x$, non sono vuoti e formano una base di filtro su $A$. Il suo filtro è un filtro di Cauchy: per un intorno uniforme $U$, prendi un intorno uniforme simmetrico $V$ con $V \circ V \subseteq U$, e allora $(V[x] \cap A)^2 \subseteq U$. Quindi converge a un certo $a \in A$. Se $a \ne x$, prendi gli intorni disgiunti $N_a$ di $a$ e $N_x$ di $x$. Il filtro contiene un insieme contenuto in $N_a$ e l'insieme $N_x \cap A$, quindi contiene la loro intersezione, che è vuota: contraddizione. Quindi $x = a \in A$.
:::

::: solution exr:cplt-baire-thesis
1. $F_N$ è l'intersezione degli insiemi chiusi $\{ x : |f_m(x) - f_n(x)| \le \varepsilon \}$ con $m, n \ge N$. Per ogni $x$ la successione $f_n(x)$ converge, quindi è una successione di Cauchy, e $x \in F_N$ per qualche $N$.
2. L'insieme $O_\varepsilon$ è aperto. Sia $W$ non vuoto e aperto. Per l'@exr:cplt-open-baire, $W$ è uno spazio di Baire, ed è unione degli insiemi $W \cap F_N$, chiusi in $W$. Se nessuno avesse punti interni, i loro complementari in $W$ sarebbero aperti densi di $W$ con intersezione vuota. Quindi qualche $W \cap F_N$ contiene un aperto non vuoto, che sta nella parte interna di $F_N$. Quindi $W$ incontra $O_\varepsilon$. Sia $x$ un punto dell'interno $G$ di $F_N$. Per $y \in G$ fai tendere $m \to \infty$ in $|f_m(y) - f_N(y)| \le \varepsilon$; allora $|f(y) - f_N(y)| \le \varepsilon$. Poiché $f_N$ è continua, esiste un intorno $G' \subseteq G$ di $x$ con $|f_N(y) - f_N(x)| < \varepsilon$ su $G'$. Su $G'$ trovi $|f(y) - f(x)| \le 3 \varepsilon$.
3. In un punto di $\bigcap_k O_{1/k}$, per ogni $k$ la funzione $f$ varia al massimo di $3/k$ su un intorno. Quindi lì $f$ è continua. L'insieme è un'intersezione numerabile di aperti densi, quindi è denso.
:::
