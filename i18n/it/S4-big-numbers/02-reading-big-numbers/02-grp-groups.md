---
title: Gruppi di tre cifre
source: content/S4-big-numbers/02-reading-big-numbers/02-grp-groups.md
source_hash: "d3c6f0d2"
translator: agent
reviewed_by: ""
---

Una lunga riga di cifre come 245368107 è difficile da leggere. Ora guarda $245\,368\,107$. Gli spazi piccoli dividono la riga in gruppi di tre cifre.

## Unità, migliaia, milioni

Dividiamo le posizioni di un numero in gruppi di tre, da destra. Ogni gruppo di tre posizioni è una **classe**. Ogni classe ha una posizione delle centinaia, una delle decine e una delle unità, e ogni classe ha un nome.

- La classe delle unità ha le unità, le decine e le centinaia.
- La classe delle migliaia ha le migliaia, le decine di migliaia e le centinaia di migliaia.
- La classe dei milioni ha i milioni, le decine di milioni e le centinaia di milioni.

La @fig:s4-grp-periods mostra la tabella di $245\,368\,107$ con le sue tre classi. Dentro ogni classe le posizioni sono di nuovo C, D e U: centinaia, decine e unità. Il nome della classe ti dice che cosa contano.

::: figure fig:s4-grp-periods {fig=s4-grp-periods width=1}
La tabella del valore posizionale per $245\,368\,107$. Le nove posizioni formano tre classi: milioni, migliaia e unità. In ogni classe le posizioni sono centinaia (C), decine (D) e unità (U).
:::

Quindi l'8 in $245\,368\,107$ è al posto delle unità della classe delle migliaia. Conta 8 migliaia e vale 8000. Il 4 è al posto delle decine della classe dei milioni. Conta 4 decine di milioni e vale $40\,000\,000$.

## Perché gruppi di tre?

Guarda ancora la @fig:s4-grp-places. Tre salti verso sinistra moltiplicano per $10 \times 10 \times 10 = 1000$. Quindi ogni classe vale 1000 volte la classe alla sua destra.

::: proposition prop:grp-thousand (Ogni classe è mille volte quella alla sua destra)
Un'unità nella classe delle migliaia vale 1000 unità. Un'unità nella classe dei milioni vale 1000 migliaia. Allo stesso modo, ogni classe conta cose 1000 volte più grandi di quelle che conta la classe alla sua destra.
:::

::: proof (Perché funziona)
Ogni posizione vale 10 volte la posizione alla sua destra. Una classe ha tre posizioni, quindi per andare dal posto delle unità di una classe al posto delle unità della classe successivo, salti tre posizioni verso sinistra, come nella @fig:s4-grp-places. Ogni salto moltiplica per 10, quindi tre salti moltiplicano per $10 \times 10 \times 10 = 1000$.
:::

Quindi 1000 unità fanno un migliaio, e 1000 migliaia fanno un milione. E 1000 milioni fanno un miliardo, $1\,000\,000\,000$, un 1 con nove zeri. I miliardi sono la classe successivo a sinistra. In questo libro ci fermiamo ai milioni.

## Dividi da destra

Per mettere gli spazi in un numero lungo, parti da destra. Conta tre cifre e metti uno spazio. Conta altre tre e metti uno spazio. Continua finché non restano al massimo tre cifre. La @fig:s4-grp-split mostra come si fa con 3040500.

::: figure fig:s4-grp-split {fig=s4-grp-split width=1}
Divisione di 3040500 in classi da destra. (a) Conta tre cifre da destra: 500 è la classe delle unità. (b) Conta altre tre: 040 è la classe delle migliaia. (c) La cifra che resta, 3, è la classe dei milioni.
:::

La classe più a sinistra può avere una, due o tre cifre. Tutte le altre classi hanno tre cifre, anche quando alcune sono zero.

::: example ex:grp-cut (Metti gli spazi)
Scrivi 7500000, 64012 e 900800 con gli spazi tra le classi.

*Risposta.* Dividi da destra ogni volta. 7500000 ha sette cifre: $7\,500\,000$. 64012 ha cinque cifre: $64\,012$. 900800 ha sei cifre: $900\,800$. La classe più a sinistra ha rispettivamente una, due e tre cifre.
:::

::: pitfall pit:grp-from-left (Non dividere da sinistra)
Ben divide 3040500 da sinistra: 304 0500. Ora l'ultimo gruppo ha quattro cifre, e il 3 sembra 3 centinaia. Dividi sempre da destra, perché il posto delle unità è a destra. Così ogni classe, tranne quella più a sinistra, ha tre cifre.
:::

In molti libri una virgola segna le classi: 3 040 500. In questo libro usiamo uno spazio piccolo, come fanno molti libri di scienza.

::: check chk:grp-groups
1. Scrivi 1250000 e 80706 con gli spazi tra le classi.
2. In $9\,876\,543$, quale cifra è al posto delle centinaia della classe delle migliaia?
3. Quante migliaia fanno un milione?
:::
