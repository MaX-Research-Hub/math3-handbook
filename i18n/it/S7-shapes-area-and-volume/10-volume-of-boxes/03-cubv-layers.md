---
title: Scatole, strato per strato
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/03-cubv-layers.md
source_hash: "b251f75b"
translator: agent
reviewed_by: ""
---

Contare i cubi uno per uno è lento. Con una scatola puoi fare molto più in fretta. In questa sezione trovi la regola che dà il volume di una scatola a partire da tre lunghezze.

## Il parallelepipedo

Un mattone, una scatola da scarpe e una stanza hanno la stessa forma. Un **parallelepipedo** è un solido con sei facce, e ogni faccia è un [[rectangle|rettangolo]]. Negli angoli ci sono solo angoli retti. Un cubo è un parallelepipedo con tutte le facce quadrate. In questo libro chiamiamo il parallelepipedo anche scatola.

Un parallelepipedo ha tre misure: la lunghezza, la larghezza (da davanti a dietro) e l'altezza. La larghezza si chiama anche profondità.

## Contare per strati

Guarda la @fig:cubv-layers. Una scatola è lunga 4 cm, larga 3 cm e alta 2 cm. Riempila con cubi da 1 cm. Lo strato in fondo ha 3 righe di 4 cubi, quindi ha $4 \times 3 = 12$ cubi. Sono tanti quanti i quadratini di 1 cm sul fondo della scatola, cioè la sua area in centimetri quadrati. La scatola è alta 2 cm, quindi contiene 2 strati: $2 \times 12 = 24$ cubi.

::: figure fig:cubv-layers {fig=s7-cubv-layers width=0.95}
(a) Uno strato di una scatola lunga 4 cm e larga 3 cm: 12 cubi. (b) Un secondo strato sopra il primo, che è grigio: 24 cubi. (c) La scatola lunga 4 cm, larga 3 cm e alta 2 cm.
:::

Funziona per ogni scatola che misura un numero naturale di centimetri. La lunghezza dà i cubi in una riga, la larghezza dà le righe in uno strato e l'altezza dà gli strati.

::: proposition prop:cubv-box (Il volume di una scatola)
Una scatola con lunghezza $l$, larghezza $w$ e altezza $h$, tutte nella stessa unità, ha volume
$$V = l \times w \times h.$$
Il fondo della scatola ha area $l \times w$, quindi il volume è anche l'area del fondo per l'altezza.
:::

::: proof (Perché funziona)
Prendi misure che sono numeri naturali di centimetri. Una riga lungo la lunghezza contiene $l$ cubi da 1 cm. Uno strato contiene $w$ righe così, quindi contiene $l \times w$ cubi. La scatola contiene $h$ strati così, quindi contiene $l \times w \times h$ cubi, e ogni cubo è $1\ \text{cm}^3$. Per lunghezze decimali, taglia i cubi in cubi più piccoli, per esempio cubi da 1 mm, e conta nello stesso modo. La regola resta la stessa.
:::

L'unità del risultato è il cubo dell'unità delle lunghezze. Lunghezze in centimetri danno centimetri cubi, e lunghezze in metri danno metri cubi.

::: example ex:cubv-60 (Una scatola di 5 cm per 4 cm per 3 cm)
Guarda la @fig:cubv-base-height. Il fondo della scatola è di 5 cm per 4 cm, quindi ha area $5 \times 4 = 20\ \text{cm}^2$, e uno strato contiene 20 cubi. La scatola è alta 3 cm, quindi il suo volume è $20 \times 3 = 60\ \text{cm}^3$. Con la regola, in un colpo solo: $V = 5 \times 4 \times 3 = 60\ \text{cm}^3$.
:::

::: figure fig:cubv-base-height {fig=s7-cubv-base-height width=0.8}
(a) Il fondo di una scatola, di 5 cm per 4 cm: 20 quadratini, quindi uno strato è di 20 cubi. (b) La scatola è alta 3 cm, quindi contiene 3 strati.
:::

Un cubo ha tutte e tre le lunghezze uguali. Un cubo con spigoli di $s$ ha volume $V = s \times s \times s$. Un cubo con spigoli di 5 cm ha volume $5 \times 5 \times 5 = 125\ \text{cm}^3$.

Puoi moltiplicare le tre lunghezze in qualsiasi ordine, quindi scegli un ordine facile. Per una scatola di 25 cm per 7 cm per 4 cm, prima calcola $25 \times 4 = 100$, poi $100 \times 7 = 700\ \text{cm}^3$.

La stanza della @fig:cubv-room ha volume $4 \times 3 \times 2.5 = 30\ \text{m}^3$. È il risultato trovato nella @sec:cubv-cubic-units, con una sola moltiplicazione.

::: pitfall pit:cubv-mixed-units (Lunghezze in unità diverse)
Una scatola è lunga 2 m, larga 50 cm e alta 30 cm. Ben scrive $2 \times 50 \times 30 = 3000$. Così mescola metri e centimetri. Prima scrivi tutte le lunghezze in una sola unità. In centimetri: $200 \times 50 \times 30 = 300\,000\ \text{cm}^3$. In metri: $2 \times 0.5 \times 0.3 = 0.3\ \text{m}^3$. I due risultati sono lo stesso volume, perché $0.3 \times 1\,000\,000 = 300\,000$.
:::

::: pitfall pit:cubv-add (Sommare le lunghezze)
Kim somma le tre lunghezze della scatola nella @fig:cubv-base-height: $5 + 4 + 3 = 12$. Questo non è il volume. La somma delle lunghezze è una lunghezza, e un volume conta i cubi. La scatola contiene 3 strati di 20 cubi, che sono 60 cubi.
:::

## Una lunghezza mancante

Se conosci il volume di una scatola e due delle sue lunghezze, puoi trovare la terza lunghezza. Guarda la @fig:cubv-missing (a). Una scatola è lunga 6 cm e larga 5 cm, e il suo volume è $120\ \text{cm}^3$. Uno strato contiene $6 \times 5 = 30$ cubi. Quanti strati formano 120 cubi? $120 \div 30 = 4$. Quindi la scatola è alta 4 cm.

::: figure fig:cubv-missing {fig=s7-cubv-missing width=0.8}
(a) Una scatola lunga 6 cm e larga 5 cm, con volume di 120 cm³. Quanto è alta? (b) Un cubo con volume di 64 cm³. Quanto misura il suo spigolo?
:::

::: proposition prop:cubv-missing (Una lunghezza mancante)
Se una scatola ha volume $V$, lunghezza $l$ e larghezza $w$, allora la sua altezza è
$$h = V \div (l \times w).$$
A parole: l'altezza è il volume diviso per l'area del fondo.
:::

::: proof (Perché funziona)
Per la @prop:cubv-box, $V = (l \times w) \times h$. La divisione annulla la moltiplicazione, quindi $V \div (l \times w) = h$.
:::

Per un cubo, ti serve il numero che, preso tre volte come fattore, dà il volume. Nella @fig:cubv-missing (b), il cubo ha volume $64\ \text{cm}^3$. Prova gli spigoli uno alla volta: $3 \times 3 \times 3 = 27$ è troppo piccolo, e $4 \times 4 \times 4 = 64$. Quindi lo spigolo è 4 cm.

::: check chk:cubv-layers
1. Calcola il volume di una scatola lunga 8 cm, larga 6 cm e alta 5 cm.
2. Calcola il volume di un cubo con spigoli di 10 cm.
3. Una scatola è lunga 1.5 m, larga 1 m e alta 0.8 m. Calcola il suo volume in metri cubi.
4. Una scatola ha volume $96\ \text{cm}^3$. Il suo fondo è di 4 cm per 6 cm. Quanto è alta?
:::
