---
title: Sottospazi
source: content/A1-linear-algebra/04-spaces/03-subspaces.md
source_hash: "b680125c"
translator: agent
reviewed_by: ""
---

Le successioni che obbediscono alla regola di Fibonacci vivono dentro lo spazio di tutte le successioni. Le soluzioni di $A\mathbf{x} = \mathbf{0}$ vivono dentro $\mathbb{R}^n$, e i polinomi vivono dentro le funzioni su $\mathbb{R}$. In ogni caso uno spazio vettoriale più piccolo sta dentro uno più grande e ne eredita le operazioni. Questa sezione dà un nome a tali insiemi e fornisce un breve criterio per riconoscerli.

::: definition def:subspace (Sottospazio)
Sia $V$ uno [[vector-space|spazio vettoriale]]. Un **sottospazio** di $V$ è un sottoinsieme $S$ di $V$ che è uno spazio vettoriale con l'addizione e la moltiplicazione per uno scalare di $V$.
:::

Per verificare la definizione così com'è, dovremmo controllare che le somme e i multipli di vettori di $S$ restino in $S$, trovare uno zero e gli opposti in $S$, e poi verificare le otto regole. Gran parte di questo lavoro è già fatta, perché le regole valgono per tutti i vettori di $V$ e i vettori di $S$ sono tra questi. Il teorema seguente si occupa della parte che resta.

::: theorem thm:subspace-test (Criterio per i sottospazi)
Sia $V$ uno spazio vettoriale. Un sottoinsieme $S$ di $V$ è un sottospazio se e solo se

1. $S$ contiene il vettore nullo $\mathbf{0}$ di $V$;
2. $\mathbf{u} + \mathbf{v}$ sta in $S$ per ogni $\mathbf{u}$ e $\mathbf{v}$ in $S$;
3. $c\mathbf{v}$ sta in $S$ per ogni $\mathbf{v}$ in $S$ e ogni numero reale $c$.
:::

::: proof
Supponiamo prima che $S$ sia un sottospazio. Le condizioni 2 e 3 valgono, perché le operazioni di $V$ devono dare vettori di $S$ quando $S$ è uno spazio vettoriale con esse. Per la condizione 1, sia $\mathbf{z}$ lo zero dello spazio vettoriale $S$. La regola 3 in $S$ dà $\mathbf{z} + \mathbf{z} = \mathbf{z}$, e questa è un'equazione in $V$, quindi $\mathbf{z} = \mathbf{0}$ per l'@eq:self-sum. Quindi $\mathbf{0}$ sta in $S$.

Ora supponiamo che le tre condizioni valgano. Per le condizioni 2 e 3 le operazioni di $V$ danno vettori di $S$ quando le applichiamo a vettori di $S$. Lo zero $\mathbf{0}$ sta in $S$ per la condizione 1. Per $\mathbf{v}$ in $S$, l'opposto $-\mathbf{v} = (-1)\mathbf{v}$ (@prop:scalar-rules) sta in $S$ per la condizione 3. Le otto regole valgono per tutti i vettori di $V$, quindi valgono per i vettori di $S$. Quindi $S$ è uno spazio vettoriale con le operazioni di $V$.
:::

Al posto della condizione 1 si può chiedere che $S$ non sia vuoto. Se $S$ contiene qualche vettore $\mathbf{v}$, allora la condizione 3 con $c = 0$ mette $0\mathbf{v} = \mathbf{0}$ in $S$. In pratica la condizione 1 è la verifica più rapida e la prima da provare: un insieme che non contiene $\mathbf{0}$ non è un sottospazio, e non c'è nient'altro da controllare.

Le condizioni 2 e 3 insieme dicono che $S$ è chiuso per combinazioni lineari. Se $\mathbf{v}_1, \dots, \mathbf{v}_k$ stanno in $S$, allora ogni $c_i\mathbf{v}_i$ sta in $S$ per la condizione 3, e la loro somma sta in $S$ per la condizione 2, usata $k - 1$ volte. Quindi un sottospazio contiene ogni combinazione lineare dei suoi vettori.

## Esempi

::: example ex:subspaces (Sottospazi)
1. In ogni spazio vettoriale $V$, l'insieme $\{\mathbf{0}\}$ e $V$ stesso sono sottospazi. Chiamiamo $\{\mathbf{0}\}$ il sottospazio nullo.
2. Sia $\mathbf{v} \neq \mathbf{0}$ in $\mathbb{R}^n$. La retta $\{t\mathbf{v} : t \in \mathbb{R}\}$ per l'origine è un sottospazio: contiene $0\mathbf{v} = \mathbf{0}$, e $s\mathbf{v} + t\mathbf{v} = (s + t)\mathbf{v}$ e $c(t\mathbf{v}) = (ct)\mathbf{v}$ vi appartengono.
3. Sia $A$ una matrice $m \times n$. Le soluzioni di $A\mathbf{x} = \mathbf{0}$ formano un sottospazio di $\mathbb{R}^n$. Contiene $\mathbf{0}$, e le condizioni 2 e 3 valgono per la @prop:homogeneous-closed. La @sec:column-and-null-space lo chiama spazio nullo di $A$.
4. Le matrici simmetriche $n \times n$ formano un sottospazio di $\mathbb{R}^{n \times n}$. La matrice nulla è simmetrica, e se $A^{\mathsf T} = A$ e $B^{\mathsf T} = B$, allora $(A + B)^{\mathsf T} = A^{\mathsf T} + B^{\mathsf T} = A + B$ e $(cA)^{\mathsf T} = cA^{\mathsf T} = cA$.
5. Ogni $\mathcal{P}_n$ è un sottospazio di $\mathcal{P}$, e $\mathcal{P}$ è un sottospazio di $\mathcal{F}(\mathbb{R})$, con le operazioni sui valori.
6. I polinomi $p$ in $\mathcal{P}_2$ con $p(1) = 0$ formano un sottospazio. Il polinomio nullo ha valore 0 in 1, e se $p(1) = q(1) = 0$, allora $(p + q)(1) = 0 + 0 = 0$ e $(cp)(1) = c \cdot 0 = 0$.
7. Le successioni che obbediscono alla regola di Fibonacci (@eq:fibonacci-rule) formano un sottospazio dello spazio delle successioni, per l'@ex:fibonacci-sum.
:::

Nell'esempio 6 la condizione $p(1) = 0$ è un'equazione lineare nei coefficienti: $a_0 + a_1 + a_2 = 0$. Nell'esempio 4 la condizione $A^{\mathsf T} = A$ è un elenco di equazioni lineari $a_{ij} - a_{ji} = 0$. La regola di Fibonacci è un elenco di equazioni lineari $a_{k+2} - a_{k+1} - a_k = 0$, una per ogni $k$. In tutti questi casi il sottospazio è l'insieme delle soluzioni di equazioni lineari omogenee, e la dimostrazione della @prop:homogeneous-closed vale per esso. Quando il membro di destra di un'equazione non è 0, l'insieme non soddisfa la condizione 1. I polinomi con $p(1) = 1$ non formano un sottospazio, poiché il polinomio nullo ha $p(1) = 0$.

La @fig:subspace-or-not mostra quattro sottoinsiemi del piano, un sottospazio e tre insiemi che non lo sono. Ogni insieme che fallisce viola una condizione diversa del criterio.

::: figure fig:subspace-or-not {fig=a1-subspace-or-not width=0.95}
Un sottospazio di $\mathbb{R}^2$ e tre sottoinsiemi che non sono sottospazi. (a) La retta $y = x/2$ per l'origine contiene $\mathbf{u}$, $\mathbf{v}$ e $\mathbf{u} + \mathbf{v}$. (b) La retta $y = x/2 + 1$ non contiene $\mathbf{0}$, e la somma di due suoi punti, il punto vuoto, è fuori dalla retta. (c) L'unione dei due assi contiene $\mathbf{u}$ e $\mathbf{v}$ ma non $\mathbf{u} + \mathbf{v}$. (d) Il quadrante $x \ge 0$, $y \ge 0$ è chiuso per somme ma contiene $\mathbf{v}$ e non $-\mathbf{v}$.
:::

::: example ex:not-subspaces (Sottoinsiemi che non superano il criterio)
1. La retta $y = x/2 + 1$ non soddisfa la condizione 1. Non soddisfa nemmeno la condizione 2: $(-1.6, 0.2)$ e $(0.8, 1.4)$ vi appartengono, ma la loro somma $(-0.8, 1.6)$ ha $x/2 + 1 = 0.6 \neq 1.6$.
2. L'unione dell'asse $x$ e dell'asse $y$ contiene $\mathbf{0}$ ed è chiusa per multipli, poiché un multiplo di un punto su un asse resta su quell'asse. Non soddisfa la condizione 2: $(1, 0) + (0, 1) = (1, 1)$ non sta su nessuno dei due assi.
3. Il quadrante dei vettori $(x, y)$ con $x \ge 0$ e $y \ge 0$ contiene $\mathbf{0}$ ed è chiuso per somme. Non soddisfa la condizione 3: $(-1)(1, 1) = (-1, -1)$ non vi appartiene.
4. I vettori di $\mathbb{R}^2$ a componenti intere contengono $\mathbf{0}$ e sono chiusi per somme e opposti, ma $\tfrac12 (1, 0)$ non è tra essi. Non soddisfano la condizione 3.
:::

::: pitfall pit:sums-not-enough
La chiusura per somme non rende un insieme un sottospazio, e nemmeno la chiusura per multipli. Gli esempi 3 e 4 qui sopra sono chiusi per somme e non soddisfano la condizione 3, e l'esempio 2 è chiuso per multipli e non soddisfa la condizione 2. Controlla tutte e tre le condizioni, e con vettori arbitrari di $S$ e numeri arbitrari $c$, non con pochi scelti a caso. Una verifica su una sola coppia di vettori può mostrare che un insieme non è un sottospazio, ma non può mostrare che lo è.
:::

::: remark rem:subspaces-of-r3
I sottospazi di $\mathbb{R}^2$ sono il sottospazio nullo, le rette per l'origine e $\mathbb{R}^2$ stesso (@exr:subspaces-of-plane). I sottospazi di $\mathbb{R}^3$ sono il sottospazio nullo, le rette per l'origine, i piani per l'origine e $\mathbb{R}^3$. Una retta o un piano che non passa per l'origine non è mai un sottospazio, poiché non contiene $\mathbf{0}$. La dimostrazione che non esistono altri sottospazi di $\mathbb{R}^3$ usa la dimensione del Capitolo 5.
:::

La libreria Lean di questo libro enuncia la definizione per un sottoinsieme `S` di `V`. L'insieme è un sottospazio quando è l'insieme dei vettori di un `Submodule` di Mathlib, la forma Mathlib di un sottospazio. La libreria enuncia il criterio per i sottospazi con le tre condizioni del testo e lo dimostra in entrambe le direzioni. Vale su un campo qualsiasi `K` al posto di $\mathbb{R}$, come fa la @sec:other-fields.

::: lean thm:subspace-test
:::

::: check chk:subspaces
1. L'insieme dei vettori $(x, y, z)$ di $\mathbb{R}^3$ con $x + y + z = 0$ è un sottospazio? E con $x + y + z = 1$? E con $xyz = 0$?
2. L'insieme delle matrici $2 \times 2$ con traccia $a_{11} + a_{22} = 0$ è un sottospazio di $\mathbb{R}^{2 \times 2}$?
3. L'insieme dei polinomi in $\mathcal{P}_3$ con $p(0) = p(1)$ è un sottospazio? E con $p(0) = 1$?
:::
