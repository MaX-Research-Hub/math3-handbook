---
title: Tutti i divisori, in coppie
source: content/S4-big-numbers/08-factors-and-multiples/03-fmul-pairs.md
source_hash: "9472b80a"
translator: agent
reviewed_by: ""
---

Come fai a essere sicuro di aver trovato tutti i divisori di un numero? Cercali in coppie e fermati al momento giusto.

## Trova i divisori di 18

Prova i numeri 1, 2, 3 e così via. Ogni volta che un numero divide 18, scrivilo insieme al suo compagno.

- $1 \times 18 = 18$, quindi 1 e 18 sono divisori.
- $2 \times 9 = 18$, quindi 2 e 9 sono divisori.
- $3 \times 6 = 18$, quindi 3 e 6 sono divisori.
- 4 e 5 non dividono 18: $18 \div 4 = 4$ resto 2, e $18 \div 5 = 3$ resto 3.
- Il numero successivo, 6, è già in una coppia. Fermati.

I divisori di 18 sono 1, 2, 3, 6, 9 e 18. Scrivili dal più piccolo al più grande. Allora il primo e l'ultimo formano una coppia, il secondo e il penultimo formano una coppia, e così via.

## L'arcobaleno di 36

Le coppie di divisori di 36 sono $1 \times 36$, $2 \times 18$, $3 \times 12$, $4 \times 9$ e $6 \times 6$. Il numero 5 non divide 36. Nella @fig:s4-fmul-rainbow, un arco unisce i due divisori di ogni coppia. Gli archi sembrano un arcobaleno.

::: figure fig:s4-fmul-rainbow {fig=s4-fmul-rainbow width=0.8}
I divisori di 36, con un arco sopra ogni coppia di divisori. Il 6 al centro fa coppia con sé stesso, perché $6 \times 6 = 36$.
:::

I divisori di 36 sono 1, 2, 3, 4, 6, 9, 12, 18 e 36. Il divisore centrale, 6, non ha arco, perché il suo compagno è 6 stesso. Il rettangolo di 6 righe di 6 è un quadrato. Quindi 36 ha 9 divisori, un numero dispari. Un numero che si ottiene moltiplicando un numero naturale per sé stesso, come $4 = 2 \times 2$, $9 = 3 \times 3$ o $36 = 6 \times 6$, ha un numero dispari di divisori.

::: proposition prop:fmul-pairs (I divisori vanno a coppie)
Se un numero divide 36 senza resto, anche il risultato della divisione è un divisore di 36. I due divisori formano una coppia di divisori. Lo stesso vale per ogni numero naturale.
:::

::: proof (Perché funziona)
Guarda di nuovo la @fig:s4-fmul-rectangles, con 24 tessere. Se 3 è un divisore di 24, le tessere formano 3 righe uguali, e ogni riga ha $24 \div 3 = 8$ tessere. Gira il rettangolo. Ora ci sono 8 righe di 3. Quindi anche 8 è un divisore di 24, e $3 \times 8 = 24$. Ogni rettangolo ha due lati, e ogni lato dà un divisore.
:::

Per questo ti basta provare i divisori piccoli. Quando il numero che provi è più grande del suo compagno, hai trovato tutte le coppie.

::: example ex:fmul-forty (I divisori di 40)
Trova tutti i divisori di 40.

*Risposta.* $1 \times 40$, $2 \times 20$, $4 \times 10$ e $5 \times 8$. I numeri 3, 6 e 7 non dividono 40. Il numero successivo, 8, è già in una coppia, quindi fermati. I divisori di 40 sono 1, 2, 4, 5, 8, 10, 20 e 40.
:::

::: pitfall pit:fmul-stop-early (Non fermarti troppo presto)
Ben trova i divisori di 36: 1 e 36, 2 e 18, 3 e 12, 4 e 9. Poi prova 5. Si ferma, perché 5 non divide 36. Ha perso la coppia 6 e 6. Trovare un numero che non divide non è un motivo per fermarsi. Fermati solo quando il numero successivo è già in una coppia.
:::

::: check chk:fmul-pairs
1. Trova tutti i divisori di 16. Quale divisore non ha un compagno?
2. Trova tutti i divisori di 30.
3. Quale numero minore di 20 ha più divisori?
:::
