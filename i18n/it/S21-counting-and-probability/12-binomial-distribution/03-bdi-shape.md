---
title: "La forma della distribuzione"
source: content/S21-counting-and-probability/12-binomial-distribution/03-bdi-shape.md
source_hash: "bb2e418d"
translator: agent
reviewed_by: ""
---

Le barre della @fig:bdi-opening crescono da $k = 0$ a $k = 7$ e poi decrescono. Per una moneta equilibrata le barre sono simmetriche. In questa sezione troviamo dove le barre crescono e decrescono, e troviamo il numero di successi più probabile. La @fig:bdi-shapes mostra tre esempi.

::: figure fig:bdi-shapes {fig=s21-bdi-shapes width=0.95}
Le distribuzioni $\operatorname{Bin}(10, p)$ per $p = 0.2$, $p = 0.5$ e $p = 0.8$. Per $p = 0.5$ il grafico è simmetrico rispetto a 5. I grafici per $p = 0.2$ e $p = 0.8$ sono l'uno l'immagine speculare dell'altro.
:::

## Da una barra alla successiva

::: proposition prop:bdi-ratio (Il rapporto tra due barre vicine)
Sia $X$ una variabile con distribuzione $\operatorname{Bin}(n, p)$ con $0 < p < 1$. Per $0 \le k \le n - 1$,
$$ \frac{P(X = k + 1)}{P(X = k)} = \frac{n - k}{k + 1} \cdot \frac{p}{q}. $$
:::

::: proof
Per la @prop:bnt-rise, $\binom{n}{k+1} = \binom{n}{k} \frac{n - k}{k + 1}$. Quindi
$$ \frac{P(X = k + 1)}{P(X = k)} = \frac{\binom{n}{k+1} p^{k+1} q^{n-k-1}}{\binom{n}{k} p^k q^{n-k}} = \frac{n - k}{k + 1} \cdot \frac{p}{q}. $$
:::

La barra in $k + 1$ è più alta della barra in $k$ quando il rapporto è maggiore di 1, cioè quando $(n - k)p > (k + 1)q$. Sviluppando si ha $np - kp > kq + q$ e, poiché $p + q = 1$, si ottiene $k + 1 < (n + 1)p$. Quindi le barre crescono finché $k + 1 < (n + 1)p$ e decrescono quando $k + 1 > (n + 1)p$.

::: proposition prop:bdi-mode (Il numero di successi più probabile)
Sia $X$ una variabile con distribuzione $\operatorname{Bin}(n, p)$ con $0 < p < 1$, e sia $m = (n + 1)p$.

(a) Se $m$ non è un numero intero, il valore più probabile di $X$ è il numero intero $\lfloor m \rfloor$, il più grande numero intero minore o uguale a $m$.

(b) Se $m$ è un numero intero, i valori $m - 1$ e $m$ hanno la stessa probabilità, e sono i due valori più probabili di $X$.
:::

::: proof
Per quanto visto sopra, $P(X = k + 1) > P(X = k)$ quando $k + 1 < m$, e $P(X = k + 1) < P(X = k)$ quando $k + 1 > m$. Nel caso (a), le barre crescono fino alla barra in $\lfloor m \rfloor$ e poi decrescono. Nel caso (b), il rapporto per $k + 1 = m$ è esattamente 1, quindi le barre in $m - 1$ e $m$ sono uguali, e le altre barre sono più basse.
:::

::: example ex:bdi-mode (I tiri liberi)
Per $n = 10$ e $p = 0.7$, $m = 11 \cdot 0.7 = 7.7$. Quindi il numero più probabile di canestri è 7, come mostra la @fig:bdi-opening. Per $p = 0.75$, $m = 8.25$, e il numero più probabile è 8.
:::

::: example ex:bdi-two-modes (Due valori più probabili)
Lancia un dado 11 volte. Qui $m = 12 \cdot \frac{1}{6} = 2$, un numero intero. Quindi 1 sei e 2 sei hanno la stessa probabilità:
$$ P(X = 1) = 11 \cdot \frac{5^{10}}{6^{11}}, \qquad P(X = 2) = 55 \cdot \frac{5^9}{6^{11}} = 11 \cdot \frac{5^{10}}{6^{11}}. $$
Ciascuna vale circa 0.296. Il numero medio di sei è $\frac{11}{6} \approx 1.83$, tra i due.
:::

## Simmetria

Se $X$ conta i successi, allora $n - X$ conta gli insuccessi. Un insuccesso ha probabilità $q$, quindi $n - X$ ha distribuzione $\operatorname{Bin}(n, q)$. Perciò il grafico di $\operatorname{Bin}(n, q)$ è il grafico di $\operatorname{Bin}(n, p)$ visto allo specchio, come per $p = 0.2$ e $p = 0.8$ nella @fig:bdi-shapes. Per $p = q = \frac{1}{2}$, il grafico è uguale alla propria immagine allo specchio, perché $\binom{n}{k} = \binom{n}{n-k}$ per il @thm:cmb-symmetry. Per $p < \frac{1}{2}$ le barre alte stanno a sinistra, e la lunga coda di barre basse sta a destra.

::: pitfall pit:bdi-likely (Il valore più probabile non è necessariamente probabile)
Il numero di successi più probabile può avere una probabilità piccola. In 100 lanci di una moneta equilibrata, il numero più probabile di teste è 50, ma $P(X = 50) = \binom{100}{50} \frac{1}{2^{100}} \approx 0.080$. Quindi in 12 serie su 13 di questo tipo, il numero di teste non è 50. I valori vicini al valore più probabile, nel loro insieme, sono probabili. Per esempio, $P(45 \le X \le 55) \approx 0.73$.
:::

::: check chk:bdi-shape
1. Trova il numero più probabile di successi per $\operatorname{Bin}(15, 0.3)$ e per $\operatorname{Bin}(19, 0.25)$.
2. Per $\operatorname{Bin}(10, 0.7)$, calcola $\frac{P(X = 8)}{P(X = 7)}$ con la @prop:bdi-ratio. Quale delle due barre è più alta?
3. Usa la simmetria per trovare $P(X = 7)$ per $\operatorname{Bin}(10, 0.3)$ dall'@ex:bdi-free-throws.
4. Per quali $p$ il valore più probabile è $X = 0$ per $\operatorname{Bin}(4, p)$?
:::
