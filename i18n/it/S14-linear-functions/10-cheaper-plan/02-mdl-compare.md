---
title: Quale tariffa conviene?
source: content/S14-linear-functions/10-cheaper-plan/02-mdl-compare.md
source_hash: "7feeb617"
translator: agent
reviewed_by: ""
---

Riprendiamo in esame le due tariffe telefoniche dell'introduzione, $y = 4x + 50$ per la tariffa A e $y = x + 110$ per la tariffa B. La tariffa A parte da un valore più basso, ma la tariffa B cresce più lentamente. Quindi all'inizio conviene la tariffa A, ma a un certo punto la tariffa B la raggiunge. Dove si trova quel punto, e che cosa succede dopo?

## Il punto d'incontro decide

Le due tariffe costano uguale quando $4x + 50 = x + 110$. Questo dà $3x = 60$ e $x = 20$. Quindi le rette si incontrano in $(20, 130)$. Per stabilire quale tariffa conviene per un dato valore di $x$, confrontiamo i costi, come nella [[linear-inequality|disequazione di primo grado]] $4x + 50 < x + 110$ di S11. Il teorema che segue fa questo per tutte le coppie di tariffe in una volta sola.

::: theorem thm:mdl-cheaper (Quale tra due modelli è più basso)
Siano $y = m_1 x + b_1$ e $y = m_2 x + b_2$ due modelli lineari con $m_1 > m_2$, e sia
$$x^{*} = \frac{b_2 - b_1}{m_1 - m_2}.$$
Allora $m_1 x + b_1 < m_2 x + b_2$ per $x < x^{*}$, i due valori sono uguali per $x = x^{*}$, e $m_1 x + b_1 > m_2 x + b_2$ per $x > x^{*}$.
:::

::: proof
Per la @prop:mdl-sum, la differenza dei due valori è
$$(m_1 x + b_1) - (m_2 x + b_2) = (m_1 - m_2)x - (b_2 - b_1) = (m_1 - m_2)(x - x^{*}),$$
dato che $(m_1 - m_2)x^{*} = b_2 - b_1$. Il primo fattore $m_1 - m_2$ è positivo. Quindi la differenza ha il segno di $x - x^{*}$: è negativa per $x < x^{*}$, nulla per $x = x^{*}$ e positiva per $x > x^{*}$.
:::

A parole: il modello con il tasso maggiore è più basso prima del punto d'incontro e più alto dopo. Per valori in ingresso grandi vince il modello con il tasso minore.

::: example ex:mdl-phone (Le due tariffe telefoniche)
La tariffa A ha il tasso maggiore, $m_1 = 4$ e $b_1 = 50$. La tariffa B ha $m_2 = 1$ e $b_2 = 110$. Allora $x^{*} = \frac{110 - 50}{4 - 1} = 20$. Per il @thm:mdl-cheaper, la tariffa A conviene sotto i 20 gigabyte, le due tariffe costano uguale a 20 gigabyte, e la tariffa B conviene sopra i 20 gigabyte. Verifica con 10 gigabyte: A costa 90 e B costa 120. Con 30 gigabyte: A costa 170 e B costa 140.
:::

::: example ex:mdl-never (Un controesempio: tariffe che non si scambiano mai di posto)
La tariffa C costa 60 al mese e 4 per ogni gigabyte. Ha lo stesso tasso della tariffa A, quindi il teorema non si applica. Le rette $y = 4x + 50$ e $y = 4x + 60$ sono parallele, come nel Capitolo 5, e non si incontrano mai. La tariffa A costa 10 in meno per qualsiasi quantità di dati.

La tariffa D costa 40 al mese e 3 per ogni gigabyte. Rispetto alla tariffa A, $x^{*} = \frac{40 - 50}{4 - 3} = -10$. Ogni quantità di dati è almeno 0, quindi sta a destra di $-10$. Quindi la tariffa D conviene rispetto alla tariffa A per qualsiasi quantità di dati. Il punto d'incontro esiste, ma fuori dai valori in ingresso che hanno senso.
:::

## Tre tariffe

Con tre tariffe facciamo i confronti a coppie, e i punti d'incontro dividono i valori in ingresso in intervalli. La @fig:mdl-three mostra tre modi di pagare una piscina.

::: figure fig:mdl-three {fig=s14-mdl-three width=0.65}
Il costo mensile di tre modi di pagare una piscina: $y = 20x$ a ingresso, $y = 10x + 60$ con una tessera e $y = 150$ con un abbonamento. La linea tratteggiata spessa è il costo più basso per ogni numero di ingressi. Passa da una tariffa all'altra a 6 e a 9 ingressi.
:::

::: example ex:mdl-three (Tre modi di pagare)
Una piscina ha tre tariffe. P: 20 per ogni ingresso. Q: una tessera da 60 al mese, e poi 10 per ogni ingresso. R: un abbonamento da 150 al mese, con qualsiasi numero di ingressi. Quale conviene per ogni numero $x$ di ingressi in un mese?

Passo 1. Scrivi i modelli: P è $y = 20x$, Q è $y = 10x + 60$ e R è $y = 150$, con tasso 0.

Passo 2. Trova i punti d'incontro delle coppie. P e Q: $20x = 10x + 60$, quindi $x = 6$. Q e R: $10x + 60 = 150$, quindi $x = 9$. P e R: $20x = 150$, quindi $x = 7.5$.

Passo 3. Usa il @thm:mdl-cheaper per ogni coppia. Per $x < 6$, P costa meno di Q e, poiché $x < 7.5$, P costa meno di R. Per $6 < x < 9$, Q costa meno di P e, poiché $x < 9$, Q costa meno di R. Per $x > 9$, R costa meno di Q e, poiché $x > 7.5$, R costa meno di P.

Passo 4. Rispondi e verifica. Paga a ingresso fino a 5 ingressi, prendi la tessera per 7 o 8 ingressi e compra l'abbonamento per 10 o più ingressi. A 6 ingressi P e Q costano entrambi 120, e a 9 ingressi Q e R costano entrambi 150. Verifica con 8 ingressi: P costa 160, Q costa 140 e R costa 150.
:::

Il punto d'incontro 7.5 tra P e R non cambia la risposta, perché lì Q costa meno di entrambi.

::: pitfall pit:mdl-one-number (Un solo numero non è la risposta)
Alla domanda «quale tariffa telefonica conviene?» Lan trova $x = 20$ e scrive «20 gigabyte». Questo è il punto in cui le due tariffe costano uguale, ma non è la risposta alla domanda. La risposta indica una tariffa per ogni intervallo di valori in ingresso: La tariffa A sotto i 20 gigabyte e la tariffa B sopra. Prova un valore in ingresso da ciascuna parte, per essere sicuro di non averle scambiate.
:::

::: check chk:mdl-compare
1. La tariffa E costa $5x + 30$ e la tariffa F costa $3x + 70$. Per quali valori di $x$ conviene la tariffa E?
2. Il taxi A chiede 10 all'inizio e 3 per ogni chilometro. Il taxi B chiede 4 all'inizio e 4 per ogni chilometro. Quale taxi conviene per una corsa di 4 km e per una corsa di 10 km? Dove si incontrano le due tariffe?
3. Due tariffe costano $6x + 25$ e $6x + 40$. Dove si incontrano le loro rette?
4. La tariffa G costa 30 al mese e 5 per ogni ora. La tariffa H costa 20 al mese e 2 per ogni ora. La tariffa H conviene per qualsiasi numero di ore? Usa il @thm:mdl-cheaper.
:::
