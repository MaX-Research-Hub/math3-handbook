---
title: "Crescita per un fattore"
source: content/S18-exponentials-and-logarithms/01-doubling/02-dbl-growth-factor.md
source_hash: "59d6e55d"
translator: agent
reviewed_by: ""
---

Il riso sulla scacchiera raddoppia da una casella all'altra. Molte quantità crescono nello stesso modo, ma con un altro fattore. Una coltura di batteri triplica ogni ora. Una città cresce del 3% ogni anno. In ogni caso, un passo moltiplica la quantità per lo stesso numero.

## Fattore di crescita e valore iniziale

::: definition def:dbl-growth (Crescita per un fattore fisso)
Una quantità varia a passi e i suoi valori sono $Q_0, Q_1, Q_2, \dots$. La quantità cresce del fattore fisso $b > 1$ quando ogni valore è $b$ volte il valore che lo precede: $Q_{n+1} = b \cdot Q_n$ per ogni $n$. Il numero $b$ è il **fattore di crescita** e il primo valore $a = Q_0$ è il **valore iniziale**.
:::

I passi possono essere ore, anni, caselle di una scacchiera o pieghe di un foglio. Per il riso, i passi sono le caselle, il valore iniziale è 1 e il fattore di crescita è 2.

::: proposition prop:dbl-formula (La regola della crescita per un fattore)
Se una quantità ha il valore iniziale $a$ e cresce del fattore $b$, allora dopo $n$ passi il suo valore è
$$ Q_n = a \cdot b^n. $$
:::

::: proof
La regola $Q_{n+1} = b \cdot Q_n$ dà $Q_1 = a \cdot b$, poi $Q_2 = b \cdot Q_1 = a \cdot b^2$, poi $Q_3 = a \cdot b^3$. Ogni passo aggiunge un altro fattore $b$ e nulla di più. Dopo $n$ passi ci sono $n$ fattori $b$, quindi $Q_n = a \cdot b^n$.
:::

Una quantità di questa forma mostra una **crescita esponenziale**: il numero di passi $n$ è nell'[[exponent|esponente]]. La parola «esponenziale» indica dove si trova la variabile, non quanto rapidamente la quantità cresce all'inizio.

::: example ex:dbl-bacteria
Una coltura ha 100 batteri a mezzogiorno, e ogni batterio si divide in due ogni ora. Quanti batteri ci sono alle 6 del pomeriggio?

Il valore iniziale è $a = 100$ e il fattore di crescita è $b = 2$, con un passo di un'ora. Dopo 6 passi ci sono $100 \cdot 2^6 = 6400$ batteri. La @fig:dbl-bacteria mostra i conteggi.
:::

::: figure fig:dbl-bacteria {fig=s18-dbl-bacteria width=0.8}
I batteri dell'@ex:dbl-bacteria, contati ogni ora a partire da mezzogiorno. Le altezze sono $100 \cdot 2^n$ per $n = 0, 1, \dots, 6$. Ogni freccia moltiplica per 2.
:::

## Rapporti uguali

Come si riconosce in una tabella la crescita per un fattore? Si divide ogni valore per quello che lo precede.

::: proposition prop:dbl-ratio-test (Il criterio del rapporto)
Siano $Q_0, Q_1, Q_2, \dots$ valori positivi. Hanno la forma $Q_n = a \cdot b^n$ esattamente quando il rapporto $\frac{Q_{n+1}}{Q_n}$ è lo stesso numero $b$ per ogni $n$. Allora $a = Q_0$.
:::

::: proof
Se $Q_n = a \cdot b^n$, allora $\frac{Q_{n+1}}{Q_n} = \frac{a \cdot b^{n+1}}{a \cdot b^n} = b$ per ogni $n$, per la proprietà del quoziente delle [[laws-of-exponents|potenze]]. Viceversa, se ogni rapporto è $b$, allora $Q_{n+1} = b \cdot Q_n$ per ogni $n$, e la @prop:dbl-formula dà $Q_n = Q_0 \cdot b^n$.
:::

Una regola lineare ha differenze uguali: da un passo all'altro aggiunge lo stesso numero. La crescita per un fattore ha rapporti uguali: da un passo all'altro moltiplica per lo stesso numero. La @fig:dbl-ratios mostra i due criteri sulla stessa riga di numeri.

::: figure fig:dbl-ratios {fig=s18-dbl-ratios width=0.9}
La riga 3, 6, 12, 24, 48. I rapporti, scritti sopra, sono tutti 2, quindi la riga cresce del fattore 2. Le differenze, scritte sotto, sono 3, 6, 12 e 24, che non sono uguali, quindi la riga non è lineare.
:::

::: example ex:dbl-which-table
Quali righe crescono per un fattore fisso? Indica la regola.

(a) 5, 15, 45, 135 (b) 2, 6, 10, 14 (c) 80, 88, 96.8, 106.48

(a) I rapporti sono $\frac{15}{5} = \frac{45}{15} = \frac{135}{45} = 3$. Quindi $Q_n = 5 \cdot 3^n$. (b) I rapporti sono 3 e poi $\frac{10}{6}$, diversi tra loro. Le differenze sono tutte 4, quindi questa riga è lineare: $Q_n = 2 + 4n$. (c) I rapporti sono $\frac{88}{80} = 1.1$, $\frac{96.8}{88} = 1.1$ e $\frac{106.48}{96.8} = 1.1$. Quindi $Q_n = 80 \cdot 1.1^n$.
:::

## Le percentuali come fattori

Una crescita del $p$ % in un passo aggiunge $\frac{p}{100}$ della quantità alla quantità stessa. Il nuovo valore è $Q \cdot \left(1 + \frac{p}{100}\right)$. Questo numero è il [[multiplier|moltiplicatore]] di S9 ed è il fattore di crescita. Una crescita del 3% ha il fattore $1.03$ e una crescita del 50% ha il fattore $1.5$.

::: example ex:dbl-town
Una città ha 20 000 abitanti e il numero cresce del 3% ogni anno. Scrivi il numero dopo $n$ anni e calcolalo per $n = 10$.

Il fattore è $b = 1.03$, quindi il numero dopo $n$ anni è $20\,000 \cdot 1.03^n$. Dopo 10 anni è $20\,000 \cdot 1.03^{10} \approx 20\,000 \cdot 1.3439 \approx 26\,900$.
:::

::: pitfall pit:dbl-add-percents (Le percentuali non si sommano)
«La città cresce del 10% all'anno, quindi in tre anni cresce del 30%.» Questo è falso. Il fattore per tre anni è $1.1^3 = 1.331$, quindi la crescita è del 33.1%. Ogni anno aggiunge il 10% di un numero maggiore di quello dell'anno precedente (@fig:dbl-percents). Le crescite di più passi si moltiplicano; non si sommano.
:::

::: figure fig:dbl-percents {fig=s18-dbl-percents width=0.75}
Una quantità di 100 che cresce del 10% all'anno. Le barre mostrano 100, 110, 121 e 133.1. La linea tratteggiata a 130 è la risposta errata del @pit:dbl-add-percents. Ogni anno aggiunge più dell'anno precedente: 10, poi 11, poi 12.1.
:::

::: check chk:dbl-growth-factor
1. Una quantità ha il valore iniziale 7 e il fattore di crescita 2. Scrivi il suo valore dopo $n$ passi e calcolalo per $n = 5$.
2. La riga 4, 6, 9, 13.5 cresce per un fattore fisso? In caso affermativo, indica la regola.
3. Indica il fattore di crescita di una crescita dell'8% all'anno e di una crescita del 100% all'anno.
4. Un prezzo cresce del 5% all'anno per due anni. Di che percentuale è cresciuto in totale?
:::
