---
title: Numeri complessi
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/02-complex-numbers.md
source_hash: "cc41fcef"
translator: agent
reviewed_by: ""
---

Il quadrato di ogni numero reale è 0 o positivo. Perciò l'equazione $x^2 = -1$ non ha soluzione reale: la parabola $y = x^2$ non incontra mai la retta $y = -1$ (@fig:cx-square-graph). Bombelli però faceva calcoli con un numero $\sqrt{-1}$. Diamo ora a questo numero un nome, un simbolo e regole esatte.

::: figure fig:cx-square-graph {fig=s23-cx-square-graph width=0.75}
Le soluzioni reali di $x^2 = c$ sono le $x$ dei punti in cui la parabola $y = x^2$ incontra la retta $y = c$. (a) Per $c = 4$ ci sono due punti, con $x = -2$ e $x = 2$. (b) Per $c = -1$ non c'è alcun punto, perché un quadrato non è mai negativo.
:::

## L'unità immaginaria

Aggiungiamo ai numeri reali un nuovo numero, scritto $i$, con
$$ i^2 = -1. $$ {#eq:cx-i-squared}
Il numero $i$ non è un numero reale e non sta sulla retta dei numeri. Lo moltiplichiamo per numeri reali, gli sommiamo numeri reali e calcoliamo con le regole abituali dell'algebra. Ogni volta che appare $i^2$, lo sostituiamo con $-1$.

::: definition def:cx-number (Numero complesso)
Un **numero complesso** è un numero della forma
$$ z = a + bi, $$
dove $a$ e $b$ sono numeri reali e $i$ è l'**unità immaginaria**, con $i^2 = -1$. Il numero reale $a$ è la **parte reale** di $z$, scritta $\operatorname{Re} z$. Il numero reale $b$ è la **parte immaginaria** di $z$, scritta $\operatorname{Im} z$. Due numeri complessi sono uguali esattamente quando le loro parti reali sono uguali e le loro parti immaginarie sono uguali:
$$ a + bi = c + di \quad \text{esattamente quando} \quad a = c \text{ e } b = d. $$ {#eq:cx-equal}
L'insieme di tutti i numeri complessi si scrive $\mathbb{C}$.
:::

::: lean def:cx-number
:::

La forma $a + bi$ è la [forma algebrica]{.idx} di $z$. Scriviamo $a - bi$ per $a + (-b)i$, $a$ per $a + 0i$ e $bi$ per $0 + bi$. Quindi $3 - 2i$ ha parte reale 3 e parte immaginaria $-2$, e $5$ ha parte immaginaria 0.

Ogni numero reale $a$ è il numero complesso $a + 0i$. Perciò i numeri reali sono una parte dei numeri complessi. Un numero complesso con parte immaginaria 0 è reale. Un numero complesso con parte reale 0 e parte immaginaria diversa da 0, come $3i$ o $-i$, è **puramente immaginario**. La @fig:cx-sets mostra come $\mathbb{C}$ contenga tutti gli insiemi di numeri visti prima.

::: figure fig:cx-sets {fig=s23-cx-sets width=0.85}
I numeri naturali $\mathbb{N}$, i numeri interi $\mathbb{Z}$, i numeri razionali $\mathbb{Q}$, i numeri reali $\mathbb{R}$ e i numeri complessi $\mathbb{C}$. Ogni insieme contiene quello che lo precede. I numeri nell'anello colorato sono numeri complessi che non sono reali.
:::

::: example ex:cx-parts
| $z$ | $\operatorname{Re} z$ | $\operatorname{Im} z$ | tipo |
| --- | --- | --- | --- |
| $4 + 7i$ | 4 | 7 | né reale né puramente immaginario |
| $-\tfrac{1}{2} - 3i$ | $-\tfrac{1}{2}$ | $-3$ | né l'uno né l'altro |
| $\sqrt{2}$ | $\sqrt{2}$ | 0 | reale |
| $-6i$ | 0 | $-6$ | puramente immaginario |
| $i$ | 0 | 1 | puramente immaginario |
:::

::: pitfall pit:cx-imaginary-part (La parte immaginaria è un numero reale)
La parte immaginaria di $3 + 4i$ è 4, non $4i$. Entrambe le parti di un numero complesso sono numeri reali. Il numero $i$ serve a distinguere le due parti, ma non fa parte di $\operatorname{Im} z$. Con questa regola, $z = \operatorname{Re} z + (\operatorname{Im} z)\,i$ per ogni numero complesso $z$.
:::

L'@eq:cx-equal dice che un'equazione tra numeri complessi vale quanto due equazioni tra numeri reali. È così che da un'equazione complessa ricaviamo incognite reali.

::: example ex:cx-equal
Trova i numeri reali $x$ e $y$ tali che $(x + 2y) + (x - y)i = 5 + 2i$. Confronta le parti reali e le parti immaginarie:
$$ x + 2y = 5, \qquad x - y = 2. $$
Sottrai la seconda equazione dalla prima: $3y = 3$, quindi $y = 1$ e $x = 3$. Verifica: $(3 + 2) + (3 - 1)i = 5 + 2i$.
:::

::: remark rem:cx-pairs
Un numero complesso $a + bi$ è determinato dalla coppia di numeri reali $(a, b)$, e due numeri complessi sono uguali esattamente quando le loro coppie sono uguali. Molti testi, e la libreria Lean di questo libro, definiscono un numero complesso proprio come una coppia così. Il Capitolo 7 rappresenta la coppia $(a, b)$ come un punto del piano.
:::

È lecito aggiungere un nuovo numero ai numeri reali? Non possiamo rappresentare $i$ sulla retta dei numeri. Ma le regole della Sezione 3 non portano mai a una contraddizione: sono le regole per coppie di numeri reali, e queste esistono. Inoltre il Capitolo 7 dà a ogni numero complesso un posto nel piano.

::: check chk:cx-numbers
1. Scrivi la parte reale e la parte immaginaria di $-2 + 5i$, di $7$, di $-i$ e di $\frac{1 - 3i}{2}$.
2. Quali di questi numeri sono reali e quali sono puramente immaginari: $0 + 4i$, $\pi$, $2 - i$, $-\tfrac{1}{3}i$?
3. Trova i numeri reali $x$ e $y$ tali che $2x + (x + y)i = 6 + i$.
:::
