---
title: Due immagini
source: content/A1-linear-algebra/02-systems/01-two-pictures.md
source_hash: "e1f465f7"
translator: agent
reviewed_by: ""
---

Ecco due equazioni in due incognite:

$$ \begin{aligned} x - 2y &= 1 \\ 3x + 2y &= 11 \end{aligned} $$ {#eq:two-by-two}

Forse hai già risolto a scuola una coppia di questo tipo per sostituzione. La prima equazione dà $x = 1 + 2y$; sostituisci questo valore nella seconda e ottieni $3 + 6y + 2y = 11$, quindi $y = 1$ e poi $x = 3$. La sostituzione funziona con due equazioni, ma con cinque ci si perde nei conti. Prima di costruire un metodo in cui non ci si perde, guardiamo questo piccolo sistema in due modi. Ogni modo è un'immagine, e ogni immagine spiega qualcosa che l'altra nasconde.

## L'immagine per righe

Prendi un'equazione alla volta. Le coppie $(x, y)$ con $x - 2y = 1$ formano una [[line>|retta]] nel piano; $(1, 0)$, $(3, 1)$ e $(5, 2)$ sono tre suoi punti. Le coppie con $3x + 2y = 11$ formano una seconda retta, passante per $(1, 4)$ e $(3, 1)$. Una soluzione del sistema deve soddisfare entrambe le equazioni, quindi è un punto su entrambe le rette. La @fig:row-picture-2d disegna le due rette. Si intersecano in $(3, 1)$, e puoi verificare quel punto in entrambe le equazioni: $3 - 2 = 1$ e $9 + 2 = 11$.

::: figure fig:row-picture-2d {fig=a1-row-picture-2d width=0.55}
L'immagine per righe dell'@eq:two-by-two. Ogni equazione è una retta, e la soluzione $(3, 1)$ è l'unico punto che appartiene a entrambe le rette.
:::

Questo modo di guardare è l'**immagine per righe**. Disegna ogni equazione del sistema a parte, come una retta nel piano o come un [[plane>|piano]] nello spazio, e cerca i punti che appartengono a tutte. È l'immagine dell'algebra scolastica, e funziona bene con due incognite. Con tre incognite bisogna disegnare piani nello spazio, cosa più difficile, e con quattro non si può disegnare nulla.

## L'immagine per colonne

Ora leggiamo lo stesso sistema lungo le colonne invece che lungo le righe. I numeri che moltiplicano $x$ formano un [[vector>|vettore]], quelli che moltiplicano $y$ formano un secondo vettore, e i secondi membri formano un terzo:

$$ x \begin{bmatrix} 1 \\ 3 \end{bmatrix} + y \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$ {#eq:two-by-two-columns}

Questa equazione tra vettori dice lo stesso delle due equazioni dell'@eq:two-by-two. Le sue prime componenti dicono $x - 2y = 1$, e le sue seconde componenti dicono $3x + 2y = 11$. Ma ora la domanda suona diversa: quale [[linear-combination>|combinazione lineare]] dei vettori $\mathbf{a}_1 = (1, 3)$ e $\mathbf{a}_2 = (-2, 2)$ è il vettore $\mathbf{b} = (1, 11)$? La risposta è la stessa coppia di numeri, $x = 3$ e $y = 1$:

$$ 3 \begin{bmatrix} 1 \\ 3 \end{bmatrix} + 1 \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 3 - 2 \\ 9 + 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

La @fig:column-picture-2d disegna questa somma. Tre copie di $\mathbf{a}_1$ e una copia di $\mathbf{a}_2$, poste testa-coda, terminano nel punto $\mathbf{b}$.

::: figure fig:column-picture-2d {fig=a1-column-picture-2d width=0.55}
L'immagine per colonne dello stesso sistema. Le colonne $\mathbf{a}_1$ e $\mathbf{a}_2$ sono vettori, e $3\mathbf{a}_1 + \mathbf{a}_2 = \mathbf{b}$: la soluzione $x = 3$, $y = 1$ dice quante copie di ciascuna colonna sommare.
:::

Questa è l'**immagine per colonne**: le colonne del sistema sono vettori e le incognite sono i pesi. Una soluzione è una scelta di pesi che porta la combinazione delle colonne al secondo membro. Le due immagini mostrano cose diverse. Nell'immagine per righe la soluzione è un punto in cui le rette si incontrano. Nell'immagine per colonne la soluzione è un elenco di pesi, e il punto che si guarda è $\mathbf{b}$. L'immagine per righe spiega perché un sistema può non avere soluzioni oppure avere un'intera retta di soluzioni. L'immagine per colonne trasforma la domanda in una domanda sulle combinazioni di vettori. Dal Capitolo 4 in poi, è questa domanda a guidare il libro. Un sistema si può risolvere esattamente quando $\mathbf{b}$ appartiene allo [[span>|sottospazio generato]] dalle colonne.

## Sistemi lineari e loro matrici

Ora diciamo in generale che cosa è un sistema. Lo schema dell'@eq:two-by-two è: ogni equazione somma numeri moltiplicati per le incognite e pone la somma uguale a un numero.

::: definition def:linear-system (Sistema lineare)
Siano $m$ ed $n$ interi positivi. Un **sistema lineare** di $m$ equazioni nelle $n$ incognite $x_1, \dots, x_n$ è un elenco di equazioni

$$ \begin{aligned} a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n &= b_1 \\ a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n &= b_2 \\ &\;\;\vdots \\ a_{m1}x_1 + a_{m2}x_2 + \dots + a_{mn}x_n &= b_m \end{aligned} $$

dove i coefficienti $a_{ij}$ e i termini noti $b_i$ sono numeri reali dati. Una soluzione del sistema è un vettore $\mathbf{x} = (x_1, \dots, x_n)$ in $\mathbb{R}^n$ che soddisfa tutte le $m$ equazioni. L'[[solution-set|insieme delle soluzioni]] del sistema è l'insieme di tutte le sue soluzioni.
:::

La parola «lineare» dice che cosa può comparire: ogni incognita è moltiplicata per un numero, e i prodotti vengono sommati. Un'equazione come $x^2 + y = 1$ non è lineare, e nemmeno lo sono $xy = 2$ o $\sin x = y$. Il primo indice di $a_{ij}$ indica l'equazione e il secondo indica l'incognita, quindi $a_{23}$ è il coefficiente di $x_3$ nella seconda equazione.

I coefficienti riempiono una tabella con $m$ righe e $n$ colonne, la **matrice dei coefficienti** $A$ del sistema. Il suo elemento nella riga $i$ e nella colonna $j$ è $a_{ij}$. La riga $i$ contiene i coefficienti dell'equazione $i$, e la colonna $j$ contiene i coefficienti dell'incognita $x_j$ in tutte le equazioni. Per l'@eq:two-by-two,

$$ A = \begin{bmatrix} 1 & -2 \\ 3 & 2 \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

Il Capitolo 3 studia le matrici in sé. Qui una matrice è un modo di scrivere un sistema senza riscrivere ogni volta le incognite. L'immagine per colonne ci dice come una matrice deve agire su un vettore. Sia $A$ una matrice con $m$ righe e $n$ colonne $\mathbf{a}_1, \dots, \mathbf{a}_n$, che sono vettori in $\mathbb{R}^m$, e sia $\mathbf{x}$ in $\mathbb{R}^n$. Il **prodotto matrice-vettore** di $A$ e $\mathbf{x}$ è la combinazione delle colonne con le componenti di $\mathbf{x}$ come pesi:

$$ A\mathbf{x} = x_1 \mathbf{a}_1 + x_2 \mathbf{a}_2 + \dots + x_n \mathbf{a}_n. $$ {#eq:matrix-vector}

Il prodotto è un vettore in $\mathbb{R}^m$, ed è definito solo quando il numero di componenti di $\mathbf{x}$ è il numero di colonne di $A$. Con questo prodotto, l'intero sistema della @def:linear-system è un'unica equazione:

$$ A\mathbf{x} = \mathbf{b}. $$ {#eq:system}

C'è un secondo modo di calcolare $A\mathbf{x}$, per righe. L'elemento $i$ di $x_1 \mathbf{a}_1 + \dots + x_n \mathbf{a}_n$ è $a_{i1}x_1 + \dots + a_{in}x_n$, che è il [[dot-product>|prodotto scalare]] della riga $i$ di $A$ con $\mathbf{x}$. Quindi @eq:system dice due cose insieme. Per colonne, dice che una combinazione delle colonne è $\mathbf{b}$. Per righe, dice che il prodotto scalare di ogni riga con $\mathbf{x}$ è l'elemento corrispondente di $\mathbf{b}$, e queste sono le $m$ equazioni dell'immagine per righe.

::: example ex:matrix-vector (Due modi di moltiplicare)
Sia $A$ la matrice dell'@eq:two-by-two e $\mathbf{x} = (3, 1)$. Per colonne,

$$ A\mathbf{x} = 3 \begin{bmatrix} 1 \\ 3 \end{bmatrix} + 1 \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

Per righe, il primo elemento è $(1, -2) \cdot (3, 1) = 3 - 2 = 1$ e la seconda è $(3, 2) \cdot (3, 1) = 9 + 2 = 11$. Entrambi i modi danno $\mathbf{b}$, quindi $\mathbf{x} = (3, 1)$ risolve $A\mathbf{x} = \mathbf{b}$. Per un calcolo a mano le righe sono più veloci; per capire, le colonne dicono di più.
:::

Il prodotto ha due regole che useremo in continuazione. Dicono che $A$ tratta somme e multipli di vettori come li tratterebbe un numero.

::: proposition prop:mulvec-linear (Il prodotto è lineare)
Per una matrice $A$, vettori $\mathbf{x}$, $\mathbf{y}$ e un numero $c$: $A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y}$ e $A(c\mathbf{x}) = c(A\mathbf{x})$.
:::

::: proof
Sia $A$ la matrice con colonne $\mathbf{a}_1, \dots, \mathbf{a}_n$. Per l'@eq:matrix-vector, $A(\mathbf{x} + \mathbf{y}) = (x_1 + y_1)\mathbf{a}_1 + \dots + (x_n + y_n)\mathbf{a}_n$. Sviluppiamo ogni termine e raccogliamo i termini con $x$ e quelli con $y$; il risultato è $(x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n) + (y_1\mathbf{a}_1 + \dots + y_n\mathbf{a}_n) = A\mathbf{x} + A\mathbf{y}$. Allo stesso modo, $A(c\mathbf{x}) = (cx_1)\mathbf{a}_1 + \dots + (cx_n)\mathbf{a}_n = c(x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n) = c(A\mathbf{x})$. Entrambi i passi usano solo le regole per somme e multipli di vettori del Capitolo 1.
:::

Lean enuncia le due regole in un unico enunciato, unito dal simbolo $\land$ per «e»:

::: lean prop:mulvec-linear
:::

Un tipo di sistema compare così spesso da avere un nome tutto suo.

::: definition def:homogeneous-system (Sistema omogeneo)
Un sistema lineare $A\mathbf{x} = \mathbf{b}$ è **omogeneo** se tutti i suoi termini noti sono nulli, cioè se $\mathbf{b} = \mathbf{0}$.
:::

Un sistema omogeneo $A\mathbf{x} = \mathbf{0}$ ha sempre almeno una soluzione, il [[zero-vector>|vettore nullo]], perché $A\mathbf{0}$ è una combinazione delle colonne con tutti i pesi nulli. Nell'immagine per righe le sue rette o i suoi piani passano tutti per l'origine. La @sec:homogeneous si chiede quando ne ha altre.

## Tre equazioni in tre incognite

L'esempio che ci accompagna in questo capitolo è

$$ \begin{aligned} x + y + z &= 6 \\ 2x + y - z &= 1 \\ x - y + 2z &= 5 \end{aligned} $$ {#eq:three-by-three}

Nell'immagine per righe ogni equazione è un piano nello spazio, con [[normal-vector>|vettore normale]] $(1, 1, 1)$, $(2, 1, -1)$ o $(1, -1, 2)$, come nel Capitolo 1. Due dei piani si incontrano in una retta e il terzo piano taglia quella retta in un punto. La figura iniziale del capitolo, @fig:systems-opening, disegna i tre piani e il punto $(1, 2, 3)$ dove si incontrano. Verifica: $1 + 2 + 3 = 6$, $2 + 2 - 3 = 1$ e $1 - 2 + 6 = 5$.

Nell'immagine per colonne ci sono tre colonne in $\mathbb{R}^3$, e gli stessi tre numeri sono i loro pesi:

$$ 1 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} + 2 \begin{bmatrix} 1 \\ 1 \\ -1 \end{bmatrix} + 3 \begin{bmatrix} 1 \\ -1 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 + 2 + 3 \\ 2 + 2 - 3 \\ 1 - 2 + 6 \end{bmatrix} = \begin{bmatrix} 6 \\ 1 \\ 5 \end{bmatrix}. $$

L'immagine per righe nello spazio è difficile da disegnare a mano, e tre piani possono incontrarsi in modi difficili da vedere. L'immagine per colonne è ancora fatta di tre frecce e una somma. Con quattro incognite nessuna delle due immagini si può disegnare, ma l'immagine per colonne ha ancora senso: una combinazione di quattro vettori in $\mathbb{R}^4$.

## Quante soluzioni

L'immagine per righe mostra subito che un sistema non ha per forza esattamente una soluzione. La @fig:lines-three-cases mostra le tre cose che possono accadere a due rette nel piano.

::: figure fig:lines-three-cases {fig=a1-lines-three-cases width=0.85}
Due equazioni in due incognite. (a) $x + y = 3$ e $x - y = 1$ si incontrano nell'unico punto $(2, 1)$. (b) $x + y = 3$ e $x + y = 1$ sono parallele: nessun punto appartiene a entrambe. (c) $x + y = 3$ e $2x + 2y = 6$ sono la stessa retta, e ogni suo punto è una soluzione.
:::

Nel caso (b) i primi membri sono uguali e i secondi no, quindi una soluzione imporrebbe $3 = 1$. Nel caso (c) la seconda equazione è il doppio della prima, quindi non aggiunge nulla, e l'insieme delle soluzioni è un'intera retta. Nello spazio ci sono più modi in cui tre piani possono incontrarsi. La @fig:planes-meet mostra i tre esiti. Il caso (c) merita una seconda occhiata: nessuna coppia dei tre piani è parallela, eppure nessun punto appartiene a tutti e tre. Le prime due equazioni, $z = 3$ e $x = 1$, impongono $x + z = 4$, e la terza chiede $x + z = 5$.

::: figure fig:planes-meet {fig=a1-planes-meet width=0.9}
Tre piani nello spazio. (a) I piani dell'@eq:three-by-three si incontrano in un punto. (b) I piani $z = 3$, $x = 1$ e $x + z = 4$ condividono un'intera retta. (c) I piani $z = 3$, $x = 1$ e $x + z = 5$ si incontrano due a due secondo tre rette parallele, e nessun punto appartiene a tutti e tre.
:::

In tutte le figure viste finora l'insieme delle soluzioni è vuoto, è un singolo punto, oppure è infinito. Non è mai formato da due punti o da cinque. La @sec:general-solution dimostra che ciò vale per ogni sistema lineare, con qualsiasi numero di equazioni e di incognite.

::: pitfall pit:rows-and-columns
Una riga di $A$ contiene i coefficienti di un'equazione; una colonna contiene i coefficienti di un'incognita in tutte le equazioni. Per l'@eq:two-by-two la prima colonna è $(1, 3)$, non $(1, -2)$. Se usi le righe come vettori dell'immagine per colonne, risolvi un sistema diverso.
:::

::: pitfall pit:counting-equations
Il numero di equazioni e quello di incognite non decidono il numero di soluzioni. Tre equazioni in tre incognite possono non avere soluzioni, come nella @fig:planes-meet (c), e due equazioni in due incognite possono averne infinite, come nella @fig:lines-three-cases (c).
:::

::: check chk:two-pictures
1. Scrivi il sistema $2x + y = 5$, $x - y = 1$ come combinazione di due colonne, e trova i pesi che portano al secondo membro.
2. Disegna l'immagine per righe di $x + 2y = 3$, $2x + 4y = 5$. Quante soluzioni ci sono?
3. Calcola $A\mathbf{x}$ per colonne e per righe con $A = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \end{bmatrix}$ e $\mathbf{x} = (1, 1, 1)$.
4. Quali di queste equazioni sono lineari in $x$ e $y$: $3x - y = 0$, $xy = 1$, $x + 2 = y$, $x + 1/y = 2$?
:::
