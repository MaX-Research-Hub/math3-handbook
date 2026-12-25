---
title: Numeri decimali e percentuali
source: content/S11-expressions-and-equations/08-fractions-brackets/03-decimals-and-percent.md
source_hash: "c82c924b"
translator: agent
reviewed_by: ""
---

Un numero decimale è una frazione con denominatore 10, 100 o 1000. Quindi il metodo della sezione precedente funziona anche per i decimali. In $0.4x + 1.5 = 3.1$ ogni numero ha una cifra decimale. Moltiplica ogni termine per 10 e tutti i numeri diventano interi, come mostra la @fig:fra-times10.

::: figure fig:fra-times10 {fig=s11-fra-times10 width=0.6}
Moltiplica ogni termine di $0.4x + 1.5 = 3.1$ per 10. Ogni cifra decimale si sposta di una posizione a destra e l'equazione diventa $4x + 15 = 31$.
:::

::: example ex:fra-decimal (Una cifra decimale)
Risolvi $0.4x + 1.5 = 3.1$.

$$
\begin{aligned} 0.4x + 1.5 &= 3.1 && \text{l'equazione} \\ 4x + 15 &= 31 && \text{moltiplica ogni termine per } 10 \\ 4x &= 16 && \text{togli } 15 \\ x &= 4 && \text{dividi per } 4 \end{aligned}
$$

Verifica: $0.4 \cdot 4 + 1.5 = 1.6 + 1.5 = 3.1$.
:::

Guarda il numero che ha più cifre decimali. Se ne ha due, moltiplica per 100.

::: example ex:fra-decimal-two (Due cifre decimali)
Risolvi $0.25x - 0.5 = 1$. Il numero $0.25$ ha due cifre decimali, quindi moltiplica ogni termine per 100: $25x - 50 = 100$. Poi $25x = 150$ e $x = 6$. Verifica: $0.25 \cdot 6 - 0.5 = 1.5 - 0.5 = 1$.
:::

Non sempre è necessario eliminare i decimali. In $0.5x = 3$ puoi dividere subito per $0.5$ e ottenere $x = 6$. Eliminare i decimali aiuta quando ce ne sono molti o quando lavori senza calcolatrice.

## Percentuali

La parola «percentuale» significa «per ogni cento». Quindi il $20\%$ di un numero $x$ è $\frac{20}{100} \cdot x = 0.2x$. Un'equazione con percentuali è un'equazione con frazioni o decimali.

Ai saldi un cappotto costa il $20\%$ in meno e il prezzo scontato è 64 euro. Qual era il prezzo precedente? La @fig:fra-percent mostra il prezzo precedente $x$ come una barra di cinque parti del $20\%$. Lo sconto toglie una parte, e le altre quattro parti valgono 64 euro.

::: figure fig:fra-percent {fig=s11-fra-percent width=0.75}
Il prezzo precedente $x$ in cinque parti del $20\%$. Lo sconto toglie una parte. Le quattro parti rimaste sono l'$80\%$ di $x$ e costano 64 euro. Quindi una parte vale 16 euro e $x = 80$.
:::

::: example ex:fra-sale (Un prezzo in saldo)
Il prezzo precedente è $x$ euro. Il prezzo scontato è $x - 0.2x = 0.8x$.

$$
\begin{aligned} 0.8x &= 64 && \text{l'equazione} \\ 8x &= 640 && \text{moltiplica per } 10 \\ x &= 80 && \text{dividi per } 8 \end{aligned}
$$

Verifica: il $20\%$ di 80 è 16 e $80 - 16 = 64$.
:::

Un prezzo può anche aumentare. Un negozio aggiunge una tassa del $15\%$ a un prezzo $x$ e il nuovo prezzo è 46 euro. Il nuovo prezzo è $x + 0.15x = 1.15x$. Da $1.15x = 46$, moltiplica per 100: $115x = 4600$, quindi $x = 40$. Verifica: il $15\%$ di 40 è 6 e $40 + 6 = 46$.

::: pitfall pit:fra-percent-of-what (Una percentuale di quale numero)
Nei saldi il $20\%$ è una parte del prezzo precedente, non del prezzo scontato. Alcuni calcolano il $20\%$ di 64, lo aggiungono a 64 e ottengono $64 + 12.8 = 76.8$. Verifica: il $20\%$ di $76.8$ è $15.36$ e $76.8 - 15.36 = 61.44$, non 64. Se la lettera indica il prezzo precedente, la percentuale è una parte di quella lettera.
:::

::: check chk:fra-decimal
1. Risolvi $0.6x - 0.2 = 1$.
2. Il $40\%$ di un numero è 26. Trova il numero.
3. Un affitto aumenta del $25\%$ e diventa 750 euro. Qual era l'affitto prima?
:::
