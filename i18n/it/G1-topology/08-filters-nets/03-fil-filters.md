---
title: Filtri
source: content/G1-topology/08-filters-nets/03-fil-filters.md
source_hash: "d6fbdca7"
translator: agent
reviewed_by: ""
---

Una rete si porta dietro un insieme di indici che non ha niente a che fare con lo spazio. Un filtro conserva solo quello che conta per i limiti: la famiglia degli insiemi in cui la rete sta definitivamente. In questa sezione $X$ è uno spazio topologico, e scriviamo i filtri con lettere calligrafiche, come $\mathcal{F}$ e $\mathcal{G}$.

Ricorda da F3 (@def:club-filter) che un filtro su un insieme $X$ è una famiglia $\mathcal{F}$ di parti di $X$ con quattro proprietà. Eccole: $X \in \mathcal{F}$; $\emptyset \notin \mathcal{F}$; ogni insieme che contiene un elemento di $\mathcal{F}$ è un elemento; l'intersezione di due elementi è un elemento. Leggi $A \in \mathcal{F}$ come «$A$ è grande». Quasi tutti i filtri sono troppo grandi per elencarne gli elementi, ma basta una famiglia più piccola che li genera.

::: definition def:fil-filter-base (Base di filtro)
Una **base di filtro** su $X$ è una famiglia non vuota $\mathcal{B}$ di parti non vuote di $X$ tale che l'intersezione di due elementi di $\mathcal{B}$ contenga un elemento di $\mathcal{B}$. Il filtro *generato* da $\mathcal{B}$ è la famiglia degli insiemi $A \subseteq X$ che contengono un elemento di $\mathcal{B}$.
:::

::: lean def:fil-filter-base
:::

La famiglia generata è un filtro. Contiene $X$ e non $\emptyset$, poiché gli elementi di $\mathcal{B}$ non sono vuoti. Se un insieme contiene $B$, anche ogni insieme più grande contiene $B$. Se $A \supseteq B$ e $A' \supseteq B'$ con $B, B' \in \mathcal{B}$, allora $A \cap A'$ contiene $B \cap B'$, che contiene un elemento di $\mathcal{B}$. Ecco alcune basi di filtro:

- per una successione $(x_n)$, le code $T_n = \{ x_m : m \ge n \}$, poiché $T_n \cap T_m \supseteq T_{\max(n, m)}$;
- su $\mathbb{R}$, gli intervalli aperti $(x - \varepsilon, x + \varepsilon)$ con $\varepsilon > 0$;
- su $\mathbb{R}$, le semirette $(a, \infty)$, che generano il filtro degli insiemi che contengono una semiretta.

## Il filtro degli intorni

::: definition def:fil-neighbourhood-filter (Filtro degli intorni)
Il **filtro degli intorni** di un punto $x$ è la famiglia $\mathcal{N}(x)$ degli intorni di $x$.
:::

::: lean def:fil-neighbourhood-filter
:::

È un filtro per le proprietà da 1 a 3 della famiglia $\mathcal{N}(x)$ nella @def:tsp-neighbourhood: ogni intorno contiene $x$, quindi nessuno è vuoto. Gli aperti che contengono $x$ formano una base di filtro che lo genera. Lo genera anche una base di intorni in $x$, come le palle $B(x, 1/n)$ in uno spazio metrico. La @fig:fil-neighbourhood-filter disegna alcuni elementi.

::: figure fig:fil-neighbourhood-filter {fig=g1-fil-neighbourhood-filter width=0.9}
Elementi del filtro degli intorni di un punto $x$ del piano. (a) Tre dischi centrati in $x$, una base di filtro. (b) Un quadrato centrato in $x$. (c) Un disco con una fessura che non raggiunge $x$. (d) L'intersezione degli insiemi di (b) e (c). Ogni insieme di (b) a (d) contiene il disco tratteggiato centrato in $x$, quindi è un elemento del filtro, ma non è un disco.
:::

::: definition def:fil-filter-limit (Limite di un filtro)
Un filtro $\mathcal{F}$ su $X$ **converge** a $x$, e si scrive $\mathcal{F} \to x$, quando $\mathcal{N}(x) \subseteq \mathcal{F}$. Un punto $x$ è un *punto di accumulazione* di $\mathcal{F}$ quando ogni intorno di $x$ incontra ogni elemento di $\mathcal{F}$, cioè quando $x \in \overline{A}$ per ogni $A \in \mathcal{F}$.
:::

::: lean def:fil-filter-limit
:::

Un filtro converge a $x$ quando ogni intorno di $x$ è grande. Una base di filtro $\mathcal{B}$ converge a $x$ quando il suo filtro converge, cioè quando ogni intorno di $x$ contiene un elemento di $\mathcal{B}$. Una successione converge a $x$ esattamente quando le sue code convergono a $x$: le due cose dicono che ogni intorno contiene tutti i termini da un certo indice in poi. Tre fatti seguono dalla definizione.

- $\mathcal{N}(x) \to x$, ed è il filtro più piccolo che converge a $x$.
- Se $\mathcal{F} \to x$ e $\mathcal{F} \subseteq \mathcal{G}$, allora $\mathcal{G} \to x$. Un filtro più grande si dice *più fine*.
- Se $\mathcal{F} \to x$, allora $x$ è un punto di accumulazione di $\mathcal{F}$, poiché un intorno $N$ e un elemento $A$ sono tutti e due in $\mathcal{F}$, quindi $N \cap A \in \mathcal{F}$ non è vuoto.

::: lemma lem:fil-cluster-finer (Punti di accumulazione e filtri più fini)
Un punto $x$ è un punto di accumulazione di un filtro $\mathcal{F}$ se e solo se qualche filtro $\mathcal{G} \supseteq \mathcal{F}$ converge a $x$.
:::

::: proof
Sia $x$ un punto di accumulazione. Gli insiemi $N \cap A$ con $N \in \mathcal{N}(x)$ e $A \in \mathcal{F}$ non sono vuoti, e $(N \cap A) \cap (N' \cap A') = (N \cap N') \cap (A \cap A')$ è di nuovo di questa forma. Quindi formano una base di filtro. Il suo filtro $\mathcal{G}$ contiene ogni $A = X \cap A$ e ogni $N = N \cap X$, quindi $\mathcal{G} \supseteq \mathcal{F}$ e $\mathcal{G} \to x$. Viceversa, se $\mathcal{G} \supseteq \mathcal{F}$ converge a $x$, allora $x$ è un punto di accumulazione di $\mathcal{G}$, e quindi della famiglia più piccola $\mathcal{F}$.
:::

::: lean lem:fil-cluster-finer
:::

Questo è il @thm:fil-cluster-subnet nel linguaggio dei filtri, con un filtro più fine al posto di una sottorete. La dimostrazione è più breve, perché non serve un nuovo insieme di indici.

Una funzione trasporta un filtro in avanti. Sia $f \colon X \to Y$ e sia $\mathcal{F}$ un filtro su $X$. Il *filtro immagine* è
$$ f(\mathcal{F}) = \{ B \subseteq Y : f^{-1}(B) \in \mathcal{F} \} . $$ {#eq:fil-image-filter}
È un filtro: $f^{-1}(Y) = X$, $f^{-1}(\emptyset) = \emptyset$, e le controimmagini conservano inclusioni e intersezioni. Gli insiemi $f(A)$ con $A \in \mathcal{F}$ formano una base di $f(\mathcal{F})$, poiché $f^{-1}(B) \in \mathcal{F}$ dà $f(f^{-1}(B)) \subseteq B$, e $A \subseteq f^{-1}(f(A))$. Per una successione $x \colon \mathbb{N} \to X$, l'immagine del filtro di Fréchet di $\mathbb{N}$ (@def:club-frechet) è il filtro delle code.

## Chiusura, continuità e limiti

I tre teoremi della sezione precedente hanno forme con i filtri, e le dimostrazioni non richiedono l'assioma di scelta.

::: theorem thm:fil-closure-filters (Chiusura, continuità e limiti con i filtri)
1. Un punto $x$ appartiene a $\overline{A}$ se e solo se qualche filtro che contiene $A$ converge a $x$.
2. Una funzione $f \colon X \to Y$ è continua in $x$ esattamente quando $f(\mathcal{N}(x)) \to f(x)$, e allora $f(\mathcal{F}) \to f(x)$ per ogni filtro $\mathcal{F} \to x$.
3. Uno spazio $X$ è uno spazio di Hausdorff esattamente quando ogni filtro su $X$ ha al più un limite.
:::

::: proof
1. Sia $x \in \overline{A}$. Allora ogni intorno di $x$ incontra $A$, quindi $x$ è un punto di accumulazione del filtro $\{ B : B \supseteq A \}$, e il @lem:fil-cluster-finer dà un filtro $\mathcal{G}$ che contiene $A$ e converge a $x$. Viceversa, se $A \in \mathcal{F}$ e $\mathcal{F} \to x$, allora ogni intorno $N$ di $x$ è in $\mathcal{F}$, quindi $N \cap A \ne \emptyset$.

2. La funzione $f$ è continua in $x$ quando per ogni $V \in \mathcal{N}(f(x))$ esiste un intorno $U$ di $x$ con $U \subseteq f^{-1}(V)$, cioè quando $f^{-1}(V) \in \mathcal{N}(x)$. Questo dice $\mathcal{N}(f(x)) \subseteq f(\mathcal{N}(x))$. Se $\mathcal{F} \supseteq \mathcal{N}(x)$, allora $f(\mathcal{F}) \supseteq f(\mathcal{N}(x)) \supseteq \mathcal{N}(f(x))$.

3. Sia $X$ uno spazio di Hausdorff e sia $\mathcal{F}$ convergente a $x$ e a $y \ne x$. Gli aperti disgiunti $U \ni x$ e $V \ni y$ sono in $\mathcal{F}$, e quindi lo è anche $U \cap V = \emptyset$: contraddizione. Viceversa, se nessun aperto disgiunto separa $x \ne y$, allora gli insiemi $N \cap M$ con $N \in \mathcal{N}(x)$ e $M \in \mathcal{N}(y)$ non sono vuoti e formano una base di filtro. Il suo filtro contiene $\mathcal{N}(x)$ e $\mathcal{N}(y)$, quindi converge a tutti e due i punti.
:::

::: lean thm:fil-closure-filters
:::

## Filtri in Mathlib

Mathlib enuncia ogni limite con i filtri [@mathlib2026]. Un filtro su un tipo `X` è un termine di `Filter X`. Mathlib non chiede la condizione $\emptyset \notin \mathcal{F}$, quindi anche la famiglia di tutte le parti è un filtro, e la classe `Filter.NeBot` chiede un filtro senza $\emptyset$. Mathlib ordina i filtri per inclusione inversa: $\mathcal{F} \le \mathcal{G}$ significa $\mathcal{G} \subseteq \mathcal{F}$, quindi un filtro più fine è uno più piccolo. Il filtro degli intorni è `nhds x`, scritto `𝓝 x`, e $\mathcal{F} \to x$ è `F ≤ 𝓝 x`. Il filtro immagine è `Filter.map f F`.

Una sola definizione comprende tutti i limiti. `Filter.Tendsto f F G` significa `Filter.map f F ≤ G`: la controimmagine tramite $f$ di ogni elemento di $\mathcal{G}$ è un elemento di $\mathcal{F}$. Una successione $u$ converge a $x$ quando `Tendsto u atTop (𝓝 x)`, dove `Filter.atTop` su `ℕ` è il filtro delle code. La stessa forma con `atTop` su un insieme diretto qualsiasi dà il limite di una rete. Una funzione $f$ è continua in $x$ quando `Tendsto f (𝓝 x) (𝓝 (f x))`, che è `ContinuousAt f x` e la parte 2 del @thm:fil-closure-filters. Un limite di $f(t)$ per $t \to a$ con $t \ne a$ usa il filtro `nhdsWithin a {a}ᶜ` degli insiemi che contengono $N \setminus \{ a \}$ per un intorno $N$ di $a$. Con i filtri, un solo lemma su `Tendsto` serve per successioni, funzioni in un punto, funzioni all'infinito e somme su insiemi finiti.

::: check chk:fil-filters
1. La famiglia degli intervalli $[x, x + \varepsilon)$ con $\varepsilon > 0$ è una base di filtro su $\mathbb{R}$? Quale filtro degli intorni genera nella retta di Sorgenfrey?
2. Sia $\mathcal{F}$ il filtro delle parti di $\mathbb{R}$ che contengono una semiretta $(a, \infty)$. Converge in $\mathbb{R}$? Ha un punto di accumulazione?
3. Sia $f(x) = x^2$ su $\mathbb{R}$. Trova una base di filtro di $f(\mathcal{N}(0))$.
:::
