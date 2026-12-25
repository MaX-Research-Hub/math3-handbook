---
title: Dividere per un decimale
source: content/S6-decimals-and-percent/06-dividing-decimals/04-ddiv-scale-both.md
source_hash: "ffd41672"
translator: agent
reviewed_by: ""
---

I salti sulla linea dei numeri funzionano bene con numeri facili. Ma come si trova $4.2 \div 0.06$? In questa sezione impari a trasformare una divisione per un decimale in una divisione per un numero naturale.

## Cambia l'unità

Lan ha un nastro di 1.2 m. Taglia pezzi di 0.3 m. Quanti pezzi ottiene? Guarda la @fig:ddiv-units. La scala sopra il nastro è in metri. La scala sotto il nastro è in centimetri.

::: figure fig:ddiv-units {fig=s6-ddiv-units width=1}
Un nastro di 1.2 m tagliato in pezzi di 0.3 m. La scala sopra è in metri e la scala sotto è in centimetri.
:::

In metri, la domanda è $1.2 \div 0.3$. In centimetri, il nastro è 120 cm e ogni pezzo è 30 cm, quindi la domanda è $120 \div 30$. Il nastro e i pezzi non cambiano, quindi le due domande hanno la stessa risposta: 4 pezzi.

Per passare dai metri ai centimetri moltiplichiamo per 100. Abbiamo moltiplicato tutti e due i numeri per 100 e la risposta non è cambiata.

::: proposition prop:ddiv-scale-both (Moltiplica entrambi i numeri)
Se moltiplichiamo tutti e due i numeri di una divisione per lo stesso numero, diverso da 0, la risposta non cambia. In simboli, per numeri $a$ e $b$ con $b$ diverso da 0, e $k$ diverso da 0:
$$(a \times k) \div (b \times k) = a \div b.$$
:::

::: proof (Perché funziona)
La divisione $a \div b$ chiede quante volte $b$ sta in $a$. Misuriamo $a$ e $b$ con una nuova unità, $k$ volte più piccola. Ora ogni lunghezza ha $k$ volte più unità, come 1.2 m che è 120 cm nella @fig:ddiv-units. Ma le lunghezze stesse non cambiano, quindi lo stesso numero di pezzi di lunghezza $b$ sta in $a$. Puoi anche verificare con una moltiplicazione. Se $a \div b = q$, allora $q \times b = a$. Moltiplica per $k$ tutte e due le parti: $q \times (b \times k) = a \times k$. Quindi anche $(a \times k) \div (b \times k) = q$.
:::

## Rendi il divisore un numero naturale

Ora possiamo dividere per qualsiasi decimale. Moltiplica entrambi i numeri per 10, 100 o 1000, in modo che il numero per cui dividiamo sia un numero naturale. Nel Capitolo 2 hai imparato che così ogni cifra si sposta di 1, 2 o 3 posizioni verso sinistra. Guarda la @fig:ddiv-scale-chain.

::: figure fig:ddiv-scale-chain {fig=s6-ddiv-scale-chain width=1}
La divisione $4.2 \div 0.06$ in due passaggi. Moltiplica entrambi i numeri per 10 per ottenere $42 \div 0.6$. Moltiplica di nuovo tutti e due per 10 per ottenere $420 \div 6 = 70$.
:::

Quindi $4.2 \div 0.06 = 420 \div 6 = 70$. Verifica: $70 \times 0.06 = 4.2$.

Per dividere per un decimale, usa questi passaggi.

1. Conta le cifre decimali del numero per cui dividi. 0.06 ne ha 2.
2. Moltiplica i due numeri per 10 tante volte quante sono le cifre decimali: qui per 100.
3. Dividi per il numero naturale che ottieni.
4. Verifica con una moltiplicazione.

::: example ex:ddiv-tenths-divisor (Dividere per decimi)
Trova $7.5 \div 1.5$. Il divisore ha 1 cifra decimale, quindi moltiplica entrambi i numeri per 10: $75 \div 15 = 5$. Verifica: $5 \times 1.5 = 7.5$.
:::

::: example ex:ddiv-long-scaled (Una divisione più lunga)
Trova $9.36 \div 0.4$. Moltiplica entrambi i numeri per 10: $93.6 \div 4$. La divisione in colonna dà 23.4. Verifica: $23.4 \times 0.4 = 9.36$.
:::

::: example ex:ddiv-whole-by-decimal (Un numero naturale diviso per un decimale)
Trova $3 \div 0.25$. Moltiplica entrambi i numeri per 100: $300 \div 25 = 12$. Quindi in 3 litri ci sono 12 quarti di litro. Questo è coerente con S5: in 1 litro ci sono 4 quarti, quindi in 3 litri ci sono 12 quarti.
:::

::: pitfall pit:ddiv-scale-one (Moltiplica entrambi i numeri)
Ben trova $4.2 \div 0.06$ così: «0.06 per 100 fa 6, e $4.2 \div 6 = 0.7$». Ha moltiplicato solo un numero. Allora la domanda cambia: ha diviso per 6, che è 100 volte più grande di 0.06, quindi la sua risposta è 100 volte troppo piccola. Verifica: $0.7 \times 0.06 = 0.042$, non 4.2. Moltiplica sempre entrambi i numeri per lo stesso numero.
:::

::: check chk:ddiv-scale-both
1. Trova $2.4 \div 0.6$ e $0.56 \div 0.08$.
2. Trova $5 \div 0.02$. Di' per quanto moltiplichi i due numeri.
3. Trova $13.5 \div 0.9$. Verifica con una moltiplicazione.
:::
