---
title: Addizione di decimi e centesimi
source: content/S6-decimals-and-percent/04-adding-subtracting-decimals/01-dadd-tenths.md
source_hash: "8b0d7bda"
translator: agent
reviewed_by: ""
---

Un numero decimale conta parti di un intero. La cifra dopo la virgola conta i decimi, e la cifra successiva conta i centesimi. Quindi possiamo sommare i decimali come sommiamo le mele: 3 decimi e 4 decimi fanno 7 decimi, come 3 mele e 4 mele fanno 7 mele.

## I decimi sulla linea dei numeri

Kim cammina 0.6 km fino al parco. Poi cammina 0.7 km fino a casa della sua amica. Quanto cammina in tutto? Guarda la @fig:dadd-tenths-line. Ogni passetto sulla linea è un decimo. Un salto di 0.6 è 6 passetti, e un salto di 0.7 è altri 7 passetti.

::: figure fig:dadd-tenths-line {fig=s6-dadd-tenths-line width=0.9}
Una linea dei numeri da 0 a 2 divisa in decimi. Un salto di 0.6 va da 0 a 0.6, e un salto di 0.7 va da 0.6 a 1.3.
:::

Insieme i salti fanno 13 passetti di un decimo. Dieci decimi fanno 1 intero, quindi 13 decimi sono 1 intero e 3 decimi. Kim cammina $0.6 + 0.7 = 1.3$ km.

## I decimi nel quadrato da cento

Possiamo vedere la stessa somma in un quadrato da cento. Un quadrato è un intero. Una colonna è un decimo. Nella @fig:dadd-tenths-squares, il primo quadrato ha 6 colonne colorate: è 0.6. Poi tratteggiamo 7 colonne per 0.7.

::: figure fig:dadd-tenths-squares {fig=s6-dadd-tenths-squares width=0.85}
Due quadrati da cento. Il primo quadrato ha 6 colonne colorate e 4 colonne tratteggiate. Il secondo quadrato ha 3 colonne tratteggiate.
:::

Nel primo quadrato restano solo 4 colonne libere, quindi il tratteggio continua in un secondo quadrato. Ora il primo quadrato è pieno: 1 intero. Il secondo quadrato ha 3 colonne tratteggiate: 3 decimi. Quindi ancora $0.6 + 0.7 = 1.3$.

::: example ex:dadd-hundredths (Due lunghezze brevi)
La matita di Ben è lunga 0.12 m. Il suo pastello è lungo 0.07 m. Li mette in fila uno dopo l'altro. La matita è 12 centesimi di metro, e il pastello è 7 centesimi. Insieme fanno $12 + 7 = 19$ centesimi, quindi $0.12 + 0.07 = 0.19$ m.
:::

## Perché funziona

Un numero decimale è una frazione con denominatore 10 o 100. Quindi $0.6 = \frac{6}{10}$ e $0.7 = \frac{7}{10}$. In S5, Capitolo 5, hai sommato frazioni con lo stesso denominatore: somma i numeratori e lascia il denominatore com'è.

::: proposition prop:dadd-same-place (Sommare parti della stessa grandezza)
I decimi si sommano con i decimi, e i centesimi si sommano con i centesimi. Per numeri naturali $a$ e $b$,
$$\frac{a}{10} + \frac{b}{10} = \frac{a + b}{10}, \qquad \frac{a}{100} + \frac{b}{100} = \frac{a + b}{100}.$$
Quando $a$ non è minore di $b$, lo stesso vale per la sottrazione, con $a - b$ al posto di $a + b$.
:::

::: proof (Perché funziona)
Sulla linea dei numeri della @fig:dadd-tenths-line, $\frac{a}{10}$ è $a$ passetti di un decimo, e $\frac{b}{10}$ è altri $b$ passetti della stessa grandezza. Insieme fanno $a + b$ passetti, quindi la somma è $\frac{a + b}{10}$. Per i centesimi, dividi ogni decimo in 10 passetti più piccoli e conta nello stesso modo. Togliere $b$ passetti da $a$ passetti lascia $a - b$ passetti.
:::

Quindi per sommare due decimali con una cifra dopo la virgola, possiamo sommarli come numeri naturali di decimi, e poi riscrivere il risultato in decimi. 13 decimi è 1.3, e 25 decimi è 2.5.

::: pitfall pit:dadd-point-seven (Tredici decimi non è 0.13)
Alcuni scrivono $0.6 + 0.7 = 0.13$. Vedono «6 più 7 fa 13», e mettono 13 dopo la virgola. Ma 13 decimi sono più di 10 decimi, cioè più di 1 intero. Quindi la somma è più di 1. Il risultato 0.13 è 13 centesimi, che è meno di 0.6. La somma non può essere minore di uno dei numeri che sommi.
:::

::: check chk:dadd-tenths
1. Calcola $0.4 + 0.5$ e $0.8 + 0.9$. Disegna una linea dei numeri per la seconda somma.
2. Calcola $0.25 + 0.13$ e $0.9 - 0.4$.
3. Ben dice che $0.5 + 0.5 = 0.10$. Ha ragione? Spiega perché.
:::
