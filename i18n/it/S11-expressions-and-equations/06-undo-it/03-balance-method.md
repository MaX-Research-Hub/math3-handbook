---
title: Il metodo della bilancia
source: content/S11-expressions-and-equations/06-undo-it/03-balance-method.md
source_hash: "16421f3c"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha mostrato un'equazione come una bilancia in equilibrio. Il piatto sinistro contiene il primo membro e il piatto destro contiene il secondo membro. L'equazione $3x + 5 = 20$ è una bilancia con tre scatole di peso $x$ e 5 unità a sinistra, e 20 unità a destra. Ogni scatola contiene lo stesso numero incognito di unità. La @fig:und-balance-one mostra il primo passo: togli 5 unità da ogni piatto. I due piatti perdono la stessa quantità, quindi la bilancia resta in equilibrio.

::: figure fig:und-balance-one {fig=s11-und-balance-one width=0.8}
(a) La bilancia in equilibrio di $3x + 5 = 20$, con 5 unità barrate su ogni piatto. (b) Ciò che resta: tre scatole contro 15 unità, ancora in equilibrio.
:::

Ora tre scatole bilanciano 15 unità. La @fig:und-balance-two mostra il secondo passo. Dividi ogni piatto in tre parti uguali e tieni una parte su ciascun piatto. Una scatola bilancia 5 unità.

::: figure fig:und-balance-two {fig=s11-und-balance-two width=0.8}
(a) Tre scatole bilanciano 15 unità. (b) Un terzo di ogni piatto: una scatola bilancia 5 unità, quindi $x = 5$.
:::

I passi della bilancia sono gli stessi delle macchine della sezione precedente. La bilancia mostra perché ogni passo deve cambiare entrambi i piatti: una bilancia in equilibrio resta in equilibrio solo quando entrambi i piatti cambiano nello stesso modo.

## Scrivere i passi in colonna

Scriviamo ogni nuova equazione sotto quella precedente, con i segni di uguaglianza in colonna. Accanto a ogni riga scriviamo il passo fatto su entrambi i membri. Così chi legge può seguire il lavoro e trovare un errore.

::: example ex:und-column (Una colonna di passi)
Risolvi $5x - 3 = 27$.

$$
\begin{aligned} 5x - 3 &= 27 && \text{l'equazione} \\ 5x - 3 + 3 &= 27 + 3 && \text{aggiungi 3 a entrambi i membri} \\ 5x &= 30 && \text{calcola entrambi i membri} \\ \frac{5x}{5} &= \frac{30}{5} && \text{dividi entrambi i membri per 5} \\ x &= 6 && \text{calcola entrambi i membri} \end{aligned}
$$

Verifica: $5 \cdot 6 - 3 = 30 - 3 = 27$. Quando sei sicuro dei passi, puoi omettere le righe che mostrano un passo e scrivere solo i risultati.
:::

::: pitfall pit:und-one-side (Un passo su un solo membro)
Da $3x + 5 = 20$, alcuni studenti tolgono 5 dal primo membro e scrivono $3x = 20$. Il secondo membro non è cambiato, quindi la bilancia si inclina. La @fig:und-one-side lo mostra per $x = 5$: il piatto sinistro ora contiene 15, e il piatto destro contiene 20. La nuova equazione ha una soluzione diversa. Fai sempre ogni passo su entrambi i membri.
:::

::: figure fig:und-one-side {fig=s11-und-one-side width=0.8}
(a) La bilancia in equilibrio di $3x + 5 = 20$. (b) Cinque unità tolte solo dal piatto sinistro: per $x = 5$ il piatto sinistro contiene 15 e il piatto destro 20, quindi la bilancia si inclina.
:::

## Numeri negativi come soluzioni

La soluzione di un'equazione può essere un numero negativo. I passi sono gli stessi. In $x + 9 = 4$, un salto di 9 verso destra da $x$ porta a 4, quindi $x$ si trova 9 a sinistra di 4. La @fig:und-neg-line mostra i due salti.

::: figure fig:und-neg-line {fig=s11-und-neg-line width=0.7}
Un salto di 9 verso destra da $x$ porta a 4. Il salto tratteggiato di 9 verso sinistra da 4 porta a $x = -5$.
:::

::: example ex:und-negative (Soluzioni sotto zero)
Risolvi $x + 9 = 4$, $-2x = 10$ e $7 - x = 3$.

$$
\begin{aligned} x + 9 &= 4 && \text{l'equazione} \\ x &= -5 && \text{sottrai 9 da entrambi i membri} \end{aligned}
$$

Verifica: $-5 + 9 = 4$.

$$
\begin{aligned} -2x &= 10 && \text{l'equazione} \\ x &= -5 && \text{dividi entrambi i membri per } -2 \end{aligned}
$$

Verifica: $-2 \cdot (-5) = 10$.

In $7 - x = 3$, l'incognita è sottratta. Aggiungi prima $x$ a entrambi i membri, così l'incognita ha il segno più.

$$
\begin{aligned} 7 - x &= 3 && \text{l'equazione} \\ 7 &= 3 + x && \text{aggiungi } x \text{ a entrambi i membri} \\ 4 &= x && \text{sottrai 3 da entrambi i membri} \end{aligned}
$$

Verifica: $7 - 4 = 3$. L'ultima riga $4 = x$ dice la stessa cosa di $x = 4$.
:::

La bilancia con scatole e unità non può mostrare $x = -5$, perché un piatto non può contenere meno di zero unità. La retta dei numeri e le mosse del Capitolo 5 funzionano per ogni numero. Quindi i passi restano gli stessi quando la soluzione è negativa.

## Frazioni come soluzioni

La soluzione può anche essere una frazione. In $4x + 1 = 7$, togli 1 da entrambi i membri: $4x = 6$. Quattro parti uguali formano 6, quindi ogni parte è $\frac{6}{4} = \frac{3}{2}$. La @fig:und-fraction-bar mostra le 6 unità divise in quattro parti uguali.

::: figure fig:und-fraction-bar {fig=s11-und-fraction-bar width=0.6}
(a) Quattro parti $x$ e una parte 1 formano 7, quindi le quattro parti formano 6. (b) Sei unità divise in quattro parti uguali: ogni parte è $\frac{3}{2}$.
:::

::: example ex:und-fraction (Una frazione come soluzione)
Risolvi $4x + 1 = 7$.

$$
\begin{aligned} 4x + 1 &= 7 && \text{l'equazione} \\ 4x &= 6 && \text{sottrai 1 da entrambi i membri} \\ x &= \frac{3}{2} && \text{dividi entrambi i membri per 4} \end{aligned}
$$

Verifica: $4 \cdot \frac{3}{2} + 1 = 6 + 1 = 7$. La soluzione $\frac{3}{2}$ è lo stesso numero di $1.5$.
:::

::: pitfall pit:und-one-term (Dividere un solo termine)
Da $3x + 6 = 12$, alcuni studenti dividono per 3 e scrivono $x + 6 = 4$. Hanno diviso $3x$ ma non $6$. Per dividere un membro per 3, devi dividere tutto il membro, cioè ogni suo termine. La @fig:und-groups divide ciascun membro in tre gruppi uguali. Ogni gruppo a sinistra è $x + 2$, e ogni gruppo a destra è 4. Quindi $x + 2 = 4$ e $x = 2$. Verifica: $3 \cdot 2 + 6 = 12$. La riga sbagliata $x + 6 = 4$ dà $x = -2$, e $3 \cdot (-2) + 6 = 0$, non 12.
:::

::: figure fig:und-groups {fig=s11-und-groups width=0.7}
Le tessere di $3x + 6 = 12$ divise in tre gruppi uguali in ciascun membro. Ogni gruppo a sinistra contiene $x$ e 2 unità, e ogni gruppo a destra contiene 4 unità.
:::

L'ordine più sicuro è quello della sezione precedente: sottrai prima 6, poi dividi per 3. Così c'è un solo termine da dividere.

::: check chk:und-balance
1. Risolvi $6x + 4 = 40$ e scrivi i passi in colonna.
2. Risolvi $x + 12 = 5$ e $-3x = 21$.
3. Risolvi $2x + 3 = 6$. Scrivi la soluzione come frazione.
4. Uno studente scrive $4x + 8 = 20$, poi $x + 8 = 5$. Che cosa c'è di sbagliato? Risolvi l'equazione.
:::
