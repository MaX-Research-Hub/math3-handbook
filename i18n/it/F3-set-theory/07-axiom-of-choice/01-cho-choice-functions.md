---
title: Funzioni di scelta
source: content/F3-set-theory/07-axiom-of-choice/01-cho-choice-functions.md
source_hash: "14f9c69c"
translator: agent
reviewed_by: ""
---

L'assioma della scelta afferma che esiste una certa funzione, ma non dice quale. Questa sezione dà un nome a tali funzioni e presenta altre tre forme dell'assioma. Ciascuna forma compare in un ambito diverso della matematica, e puoi usare quella che si adatta alla dimostrazione che hai davanti.

::: definition def:cho-choice-function (Funzione di scelta)
Sia $\mathcal{F}$ un insieme di insiemi non vuoti. Una **funzione di scelta** per $\mathcal{F}$ è una funzione $f$ con dominio $\mathcal{F}$ tale che $f(X) \in X$ per ogni $X \in \mathcal{F}$.
:::

::: lean def:cho-choice-function
:::

L'assioma della scelta (@def:zfc-choice) afferma che ogni insieme di insiemi non vuoti ammette una funzione di scelta. La @fig:cho-choice-function ne mostra una per una famiglia di cinque insiemi. Per molte famiglie esiste una regola, e nessun assioma è necessario. Una famiglia di sottoinsiemi non vuoti dei numeri naturali ha una funzione di scelta: quella che prende l'elemento minimo. Una famiglia finita ammette una funzione di scelta per induzione sulla sua cardinalità, una scelta alla volta. L'assioma diventa necessario per famiglie infinite prive di una regola, come la famiglia di tutti i sottoinsiemi non vuoti di $\mathbb{R}$.

::: figure fig:cho-choice-function {fig=f3-cho-choice-function width=0.85}
Una famiglia di cinque insiemi non vuoti $X_1, \dots, X_5$ e una funzione di scelta $f$. Il punto $f(X_i)$, in colore, è il punto che $f$ sceglie da $X_i$.
:::

::: proposition prop:cho-forms (Forme dell'assioma della scelta)
In ZF, questi enunciati sono equivalenti.

1. Ogni insieme di insiemi non vuoti ammette una funzione di scelta.
2. Per ogni famiglia $(A_i)_{i \in I}$ di insiemi non vuoti, il prodotto $\prod_{i \in I} A_i$ è non vuoto.
3. Ogni suriezione $f \colon A \to B$ ammette un'inversa destra: una funzione $g \colon B \to A$ tale che $f(g(b)) = b$ per ogni $b \in B$.
4. Per ogni insieme $\mathcal{F}$ di insiemi non vuoti a due a due disgiunti, esiste un insieme $S$ tale che $S \cap X$ contiene esattamente un elemento per ogni $X \in \mathcal{F}$.
:::

::: proof
1 implica 2. Sia $c$ una funzione di scelta per l'insieme $\{A_i : i \in I\}$. Allora $i \mapsto c(A_i)$ appartiene al prodotto.

2 implica 3. Per $b \in B$, la fibra $f^{-1}[\{b\}]$ è non vuota, poiché $f$ è suriettiva. Un elemento $g$ del prodotto $\prod_{b \in B} f^{-1}[\{b\}]$ è una funzione tale che $g(b) \in f^{-1}[\{b\}]$, cioè $f(g(b)) = b$.

3 implica 4. Sia $A = \bigcup \mathcal{F}$. Ogni $x \in A$ appartiene a un unico $X \in \mathcal{F}$, poiché gli insiemi sono disgiunti. Sia $f(x)$ quell'insieme $X$. Allora $f \colon A \to \mathcal{F}$ è una suriezione, poiché ogni $X$ è non vuoto. Sia $g$ un'inversa destra e sia $S$ l'immagine di $g$. Per ogni $X \in \mathcal{F}$, il punto $g(X)$ appartiene a $S \cap X$. Se $y = g(Y)$ appartiene a $S \cap X$, allora $Y = f(y) = X$, quindi $y = g(X)$.

4 implica 1. Sia $\mathcal{F}$ un insieme di insiemi non vuoti. Gli insiemi $\{X\} \times X$ per $X \in \mathcal{F}$ sono non vuoti e a due a due disgiunti. Sia $S$ un insieme che interseca ciascuno di essi in una sola coppia. Allora $S$ è un insieme di coppie, ed è una funzione con dominio $\mathcal{F}$ tale che $S(X) \in X$.
:::

::: lean prop:cho-forms
:::

Un insieme $S$ come nel punto 4 è una trasversale di $\mathcal{F}$. Il punto 3 era un esercizio del Capitolo 5 di F1, dove si dimostrava usando la scelta (@exr:fun-right-inverse-choice). La dimostrazione che 2 implica 3 è proprio quell'esercizio. Nel linguaggio del Capitolo 6, il punto 2 afferma che un prodotto di cardinali non nulli è non nullo.

::: pitfall
Una dimostrazione che sceglie un elemento da un singolo insieme non vuoto non usa alcun assioma della scelta. Usa la regola logica che permette di dare un nome a un testimone di un enunciato esistenziale. La scelta entra in gioco quando una dimostrazione sceglie elementi da infiniti insiemi alla volta, senza alcuna regola che indichi quali.
:::

::: check chk:cho-choice-functions
1. Dai una funzione di scelta per la famiglia dei sottoinsiemi non vuoti di $\mathbb{Z}$, senza usare l'assioma della scelta.
2. Dai una funzione di scelta per la famiglia degli intervalli aperti non vuoti $(a, b)$ di $\mathbb{R}$, senza usare l'assioma della scelta.
3. Quale forma della @prop:cho-forms usa questa dimostrazione: «ogni $y \in \mathbb{R}$ con $y \ge 0$ ha una radice quadrata, quindi scegline una per ogni $y$»? L'assioma è necessario qui?
:::
