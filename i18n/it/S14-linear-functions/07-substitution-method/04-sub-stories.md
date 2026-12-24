---
title: Sostituzione in problemi narrati
source: content/S14-linear-functions/07-substitution-method/04-sub-stories.md
source_hash: "3db8fbea"
translator: agent
reviewed_by: ""
---

Molti problemi tratti da situazioni reali danno una quantità in termini di un'altra. Esempi: «la lunghezza è 4 m in meno del triplo della larghezza», «un biglietto per adulto costa il doppio di uno per bambino», «le biglie sono divise nel rapporto $3 : 5$». Una frase così dà un'equazione già risolta rispetto a un'incognita. Perciò la sostituzione spesso è il metodo naturale per questi problemi. In questa sezione risolviamo problemi per sostituzione e dimostriamo una regola per dividere una quantità in un dato rapporto.

## Un campo

La @fig:sub-field mostra un campo le cui dimensioni sono legate da una frase.

::: figure fig:sub-field {fig=s14-sub-field width=0.55}
Un campo di larghezza $x$ m e lunghezza $y = 3x - 4$ m. Il suo perimetro è 64 m. La sostituzione dà $x = 9$ e $y = 23$.
:::

::: example ex:sub-field (Il campo)
Un campo ha la forma di un rettangolo. La sua lunghezza è 4 m in meno del triplo della larghezza e il suo perimetro è 64 m. Trova la larghezza e la lunghezza.

Passo 1. Sia $x$ m la larghezza e $y$ m la lunghezza. I dati del problema danno $y = 3x - 4$ e $2x + 2y = 64$. La prima equazione è già risolta rispetto a $y$.

Passo 2. Sostituisci: $2x + 2(3x - 4) = 64$.

Passo 3. Sviluppa: $2x + 6x - 8 = 64$, quindi $8x = 72$ e $x = 9$.

Passo 4. Allora $y = 3 \times 9 - 4 = 23$.

Verifica nel problema: $3 \times 9 - 4 = 23$ e $2 \times 9 + 2 \times 23 = 18 + 46 = 64$. Il campo è largo 9 m e lungo 23 m.
:::

## Dividere in un dato rapporto

In S9 abbiamo diviso una quantità in un dato [[ratio|rapporto]] usando un modello a barra. Dividere $s$ nel rapporto $a : b$ significa trovare $x$ e $y$ con $x + y = s$ e $x : y = a : b$. La seconda condizione dice che $\frac{x}{y} = \frac{a}{b}$, cioè $bx = ay$. La sostituzione dà una regola per ogni divisione di questo tipo.

::: proposition prop:sub-ratio (Dividere in un dato rapporto)
Siano $a$ e $b$ numeri positivi e sia $s$ un numero. Il sistema $x + y = s$, $bx = ay$ ha esattamente una soluzione:
$$x = \frac{as}{a + b}, \qquad y = \frac{bs}{a + b}.$$
:::

::: proof
Poiché $a \neq 0$, l'equazione $bx = ay$ dà $y = \frac{bx}{a}$. Sostituisci in $x + y = s$: $x + \frac{bx}{a} = s$. Moltiplica entrambi i membri per $a$: $ax + bx = as$, cioè $(a + b)x = as$. Poiché $a + b$ è positivo, non è 0, quindi $x = \frac{as}{a + b}$ è l'unica soluzione. Allora
$$y = \frac{b}{a} \times \frac{as}{a + b} = \frac{bs}{a + b}.$$
Ogni passaggio è reversibile, quindi questa coppia è l'unica soluzione del sistema, per il @thm:sub-works.
:::

La regola dice: dividi $s$ in $a + b$ parti uguali e dai $a$ parti a $x$ e $b$ parti a $y$. Questo è il modello a barra di S9, come mostra la @fig:sub-ratio.

::: figure fig:sub-ratio {fig=s14-sub-ratio width=0.75}
Dividere 40 nel rapporto $3 : 5$. La barra ha $3 + 5 = 8$ parti uguali e ogni parte è $40 \div 8 = 5$. Quindi le quote sono $3 \times 5 = 15$ e $5 \times 5 = 25$.
:::

::: example ex:sub-ratio (Biglie)
Lan e Bao si dividono 40 biglie nel rapporto $3 : 5$. Quante ne prende ciascuno?

Passo 1. Sia $x$ la parte di Lan e $y$ la parte di Bao. Allora $x + y = 40$ e $5x = 3y$, quindi $y = \frac{5x}{3}$.

Passo 2. Sostituisci: $x + \frac{5x}{3} = 40$.

Passo 3. Moltiplica per 3: $3x + 5x = 120$, quindi $8x = 120$ e $x = 15$.

Passo 4. Allora $y = \frac{5 \times 15}{3} = 25$.

Verifica: $15 + 25 = 40$ e $15 : 25 = 3 : 5$, perché entrambi i membri di $5 \times 15 = 3 \times 25$ valgono 75. Questo è coerente con la @prop:sub-ratio: $x = \frac{3 \times 40}{8} = 15$.
:::

::: example ex:sub-tickets (Biglietti)
Un biglietto per adulto costa il doppio di un biglietto per bambino. Tre biglietti per adulto e quattro biglietti per bambino costano in tutto 60. Trova il prezzo di ogni biglietto.

Passo 1. Sia $c$ il prezzo di un biglietto per bambino e $a$ quello di un biglietto per adulto. Allora $a = 2c$ e $3a + 4c = 60$.

Passo 2. Sostituisci: $3(2c) + 4c = 60$.

Passo 3. Quindi $10c = 60$ e $c = 6$.

Passo 4. Allora $a = 2 \times 6 = 12$.

Verifica: $12 = 2 \times 6$ e $36 + 24 = 60$. Un biglietto per bambino costa 6 e un biglietto per adulto costa 12.
:::

::: example ex:sub-no-share (Un controesempio: quote che non sono intere)
Si possono dividere 40 biglie nel rapporto $3 : 4$? Il sistema $x + y = 40$, $4x = 3y$ ha una soluzione: $x = \frac{120}{7}$ e $y = \frac{160}{7}$, per la @prop:sub-ratio. Ma una biglia non si può tagliare. Quindi il problema non ha risposta, anche se il sistema ne ha una. Una soluzione del sistema è una risposta al problema solo se ha senso nel problema.
:::

::: pitfall pit:sub-answer (Rispondi alla domanda)
Nell'@ex:sub-field, Bao trova $x = 9$ e si ferma. Ma la domanda chiede la larghezza e la lunghezza. Scrivi la risposta come una frase con le unità: «Il campo è largo 9 m e lungo 23 m». Inoltre verifica la risposta nelle parole del problema, non solo nelle tue equazioni. Se hai scritto un'equazione sbagliata, la coppia può superare la verifica nelle tue equazioni e comunque non corrispondere al problema.
:::

::: check chk:sub-stories
1. Dividi 36 nel rapporto $4 : 5$.
2. Un rettangolo ha perimetro 50 cm. La sua lunghezza è 5 cm in più della larghezza. Trova la larghezza e la lunghezza.
3. Una penna costa il triplo di una matita. Due penne e cinque matite costano in tutto 33. Trova il prezzo di ciascuna.
4. Un numero è 2 in più del triplo di un altro numero e la loro somma è 22. Trova i due numeri.
:::
