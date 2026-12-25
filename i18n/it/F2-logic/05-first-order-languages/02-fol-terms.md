---
title: Linguaggi e termini
source: content/F2-logic/05-first-order-languages/02-fol-terms.md
source_hash: "f1b9933e"
translator: agent
reviewed_by: ""
---

Una formula del primo ordine è una stringa di simboli, come una formula proposizionale. Questa sezione fissa i simboli e definisce il primo tipo di stringa, i termini. Un termine dà il nome a un oggetto, come fanno $x + y$ o $S(0)$ in aritmetica. La sezione successiva costruisce le formule a partire dai termini.

## Simboli e linguaggi

Alcuni simboli sono gli stessi in ogni linguaggio del primo ordine. Sono i simboli logici. Gli altri dipendono dall'oggetto: l'aritmetica richiede $0$, $+$ e $<$, e la teoria dei grafi richiede un simbolo per la relazione di adiacenza.

::: definition def:fol-language (Linguaggio del primo ordine)
I *simboli logici* sono:

1. le variabili $v_0, v_1, v_2, \dots$, una per ogni numero naturale;
2. la costante $\bot$, i connettivi $\neg$, $\wedge$, $\vee$, $\to$ e $\leftrightarrow$, e i quantificatori $\forall$ e $\exists$;
3. il simbolo di uguaglianza $=$, e le due parentesi $($ e $)$.

Un **linguaggio del primo ordine** $\mathcal{L}$ è un insieme di altri simboli, distinti dai simboli logici, di tre tipi:

1. simboli di costante;
2. simboli di funzione, ciascuno con un numero naturale $n \geq 1$, la sua *arità*;
3. simboli di relazione, ciascuno con un numero naturale $n \geq 1$, la sua arità.

Un **simbolo di costante**, un **simbolo di funzione** e un **simbolo di relazione** sono i simboli di questi tre tipi. Un simbolo di funzione o di relazione con arità $n$ è $n$-ario; con arità $1$ o $2$ è unario o binario.
:::

::: lean def:fol-language
:::

Scriviamo $x$, $y$, $z$, $u$ e $w$ per le variabili, come abbiamo scritto $p$, $q$ e $r$ per le variabili proposizionali. Ogni variabile è un simbolo. Un simbolo di costante è il nome di un oggetto, un simbolo di funzione $n$-ario un'operazione con $n$ ingressi, e un simbolo di relazione $n$-ario una relazione tra $n$ oggetti. Ma il linguaggio in sé non dà alcun significato. È un elenco di simboli con le loro arità, e la @sec:fol-structures aggiunge il significato.

Il simbolo di uguaglianza è un simbolo logico e significa sempre uguaglianza. Un simbolo di relazione è chiamato anche simbolo di predicato, poiché un simbolo di relazione unario rappresenta un predicato (@def:predicate).

::: example ex:fol-languages (Alcuni linguaggi)
1. Il linguaggio dell'aritmetica $\mathcal{L}_{\mathrm{ar}} = \{0, S, +, \cdot, <\}$: un simbolo di costante $0$, un simbolo di funzione unario $S$ (per «successore», l'applicazione $n \mapsto n + 1$), simboli di funzione binari $+$ e $\cdot$, e un simbolo di relazione binario $<$.
2. Il linguaggio degli ordini $\{<\}$, con un simbolo di relazione binario.
3. Il linguaggio dei grafi $\{E\}$, con un simbolo di relazione binario $E$ per gli archi.
4. Il linguaggio dei gruppi $\{e, \cdot\}$, con un simbolo di costante $e$ e un simbolo di funzione binario $\cdot$.
5. Il piccolo linguaggio $\{c, f, R\}$, con un simbolo di costante $c$, un simbolo di funzione unario $f$ e un simbolo di relazione binario $R$. Lo usiamo per esempi senza un significato fisso.
6. Il linguaggio vuoto $\varnothing$. Le sue formule possono comunque usare $=$.
:::

Un linguaggio può essere infinito, per esempio un linguaggio con un simbolo di costante $c_r$ per ogni numero reale $r$. Il Capitolo 7 usa questi linguaggi. In questo capitolo nulla dipende dalla dimensione del linguaggio.

## Termini

Un termine è una stringa costruita da variabili e simboli di costante mediante i simboli di funzione. La forma ufficiale pone ogni simbolo di funzione davanti ai suoi argomenti, senza parentesi, come la notazione polacca dell'@ex:plf-polish faceva per i connettivi.

::: definition def:fol-term (Termine)
Sia $\mathcal{L}$ un linguaggio. Una *sequenza di costruzione di termini* è una sequenza finita di stringhe $\tau_1, \dots, \tau_m$ in cui ogni $\tau_k$ è

1. una variabile o un simbolo di costante di $\mathcal{L}$, oppure
2. $f \tau_{i_1} \tau_{i_2} \cdots \tau_{i_n}$ per un simbolo di funzione $n$-ario $f$ di $\mathcal{L}$ e indici $i_1, \dots, i_n < k$.

Un **termine** di $\mathcal{L}$ è l'ultima stringa di una qualche sequenza di costruzione di termini.
:::

::: lean def:fol-term
:::

Come per le formule, ogni stringa in una sequenza di costruzione di termini è un termine. Ogni termine è una variabile, un simbolo di costante, oppure $f t_1 \cdots t_n$ per un $f$ $n$-ario e termini più corti $t_1, \dots, t_n$. Viceversa, queste stringhe sono termini. Quindi l'insieme dei termini è il più piccolo insieme di stringhe che contiene le variabili e i simboli di costante ed è chiuso rispetto ai simboli di funzione. Un termine senza variabili è un *termine chiuso*.

::: example ex:fol-term (Un termine dell'aritmetica)
In $\mathcal{L}_{\mathrm{ar}}$ la stringa $\cdot + x S 0 y$ è un termine, per la sequenza di costruzione
$$
x, \quad 0, \quad S0, \quad + x S 0, \quad y, \quad \cdot + x S 0 y .
$$
Nella notazione usuale questo termine è $(x + S(0)) \cdot y$. Le stringhe $S 0 0$, $+ x$ e $x y$ non sono termini: ciascuna ha un numero sbagliato di argomenti per il suo primo simbolo, oppure più di un simbolo senza un simbolo di funzione all'inizio.
:::

La forma ufficiale non ha parentesi, ma è difficile da leggere. Quando scriviamo di termini, usiamo la notazione usuale: $f(t_1, \dots, t_n)$ per $f t_1 \cdots t_n$, e $t_1 + t_2$ e $t_1 \cdot t_2$ per un simbolo binario che non è una lettera, con le parentesi dove sono necessarie. Questa è una convenzione su come scriviamo, come l'omissione delle parentesi esterne nel Capitolo 1. Il termine vero e proprio è la stringa in forma polacca.

## Leggibilità unica dei termini

Un termine deve essere leggibile in un solo modo, altrimenti il suo valore in una struttura non sarebbe definito. Il Capitolo 1 lo ha dimostrato per le formule contando le parentesi (@thm:plf-unique-readability). I termini non hanno parentesi, quindi contiamo le arità. Assegniamo a ogni simbolo un *peso*: una variabile e un simbolo di costante hanno peso $1$, e un simbolo di funzione $n$-ario ha peso $1 - n$. Il peso di una stringa è la somma dei pesi dei suoi simboli.

::: lemma lem:fol-term-weight (Pesi dei termini)
Ogni termine ha peso $1$, e ogni segmento iniziale proprio non vuoto di un termine ha peso al massimo $0$.
:::

::: proof
Per induzione sui termini, come nel @thm:plf-induction-formulas. Una variabile o un simbolo di costante ha peso $1$, e non ha segmenti iniziali propri non vuoti. Sia $t = f t_1 \cdots t_n$, e supponiamo che l'affermazione valga per $t_1, \dots, t_n$. Allora $t$ ha peso $(1 - n) + n \cdot 1 = 1$. Un segmento iniziale proprio non vuoto di $t$ è $f t_1 \cdots t_{i - 1} u$ per un certo $i$ con $1 \leq i \leq n$ e qualche segmento iniziale $u$ di $t_i$, con $u \neq t_n$ quando $i = n$. Se $u$ è vuoto o un segmento iniziale proprio di $t_i$, allora $u$ ha peso al massimo $0$, e il segmento ha peso al massimo $(1 - n) + (i - 1) + 0 = i - n \leq 0$. Se $u = t_i$, allora $i < n$, e il segmento ha peso $(1 - n) + i \leq 0$.
:::

::: corollary cor:fol-term-no-prefix (Nessun termine inizia un altro termine)
Nessun termine è un segmento iniziale proprio di un altro termine.
:::

::: proof
Un termine ha peso $1$, e un segmento iniziale proprio non vuoto di un termine ha peso al massimo $0$.
:::

::: theorem thm:fol-unique-readability (Leggibilità unica dei termini)
Ogni termine $t$ è esattamente di una delle forme: una variabile, un simbolo di costante, oppure $f t_1 \cdots t_n$ per un simbolo di funzione $n$-ario $f$ e termini $t_1, \dots, t_n$. Nell'ultimo caso $f$, e i termini $t_1, \dots, t_n$, sono determinati da $t$.
:::

::: proof
Il primo simbolo di $t$ determina la forma, e nell'ultimo caso è $f$. Supponiamo che $f t_1 \cdots t_n = f u_1 \cdots u_n$ con termini $t_i$ e $u_i$. Togli $f$: le stringhe $t_1 \cdots t_n$ e $u_1 \cdots u_n$ sono uguali. Allora una delle due stringhe $t_1$ e $u_1$ è un segmento iniziale dell'altra, quindi $t_1 = u_1$ per il @cor:fol-term-no-prefix. Togli $t_1$ da entrambe le stringhe e ripeti il ragionamento per $t_2$ e $u_2$, e così via fino a $t_n = u_n$.
:::

::: lean thm:fol-unique-readability
:::

Quindi ogni termine ha un unico albero di formazione, come ogni formula proposizionale per il @cor:plf-unique-tree. Le foglie sono le variabili e i simboli di costante, e ogni nodo interno è un simbolo di funzione con un figlio per ogni argomento. La @fig:fol-term-tree mostra l'albero del termine dell'@ex:fol-term.

::: figure fig:fol-term-tree {fig=f2-fol-term-tree width=0.85}
L'albero di formazione del termine $\cdot + x S 0 y$, cioè $(x + S(0)) \cdot y$. Ogni nodo interno è un simbolo di funzione, con un figlio per ogni argomento. Accanto a ogni simbolo c'è il suo peso, e la tabella a destra elenca i simboli della stringa con i loro pesi e le somme parziali. I pesi della stringa intera hanno somma $1$, e i pesi di ogni segmento iniziale proprio sommano al massimo $0$.
:::

La leggibilità unica dà definizioni per ricorsione sui termini, con la stessa dimostrazione del @thm:plf-recursion-formulas. Per esempio, l'insieme $\operatorname{var}(t)$ delle variabili di un termine $t$ è $\{x\}$ per una variabile $x$, $\varnothing$ per un simbolo di costante, e $\operatorname{var}(t_1) \cup \dots \cup \operatorname{var}(t_n)$ per $f t_1 \cdots t_n$. Il valore di un termine in una struttura (@prop:fol-term-value) e la sostituzione di un termine a una variabile (@def:fol-term-substitution) sono definiti allo stesso modo.

Un programma memorizza un termine come il suo albero, non come la sua stringa. Il pacchetto examples/F2/fol ha un tipo `Term` con un nome di variabile, oppure un simbolo di funzione con una lista di termini come argomenti. Un simbolo di costante è un simbolo di funzione senza argomenti. La funzione `Vars` calcola $\operatorname{var}(t)$ mediante la ricorsione qui sopra, e `String` stampa il termine nella notazione usuale.

::: check chk:fol-terms
1. In $\mathcal{L}_{\mathrm{ar}}$, scrivi $S(x + S(S(0))) \cdot (y + 0)$ in forma polacca e calcolane il peso.
2. Quali di queste stringhe sono termini di $\mathcal{L}_{\mathrm{ar}}$: $+ + x y z$, $+ x + y$, $S S S 0$, $\cdot 0$?
3. Un termine ha $k$ simboli di funzione binari, nessun altro simbolo di funzione e nessun simbolo di costante. Quante variabili ha, contate con ripetizione?
:::
