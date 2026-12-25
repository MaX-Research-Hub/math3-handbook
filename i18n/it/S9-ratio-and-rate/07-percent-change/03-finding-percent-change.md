---
title: Trovare la variazione percentuale
source: content/S9-ratio-and-rate/07-percent-change/03-finding-percent-change.md
source_hash: "b29c38c4"
translator: agent
reviewed_by: ""
---

Un girasole era alto 40 cm il lunedì. Una settimana dopo è alto 52 cm. Di che percentuale è cresciuto? Qui conosci il valore vecchio e il valore nuovo, e cerchi la percentuale. La @fig:pch-find mostra le due altezze.

::: figure fig:pch-find {fig=s9-pch-find width=1}
Un girasole cresce da 40 cm a 52 cm. La variazione è $52 - 40 = 12$ cm. La variazione percentuale confronta la variazione, 12 cm, con l'altezza vecchia, 40 cm.
:::

## Variazione rispetto al valore vecchio

::: definition def:pch-change (Variazione percentuale) {lean="none: the name of a number; the proposition of this section states how to find it"}
La **variazione percentuale** da un valore vecchio a un valore nuovo è la variazione espressa come percentuale del valore vecchio. È un aumento quando il valore nuovo è maggiore, e una diminuzione quando il valore nuovo è minore.
:::

La variazione è la parte, e il valore vecchio è l'intero. Quindi per trovarla si scrive una quantità come percentuale di un'altra, come nella @prop:pct-what.

::: proposition prop:pch-change (La variazione percentuale)
Una quantità passa da un valore vecchio $x$ a un valore nuovo $y$, e $x$ non è 0. Allora la variazione percentuale è $\tfrac{y - x}{x} \times 100$ %. È anche $\left(\tfrac{y}{x} - 1\right) \times 100$ %, con fattore $\tfrac{y}{x}$.
:::

::: proof
La variazione $y - x$ è una parte dell'intero $x$. Per la @prop:pct-what, è il $\tfrac{y - x}{x} \times 100$ % di $x$. Inoltre $\tfrac{y - x}{x} = \tfrac{y}{x} - \tfrac{x}{x} = \tfrac{y}{x} - 1$. Un risultato negativo è una diminuzione: la variazione $y - x$ è negativa quando $y$ è minore di $x$.
:::

Per il girasole, la variazione è 12 cm, e $\tfrac{12}{40} = 0.3$. Quindi il girasole è cresciuto del 30%. Con il fattore: $\tfrac{52}{40} = 1.3$, e $1.3 - 1 = 0.3$, cioè il 30%.

::: example ex:pch-fall (Un prezzo che scende)
Un telefono costava 250 l'anno scorso. Adesso costa 200. Qual è la variazione percentuale?

La variazione è $200 - 250 = -50$. E $\tfrac{-50}{250} = -0.2$, cioè $-20$ %. Il prezzo è sceso del 20%. Con il fattore: $\tfrac{200}{250} = 0.8$, e $0.8 - 1 = -0.2$.
:::

::: example ex:pch-class (Due classi)
La classe A è passata da 20 a 25 alunni. La classe B è passata da 32 a 38 alunni. Quale classe è cresciuta di più in percentuale?

Classe A: la variazione è 5, e $\tfrac{5}{20} = 0.25$, quindi il 25%. Classe B: la variazione è 6, e $\tfrac{6}{32} = 0.1875$, quindi il 18.75%. La classe B ha guadagnato più alunni, ma la classe A è cresciuta di più in percentuale, perché all'inizio era più piccola.
:::

Le variazioni percentuali permettono di confrontare quantità di grandezza diversa. Una variazione di 5 alunni è grande per una classe di 20, ma è piccola per una scuola di 600.

::: pitfall pit:pch-wrong-whole (Dividi per il valore vecchio)
Un prezzo passa da 40 a 50. Leo divide la variazione per il prezzo nuovo: $\tfrac{10}{50} = 0.2$, quindi 20%. Ma l'intero di una variazione è il valore vecchio. La risposta giusta è $\tfrac{10}{40} = 0.25$, quindi 25%. Chiediti: «una variazione rispetto a che cosa?». Il valore dopo «rispetto a» è l'intero.
:::

::: pitfall pit:pch-points (Percentuali e punti percentuali)
L'anno scorso una banca pagava il 2% all'anno, quest'anno paga il 3%. Il tasso è aumentato di 1 punto percentuale, perché $3 - 2 = 1$. Ma la variazione percentuale del tasso è $\tfrac{1}{2} \times 100 = 50$ %. Un punto percentuale è la differenza tra due percentuali. Una variazione percentuale è un [[ratio|rapporto]] con il valore vecchio.
:::

::: check chk:pch-change
1. Una pianta cresce da 25 cm a 33 cm. Trova la variazione percentuale.
2. Un'auto costava 9000 e ora costa 7200. Trova la variazione percentuale.
3. Trova il fattore e la variazione percentuale quando si passa da 80 a 140.
:::
