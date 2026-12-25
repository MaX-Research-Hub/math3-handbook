---
title: Resti dalle tabelline
source: content/S3-multiplying-and-dividing/07-remainders/04-remainders-from-the-tables.md
source_hash: "d2ddebcf"
translator: agent
reviewed_by: ""
---

Per trovare $29 \div 6$, non ti servono 29 gettoni. Conta di sei in sei sulla linea dei numeri, come nella @fig:rem-line: 6, 12, 18, 24. Il passo successivo sarebbe 30, che supera 29. Quindi i passi sono 4, e da 24 a 29 ne mancano 5. Quindi $29 \div 6 = 4 \text{ r } 5$.

::: figure fig:rem-line {fig=s3-rem-line width=1}
$29 \div 6$: 4 salti di 6 arrivano a 24, e con altri 5 si arriva a 29.
:::

::: proposition prop:rem-tables (Il prodotto più grande che ci sta)
Per dividere per un numero, trova il prodotto più grande della sua tabellina che non superi il numero da dividere. L'altro fattore è la risposta, e la differenza è il resto.
:::

::: proof (Perché funziona)
Il prodotto è il numero di oggetti nei gruppi completi. Un prodotto più grande della tabellina sarebbe troppo. Quindi i gruppi completi usano il prodotto più grande che ci sta, e ciò che avanza è la differenza.
:::

::: example ex:rem-legs (Gambe dei tavoli)
Ben ha 30 gambe di tavolo, e per ogni tavolo ne servono 4. $7 \times 4 = 28$, e $8 \times 4 = 32$ è troppo. Quindi $30 \div 4 = 7 \text{ r } 2$: può fare 7 tavoli, e restano 2 gambe.
:::

::: pitfall pit:rem-past-the-number (Non superare il numero)
Per $29 \div 6$, Kim prende $5 \times 6 = 30$, perché 30 è vicino a 29. Ma 30 è più di 29, quindi 5 gruppi completi di 6 non ci stanno. Prendi $4 \times 6 = 24$.
:::

## Gioco: Corsa dei resti

Un gioco per due giocatori, con un dado, un mazzo di carte da 10 a 30 e un percorso da 0 a 15. Ogni giocatore ha un gettone sullo 0. A turno, pescate una carta e lanciate il dado. Dividete il numero della carta per il numero del dado, e fate avanzare il gettone di tanti passi quanto è il resto. Con un 1 non c'è mai resto, quindi restate fermi. Vince chi arriva per primo a 15. La @fig:rem-game mostra un turno.

::: figure fig:rem-game {fig=s3-rem-game width=0.95}
Corsa dei resti: la carta 23 e il 4 sul dado danno $23 \div 4 = 5 \text{ r } 3$, quindi Lan avanza di 3.
:::

::: check chk:rem-tables
1. Calcola $25 \div 3$ e $25 \div 7$.
2. Calcola $40 \div 9$ e $50 \div 8$.
3. Qual è il resto più grande che puoi ottenere nella Corsa dei resti?
:::
