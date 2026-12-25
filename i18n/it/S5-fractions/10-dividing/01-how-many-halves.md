---
title: Quante metà ci sono in tre?
source: content/S5-fractions/10-dividing/01-how-many-halves.md
source_hash: "b43c9597"
translator: agent
reviewed_by: ""
---

Per i numeri naturali, $12 \div 3$ può voler dire «Quanti 3 ci sono in 12?». Conti i gruppi da 3 in 12 e ottieni 4 gruppi. Usiamo questo significato per dividere per una frazione.

## Conta i salti

Quante metà ci sono in 3? Guarda la @fig:fdiv-halves-line. Partiamo da 0 e saltiamo di $\frac{1}{2}$ alla volta. Contiamo i salti fino a 3.

::: figure fig:fdiv-halves-line {fig=s5-div-halves-line width=0.95}
Salti di $\frac{1}{2}$ da 0 a 3. Ci sono 6 salti.
:::

Ci sono 6 salti. Quindi $3 \div \frac{1}{2} = 6$. In ogni intero ci sono 2 metà e gli interi sono 3, quindi ci sono $3 \times 2 = 6$ metà.

## Conta le parti

Quanti terzi ci sono in 2? Guarda la @fig:fdiv-thirds-strips. Due interi, ognuno diviso in terzi, hanno 6 parti. Quindi $2 \div \frac{1}{3} = 6$.

::: figure fig:fdiv-thirds-strips {fig=s5-div-thirds-strips width=0.85}
Due interi divisi in terzi. Ci sono 6 terzi in 2.
:::

Ogni intero ha 3 terzi. Due interi hanno $2 \times 3 = 6$ terzi.

::: proposition prop:fdiv-whole-by-unit (Un numero naturale diviso per un'unità frazionaria)
Se $n$ e $b$ sono numeri naturali e $b$ è diverso da 0, $n \div \frac{1}{b} = n \times b$.
:::

::: proof (Perché funziona)
$n \div \frac{1}{b}$ chiede quante parti di grandezza $\frac{1}{b}$ ci sono in $n$. Un intero è $b$ parti di grandezza $\frac{1}{b}$, come nella @fig:fdiv-thirds-strips. Quindi $n$ interi sono $n \times b$ di queste parti.
:::

::: example ex:fdiv-four-by-fifth (Bicchieri di succo)
Un bottiglione contiene 4 litri di succo. Un bicchiere contiene $\frac{1}{5}$ di litro. Quanti bicchieri può riempire Kim? Ogni litro riempie 5 bicchieri. Quindi 4 litri riempiono $4 \div \frac{1}{5} = 4 \times 5 = 20$ bicchieri.
:::

::: example ex:fdiv-ribbon-quarters (Pezzi di nastro)
Ben ha 6 m di nastro. Taglia pezzi di $\frac{1}{4}$ m. Quanti pezzi ottiene? Ci sono 4 quarti in ogni metro, quindi $6 \div \frac{1}{4} = 6 \times 4 = 24$ pezzi.
:::

## Una divisione può dare un numero più grande

Con i numeri naturali, $12 \div 3$ è più piccolo di 12. Ma $3 \div \frac{1}{2}$ è più grande di 3. Perché? Quando dividiamo per un numero minore di 1, contiamo parti piccole e di parti piccole in un intero ce ne stanno molte. Più piccole sono le parti, più ce ne sono.

::: pitfall pit:fdiv-half-not-two (Dividere per un mezzo non è dividere per 2)
Alcuni scrivono $3 \div \frac{1}{2} = 1\frac{1}{2}$. Ma quello è $3 \div 2$, cioè la metà di 3. «Dividere per $\frac{1}{2}$» chiede quante metà ci sono in 3. «Dividere per 2» chiede quanto vale ciascuna di 2 parti uguali. Sono domande diverse.
:::

::: check chk:fdiv-how-many
1. Quanti quarti ci sono in 2? Disegna una linea dei numeri.
2. Calcola $5 \div \frac{1}{3}$.
3. Qual è più grande, $6 \div \frac{1}{2}$ o $6 \div 2$? Perché?
:::
