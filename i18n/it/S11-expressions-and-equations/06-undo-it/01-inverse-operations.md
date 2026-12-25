---
title: Operazioni inverse
source: content/S11-expressions-and-equations/06-undo-it/01-inverse-operations.md
source_hash: "496d2ef4"
translator: agent
reviewed_by: ""
---

Fai 7 passi in avanti, poi 7 passi indietro. Ti ritrovi al punto di partenza. Con i numeri succede la stessa cosa. Somma 7 a 4 e ottieni 11. Togli 7 da 11 e torni a 4. Moltiplica 6 per 3 e ottieni 18. Dividi 18 per 3 e torni a 6. La @fig:und-pairs mostra i due viaggi di andata e ritorno.

::: figure fig:und-pairs {fig=s11-und-pairs width=0.6}
Due viaggi di andata e ritorno. (a) Sommando 7 si passa da 4 a 11, e togliendo 7 si torna da 11 a 4. (b) Moltiplicando per 3 si passa da 6 a 18, e dividendo per 3 si torna da 18 a 6.
:::

::: definition def:und-inverse (Operazione inversa) {lean="none: a word for a pair of operations; the facts are in the proposition below"}
Un'operazione che annulla un'altra operazione è la sua **operazione inversa**. Sommare un numero e sottrarre lo stesso numero sono **operazioni inverse**. Moltiplicare per un numero diverso da $0$ e dividere per lo stesso numero sono operazioni inverse.
:::

La relazione vale nei due sensi: sottrarre 7 annulla «aggiungi 7», e aggiungere 7 annulla «sottrai 7». Allo stesso modo, dividere per 3 annulla «moltiplica per 3», e moltiplicare per 3 annulla «dividi per 3».

::: proposition prop:und-undo (Le operazioni inverse si annullano a vicenda)
Siano $x$ e $a$ dei numeri. Allora

$$
(x + a) - a = x \quad \text{e} \quad (x - a) + a = x.
$$

Se $a \ne 0$, allora vale anche

$$
(x \cdot a) \div a = x \quad \text{e} \quad (x \div a) \cdot a = x.
$$
:::

::: proof
Sottrarre $a$ significa aggiungere $-a$. Quindi $(x + a) - a = x + (a + (-a)) = x + 0 = x$. Allo stesso modo, $(x - a) + a = x + ((-a) + a) = x + 0 = x$. Dividere per $a$ significa moltiplicare per $\frac{1}{a}$, e questo numero esiste perché $a \ne 0$. Quindi $(x \cdot a) \div a = x \cdot (a \cdot \frac{1}{a}) = x \cdot 1 = x$. Allo stesso modo, $(x \div a) \cdot a = x \cdot (\frac{1}{a} \cdot a) = x \cdot 1 = x$.
:::

::: lean prop:und-undo
:::

## Equazioni con un passo

Un'[[equation|equazione]] come $x + 7 = 12$ dice che sull'[[unknown|incognita]] è stato fatto un passo: aggiungere 7. Per trovare $x$, annulliamo il passo. Applichiamo l'operazione inversa, sottrarre 7, a entrambi i membri. Il Capitolo 5 ha dimostrato che questa mossa conserva l'[[solution-set|insieme delle soluzioni]] (@thm:bal-moves). Quindi la nuova equazione e la prima sono [[equivalent-equations|equazioni equivalenti]], e hanno la stessa soluzione.

::: example ex:und-add (Annullare un'addizione)
Risolvi $x + 7 = 12$.

$$
\begin{aligned} x + 7 &= 12 && \text{l'equazione} \\ x + 7 - 7 &= 12 - 7 && \text{sottrai 7 da entrambi i membri} \\ x &= 5 && \text{calcola entrambi i membri} \end{aligned}
$$

Verifica: $5 + 7 = 12$. La soluzione è $5$. Copri la parte destra di ogni riga e rifai i passi su un foglio.
:::

Sulla retta dei numeri, $x + 7 = 12$ dice che un salto di 7 verso destra da $x$ porta a 12. La @fig:und-jump mostra il salto e il salto di ritorno.

::: figure fig:und-jump {fig=s11-und-jump width=0.7}
Un salto di 7 verso destra da $x$ porta a 12. Il salto tratteggiato di 7 verso sinistra da 12 porta a $x = 5$.
:::

::: example ex:und-subtract (Annullare una sottrazione)
Risolvi $x - 4 = 9$.

$$
\begin{aligned} x - 4 &= 9 && \text{l'equazione} \\ x - 4 + 4 &= 9 + 4 && \text{aggiungi 4 a entrambi i membri} \\ x &= 13 && \text{calcola entrambi i membri} \end{aligned}
$$

Verifica: $13 - 4 = 9$.
:::

L'equazione $4x = 28$ dice che $x$ è stato moltiplicato per 4. L'operazione inversa è dividere per 4. La @fig:und-bar-times mostra perché: quattro parti uguali formano 28, quindi una parte è un quarto di 28.

::: figure fig:und-bar-times {fig=s11-und-bar-times width=0.6}
(a) Quattro parti uguali $x$ formano una barra di 28. (b) Dividi la barra di 28 in 4 parti uguali: una parte è 7.
:::

::: example ex:und-multiply (Annullare una moltiplicazione)
Risolvi $4x = 28$.

$$
\begin{aligned} 4x &= 28 && \text{l'equazione} \\ 4x \div 4 &= 28 \div 4 && \text{dividi entrambi i membri per 4} \\ x &= 7 && \text{calcola entrambi i membri} \end{aligned}
$$

Verifica: $4 \cdot 7 = 28$.
:::

::: example ex:und-divide (Annullare una divisione)
Risolvi $\frac{x}{5} = 3$.

$$
\begin{aligned} \frac{x}{5} &= 3 && \text{l'equazione} \\ \frac{x}{5} \cdot 5 &= 3 \cdot 5 && \text{moltiplica entrambi i membri per 5} \\ x &= 15 && \text{calcola entrambi i membri} \end{aligned}
$$

Verifica: $15 \div 5 = 3$.
:::

## Moltiplicare per 0 non ha un'operazione inversa

Moltiplica un numero qualsiasi per 0 e ottieni 0. Quindi $1 \cdot 0$, $2 \cdot 0$, $3 \cdot 0$ e $4 \cdot 0$ danno tutti 0. La @fig:und-zero mostra le quattro frecce che arrivano a 0.

::: figure fig:und-zero {fig=s11-und-zero width=0.45}
I numeri 1, 2, 3 e 4 vanno tutti a 0 quando si moltiplica per 0. Da 0 non c'è un unico modo per tornare indietro.
:::

::: example ex:und-zero (Un caso diverso: moltiplicare per 0)
Nessuna operazione può annullare una moltiplicazione per 0. Se un'operazione riportasse 0 al punto di partenza, dovrebbe dare nello stesso tempo 1, 2, 3 e 4. Per questo non si divide mai per 0, e per questo la mossa del Capitolo 5 con la moltiplicazione richiede un numero diverso da 0.
:::

::: pitfall pit:und-same-sign (Annullare con l'operazione inversa, non con lo stesso passo)
Per risolvere $x - 4 = 9$, alcuni studenti sottraggono di nuovo 4 e scrivono $x = 5$. Ma togliere ancora 4 non annulla il primo passo: toglie 8 in tutto. L'operazione inversa di «sottrarre 4» è «aggiungere 4», quindi $x = 13$. La verifica scopre l'errore: $5 - 4 = 1$, non $9$.
:::

::: check chk:und-inverse
1. Scrivi l'operazione inversa di ogni passo: aggiungere 9, sottrarre 2, moltiplicare per 6, dividere per 10.
2. Risolvi $x + 15 = 40$ e $x - 8 = 3$.
3. Risolvi $6x = 54$ e $\frac{x}{7} = 4$.
4. Perché «moltiplicare per 0» non ha un'operazione inversa?
:::
