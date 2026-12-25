---
title: La risposta ha senso?
source: content/S2-adding-and-subtracting/07-check-and-estimate/05-sensible-answers.md
source_hash: "aff74462"
translator: agent
reviewed_by: ""
---

Alcuni controlli sono così veloci che puoi farli ogni volta. Guardi la risposta e ti chiedi: ha senso? Ecco tre controlli rapidi.

## Controlla l'ultima cifra

Kim trova $47 + 26$ e ottiene 63. Guarda le unità: $7 + 6 = 13$. Quindi la somma deve finire per 3. La sua risposta finisce per 3, quindi supera questo controllo. Ma l'ultima cifra non è tutto, quindi proviamo un secondo controllo qui sotto.

::: proposition prop:est-last-digit (L'ultima cifra)
La cifra delle unità di una somma dipende solo dalle cifre delle unità dei numeri. Somma le due cifre delle unità. La cifra delle unità di quella piccola somma è anche la cifra delle unità della somma grande.
:::

::: proof (Perché funziona)
Quando sommi in colonna, prima sommi le unità e scrivi la cifra delle unità di quella somma. Un riporto va alle decine, mai alle unità. Le decine e le centinaia dei numeri non cambiano la colonna delle unità.
:::

Lo stesso controllo funziona per una differenza. In $52 - 17$, la cifra delle unità della risposta deve essere la cifra delle unità di $12 - 7 = 5$. Quindi $52 - 17$ finisce per 5. La risposta di Ben, 45, finisce per 5 e supera il controllo. Ma 45 era sbagliata (@ex:est-find-mistake). Il controllo dell'ultima cifra scopre alcuni errori, non tutti.

## Controlla la grandezza

Ora stima $47 + 26$: $50 + 30 = 80$. La risposta di Kim, 63, è lontana da 80. C'è qualcosa che non va. Kim ricontrolla: ha dimenticato il riporto. Unità: $7 + 6 = 13$, scrivi 3 e riporta 1. Decine: $1 + 4 + 2 = 7$. La somma è 73. Finisce per 3 ed è vicina a 80. Ora entrambi i controlli sono superati.

Puoi anche controllare la grandezza senza fare una stima. Quando sommi due numeri, la somma è più grande di ognuno dei due. Quando sottrai un numero, la risposta è più piccola del numero di cui parti. La risposta di Ben, 5911 per $286 + 315$ (nella storia all'inizio di questo capitolo), è più grande di 1000. Ma entrambi i numeri sono minori di 400, quindi la somma è minore di 800. La sua risposta non può essere giusta.

::: example ex:est-catch (Quali risposte hanno senso?)
Tre bambini trovano delle somme. Ann scrive $58 + 34 = 72$. Il controllo dell'ultima cifra: $8 + 4 = 12$, quindi la somma finisce per 2. Superato. La stima: $60 + 30 = 90$. 72 è lontano 18 da 90. Ma una stima con le decine più vicine è lontana dalla somma al massimo 10 (@prop:est-near). Quindi 72 non può essere giusto. La somma è 92. Tom scrive $305 + 190 = 495$. Finisce per 5, e $300 + 200 = 500$ è vicino. Entrambi i controlli sono superati, e 495 è giusto. Mai scrive $640 - 270 = 470$. Quando sottrai ottieni un numero più piccolo, e 470 è minore di 640. Ma $640 - 270$ è circa $600 - 300 = 300$, e 470 è lontano da 300. La risposta è 370.
:::

::: pitfall pit:est-checks-pass (Un controllo superato non dimostra che la risposta è giusta)
Se una risposta non supera un controllo rapido, c'è un errore. Se lo supera, può essere sbagliata lo stesso, come il 45 di Ben. Per esserne sicuro, torna indietro con l'operazione inversa (@sec:undo-to-check). I controlli rapidi ti aiutano a trovare gli errori più facili da vedere.
:::

## Gioco: Stima veloce

Un gioco per due o più giocatori. Usate le carte con le cifre da 1 a 9. Girate quattro carte e formate due numeri di due cifre. Ogni giocatore dice una stima della somma, in poco tempo: contate fino a cinque. Poi calcolate insieme la somma. Chi ha la stima più vicina guadagna un punto.

Nella @fig:est-game le carte formano $46 + 38$. Lan dice 80 e Ben dice 90. La somma è 84. Lan è lontana 4 e Ben 6, quindi Lan guadagna il punto. Giocate ancora, e la prossima volta sottraete i numeri.

::: figure fig:est-game {fig=s2-est-game width=0.9}
Il gioco Stima veloce. (a) Le carte formano $46 + 38$. (b) Lan dice 80 e Ben dice 90. La somma è 84, quindi Lan è più vicina.
:::

::: check chk:est-sense
1. Qual è l'ultima cifra di $268 + 357$? Non calcolare la somma intera.
2. Ben dice che $72 + 19 = 101$. Il controllo dell'ultima cifra è superato. Usa una stima con le decine più vicine per dire se 101 ha senso.
3. Kim dice che $500 - 123 = 623$. Senza fare nessun calcolo, come fai a capire che è sbagliato?
:::
