---
title: Disposizioni circolari
source: content/D1-discrete-mathematics/02-permutations-combinations/05-circular-arrangements.md
source_hash: "7c7afec1"
translator: agent
reviewed_by: ""
---

Cinque amici si siedono attorno a un tavolo rotondo. Se due disposizioni differiscono solo per una rotazione dell'intero tavolo, ogni persona ha lo stesso vicino a sinistra e a destra in entrambe, e noi le consideriamo la stessa disposizione. Questa sezione conta queste disposizioni mediante una regola di divisione, e poi mostra dove quella regola smette di funzionare.

## La regola di divisione

Le sezioni precedenti hanno diviso per $k!$ per i sottoinsiemi e per $k_1! \cdots k_m!$ per gli anagrammi. In entrambi i casi un insieme di oggetti semplici si è suddiviso in classi della stessa dimensione. La regola seguente enuncia questo una volta per tutte.

::: proposition prop:sel-division-rule (La regola di divisione)
Sia $X$ un insieme finito e sia $\sim$ una [[equivalence-relation|relazione di equivalenza]] su $X$ le cui [[equivalence-class|classi di equivalenza]] hanno tutte esattamente $d \ge 1$ elementi. Allora il numero delle classi è $\lvert X \rvert / d$.
:::

::: proof
Sia $Y$ l'insieme delle classi e sia $R \subseteq X \times Y$ l'insieme delle coppie $(x, C)$ con $x \in C$. Ogni $x$ appartiene a esattamente una classe, quindi $\lvert R \rvert = \lvert X \rvert$. Ogni classe $C$ ha $d$ elementi, quindi $\lvert R \rvert = d \lvert Y \rvert$ per il @thm:double-counting. Quindi $\lvert Y \rvert = \lvert X \rvert / d$.
:::

::: lean prop:sel-division-rule
:::

Per i sottoinsiemi, $X$ è l'insieme delle disposizioni di $k$ elementi e due disposizioni sono equivalenti quando hanno le stesse lettere; ogni classe ha $k!$ elementi. Per BOOK, $X$ è l'insieme delle 24 disposizioni contrassegnate e ogni classe ne ha 2. Il punto difficile in ogni applicazione è la dimostrazione che tutte le classi hanno la stessa dimensione.

## Disposizioni attorno a un tavolo rotondo

Numeriamo i posti di un tavolo rotondo $0, 1, \dots, n - 1$ in senso orario. Una disposizione di $n$ persone è una biiezione dalle persone ai posti, quindi ci sono $n!$ disposizioni. Ruotare il tavolo di una posizione sposta la persona nel posto $i$ nel posto $i + 1$, e la persona nel posto $n - 1$ nel posto 0. Due disposizioni sono equivalenti quando un certo numero di rotazioni trasforma una nell'altra. Questa è una relazione di equivalenza: zero rotazioni mostra che è riflessiva, $n - r$ rotazioni annullano $r$ rotazioni, e le rotazioni si sommano. La @fig:round-table mostra le quattro rotazioni di una disposizione di 4 persone.

::: figure fig:round-table {fig=d1-round-table width=0.9}
Le quattro rotazioni di una disposizione di A, B, C, D attorno a un tavolo rotondo. Come parole sono le quattro parole diverse ABCD, BCDA, CDAB, DABC, ma al tavolo ogni persona ha gli stessi vicini in tutte e quattro. Quindi le $4! = 24$ disposizioni si riducono a $24 / 4 = 6$ disposizioni circolari.
:::

::: proposition prop:sel-round-table (Tavolo rotondo)
Per $n \ge 1$, $n$ persone possono sedersi attorno a un tavolo rotondo in $(n - 1)!$ modi, quando due disposizioni che differiscono per una rotazione contano come la stessa.
:::

::: proof
Fissa una disposizione $s$. Le sue $n$ rotazioni di $0, 1, \dots, n - 1$ posizioni sono disposizioni diverse, poiché collocano una persona fissa in $n$ posti diversi. Ruotare $n$ volte equivale a non ruotare, quindi non ci sono altre rotazioni, e la classe di $s$ ha esattamente $n$ elementi. Per la @prop:sel-division-rule ci sono $n! / n = (n - 1)!$ classi.
:::

::: lean prop:sel-round-table
:::

Una seconda dimostrazione fa sedere prima una persona fissa. Poiché le rotazioni non contano, possiamo ruotare il tavolo in modo che questa persona si sieda nel posto 0. Le altre $n - 1$ persone riempiono gli altri posti in $(n - 1)!$ modi, e riempimenti diversi non sono rotazioni l'uno dell'altro.

::: example ex:sel-dinner (Un tavolo da pranzo)
Sei ospiti si siedono attorno a un tavolo rotondo in $5! = 120$ modi. Se anche le disposizioni che sono immagini speculari contano come la stessa, dato che ogni persona ha allora gli stessi due vicini, ogni classe raddoppia in dimensione. Per $n \ge 3$ una disposizione e la sua immagine speculare non sono mai rotazioni l'una dell'altra, quindi ci sono $120 / 2 = 60$ disposizioni. Se due degli ospiti devono sedersi insieme, uniscili in un unico blocco: 5 blocchi si dispongono in $4! = 24$ modi, e le due persone nel blocco possono scambiarsi, per un totale di $48$ disposizioni.
:::

## Collane: dove la divisione non funziona

Una collana con $n$ perline, ciascuna di uno di $k$ colori, è una parola di lunghezza $n$ sui $k$ colori, letta in circolo. Due parole danno la stessa collana quando una rotazione trasforma una nell'altra. Per esempio 0011, 0110, 1100 e 1001 sono un'unica collana con due perline nere e due bianche affiancate. Ci sono $k^n$ parole, quindi una regola di divisione darebbe $k^n / n$ collane. La @fig:necklace-rotations verifica questa congettura per $n = 4$ e $k = 2$.

::: figure fig:necklace-rotations {fig=d1-necklace-rotations width=0.95}
Le 16 parole di lunghezza 4 su due colori, raggruppate in collane. Le sei classi hanno dimensioni 1, 4, 4, 2, 4 e 1, quindi $16 / 4$ non è il numero delle collane, che è 6.
:::

Per $n = 4$ e $k = 2$ la congettura è $16 / 4 = 4$, ma la figura mostra 6 collane. La parola 0000 è la stessa dopo ogni rotazione, quindi la sua classe ha 1 elemento. La parola 0101 torna a se stessa dopo 2 rotazioni, quindi la sua classe ha 2 elementi. Le classi non hanno tutte la stessa dimensione, e l'ipotesi della @prop:sel-division-rule non è soddisfatta. Un conteggio delle collane deve gestire le parole fissate da una rotazione. L'@exr:sel-burnside dimostra una formula che lo fa, il lemma di Burnside, mediante il doppio conteggio delle coppie (rotazione, parola fissata).

::: pitfall pit:sel-symmetric-objects (Oggetti con simmetria)
La regola di divisione richiede che ogni classe abbia la stessa dimensione. Le disposizioni di $n$ persone diverse hanno questa proprietà, poiché nessuna rotazione non nulla fissa una disposizione. Le collane con colori ripetuti non ce l'hanno, poiché una rotazione può fissare una parola. Quando gli oggetti possono ripetersi, controlla se alcuni di essi hanno una simmetria prima di dividere.
:::

::: check chk:sel-circular
1. In quanti modi 8 persone possono sedersi attorno a un tavolo rotondo, se le rotazioni contano come la stessa disposizione?
2. Perché la dimostrazione della @prop:sel-round-table non funziona per le parole di lunghezza 4 su due colori?
3. Elenca le collane con 3 perline su 2 colori. Quante sono?
:::
