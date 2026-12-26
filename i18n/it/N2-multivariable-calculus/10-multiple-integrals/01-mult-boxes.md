---
title: L'integrale su una scatola
source: content/N2-multivariable-calculus/10-multiple-integrals/01-mult-boxes.md
source_hash: "7af52aa9"
translator: agent
reviewed_by: ""
---

In N1 abbiamo integrato su un intervallo chiuso $[a, b]$. In $\mathbb{R}^n$ gli insiemi più semplici che svolgono lo stesso ruolo sono le scatole: prodotti di intervalli chiusi. Una scatola in $\mathbb{R}^2$ è un rettangolo con lati paralleli agli assi, e una scatola in $\mathbb{R}^3$ è un parallelepipedo rettangolo, come un mattone.

::: definition def:box (Scatola)
Una **scatola** in $\mathbb{R}^n$ è l'insieme
$$ Q = [a_1, b_1] \times [a_2, b_2] \times \dots \times [a_n, b_n] = \{ \mathbf{x} \in \mathbb{R}^n : a_i \le x_i \le b_i \text{ per } i = 1, \dots, n \} , $$
con $a_i < b_i$ per ogni $i$. Il suo volume è il prodotto delle lunghezze dei suoi lati,
$$ v(Q) = (b_1 - a_1)(b_2 - a_2) \cdots (b_n - a_n) . $$
:::

::: lean def:box
:::

In $\mathbb{R}^2$ il volume è l'area, e in $\mathbb{R}^1$ una scatola è un intervallo chiuso e il suo volume è la sua lunghezza. Una scatola è chiusa e limitata, quindi è compatta per il @thm:heine-borel.

## Partizioni di una scatola

Per dividere una scatola in scatole più piccole, si divide ciascun lato in intervalli, come nella @def:ri-partition.

::: definition def:box-partition (Partizione di una scatola) {lean="none: this library uses the Lebesgue integral of Mathlib and has no partitions of a box"}
Sia $Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ una scatola. Una **partizione della scatola** $Q$ è un elenco $P = (P_1, \dots, P_n)$, dove ogni $P_i$ è una partizione dell'intervallo $[a_i, b_i]$. Se $P_i$ divide $[a_i, b_i]$ negli intervalli $I_{i,1}, \dots, I_{i,k_i}$, allora le sottoscatole di $P$ sono le scatole
$$ R = I_{1,j_1} \times I_{2,j_2} \times \dots \times I_{n,j_n} , $$
una per ogni scelta degli indici $j_1, \dots, j_n$. Una partizione $P'$ di $Q$ è un raffinamento di $P$ se ogni $P'_i$ contiene tutti i punti di $P_i$.
:::

Una partizione ha $k_1 k_2 \cdots k_n$ sottoscatole. La @fig:mult-box-partition mostra una partizione di un rettangolo con 4 intervalli su un lato e 3 sull'altro, quindi con 12 sottoscatole. Due sottoscatole si incontrano al più lungo una faccia, e insieme riempiono $Q$.

::: figure fig:mult-box-partition {fig=n2-box-partition width=0.55}
Una partizione della scatola $Q = [0, 3] \times [0, 2]$. Il lato $[0, 3]$ è diviso in $0.8$, $1.5$ e $2.3$, e il lato $[0, 2]$ in $0.7$ e $1.2$. Ci sono $4 \cdot 3 = 12$ sottoscatole, e la sottoscatola $[0.8, 1.5] \times [1.2, 2]$ è colorata.
:::

::: lemma lem:mult-volume-sum (I volumi si sommano) {lean="none: the statement uses partitions of a box, which this library has not defined yet"}
Sia $P$ una partizione della scatola $Q$. Allora la somma dei volumi delle sottoscatole di $P$ è $v(Q)$.
:::

::: proof
Supponiamo che $P_i$ divida $[a_i, b_i]$ in $k_i$ intervalli, e indichiamo con $h_{i,j}$ la lunghezza del $j$-esimo di essi. La somma di queste lunghezze è $b_i - a_i$. Sviluppando il prodotto di queste $n$ somme:
$$ v(Q) = \prod_{i=1}^n (b_i - a_i) = \prod_{i=1}^n \sum_{j=1}^{k_i} h_{i,j} = \sum_{j_1, \dots, j_n} h_{1,j_1} \cdots h_{n,j_n} . $$
Ogni termine dell'ultima somma è il volume di una sottoscatola, e ogni sottoscatola compare una volta sola.
:::

Due partizioni $P$ e $P'$ di $Q$ hanno un raffinamento comune: su ciascun lato si prendono tutti i punti di $P_i$ e di $P'_i$ insieme.

## Somme inferiore e superiore

Sia $f \colon Q \to \mathbb{R}$ limitata. Per ogni sottoscatola $R$ di una partizione $P$, poniamo
$$ m_R(f) = \inf \{ f(\mathbf{x}) : \mathbf{x} \in R \} , \qquad M_R(f) = \sup \{ f(\mathbf{x}) : \mathbf{x} \in R \} . $$
La somma inferiore e la somma superiore di $f$ rispetto a $P$ sono
$$ L(f, P) = \sum_R m_R(f) \, v(R) , \qquad U(f, P) = \sum_R M_R(f) \, v(R) , $$ {#eq:mult-sums}
con un termine per ogni sottoscatola $R$ di $P$. Quando $f \ge 0$ e $n = 2$, il termine $m_R(f) \, v(R)$ è il volume di una colonna con base $R$ che sta sotto il grafico di $f$, come nella @fig:mult-riemann-boxes all'inizio di questo capitolo. Quindi la somma inferiore è il volume di un solido di colonne sotto il grafico, e la somma superiore è il volume di un solido di colonne che contiene la regione sotto il grafico.

::: lemma lem:mult-refinement (Raffinamento) {lean="none: the statement uses lower and upper sums over partitions of a box, which this library has not defined yet"}
Sia $f \colon Q \to \mathbb{R}$ limitata.

1. Se $P'$ è un raffinamento di $P$, allora $L(f, P) \le L(f, P')$ e $U(f, P') \le U(f, P)$.
2. Per due partizioni qualsiasi $P$ e $P'$ di $Q$, vale $L(f, P) \le U(f, P')$.
:::

::: proof
1. Ogni sottoscatola $R$ di $P$ è divisa da $P'$ in sottoscatole $R'$, e queste formano una partizione di $R$. Per il @lem:mult-volume-sum la somma dei loro volumi è $v(R)$. Su ogni $R'$ l'estremo inferiore di $f$ è almeno l'estremo inferiore sull'insieme più grande $R$, quindi
$$ m_R(f) \, v(R) = \sum_{R' \subseteq R} m_R(f) \, v(R') \le \sum_{R' \subseteq R} m_{R'}(f) \, v(R') . $$
Sommando su tutte le $R$ si ottiene $L(f, P) \le L(f, P')$. La dimostrazione per le somme superiori è identica, con la disuguaglianza invertita.
2. Sia $P''$ un raffinamento comune di $P$ e $P'$. Per una singola partizione, $L(f, P'') \le U(f, P'')$, perché $m_R(f) \le M_R(f)$ su ogni sottoscatola. Con il punto 1,
$$ L(f, P) \le L(f, P'') \le U(f, P'') \le U(f, P') . $$
:::

## L'integrale

Quindi ogni somma inferiore è minore o uguale a ogni somma superiore. La definizione di integrale ora procede come in N1.

::: definition def:riemann-integral-box (Integrale su una scatola) {lean="none: this library uses the Lebesgue integral of Mathlib and has no lower and upper integrals"}
Sia $Q$ una scatola in $\mathbb{R}^n$ e sia $f \colon Q \to \mathbb{R}$ limitata. L'integrale inferiore di $f$ è l'estremo superiore di $L(f, P)$ al variare di tutte le partizioni $P$ di $Q$, e l'integrale superiore è l'estremo inferiore di $U(f, P)$. Se coincidono, $f$ è integrabile su $Q$, e il loro valore comune è l'integrale di $f$ su $Q$,
$$ \int_Q f = \int_Q f(\mathbf{x}) \, d\mathbf{x} . $$
Per $n = 2$ scriviamo anche $\iint_Q f(x, y) \, dA$ e lo chiamiamo **integrale doppio**. Per $n = 3$ scriviamo $\iiint_Q f(x, y, z) \, dV$ e lo chiamiamo **integrale triplo**. Tutti questi sono **integrali multipli**.
:::

Per il @lem:mult-refinement l'integrale inferiore è minore o uguale all'integrale superiore. Il criterio di N1 (@thm:riemann-criterion) si generalizza con la stessa dimostrazione.

::: proposition prop:mult-riemann-criterion (Criterio di Riemann su una scatola) {lean="none: the statement uses lower and upper sums over partitions of a box, which this library has not defined yet"}
Una funzione limitata $f \colon Q \to \mathbb{R}$ è integrabile se e solo se per ogni $\varepsilon > 0$ esiste una partizione $P$ di $Q$ tale che $U(f, P) - L(f, P) < \varepsilon$. Allora $L(f, P) \le \int_Q f \le U(f, P)$ per ogni partizione $P$.
:::

::: proof
Se $f$ è integrabile con integrale $I$, scegliamo $P'$ con $L(f, P') > I - \varepsilon/2$ e $P''$ con $U(f, P'') < I + \varepsilon/2$. Il loro raffinamento comune $P$ soddisfa $U(f, P) - L(f, P) < \varepsilon$ per il @lem:mult-refinement. Viceversa, per ogni partizione $P$ gli integrali inferiore e superiore stanno tra $L(f, P)$ e $U(f, P)$, quindi la loro differenza è minore di ogni $\varepsilon > 0$, e sono uguali.
:::

::: example ex:mult-xy (La funzione $xy$ sul quadrato unitario)
Sia $f(x, y) = xy$ su $Q = [0, 1] \times [0, 1]$, e sia $P$ la partizione che divide entrambi i lati in $n$ parti uguali. La sottoscatola $R_{ij} = [\frac{i-1}{n}, \frac{i}{n}] \times [\frac{j-1}{n}, \frac{j}{n}]$ ha volume $1/n^2$. Poiché $f$ cresce in $x$ e in $y$, il suo valore minimo su $R_{ij}$ è $(i - 1)(j - 1)/n^2$ e il suo valore massimo è $ij/n^2$. La somma doppia si fattorizza in un prodotto:
$$ L(f, P) = \frac{1}{n^4} \sum_{i=1}^n \sum_{j=1}^n (i - 1)(j - 1) = \frac{1}{n^4} \Big( \sum_{i=1}^n (i - 1) \Big)^2 = \Big( \frac{n - 1}{2n} \Big)^2 . $$
 Allo stesso modo $U(f, P) = \big(\frac{n + 1}{2n}\big)^2$. La differenza è $U - L = \frac{(n+1)^2 - (n-1)^2}{4n^2} = \frac1n$, quindi $f$ è integrabile per la @prop:mult-riemann-criterion. Entrambe le somme tendono a $\frac14$, quindi $\iint_Q xy \, dA = \frac14$.
:::

Come in N1 (@def:riemann-sum), una somma di Riemann sceglie un punto $\mathbf{t}_R$ in ogni sottoscatola e forma $\sum_R f(\mathbf{t}_R) \, v(R)$. La somma sta tra $L(f, P)$ e $U(f, P)$, quindi per una funzione integrabile è vicina all'integrale quando $U(f, P) - L(f, P)$ è piccolo.

::: check chk:mult-boxes
1. Sia $f(x, y) = x + y$ su $Q = [0, 1] \times [0, 2]$, e dividi ciascun lato in due intervalli uguali. Calcola $L(f, P)$ e $U(f, P)$.
2. Dimostra che una funzione costante $c$ è integrabile su ogni scatola $Q$, con $\int_Q c = c \, v(Q)$.
:::
