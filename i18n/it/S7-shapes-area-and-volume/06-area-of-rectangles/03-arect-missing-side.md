---
title: Trova un lato mancante
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/03-arect-missing-side.md
source_hash: "0c3d9119"
translator: agent
reviewed_by: ""
---

La classe di Lan progetta un orto nel giardino della scuola. Deve avere un'area di $24\ \text{m}^2$, e deve essere lungo 6 m per stare accanto al muro. Quanto deve essere largo? In questa sezione lavori a ritroso: dall'area e da un lato trovi l'altro lato.

## Dividi l'area per il lato

Guarda la @fig:arect-missing (a). Sappiamo che lunghezza per larghezza dà l'area: $6 \times \text{larghezza} = 24$. Quale numero moltiplicato per 6 dà 24? È 4, perché $6 \times 4 = 24$. Quindi l'orto deve essere largo 4 m. Abbiamo trovato la larghezza con una [[division|divisione]]: $24 \div 6 = 4$.

::: figure fig:arect-missing {fig=s7-arect-missing width=0.75}
(a) Un rettangolo lungo 6 m con area $24\ \text{m}^2$. (b) Un quadrato con area $49\ \text{cm}^2$.
:::

::: proposition prop:arect-missing (Un lato mancante)
Se conosci l'area di un rettangolo e uno dei suoi lati, l'altro lato è
$$\text{larghezza} = \text{area} \div \text{lunghezza}.$$
L'area e la lunghezza devono usare unità corrispondenti, come metri quadrati e metri.
:::

::: proof (Perché funziona)
Per la @prop:arect-area, area = lunghezza $\times$ larghezza. La divisione annulla la moltiplicazione: se moltiplichi la larghezza per la lunghezza e poi dividi per la lunghezza, ritrovi la larghezza. Quindi l'area divisa per la lunghezza dà la larghezza.
:::

::: example ex:arect-decimal-side (Un lato decimale)
Un tappeto ha un'area di $7.5\ \text{m}^2$ ed è lungo 3 m. La sua larghezza è $7.5 \div 3 = 2.5$ m. Verifica: $3 \times 2.5 = 7.5$.
:::

::: example ex:arect-units-side (Cambia prima le unità)
Un rettangolo di carta ha un'area di $600\ \text{cm}^2$ ed è lungo 0.3 m. L'area è in centimetri quadrati, quindi converti la lunghezza in centimetri: 0.3 m = 30 cm. La larghezza è $600 \div 30 = 20$ cm.
:::

## Il lato di un quadrato

Ora guarda la @fig:arect-missing (b). Il quadrato ha un'area di $49\ \text{cm}^2$. I suoi due lati sono uguali, quindi serve un numero che moltiplicato per sé stesso dà 49. Prova con qualche numero: $6 \times 6 = 36$ è troppo piccolo e $8 \times 8 = 64$ è troppo grande. $7 \times 7 = 49$, quindi ogni lato è 7 cm.

Le aree 1, 4, 9, 16, 25, 36, 49, 64, 81 e 100 vengono da quadrati con lati interi. Imparale a memoria: ti aiutano a trovare subito il lato di un quadrato. Per un'area di $2.25\ \text{m}^2$, il lato è 1.5 m, perché $1.5 \times 1.5 = 2.25$.

## Molti rettangoli, la stessa area

L'orto potrebbe avere altre forme con la stessa area. La @fig:arect-area-24 mostra tutti i rettangoli con area $24\ \text{cm}^2$ e con i lati di un numero naturale di centimetri. Per trovarli, elenca le coppie di numeri il cui prodotto è 24: 24 e 1, 12 e 2, 8 e 3, 6 e 4. Poi l'elenco finisce, perché la larghezza successiva, 5, non divide 24, e poi le coppie si ripetono al contrario.

::: figure fig:arect-area-24 {fig=s7-arect-area-24 width=0.95}
I quattro rettangoli con i lati di un numero naturale di centimetri e area $24\ \text{cm}^2$.
:::

Questi quattro rettangoli hanno la stessa area, ma forme diverse. Una striscia di 24 per 1 è lunga e stretta. Un rettangolo di 6 per 4 è quasi un quadrato. Nella Sezione 5 confronti il perimetro di ciascuno.

::: check chk:arect-missing
1. Un rettangolo ha un'area di $56\ \text{cm}^2$ e una lunghezza di 8 cm. Trova la larghezza.
2. Un quadrato ha un'area di $81\ \text{m}^2$. Quanto misura ogni lato?
3. Un'aiuola ha un'area di $4.5\ \text{m}^2$ e una larghezza di 1.5 m. Quanto è lunga?
4. Elenca tutti i rettangoli con i lati di un numero naturale di centimetri e area $36\ \text{cm}^2$. Quale di loro è un quadrato?
:::
