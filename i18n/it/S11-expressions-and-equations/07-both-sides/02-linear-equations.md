---
title: Equazioni di primo grado
source: content/S11-expressions-and-equations/07-both-sides/02-linear-equations.md
source_hash: "0c38bd04"
translator: agent
reviewed_by: ""
---

Guarda l'equazione $5x - 3 = 2x + 9$ nella @fig:bot-form. Ogni membro è un'[[linear-expression|espressione di primo grado]]: un numero per $x$, più un numero. Quindi l'equazione è fissata da quattro numeri: i due [[coefficient|coefficienti]] di $x$ e i due [[constant-term|termini noti]].

::: figure fig:bot-form {fig=s11-bot-form width=0.5}
L'equazione $5x - 3 = 2x + 9$ ha la forma $ax + b = cx + d$. Le caselle mostrano i quattro numeri $a = 5$, $b = -3$, $c = 2$ e $d = 9$.
:::

Ogni equazione di questo capitolo ha questa forma. Le diamo un nome.

::: definition def:bot-linear-equation (Equazione di primo grado)
Un'**equazione di primo grado** nell'incognita $x$ è un'equazione della forma $ax + b = cx + d$, dove $a$, $b$, $c$ e $d$ sono numeri. Diciamo di primo grado anche un'equazione che prende questa forma dopo aver semplificato ogni membro.
:::

::: lean def:bot-linear-equation
:::

Un'equazione di primo grado si dice anche «lineare», dalla parola «linea». Nella @sec:tables-and-graphs vedi che ogni membro di un'equazione di primo grado dà una retta su un grafico.

::: example ex:bot-linear (Equazioni di primo grado)
Ogni equazione è di primo grado. Scriviamo i quattro numeri $a$, $b$, $c$, $d$.

- $3x + 4 = x + 10$: $a = 3$, $b = 4$, $c = 1$, $d = 10$.
- $7 - 2x = x + 1$: scrivi il primo membro come $-2x + 7$. Allora $a = -2$, $b = 7$, $c = 1$, $d = 1$.
- $4x = 20$: $a = 4$, $b = 0$, $c = 0$, $d = 20$. Il secondo membro ha $0 \cdot x$.
- $\frac{x}{2} + 1 = 5$: $a = \frac{1}{2}$, $b = 1$, $c = 0$, $d = 5$.
- $2(x + 3) = x + 8$: [[expand|sviluppa]] la parentesi per ottenere $2x + 6 = x + 8$. Allora $a = 2$, $b = 6$, $c = 1$, $d = 8$.
:::

Non tutte le equazioni sono di primo grado. L'equazione $x^2 = 2x$ contiene il quadrato dell'incognita, e nessuna mossa di questo capitolo lo elimina. La @fig:bot-square-table mostra i due membri per alcuni numeri.

::: figure fig:bot-square-table {fig=s11-bot-square-table width=0.7}
I due membri di $x^2 = 2x$ coincidono per $x = 0$ e per $x = 2$. L'equazione ha esattamente due soluzioni, quindi non è di primo grado.
:::

::: example ex:bot-not-linear (Equazioni non di primo grado)
- $x^2 = 2x$ contiene il quadrato $x^2$. Le sue soluzioni sono $0$ e $2$.
- $\frac{1}{x} = 4$ ha l'incognita a denominatore. La sua soluzione è $\frac{1}{4}$, ma l'equazione non è della forma $ax + b = cx + d$.
- $3x + 4$ non è affatto un'equazione. È un'espressione, senza il segno «$=$».
:::

## Una soluzione

Il metodo della bilancia funziona per ogni equazione di primo grado con $a \ne c$, cioè quando i due membri hanno un numero diverso di incognite. Dà esattamente una soluzione, che possiamo scrivere con i quattro numeri.

::: proposition prop:bot-one-solution (Una soluzione quando i coefficienti sono diversi)
Siano $a$, $b$, $c$, $d$ numeri con $a \ne c$. Allora l'equazione $ax + b = cx + d$ ha esattamente una soluzione, il numero $x = \frac{d - b}{a - c}$.
:::

::: proof
Facciamo i passi del metodo della bilancia con le lettere. Togli $cx$ da entrambi i membri. Ottieni $(a - c)x + b = d$, perché $ax - cx = (a - c)x$. Togli $b$ da entrambi i membri: $(a - c)x = d - b$. Il numero $a - c$ non è zero, quindi possiamo dividere entrambi i membri per esso: $x = \frac{d - b}{a - c}$. Ogni passo dà un'equazione equivalente. Quindi la prima equazione e l'ultima hanno lo stesso insieme delle soluzioni. L'ultima equazione ha esattamente una soluzione, quindi anche la prima ne ha esattamente una.
:::

::: lean prop:bot-one-solution
:::

Per $3x + 4 = x + 10$ la formula dà $x = \frac{10 - 4}{3 - 1} = \frac{6}{2} = 3$, come con la bilancia. Non serve imparare la formula a memoria. La formula mostra che il metodo finisce sempre, e che la risposta può essere una frazione o un numero negativo.

::: example ex:bot-negative (Una soluzione negativa)
Risolvi $2x + 9 = 5x + 15$.

Passo 1. Togli $2x$ da entrambi i membri: $9 = 3x + 15$.

Passo 2. Togli 15 da entrambi i membri: $-6 = 3x$.

Passo 3. Dividi entrambi i membri per 3: $x = -2$.

Passo 4. Verifica: $2 \cdot (-2) + 9 = 5$ e $5 \cdot (-2) + 15 = 5$.
:::

Una bilancia non può mostrare un numero negativo di biglie, ma i simboli sì. D'ora in poi ci fidiamo dei simboli e usiamo la bilancia come immagine della regola «la stessa cosa su entrambi i membri».

E se $a = c$? Allora le incognite spariscono da entrambi i membri insieme, e ottieni un'equazione senza incognita, come $5 = 2$ o $4 = 4$. Il Capitolo 12 mostra che cosa ci dice un'equazione così.

::: pitfall pit:bot-linear-look (Un quadrato che sparisce)
L'equazione $x(x + 1) = x^2 + 5$ non è di primo grado, perché entrambi i membri hanno il quadrato $x^2$. Non arrenderti subito. Sviluppa il primo membro: $x^2 + x = x^2 + 5$. Togli $x^2$ da entrambi i membri: $x = 5$. Questa è un'equazione di primo grado equivalente, quindi l'unica soluzione è $5$. Verifica: $5 \cdot 6 = 30$ e $25 + 5 = 30$.
:::

::: check chk:bot-linear
1. Scrivi i quattro numeri $a$, $b$, $c$, $d$ di $6 - x = 3x + 2$.
2. Quali di queste equazioni sono di primo grado: $2x + 1 = x$, $x^2 + 1 = 10$, $3(x - 1) = 2x$?
3. Usa la formula della @prop:bot-one-solution per $4x + 1 = x + 7$. Poi verifica la tua risposta.
:::
