---
title: "Tornare nel tempo"
source: content/S18-exponentials-and-logarithms/01-doubling/05-dbl-back-in-time.md
source_hash: "39192af1"
translator: agent
reviewed_by: ""
---

Una coltura di batteri ha ora 1000 cellule e raddoppia ogni ora. Dopo 3 ore ha $1000 \cdot 2^3 = 8000$ cellule. Quante cellule aveva 3 ore prima?

## Passi negativi

Tornare indietro di un'ora annulla un raddoppio, quindi dimezza il numero. Un'ora prima c'erano 500 cellule, due ore prima 250, e tre ore prima 125. Con un [[negative-exponent|esponente negativo]] di S15 (@def:exp-negative), il numero di tre ore prima è
$$ 1000 \cdot 2^{-3} = 1000 \cdot \frac18 = 125. $$
Quindi la regola $1000 \cdot 2^t$ vale anche per il passato, con $t$ negativo (@fig:dbl-timeline).

::: figure fig:dbl-timeline {fig=s18-dbl-timeline width=0.95}
Una linea del tempo in ore, con $t = 0$ adesso. Sopra ogni ora c'è il numero $1000 \cdot 2^t$ della coltura: 125, 250, 500 nel passato, 1000 adesso, e 2000, 4000, 8000 nel futuro. Ogni passo verso destra raddoppia il numero, e ogni passo verso sinistra lo dimezza.
:::

::: proposition prop:dbl-all-integers (Crescita a ogni istante intero)
Sia $a > 0$ e $b > 0$, e poniamo $Q(t) = a \cdot b^t$ per ogni intero $t$. Allora:

1. $Q(t + 1) = b \cdot Q(t)$ per ogni intero $t$, positivo, zero o negativo;
2. $Q(s + t) = Q(s) \cdot b^t$ per tutti gli interi $s$ e $t$.
:::

::: proof
Le proprietà delle potenze valgono per tutti gli esponenti interi (@thm:exp-laws-integers). Quindi $b^{t+1} = b^t \cdot b$, e $Q(t + 1) = a \cdot b^t \cdot b = b \cdot Q(t)$. Allo stesso modo, $b^{s+t} = b^s \cdot b^t$ dà $Q(s + t) = a \cdot b^s \cdot b^t = Q(s) \cdot b^t$.
:::

La parte 2 dice che l'istante in cui si comincia non conta. Da qualsiasi istante $s$, dopo altri $t$ passi la quantità viene moltiplicata per $b^t$. La proprietà delle potenze $b^{s+t} = b^s b^t$ è una legge di crescita: crescere per $s$ passi e poi per $t$ passi equivale a crescere per $s + t$ passi.

## Il decadimento è la crescita al contrario

Dimezzare è raddoppiare al contrario. In simboli, $\left(\frac12\right)^t = \frac{1}{2^t} = 2^{-t}$. In generale, $\left(\frac1b\right)^t = b^{-t}$ per ogni intero $t$. Quindi i valori di un decadimento con fattore $\frac1b$ sono i valori di una crescita con fattore $b$, letti da destra a sinistra (@fig:dbl-mirror).

::: figure fig:dbl-mirror {fig=s18-dbl-mirror width=0.8}
I punti $(t, 2^t)$ e $\left(t, \left(\frac12\right)^t\right)$ per $t = -3, \dots, 3$. Ciascun insieme di punti è il simmetrico dell'altro rispetto all'asse verticale, perché $\left(\frac12\right)^t = 2^{-t}$. Entrambi passano per $(0, 1)$.
:::

## Cambiare il passo

Una coltura raddoppia ogni 20 minuti. In un'ora ci sono tre passi di 20 minuti, quindi il fattore all'ora è $2^3 = 8$. In un giorno di 24 ore ci sono 72 passi, quindi il fattore al giorno è $2^{72} \approx 4.7 \times 10^{21}$. Un passo più lungo ha fattore $b^k$, per la proprietà $\left(b^k\right)^n = b^{kn}$ (@fig:dbl-steps).

::: figure fig:dbl-steps {fig=s18-dbl-steps width=0.9}
Un'ora come tre passi di 20 minuti. Ogni passo breve moltiplica per 2, quindi l'ora moltiplica per $2 \cdot 2 \cdot 2 = 8$. Sotto, la domanda per un passo di 10 minuti: quale fattore, usato due volte, dà 2?
:::

::: example ex:dbl-decade
Una città cresce del 3% all'anno. Con quale fattore cresce in 10 anni? In 30 anni?

Il fattore all'anno è $1.03$. Il fattore per 10 anni è $1.03^{10} \approx 1.344$, una crescita di circa il 34%. Il fattore per 30 anni è $1.03^{30} = \left(1.03^{10}\right)^3 \approx 1.344^3 \approx 2.43$. In 30 anni la città più che raddoppia.
:::

Ora procediamo al contrario. Una coltura cresce di un fattore 8 ogni ora. Qual è il suo fattore per 20 minuti? È un numero $c$ con $c^3 = 8$, quindi $c = 2$. Qual è il suo fattore per 10 minuti? Un numero $c$ con $c^6 = 8$, cioè $c^2 = 2$. Quindi $c = \sqrt2 \approx 1.414$, la radice quadrata di S15. E il suo fattore per minuto? Serve un numero $c$ con $c^{60} = 8$, cioè $c^{20} = 2$. Il Capitolo 2 dà un nome a questo numero, la radice $\sqrt[20]{2}$, e lo scrive come potenza: $2^{1/20}$.

::: pitfall pit:dbl-divide-factor (Non dividere il fattore)
«Il fattore per ora è 8, quindi il fattore per 20 minuti è $\frac83$.» Questo è falso: tre passi con fattore $\frac83$ danno $\left(\frac83\right)^3 \approx 19$, non 8. I fattori dei passi si moltiplicano, quindi un passo di un terzo di un'ora ha un fattore il cui cubo è 8. Se si divide il tempo, si divide l'esponente, non il fattore.
:::

::: check chk:dbl-back-in-time
1. Una quantità è ora 640 e raddoppia ogni anno. Quanto era 4 anni prima?
2. Scrivi $\left(\frac13\right)^{-2}$ e $3^{-2}$ come frazioni o numeri interi.
3. Un prezzo cresce del 2% al mese. Scrivi il suo fattore per un anno di 12 mesi e calcolalo con tre cifre decimali.
4. Una coltura triplica ogni 30 minuti. Qual è il suo fattore per 2 ore? Per 15 minuti?
:::
