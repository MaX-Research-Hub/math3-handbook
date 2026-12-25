---
title: Ordinali di von Neumann
source: content/F3-set-theory/03-well-orders-ordinals/04-wo-ordinals.md
source_hash: "a48ee2be"
translator: agent
reviewed_by: ""
---

Il teorema di confronto mette tutti i buoni ordinamenti in una fila, a meno di isomorfismo. Vogliamo che un insieme rappresenti ciascun posto di quella fila, come il numero naturale 3 rappresenta ogni insieme di tre elementi. Il Capitolo 2 ha costruito i numeri naturali come insiemi: $0 = \varnothing$ e $n + 1 = n \cup \{n\}$, così che ogni numero naturale è l'insieme dei numeri minori. Questa sezione porta quell'idea oltre $\omega$.

## Insiemi transitivi

Ricorda dal Capitolo 2 che un insieme $x$ è *transitivo* se ogni elemento di un elemento di $x$ è un elemento di $x$: se $z \in y$ e $y \in x$, allora $z \in x$. In altre parole, $y \in x$ implica $y \subseteq x$. I numeri naturali sono insiemi transitivi, e anche $\omega$ lo è. L'insieme $\{\{\varnothing\}\}$ non lo è: $\varnothing$ è un elemento del suo elemento $\{\varnothing\}$ ma non è un elemento dell'insieme stesso.

La parola «transitivo» ha un secondo significato in questo capitolo: una relazione $R$ è transitiva (@def:transitive) quando $x \mathrel{R} y$ e $y \mathrel{R} z$ comportano $x \mathrel{R} z$. I due significati si incontrano. Se $x$ è un insieme transitivo i cui elementi sono insiemi transitivi, allora la relazione $\in$ su $x$ è transitiva: se $u \in v$ e $v \in w$ con $w \in x$, allora $u \in w$, poiché $w$ è un insieme transitivo.

## Ordinali

::: definition def:wo-ordinal (Ordinale)
Un **ordinale** è un insieme transitivo $\alpha$ che è ben ordinato dalla relazione $\in$, in senso stretto: la relazione $\{(x, y) \in \alpha \times \alpha : x \in y\}$ è un buon ordinamento di $\alpha$. Usiamo lettere greche minuscole $\alpha, \beta, \gamma, \dots$ per gli ordinali, e scriviamo $\alpha < \beta$ per $\alpha \in \beta$.
:::

::: lean def:wo-ordinal
:::

Questa è la definizione di von Neumann, nella forma dei libri successivi. L'articolo di von Neumann del 1923 parte dal principio che ogni ordinale è l'insieme degli ordinali che lo precedono. La proposizione successiva mostra che le due forme coincidono.

::: example ex:wo-ordinal-examples (Ordinali)
1. L'insieme vuoto $0 = \varnothing$ è un ordinale: è transitivo e la relazione vuota è un suo buon ordinamento.
2. Ogni numero naturale è un ordinale. Per esempio $3 = \{0, 1, 2\}$ è transitivo, e $\in$ su di esso è $0 \in 1 \in 2$, con $0 \in 2$. L'ordine è $0 < 1 < 2$.
3. L'insieme $\omega$ dei numeri naturali è un ordinale. È transitivo, e su di esso $m \in n$ vale esattamente quando $m < n$ nell'ordine di $\mathbb{N}$, per quanto dimostrato nel Capitolo 2. Quindi $\in$ è un buon ordinamento di $\omega$ per il principio del buon ordinamento (@thm:well-ordering).
4. L'insieme $\omega + 1 = \omega \cup \{\omega\} = \{0, 1, 2, \dots, \omega\}$ è un ordinale. Il suo ordine è una copia di $\mathbb{N}$ con un punto in più, $\omega$, dopo tutti gli altri: l'ordine di $\mathbb{N} \cup \{\infty\}$.
5. L'insieme $\{1\} = \{\{0\}\}$ non è un ordinale, poiché non è transitivo. L'insieme $\{0, 2\}$ non è transitivo neppure: $1 \in 2$ e $1 \notin \{0, 2\}$.
:::

La @fig:wo-von-neumann disegna i primi ordinali, con la relazione $\in$ come archi.

::: figure fig:wo-von-neumann {fig=f3-wo-von-neumann width=0.95}
Gli ordinali da $0$ a $4$ e $\omega$. Un arco da un punto a un punto alla sua sinistra significa «è un elemento di». Ogni ordinale è unito a tutti gli ordinali che lo precedono, e a nient'altro: è l'insieme degli ordinali più piccoli.
:::

La definizione non ha una clausola che dica «$\alpha$ non ha un elemento $x$ con $x \in x$». Non ne ha bisogno. La relazione $\in$ su $\alpha$ è un ordine stretto, quindi è irreflessiva su $\alpha$: nessun $x \in \alpha$ ha $x \in x$. Inoltre $\alpha \notin \alpha$, perché se $\alpha \in \alpha$, allora $\alpha$ sarebbe un elemento $x$ di $\alpha$ con $x \in x$. Quindi la definizione dà senza altro lavoro questa parte della fondazione.

## Gli elementi di un ordinale

::: proposition prop:wo-ordinal-elements (Elementi degli ordinali)
Sia $\alpha$ un ordinale.

1. Ogni elemento $\beta$ di $\alpha$ è un ordinale, e $\beta = \alpha_\beta$, il segmento di $\alpha$ sotto $\beta$.
2. Se $\beta$ è un ordinale e $\beta \cong \alpha$, allora $\beta = \alpha$.
:::

::: proof
1. Sia $\beta \in \alpha$. Poiché $\alpha$ è transitivo, $\beta \subseteq \alpha$. Il segmento sotto $\beta$ è $\alpha_\beta = \{x \in \alpha : x \in \beta\} = \beta \cap \alpha = \beta$. Quindi $\beta$ è ben ordinato da $\in$, come sottoinsieme di $\alpha$. Resta da vedere che $\beta$ è transitivo. Sia $z \in y$ e $y \in \beta$. Allora $y \in \alpha$, e $z \in \alpha$, poiché $\alpha$ è transitivo. Ora $z \in y$ e $y \in \beta$ sono relazioni tra elementi di $\alpha$, e $\in$ è una relazione transitiva su $\alpha$. Quindi $z \in \beta$.
2. Sia $f : \alpha \to \beta$ un isomorfismo. L'insieme $S = \{x \in \alpha : f(x) \ne x\}$ è un sottoinsieme di $\alpha$. Se non è vuoto, sia $x$ il suo elemento minimo. Allora $f(y) = y$ per ogni $y \in x$. Poiché $f$ è un isomorfismo, gli elementi di $\beta$ sotto $f(x)$ sono le immagini degli elementi di $\alpha$ sotto $x$. Per il punto 1, applicato ad $\alpha$ e a $\beta$,
$$ f(x) = \beta_{f(x)} = \{f(y) : y \in x\} = \{y : y \in x\} = x , $$
che è falso. Quindi $S$ è vuoto, $f$ è l'identità, e $\alpha = \beta$.
:::

::: lean prop:wo-ordinal-elements
:::

Il punto 1 è la forma di von Neumann della definizione: un ordinale è l'insieme degli ordinali che lo precedono, $\alpha = \{\beta : \beta \in \alpha\}$, e ciascuno di questi è il segmento che esso stesso determina. Il punto 2 dice che un tipo di isomorfismo di buoni ordinamenti contiene al più un ordinale. La @sec:wo-order-types mostra che ne contiene esattamente uno.

## Due ordinali qualsiasi sono confrontabili

::: proposition prop:wo-ordinal-trichotomy (Gli ordinali sono linearmente ordinati)
Per ordinali $\alpha$ e $\beta$ vale esattamente una tra $\alpha \in \beta$, $\alpha = \beta$ e $\beta \in \alpha$. Inoltre $\alpha \in \beta$ vale esattamente quando $\alpha \subsetneq \beta$.
:::

::: proof
Per il @thm:wo-comparison, $\alpha \cong \beta$, oppure $\alpha \cong \beta_\gamma$ per un certo $\gamma \in \beta$, oppure $\alpha_\delta \cong \beta$ per un certo $\delta \in \alpha$. Per la @prop:wo-ordinal-elements, $\beta_\gamma = \gamma$ è un ordinale, quindi nel secondo caso $\alpha = \gamma \in \beta$, per il punto 2 della stessa proposizione. Allo stesso modo, il primo caso dà $\alpha = \beta$ e il terzo dà $\beta \in \alpha$. Ne vale al più una: $\alpha \in \alpha$ è falso, e $\alpha \in \beta \in \alpha$ darebbe $\alpha \in \alpha$ per transitività di $\alpha$.

Se $\alpha \in \beta$, allora $\alpha \subseteq \beta$ poiché $\beta$ è transitivo, e $\alpha \ne \beta$. Viceversa, se $\alpha \subsetneq \beta$, allora $\alpha = \beta$ è falso, e $\beta \in \alpha$ darebbe $\beta \in \beta$, poiché $\alpha \subseteq \beta$. Quindi $\alpha \in \beta$.
:::

::: lean prop:wo-ordinal-trichotomy
:::

Quindi l'ordine $<$ sugli ordinali è $\in$, e $\le$ è $\subseteq$. Puoi leggere $\alpha \le \beta$ in tre modi: $\alpha$ viene prima di $\beta$ o coincide con $\beta$, $\alpha$ è una parte di $\beta$, e il buon ordinamento $\alpha$ è isomorfo a un segmento iniziale di $\beta$ oppure a $\beta$.

## Insiemi di ordinali

::: proposition prop:wo-sup (Insiemi di ordinali)
1. Ogni insieme non vuoto $S$ di ordinali ha un elemento minimo, cioè $\bigcap S$.
2. Un insieme transitivo di ordinali è un ordinale.
3. Per ogni insieme $S$ di ordinali, $\bigcup S$ è un ordinale, ed è l'estremo superiore di $S$: l'ordinale minimo $\gamma$ tale che $\alpha \le \gamma$ per ogni $\alpha \in S$.
:::

::: proof
1. Prendiamo $\alpha \in S$. Se $\alpha \cap S$ è vuoto, allora nessun elemento di $S$ è sotto $\alpha$, e $\alpha$ è l'elemento minimo di $S$ per la @prop:wo-ordinal-trichotomy. In caso contrario, $\alpha \cap S$ è un sottoinsieme non vuoto di $\alpha$, e ha un elemento minimo $\beta$ nell'ordine di $\alpha$. Allora $\beta$ è l'elemento minimo di $S$: un elemento $\gamma \in S$ con $\gamma \in \beta$ appartiene ad $\alpha$, poiché $\alpha$ è transitivo, quindi è in $\alpha \cap S$ sotto $\beta$. L'elemento minimo $\mu$ è un sottoinsieme di ogni elemento di $S$, quindi $\mu \subseteq \bigcap S$, e $\bigcap S \subseteq \mu$ poiché $\mu \in S$.
2. Sia $T$ un insieme transitivo di ordinali. Per la @prop:wo-ordinal-trichotomy la relazione $\in$ è un ordine lineare stretto su $T$: è irreflessiva, transitiva poiché gli elementi di $T$ sono insiemi transitivi, e due elementi qualsiasi sono confrontabili. Per il punto 1 ogni sottoinsieme non vuoto di $T$ ha un elemento minimo. Quindi $T$ è un ordinale.
3. L'insieme $\bigcup S$ è un insieme di ordinali, per la @prop:wo-ordinal-elements. È transitivo: se $y \in x \in \bigcup S$, allora $x \in \alpha$ per un certo $\alpha \in S$, e $y \in \alpha$ poiché $\alpha$ è transitivo. Per il punto 2 è un ordinale. Ogni $\alpha \in S$ ha $\alpha \subseteq \bigcup S$, quindi $\alpha \le \bigcup S$. Se $\alpha \le \gamma$ per ogni $\alpha \in S$, allora $\alpha \subseteq \gamma$ per ogni $\alpha$, quindi $\bigcup S \subseteq \gamma$, cioè $\bigcup S \le \gamma$.
:::

::: lean prop:wo-sup
:::

Scriviamo $\sup S$ per $\bigcup S$, l'estremo superiore di $S$. Se $S$ ha un elemento massimo, $\sup S$ è quell'elemento. Per esempio $\sup \{2, 5, 3\} = 2 \cup 5 \cup 3 = 5$. Altrimenti $\sup S$ è un ordinale nuovo: $\sup \{0, 2, 4, 6, \dots\} = \omega$, che non è nell'insieme.

L'assioma di unione (@def:zfc-union) fa di $\bigcup S$ un insieme. Il punto 3 richiede che $S$ sia un insieme. Le sezioni seguenti mostrano che questa richiesta non si può togliere: gli ordinali non formano un insieme, e il «estremo superiore di tutti gli ordinali» non esiste.

::: check chk:wo-ordinals
1. Quali di questi insiemi sono ordinali: $\{0, 1, 3\}$, $\{0, 1, 2, 3\}$, $\{0, \{0\}, \{\{0\}\}\}$, $\omega \setminus \{0\}$?
2. Quanto valgono $\sup \{1, 4\}$, $\sup \omega$ e $\sup (\omega + 1)$?
3. Dimostra che $\alpha \cap \beta$ è un ordinale per ordinali $\alpha$ e $\beta$, e di' quale.
:::
