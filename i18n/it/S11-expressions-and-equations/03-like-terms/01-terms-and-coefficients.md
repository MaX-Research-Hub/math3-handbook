---
title: Termini e coefficienti
source: content/S11-expressions-and-equations/03-like-terms/01-terms-and-coefficients.md
source_hash: "bbfc3d42"
translator: agent
reviewed_by: ""
---

Leo copre un pavimento con 5 lastre quadrate di lato $x$ decimetri. Dalle lastre taglia 3 strisce, ognuna lunga $x$ e larga $1$, e aggiunge un pezzo piccolo di 7 decimetri quadrati. L'area che copre è $5x^2 - 3x + 7$ decimetri quadrati. L'espressione ha tre parti, indicate nella @fig:lik-terms.

::: figure fig:lik-terms {fig=s11-lik-terms width=0.6}
L'espressione $5x^2 - 3x + 7$ ha tre termini. Il segno davanti a un termine gli appartiene: il secondo termine è $-3x$, con coefficiente $-3$. L'ultimo termine non ha lettere.
:::

Possiamo leggere ogni segno meno come «aggiungi l'opposto»: $5x^2 - 3x + 7 = 5x^2 + (-3x) + 7$. Allora l'espressione è una somma di tre parti, e ogni parte ha un nome.

::: definition def:lik-term (Termine, coefficiente, termine noto) {lean="none: words for the parts of an expression, not a statement"}
Quando un'espressione è scritta come una somma, ogni parte che si aggiunge è un **termine**. In un termine che è un numero moltiplicato per delle lettere, il numero è il **coefficiente** del termine. Un termine senza lettere è un **termine noto**.
:::

::: example ex:lik-terms (Termini e coefficienti)
Indica i termini, i coefficienti e il termine noto.

- $4a + b - 9$ ha i termini $4a$, $b$ e $-9$. Il coefficiente di $4a$ è $4$. Il coefficiente di $b$ è $1$, perché $b = 1 \cdot b$. Il termine noto è $-9$.
- $7 - x$ ha i termini $7$ e $-x$. Il coefficiente di $-x$ è $-1$, perché $-x = (-1) \cdot x$.
- $\frac{x}{2} + 3xy$ ha i termini $\frac{x}{2}$ e $3xy$. Il coefficiente di $\frac{x}{2}$ è $\frac{1}{2}$, perché $\frac{x}{2} = \frac{1}{2} \cdot x$. Il coefficiente di $3xy$ è $3$. Non c'è un termine noto, e possiamo dire che è $0$.
:::

La parola «termine» si usa per le parti di una somma. Le parti di un prodotto sono i fattori. L'espressione $2 \cdot x \cdot y$ è un solo termine con i fattori $2$, $x$ e $y$. Anche l'espressione $3(x + 2)$ è un solo termine: è $3$ per una parentesi. Dentro la parentesi ci sono due termini, $x$ e $2$. Nella @sec:distributive-law impari a scrivere $3(x + 2)$ come somma di due termini.

::: pitfall pit:lik-sign-belongs (Il segno appartiene al termine che segue)
In $7 - 3x$ il coefficiente di $x$ è $-3$, non $3$. Se perdi il segno, perdi il significato: per $x = 2$ l'espressione $7 - 3x$ vale $1$, mentre $7 + 3x$ vale $13$. Quando sposti o copi un termine, porta con lui anche il suo segno.
:::

::: check chk:lik-terms
1. Scrivi i termini di $6m - 2n + 1$.
2. Qual è il coefficiente di $y$ in $8 - y$?
3. Qual è il termine noto di $3x^2 + x$?
4. Quanti termini ha $5(a - b)$?
:::
