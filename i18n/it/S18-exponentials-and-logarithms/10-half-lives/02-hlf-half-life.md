---
title: Il tempo di dimezzamento
source: content/S18-exponentials-and-logarithms/10-half-lives/02-hlf-half-life.md
source_hash: "9ada0958"
translator: agent
reviewed_by: ""
---

Una quantità in [[exponential-decay|decadimento esponenziale]] ha un [[decay-factor|fattore di decadimento]] $b$ compreso tra 0 e 1. Non raddoppia. Si dimezza, e con lo stesso ragionamento usato nella @sec:hlf-doubling-time, si dimezza nello stesso tempo a partire da qualsiasi valore iniziale.

## Dimezzamento da qualsiasi valore iniziale

::: theorem thm:hlf-half-life (Il tempo di dimezzamento)
Sia $Q(t) = a \cdot b^t$ con $a > 0$ e $0 < b < 1$. Esiste esattamente un numero $H > 0$ tale che $Q(t + H) = \frac12 Q(t)$ per ogni numero reale $t$. È
$$ H = \log_b \tfrac12 = \frac{\log 2}{\log \frac1b} = \frac{\ln 2}{\ln \frac1b}, \qquad \text{e} \qquad Q(t) = a \left(\tfrac12\right)^{t/H}. $$
:::

::: proof
Come nella dimostrazione del @thm:hlf-doubling, $Q(t + s) = Q(t) \, b^s$ e $Q(t) > 0$. Quindi $Q(t + s) = \frac12 Q(t)$ esattamente quando $b^s = \frac12$, una condizione che non dipende da $t$. Per il @thm:xeq-solve la sua unica soluzione è $s = \log_b \frac12$, e $s > 0$ perché $x \mapsto b^x$ è decrescente e $\frac12 < 1 = b^0$. Per il cambiamento di base e la proprietà del reciproco, $\log_b \frac12 = \frac{\log \frac12}{\log b} = \frac{-\log 2}{-\log \frac1b} = \frac{\log 2}{\log \frac1b}$. Infine, $b^H = \frac12$ dà $b = \left(\frac12\right)^{1/H}$, quindi $b^t = \left(\frac12\right)^{t/H}$.
:::

::: definition def:hlf-half-life (Tempo di dimezzamento)
Il **tempo di dimezzamento** di un modello di decadimento esponenziale $Q(t) = a \cdot b^t$ è il numero $H = \log_b \frac12$. In ogni intervallo di lunghezza $H$, la quantità si riduce alla metà.
:::

Dopo un tempo di dimezzamento, resta la metà del valore iniziale. Dopo due tempi di dimezzamento, resta un quarto; dopo tre, un ottavo; dopo $n$, la frazione $\frac{1}{2^n}$. La @fig:hlf-halves mostra i passi di dimezzamento dello iodio-131, un isotopo che i medici usano per curare le malattie della tiroide. Il suo tempo di dimezzamento è di circa 8.02 giorni.

::: figure fig:hlf-halves {fig=s18-hlf-halves width=0.7}
La massa di 80 mg di iodio-131, con tempo di dimezzamento 8.02 giorni. Dopo 8.02, 16.04, 24.06 e 32.08 giorni, restano rispettivamente 40, 20, 10 e 5 mg. Il grafico si avvicina a 0 ma non lo raggiunge mai.
:::

::: pitfall pit:hlf-twice (Due tempi di dimezzamento non eliminano tutto)
«Il tempo di dimezzamento è di 8 giorni, quindi dopo 16 giorni non resta nulla.» È falso. Nei secondi 8 giorni sparisce la metà di quello che resta, quindi rimane un quarto. Un modello esponenziale non raggiunge mai 0, perché $b^t > 0$.
:::

## Farmaci nell'organismo

Nel Capitolo 1, un paziente aveva 200 mg di un farmaco nel sangue e l'organismo ne eliminava il 30% ogni ora (@ex:dbl-medicine). La quantità dopo $t$ ore è $200 \cdot 0.7^t$. Il suo tempo di dimezzamento è
$$ H = \frac{\log 2}{\log \frac{1}{0.7}} \approx \frac{0.30103}{0.15490} \approx 1.94 \text{ ore}. $$

::: pitfall pit:hlf-linear (Il tempo di dimezzamento non è una divisione)
«Il 30% viene eliminato ogni ora, quindi il 50% viene eliminato in $\frac{50}{30} \approx 1.67$ ore.» Questo ragionamento tratta il decadimento come lineare. L'organismo elimina il 30% di quanto resta, e quanto resta diventa sempre più piccolo. Dopo 1.67 ore, $0.7^{1.67} \approx 0.55$ del farmaco è ancora presente, più della metà. Il tempo di dimezzamento corretto, 1.94 ore, è più lungo.
:::

Un medico somministra un farmaco più volte, in modo che la quantità nell'organismo rimanga abbastanza alta. Che cosa succede quando ogni dose viene data un tempo di dimezzamento dopo la precedente?

::: proposition prop:hlf-doses (Dosi a ogni tempo di dimezzamento)
Un paziente prende una dose $D$ di un farmaco ai tempi $0, H, 2H, \ldots$, dove $H$ è il tempo di dimezzamento. Subito dopo la $n$-esima dose, la quantità nell'organismo è
$$ A_n = D\left(2 - \frac{1}{2^{n-1}}\right) < 2D. $$
:::

::: proof
Procediamo per induzione su $n$. Subito dopo la prima dose, $A_1 = D = D(2 - 1)$. Supponiamo che la formula valga per $n$. Durante un tempo di dimezzamento la quantità $A_n$ si riduce a $\frac12 A_n$, e poi la dose successiva aggiunge $D$:
$$ A_{n+1} = \frac12 D\left(2 - \frac{1}{2^{n-1}}\right) + D = D - \frac{D}{2^n} + D = D\left(2 - \frac{1}{2^n}\right). $$
È la formula per $n + 1$. Poiché $\frac{1}{2^{n-1}} > 0$, ogni $A_n$ è minore di $2D$.
:::

Quindi la quantità si avvicina a $2D$ ma non lo raggiunge mai, e subito prima di ogni dose è un po' meno di $D$ (@fig:hlf-doses). Una prima dose di $2D$ porta subito il paziente al livello alto.

::: figure fig:hlf-doses {fig=s18-hlf-doses width=0.75}
Dosi di 100 mg ogni 6 ore di un farmaco con tempo di dimezzamento di 6 ore. Subito dopo le dosi, le quantità sono 100, 150, 175, 187.5 e 193.75 mg. Si avvicinano al livello tratteggiato di 200 mg.
:::

## Atomi radioattivi

Un atomo radioattivo può decadere in qualsiasi momento e trasformarsi in un atomo di un altro elemento. In un campione grande, la stessa frazione di atomi decade a ogni secondo, quindi il numero di atomi segue un modello esponenziale. Il tempo di dimezzamento è il tempo entro il quale la metà degli atomi decade. La @fig:hlf-atoms mostra un campione di 64 atomi durante tre tempi di dimezzamento.

::: figure fig:hlf-atoms {fig=s18-hlf-atoms width=0.85}
Un campione di 64 atomi radioattivi. Dopo ogni tempo di dimezzamento, la metà degli atomi rimanenti (bianchi) si è trasformata in atomi di un altro elemento (grigi): restano 64, 32, 16 e 8 atomi. In un campione reale i conteggi sono vicini a questi numeri, ma non esattamente uguali.
:::

Il cesio-137, proveniente dall'incidente di Chernobyl del 1986, ha un tempo di dimezzamento di 30.1 anni. Nel 2026, dopo 40 anni, la frazione $\left(\frac12\right)^{40/30.1} \approx 0.40$ è ancora presente.

Un modello con la [[natural-exponential|funzione esponenziale naturale]] $Q(t) = a\,e^{-kt}$, $k > 0$, ha $b = e^{-k}$, quindi il suo tempo di dimezzamento è $H = \frac{\ln 2}{k}$. I fisici chiamano $k$ la costante di decadimento.

::: check chk:hlf-half-life
1. Trova il tempo di dimezzamento di $Q(t) = 50 \cdot 0.9^t$, con $t$ in ore.
2. Un campione di 80 mg di iodio-131 viene conservato per 40 giorni. Quanto iodio-131 resta?
3. Un farmaco ha un tempo di dimezzamento di 4 ore. Quale frazione di una dose resta dopo 1 giorno?
4. Con le dosi della @prop:hlf-doses, quante dosi sono necessarie prima che la quantità superi $1.99\,D$?
:::
