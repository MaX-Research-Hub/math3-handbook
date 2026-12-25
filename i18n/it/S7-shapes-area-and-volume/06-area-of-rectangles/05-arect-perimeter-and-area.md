---
title: La recinzione e il campo
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/05-arect-perimeter-and-area.md
source_hash: "018bbc64"
translator: agent
reviewed_by: ""
---

La famiglia di Kim ha 20 m di recinzione per il recinto dei conigli. Il recinto deve essere un rettangolo, con i lati di un numero naturale di metri. «La forma conta?» si chiede Kim. «La recinzione è sempre di 20 m.» In questa sezione scopri che la lunghezza attorno a una figura e la sua area sono due cose diverse.

## Stessa recinzione, aree diverse

La lunghezza tutto attorno a una figura è il suo [[perimeter|perimetro]]. Per un rettangolo è la lunghezza più la larghezza più la lunghezza più la larghezza. Una recinzione di 20 m circonda un rettangolo quando la lunghezza e la larghezza insieme fanno 10 m. La @fig:arect-same-perimeter mostra tutti i rettangoli che Kim può fare.

::: figure fig:arect-same-perimeter {fig=s7-arect-same-perimeter width=0.95}
Cinque rettangoli, ognuno con perimetro 20 cm. Per il recinto di Kim, leggi ogni centimetro come 1 m. Sotto ogni rettangolo c'è la sua area.
:::

La recinzione è la stessa per ogni recinto, ma le aree vanno da $9\ \text{m}^2$ a $25\ \text{m}^2$. Il recinto lungo e stretto, 9 m per 1 m, ha un'area di soli $9\ \text{m}^2$. Il recinto quadrato, 5 m per 5 m, ha un'area di $25\ \text{m}^2$, quasi tre volte tanto. Quindi per i conigli la forma conta.

::: proposition prop:arect-square-wins (Il quadrato vince)
Tra tutti i rettangoli con lo stesso perimetro, il quadrato ha l'area più grande.
:::

::: proof (Perché funziona)
Prendi un rettangolo che non è un quadrato, per esempio 7 m per 3 m nella @fig:arect-square-wins (a). Il quadrato con lo stesso perimetro ha il lato a metà strada tra i due lati, qui 5 m. Il rettangolo è 2 m più lungo e 2 m meno largo di questo quadrato. Taglia la striscia in fondo, 2 m per 3 m. Girala e mettila sopra il resto, come in (b). Ora i pezzi riempiono il quadrato 5 per 5, tranne un angolo di 2 per 2. Quindi l'area del rettangolo è l'area del quadrato meno un quadratino: $21 = 25 - 4$. Lo stesso taglio funziona per qualsiasi rettangolo che non è un quadrato, quindi la sua area è sempre minore dell'area del quadrato.
:::

::: figure fig:arect-square-wins {fig=s7-arect-square-wins width=0.75}
(a) Un rettangolo 7 per 3 con una striscia 2 per 3 in fondo. (b) La striscia viene girata e spostata in cima: i pezzi riempiono un quadrato 5 per 5 tranne un angolo 2 per 2.
:::

## Stessa area, recinzioni diverse

Torna ai rettangoli di area $24\ \text{cm}^2$ nella @fig:arect-area-24. Hanno tutti la stessa area. I loro perimetri sono:

- 24 per 1: $24 + 1 + 24 + 1 = 50$ cm;
- 12 per 2: $12 + 2 + 12 + 2 = 28$ cm;
- 8 per 3: $8 + 3 + 8 + 3 = 22$ cm;
- 6 per 4: $6 + 4 + 6 + 4 = 20$ cm.

La striscia lunga e stretta ha bisogno della recinzione più lunga, e il rettangolo più simile a un quadrato ha bisogno della recinzione più corta. Quindi due figure con la stessa area possono avere perimetri diversi, e due figure con lo stesso perimetro possono avere aree diverse. L'area e il perimetro misurano cose diverse: l'area conta i quadratini dentro, il perimetro misura il bordo.

::: pitfall pit:arect-mix (L'area non è il perimetro)
Ben dice: «Il mio rettangolo ha un perimetro più grande di quello di Lan, quindi ha anche un'area più grande.» Non è sempre così. Nella @fig:arect-game, il rettangolo 6 per 1 di Lan ha il perimetro più grande, 14, ma l'area più piccola, 6. Fai attenzione anche alle unità: il perimetro è una lunghezza, in cm o m, e l'area è in unità quadrate, come $\text{cm}^2$ o $\text{m}^2$.
:::

::: example ex:arect-same-numbers (Stesso numero, cose diverse)
Guarda la figura C nella @fig:arect-practice. La sua area è $24\ \text{cm}^2$ e il suo perimetro è 24 cm. I due numeri sono uguali, ma non sono la stessa cosa. Misura la stessa figura in millimetri: l'area diventa $2400\ \text{mm}^2$ e il perimetro 240 mm.
:::

## Gioco: area o recinzione?

Un gioco per due giocatori, con due dadi, una moneta, carta quadrettata e una matita per ogni giocatore. In ogni turno, ogni giocatore lancia i due dadi e disegna un rettangolo con quelle misure sulla carta quadrettata. Poi un giocatore lancia la moneta. Testa: il giocatore con l'area più grande vince il turno. Croce: il giocatore con il perimetro più grande vince. Se i due numeri sono uguali, nessuno vince il turno. Giocate 10 turni. La @fig:arect-game mostra un turno. Se esce testa, Ben vince con un'area di 9. Se esce croce, Lan vince con una recinzione di 14.

::: figure fig:arect-game {fig=s7-arect-game width=0.75}
Un turno del gioco: Lan lancia 6 e 1, e Ben lancia 3 e 3.
:::

Dopo qualche turno, parlatene. Quali lanci sono buoni per l'area? Quali sono buoni per la recinzione? Un rettangolo può vincere in entrambi i casi?

::: check chk:arect-perimeter-area
1. Calcola l'area e il perimetro di un rettangolo 8 m per 2 m e di un quadrato 4 m per 4 m. Che cosa noti?
2. Un rettangolo ha perimetro 16 cm e i lati di un numero naturale di centimetri. Quale rettangolo di questo tipo ha l'area più grande?
3. Disegna due rettangoli con area $12\ \text{cm}^2$ e perimetri diversi.
:::
