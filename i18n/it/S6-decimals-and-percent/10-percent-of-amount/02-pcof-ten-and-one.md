---
title: Passi del 10% e dell'1%
source: content/S6-decimals-and-percent/10-percent-of-amount/02-pcof-ten-and-one.md
source_hash: "8ddbb152"
translator: agent
reviewed_by: ""
---

Non tutte le percentuali sono valori di riferimento. Per trovare il 35% o il 7% di una quantità, costruisci la percentuale con passi piccoli.

## L'uno per cento di una quantità

Kim ha un sacchetto di 300 g di riso. Distribuisce il riso su un quadrato da cento, la stessa quantità in ogni casella. Guarda la @fig:pcof-cells.

::: figure fig:pcof-cells {fig=s6-pcof-cells width=0.9}
Un quadrato da cento per 300 g di riso. Ogni casella contiene 3 g, che è l'1% del riso. 35 caselle sono colorate: il 35% del riso, che è $35 \times 3 = 105$ g.
:::

Le 100 caselle si dividono i 300 g, quindi ogni casella contiene $300 \div 100 = 3$ g. Una casella è l'1% del quadrato, quindi l'1% del riso è 3 g. Allora il 35% del riso corrisponde a 35 caselle, cioè $35 \times 3 = 105$ g.

::: proposition prop:pcof-one-percent (Costruire dall'1%)
Per qualsiasi quantità $A$, l'1% di $A$ è $A \div 100$. Quindi il $p$ % di $A$ è $p \times (A \div 100)$.
:::

::: proof (Perché funziona)
Distribuisci la quantità $A$ su un quadrato da cento, la stessa quantità in ogni casella. Le 100 caselle si dividono $A$, quindi ogni casella contiene $A \div 100$. Una casella è un centesimo del quadrato, quindi è l'1% di $A$. La percentuale $p$ % è $p$ caselle, quindi è $p$ volte una casella: $p \times (A \div 100)$.
:::

::: example ex:pcof-seven (Sette per cento)
Trova il 7% di 800 m.

*Soluzione.* L'1% di 800 m è $800 \div 100 = 8$ m. Quindi il 7% è $7 \times 8 = 56$ m.
:::

## Passi del 10% e del 5%

Andare a passi dell'1% può essere lungo. I passi del 10% sono più grandi. Il 10% di una quantità è dieci caselle del quadrato da cento, una colonna intera. La @fig:pcof-build mostra come trovare il 35% di 400 con passi del 10% e del 5%.

::: figure fig:pcof-build {fig=s6-pcof-build width=0.95}
Una barra per 400 divisa in 10 parti uguali di 40, quindi ogni parte è il 10%. Tre parti sono colorate: il 30% è 120. Metà della parte successiva è tratteggiata: il 5% è 20. Insieme formano il 35%, che è 140.
:::

Ogni passo del 10% è $400 \div 10 = 40$. Quindi il 30% è $3 \times 40 = 120$. Un passo del 5% è la metà di un passo del 10%, quindi il 5% è $40 \div 2 = 20$. Allora il 35% è $30\,\% + 5\,\%$, che è $120 + 20 = 140$.

Ecco i passi che puoi usare:

- il 10% è la quantità divisa per 10;
- il 5% è la metà del 10%;
- l'1% è la quantità divisa per 100;
- il 100% è la quantità intera.

Per trovare una percentuale, scrivila come somma di passi che conosci, trova ogni passo e somma.

::: example ex:pcof-steps (Passi per il 45% e il 90%)
Trova il 45% e il 90% di 60 kg.

*Soluzione.* Il 10% di 60 kg è 6 kg, quindi il 40% è $4 \times 6 = 24$ kg. Il 5% è la metà di 6 kg, che è 3 kg. Quindi il 45% è $24 + 3 = 27$ kg. Per il 90%, puoi prendere 9 passi del 10%: $9 \times 6 = 54$ kg. Oppure puoi prendere l'intero e togliere un passo: $60 - 6 = 54$ kg.
:::

::: pitfall pit:pcof-add-percents (Ogni passo è una parte della quantità)
Lan cerca il 35% di 400. Trova che il 30% è 120, poi aggiunge 5 e ottiene 125. Ma il 5% di 400 non è 5. È la metà di 40, che è 20. Ogni passo deve essere una parte della quantità. Quindi il 35% di 400 è $120 + 20 = 140$.
:::

## Con un numero decimale

Per la @prop:pcof-one-percent, il $p$ % di $A$ è $p \times (A \div 100)$. Puoi anche scrivere il $p$ % come numero decimale e moltiplicare. Per esempio, il 35% è 0.35, e il 35% di 400 è $0.35 \times 400 = 140$, la stessa risposta dei passi. Hai imparato a moltiplicare un numero decimale per un numero naturale nel Capitolo 5.

Prima di moltiplicare, fai una stima con un valore di riferimento. Così vedi se la risposta ha senso.

::: example ex:pcof-estimate (Stima, poi calcola)
Trova il 48% di 300. Prima fai una stima.

*Soluzione.* Il 48% è un po' meno del 50%, e il 50% di 300 è 150. Quindi la risposta è un po' meno di 150. Ora calcola: l'1% di 300 è 3, quindi il 48% è $48 \times 3 = 144$. Con un numero decimale, $0.48 \times 300 = 144$. La risposta 144 è un po' meno di 150, come diceva la stima.
:::

Una stima aiuta anche a trovare gli errori con la virgola. Se ottieni 1440 o 14.4 per il 48% di 300, la stima di circa 150 mostra che la virgola è al posto sbagliato.

::: check chk:pcof-ten-and-one
1. Trova l'1% e il 6% di 500.
2. Trova il 15% di 80 con passi del 10% e del 5%.
3. Il 52% di 70 è più o meno di 35? Spiega come lo sai senza calcolare.
:::
