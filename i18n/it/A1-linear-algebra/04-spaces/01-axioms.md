---
title: Gli assiomi
source: content/A1-linear-algebra/04-spaces/01-axioms.md
source_hash: "1ca2db87"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 abbiamo sommato vettori di $\mathbb{R}^n$ e moltiplicato per numeri, e abbiamo dimostrato otto regole per queste due operazioni (@prop:vector-arithmetic). Ogni dimostrazione successiva su somme e multipli in $\mathbb{R}^n$ ha usato queste regole e nient'altro riguardo alle liste di numeri. Quindi le dimostrazioni valgono per qualsiasi oggetto che si possa sommare e moltiplicare per numeri, purché valgano le otto regole. Questa sezione trasforma le regole in una definizione.

::: definition def:vector-space (Spazio vettoriale)
Uno **spazio vettoriale** è un insieme $V$ con due operazioni e due scelte:

- un'addizione, che assegna a ogni $\mathbf{u}$ e $\mathbf{v}$ in $V$ un vettore $\mathbf{u} + \mathbf{v}$ in $V$;
- una moltiplicazione per uno scalare, che assegna a ogni numero reale $c$ e a ogni $\mathbf{v}$ in $V$ un vettore $c\mathbf{v}$ in $V$;
- un vettore $\mathbf{0}$ in $V$, il vettore nullo;
- per ogni $\mathbf{v}$ in $V$ un vettore $-\mathbf{v}$ in $V$, l'opposto di $\mathbf{v}$;

tali che per tutti $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ in $V$ e per tutti i numeri reali $c$, $d$:

1. $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;
3. $\mathbf{v} + \mathbf{0} = \mathbf{v}$;
4. $\mathbf{v} + (-\mathbf{v}) = \mathbf{0}$;
5. $1\mathbf{v} = \mathbf{v}$;
6. $(cd)\mathbf{v} = c(d\mathbf{v})$;
7. $c(\mathbf{u} + \mathbf{v}) = c\mathbf{u} + c\mathbf{v}$;
8. $(c + d)\mathbf{v} = c\mathbf{v} + d\mathbf{v}$.

Gli elementi di $V$ si chiamano vettori e i numeri reali si chiamano scalari. Per essere precisi, $V$ è uno spazio vettoriale reale; la @sec:other-fields prende gli scalari da altri sistemi numerici.
:::

Le otto regole sono gli assiomi di uno spazio vettoriale. Sono le regole della @prop:vector-arithmetic, nello stesso ordine, quindi $\mathbb{R}^n$ con le operazioni del Capitolo 1 è uno spazio vettoriale. Quella proposizione è ora un esempio della definizione. La sezione successiva dà molti altri esempi, e in ciascuno di essi il lavoro consiste nel verificare le otto regole.

Le prime due righe della definizione nascondono altre due condizioni. La somma di due vettori di $V$ deve stare in $V$, e così ogni multiplo. Diciamo che $V$ è chiuso rispetto all'addizione e alla moltiplicazione per uno scalare. Queste condizioni falliscono più spesso delle otto regole. Guarda tre insiemi che non sono spazi vettoriali con le operazioni abituali di $\mathbb{R}^2$ o $\mathbb{R}^3$.

::: example ex:not-spaces (Tre insiemi che non sono spazi vettoriali)
1. Il piano $z = 1$ in $\mathbb{R}^3$. La somma $(0, 0, 1) + (0, 0, 1) = (0, 0, 2)$ non sta nel piano, quindi il piano non è chiuso rispetto all'addizione.
2. I vettori di $\mathbb{R}^2$ a componenti intere. La somma di due di loro ha componenti intere, ma $\tfrac12 (1, 0)$ no. L'insieme non è chiuso rispetto alla moltiplicazione per uno scalare.
3. L'insieme $\mathbb{R}^2$ con l'addizione abituale e una nuova moltiplicazione $c \odot (x, y) = (cx, 0)$. Entrambe le operazioni restano in $\mathbb{R}^2$, e si può verificare che valgono le regole da 1 a 4 e da 6 a 8. La regola 5 fallisce: $1 \odot (1, 1) = (1, 0)$, che non è $(1, 1)$.
:::

Il terzo insieme mostra che la regola 5 è necessaria. È l'unica regola che impedisce alla moltiplicazione di perdere informazioni.

## Prime conseguenze

In $\mathbb{R}^n$ i fatti $0\mathbf{v} = \mathbf{0}$ e $(-1)\mathbf{v} = -\mathbf{v}$ sono chiari, perché si possono calcolare componente per componente. In uno spazio vettoriale generale non sappiamo nulla dei vettori se non le otto regole, quindi dobbiamo dimostrare questi fatti dalle regole. Ogni passo delle dimostrazioni seguenti indica la regola che usa.

::: proposition prop:zero-unique (Un solo vettore nullo e un solo opposto)
Sia $V$ uno spazio vettoriale.

1. Se un vettore $\mathbf{z}$ di $V$ soddisfa $\mathbf{v} + \mathbf{z} = \mathbf{v}$ per ogni $\mathbf{v}$ in $V$, allora $\mathbf{z} = \mathbf{0}$.
2. Se $\mathbf{v} + \mathbf{w} = \mathbf{0}$, allora $\mathbf{w} = -\mathbf{v}$.
:::

::: proof
Per il punto 1, poniamo $\mathbf{v} = \mathbf{0}$ nella condizione su $\mathbf{z}$: essa dà $\mathbf{0} + \mathbf{z} = \mathbf{0}$. Allora
$$ \mathbf{z} \overset{3}{=} \mathbf{z} + \mathbf{0} \overset{1}{=} \mathbf{0} + \mathbf{z} = \mathbf{0} , $$
dove il numero sopra ogni segno è la regola che usiamo. Per il punto 2,
$$ \mathbf{w} \overset{3}{=} \mathbf{w} + \mathbf{0} \overset{4}{=} \mathbf{w} + (\mathbf{v} + (-\mathbf{v})) \overset{2}{=} (\mathbf{w} + \mathbf{v}) + (-\mathbf{v}) \overset{1}{=} (\mathbf{v} + \mathbf{w}) + (-\mathbf{v}) = \mathbf{0} + (-\mathbf{v}) \overset{1}{=} -\mathbf{v} + \mathbf{0} \overset{3}{=} -\mathbf{v} . $$
:::

Quindi il vettore nullo e gli opposti sono determinati dall'addizione. Uno spazio vettoriale non può avere due vettori nulli, e un vettore non può avere due opposti. Il punto 2 dà un modo per riconoscere l'opposto: ogni vettore che sommato a $\mathbf{v}$ dà $\mathbf{0}$ è $-\mathbf{v}$. Scriviamo $\mathbf{u} - \mathbf{v}$ per $\mathbf{u} + (-\mathbf{v})$.

Un altro fatto è utile per gli scalari. Se un vettore $\mathbf{u}$ soddisfa $\mathbf{u} + \mathbf{u} = \mathbf{u}$, allora $\mathbf{u} = \mathbf{0}$. Infatti, aggiungiamo $-\mathbf{u}$ a destra in entrambi i membri e usiamo le regole 2, 4 e 3:
$$ \mathbf{u} \overset{3}{=} \mathbf{u} + \mathbf{0} \overset{4}{=} \mathbf{u} + (\mathbf{u} + (-\mathbf{u})) \overset{2}{=} (\mathbf{u} + \mathbf{u}) + (-\mathbf{u}) = \mathbf{u} + (-\mathbf{u}) \overset{4}{=} \mathbf{0} . $$ {#eq:self-sum}

::: proposition prop:scalar-rules (Zero e meno uno)
Sia $V$ uno spazio vettoriale, $\mathbf{v}$ un vettore di $V$ e $c$ un numero reale. Allora
$$ 0\mathbf{v} = \mathbf{0}, \qquad c\mathbf{0} = \mathbf{0}, \qquad (-1)\mathbf{v} = -\mathbf{v} . $$
:::

::: proof
Per la regola 8, $0\mathbf{v} = (0 + 0)\mathbf{v} = 0\mathbf{v} + 0\mathbf{v}$, quindi $0\mathbf{v} = \mathbf{0}$ per l'@eq:self-sum. Per le regole 3 e 7, $c\mathbf{0} = c(\mathbf{0} + \mathbf{0}) = c\mathbf{0} + c\mathbf{0}$, quindi $c\mathbf{0} = \mathbf{0}$ ancora per l'@eq:self-sum. Infine,
$$ \mathbf{v} + (-1)\mathbf{v} \overset{5}{=} 1\mathbf{v} + (-1)\mathbf{v} \overset{8}{=} (1 + (-1))\mathbf{v} = 0\mathbf{v} = \mathbf{0} , $$
quindi $(-1)\mathbf{v} = -\mathbf{v}$ per il punto 2 della @prop:zero-unique.
:::

La dimostrazione di $(-1)\mathbf{v} = -\mathbf{v}$ è il primo punto in cui si usa la regola 5. Nel terzo insieme dell'@ex:not-spaces, dove la regola 5 fallisce, $(-1) \odot (1, 1) = (-1, 0)$, e questo non è l'opposto $(-1, -1)$.

La libreria Lean di questo libro enuncia la definizione come una struttura con le due operazioni, le due scelte e le otto regole, nell'ordine del testo. Dimostra le due proposizioni dalle otto regole e da nient'altro. Poi mostra che le otto regole danno un modulo su $\mathbb{R}$ nel senso di Mathlib, e che ogni modulo di questo tipo soddisfa le otto regole. Dopo questo capitolo la libreria usa la forma di Mathlib, che ha lo stesso contenuto e un'ampia libreria di risultati.

::: lean def:vector-space
:::

::: pitfall pit:zero-of-space
Il vettore nullo di uno spazio vettoriale è il vettore $\mathbf{0}$ della regola 3, e non deve per forza assomigliare al numero 0. Nello spazio delle funzioni della @sec:examples il vettore nullo è la funzione il cui valore è 0 in ogni punto. Nell'@exr:axioms-check c'è uno spazio vettoriale il cui vettore nullo è il numero 1. Trova il vettore nullo dalla regola 3, non dal suo nome.
:::

::: pitfall pit:exact-degree
I polinomi di grado esattamente 2 non formano uno spazio vettoriale con le operazioni abituali. La somma $(x^2 + x) + (-x^2) = x$ ha grado 1, quindi l'insieme non è chiuso rispetto all'addizione, e non contiene nemmeno il polinomio nullo. I polinomi di grado al massimo 2 formano invece uno spazio vettoriale, come mostra la @sec:examples.
:::

::: check chk:axioms
1. La retta $y = 2x$ in $\mathbb{R}^2$ è chiusa rispetto all'addizione e alla moltiplicazione per uno scalare? E la retta $y = 2x + 1$?
2. Dimostra dalle otto regole che $-(-\mathbf{v}) = \mathbf{v}$. Quale punto della @prop:zero-unique usi?
3. In $\mathbb{R}^2$ mantieni l'abituale moltiplicazione per uno scalare e definisci una nuova addizione $(x, y) \oplus (x', y') = (x + x', 0)$. Quali delle otto regole falliscono?
:::
