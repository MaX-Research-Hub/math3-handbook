---
title: Che percentuale è?
source: content/S9-ratio-and-rate/06-percent/05-what-percent-is-it.md
source_hash: "9a1445c3"
translator: agent
reviewed_by: ""
---

Una squadra ha giocato 24 partite e ne ha vinte 18. Che percentuale delle partite ha vinto? Qui conosci la parte e l'intero, e devi trovare la percentuale. È il terzo tipo di problema con le percentuali.

## Trovare la percentuale

La @fig:pct-what mostra la barra delle percentuali di 24 partite, con la parte 18 colorata.

::: figure fig:pct-what {fig=s9-pct-what width=1}
Che percentuale è 18 su 24? La barra è divisa in quarti: ogni quarto sono 6 partite, il 25%. La parte colorata, 18 partite, sono 3 quarti, quindi la sua percentuale è $3 \times 25 = 75$ %.
:::

18 partite su 24 sono i $\tfrac{18}{24} = \tfrac{3}{4}$ delle partite. In percentuale, $\tfrac{3}{4}$ è 75%. La squadra ha vinto il 75% delle sue partite.

::: proposition prop:pct-what (Una quantità come percentuale di un'altra)
Una parte $a$ di un intero $w$, con $w$ maggiore di 0, è il $\left(\tfrac{a}{w} \times 100\right)\%$ dell'intero.
:::

::: proof
La parte è la frazione $\tfrac{a}{w}$ dell'intero. Per la @prop:pct-fraction, una parte che è la frazione $q$ dell'intero è il $(q \times 100)\,\%$ dell'intero. Prendiamo $q = \tfrac{a}{w}$.
:::

Quindi per trovare la percentuale, scrivi la frazione $\tfrac{\text{parte}}{\text{intero}}$ e moltiplicala per 100.

::: example ex:pct-what-1 (Una spesa)
Mai ha 250 e ne spende 40 per un libro. Che percentuale dei suoi soldi spende?

$\tfrac{40}{250} \times 100 = 16$. Mai spende il 16% dei suoi soldi. Puoi anche portare l'intero a 100: dividi sia 40 sia 250 per 2.5 e ottieni 16 e 100.
:::

::: example ex:pct-what-2 (Una percentuale che non è un numero intero)
Una corritrice ha corso 7 km di una gara di 9 km. Che percentuale della gara ha corso?

$\tfrac{7}{9} \times 100 = \tfrac{700}{9} = 77\tfrac{7}{9}$. Con una cifra decimale, ha corso il 77.8% della gara.
:::

## Le unità e l'ordine delle parole

Prima di dividere, scrivi la parte e l'intero nella stessa unità, come nella @sec:order-and-units. Le parole della domanda ti dicono qual è l'intero: in «Che percentuale di $B$ è $A$?», l'intero è $B$ e la parte è $A$.

::: example ex:pct-what-units (Due unità)
Che percentuale di 2 kg sono 350 g?

Scrivi 2 kg come 2000 g. Poi $\tfrac{350}{2000} \times 100 = 17.5$. Quindi 350 g sono il 17.5% di 2 kg.
:::

::: example ex:pct-what-more (Più dell'intero)
Un autobus con 60 posti a sedere trasporta 84 persone. Che percentuale dei posti a sedere è il numero delle persone?

L'intero è il numero dei posti a sedere, 60. $\tfrac{84}{60} \times 100 = 140$. Il numero delle persone è il 140% di quello dei posti.
:::

::: pitfall pit:pct-wrong-order (Dividi per l'intero)
«Che percentuale di 50 è 20?» Leo scrive $\tfrac{50}{20} \times 100 = 250$ %. È sbagliato. L'intero è 50, il numero dopo «di», quindi la frazione è $\tfrac{20}{50}$ e la risposta è 40%. Un controllo dell'ordine di grandezza aiuta: 20 è minore di 50, quindi la risposta deve essere minore di 100%.
:::

## Tre problemi, una relazione

Nelle ultime tre sezioni abbiamo risolto tre problemi con le stesse tre quantità: la parte $a$, l'intero $w$ e la percentuale $p$. Sono legate da una sola relazione, $a = \tfrac{p}{100} \times w$. Ogni problema dà due di queste quantità e chiede la terza.

| Conosci | Cerchi | Regola | Sezione |
| --- | --- | --- | --- |
| $p$ e $w$ | $a$ | $a = \tfrac{p}{100} \times w$ | @sec:percent-of-a-quantity |
| $a$ e $p$ | $w$ | $w = a \times \tfrac{100}{p}$ | @sec:whole-from-a-part |
| $a$ e $w$ | $p$ | $p = \tfrac{a}{w} \times 100$ | @sec:what-percent-is-it |

Non devi imparare tre regole. Disegna la barra delle percentuali, metti i due numeri che conosci nei loro posti, e la barra mostra il terzo.

::: check chk:pct-what
1. Che percentuale di 80 è 12?
2. Una classe ha 32 studenti e 24 di loro hanno un animale domestico. Che percentuale della classe ha un animale domestico?
3. Che percentuale di 1.5 m sono 45 cm?
4. Una maglietta costava 40 l'anno scorso e ora costa 46. Che percentuale del prezzo vecchio è il prezzo nuovo?
:::
