---
title: Metri quadrati, ettari e chilometri quadrati
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/02-arect-square-metres.md
source_hash: "5f151cad"
translator: agent
reviewed_by: ""
---

Un centimetro quadrato è adatto per una cartolina, ma è troppo piccolo per un pavimento. In questa sezione incontri unità di area più grandi e impari a passare da un'unità all'altra.

## Il metro quadrato

Un **metro quadrato** è l'area di un quadrato con lati di 1 m. Lo scriviamo $1\ \text{m}^2$. L'hai incontrato in S3 per un pavimento. Segna con del nastro un quadrato di 1 m per 1 m sul pavimento. Ci stanno in piedi circa quattro bambini.

Quanti centimetri quadrati ci sono in un metro quadrato? Molti bambini dicono 100, perché 1 m è 100 cm. Guarda la @fig:arect-square-metre per capire perché è sbagliato.

::: figure fig:arect-square-metre {fig=s7-arect-square-metre width=0.6}
Un metro quadrato, con lati di 100 cm, diviso in 10 righe di 10 blocchi di 10 cm per 10 cm. Il blocco nell'angolo è diviso in 100 centimetri quadrati.
:::

::: proposition prop:arect-square-metre (Metri quadrati e centimetri quadrati)
$$1\ \text{m}^2 = 10\,000\ \text{cm}^2.$$
:::

::: proof (Perché funziona)
Un metro quadrato è un quadrato di lato 100 cm. Per la @prop:arect-area, la sua area in centimetri quadrati è $100 \times 100 = 10\,000$. La figura mostra lo stesso conteggio. Il metro quadrato ha 10 righe di 10 blocchi, quindi 100 blocchi. Ogni blocco è di 10 cm per 10 cm, quindi ha 100 centimetri quadrati. In tutto ci sono $100 \times 100 = 10\,000$ centimetri quadrati.
:::

 Allo stesso modo, 1 cm è 10 mm, quindi $1\ \text{cm}^2 = 10 \times 10 = 100\ \text{mm}^2$, come nella @fig:arect-decimal (c). La regola è: quando un'unità di lunghezza è $k$ volte un'altra, un'unità quadrata è $k \times k$ volte l'altra unità quadrata.

::: example ex:arect-cloth (Di nuovo la stoffa)
La striscia di stoffa nel @pit:arect-units ha un'area di $1\ \text{m}^2$, cioè $10\,000\ \text{cm}^2$. Sono la stessa area: $1\ \text{m}^2 = 10\,000\ \text{cm}^2$.
:::

::: example ex:arect-change-units (Cambiare l'unità)
Il piano di un tavolo è di $1.5\ \text{m}^2$. In centimetri quadrati è $1.5 \times 10\,000 = 15\,000\ \text{cm}^2$. Un manifesto è di $2500\ \text{cm}^2$. In metri quadrati è $2500 \div 10\,000 = 0.25\ \text{m}^2$, un quarto di metro quadrato.
:::

## L'ettaro e il chilometro quadrato

Campi, fattorie e parchi sono molto più grandi delle stanze. Per loro usiamo l'ettaro. Un **ettaro** è l'area di un quadrato di lato 100 m. Si scrive 1 ha. Con lunghezza per larghezza, $1\ \text{ha} = 100 \times 100 = 10\,000\ \text{m}^2$. Un grande campo da calcio è poco meno di un ettaro. Guarda la @fig:arect-hectare (a).

::: figure fig:arect-hectare {fig=s7-arect-hectare width=0.85}
(a) Un ettaro: un quadrato di 100 m per 100 m, formato da 100 quadrati di 10 m per 10 m. (b) Un chilometro quadrato: un quadrato di 1 km per 1 km, formato da 100 ettari.
:::

Per città, laghi e Paesi usiamo il chilometro quadrato. Un **chilometro quadrato** è l'area di un quadrato di lato 1 km. Si scrive $1\ \text{km}^2$. I suoi lati misurano 1000 m, quindi è $1000 \times 1000 = 1\,000\,000\ \text{m}^2$. La @fig:arect-hectare (b) mostra che è anche 10 righe di 10 ettari: $1\ \text{km}^2 = 100\ \text{ha}$.

::: example ex:arect-field (Un campo in ettari)
Una risaia è lunga 250 m e larga 120 m. La sua area è $250 \times 120 = 30\,000\ \text{m}^2$. Un ettaro è $10\,000\ \text{m}^2$, quindi la risaia è $30\,000 \div 10\,000 = 3$ ha.
:::

## La scala delle unità

La @fig:arect-ladder mette tutte le unità di area in fila, dalla più grande alla più piccola. Per passare all'unità più piccola successiva, moltiplica. Per passare all'unità più grande successiva, dividi.

::: figure fig:arect-ladder {fig=s7-arect-ladder width=0.95}
Le unità di area, con il numero per cui moltiplicare o dividere a ogni passaggio.
:::

Prima di cambiare unità, chiediti: il numero deve diventare più grande o più piccolo? Un'unità più piccola ci sta più volte, quindi il numero diventa più grande. Un'area di $3\ \text{m}^2$ è $30\,000\ \text{cm}^2$, non $0.0003\ \text{cm}^2$.

::: pitfall pit:arect-100 (Le unità quadrate hanno passaggi più grandi)
Kim scrive $4\ \text{m}^2 = 400\ \text{cm}^2$. Ha usato il passaggio per le lunghezze, 1 m = 100 cm. Per le aree il passaggio è $100 \times 100$, quindi $4\ \text{m}^2 = 40\,000\ \text{cm}^2$. Un disegno di un metro quadrato diviso in quadratini piccoli mostra subito l'errore.
:::

## Scegli un'unità adatta

Scegli un'unità in modo che il numero non sia né troppo grande né troppo piccolo:

- un francobollo, una moneta o una pagina: millimetri quadrati o centimetri quadrati;
- una scrivania, una stanza o una casa: metri quadrati;
- un giardino, un parco o una fattoria: metri quadrati o ettari;
- una città, un lago o un Paese: chilometri quadrati.

::: check chk:arect-units
1. Converti $2\ \text{m}^2$ in centimetri quadrati e $35\,000\ \text{cm}^2$ in metri quadrati.
2. Un parco è lungo 400 m e largo 300 m. Calcola la sua area in metri quadrati e in ettari.
3. Un lago è di $12\ \text{km}^2$. Quanti ettari sono?
4. Quale unità useresti per l'area di un campo da calcio, di uno schermo di telefono e di un'isola?
:::
