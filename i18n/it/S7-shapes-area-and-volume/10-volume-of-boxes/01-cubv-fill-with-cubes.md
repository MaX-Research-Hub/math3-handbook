---
title: Riempire con cubi
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/01-cubv-fill-with-cubes.md
source_hash: "1d165f27"
translator: agent
reviewed_by: ""
---

Ogni solido occupa spazio. Un mattone occupa più spazio di un dado, e in una stanza c'è più spazio che in una scatola. In questa sezione misuri questo spazio con dei cubi.

## Volume e cubo unità

La quantità di spazio che un solido occupa è il suo **volume**. Per misurare un'area, conti i quadratini. Per misurare un volume, conti i cubi. Guarda la @fig:cubv-unit-cube. Un quadrato con i lati di 1 cm è un'unità di area. Un cubo con spigoli di 1 cm è un'unità di volume. Le sue sei facce sono tutte quadrati di 1 cm per 1 cm.

::: figure fig:cubv-unit-cube {fig=s7-cubv-unit-cube width=0.55}
(a) Un quadrato con lati di 1 cm: la sua area è 1 centimetro quadrato. (b) Un cubo con spigoli di 1 cm: il suo volume è 1 centimetro cubo.
:::

Un **cubo unità** è un cubo con gli spigoli lunghi 1 unità. L'unità può essere 1 cm, 1 m o qualsiasi lunghezza che scegli. I cubi unità di uno stesso tipo sono tutti uguali, quindi stanno uno accanto all'altro senza buchi. Una fila di cubi è diritta, e uno strato di cubi è piatto. Il volume di un solido è il numero di cubi unità che lo riempiono.

::: example ex:cubv-opening (La scatola di Ben e la scatola di Lan)
Conta i cubi nella @fig:cubv-opening. Nella scatola di Ben, uno strato ha 4 file di 3, cioè 12 cubi. Ci sono 2 strati, quindi la scatola contiene $12 + 12 = 24$ cubi. Nella scatola di Lan, uno strato ha $3 \times 3 = 9$ cubi, e ci sono 3 strati: $9 + 9 + 9 = 27$ cubi. La scatola di Lan contiene 3 cubi in più. Il volume della scatola di Lan è più grande, anche se la scatola di Ben è più lunga.
:::

## I cubi che non vedi

Il disegno di un solido mostra solo il davanti, la parte in alto e un lato. Alcuni cubi possono stare dietro o sotto altri cubi. Guarda i solidi nella @fig:cubv-stacks.

::: figure fig:cubv-stacks {fig=s7-cubv-stacks width=0.95}
Quattro solidi fatti di cubi unità. A è lungo 2 cubi, largo 2 e alto 2. B è una scala. C è uno strato di 3 per 2 cubi con una fila di 2 sopra a sinistra. D è lungo 3 cubi, largo 2 e alto 2.
:::

In A, puoi vedere 7 cubi. Ma lo strato in basso ha 4 cubi e lo strato in alto ne ha 4, quindi A ha 8 cubi. Un cubo è dietro, in basso a sinistra. Ha un cubo davanti, un cubo sopra e un cubo a destra, quindi nessuna delle sue facce si vede. In B si vedono tutti i cubi, e ci sono $1 + 2 + 3 = 6$ cubi.

::: example ex:cubv-count-layers (Conta per strati)
Conta il solido C nella @fig:cubv-stacks strato per strato. Lo strato in basso è lungo 3 cubi e largo 2: $3 \times 2 = 6$ cubi. Lo strato in alto è la fila di 2 a sinistra, un cubo davanti e uno dietro. Quindi C ha $6 + 2 = 8$ cubi. Un cubo dello strato in basso sta dietro, sotto la fila in alto, quindi non lo vedi. Contando per strati lo trovi.
:::

Il solido D ha 2 strati, e ogni strato ha $3 \times 2 = 6$ cubi. Quindi D ha 12 cubi, e 2 di questi non si vedono.

::: pitfall pit:cubv-only-in-view (Contare solo i cubi che si vedono)
Ben conta i cubi che vede nel solido D e ottiene 10. È sbagliato: due cubi dello strato in basso, quelli dietro, sono nascosti. Un solido fatto di cubi non ha buchi dentro, a meno che il testo non lo dica. Conta strato per strato, o fila per fila, e non solo le facce che vedi.
:::

## Gli stessi cubi in una nuova forma

Smonta i cubi di un solido e costruisci un nuovo solido con tutti. Guarda la @fig:cubv-same-cubes. Lan costruisce una fila, un muro e una scala, sempre con gli stessi 6 cubi.

::: figure fig:cubv-same-cubes {fig=s7-cubv-same-cubes width=0.8}
Gli stessi 6 cubi formano (a) una fila, (b) un muro lungo 3 e alto 2 e (c) una scala.
:::

::: proposition prop:cubv-same (Una nuova forma, lo stesso volume)
Quando sposti i cubi unità di un solido per fare un nuovo solido, e li usi tutti, il nuovo solido ha lo stesso volume.
:::

::: proof (Perché funziona)
Il volume è il numero di cubi unità. Spostare i cubi non ne crea di nuovi e non ne toglie nessuno, quindi il numero resta lo stesso.
:::

Quindi la fila, il muro e la scala hanno tutti un volume di 6 cubi. Sembrano diversi. La fila è la più lunga, e la scala è la più alta. Il volume non ti dice la forma. Ti dice solo quanto spazio occupa.

Lo stesso vale per l'acqua. Versa 1 litro d'acqua da una bottiglia alta in una ciotola larga. L'acqua cambia forma, ma è sempre 1 litro.

::: check chk:cubv-fill
1. Quanti cubi unità ci sono in un solido fatto di 3 strati, con 5 cubi in ogni strato?
2. Un solido è un cubo fatto di cubi unità, lungo 3 cubi, largo 3 e alto 3. Quanti cubi unità ci sono? Quanti non si vedono in un disegno come la @fig:cubv-stacks?
3. Kim costruisce un muro con 8 cubi. Poi costruisce una torre lunga 1 cubo, larga 1 cubo e alta 8 cubi. Quale solido ha il volume più grande?
:::
