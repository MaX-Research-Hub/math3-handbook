---
title: Componenti
source: content/N3-real-analysis/06-connectedness/04-mcon-components.md
source_hash: "4f0978e5"
translator: agent
reviewed_by: ""
---

Uno spazio con una separazione si spezza in pezzi. Questa sezione trova i pezzi connessi massimali, e poi una loro versione più grossolana, che un programma può calcolare.

## Componenti e loro proprietà

::: definition def:mcon-component (Componente)
Sia $X$ uno spazio metrico e sia $x \in X$. La **componente** di $x$ è l'unione $C(x)$ di tutti i sottoinsiemi connessi di $X$ che contengono $x$.
:::

::: lean def:mcon-component
:::

::: theorem thm:mcon-components (Componenti)
Sia $X$ uno spazio metrico.

1. Ogni componente $C(x)$ è connessa, e ogni insieme connesso che contiene $x$ è contenuto in $C(x)$.
2. Due componenti sono uguali o disgiunte, quindi le componenti formano una partizione di $X$.
3. Ogni sottoinsieme connesso di $X$ è contenuto in una componente.
4. Ogni componente è chiusa. Se le componenti sono in numero finito, ognuna di esse è anche aperta.
:::

::: proof
*Punto 1.* L'insieme $\{ x \}$ è connesso, quindi $C(x)$ è un'unione di insiemi connessi con il punto comune $x$. È connessa per la @prop:mcon-unions. La seconda affermazione è la definizione.

*Punto 2.* Supponiamo che $z \in C(x) \cap C(y)$. Per la @prop:mcon-unions l'insieme $C(x) \cup C(y)$ è connesso. Contiene $x$, quindi è contenuto in $C(x)$ per il punto 1, e $C(y) \subseteq C(x)$. Allo stesso modo $C(x) \subseteq C(y)$. Ogni punto $x$ appartiene alla propria componente, quindi le componenti coprono $X$.

*Punto 3.* Un insieme connesso $A$ che contiene un punto $x$ è contenuto in $C(x)$ per il punto 1.

*Punto 4.* La chiusura di $C(x)$ è connessa per la @prop:mcon-closure, e contiene $x$. Quindi è contenuta in $C(x)$, e $C(x)$ è chiusa. Se le componenti sono in numero finito, il complementare di una di esse è l'unione delle altre. È un'unione finita di insiemi chiusi, quindi è chiuso. Dunque la componente è aperta.
:::

::: lean thm:mcon-components
:::

La @fig:mcon-components mostra un insieme con tre componenti.

::: figure fig:mcon-components {fig=n3-mcon-components width=0.75}
Un insieme con tre componenti: una regione $C_1$, una circonferenza $C_2$ e un segmento $C_3$. Ognuna è un insieme connesso, e nessun sottoinsieme connesso dell'insieme incontra due di esse.
:::

Uno spazio è connesso esattamente quando ha al massimo una componente. Le componenti sono le classi della relazione «un insieme connesso contiene sia $x$ sia $y$». Per i punti 1 e 2, questa relazione è una relazione di equivalenza.

::: example ex:mcon-open-line (Gli insiemi aperti della retta)
Sia $U \subseteq \mathbb{R}$ aperto. La componente $C(x)$ di un punto $x \in U$ è connessa, quindi è un intervallo per il @thm:mcon-intervals. È aperta: per $y \in C(x)$ esiste un $r > 0$ con $(y - r, y + r) \subseteq U$, e questo intervallo incontra $C(x)$, quindi è contenuto in $C(x)$ per la @prop:mcon-unions e il punto 1. Dunque $U$ è un'unione disgiunta di intervalli aperti. Ognuno di essi contiene un numero razionale, e intervalli diversi contengono razionali diversi. Quindi gli intervalli sono una quantità numerabile.
:::

L'ultima parte del @thm:mcon-components richiede un numero finito di componenti. Nell'esempio seguente ogni componente è un punto, e nessun punto è un insieme aperto.

## Spazi totalmente disconnessi

::: definition def:mcon-totally-disconnected (Spazio totalmente disconnesso)
Uno spazio metrico è **totalmente disconnesso** quando ciascuna delle sue componenti è un singolo punto.
:::

::: lean def:mcon-totally-disconnected
:::

Equivalentemente, nessun sottoinsieme connesso ha due o più punti. Un sottoinsieme connesso $A$ di un sottospazio $Y \subseteq X$ è connesso come sottoinsieme di $X$, poiché ha la stessa metrica. Usiamo questo fatto negli esempi.

::: example ex:mcon-totally-disconnected (Spazi totalmente disconnessi)
1. Lo spazio $\mathbb{Q}$ è totalmente disconnesso. Un insieme connesso $A \subseteq \mathbb{Q}$ è un sottoinsieme connesso di $\mathbb{R}$, quindi è un intervallo. Se avesse due punti $x < y$, conterrebbe i numeri irrazionali compresi tra essi.
2. L'insieme di Cantor $C$ è totalmente disconnesso. Un sottoinsieme connesso di $C$ è un intervallo, e $C$ non contiene alcun intervallo di lunghezza positiva per il @thm:cpt-cantor-set.
3. Uno spazio con un'ultrametrica, come $\mathbb{Q}_p$ della @def:cmpl-p-adic-numbers, è totalmente disconnesso. Sia $A$ un insieme che contiene due punti $x \ne y$, e sia $r = d(x, y)$. Per il @thm:ms-ultrametric-balls ogni punto della palla aperta $B = B(x, r)$ è un suo centro. Quindi due palle di questo tipo sono uguali o disgiunte, e il complementare di $B$ è un'unione di palle aperte di raggio $r$. Dunque $B$ è aperto e chiuso, e contiene $x$ ma non $y$. Quindi $(A \cap B, A \setminus B)$ è una separazione di $A$.
4. Uno spazio con la metrica discreta è totalmente disconnesso, per l'@ex:mcon-not-connected.
:::

In $\mathbb{Q}$ e nell'insieme di Cantor le componenti non sono aperte. Quindi uno spazio totalmente disconnesso può avere punti che non sono isolati. L'insieme di Cantor è compatto, non ha punti isolati ed è totalmente disconnesso. Un teorema di Brouwer dice che ogni spazio metrico compatto non vuoto con queste tre proprietà è omeomorfo all'insieme di Cantor. Questo libro non lo dimostra.

## Catene di passi piccoli

Un secondo modo di dividere uno spazio consideriamo quanto sono distanti i suoi pezzi.

::: definition def:mcon-epsilon-chain (ε-catena)
Sia $\varepsilon > 0$. Una **ε-catena** da $x$ a $y$ in uno spazio metrico $X$ è un elenco finito di punti $x = x_0, x_1, \dots, x_m = y$ di $X$ con $d(x_{k-1}, x_k) < \varepsilon$ per $k = 1, \dots, m$.
:::

Scriviamo $x \sim_\varepsilon y$ quando una ε-catena unisce $x$ a $y$. Questa è una relazione di equivalenza: si può invertire una catena, e si possono mettere due catene una dopo l'altra. Le sue classi sono le [ε-componenti]{.idx} di $X$.

::: proposition prop:mcon-epsilon-chain (Catene in uno spazio connesso)
Sia $\varepsilon > 0$. Ogni ε-componente di uno spazio metrico $X$ è aperta e chiusa. Se $X$ è connesso, allora una ε-catena unisce due suoi punti qualsiasi.
:::

::: proof
Sia $E$ l'ε-componente di $x$. Se $y \in E$ e $d(y, z) < \varepsilon$, allora una catena da $x$ a $y$ seguita da $z$ è una catena da $x$ a $z$. Quindi $B(y, \varepsilon) \subseteq E$, e $E$ è aperta. Il complementare di $E$ è l'unione delle altre ε-componenti, quindi è aperto, e $E$ è chiusa. Se $X$ è connesso, allora $E = X$ per la @prop:mcon-two-values.
:::

Ogni componente è connessa per il punto 1 del @thm:mcon-components, quindi per la proposizione è contenuta in una ε-componente. Il viceversa della proposizione non vale. Due punti qualsiasi di $\mathbb{Q}$ sono uniti da una ε-catena per ogni $\varepsilon$, con passi di lunghezza razionale minore di $\varepsilon$, ma $\mathbb{Q}$ non è connesso. Per gli spazi compatti il viceversa vale (@exr:mcon-epsilon-chains).

Un programma può calcolare le ε-componenti di un insieme finito di punti. L'insieme è un grafo in cui due punti sono vicini quando la loro distanza è minore di $\varepsilon$, e le ε-componenti sono le parti connesse di questo grafo. Una foresta union-find tiene le classi trovate finora. Ogni classe è un albero, e la sua radice la rappresenta.

::: algorithm alg:mcon-epsilon-chains (Le ε-componenti di un insieme finito)
1. dati i punti $p_1, \dots, p_n$ di uno spazio metrico e $\varepsilon > 0$
2. crea $n$ classi $\{ p_1 \}, \dots, \{ p_n \}$, e poni $c = n$
3. per ogni coppia $i < j$
4. | se $d(p_i, p_j) < \varepsilon$ e $p_i$, $p_j$ stanno in classi diverse
5. | | unisci le due classi, e diminuisci $c$ di $1$
6. restituisci le classi e il loro numero $c$
:::

Dopo aver esaminato tutte le coppie, due punti condividono una classe esattamente quando una catena di vicini li unisce, quindi le classi sono le ε-componenti. Il programma Go esamina le coppie nel modo seguente. La chiamata `f.union(i, j)` unisce le classi di $i$ e $j$, e segnala se erano diverse.

```go file=examples/N3/components/components.go region=chains
for j := i + 1; j < len(pts); j++ {
    if Dist(pts[i], pts[j]) < eps && f.union(i, j) {
        count-- // two ε-components merge into one
    }
}
```

Il programma controlla tutte le coppie, quindi il suo lavoro cresce come $n^2$. Per punti della retta in ordine crescente basta confrontare i vicini, e i test verificano che entrambi i metodi concordano su $300$ punti casuali.

I test eseguono anche il programma sui $2^{11}$ estremi degli intervalli dello stadio $10$ della costruzione di Cantor della @sec:cpt-cantor-set. Due intervalli dello stadio $j$ distano almeno $3^{-j}$. Quindi per $3^{-(j+1)} < \varepsilon \le 3^{-j}$ con $j < 10$, i vuoti di lunghezza $3^{-j}$ o maggiore restano aperti, quelli più piccoli si chiudono, e ci sono $2^j$ ε-componenti. Per $\varepsilon \to 0$ il numero cresce senza limite, il che è in accordo con il fatto che l'insieme di Cantor è totalmente disconnesso. L'@exr:mcon-epsilon-components-compute applica il programma a campioni di altri insiemi.

::: check chk:mcon-components
1. Trova le componenti di $\{ x \in \mathbb{R} : \sin x \ne 0 \}$.
2. Quali sono le componenti di $\mathbb{Z}$? Di $\mathbb{R} \setminus \mathbb{Z}$?
3. Trova le ε-componenti di $\{ 0, 1, 3, 7 \} \subseteq \mathbb{R}$ per $\varepsilon = 1.5$, $2.5$ e $5$.
:::
