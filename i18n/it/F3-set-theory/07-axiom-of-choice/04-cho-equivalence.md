---
title: L'equivalenza
source: content/F3-set-theory/07-axiom-of-choice/04-cho-equivalence.md
source_hash: "bc5b6ddd"
translator: agent
reviewed_by: ""
---

Le Sezioni 7.2 e 7.3 hanno dimostrato il teorema del buon ordinamento e il lemma di Zorn dall'assioma della scelta. Questa sezione dimostra i viceversa, e aggiunge un quarto enunciato: due insiemi qualsiasi sono confrontabili per grandezza. Tutte e quattro le dimostrazioni funzionano in ZF, senza usare la scelta oltre all'enunciato assunto.

::: proposition prop:cho-comparability (La confrontabilità dà i buoni ordinamenti)
In ZF, supponi che per due insiemi qualsiasi $A$ e $B$, $A$ si inietta in $B$ oppure $B$ si inietta in $A$. Allora ogni insieme ha un buon ordinamento.
:::

::: proof
Sia $A$ un insieme e sia $h(A)$ il suo numero di Hartogs, dal @thm:crd-hartogs. Per definizione, $h(A)$ non si inietta in $A$. Per ipotesi, $A$ si inietta in $h(A)$. Sia $i \colon A \to h(A)$ un'iniezione e definiamo $a \prec b$ se e solo se $i(a) < i(b)$. L'applicazione $i$ è un isomorfismo di $(A, \prec)$ su un sottoinsieme dell'ordinale $h(A)$. Un sottoinsieme di un insieme ben ordinato è ben ordinato, quindi $\prec$ è un buon ordinamento su $A$.
:::

::: lean prop:cho-comparability
:::

La dimostrazione usa il teorema di Hartogs, che non richiede la scelta. Hartogs lavorava con gli assiomi di Zermelo senza scelta, e il suo articolo dà questa dimostrazione [@hartogs1915].

::: theorem thm:cho-equivalence (Scelta, buon ordinamento, Zorn e confrontabilità)
In ZF, questi enunciati sono equivalenti.

1. L'assioma della scelta.
2. Il teorema del buon ordinamento: ogni insieme ha un buon ordinamento.
3. Il lemma di Zorn: ogni insieme parzialmente ordinato in cui ogni catena ha un maggiorante ha un elemento massimale.
4. La confrontabilità: per due insiemi qualsiasi $A$ e $B$, $A$ si inietta in $B$ oppure $B$ si inietta in $A$.
:::

::: proof
Il fatto che 1 implichi 2 è il @thm:cho-well-ordering, e il fatto che 1 implichi 3 è il @thm:cho-zorn.

2 implica 1. Sia $\mathcal{F}$ un insieme di insiemi non vuoti e sia $\prec$ un buon ordinamento su $\bigcup \mathcal{F}$. Sia $f(X)$ l'elemento minimo di $X$ rispetto a $\prec$. Allora $f$ è una funzione di scelta, e la separazione la definisce senza scelta.

3 implica 1. Sia $\mathcal{F}$ un insieme di insiemi non vuoti. Sia $P$ l'insieme delle funzioni di scelta parziali: le funzioni $g$ con $\operatorname{dom} g \subseteq \mathcal{F}$ e $g(X) \in X$ per ogni $X \in \operatorname{dom} g$. Ordina $P$ per inclusione, come insiemi di coppie. La funzione vuota appartiene a $P$. Per una catena $C$ in $P$, due elementi qualsiasi di $C$ coincidono dove sono entrambe definite, poiché una contiene l'altra. Quindi $\bigcup C$ è una funzione, appartiene a $P$ ed è un maggiorante di $C$. Per il lemma di Zorn, $P$ ha un elemento massimale $g$. Se qualche $X \in \mathcal{F}$ non fosse in $\operatorname{dom} g$, scegliamo un $x \in X$. Allora $g \cup \{(X, x)\}$ appartiene a $P$ ed è più grande di $g$. Quindi $\operatorname{dom} g = \mathcal{F}$ e $g$ è una funzione di scelta.

2 implica 4. Siano $A$ e $B$ dotati di buon ordinamento. Allora $|A|$ e $|B|$ sono ordinali e uno è un sottoinsieme dell'altro. Se $|A| \subseteq |B|$, allora $A \approx |A| \subseteq |B| \approx B$, quindi $A$ si inietta in $B$. Nell'altro caso, $B$ si inietta in $A$.

4 implica 2: è la @prop:cho-comparability.

Quindi 1, 2 e 4 sono equivalenti, e 3 è equivalente a 1. Questo dimostra tutte le frecce della @fig:cho-opening.
:::

::: lean thm:cho-equivalence
:::

Nella dimostrazione che 3 implica 1, il passo «scegli un $x \in X$» è una scelta da un solo insieme e non richiede alcun assioma (Sezione 7.1). Il lemma di Zorn fa tutte le scelte infinite in una volta sola.

::: pitfall
L'equivalenza vale in ZF, non in una teoria più debole. Ciascuna dimostrazione qui sopra usa il rimpiazzamento o l'insieme delle parti. La dimostrazione che 1 implica 2 usa il teorema di Hartogs, che usa il rimpiazzamento per raccogliere i tipi d'ordine. Quindi il teorema dice: in presenza degli altri assiomi di ZF, ciascuno dei quattro enunciati implica gli altri.
:::

::: check chk:cho-equivalence
1. Nella dimostrazione che 3 implica 1, perché l'unione di una catena di funzioni di scelta parziali è una funzione?
2. Quale enunciato del @thm:cho-equivalence richiede la dimostrazione della @prop:crd-compare nel Capitolo 6, per confrontare le grandezze di due insiemi qualsiasi?
3. Supponi il teorema del buon ordinamento. Dai una funzione di scelta per i sottoinsiemi non vuoti di $\mathbb{R}$, in termini di un buon ordinamento di $\mathbb{R}$.
:::
