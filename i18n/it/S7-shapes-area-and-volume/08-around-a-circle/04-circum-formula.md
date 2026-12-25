---
title: La regola della circonferenza
source: content/S7-shapes-area-and-volume/08-around-a-circle/04-circum-formula.md
source_hash: "3aa8549d"
translator: agent
reviewed_by: ""
---

Sai che $C \div d = \pi$ per ogni cerchio.

## Dal diametro o dal raggio

::: proposition prop:circum-formula (La circonferenza di un cerchio)
Per un cerchio con diametro $d$ e raggio $r$, la circonferenza è
$$C = \pi \times d = 2 \times \pi \times r.$$
:::

::: proof (Perché funziona)
Il numero $\pi$ è la circonferenza divisa per il diametro. La moltiplicazione annulla la divisione, quindi la circonferenza è $\pi$ volte il diametro: $C = \pi \times d$. Per la @prop:circum-diameter, $d = 2 \times r$, quindi $C = \pi \times 2 \times r = 2 \times \pi \times r$.
:::

Per usare la regola, sostituisci $\pi$ con 3.14 e moltiplica come hai fatto in S6.

::: example ex:circum-r10 (Un cerchio di raggio 10 cm)
Il raggio è 10 cm, quindi il diametro è 20 cm. La circonferenza è circa $3.14 \times 20 = 62.8$ cm. Con l'altra forma della regola: $2 \times 3.14 \times 10 = 62.8$ cm. I due modi danno lo stesso risultato.
:::

::: example ex:circum-plate (Un piatto)
Un piatto è largo 24 cm. La sua circonferenza è circa $3.14 \times 24 = 75.36$ cm. Lan ha misurato 75.5 cm con uno spago: ci è andata vicino.
:::

::: example ex:circum-22-7 (Con 22/7)
Un tavolo rotondo ha diametro 140 cm. Con $\pi \approx \frac{22}{7}$, la sua circonferenza è circa $\frac{22}{7} \times 140 = 22 \times 20 = 440$ cm, cioè 4.4 m. Con 3.14 ottieni $3.14 \times 140 = 439.6$ cm. I due risultati sono vicini.
:::

::: pitfall pit:circum-radius-for-d (Raggio al posto del diametro)
Un cerchio ha raggio 5 cm. Ben scrive $C = 3.14 \times 5 = 15.7$ cm. Sbaglia: 3.14 volte il raggio è solo metà della circonferenza. La regola $C = \pi \times d$ vuole il diametro, 10 cm, e la risposta è 31.4 cm. Se parti dal raggio, usa $2 \times \pi \times r$.
:::

## Dalla circonferenza al diametro

Puoi avvolgere un metro da sarta intorno al tronco di un albero, ma non puoi farlo passare attraverso. Per trovare il diametro da una circonferenza, dividi. Se $C = \pi \times d$, allora $d = C \div \pi$.

::: example ex:circum-tree (Quanto è grosso l'albero?)
Un metro da sarta avvolto intorno al tronco di un albero segna 157 cm. Il diametro del tronco è circa $157 \div 3.14 = 50$ cm. Il suo raggio è circa 25 cm.
:::

## Ruote e giri

Quando una ruota fa un giro senza slittare, ogni punto della gomma tocca il terreno una volta. Quindi la ruota avanza di una circonferenza. Guarda la @fig:circum-wheel-turns.

::: figure fig:circum-wheel-turns {fig=s7-circum-wheel-turns width=0.85}
Una ruota larga 50 cm avanza di 157 cm a ogni giro: 157 cm, 314 cm e 471 cm dopo 1, 2 e 3 giri.
:::

::: proposition prop:circum-turns (Distanza e giri)
Una ruota che rotola senza slittare percorre una circonferenza a ogni giro:
$$\text{distanza} = \text{numero di giri} \times C.$$
:::

::: example ex:circum-bike-100 (100 giri della ruota di Ben)
La ruota di Ben è larga 50 cm, quindi la sua circonferenza è circa $3.14 \times 50 = 157$ cm. In 100 giri percorre $100 \times 157 = 15\,700$ cm, cioè 157 m. Quanti giri fa la ruota in 1 km? Un chilometro è 100 000 cm, e $100\,000 \div 157$ è circa 636.9. Quindi la ruota fa circa 637 giri.
:::

La ruota metrica usa questa idea per misurare distanze lunghe. Guarda la @fig:circum-trundle. La sua ruota è larga 31.8 cm, quindi la sua circonferenza è circa $3.14 \times 31.8 = 99.852$ cm. Manca meno di 2 mm a 1 m. La ruota fa un clic a ogni giro, quindi ogni clic vale 1 m. Per misurare la lunghezza di un campo di gioco, spingi la ruota lungo il bordo e conta i clic.

::: figure fig:circum-trundle {fig=s7-circum-trundle width=0.8}
Una ruota metrica larga 31.8 cm. Fa un clic dopo 1 m e dopo 2 m. Qui ha fatto due giri e mezzo, e il suo segno è in alto.
:::

::: check chk:circum-formula
1. Calcola la circonferenza di un cerchio di diametro 6 cm e di un cerchio di raggio 6 cm. Usa 3.14.
2. Usa $\frac{22}{7}$ per calcolare la circonferenza di un cerchio di diametro 21 cm.
3. Uno stagno rotondo ha circonferenza 31.4 m. Quanto è largo?
4. Una ruota ha circonferenza 2 m. Quanti giri fa in 1 km?
:::
