---
title: Ordini parziali e ordini totali
source: content/F1-proofs/06-relations/06-orders-hasse.md
source_hash: "aee87515"
translator: agent
reviewed_by: ""
---

Le relazioni di equivalenza dicono quando due oggetti sono simili. Le relazioni d'ordine dicono quando un oggetto viene prima di un altro. Le relazioni $\leq$ sui numeri, $\subseteq$ sugli insiemi e «divide» sugli interi positivi sono tutte ordini, e la tabella della @sec:relation-properties mostra ciò che hanno in comune: sono riflessive, antisimmetriche e transitive.

## Ordini parziali

::: definition def:partial-order (Ordine parziale)
Un **ordine parziale** su un insieme $A$ è una relazione su $A$ che è riflessiva, antisimmetrica e transitiva. Un insieme dotato di un ordine parziale è un insieme parzialmente ordinato, in inglese *poset*.
:::

::: lean def:partial-order
:::

Spesso scriviamo $a \preceq b$ per un ordine parziale e lo leggiamo come «$a$ è sotto $b$» oppure «$a$ viene prima di $b$». Scriviamo $a \prec b$ quando $a \preceq b$ e $a \neq b$. Per $\leq$ sui numeri, $\prec$ è $<$, e per $\subseteq$ sugli insiemi, $\prec$ è l'inclusione propria $\subsetneq$.

::: example ex:rel-partial-orders (Ordini parziali)
1. La relazione $\leq$ su $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$ o $\mathbb{R}$.
2. L'inclusione $\subseteq$ sull'insieme delle parti $\mathcal{P}(X)$ di un insieme $X$.
3. La divisibilità sugli interi positivi, per l'@ex:rel-divides-order.
4. L'ordine lessicografico tra parole: «mare» viene prima di «maremoto», che viene prima di «monte». Due parole diverse si confrontano sulla prima lettera in cui differiscono, e una parola viene prima di ogni parola più lunga che inizia con essa.
5. Sull'insieme delle persone in un albero genealogico, «$a = b$ oppure $a$ è un antenato di $b$».
:::

## Ordini totali

Due elementi $a$ e $b$ di un insieme parzialmente ordinato sono confrontabili se $a \preceq b$ oppure $b \preceq a$. In $(\mathbb{R}, \leq)$ due numeri qualsiasi sono confrontabili. In $(\mathcal{P}(X), \subseteq)$ non è sempre così: $\{1\}$ non contiene $\{2\}$ e $\{2\}$ non contiene $\{1\}$. È il motivo della parola «parziale».

::: definition def:total-order (Ordine totale)
Un **ordine totale** su $A$ è un ordine parziale in cui due elementi qualsiasi sono confrontabili: per ogni $a, b \in A$, $a \preceq b$ oppure $b \preceq a$. Un ordine totale è chiamato anche ordine lineare.
:::

Gli ordini $\leq$ sui sistemi numerici e l'ordine lessicografico sono totali. L'inclusione su $\mathcal{P}(X)$ non è totale quando $X$ ha almeno due elementi. La divisibilità sugli interi positivi non è totale, poiché 2 e 3 non sono confrontabili. In un albero genealogico, due cugini non sono confrontabili.

## Diagrammi di Hasse

Il grafo orientato di un ordine parziale ha molte frecce: un cappio su ogni elemento, per riflessività, e una freccia per ogni scorciatoia, per transitività. Un diagramma di Hasse omette tutto ciò che il lettore può recuperare. Tiene solo i passi dell'ordine.

::: definition def:hasse-diagram (Diagramma di Hasse)
Sia $\preceq$ un ordine parziale su un insieme finito $A$. Un elemento $b$ copre $a$ se $a \prec b$ e non esiste $c$ con $a \prec c \prec b$. Il **diagramma di Hasse** di $\preceq$ disegna ogni elemento come un punto, colloca $b$ più in alto di $a$ ogni volta che $a \prec b$, e unisce $a$ e $b$ con un segmento ogni volta che $b$ copre $a$.
:::

Per leggere un diagramma di Hasse, usa la regola: $a \preceq b$ vale esattamente quando puoi andare da $a$ a $b$ lungo segmenti che salgono sempre. Un cammino di lunghezza zero è ammesso, il che dà $a \preceq a$. L'ordine è antisimmetrico, quindi nessun cammino in salita torna al punto di partenza, e il disegno non ha frecce: «in alto» è la direzione.

::: example ex:rel-hasse-divisors (I divisori di 12)
Ordina i divisori $1, 2, 3, 4, 6, 12$ di 12 per divisibilità. Il numero 4 copre 2, poiché $2 \mid 4$ e nessun divisore sta strettamente tra loro. Il numero 4 non copre 1, poiché $1 \mid 2 \mid 4$. Le coppie $(a, b)$ in cui $b$ copre $a$ sono $(1, 2)$, $(1, 3)$, $(2, 4)$, $(2, 6)$, $(3, 6)$, $(4, 12)$ e $(6, 12)$. La @fig:hasse-divisors-12 mostra il diagramma di Hasse. Dalla figura si legge che $3 \mid 12$ attraverso il cammino $3, 6, 12$, e che 4 e 6 non sono confrontabili, poiché nessun cammino ascendente li unisce.
:::

::: figure fig:hasse-divisors-12 {fig=f1-hasse-divisors-12 width=0.3}
Il diagramma di Hasse dei divisori di 12 rispetto alla divisibilità. Un segmento unisce $a$ sotto $b$ quando $b$ copre $a$. Ogni livello contiene i divisori con lo stesso numero di fattori primi.
:::

::: example ex:rel-hasse-subsets (I sottoinsiemi di un insieme di tre elementi)
Ordina gli otto sottoinsiemi di $\{1, 2, 3\}$ per inclusione. Un sottoinsieme $T$ copre $S$ esattamente quando $T$ è $S$ con un elemento in più. La @fig:hasse-subsets mostra il diagramma di Hasse. È il cubo della @fig:power-set-cube, disegnato con l'insieme vuoto in basso. Ogni cammino da $\varnothing$ a $\{1, 2, 3\}$ aggiunge i tre elementi in un certo ordine, quindi esistono $3! = 6$ cammini di questo tipo.
:::

::: figure fig:hasse-subsets {fig=f1-hasse-subsets width=0.45}
Il diagramma di Hasse dei sottoinsiemi di $\{1, 2, 3\}$ rispetto all'inclusione. Il cammino colorato aggiunge prima 1, poi 2, poi 3.
:::

Il diagramma di Hasse di un ordine totale su un insieme finito è un'unica catena verticale. Quindi le figure mostrano subito quanto un ordine è lontano dall'essere totale.

::: check chk:rel-orders
1. La relazione «$a = b$ oppure $a < b - 1$» su $\mathbb{Z}$ è un ordine parziale? È totale?
2. Disegna il diagramma di Hasse dei divisori di 18 rispetto alla divisibilità.
3. Nella @fig:hasse-subsets, quali sottoinsiemi sono confrontabili con $\{1\}$?
:::
