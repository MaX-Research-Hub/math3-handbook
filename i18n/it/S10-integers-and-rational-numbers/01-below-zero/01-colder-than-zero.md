---
title: Più freddo di zero
source: content/S10-integers-and-rational-numbers/01-below-zero/01-colder-than-zero.md
source_hash: "6bd1732d"
translator: agent
reviewed_by: ""
---

L'acqua congela a 0 gradi sulla scala Celsius. In un inverno freddo l'aria può essere molto più fredda di così. Allora un bollettino meteo dice «4 gradi sotto zero» e un termometro mostra la colonna che si ferma sotto la tacca 0. Come possiamo scrivere una temperatura così con un numero breve, così da poterla confrontare e usare nei calcoli?

## Scale con uno zero in mezzo

Un righello comincia da 0 e va in una sola direzione. La scala di un termometro è diversa. Il suo 0 sta in mezzo, e la scala prosegue in due direzioni: verso l'alto fa più caldo, verso il basso fa più freddo. Una tacca 4 gradi sopra 0 e una tacca 4 gradi sotto 0 sono entrambe «4 gradi da 0», ma non sono la stessa temperatura. Quindi un numero su questa scala ha bisogno di due informazioni: quanto dista da 0 e da quale parte di 0 si trova.

Scriviamo una temperatura sopra zero come sempre: 4 gradi sopra zero è $4$ °C. Scriviamo una temperatura sotto zero con un trattino orizzontale davanti: 4 gradi sotto zero è $-4$ °C. Leggiamo $-4$ come «meno quattro». Il trattino è il segno meno. Guarda di nuovo la @fig:bz-opening. Al mattino il termometro segna $-4$ °C, e a mezzogiorno segna $2$ °C.

Molte altre scale hanno uno zero in mezzo. La @fig:bz-scales ne mostra due. In un edificio, il piano al livello della strada è spesso il piano 0, e i piani sotto terra sono i piani $-1$ e $-2$. Le quote sulle mappe si misurano dal livello del mare. Un uccello 12 m sopra il mare è a $12$ m, e un sub 12 m sotto la superficie è a $-12$ m.

::: figure fig:bz-scales {fig=s10-bz-scales width=0.95}
Due scale con uno zero in mezzo. (a) I piani di un edificio: il piano 0 è al livello della strada, e i piani $-1$ e $-2$ sono sotto terra. (b) Quote sopra e sotto il mare, in metri. La barca è a $0$ m, l'uccello a $12$ m, il sub a $-12$ m e il pesce a $-33$ m.
:::

::: definition def:bz-negative-positive (Numeri positivi e negativi) {lean="none: school language for the numbers on the two sides of 0; Lean has the integers and the rational numbers with their order"}
Un **numero positivo** è un numero che sta dalla stessa parte di 0 in cui sta 1, come $4$, $2.5$ o $\tfrac{3}{4}$. Un **numero negativo** è un numero che sta dall'altra parte di 0, come $-4$, $-2.5$ o $-\tfrac{3}{4}$. Scriviamo un numero negativo con il segno meno davanti. Il numero 0 non è né positivo né negativo.
:::

I numeri che hai usato nei libri precedenti sono i numeri positivi e 0. A volte scriviamo un segno più davanti a un numero positivo per sottolineare da che parte sta, come $+4$. I numeri $+4$ e $4$ sono lo stesso numero.

::: example ex:bz-readings (Letture scritte come numeri)
1. Un congelatore mantiene gli alimenti a 18 gradi sotto zero. La sua temperatura è $-18$ °C.
2. Il Mar Morto si trova circa 430 m sotto il livello del mare. La sua quota è circa $-430$ m.
3. Un parcheggio ha tre piani sotto terra. Il piano più basso è il piano $-3$.
4. In una giornata d'estate l'aria è a $31$ °C, che possiamo scrivere anche $+31$ °C.
:::

Ogni lettura su una scala con uno zero in mezzo è di uno di tre tipi. Sta sopra il livello zero, sotto il livello zero, o proprio a quel livello. Quindi ogni numero è positivo, negativo oppure 0, e soltanto una di queste tre cose.

::: example ex:bz-not-negative (Un controesempio)
0 è un numero negativo? No. Una temperatura di $0$ °C non è sotto zero e non è sopra zero. Si trova al livello zero. Quindi 0 non è negativo e non è positivo. Scrivere $-0$ non dà un numero nuovo: 0 gradi sotto zero è la stessa temperatura di 0 gradi sopra zero.
:::

## Scegliere lo zero e il lato positivo

Una scala con due versi richiede due scelte. Prima scegliamo il livello zero. Poi scegliamo quale lato è positivo. Per le temperature e le quote, di solito si sceglie come positivo il verso l'alto. Per un conto in banca, il denaro che hai è positivo e quello che devi è negativo. Un debito di 30 è $-30$.

::: example ex:bz-write-signed (Scrivere una lettura come numero con segno)
Un sottomarino si trova 75 m sotto la superficie del mare. Scrivi la sua quota come numero.

Passo 1. Trova il livello zero. Le quote in mare si misurano dalla superficie del mare, quindi la superficie è $0$ m.

Passo 2. Trova il lato positivo. Verso l'alto è positivo, quindi le quote sopra la superficie sono positive.

Passo 3. Scrivi il numero. Il sottomarino dista 75 m dal livello zero, dal lato negativo, quindi la sua quota è $-75$ m.
:::

Gli stessi tre passi funzionano per qualsiasi scala. Con una scelta diversa dello zero, lo stesso luogo prende un numero diverso. La @sec:signed-changes tornerà su questo argomento.

::: pitfall pit:bz-drop-sign (Non eliminare il segno)
Una temperatura di $-4$ °C e una temperatura di $4$ °C hanno la stessa cifra, ma tra loro ci sono 8 gradi. In una giornata fredda la differenza tra loro è la differenza tra ghiaccio sulla strada e nessun ghiaccio. Il segno fa parte del numero. Scrivilo ogni volta e leggilo ogni volta.
:::

::: check chk:bz-colder-than-zero
1. Scrivi ogni lettura come numero: 9 gradi sotto zero; 250 m sopra il mare; il secondo piano sotto terra; un debito di 45.
2. Quali di questi numeri sono positivi, quali negativi e quale non è né positivo né negativo: $7$, $-0.5$, $0$, $-12$, $+3$, $\tfrac{2}{5}$?
3. Un pesce nuota 40 m sotto la superficie di un lago. Misura le quote dalla superficie del lago. Qual è la quota del pesce?
4. Leo dice: «$-3$ °C è più caldo di $3$ °C, perché il 3 è in entrambi i numeri». Ha ragione? Spiega.
:::
