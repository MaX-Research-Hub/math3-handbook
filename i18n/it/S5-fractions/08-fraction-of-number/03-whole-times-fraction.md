---
title: Un numero naturale per una frazione
source: content/S5-fractions/08-fraction-of-number/03-whole-times-fraction.md
source_hash: "f490d572"
translator: agent
reviewed_by: ""
---

Ben beve $\frac{2}{5}$ di litro di latte ogni giorno. Quanto latte beve in 3 giorni? Beve $\frac{2}{5}$ tre volte. Lo scriviamo così: $3 \times \frac{2}{5}$.

## Salti sulla linea dei numeri

In S3 hai imparato che $3 \times 4$ sono tre salti di 4 sulla linea dei numeri. Allo stesso modo, $3 \times \frac{2}{5}$ sono tre salti di $\frac{2}{5}$. Guarda la @fig:of-hops.

::: figure fig:of-hops {fig=s5-of-hops width=0.95}
Tre salti di $\frac{2}{5}$ a partire da 0. Arrivano a $\frac{2}{5}$, $\frac{4}{5}$ e $\frac{6}{5}$.
:::

Ogni salto è 2 quinti. Tre salti sono $3 \times 2 = 6$ quinti. Quindi $3 \times \frac{2}{5} = \frac{6}{5}$. Ben beve $\frac{6}{5}$ di litro di latte in 3 giorni. È più di un litro, perché $\frac{5}{5}$ è un litro.

Per moltiplicare un numero naturale per una frazione, moltiplica il numeratore per il numero naturale. Mantieni il denominatore. Il denominatore indica la grandezza delle parti, e la grandezza non cambia. Cambia solo il numero delle parti.

::: example ex:of-4-times-3-8 (Quattro volte tre ottavi)
Calcola $4 \times \frac{3}{8}$. Quattro salti di 3 ottavi sono $4 \times 3 = 12$ ottavi. Quindi $4 \times \frac{3}{8} = \frac{12}{8}$.
:::

## Lo stesso risultato di una frazione di un numero

Ora calcola $\frac{2}{5}$ di 3. Guarda la @fig:of-three-strips (a). Ci sono 3 interi. Ogni intero è diviso in 5 parti uguali, e prendiamo 2 parti da ogni intero. In tutto sono $3 \times 2 = 6$ quinti. In (b) mettiamo i 6 quinti in fila. Formano $\frac{6}{5}$.

::: figure fig:of-three-strips {fig=s5-of-three-strips width=0.95}
(a) Tre interi, ognuno con $\frac{2}{5}$ colorati. (b) I 6 quinti colorati in fila: $\frac{6}{5}$, un po' più di un intero.
:::

Quindi $\frac{2}{5}$ di 3 è $\frac{6}{5}$, e anche $3 \times \frac{2}{5}$ è $\frac{6}{5}$. «Tre volte due quinti» e «due quinti di tre» danno lo stesso numero.

::: proposition prop:of-times-whole (Un numero naturale per una frazione)
Per un numero naturale $n$ e una frazione $\frac{a}{b}$, il prodotto $n \times \frac{a}{b}$ è $\frac{n \times a}{b}$. È lo stesso numero di $\frac{a}{b}$ di $n$.
:::

::: proof (Perché funziona)
Sulla linea dei numeri nella @fig:of-hops, $n$ salti di $a$ parti di grandezza $\frac{1}{b}$ formano $n \times a$ parti di quella grandezza. Cioè $\frac{n \times a}{b}$. Nella @fig:of-three-strips, $\frac{a}{b}$ di $n$ interi prende $a$ parti di grandezza $\frac{1}{b}$ da ciascuno degli $n$ interi. Anche queste sono $n \times a$ parti di grandezza $\frac{1}{b}$. I due risultati sono uguali.
:::

Ecco perché possiamo dire «di» oppure «per». Nel Capitolo 9 vedrai che «di» vuol dire «per» con due frazioni qualsiasi.

::: example ex:of-6-times-2-3 (Sei volte due terzi)
Calcola $6 \times \frac{2}{3}$. È $\frac{6 \times 2}{3} = \frac{12}{3}$. Dodici terzi sono 4 interi, perché 3 terzi formano un intero e $12 \div 3 = 4$. Possiamo anche calcolare $\frac{2}{3}$ di 6: un terzo di 6 è 2, quindi due terzi sono 4. Entrambi i modi danno 4.
:::

::: pitfall pit:of-times-both (Non moltiplicare anche il denominatore)
Alcuni scrivono $3 \times \frac{2}{5} = \frac{6}{15}$. Ma $\frac{6}{15}$ non è più grande di $\frac{2}{5}$, e tre volte un numero non può essere minore del numero stesso. Moltiplica solo il numeratore. Le parti restano quinti.
:::

::: check chk:of-whole-times
1. Calcola $5 \times \frac{1}{4}$.
2. Calcola $2 \times \frac{3}{7}$.
3. Kim mangia $\frac{1}{3}$ di una pizza ogni giorno per 6 giorni. Quante pizze intere mangia?
:::
