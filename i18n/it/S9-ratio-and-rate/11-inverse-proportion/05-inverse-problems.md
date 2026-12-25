---
title: Risolvere problemi inversi
source: content/S9-ratio-and-rate/11-inverse-proportion/05-inverse-problems.md
source_hash: "57a539e7"
translator: agent
reviewed_by: ""
---

Un campo estivo ha cibo per 6 persone per 10 giorni. Dopo 2 giorni arrivano altre 2 persone. Per quanti giorni ancora basta il cibo? In questo problema c'è un cambiamento a metà strada, quindi la formula $y = c \div x$ da sola non basta. Ma un'idea risolve tutto, e anche gli altri problemi di questa sezione: trova prima il totale.

## Trova prima il totale

Il prodotto costante di una proporzionalità inversa è il totale della storia. Quando conosci il totale, ogni domanda diventa una divisione.

::: proposition prop:ivp-total-first (Trova prima il totale)
Siano $x$ e $y$ inversamente proporzionali, e sia nota una coppia $(x_1, y_1)$. Allora per ogni valore $x_2$ della prima grandezza, il valore corrispondente della seconda grandezza è $y_2 = (x_1 \times y_1) \div x_2$.
:::

::: proof
Le grandezze sono inversamente proporzionali, quindi il prodotto è lo stesso per ogni coppia: $x_2 \times y_2 = x_1 \times y_1$. Dividiamo entrambi i membri per $x_2$, che è maggiore di 0. Si ottiene $y_2 = (x_1 \times y_1) \div x_2$.
:::

Il metodo ha tre passi. Primo, chiediti se la risposta deve essere maggiore o minore. Secondo, trova il totale $x_1 \times y_1$ e scrivi la sua unità. Terzo, dividi il totale per il nuovo valore. Un'unità come «giornate di lavoro» o «giornate-persona» ti aiuta a capire che cosa significa il totale.

## Lavoratori e giorni

::: example ex:ivp-workers (Muratori e giorni)
Sei muratori costruiscono un muro in 8 giorni. Quanto ci mettono 4 muratori? Supponiamo che tutti i muratori lavorino ogni giorno allo stesso [[rate|ritmo]].

Passo 1. Con meno muratori ci vuole più tempo, quindi la risposta è maggiore di 8 giorni.

Passo 2. Il totale è $6 \times 8 = 48$ giornate di lavoro. È il lavoro che serve per il muro.

Passo 3. Se lo dividono quattro muratori: $48 \div 4 = 12$ giorni.

Passo 4. Verifica: 12 è maggiore di 8, come detto nel Passo 1, e $4 \times 12 = 48$.
:::

## Velocità e tempo

::: example ex:ivp-train (Un treno più lento)
Un treno va da una città a un'altra a 90 km/h in 4 ore. Un giorno, per lavori sui binari, può andare solo a 60 km/h. Quanto dura il viaggio?

Passo 1. Un treno più lento impiega più tempo, quindi la risposta è maggiore di 4 ore.

Passo 2. Il totale è la distanza: $90 \times 4 = 360$ km.

Passo 3. A 60 km/h: $360 \div 60 = 6$ ore.

L'ipotesi è che il treno vada alla stessa velocità per tutto il viaggio. Un treno vero è più lento quando parte e quando si ferma, quindi 6 ore è una buona stima, non un tempo esatto.
:::

## Persone e giorni di cibo

Ora torniamo al campo estivo. La @fig:ivp-food rappresenta il cibo come quadratini: un quadratino è il cibo per una persona per un giorno.

::: figure fig:ivp-food {fig=s9-ivp-food width=1}
Il cibo del campo estivo: ogni quadratino è il cibo per una persona per un giorno. Ci sono $6 \times 10 = 60$ quadratini. Nei primi 2 giorni, 6 persone mangiano 12 quadratini. I 48 quadratini che restano bastano per 8 persone per 6 giorni.
:::

::: example ex:ivp-food-steps (Cibo per un campo estivo)
Un campo estivo ha cibo per 6 persone per 10 giorni. Dopo 2 giorni arrivano altre 2 persone. Per quanti giorni ancora basta il cibo?

Passo 1. Trova il totale del cibo: $6 \times 10 = 60$ giornate-persona.

Passo 2. Nei primi 2 giorni 6 persone consumano $6 \times 2 = 12$ giornate-persona.

Passo 3. Il cibo che resta è $60 - 12 = 48$ giornate-persona.

Passo 4. Ora ci sono $6 + 2 = 8$ persone. Si dividono il cibo rimasto: $48 \div 8 = 6$ giorni.

Il cibo basta per altri 6 giorni. In tutto dura $2 + 6 = 8$ giorni, non 10. L'ipotesi è che ogni persona mangi la stessa quantità ogni giorno.
:::

Qui sarebbe sbagliato calcolare $60 \div 8 = 7.5$ giorni: ci si dimentica del cibo che le 6 persone hanno mangiato prima che arrivassero le altre. I quadratini della @fig:ivp-food lo mostrano: le prime 2 colonne non ci sono più.

## Grandezza e numero delle piastrelle

Con le piastrelle di un pavimento il totale è di un altro tipo: un'area. Se le piastrelle sono più grandi, per coprire il pavimento ne servono meno. La @fig:ivp-tiles mostra un pavimento con piastrelle di tre grandezze.

::: figure fig:ivp-tiles {fig=s9-ivp-tiles width=1}
Un pavimento di 120 cm per 180 cm con piastrelle quadrate. (a) Piastrelle con il lato di 20 cm: 6 per 9, quindi 54 piastrelle. (b) Piastrelle con il lato di 30 cm: 4 per 6, quindi 24 piastrelle. (c) Piastrelle con il lato di 60 cm: 2 per 3, quindi 6 piastrelle.
:::

::: example ex:ivp-tiles (Piastrelle su un pavimento)
Il pavimento della @fig:ivp-tiles ha un'area di $120 \times 180 = 21{,}600$ centimetri quadrati.

- Una piastrella di 20 cm ha un'area di $20 \times 20 = 400$ centimetri quadrati, e $21{,}600 \div 400 = 54$ piastrelle.
- Una piastrella di 30 cm ha un'area di 900 centimetri quadrati, e $21{,}600 \div 900 = 24$ piastrelle.
- Una piastrella di 60 cm ha un'area di 3600 centimetri quadrati, e $21{,}600 \div 3600 = 6$ piastrelle.

L'area di una piastrella e il numero di piastrelle sono inversamente proporzionali: $400 \times 54$, $900 \times 24$ e $3600 \times 6$ danno tutti $21{,}600$.
:::

Guarda invece il lato di una piastrella, non la sua area. Da 30 cm a 60 cm, il lato raddoppia, ma il numero di piastrelle passa da 24 a 6: si divide per 4, non per 2. Quindi il lato di una piastrella e il numero di piastrelle non sono inversamente proporzionali. È l'area di una piastrella a essere inversamente proporzionale al numero di piastrelle. L'ipotesi è che le piastrelle coprano il pavimento senza spazi vuoti e senza tagli.

## Ipotesi

Ogni problema di questa sezione si basa su un'ipotesi. Scrivila insieme alla risposta.

- Lavoro: tutti lavorano allo stesso ritmo, e anche in tanti non si ostacolano.
- Velocità e tempo: la velocità resta la stessa per tutto il viaggio.
- Cibo: ogni persona mangia la stessa quantità ogni giorno.
- Piastrelle: coprono il pavimento senza spazi vuoti e senza tagli.

Se un'ipotesi è falsa, la risposta è solo una stima. Un muro non si può costruire in pochi minuti con 1000 muratori, perché non ci stanno tutti accanto al muro.

::: pitfall pit:ivp-wrong-total (Il totale sbagliato)
Rosa legge: «3 rubinetti riempiono un serbatoio in 20 minuti. Quanto tempo impiegano 5 rubinetti?». Calcola $3 + 20 = 23$ e $23 \div 5 = 4.6$ minuti. In una proporzionalità inversa il totale è un prodotto, non una somma. Il totale è $3 \times 20 = 60$ minuti-rubinetto, e 5 rubinetti impiegano $60 \div 5 = 12$ minuti.
:::

::: check chk:ivp-problems
1. Otto operai scavano un fosso in 15 giorni. In quanti giorni lo scavano 12 operai? Scrivi la tua ipotesi.
2. Un autobus viaggia a 75 km/h e impiega 2 ore. A che velocità deve andare per impiegare 1.5 ore?
3. Una nave ha cibo per 20 marinai per 30 giorni. Dopo 10 giorni 4 marinai lasciano la nave. Per quanti giorni ancora basta il cibo?
4. Un muro è rivestito con 72 piastrelle quadrate di lato 10 cm. Quante piastrelle quadrate di lato 20 cm servirebbero per lo stesso muro?
:::
