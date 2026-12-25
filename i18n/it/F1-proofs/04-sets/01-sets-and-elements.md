---
title: Insiemi ed elementi
source: content/F1-proofs/04-sets/01-sets-and-elements.md
source_hash: "365b82b9"
translator: agent
reviewed_by: ""
---

Non definiamo la parola «insieme» con parole più semplici. Parole più semplici non ce ne sono: quella di insieme è una delle prime idee della matematica, come quella di punto è una delle prime idee della geometria. Diciamo piuttosto a che cosa serve un insieme e come si comporta.

::: definition def:set (Insiemi ed elementi)
Un **insieme** è una raccolta di oggetti, considerata come un unico oggetto. Gli oggetti della raccolta sono gli **elementi** dell'insieme. Scriviamo $x \in A$ quando $x$ è un elemento dell'insieme $A$, e $x \notin A$ quando non lo è.
:::

::: lean def:set
:::

Puoi leggere $x \in A$ come «$x$ è in $A$», «$x$ appartiene ad $A$» oppure «$A$ contiene $x$». Per ogni oggetto $x$ e ogni insieme $A$, l'enunciato $x \in A$ è vero o falso, e $x \notin A$ è la sua negazione.

## Insiemi dati per elenco

Il modo più semplice di dare un insieme è elencarne gli elementi tra graffe. L'insieme dei divisori di 12 è
$$ A = \{1, 2, 3, 4, 6, 12\} . $$
Quindi $4 \in A$ e $5 \notin A$. L'insieme delle vocali è $\{a, e, i, o, u\}$. Gli elementi di un insieme possono essere oggetti qualsiasi: numeri, lettere, punti, persone e anche altri insiemi.

Un elenco dispone i suoi elementi in un ordine e può nominare un elemento due volte. Un insieme non ha nessuna di queste caratteristiche. Gli insiemi $\{1, 2, 3\}$, $\{3, 1, 2\}$ e $\{1, 1, 2, 3\}$ sono lo stesso insieme, perché ogni numero è elemento di uno di essi esattamente quando è elemento degli altri. La @sec:subsets-and-equality rende esatta questa regola.

Un insieme con un numero finito di elementi è un insieme finito, e $\lvert A \rvert$ è il numero dei suoi elementi. Quindi $\lvert \{a, e, i, o, u\} \rvert = 5$ e $\lvert \{1, 1, 2, 3\} \rvert = 3$. Le stesse barre indicano anche il valore assoluto di un numero.

## Gli insiemi numerici

Quattro insiemi infiniti di numeri hanno un simbolo loro:
$$ \mathbb{N} = \{0, 1, 2, 3, \dots\}, \qquad \mathbb{Z} = \{\dots, -2, -1, 0, 1, 2, \dots\}, $$
cioè i numeri naturali e i numeri interi; poi $\mathbb{Q}$, i numeri razionali $p/q$ con $p, q \in \mathbb{Z}$ e $q \neq 0$; e $\mathbb{R}$, i numeri reali, cioè i punti della retta dei numeri. In questo libro 0 è un numero naturale. Molti libri fanno iniziare $\mathbb{N}$ da 1, mentre Lean e la sua libreria Mathlib lo fanno iniziare da 0, come facciamo noi. Il Capitolo 7 costruisce $\mathbb{N}$ dalle sue regole, e il Capitolo 11 passa da $\mathbb{N}$ a $\mathbb{Q}$. I puntini in $\{0, 1, 2, 3, \dots\}$ sono una promessa informale che lo schema continua. Il modo successivo di dare un insieme evita questa promessa.

## Insiemi dati per una proprietà

Quasi tutti gli insiemi della matematica sono troppo grandi per un elenco. Li diamo mediante una proprietà dei loro elementi. Se $P(x)$ è un enunciato su $x$, come nel Capitolo 2, allora
$$ \{x \in A \mid P(x)\} $$
è l'insieme degli elementi $x$ di $A$ per i quali $P(x)$ è vero. Leggilo come «l'insieme degli $x$ in $A$ tali che $P(x)$». Quindi, per ogni oggetto $y$,
$$ y \in \{x \in A \mid P(x)\} \quad\text{se e solo se}\quad y \in A \text{ e } P(y) . $$
Alcuni libri scrivono i due punti al posto della barra, come in $\{x \in A : P(x)\}$.

::: example ex:sets-builder (Insiemi dati per una proprietà)
1. $\{x \in \mathbb{Z} \mid x^2 < 10\} = \{-3, -2, -1, 0, 1, 2, 3\}$, poiché $3^2 = 9 < 10$ e $4^2 = 16 \geq 10$.
2. $\{x \in \mathbb{R} \mid x^2 - 5x + 6 = 0\} = \{2, 3\}$, l'insieme delle soluzioni dell'equazione, poiché $x^2 - 5x + 6 = (x - 2)(x - 3)$.
3. $\{x \in \mathbb{N} \mid x \text{ divide } 12\} = \{1, 2, 3, 4, 6, 12\}$, l'insieme $A$ della @fig:sets-opening.
4. $\{x \in \mathbb{Z} \mid x = 2k \text{ per un certo } k \in \mathbb{Z}\}$ è l'insieme dei numeri interi pari. Lo scriviamo anche come $\{2k \mid k \in \mathbb{Z}\}$: l'insieme di tutti i numeri della forma $2k$ con $k$ intero.
:::

La lettera $x$ in $\{x \in A \mid P(x)\}$ è una variabile legata, come la $x$ di «per ogni $x$» del Capitolo 2. Non ha significato fuori dalle graffe, e un'altra lettera dà lo stesso insieme: $\{x \in \mathbb{Z} \mid x^2 < 10\} = \{t \in \mathbb{Z} \mid t^2 < 10\}$.

Gli intervalli della retta dei numeri sono insiemi dati per una proprietà. Per numeri reali $a < b$,
$$ [a, b] = \{x \in \mathbb{R} \mid a \leq x \leq b\}, \qquad (a, b) = \{x \in \mathbb{R} \mid a < x < b\}, $$
e nello stesso modo $[a, b)$ e $(a, b]$, con un estremo che appartiene all'intervallo e l'altro no. La parentesi quadra comprende il suo estremo, la tonda lo esclude. L'intervallo $[a, \infty) = \{x \in \mathbb{R} \mid x \geq a\}$ non ha estremo destro, e $\infty$ non è un numero ma un simbolo per dire questo.

## L'insieme vuoto

Ci sono proprietà che nessun oggetto soddisfa. Nessun numero reale soddisfa $x^2 = -1$, quindi l'insieme $\{x \in \mathbb{R} \mid x^2 = -1\}$ non ha elementi.

::: definition def:sets-empty (L'insieme vuoto)
L'**insieme vuoto** $\varnothing$ è l'insieme senza elementi: $x \notin \varnothing$ per ogni oggetto $x$.
:::

Diciamo «l'insieme vuoto», perché ce n'è solo uno. La sezione successiva lo dimostra. Quindi $\{x \in \mathbb{R} \mid x^2 = -1\} = \varnothing$ e $\{n \in \mathbb{N} \mid n < 0\} = \varnothing$, e $\lvert \varnothing \rvert = 0$.

## Insiemi di insiemi

Un insieme può essere un elemento di un altro insieme. L'insieme $\{1, \{1, 2\}\}$ ha due elementi: il numero 1 e l'insieme $\{1, 2\}$. Il numero 2 non è uno di essi, benché sia elemento di un elemento. Aiuta pensare a una scatola che contiene una scatola più piccola. La scatola più piccola conta come un solo oggetto nella scatola grande, qualunque cosa contenga.

::: pitfall pit:sets-empty-in-set
Gli insiemi $\varnothing$ e $\{\varnothing\}$ sono diversi. Il primo non ha elementi. Il secondo ha un elemento, l'insieme vuoto: è una scatola che contiene una scatola vuota. Quindi $\lvert \varnothing \rvert = 0$ e $\lvert \{\varnothing\} \rvert = 1$. Allo stesso modo, $1$ e $\{1\}$ sono oggetti diversi: il primo è un numero, il secondo è un insieme con un elemento.
:::

::: check chk:sets-elements
1. Elenca gli elementi di $\{x \in \mathbb{Z} \mid -2 \leq x < 3\}$ e di $\{n^2 \mid n \in \{-2, -1, 0, 1, 2\}\}$.
2. Quanti elementi hanno gli insiemi $\{1, 2, 2, 1\}$, $\{\{1, 2\}\}$ e $\{\varnothing, \{\varnothing\}\}$?
3. $1$ è un elemento di $\{\{1\}, 2\}$? E $\{1\}$?
:::
