---
title: Insiemi rari e magri
source: content/N3-real-analysis/09-baire/01-baire-meagre.md
source_hash: "59d5c5e6"
translator: agent
reviewed_by: ""
---

Ci sono diversi modi per dire che un insieme di numeri reali è piccolo. Un insieme finito è piccolo, e un insieme numerabile è piccolo nel senso di N1, poiché i reali sono non numerabili (@thm:reals-uncountable). Questo capitolo usa un terzo senso, che dipende solo dagli insiemi aperti. Un insieme è piccolo in questo senso quando è raro ovunque: ogni palla contiene una palla più piccola che non incontra l'insieme.

## Insiemi rari

Usiamo l'interno e la chiusura del Capitolo 2 (@def:mtop-interior, @def:mtop-closure). Un insieme denso ha tutto lo spazio come chiusura (@def:mtop-dense). L'opposto è un insieme la cui chiusura non contiene alcuna palla.

::: definition def:baire-nowhere-dense (Insieme raro)
Sia $X$ uno spazio metrico. Un insieme $A \subseteq X$ è un **insieme raro** di $X$, oppure è **raro** in $X$, quando la sua chiusura ha interno vuoto: $\operatorname{int} \overline{A} = \varnothing$.
:::

::: lean def:baire-nowhere-dense
:::

In inglese si dice «nowhere dense», cioè denso in nessuna palla. Se $A$ fosse denso in una palla $B(x, r)$, ogni punto della palla starebbe in $\overline{A}$, e la palla starebbe nell'interno di $\overline{A}$. Il risultato seguente dà la forma della definizione che le dimostrazioni di questo capitolo usano.

::: proposition prop:baire-nowhere-dense-balls (Insiemi rari tramite palle)
Siano $A$ e $A'$ sottoinsiemi di uno spazio metrico $X$.

1. L'insieme $A$ è raro esattamente quando ogni insieme aperto non vuoto $U$ di $X$ contiene un insieme aperto non vuoto $V$ con $V \cap A = \varnothing$.
2. L'insieme $A$ è raro esattamente quando l'insieme aperto $X \setminus \overline{A}$ è denso in $X$.
3. Se $A$ e $A'$ sono rari, allora $A \cup A'$ e ogni sottoinsieme di $A$ sono rari.
:::

::: proof
1. Sia $\operatorname{int} \overline{A} = \varnothing$, e sia $U$ aperto e non vuoto. Allora $U \not\subseteq \overline{A}$, altrimenti $U \subseteq \operatorname{int} \overline{A}$. Quindi $V = U \setminus \overline{A}$ è non vuoto. È aperto, come intersezione di $U$ con l'aperto $X \setminus \overline{A}$, e non incontra $A$. Viceversa, supponiamo che $U = \operatorname{int} \overline{A}$ sia non vuoto, e sia $V \subseteq U$ aperto e non vuoto. Un punto $x \in V$ sta in $\overline{A}$, e l'aperto $V$ contiene una palla attorno a $x$, quindi $V$ incontra $A$. Dunque nessun $V$ di questo tipo è disgiunto da $A$.
2. Un insieme $D$ è denso esattamente quando ogni aperto non vuoto lo incontra. L'insieme $X \setminus \overline{A}$ incontra ogni aperto non vuoto $U$ esattamente quando nessun $U$ di questo tipo sta in $\overline{A}$, cioè quando $\operatorname{int} \overline{A} = \varnothing$.
3. Sia $U$ aperto e non vuoto. Per il punto 1 esiste un aperto non vuoto $V \subseteq U$ che non incontra $A$, e poi un aperto non vuoto $V' \subseteq V$ che non incontra $A'$. Quindi $V'$ non incontra $A \cup A'$. Un insieme che non incontra $A$ non incontra nemmeno i suoi sottoinsiemi.
:::

::: lean prop:baire-nowhere-dense-balls
:::

Per induzione, un'unione finita di insiemi rari è un insieme raro. Un'unione numerabile può non esserlo, come mostrano i razionali qui sotto.

::: example ex:baire-nowhere-dense (Insiemi rari)
1. In $\mathbb{R}$ l'insieme $\mathbb{Z}$ è chiuso, e non contiene alcun intervallo. Quindi è raro. Lo stesso vale per ogni insieme finito.
2. Una retta in $\mathbb{R}^2$ è chiusa e non contiene alcun disco, quindi è rara in $\mathbb{R}^2$. Come sottoinsieme di $\mathbb{R}$ la retta non è rara, quindi la nozione dipende dallo spazio.
3. L'insieme $A = \{ 1/n : n \ge 1 \}$ non è chiuso in $\mathbb{R}$, e $\overline{A} = A \cup \{0\}$. Questa chiusura non contiene alcun intervallo, quindi $A$ è raro.
4. L'insieme di Cantor $C$ è raro in $\mathbb{R}$. È chiuso, e sta nell'insieme $C_n$ della @def:cpt-cantor-set, un'unione di $2^n$ intervalli di lunghezza $3^{-n}$. Quindi, per ogni $n$, $C$ non contiene alcun intervallo di lunghezza maggiore di $3^{-n}$, cioè non contiene alcun intervallo.
5. L'insieme $\mathbb{Q}$ ha interno vuoto in $\mathbb{R}$, ma non è raro, poiché $\overline{\mathbb{Q}} = \mathbb{R}$. Un interno vuoto non basta: la chiusura deve avere interno vuoto.
6. Un singolo punto $\{x\}$ di uno spazio metrico è chiuso, e il suo interno è $\{x\}$ oppure $\varnothing$. Quindi $\{x\}$ è raro esattamente quando $x$ non è un punto isolato dello spazio (@def:mtop-isolated-point).
:::

Nella @fig:baire-cantor-nowhere-dense la palla $B(\tfrac14, 0.06)$ attorno al punto $\tfrac14 = 0.0202\ldots_3$ dell'insieme di Cantor contiene il buco $(\tfrac{7}{27}, \tfrac{8}{27})$, un intervallo aperto che non incontra $C$. Questo è il punto 1 della @prop:baire-nowhere-dense-balls in azione. Ogni palla attorno a un punto di $C$ contiene un buco di questo tipo.

::: figure fig:baire-cantor-nowhere-dense {fig=n3-baire-cantor-nowhere-dense width=0.8}
In alto: il quinto stadio dell'insieme di Cantor su $[0, 1]$, e la palla $B(\tfrac14, 0.06)$ attorno al punto $\tfrac14$ dell'insieme (chiara). In basso: la finestra $[0.17, 0.33]$, ingrandita. Il buco $(\tfrac{7}{27}, \tfrac{8}{27})$ del terzo stadio (scuro) sta dentro la palla e non incontra l'insieme di Cantor.
:::

## Insiemi magri e residuali

I razionali formano un'unione numerabile di punti, e ogni punto è raro in $\mathbb{R}$.

::: definition def:baire-meagre (Insieme magro)
Sia $X$ uno spazio metrico. Un insieme $M \subseteq X$ è un **insieme magro** di $X$, oppure è **magro** in $X$, quando è un'unione numerabile $M = \bigcup_{n \ge 1} A_n$ di insiemi rari $A_n$ di $X$.
:::

::: lean def:baire-meagre
:::

Un sottoinsieme di un insieme magro è magro, per il punto 3 della @prop:baire-nowhere-dense-balls. Un'unione numerabile di insiemi magri è magra, poiché un'unione numerabile di famiglie numerabili è una famiglia numerabile.

::: example ex:baire-meagre (Insiemi magri)
1. Ogni sottoinsieme numerabile di $\mathbb{R}$ è magro in $\mathbb{R}$, poiché ogni punto è raro. In particolare $\mathbb{Q}$ è magro in $\mathbb{R}$, e lo è anche l'insieme dei numeri algebrici.
2. L'insieme di Cantor è magro in $\mathbb{R}$, come insieme raro, benché sia non numerabile (@thm:cpt-cantor-set). Quindi un insieme magro può non essere numerabile.
3. L'insieme $\mathbb{Q}$ è magro in se stesso. Ogni punto $q$ è raro in $\mathbb{Q}$, poiché ogni palla di $\mathbb{Q}$ attorno a $q$ contiene altri razionali.
4. L'insieme $\mathbb{Z}$ non è magro in se stesso. Ogni punto di $\mathbb{Z}$ è isolato, quindi ogni sottoinsieme non vuoto $A$ di $\mathbb{Z}$ contiene un aperto $\{n\}$, e $A$ non è raro. L'unico sottoinsieme raro di $\mathbb{Z}$ è $\varnothing$.
:::

Il complementare di un insieme piccolo è un insieme grande.

::: definition def:baire-residual (Insieme residuale)
Sia $X$ uno spazio metrico. Un insieme $R \subseteq X$ è un **insieme residuale** di $X$, oppure è **residuale** in $X$, quando il suo complementare $X \setminus R$ è magro in $X$.
:::

::: lean def:baire-residual
:::

Alcuni libri chiamano un insieme residuale «comeager». Gli irrazionali formano un insieme residuale di $\mathbb{R}$, poiché il loro complementare $\mathbb{Q}$ è magro. Un'intersezione numerabile di insiemi residuali è residuale, e un insieme che contiene un insieme residuale è residuale. Gli insiemi residuali hanno una descrizione tramite insiemi aperti densi.

::: proposition prop:baire-residual-dense-open (Insiemi residuali tramite aperti densi)
Un insieme $R$ di uno spazio metrico $X$ è residuale esattamente quando contiene l'intersezione $\bigcap_{n} U_n$ di una quantità numerabile di aperti densi $U_n$ di $X$.
:::

::: proof
Sia $X \setminus R = \bigcup_n A_n$ con ogni $A_n$ raro. Gli insiemi $U_n = X \setminus \overline{A_n}$ sono aperti e densi per il punto 2 della @prop:baire-nowhere-dense-balls, e
$$ \bigcap_n U_n = X \setminus \bigcup_n \overline{A_n} \subseteq X \setminus \bigcup_n A_n = R . $$
Viceversa, sia $\bigcap_n U_n \subseteq R$ con ogni $U_n$ aperto e denso. L'insieme $F_n = X \setminus U_n$ è chiuso. Un aperto non vuoto contenuto in $F_n$ non incontrerebbe l'insieme denso $U_n$, quindi $F_n$ ha interno vuoto, ed è raro, poiché coincide con la sua chiusura. Allora $X \setminus R \subseteq \bigcup_n F_n$, un insieme magro, quindi $X \setminus R$ è magro.
:::

::: lean prop:baire-residual-dense-open
:::

## Insiemi G-delta e F-sigma

Le intersezioni della @prop:baire-residual-dense-open hanno un nome. Un'unione di aperti è aperta, e un'intersezione finita di aperti è aperta, ma un'intersezione numerabile può non esserlo: gli intervalli $(-\tfrac1n, \tfrac1n)$ hanno intersezione $\{0\}$.

::: definition def:baire-g-delta (Insieme G-delta)
Un insieme di uno spazio metrico $X$ è un **insieme G-delta**, scritto $G_\delta$, quando è l'intersezione di una quantità numerabile di aperti di $X$.
:::

::: lean def:baire-g-delta
:::

::: definition def:baire-f-sigma (Insieme F-sigma)
Un insieme di uno spazio metrico $X$ è un **insieme F-sigma**, scritto $F_\sigma$, quando è l'unione di una quantità numerabile di chiusi di $X$.
:::

::: lean def:baire-f-sigma
:::

Per le regole di de Morgan, un insieme è $G_\delta$ esattamente quando il suo complementare è $F_\sigma$.

::: example ex:baire-g-delta (Insiemi G-delta e F-sigma)
1. Ogni aperto è $G_\delta$, e ogni chiuso è $F_\sigma$.
2. Ogni chiuso $A$ di uno spazio metrico è $G_\delta$, poiché $A = \bigcap_n \{ x : d(x, A) < 1/n \}$ per il punto 2 del @cor:mcont-closed-sets. Quindi ogni aperto è $F_\sigma$.
3. L'intervallo $[0, 1)$ è sia $G_\delta$ sia $F_\sigma$: $[0, 1) = \bigcap_n (-\tfrac1n, 1) = \bigcup_n [0, 1 - \tfrac1n]$.
4. L'insieme $\mathbb{Q}$ è $F_\sigma$ in $\mathbb{R}$, come unione dei chiusi $\{q\}$. Quindi gli irrazionali formano un insieme $G_\delta$, l'intersezione degli aperti $\mathbb{R} \setminus \{q\}$ al variare di $q \in \mathbb{Q}$.
:::

Un insieme $G_\delta$ denso $G = \bigcap_n U_n$ è residuale in ogni spazio metrico. Ogni $U_n$ contiene $G$, quindi è denso, e si applica la @prop:baire-residual-dense-open. Che $\mathbb{Q}$ non sia un insieme $G_\delta$ di $\mathbb{R}$ si dimostra nella @sec:baire-first-uses, e serve il teorema della sezione seguente.

::: check chk:baire-meagre
1. L'insieme $\{ m + 1/n : m \in \mathbb{Z}, \ n \ge 1 \}$ è raro in $\mathbb{R}$?
2. L'asse $x$ è raro in $\mathbb{R}^2$? È magro in $\mathbb{R}^2$?
3. Scrivi l'intervallo aperto $(0, 1)$ come insieme $F_\sigma$, e l'intervallo chiuso $[0, 1]$ come insieme $G_\delta$.
:::
