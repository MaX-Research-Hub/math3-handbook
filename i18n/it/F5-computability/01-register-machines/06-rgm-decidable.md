---
title: Insiemi decidibili
source: content/F5-computability/01-register-machines/06-rgm-decidable.md
source_hash: "4b1994c8"
translator: agent
reviewed_by: ""
---

Il problema della decisione di Hilbert chiede un algoritmo che risponda sì o no. Una risposta di questo tipo è una funzione con i due valori $1$ e $0$, quindi le domande decidibili con un algoritmo sono gli insiemi la cui funzione indicatrice è calcolabile. Questa sezione definisce questi insiemi e mostra che sono chiusi rispetto alle operazioni booleane.

## Insiemi decidibili

Ricorda da F1 che la funzione indicatrice $\chi_A$ di un sottoinsieme $A$ di $\mathbb{N}^k$ vale $1$ su $A$ e $0$ fuori da $A$. È una funzione totale.

::: definition def:rgm-decidable (Insieme decidibile)
Un sottoinsieme $A$ di $\mathbb{N}^k$ è un **insieme decidibile** quando la sua funzione indicatrice $\chi_A \colon \mathbb{N}^k \to \mathbb{N}$ è calcolabile. Una proprietà di $k$ numeri è un predicato decidibile quando l'insieme delle tuple che la soddisfano è decidibile.
:::

::: lean def:rgm-decidable
:::

Quindi $A$ è decidibile quando qualche programma si ferma su ogni ingresso $x$, con $1$ in $R_0$ quando $x \in A$ e $0$ quando $x \notin A$. Un tale programma decide $A$. Gli insiemi decidibili sono detti anche insiemi calcolabili o ricorsivi.

Ogni insieme finito è decidibile: un programma può confrontare l'ingresso con ogni elemento a turno, usando $\mathrm{dec}$ come test per $0$. L'insieme dei numeri pari è decidibile, grazie al programma IsEven del pacchetto, che alterna $R_0$ tra $1$ e $0$ una volta per ogni unità di $x$. L'insieme dei primi è decidibile: il programma con macro IsPrime prova i divisori $d = 2, \dots, x - 1$, con una chiamata di Rem per ciascuno, e restituisce $0$ appena uno divide $x$. La sua espansione ha $73$ istruzioni. L'insieme delle coppie $(x, y)$ con $x < y$ è decidibile pure, poiché $x < y$ esattamente quando $(x + 1) \mathbin{\dot -} y = 0$.

## Chiusura rispetto alle operazioni booleane

::: theorem thm:rgm-decidable-closure (Chiusura degli insiemi decidibili) {lean="none: the proof needs the macros, which this library has not stated yet"}
Siano $A$ e $B$ sottoinsiemi decidibili di $\mathbb{N}^k$. Allora il complementare $\mathbb{N}^k \setminus A$, l'unione $A \cup B$ e l'intersezione $A \cap B$ sono decidibili.
:::

::: proof
Siano $P_A$ e $P_B$ programmi che calcolano $\chi_A$ e $\chi_B$. Le funzioni indicatrici dei tre insiemi sono
$$ \chi_{\mathbb{N}^k \setminus A} = 1 \mathbin{\dot -} \chi_A, \qquad \chi_{A \cap B} = \chi_A \cdot \chi_B, \qquad \chi_{A \cup B} = 1 \mathbin{\dot -} \big( (1 \mathbin{\dot -} \chi_A)(1 \mathbin{\dot -} \chi_B) \big). $$
Ciascuna è una composizione di $\chi_A$, $\chi_B$, la costante $1$, la sottrazione troncata e la moltiplicazione. Queste sono calcolabili per ipotesi e grazie ai programmi della @sec:rgm-computable, quindi le composizioni sono calcolabili per la @prop:rgm-macro. Sono totali, poiché $\chi_A$ e $\chi_B$ lo sono.
:::

Per esempio l'insieme dei primi dispari è decidibile, come intersezione dei primi con il complementare dei numeri pari. Per induzione, anche le unioni e le intersezioni finite di insiemi decidibili sono decidibili. Un'unione infinita non deve esserlo: ogni sottoinsieme di $\mathbb{N}$ è un'unione di insiemi con un solo elemento, che sono decidibili, e la @sec:rgm-counting mostra che la maggior parte dei sottoinsiemi di $\mathbb{N}$ non è decidibile.

## Insiemi di stringhe e di formule

Un insieme di stringhe su $\{ 1, \dots, b \}$ è decidibile quando l'insieme dei loro codici $\operatorname{str}_b(w)$ della @prop:rgm-strings è decidibile. Per la parte 3 di quella proposizione, la scelta tra i codici della @sec:rgm-coding non cambia quali insiemi sono decidibili.

Le formule della logica proposizionale in F2 sono stringhe su un alfabeto finito, una volta che le variabili $p_1, p_2, \dots$ sono scritte con una lettera $p$ seguita dalle cifre dell'indice. L'algoritmo della tavola di verità (@alg:plf-truth-table) verifica se una formula è una tautologia in un numero finito di passi, valutando la formula (@alg:plf-eval) sotto ciascuna delle sue $2^n$ assegnazioni di verità (@def:plf-truth-assignment). I suoi passi operano su stringhe e tavole finite, che hanno codici, quindi si può scrivere come un programma sui codici, e l'insieme delle tautologie è decidibile. Scrivere esplicitamente quel programma è lungo, e la tesi di Church-Turing del Capitolo 4 ci permette di saltarlo. Lo stesso vale per l'insieme delle stringhe che sono formule, e per le derivazioni di F2 (@prop:inc-derivation-check).

## L'arresto come risposta

Un programma può rispondere arrestandosi o girando all'infinito, al posto di $1$ o $0$. Il programma HaltsIfEven del pacchetto si ferma su $x$ esattamente quando $x$ è pari:
$$ 1\ \mathrm{dec}(1, 4), \quad 2\ \mathrm{dec}(1, 5), \quad 3\ \mathrm{dec}(2, 1), \quad 4\ \mathrm{halt}, \quad 5\ \mathrm{dec}(2, 5). $$
Per un insieme decidibile questa risposta non è più debole: da un programma $P_A$ che decide $A$, il programma con macro
$$ 1\ R_0 \leftarrow P_A(R_1, \dots, R_k), \quad 2\ \mathrm{dec}(0, 4), \quad 3\ \mathrm{halt}, \quad 4\ \mathrm{goto}\ 4 $$
si ferma esattamente su $A$. Il viceversa non vale, ed è l'oggetto della Parte II del volume. Un programma che si ferma esattamente su $A$ risponde sì in un numero finito di passi, ma la risposta no non arriva mai; la ricerca tra le derivazioni nella @sec:rgm-algorithms è di questo tipo. Gli insiemi su cui qualche programma si ferma sono gli insiemi ricorsivamente enumerabili del Capitolo 8, e il problema dell'arresto del Capitolo 6 è un insieme di questo tipo che non è decidibile.

::: check chk:rgm-decidable
1. Il sottoinsieme vuoto di $\mathbb{N}$ è decidibile? E $\mathbb{N}$?
2. Indica un insieme decidibile infinito il cui complementare è finito, e un insieme decidibile infinito il cui complementare è infinito.
3. Un programma si ferma su $x$ con $5$ in $R_0$ quando $x$ è primo e con $0$ altrimenti. Decide i primi nel senso della @def:rgm-decidable? L'insieme dei primi è decidibile?
:::
