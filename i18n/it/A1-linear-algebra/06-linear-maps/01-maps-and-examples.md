---
title: Applicazioni lineari
source: content/A1-linear-algebra/06-linear-maps/01-maps-and-examples.md
source_hash: "429c92bb"
translator: agent
reviewed_by: ""
---

Una matrice $A$ trasforma ogni vettore $\mathbf{x}$ nel vettore $A\mathbf{x}$ e, per la @prop:mulvec-linear, conserva somme e multipli. Nell'@rem:every-linear-map abbiamo visto il viceversa: ogni applicazione da $\mathbb{R}^n$ a $\mathbb{R}^m$ che conserva somme e multipli viene da una matrice. Il Capitolo 4 ha portato molti altri spazi vettoriali, come i polinomi, le matrici e le funzioni. Le applicazioni tra questi che conservano somme e multipli sono l'oggetto di questo capitolo.

::: definition def:linear-map (Applicazione lineare)
Siano $V$ e $W$ spazi vettoriali. Un'applicazione $T$ da $V$ a $W$ è un'**applicazione lineare** se
$$ T(\mathbf{u} + \mathbf{v}) = T\mathbf{u} + T\mathbf{v} \qquad \text{e} \qquad T(c\mathbf{v}) = c\,T\mathbf{v} $$
per tutti i vettori $\mathbf{u}$, $\mathbf{v}$ di $V$ e per ogni numero $c$.
:::

Scriviamo $T \colon V \to W$. Lo spazio $V$ è il [dominio]{.idx} di $T$ e $W$ è il suo [codominio]{.idx}. Scriviamo $T\mathbf{v}$ o $T(\mathbf{v})$ per il valore di $T$ in $\mathbf{v}$ e lo chiamiamo immagine di $\mathbf{v}$ tramite $T$. Un'applicazione lineare di uno spazio $V$ in sé è un [operatore lineare]{.idx} su $V$, o operatore in breve. Alcuni testi usano «trasformazione lineare» al posto di «applicazione lineare». I due nomi significano la stessa cosa.

Le due regole dicono che non importa se prima combiniamo e poi applichiamo $T$, oppure prima applichiamo $T$ e poi combiniamo. Altre tre regole ne derivano.

::: proposition prop:linear-map-rules (Regole per le applicazioni lineari)
Sia $T \colon V \to W$ lineare. Allora $T\mathbf{0} = \mathbf{0}$ e $T(-\mathbf{v}) = -T\mathbf{v}$ per ogni $\mathbf{v}$ in $V$. Per i vettori $\mathbf{v}_1, \dots, \mathbf{v}_n$ di $V$ e i numeri $c_1, \dots, c_n$,
$$ T(c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n) = c_1\,T\mathbf{v}_1 + \dots + c_n\,T\mathbf{v}_n . $$ {#eq:linear-combination-map}
:::

::: proof
Per la @prop:scalar-rules, $\mathbf{0} = 0\mathbf{0}$ in $V$, quindi $T\mathbf{0} = T(0\mathbf{0}) = 0\,T\mathbf{0} = \mathbf{0}$, ancora per la @prop:scalar-rules in $W$. Allo stesso modo $-\mathbf{v} = (-1)\mathbf{v}$, quindi $T(-\mathbf{v}) = (-1)T\mathbf{v} = -T\mathbf{v}$. Per l'@eq:linear-combination-map usiamo l'induzione su $n$. Per $n = 1$ è la seconda regola di linearità. Per $n > 1$, la prima regola separa l'ultimo termine: $T(\sum_{i<n} c_i\mathbf{v}_i + c_n\mathbf{v}_n) = T(\sum_{i<n} c_i\mathbf{v}_i) + T(c_n\mathbf{v}_n)$. L'induzione trasforma la prima parte in $\sum_{i<n} c_i\,T\mathbf{v}_i$ e la seconda regola trasforma la seconda parte in $c_n\,T\mathbf{v}_n$.
:::

Quindi un'applicazione lineare manda ogni combinazione lineare nella stessa combinazione delle immagini. Questa è la proprietà che usa tutto il capitolo. La condizione $T\mathbf{0} = \mathbf{0}$ è anche un modo rapido per vedere che un'applicazione non è lineare.

## Esempi

Le applicazioni lineari si trovano ovunque in matematica. Ecco quelle che il capitolo userà ancora.

::: example ex:linear-map-examples (Applicazioni lineari)
1. Ogni matrice $A$ di dimensioni $m \times n$ dà l'applicazione lineare $\mathbf{x} \mapsto A\mathbf{x}$ da $\mathbb{R}^n$ a $\mathbb{R}^m$, per la @prop:mulvec-linear. Usiamo la stessa lettera $A$ per la matrice e per questa applicazione.
2. L'[applicazione nulla]{.idx} manda ogni vettore in $\mathbf{0}$. L'[applicazione identità]{.idx} $I \colon V \to V$ manda ogni vettore in sé stesso. Per un numero $c$, l'applicazione $\mathbf{v} \mapsto c\mathbf{v}$ è anch'essa lineare.
3. La derivata $D \colon \mathcal{P}_n \to \mathcal{P}_n$, $Dp = p'$, è lineare, perché $(p + q)' = p' + q'$ e $(cp)' = cp'$. Per esempio $D(1 + 4x - x^3) = 4 - 3x^2$.
4. L'integrazione da 0 è l'applicazione $J \colon \mathcal{P}_n \to \mathcal{P}_{n+1}$ con $(Jp)(x) = \int_0^x p(t)\,dt$. È lineare perché gli integrali conservano somme e multipli. Per esempio $J(1 + 2x) = x + x^2$.
5. Fissato un numero $a$, la [valutazione]{.idx} in $a$ è l'applicazione $\mathcal{P}_n \to \mathbb{R}$, $p \mapsto p(a)$. È lineare, perché $(p + q)(a) = p(a) + q(a)$ e $(cp)(a) = c\,p(a)$.
6. La trasposta $A \mapsto A^{\mathsf T}$ è un'applicazione lineare da $\mathbb{R}^{m \times n}$ a $\mathbb{R}^{n \times m}$, e la traccia $A \mapsto \operatorname{tr} A$, la somma degli elementi diagonali di una matrice quadrata, è un'applicazione lineare da $\mathbb{R}^{n \times n}$ a $\mathbb{R}$.
7. Nello spazio delle successioni $(a_1, a_2, a_3, \dots)$ di numeri, lo [spostamento a sinistra]{.idx} $L(a_1, a_2, a_3, \dots) = (a_2, a_3, a_4, \dots)$ e lo [spostamento a destra]{.idx} $R(a_1, a_2, a_3, \dots) = (0, a_1, a_2, \dots)$ sono lineari.
:::

In ogni caso la verifica è la stessa: l'operazione a sinistra delle due regole viene fatta elemento per elemento, o termine per termine, quindi rispetta somme e multipli. Per la derivata e l'integrale, le regole sono la regola della somma e la regola del fattore costante dell'analisi. L'algebra lineare dà un nome a queste vecchie regole.

## Applicazioni che non sono lineari

La maggior parte delle applicazioni non è lineare. La @fig:not-linear mostra due applicazioni del piano che non lo sono. Una traslazione $\mathbf{v} \mapsto \mathbf{v} + \mathbf{t}$ con $\mathbf{t} \ne \mathbf{0}$ sposta l'origine, quindi viola $T\mathbf{0} = \mathbf{0}$. L'applicazione $(x, y) \mapsto (x, y + x^2/4)$ lascia ferma l'origine, ma piega le rette in parabole. Un'applicazione lineare manda la retta $\mathbf{p} + t\mathbf{d}$ nell'insieme dei punti $T\mathbf{p} + t\,T\mathbf{d}$, che è una retta oppure, se $T\mathbf{d} = \mathbf{0}$, un singolo punto.

::: figure fig:not-linear {fig=a1-not-linear width=0.95}
Due applicazioni del piano che non sono lineari, ciascuna disegnata dall'immagine di una griglia quadrettata. (a) La traslazione di $(1, 0.5)$ conserva la griglia quadrettata, ma sposta l'origine, indicata dal punto. (b) L'applicazione $(x, y) \mapsto (x, y + x^2/4)$ lascia ferma l'origine, ma piega le linee orizzontali della griglia in parabole.
:::

::: example ex:not-linear (Tre applicazioni che non sono lineari)
L'applicazione $f(x) = x^2$ da $\mathbb{R}$ a $\mathbb{R}$ non è lineare: $f(1 + 1) = 4$, ma $f(1) + f(1) = 2$. L'applicazione $T(x, y) = (xy, x)$ da $\mathbb{R}^2$ a sé stessa non è lineare: $T(2(1, 1)) = (4, 2)$, ma $2T(1, 1) = (2, 2)$. L'applicazione $p \mapsto p + 1$ da $\mathcal{P}_2$ a sé stessa non è lineare, perché manda il polinomio nullo in $1$.
:::

::: pitfall pit:affine-not-linear
A scuola una funzione $f(x) = mx + b$ si chiama lineare, perché il suo grafico è una retta. In algebra lineare è lineare solo per $b = 0$, perché $f(0) = b$. Per $b \ne 0$ è un'[applicazione affine]{.idx}: un'applicazione lineare seguita da una traslazione. La @sec:graphics mostra come trattare le applicazioni affini con le matrici.
:::

::: pitfall pit:one-rule-not-enough
Servono entrambe le regole della @def:linear-map. L'applicazione $T(x, y) = (x^3 + y^3)^{1/3}$ da $\mathbb{R}^2$ a $\mathbb{R}$, con la radice cubica reale, soddisfa $T(c\mathbf{v}) = c\,T\mathbf{v}$ per ogni $c$. Ma $T(1, 0) + T(0, 1) = 2$, mentre $T(1, 1) = 2^{1/3}$. Quindi non è lineare.
:::

## Composizione

Se $T \colon V \to W$ e $S \colon W \to U$, possiamo applicare prima $T$ e poi $S$. Il risultato è la [composizione]{.idx} $S \circ T \colon V \to U$, $(S \circ T)\mathbf{v} = S(T\mathbf{v})$. Spesso scriviamo $ST$ per $S \circ T$. Come per le matrici, $ST$ significa: prima $T$, poi $S$.

::: proposition prop:composition-linear (Composizione)
Se $T \colon V \to W$ e $S \colon W \to U$ sono lineari, allora $S \circ T$ è lineare.
:::

::: proof
Per $\mathbf{u}$, $\mathbf{v}$ in $V$, $S(T(\mathbf{u} + \mathbf{v})) = S(T\mathbf{u} + T\mathbf{v}) = S(T\mathbf{u}) + S(T\mathbf{v})$, per linearità di $T$ e poi di $S$. Allo stesso modo $S(T(c\mathbf{v})) = S(c\,T\mathbf{v}) = c\,S(T\mathbf{v})$.
:::

Per le applicazioni matriciali, il @thm:product-composition dice che $A \circ B$ è l'applicazione di $AB$. Per altri spazi la composizione dà nuove applicazioni. La composizione $DJ$ su $\mathcal{P}_n$ è l'identità, perché la derivata di $\int_0^x p$ è $p$. Nell'altro ordine no: $JD$ manda $p$ in $p - p(0)$, e $JD(1 + x) = x$. La composizione di applicazioni lineari è associativa, come lo è la composizione di qualsiasi applicazione, ma non è commutativa.

Le applicazioni lineari possono anche essere sommate e moltiplicate per numeri. Se $S, T \colon V \to W$, la somma $S + T$ è l'applicazione $\mathbf{v} \mapsto S\mathbf{v} + T\mathbf{v}$, e $cT$ è l'applicazione $\mathbf{v} \mapsto c\,T\mathbf{v}$. Entrambe sono lineari e, con queste operazioni, le applicazioni lineari da $V$ a $W$ formano uno spazio vettoriale, che indichiamo con $\mathcal{L}(V, W)$. Il suo vettore nullo è l'applicazione nulla. Nell'@exr:space-of-maps ne trovi la dimensione.

## Un'applicazione lineare è determinata da una base

Un'applicazione lineare è un oggetto grande: ha un valore in ognuno degli infiniti vettori di $V$. Ma l'@eq:linear-combination-map mostra che i valori in pochi vettori determinano tutti gli altri. Se $\mathbf{v}_1, \dots, \mathbf{v}_n$ generano $V$, allora ogni $\mathbf{v}$ è una combinazione $\sum c_i\mathbf{v}_i$, e $T\mathbf{v} = \sum c_i\,T\mathbf{v}_i$. Per una [[basis|base]] possiamo anche scegliere liberamente i valori.

::: proposition prop:map-from-basis (Un'applicazione è determinata da una base)
Siano $\mathbf{v}_1, \dots, \mathbf{v}_n$ una base di $V$ e siano $\mathbf{w}_1, \dots, \mathbf{w}_n$ vettori qualsiasi di $W$. Esiste esattamente un'applicazione lineare $T \colon V \to W$ con $T\mathbf{v}_i = \mathbf{w}_i$ per $i = 1, \dots, n$.
:::

::: proof
Per la @prop:unique-combination, ogni $\mathbf{v}$ in $V$ è $c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ per un'unica lista di numeri $c_i$. Definiamo $T\mathbf{v} = c_1\mathbf{w}_1 + \dots + c_n\mathbf{w}_n$. Allora $T\mathbf{v}_i = \mathbf{w}_i$, perché $\mathbf{v}_i$ ha coefficiente 1 in posizione $i$ e 0 altrove. Se $\mathbf{u} = \sum a_i\mathbf{v}_i$ e $\mathbf{v} = \sum c_i\mathbf{v}_i$, allora $\mathbf{u} + \mathbf{v} = \sum (a_i + c_i)\mathbf{v}_i$, quindi $T(\mathbf{u} + \mathbf{v}) = \sum (a_i + c_i)\mathbf{w}_i = T\mathbf{u} + T\mathbf{v}$. Allo stesso modo $T(c\mathbf{v}) = c\,T\mathbf{v}$, quindi $T$ è lineare. Se $S$ è una seconda applicazione lineare con $S\mathbf{v}_i = \mathbf{w}_i$, allora per l'@eq:linear-combination-map $S\mathbf{v} = \sum c_i\,S\mathbf{v}_i = \sum c_i\mathbf{w}_i = T\mathbf{v}$ per ogni $\mathbf{v}$, quindi $S = T$.
:::

La base è necessaria in entrambe le metà della dimostrazione. Se i $\mathbf{v}_i$ non generano $V$, i valori su di essi non determinano $T$. Se sono linearmente dipendenti, i valori non possono essere scelti liberamente: per $\mathbf{v}_2 = 2\mathbf{v}_1$ un'applicazione lineare deve avere $T\mathbf{v}_2 = 2\,T\mathbf{v}_1$.

::: example ex:map-from-basis (Un'applicazione definita su una base)
Su $\mathcal{P}_2$ con la base $1, x, x^2$, cerchiamo l'applicazione lineare $T \colon \mathcal{P}_2 \to \mathbb{R}^2$ con $T1 = (1, 0)$, $Tx = (1, 1)$ e $Tx^2 = (0, 2)$. Per la @prop:map-from-basis ce n'è esattamente una, e $T(a + bx + cx^2) = a(1, 0) + b(1, 1) + c(0, 2) = (a + b,\ b + 2c)$. Per esempio $T(3 - x + x^2) = (2, 1)$.
:::

La libreria Lean di questo libro definisce un'applicazione lineare come una funzione con le due proprietà della @def:linear-map, e dimostra che questa è l'`IsLinearMap` di Mathlib. Mathlib lavora con il tipo `V →ₗ[K] W` delle applicazioni munite di una dimostrazione di linearità, su un campo qualsiasi `K`, e la libreria usa quel tipo dalla @sec:kernel-and-image in poi.

::: lean def:linear-map
:::

::: check chk:linear-maps
1. Quali di queste applicazioni da $\mathbb{R}^2$ a $\mathbb{R}^2$ sono lineari: $(x, y) \mapsto (y, x)$, $(x, y) \mapsto (x + 1, y)$, $(x, y) \mapsto (|x|, y)$, $(x, y) \mapsto (2x - y, 0)$?
2. Un'applicazione lineare $T$ da $\mathbb{R}^2$ a $\mathbb{R}^2$ ha $T(1, 1) = (3, 1)$ e $T(1, -1) = (1, -1)$. Calcola $T(2, 0)$ e $T(0, 1)$.
3. Dimostra che $p \mapsto xp$ è un'applicazione lineare da $\mathcal{P}_2$ a $\mathcal{P}_3$.
:::
