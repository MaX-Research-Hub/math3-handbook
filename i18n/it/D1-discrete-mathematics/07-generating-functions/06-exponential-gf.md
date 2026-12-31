---
title: Funzioni generatrici esponenziali
source: content/D1-discrete-mathematics/07-generating-functions/06-exponential-gf.md
source_hash: "bdc2a722"
translator: agent
reviewed_by: ""
---

Il prodotto delle funzioni generatrici ordinarie conta coppie di oggetti le cui dimensioni si sommano. Molti oggetti dei Capitoli 1-5 vivono su un insieme di etichette, come $[n]$: permutazioni, dismutazioni, funzioni e suriezioni. Per costruire un oggetto di questo tipo a partire da due oggetti più piccoli, dividiamo le etichette in due insiemi e mettiamo un oggetto su ciascun insieme. Il numero di modi per dividere aggiunge un coefficiente binomiale al conteggio, e un secondo tipo di funzione generatrice lo assorbe.

::: definition def:exponential-generating-function (Funzione generatrice esponenziale)
La **funzione generatrice esponenziale** di una successione $(a_n)_{n \ge 0}$ è la serie formale di potenze
$$ \hat{A}(x) = \sum_{n \ge 0} a_n \frac{x^n}{n!} = a_0 + a_1 x + a_2 \frac{x^2}{2} + a_3 \frac{x^3}{6} + \dots . $$
:::

::: lean def:exponential-generating-function
:::

Quindi $a_n$ è $n!$ volte il coefficiente di $x^n$. Alcuni primi esempi: la successione $1, 1, 1, \dots$ ha funzione generatrice esponenziale
$$ E(x) = \sum_{n \ge 0} \frac{x^n}{n!} = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \dots , $$
e la successione $n!$ dei numeri delle permutazioni di $[n]$ ha $\sum_{n \ge 0} n! \frac{x^n}{n!} = \frac{1}{1 - x}$. In N1 la serie $E(x)$ è la funzione esponenziale $e^x$. Qui è una serie formale con un nome.

## Il prodotto

::: proposition prop:gf-binomial-convolution (Prodotto di funzioni generatrici esponenziali)
Siano $\hat{A}(x)$ e $\hat{B}(x)$ le funzioni generatrici esponenziali di $(a_n)$ e $(b_n)$. Allora $\hat{A}(x) \hat{B}(x)$ è la funzione generatrice esponenziale della successione
$$ c_n = \sum_{k=0}^{n} \binom{n}{k} a_k b_{n-k} . $$ {#eq:gf-binomial-convolution}
:::

::: proof
Per l'@eq:gf-convolution, il coefficiente di $x^n$ in $\hat{A}(x) \hat{B}(x)$ è
$$ \sum_{k=0}^{n} \frac{a_k}{k!} \cdot \frac{b_{n-k}}{(n-k)!} = \frac{1}{n!} \sum_{k=0}^{n} \frac{n!}{k! \, (n-k)!} a_k b_{n-k} = \frac{c_n}{n!} . $$
:::

::: lean prop:gf-binomial-convolution
:::

Il significato combinatorio è la forma con etichette del principio del prodotto. Supponi che $a_k$ conti le strutture di un tipo $\mathcal{A}$ su ogni insieme di $k$ etichette, e $b_k$ le strutture di un tipo $\mathcal{B}$. Sull'insieme $[n]$, scegli l'insieme $S$ delle etichette per la parte $\mathcal{A}$, metti una struttura $\mathcal{A}$ su $S$ e una struttura $\mathcal{B}$ su $[n] \setminus S$. Se $\lvert S \rvert = k$, ci sono $\binom{n}{k}$ scelte di $S$, poi $a_k$ scelte su $S$ e $b_{n-k}$ scelte sul resto. Quindi il numero di queste coppie di strutture su $[n]$ è $c_n$, e la loro funzione generatrice esponenziale è $\hat{A}(x)\hat{B}(x)$.

Per induzione, il prodotto di $j$ funzioni generatrici esponenziali conta i modi per dividere $[n]$ in $j$ insiemi etichettati $S_1, \dots, S_j$, alcuni eventualmente vuoti, e per mettere una struttura dell'$i$-esimo tipo su $S_i$.

::: proposition prop:gf-exp-add (La serie $E$ trasforma somme in prodotti)
Per tutti i numeri $a$ e $b$, $E(ax) E(bx) = E((a + b) x)$. In particolare $E(x) E(-x) = 1$, e $E(x)^j = E(jx) = \sum_{n \ge 0} j^n \frac{x^n}{n!}$ per ogni intero $j \ge 0$.
:::

::: proof
La serie $E(ax)$ è la funzione generatrice esponenziale di $a^n$. Per la @prop:gf-binomial-convolution il prodotto $E(ax)E(bx)$ è la funzione generatrice esponenziale di $\sum_k \binom{n}{k} a^k b^{n-k} = (a + b)^n$, per il teorema binomiale (@prop:bin-expansion). Per $a = 1$ e $b = -1$ ottieni $E(0 \cdot x) = 1$, e per induzione su $j$ si ha $E(x)^j = E(jx)$.
:::

::: lean prop:gf-exp-add
:::

Per interi $j$ l'ultima formula ha anche una dimostrazione combinatoria. Una funzione da $[n]$ a $[j]$ divide $[n]$ nei $j$ insiemi etichettati $f^{-1}(1), \dots, f^{-1}(j)$, con una struttura su ciascun insieme, quindi $E(x)^j$ conta le funzioni, e ce ne sono $j^n$ per il @thm:count-functions.

## Ancora le dismutazioni

Una permutazione $\sigma$ di $[n]$ divide $[n]$ in due insiemi: l'insieme $S$ dei suoi punti fissi, e il resto, su cui $\sigma$ è una dismutazione (@def:derangement). Viceversa, un insieme $S$ e una dismutazione di $[n] \setminus S$ danno una permutazione di $[n]$ con insieme dei punti fissi $S$. La @fig:gf-egf-derangements mostra la divisione per una permutazione di $[7]$.

::: figure fig:gf-egf-derangements {fig=d1-egf-derangements width=0.85}
Una permutazione di $[7]$ come frecce dalla riga superiore alla riga inferiore. I suoi punti fissi sono 2 e 5, con frecce grigie. Sugli altri cinque numeri 1, 3, 4, 6 e 7 la permutazione è una dismutazione.
:::

Su un insieme $S$ esiste una struttura «tutti i punti fissi», con funzione generatrice esponenziale $E(x)$. Sia $\hat{D}(x) = \sum D_n x^n/n!$. Per la @prop:gf-binomial-convolution,
$$ n! = \sum_{k=0}^{n} \binom{n}{k} D_{n-k} \qquad \text{e} \qquad \frac{1}{1 - x} = E(x) \, \hat{D}(x) . $$
Moltiplica per $E(-x)$, l'inverso di $E(x)$ per la @prop:gf-exp-add:
$$ \hat{D}(x) = \frac{E(-x)}{1 - x} . $$ {#eq:gf-derangement-egf}
Per la tabella della Sezione 2, dividere per $1 - x$ forma le somme parziali. Quindi il coefficiente di $x^n$ è $\sum_{k=0}^n \frac{(-1)^k}{k!}$, e $D_n = n! \sum_{k=0}^{n} (-1)^k/k!$. Questo è il @thm:derangement-count, che il Capitolo 5 ha dimostrato con il principio di inclusione-esclusione. L'equazione fornisce anche una ricorrenza: $(1 - x)\hat{D}(x) = E(-x)$ dà $\frac{D_n}{n!} - \frac{D_{n-1}}{(n-1)!} = \frac{(-1)^n}{n!}$ per $n \ge 1$, cioè $D_n = n D_{n-1} + (-1)^n$.

## Suriezioni e partizioni di insiemi

Una suriezione da $[n]$ su $[k]$ divide $[n]$ nei $k$ insiemi etichettati $f^{-1}(1), \dots, f^{-1}(k)$, e ora ciascuno di essi deve essere non vuoto. Su un insieme di $m$ etichette c'è una struttura «un insieme non vuoto» se $m \ge 1$ e nessuna se $m = 0$. La sua funzione generatrice esponenziale è $E(x) - 1$.

::: proposition prop:gf-surjection-egf (La serie delle suriezioni)
Per ogni $k \ge 0$,
$$ \sum_{n \ge 0} \operatorname{Sur}(n, k) \, \frac{x^n}{n!} = \bigl( E(x) - 1 \bigr)^k . $$
:::

::: proof
Per il significato combinatorio del prodotto di $k$ funzioni generatrici esponenziali, il coefficiente di $x^n/n!$ in $(E(x) - 1)^k$ è il numero di modi per dividere $[n]$ in $k$ insiemi etichettati $S_1, \dots, S_k$, ciascuno non vuoto. Queste divisioni corrispondono alle suriezioni $f$ su $[k]$, con $S_i = f^{-1}(i)$ (@def:surjection-count).
:::

::: lean prop:gf-surjection-egf
:::

Sviluppa la potenza con il teorema binomiale, e usa $E(x)^{k-j} = E((k-j)x)$:
$$ \bigl( E(x) - 1 \bigr)^k = \sum_{j=0}^{k} \binom{k}{j} (-1)^j E(x)^{k-j} = \sum_{n \ge 0} \Bigl( \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n \Bigr) \frac{x^n}{n!} . $$
Confronta i coefficienti con la @prop:gf-surjection-egf: questa è la formula @eq:ie-surjections del Capitolo 5, ritrovata senza inclusione-esclusione.

Se dimentichiamo le etichette $1, \dots, k$ dei blocchi, una suriezione su $[k]$ diventa una partizione di $[n]$ in $k$ blocchi non vuoti. Ogni partizione deriva da $k!$ suriezioni, quindi il numero di Stirling di seconda specie è $S(n, k) = \operatorname{Sur}(n, k)/k!$ (@prop:ie-stirling-formula). Il Capitolo 8 studia questi numeri (@def:stirling-second). La loro funzione generatrice esponenziale in $n$ è
$$ \sum_{n \ge 0} S(n, k) \, \frac{x^n}{n!} = \frac{\bigl( E(x) - 1 \bigr)^k}{k!} . $$ {#eq:gf-stirling-egf}
Per $k = 2$ ottieni $\frac12 (E(2x) - 2E(x) + 1)$, quindi $S(n, 2) = \frac12 (2^n - 2) = 2^{n-1} - 1$ per $n \ge 1$. La serie $(E(x) - 1)^k$ non ha termini di grado inferiore a $x^k$, così solo i termini con $k \le n$ contribuiscono al coefficiente di $x^n$. Perciò la somma dell'@eq:gf-stirling-egf su tutti i $k \ge 0$ è una serie formale di potenze, come il prodotto infinito della Sezione 5, e conta tutte le partizioni di $[n]$ in blocchi non vuoti. L'@exr:gf-bell-egf la studia.

## Quale tipo usare

I due tipi di funzione generatrice contengono la stessa successione, e la scelta dipende dal prodotto che si adatta al conteggio. Usa il tipo ordinario quando degli oggetti contano solo le dimensioni, senza etichette da distribuire: ricoprimenti, parole costruite con pezzi, somme di monete, partizioni di un intero e alberi con nodi non etichettati. Usa il tipo esponenziale quando gli oggetti vivono su punti etichettati e una divisione delle etichette fa parte della costruzione: permutazioni, funzioni, suriezioni e partizioni di insiemi. La successione $n!$ mostra la differenza. La sua funzione generatrice ordinaria $\sum n! \, x^n$ non ha una forma semplice, ma la sua funzione generatrice esponenziale è $\frac{1}{1 - x}$.

::: check chk:gf-egf
1. Scrivi la funzione generatrice esponenziale della successione $2^n$ e quella della successione $(-1)^n$.
2. Usa l'@eq:gf-derangement-egf per calcolare $D_4$.
3. Usa l'@eq:gf-stirling-egf per trovare $S(4, 2)$.
:::
