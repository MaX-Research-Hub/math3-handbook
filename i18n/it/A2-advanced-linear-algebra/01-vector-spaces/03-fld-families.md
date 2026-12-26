---
title: Famiglie, indipendenza e basi
source: content/A2-advanced-linear-algebra/01-vector-spaces/03-fld-families.md
source_hash: "698c4d2b"
translator: agent
reviewed_by: ""
---

In A1 una base era una lista finita. Lo spazio $F[x]$ non ha una base finita: $n$ polinomi hanno grado al massimo un certo $d$, e tra le loro combinazioni manca $x^{d + 1}$. La sua base naturale è la lista infinita $1, x, x^2, \dots$. Per parlare di tali basi sostituiamo alle liste le famiglie indicizzate da un insieme qualsiasi, e manteniamo le somme finite.

## Famiglie e combinazioni finite

Una famiglia $(v_i)_{i \in I}$ di vettori è una funzione da un insieme di indici $I$ a $V$, una [[indexed-family>|famiglia indicizzata]] nel senso di F1, Sezione 4.5. L'insieme $I$ può essere finito, come $\{1, \dots, n\}$ per una lista, oppure infinito, come $\mathbb{N}$ o $\mathbb{R}$. Una famiglia può ripetere un vettore: $v_1 = v_2$ è ammesso, ed è una cosa che conta, come vedremo.

Uno spazio non ha somme infinite, poiché non ha una nozione di limite. Una combinazione di una famiglia deve quindi usare solo un numero finito dei suoi vettori. Una famiglia di scalari $(c_i)_{i \in I}$ ha [supporto finito]{.idx} quando $c_i \neq 0$ solo per un numero finito di $i$. Per una tale famiglia la somma
$$ \sum_{i \in I} c_i v_i $$
significa la somma finita sugli $i$ con $c_i \neq 0$, ed è una [combinazione lineare]{.idx} della famiglia. Il sottospazio generato dalla famiglia è l'insieme di tutte le sue combinazioni lineari. È il più piccolo sottospazio che contiene ogni $v_i$, per la dimostrazione di A1 con un insieme finito di indici alla volta.

::: definition def:fld-family-independent (Famiglia indipendente)
Una famiglia $(v_i)_{i \in I}$ in $V$ è una **famiglia indipendente** quando l'unica famiglia $(c_i)_{i \in I}$ di supporto finito con $\sum_{i \in I} c_i v_i = 0$ è la famiglia nulla, $c_i = 0$ per ogni $i$. Altrimenti la famiglia è dipendente.
:::

::: lean def:fld-family-independent
:::

Quindi una famiglia è indipendente esattamente quando ogni sua parte finita è indipendente nel senso della @def:linearly-independent. Una famiglia con $v_1 = v_2$ è dipendente, poiché $1 \cdot v_1 + (-1) v_2 = 0$, mentre l'insieme $\{v_1, v_2\}$ ha un solo elemento. Ecco perché lavoriamo con le famiglie: una lista di vettori conta i vettori con le loro ripetizioni, e allo stesso modo una famiglia. Un insieme di vettori è indipendente quando la famiglia indicizzata dall'insieme stesso, $(v)_{v \in S}$, è indipendente.

::: definition def:fld-basis-family (Base)
Una base di $V$ è una famiglia indipendente $(v_i)_{i \in I}$ il cui sottospazio generato è $V$.
:::

::: lean def:fld-basis-family
:::

Per un $I$ finito questa è la @def:basis. Come lì, ogni vettore $v$ è una combinazione di una base in modo esattamente determinato: se $\sum c_i v_i = \sum d_i v_i$, allora la combinazione finita $\sum (c_i - d_i) v_i$ è nulla, quindi $c_i = d_i$ per ogni $i$. La famiglia $(c_i)$ è la famiglia delle coordinate di $v$, e ha supporto finito.

## La base dei polinomi e i suoi limiti

I monomi $(x^k)_{k \in \mathbb{N}}$ formano una base di $F[x]$. Generano lo spazio, poiché ogni polinomio è una combinazione finita $a_0 + a_1x + \dots + a_nx^n$. Sono linearmente indipendenti, poiché una combinazione a supporto finito è un polinomio, ed è il polinomio nullo solo quando tutti i suoi coefficienti sono nulli. La @fig:fld-polynomial-basis (a) rappresenta le coordinate di un polinomio: solo un numero finito di barre è non nulla.

::: figure fig:fld-polynomial-basis {fig=a2-fld-polynomial-basis width=0.95}
Supporto finito. (a) Il polinomio $3 - x + 2x^4$ ha le coordinate $3, -1, 0, 0, 2, 0, \dots$ nella base $1, x, x^2, \dots$; solo tre di esse non sono zero. (b) La successione $(1, 1, 1, \dots)$ ha valore 1 in ogni posizione. Non è una combinazione finita delle successioni $e_k$, che hanno un solo 1 in posizione $k$.
:::

Le successioni $F^{\mathbb{N}}$ sembrano molto simili a $F[x]$, ma l'analogia si spezza. Sia $e_k$ la successione con $1$ in posizione $k$ e 0 altrove. La famiglia $(e_k)_{k \in \mathbb{N}}$ è indipendente. Una combinazione finita degli $e_k$ è nulla da una certa posizione in poi. Quindi la successione $(1, 1, 1, \dots)$ della @fig:fld-polynomial-basis (b) non sta nel sottospazio generato, e gli $e_k$ non sono una base di $F^{\mathbb{N}}$. Infatti $F^{\mathbb{N}}$ non ha alcuna base numerabile. Per un campo numerabile possiamo dimostrarlo ora con il conteggio di F1.

::: proposition prop:fld-sequences-no-countable-basis (Le successioni non hanno una base numerabile)
Sia $F$ un campo numerabile, come $\mathbb{Q}$ o $\mathbb{F}_p$. Allora lo spazio $F^{\mathbb{N}}$ non ha una base finita né numerabile.
:::

::: proof
Supponiamo che $(v_k)_{k \in \mathbb{N}}$ generi $F^{\mathbb{N}}$; una famiglia finita è il caso in cui solo un numero finito di $v_k$ è non nullo. Per ogni $n$, le combinazioni $c_0v_0 + \dots + c_nv_n$ sono l'immagine di $F^{n + 1}$, un insieme numerabile per la @prop:card-product-countable. Il sottospazio generato è l'unione, al variare di $n$, di questi insiemi numerabili, quindi è numerabile, ancora per la @prop:card-countable-union. Ma $F^{\mathbb{N}}$ non è numerabile: contiene le successioni di 0 e 1, che non sono numerabili per l'argomento diagonale di Cantor (@thm:cantor-diagonal). Quindi i $v_k$ non generano.
:::

::: lean prop:fld-sequences-no-countable-basis
:::

Il risultato vale su ogni campo. La dimostrazione generale, di Erdős e Kaplansky, mostra che la dimensione di $F^{\mathbb{N}}$ è la cardinalità di $F^{\mathbb{N}}$ stesso. Il Capitolo 3 incontra di nuovo questo spazio, come duale di $F[x]$, e il divario tra $F[x]$ e $F^{\mathbb{N}}$ è il divario tra uno spazio e il suo duale.

## Coordinate

Una base $(v_i)_{i \in I}$ assegna a ogni vettore la sua famiglia di coordinate. Sia $F^{(I)}$ l'insieme delle famiglie $(c_i)_{i \in I}$ di supporto finito. È un sottospazio di $F^I$. L'applicazione che manda $(c_i)$ in $\sum c_i v_i$ è lineare da $F^{(I)}$ a $V$. È suriettiva perché la famiglia genera, e iniettiva perché è indipendente. Quindi è un isomorfismo (@def:isomorphism), e ogni spazio con una base indicizzata da $I$ è una copia di $F^{(I)}$. Per $I = \{1, \dots, n\}$, $F^{(I)}$ è $F^n$, ed è l'applicazione delle coordinate di A1.

::: example ex:fld-polynomials-as-sequences (Polinomi come successioni di supporto finito)
Per $I = \mathbb{N}$, lo spazio $F^{(\mathbb{N})}$ è l'insieme delle successioni nulle da una certa posizione in poi. L'applicazione delle coordinate della base $(x^k)$ manda $a_0 + a_1x + \dots + a_nx^n$ in $(a_0, a_1, \dots, a_n, 0, 0, \dots)$. Quindi $F[x]$ è $F^{(\mathbb{N})}$, un sottospazio proprio di $F^{\mathbb{N}}$.
:::

::: check chk:fld-families
1. La famiglia $(v_1, v_2, v_3) = ((1, 0), (0, 1), (1, 0))$ in $\mathbb{R}^2$ è indipendente? E l'insieme $\{v_1, v_2, v_3\}$?
2. Dimostra che i polinomi $1$, $1 + x$, $1 + x + x^2$, $\dots$, $1 + x + \dots + x^k$, $\dots$ formano una base di $F[x]$.
3. La successione $(1, 0, 1, 0, 1, 0, \dots)$ sta nel sottospazio generato dagli $e_k$?
:::
