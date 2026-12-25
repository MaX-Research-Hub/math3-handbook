---
title: Eliminare i denominatori
source: content/S11-expressions-and-equations/08-fractions-brackets/02-clearing-fractions.md
source_hash: "940306fa"
translator: agent
reviewed_by: ""
---

Un terzo di un numero e un quarto dello stesso numero danno 7. Qual è il numero? L'equazione è $\frac{x}{3} + \frac{x}{4} = 7$. La @fig:fra-bar-thirds la mostra come [[bar-model|schema a barre]]. Dividi la barra $x$ in 12 parti uguali, perché 12 è multiplo di 3 e di 4. Un terzo della barra sono 4 parti, un quarto sono 3 parti. Insieme fanno 7 parti, e queste valgono 7, quindi ogni parte è 1. Il numero è 12.

::: figure fig:fra-bar-thirds {fig=s11-fra-bar-thirds width=0.8}
La barra $x$ divisa in 12 parti uguali. Le linee spesse la dividono in terzi. Un terzo sono 4 parti e un quarto sono 3 parti, quindi $\frac{x}{3} + \frac{x}{4}$ sono 7 parti. Queste 7 parti valgono 7, quindi una parte è 1 e $x = 12$.
:::

Ogni parte della barra ha grandezza $\frac{x}{12}$. Contare in dodicesimi equivale a moltiplicare per 12. Fallo con l'equazione: moltiplica entrambi i membri per 12. Ogni frazione diventa un multiplo intero di $x$, come mostra la @fig:fra-times12.

::: figure fig:fra-times12 {fig=s11-fra-times12 width=0.6}
Moltiplica ogni termine di $\frac{x}{3} + \frac{x}{4} = 7$ per 12. Allora $12 \cdot \frac{x}{3} = 4x$, $12 \cdot \frac{x}{4} = 3x$ e $12 \cdot 7 = 84$. La nuova equazione non ha più frazioni.
:::

La nuova equazione è $4x + 3x = 84$, quindi $7x = 84$ e $x = 12$. Moltiplicare entrambi i membri per un numero diverso da 0 dà un'equazione equivalente, quindi le soluzioni non cambiano.

::: definition def:fra-clear (Eliminare i denominatori) {lean="none: a name for a step; the fact behind it is that multiplying both sides by a nonzero number gives an equivalent equation"}
**Eliminare i denominatori** di un'equazione significa moltiplicare entrambi i membri per un multiplo comune di tutti i denominatori. Si moltiplica ogni termine di entrambi i membri. La nuova equazione non ha più frazioni e ha le stesse soluzioni.
:::

Va bene qualsiasi multiplo comune, ma con il minimo comune multiplo i numeri restano piccoli. Per $\frac{x}{3} + \frac{x}{4} = 7$ puoi anche moltiplicare per 24. Ottieni $8x + 6x = 168$, e di nuovo $x = 12$.

::: example ex:fra-clear (Eliminare, sviluppare, risolvere)
Risolvi $\frac{x + 1}{2} - \frac{x}{5} = 2$.

I denominatori sono 2 e 5. Il loro minimo comune multiplo è 10.

$$
\begin{aligned} \frac{x + 1}{2} - \frac{x}{5} &= 2 && \text{l'equazione} \\ 5(x + 1) - 2x &= 20 && \text{moltiplica ogni termine per } 10 \\ 5x + 5 - 2x &= 20 && \text{sviluppa la parentesi} \\ 3x + 5 &= 20 && \text{riduci i termini simili} \\ 3x &= 15 && \text{togli } 5 \\ x &= 5 && \text{dividi per } 3 \end{aligned}
$$

Verifica: $\frac{5 + 1}{2} - \frac{5}{5} = 3 - 1 = 2$.
:::

## Ogni termine, anche gli interi

Per eliminare i denominatori moltiplichi entrambi i membri, e ogni membro è una somma di termini. Quindi ogni termine viene moltiplicato, anche un termine senza frazione. La @fig:fra-every-term mostra perché con $\frac{x}{2} + 3 = 5$. Due copie del primo membro sono $x + 6$, e due copie del secondo membro sono 10.

::: figure fig:fra-every-term {fig=s11-fra-every-term width=0.85}
(a) I due membri di $\frac{x}{2} + 3 = 5$ disegnati come barre. (b) Due copie di ciascun membro. Il primo membro raddoppia e diventa $x + 6$, non $x + 3$. Il secondo membro raddoppia e diventa $10$.
:::

::: pitfall pit:fra-every-term (Moltiplica ogni termine)
Per risolvere $\frac{x}{2} + 3 = 5$, alcuni moltiplicano la frazione per 2 e dimenticano il 3. Scrivono $x + 3 = 10$ e ottengono $x = 7$. Verifica: $\frac{7}{2} + 3 = 6.5$, non 5. L'equazione giusta è $x + 6 = 10$, quindi $x = 4$. Verifica: $2 + 3 = 5$.
:::

## La linea di frazione è una parentesi

La frazione $\frac{x + 1}{2}$ è la metà della somma completa $x + 1$. La linea di frazione funziona come una parentesi attorno al numeratore: $\frac{x + 1}{2} = \frac{1}{2}(x + 1)$. Non è $\frac{x}{2} + 1$. La @fig:fra-numerator confronta le due espressioni per $x = 6$.

::: figure fig:fra-numerator {fig=s11-fra-numerator width=0.7}
Per $x = 6$, la metà della barra $x + 1$ è $\frac{7}{2}$. La barra $\frac{x}{2} + 1$ è $3 + 1 = 4$. Le due espressioni hanno valori diversi.
:::

Quando elimini i denominatori, conserva la parentesi. Moltiplica $\frac{x - 3}{3}$ per 6 e ottieni $2(x - 3)$, che è $2x - 6$.

::: pitfall pit:fra-numerator (Conserva la parentesi attorno al numeratore)
In $\frac{x}{2} - \frac{x - 3}{3} = 1$, moltiplica per 6. Il secondo termine diventa $-2(x - 3) = -2x + 6$. Se togli la parentesi e scrivi $-2x - 3$, oppure $-2x - 6$, la risposta è sbagliata. Scrivi prima la parentesi, poi sviluppa. L'equazione giusta è $3x - 2x + 6 = 6$, quindi $x = 0$. Verifica: $0 - \frac{-3}{3} = 1$.
:::

## Equazioni, non espressioni

Puoi moltiplicare entrambi i membri di un'equazione, perché entrambi i membri cambiano nello stesso modo. Non puoi invece moltiplicare un'espressione e conservarne il valore.

::: example ex:fra-not-expression (Non vale per un'espressione)
L'espressione $\frac{x}{3} + 2$ vale 3 per $x = 3$. Se «elimini il denominatore» e scrivi $x + 6$, il valore per $x = 3$ è 9. Le espressioni $\frac{x}{3} + 2$ e $x + 6$ non sono equivalenti. Per semplificare un'espressione con frazioni, scrivila con un solo denominatore: $\frac{x}{3} + 2 = \frac{x + 6}{3}$.
:::

::: check chk:fra-clear
1. Risolvi $\frac{x}{2} + \frac{x}{5} = 14$.
2. Risolvi $\frac{x}{3} - 1 = \frac{x}{4}$.
3. Risolvi $\frac{x - 4}{3} = 2$. Che cosa succede alla parentesi attorno al numeratore?
:::
