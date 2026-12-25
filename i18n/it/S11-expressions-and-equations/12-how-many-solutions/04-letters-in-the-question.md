---
title: Lettere nella domanda
source: content/S11-expressions-and-equations/12-how-many-solutions/04-letters-in-the-question.md
source_hash: "3fb9bce7"
translator: agent
reviewed_by: ""
---

Una classe riceve il compito «risolvi $ax = 6$». Uno studente prende $a = 2$ e trova $x = 3$. Un altro prende $a = 3$ e trova $x = 2$. Un terzo prende $a = 0$ e non trova soluzioni. Qui la lettera $a$ non è l'incognita. Rappresenta un numero fissato prima di risolvere, e ogni valore di $a$ dà un'equazione diversa. La @fig:how-param-lines mostra alcune di queste equazioni su un grafico. La soluzione è la $x$ del punto in cui la retta $y = ax$ incontra la retta $y = 6$.

::: figure fig:how-param-lines {fig=s11-how-param-lines width=0.6}
Le rette $y = ax$ con $a = -2$, $1$, $2$ e $3$ incontrano la retta $y = 6$ in $x = \frac{6}{a}$. Per $a = 0$ la retta $y = 0x$ è l'asse $x$, che non incontra mai $y = 6$.
:::

## Una lettera fissata

::: definition def:how-parameter (Parametro) {lean="none: a word for a use of letters, not a statement"}
Un **parametro** è una lettera in un'equazione che rappresenta un numero fissato, che non cerchiamo. Ogni valore del parametro dà un'equazione. L'[[unknown|incognita]] è la lettera che cerchiamo.
:::

In $ax = 6$, la lettera $a$ è il parametro e $x$ è l'incognita. Risolvere un'equazione con un parametro significa trovare l'insieme delle soluzioni per ogni valore del parametro. Il teorema della @sec:the-form-ax-equals-b ti dice dove guardare: ai valori che rendono il coefficiente di $x$ uguale a $0$.

::: example ex:how-ax-six (L'equazione ax = 6)
Passo 1: trova i valori speciali. Il coefficiente di $x$ è $a$. È $0$ solo per $a = 0$.

Passo 2: il caso $a \ne 0$. Per la parte (a) del teorema, l'unica soluzione è $x = \frac{6}{a}$.

Passo 3: il caso $a = 0$. L'equazione è $0x = 6$. Per la parte (b), non ci sono soluzioni.
:::

La @fig:how-param-table elenca le soluzioni per alcuni valori del parametro. Elenca anche una seconda equazione, $(k - 2)x = k - 2$, con il parametro $k$.

::: figure fig:how-param-table {fig=s11-how-param-table width=0.75}
In alto: la soluzione di $ax = 6$ da $a = -3$ a $3$. Nella colonna incorniciata, $a = 0$, non ci sono soluzioni. In basso: la soluzione di $(k - 2)x = k - 2$ da $k = 0$ a $4$. Nella colonna incorniciata, $k = 2$, ogni numero è una soluzione.
:::

::: example ex:how-k-minus-two (L'equazione (k - 2)x = k - 2)
Passo 1: trova i valori speciali. Il coefficiente di $x$ è $k - 2$. È $0$ solo per $k = 2$.

Passo 2: il caso $k \ne 2$. Allora $k - 2 \ne 0$, quindi puoi dividere per esso. L'unica soluzione è $x = \frac{k - 2}{k - 2} = 1$.

Passo 3: il caso $k = 2$. L'equazione è $0x = 0$, un'identità. Ogni numero è una soluzione.
:::

Quindi per questa equazione la risposta ha due casi: una soluzione, $x = 1$, per ogni $k \ne 2$, e ogni numero per $k = 2$.

## Un piano per un'equazione con un parametro

::: example ex:how-m-plan (Un parametro in entrambi i membri)
Risolvi $mx + 4 = 2x + m$ rispetto all'incognita $x$, per ogni valore del parametro $m$.

$$
\begin{aligned} mx + 4 &= 2x + m && \text{l'equazione} \\ mx - 2x + 4 &= m && \text{Passo 1: togli } 2x \text{ da entrambi i membri} \\ (m - 2)x &= m - 4 && \text{Passo 2: togli } 4 \text{ da entrambi i membri, raccogli } x \end{aligned}
$$

Passo 3: il caso $m \ne 2$. L'unica soluzione è $x = \frac{m - 4}{m - 2}$. Per esempio, $m = 6$ dà $x = \frac{2}{4} = \frac{1}{2}$. Verifica: $6 \cdot \frac{1}{2} + 4 = 7$ e $2 \cdot \frac{1}{2} + 6 = 7$.

Passo 4: il caso $m = 2$. L'equazione è $0x = -2$, quindi non ci sono soluzioni.
:::

Il piano ha quattro passi. Porta l'equazione alla forma $ax = b$, dove $a$ e $b$ sono espressioni nel parametro. Trova i valori del parametro che rendono $a$ uguale a $0$. Per gli altri valori, dividi per $a$. Per ogni valore speciale, guarda $b$ e usa la parte (b) o (c) del teorema.

::: example ex:how-not-parameter (Un caso diverso: la stessa lettera come incognita)
Fai una nuova domanda su $ax = 6$: per quali valori di $a$ il numero $x = 2$ è una soluzione? Ora $x$ vale $2$, e risolvi $2a = 6$ rispetto ad $a$. La risposta è $a = 3$. In questa domanda, $a$ è l'incognita e non un parametro. È la domanda, non il nome, a decidere se una lettera è un parametro o un'incognita.
:::

::: pitfall pit:how-divide-by-parameter (Non dividere per un parametro che può essere 0)
Da $(k - 2)x = k - 2$, uno studente divide per $k - 2$ e scrive «$x = 1$» per ogni $k$. Così salta il caso $k = 2$, dove la divisione è per $0$ e ogni numero è una soluzione. Prima di dividere per un'espressione che contiene il parametro, trova i valori che la rendono $0$.
:::

::: pitfall pit:how-every-case (Dai una risposta per ogni valore)
La risposta «$x = \frac{6}{a}$» non è completa per $ax = 6$, perché non dice nulla su $a = 0$. Scrivi la risposta come un elenco di casi che copre ogni valore del parametro, come nell'@ex:how-ax-six.
:::

::: check chk:how-parameter
1. Risolvi $px = 10$ per ogni valore del parametro $p$.
2. Per quale valore di $t$ l'equazione $(t + 1)x = 3$ non ha soluzione?
3. Risolvi $(c - 5)x = 2c - 10$ per ogni valore di $c$.
4. In $bx = 12$, per quale $b$ la soluzione è $x = 4$?
:::
