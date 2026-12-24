---
title: Addizione e sottrazione
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/03-poly-adding.md
source_hash: "fbc1bdf1"
translator: agent
reviewed_by: ""
---

Una cornice per una foto è ritagliata da una tavola di legno. Il bordo esterno della cornice è un rettangolo di $x + 6$ cm per $x + 4$ cm, e il foro per la foto è di $x$ cm per $x - 2$ cm. Più avanti troviamo che le aree sono $x^2 + 10x + 24$ e $x^2 - 2x$ cm². L'area del legno è la differenza
$$ \left(x^2 + 10x + 24\right) - \left(x^2 - 2x\right) = 12x + 24. $$
Le due aree sono quadratiche, ma la loro differenza è lineare: i termini in $x^2$ si annullano. In questa sezione impariamo a sommare e sottrarre polinomi, e vediamo quando il grado si abbassa.

## La somma di due polinomi

Per sommare due polinomi, scriviamo tutti i loro termini in un'unica somma e riduciamo i termini simili.

::: example ex:poly-add
Siano $p = 2x^2 + 3x + 1$ e $q = x^2 - 5x + 4$. Allora
$$ p + q = 2x^2 + 3x + 1 + x^2 - 5x + 4 = (2 + 1)x^2 + (3 - 5)x + (1 + 4) = 3x^2 - 2x + 5. $$
:::

Conviene incolonnare i polinomi, con una colonna per ogni potenza di $x$, come facciamo con i numeri nelle addizioni in colonna. Una potenza mancante ha coefficiente 0.

$$ \begin{array}{rrrrr} & 3x^3 & +\,0x^2 & -\,4x & +\,7 \\ + & x^3 & +\,2x^2 & +\,4x & -\,1 \\ \hline & 4x^3 & +\,2x^2 & +\,0x & +\,6 \end{array} $$

Quindi $\left(3x^3 - 4x + 7\right) + \left(x^3 + 2x^2 + 4x - 1\right) = 4x^3 + 2x^2 + 6$. I termini in $x$ si annullano e la forma normale non ha termine in $x$.

Nella forma in colonna, un polinomio è una lista di coefficienti, e sommiamo le liste posto per posto. La @fig:poly-degree-drop lo mostra in una tabella, con le colonne per $x^3$, $x^2$, $x$ e 1.

::: figure fig:poly-degree-drop {fig=s15-poly-degree-drop width=0.9}
Tabelle dei coefficienti di due somme. (a) $p = 2x^3 + x - 3$ e $q = x^2 - x + 5$ hanno i gradi 3 e 2. La somma mantiene il coefficiente direttore 2 di $p$, quindi il suo grado è 3. (b) $p = 2x^3 + x - 3$ e $r = -2x^3 + 4x^2 + 1$ hanno lo stesso grado 3 e i loro coefficienti direttori si sommano dando 0. La colonna evidenziata della somma è 0 e il grado scende a 2.
:::

## L'opposto e la differenza

L'*opposto* di un polinomio $q$ è il polinomio $-q$, i cui coefficienti sono gli opposti dei coefficienti di $q$. Per esempio $-\left(x^2 - 5x + 4\right) = -x^2 + 5x - 4$. La somma $q + (-q)$ è 0, perché ogni coppia di coefficienti dà 0.

Per sottrarre $q$ da $p$, si aggiunge l'opposto: $p - q = p + (-q)$. Quindi si cambia il segno di ogni termine di $q$ e poi si somma. Le parentesi attorno a $q$ sono importanti: il segno meno agisce su tutto $q$.

::: example ex:poly-subtract
(a) $\left(3x^2 + 2x - 1\right) - \left(x^2 - 4x + 5\right) = 3x^2 + 2x - 1 - x^2 + 4x - 5 = 2x^2 + 6x - 6$.

(b) L'area della cornice dell'inizio: $\left(x^2 + 10x + 24\right) - \left(x^2 - 2x\right) = x^2 + 10x + 24 - x^2 + 2x = 12x + 24$.

(c) $\left(x^3 - 1\right) - \left(x^3 - x\right) = x - 1$.
:::

::: pitfall pit:poly-subtract
L'errore più comune con i polinomi è perdere un segno in una sottrazione. Il segno meno davanti a una parentesi cambia il segno di ogni termine nella parentesi, non solo del primo termine.

| Sbagliato | Giusto |
| --- | --- |
| $(5x + 3) - (2x + 1) = 3x + 4$ | $(5x + 3) - (2x + 1) = 5x + 3 - 2x - 1 = 3x + 2$ |
| $x^2 - (x - 4) = x^2 - x - 4$ | $x^2 - (x - 4) = x^2 - x + 4$ |
:::

## Il grado di una somma

Nella @fig:poly-degree-drop la somma di un polinomio di grado 3 e uno di grado 2 ha grado 3. La somma di due polinomi di grado 3 può avere grado 2. Ecco la regola generale.

::: proposition prop:poly-degree-sum (Il grado di una somma)
Siano $p$ e $q$ due polinomi non nulli, di gradi $m$ e $n$.

1. Se $p + q \ne 0$, allora il grado di $p + q$ è al massimo il maggiore tra $m$ e $n$.
2. Se $m \ne n$, allora il grado di $p + q$ è il maggiore tra $m$ e $n$.
3. Se $m = n$, allora il grado di $p + q$ è minore di $n$ esattamente quando i coefficienti direttori di $p$ e $q$ hanno somma 0.
:::

::: proof
Supponi che $m \ge n$. L'altro caso è analogo con $p$ e $q$ nell'ordine opposto. Scrivi $p$ e $q$ in forma normale e aggiungi un termine con coefficiente 0 per ogni potenza mancante. Allora
$$ p = a_mx^m + \cdots + a_1x + a_0, \qquad q = b_mx^m + \cdots + b_1x + b_0, $$
dove $a_m \ne 0$. Se $n < m$, i coefficienti $b_k$ di $q$ per $k > n$ sono 0; se $n = m$, allora $b_m \ne 0$. Riduciamo i termini simili in $p + q$:
$$ p + q = \left(a_m + b_m\right)x^m + \cdots + \left(a_1 + b_1\right)x + \left(a_0 + b_0\right). $$
Questa somma non ha potenze di $x$ più alte di $x^m$. Quindi se $p + q \ne 0$, il suo grado è al massimo $m$. Questo dimostra l'enunciato 1.

Se $m > n$, allora $b_m = 0$ e il coefficiente di $x^m$ in $p + q$ è $a_m + 0 = a_m \ne 0$. Quindi il grado di $p + q$ è $m$. Questo dimostra l'enunciato 2.

Se $m = n$, il coefficiente di $x^m$ in $p + q$ è $a_m + b_m$. Quando $a_m + b_m \ne 0$, il grado di $p + q$ è $m$. Quando $a_m + b_m = 0$, il termine con $x^m$ scompare e il grado è minore di $m$, oppure $p + q = 0$. Questo dimostra l'enunciato 3.
:::

Lo stesso vale per una differenza, poiché $p - q = p + (-q)$ e $-q$ ha lo stesso grado di $q$. In una differenza di due polinomi dello stesso grado, il grado si abbassa esattamente quando i coefficienti direttori sono uguali. La cornice della foto è un esempio: entrambe le aree hanno coefficiente direttore 1, quindi il grado della differenza è minore di 2.

::: example ex:poly-degree-sum
(a) $\left(x^4 + 3x\right) + \left(2x^2 - 1\right)$ ha grado 4, per l'enunciato 2.

(b) $\left(3x^2 + x\right) + \left(-3x^2 + 5\right) = x + 5$ ha grado 1. Il grado è diminuito di 1.

(c) $\left(x^2 + x\right) - \left(x^2 + x - 7\right) = 7$ ha grado 0. Il grado è diminuito di 2.

(d) $\left(2x - 1\right) + \left(1 - 2x\right) = 0$. Qui la somma non ha grado.
:::

::: pitfall pit:poly-degree-sum-add
In una somma i gradi non si sommano. La somma $\left(x^2 + 1\right) + \left(x^3 + 1\right) = x^3 + x^2 + 2$ ha grado 3, non 5. I gradi si sommano in un prodotto, come vedremo nella Sezione 4.
:::

## Tessere con segni

Le tessere possono rappresentare anche la sottrazione. Usiamo le tessere chiare per i termini positivi e quelle scure per i termini negativi. Una tessera chiara e una tessera scura dello stesso tipo formano una coppia nulla: insieme rappresentano 0, e possiamo rimuoverle. La @fig:poly-tiles-sum mostra la somma $\left(2x^2 + x - 3\right) + \left(-x^2 + 2x + 1\right)$.

::: figure fig:poly-tiles-sum {fig=s15-poly-tiles-sum width=0.9}
La somma $\left(2x^2 + x - 3\right) + \left(-x^2 + 2x + 1\right)$ con le tessere. Le tessere chiare sono positive e quelle scure sono negative. Gli anelli indicano le coppie nulle: una coppia di tessere $x^2$ e una coppia di quadratini. Le tessere che restano mostrano $x^2 + 3x - 2$.
:::

Poiché sommiamo coefficienti, e i coefficienti sono numeri, la somma tra polinomi segue le regole della somma tra numeri: $p + q = q + p$, $(p + q) + r = p + (q + r)$, $p + 0 = p$ e $p + (-p) = 0$.

::: check chk:poly-adding
1. Calcola $\left(4x^3 - x + 2\right) + \left(x^2 + x - 5\right)$ e $\left(4x^3 - x + 2\right) - \left(x^2 + x - 5\right)$.
2. Trova l'errore: $\left(x^2 - 3x\right) - \left(2x^2 - x + 1\right) = -x^2 - 4x + 1$.
3. I polinomi $p$ e $q$ hanno grado 5. Che grado può avere $p + q$?
4. Trova un polinomio $q$ tale che $\left(3x^2 - x\right) + q = x + 4$.
:::
