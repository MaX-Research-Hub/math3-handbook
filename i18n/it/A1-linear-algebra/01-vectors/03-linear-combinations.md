---
title: Combinazioni lineari e sottospazio generato
source: content/A1-linear-algebra/01-vectors/03-linear-combinations.md
source_hash: "b6711445"
translator: agent
reviewed_by: ""
---

Torniamo al robot dell'inizio del capitolo. Può fare la mossa $\mathbf{u} = (2, 1)$ e la mossa $\mathbf{v} = (1, 3)$ quante volte vuole. Dopo $a$ mosse $\mathbf{u}$ e $b$ mosse $\mathbf{v}$ si trova in $a\mathbf{u} + b\mathbf{v}$. La domanda è quindi se esistano numeri $a$ e $b$ tali che
$$ a(2, 1) + b(1, 3) = (8, 9). $$
Confrontiamo le componenti: $2a + b = 8$ e $a + 3b = 9$. La prima equazione dà $b = 8 - 2a$; la sostituiamo nella seconda e otteniamo $a + 24 - 6a = 9$, quindi $a = 3$ e $b = 2$. Il robot arriva con tre mosse $\mathbf{u}$ e due mosse $\mathbf{v}$, in qualsiasi ordine. La @fig:grid-of-combinations mostra un percorso.

::: figure fig:grid-of-combinations {fig=a1-grid-of-combinations width=0.7}
I punti $a\mathbf{u} + b\mathbf{v}$ con $a$ e $b$ interi, per $\mathbf{u} = (2, 1)$ e $\mathbf{v} = (1, 3)$. Formano una griglia inclinata. Il percorso $\mathbf{u}, \mathbf{u}, \mathbf{u}, \mathbf{v}, \mathbf{v}$ termina in $3\mathbf{u} + 2\mathbf{v} = (8, 9)$.
:::

::: definition def:linear-combination (Combinazione lineare)
Siano $\mathbf{v}_1, \dots, \mathbf{v}_k$ vettori in $\mathbb{R}^n$. Una **combinazione lineare** di $\mathbf{v}_1, \dots, \mathbf{v}_k$ è un vettore
$$ c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \dots + c_k\mathbf{v}_k $$
con numeri reali $c_1, \dots, c_k$. I numeri $c_i$ sono i [coefficienti]{.idx} della combinazione.
:::

Il robot ha usato numeri interi come coefficienti. La definizione ammette tutti i numeri reali: mezza mossa, oppure una mossa all'indietro. Con coefficienti reali il robot può raggiungere ogni punto del piano. Per raggiungere $(x, y)$ servono
$$ 2a + b = x, \qquad a + 3b = y, $$
e gli stessi passaggi di prima danno
$$ a = \frac{3x - y}{5}, \qquad b = \frac{2y - x}{5}. $$
Sostituiamo per verificare: $2a + b = (6x - 2y + 2y - x)/5 = x$ e $a + 3b = (3x - y + 6y - 3x)/5 = y$. Solo con coefficienti interi il robot non può raggiungere $(1, 0)$: lì $a = \tfrac35$ e $b = -\tfrac15$, e questi sono gli unici coefficienti che funzionano.

::: definition def:span (Sottospazio generato)
Siano $\mathbf{v}_1, \dots, \mathbf{v}_k$ vettori in $\mathbb{R}^n$. Il loro **sottospazio generato** è l'[[set>|insieme]] di tutte le loro combinazioni lineari:
$$ \operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k) = \{\, c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k : c_1, \dots, c_k \in \mathbb{R} \,\}. $$
:::

In Lean il sottospazio generato è l'insieme dei vettori $\mathbf{x}$ per i quali esiste un elenco $c$ di numeri per cui la combinazione è $\mathbf{x}$:

::: lean def:span
:::

Il calcolo sopra mostra che $\operatorname{span}((2, 1), (1, 3)) = \mathbb{R}^2$.

::: example ex:span-of-one-vector (Il sottospazio generato da un vettore)
Il sottospazio generato da un vettore $\mathbf{v}$ è l'insieme dei suoi multipli $c\mathbf{v}$. Se $\mathbf{v} \neq \mathbf{0}$, è la retta per l'origine nella direzione di $\mathbf{v}$, come nella @fig:scalar-multiples. Il sottospazio generato da $\mathbf{0}$ è l'insieme $\{\mathbf{0}\}$, un solo punto.
:::

In $\mathbb{R}^3$ c'è spazio per una terza direzione. Prendiamo $\mathbf{w}_1 = (1, 0, 1)$ e $\mathbf{w}_2 = (0, 1, 1)$. Una combinazione è $a\mathbf{w}_1 + b\mathbf{w}_2 = (a, b, a + b)$: la sua terza componente è la somma delle prime due. Quindi il sottospazio generato è il piano $x + y - z = 0$, disegnato nella @fig:span-line-plane.

::: figure fig:span-line-plane {fig=a1-span-line-plane width=0.95}
Sottospazi generati in $\mathbb{R}^3$. In (a) i multipli di $\mathbf{w}_1 = (1, 0, 1)$ riempiono una retta per l'origine. In (b) le combinazioni di $\mathbf{w}_1$ e $\mathbf{w}_2 = (0, 1, 1)$ riempiono il piano $x + y - z = 0$; la diagonale del parallelogramma è $\mathbf{w}_1 + \mathbf{w}_2$.
:::

::: example ex:three-vectors (Un terzo vettore, nel piano o fuori)
Aggiungiamo $\mathbf{w}_3 = (1, 1, 2)$. Poiché $\mathbf{w}_3 = \mathbf{w}_1 + \mathbf{w}_2$, ogni combinazione di $\mathbf{w}_1, \mathbf{w}_2, \mathbf{w}_3$ è una combinazione solo di $\mathbf{w}_1$ e $\mathbf{w}_2$:
$$ a\mathbf{w}_1 + b\mathbf{w}_2 + c\mathbf{w}_3 = (a + c)\mathbf{w}_1 + (b + c)\mathbf{w}_2 . $$
Il sottospazio generato resta il piano. Aggiungiamo $\mathbf{e}_3 = (0, 0, 1)$ al posto di $\mathbf{w}_3$. Le sue componenti danno $0 + 0 - 1 \neq 0$, quindi è fuori dal piano, e ora ogni vettore di $\mathbb{R}^3$ è una combinazione:
$$ (x, y, z) = x\mathbf{w}_1 + y\mathbf{w}_2 + (z - x - y)\mathbf{e}_3 . $$
Quindi $\operatorname{span}(\mathbf{w}_1, \mathbf{w}_2, \mathbf{e}_3) = \mathbb{R}^3$. La @fig:three-vectors mostra i due casi.
:::

::: figure fig:three-vectors {fig=a1-three-vectors width=0.8}
Un terzo vettore. In (a) il vettore $\mathbf{w}_3 = (1, 1, 2)$ è la diagonale del parallelogramma su $\mathbf{w}_1$ e $\mathbf{w}_2$, quindi sta nel loro piano e non aggiunge nulla al loro sottospazio generato. In (b) il vettore $\mathbf{e}_3 = (0, 0, 1)$ esce dal piano; il segmento tratteggiato scende dalla sua punta al piano.
:::

I vettori $\mathbf{e}_1 = (1, 0, 0)$, $\mathbf{e}_2 = (0, 1, 0)$, $\mathbf{e}_3 = (0, 0, 1)$ sono i [vettori della base canonica]{.idx} di $\mathbb{R}^3$, e $(x, y, z) = x\mathbf{e}_1 + y\mathbf{e}_2 + z\mathbf{e}_3$. In $\mathbb{R}^n$ il vettore $\mathbf{e}_i$ ha la componente $i$ uguale a 1 e tutte le altre componenti uguali a 0.

Non tutte le coppie di vettori di $\mathbb{R}^2$ generano il piano. I vettori $(1, 2)$ e $(2, 4)$ stanno entrambi sulla retta $y = 2x$, e così anche ogni combinazione $a(1, 2) + b(2, 4) = (a + 2b)(1, 2)$. Il loro sottospazio generato è quella retta, e $(8, 9)$ non vi appartiene, perché $9 \neq 2 \cdot 8$.

## Che cosa contiene un sottospazio generato

Un sottospazio generato è chiuso: con somme e multipli non se ne esce. Questa è la proprietà che il Capitolo 4 trasforma nella definizione di sottospazio.

::: proposition prop:span-closed (Un sottospazio generato è chiuso rispetto a somme e multipli)
Sia $S = \operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$ per vettori $\mathbf{v}_1, \dots, \mathbf{v}_k$ in $\mathbb{R}^n$. Allora:

1. $S$ contiene $\mathbf{0}$ e ogni $\mathbf{v}_i$;
2. se $\mathbf{x}$ e $\mathbf{y}$ appartengono a $S$, allora $\mathbf{x} + \mathbf{y}$ appartiene a $S$;
3. se $\mathbf{x}$ appartiene a $S$ e $c$ è un numero reale, allora $c\mathbf{x}$ appartiene a $S$.
:::

::: proof
Per la parte 1, con tutti i coefficienti uguali a 0 si ottiene $\mathbf{0}$, e con coefficiente 1 per $\mathbf{v}_i$ e 0 per gli altri si ottiene $\mathbf{v}_i$. Per la parte 2, scriviamo $\mathbf{x} = a_1\mathbf{v}_1 + \dots + a_k\mathbf{v}_k$ e $\mathbf{y} = b_1\mathbf{v}_1 + \dots + b_k\mathbf{v}_k$. Per le regole della @prop:vector-arithmetic,
$$ \mathbf{x} + \mathbf{y} = (a_1 + b_1)\mathbf{v}_1 + \dots + (a_k + b_k)\mathbf{v}_k , $$
che è una combinazione lineare, quindi appartiene a $S$. Per la parte 3, le stesse regole danno $c\mathbf{x} = (c a_1)\mathbf{v}_1 + \dots + (c a_k)\mathbf{v}_k$, che appartiene a $S$.
:::

L'@ex:three-vectors mostra un primo caso di una domanda che ritorna in molti capitoli. Il vettore $\mathbf{w}_3$ è una combinazione di $\mathbf{w}_1$ e $\mathbf{w}_2$, quindi non aggiunge una nuova direzione; $\mathbf{e}_3$ non lo è, quindi ne aggiunge una. Il Capitolo 5 chiama questa proprietà [[linear-independence>|indipendenza lineare]] e la rende precisa. Il Capitolo 2 fornisce un metodo che stabilisce se un vettore appartiene al sottospazio generato da un elenco qualsiasi di vettori. È l'eliminazione che abbiamo fatto a mano per il robot.

::: pitfall
Il sottospazio generato da due vettori non è sempre un piano. Se un vettore è multiplo dell'altro, il sottospazio generato è una retta, e se entrambi sono $\mathbf{0}$, è il singolo punto $\mathbf{0}$. Controlla se sono multipli prima di dire «piano».
:::

::: pitfall
Un sottospazio generato contiene sempre $\mathbf{0}$. Quindi una retta o un piano che non passa per l'origine, come $x + y = 1$, non è il sottospazio generato da nessun vettore.
:::

::: check chk:linear-combinations
1. Scrivi $(5, 5)$ come combinazione lineare di $(2, 1)$ e $(1, 3)$.
2. $(1, 1, 1)$ appartiene a $\operatorname{span}((1, 0, 1), (0, 1, 1))$?
3. Descrivi $\operatorname{span}((1, -1), (-3, 3))$.
:::
