---
title: Una cifra per ogni posizione
source: content/S4-big-numbers/06-long-division/03-ldiv-zeros.md
source_hash: "8be3c564"
translator: agent
reviewed_by: ""
---

A volte in una posizione non c'è abbastanza da distribuire. Allora i vassoi non ricevono nulla di quella posizione, e nel quoziente serve uno 0 per dirlo. Questo 0 è facile da dimenticare.

## Uno 0 nel quoziente

Calcola $816 \div 8$. Guarda la @fig:s4-ldiv-zeros (a).

1. 8 centinaia divise tra 8 danno 1 centinaio ciascuno. Scrivi 1 sopra l'8. Moltiplica: 8. Sottrai: 0.
2. Abbassa l'1: abbiamo 1 decina. Una decina non basta per 8 vassoi, quindi ogni vassoio riceve 0 decine. Scrivi 0 sopra l'1.
3. Abbassa il 6: abbiamo 16 unità. $16 \div 8 = 2$. Scrivi 2 sopra il 6. Moltiplica: 16. Sottrai: 0.

Il quoziente è 102. Ogni vassoio riceve 1 centinaio, nessuna decina e 2 unità.

::: figure fig:s4-ldiv-zeros {fig=s4-ldiv-zeros width=0.85}
Due divisioni in colonna con uno 0 nel quoziente. (a) $816 \div 8 = 102$. (b) $1236 \div 4 = 309$. Lo 0 sta nella posizione in cui non c'era abbastanza da distribuire.
:::

Nella @fig:s4-ldiv-zeros il passaggio con lo 0 è breve: 1 decina non basta per tutti, quindi scriviamo 0 sopra e abbassiamo subito la cifra successiva. Nella figura, 16 sta sotto 816, su una riga sola.

::: example ex:ldiv-1236 (Uno 0 in mezzo a quattro cifre)
Calcola $1236 \div 4$, come nella @fig:s4-ldiv-zeros (b). 1 migliaio non basta per 4, quindi comincia con 12 centinaia. $12 \div 4 = 3$: scrivi 3 sopra il 2, e non avanza nulla. Abbassa il 3: 3 decine sono troppo poche per 4, quindi scrivi 0 sopra il 3. Abbassa il 6: 36 unità, e $36 \div 4 = 9$. Quindi $1236 \div 4 = 309$.
:::

::: proposition prop:ldiv-zero (Una cifra per ogni posizione)
Dopo la prima cifra del quoziente, scrivi una cifra sopra ogni cifra del dividendo. Quando il numero che hai è più piccolo del divisore, quella cifra è 0.
:::

::: proof (Perché funziona)
Ogni cifra del quoziente dice quanti blocchi di quella posizione riceve ogni vassoio. Quando i blocchi non bastano per tutti, i vassoi non ne ricevono nessuno, quindi la cifra è 0. Lo 0 tiene al loro posto le altre cifre, come nella @fig:s4-ldiv-ben-zero (b): l'1 deve valere 1 centinaio, non 1 decina.
:::

## Ben dimentica lo 0

::: pitfall pit:ldiv-lost-zero (Non saltare una posizione)
Ben trova $816 \div 8 = 12$. Guarda la @fig:s4-ldiv-ben-zero (a). Ha scritto 1 sopra l'8. Poi 1 decina non bastava, quindi l'ha saltata e ha scritto 2 accanto all'1. Ma ogni vassoio riceve 1 centinaio, 0 decine e 2 unità, che fa 102. Una verifica veloce mostra l'errore: $12 \times 8 = 96$, e 96 è lontano da 816.
:::

::: figure fig:s4-ldiv-ben-zero {fig=s4-ldiv-ben-zero width=1}
(a) I calcoli di Ben per $816 \div 8$: il suo quoziente 12 non ha cifra delle decine. (b) I blocchi: ognuno degli 8 vassoi contiene 1 centinaio, nessuna decina e 2 unità, cioè 102.
:::

Una buona abitudine evita questo errore. Prima di cominciare, trova la posizione della prima cifra del quoziente. In $816 \div 8$, la prima cifra sta sopra le centinaia, quindi il quoziente ha tre cifre: centinaia, decine e unità. In $1236 \div 4$, anche qui la prima cifra sta sopra le centinaia, quindi 309 ha tre cifre.

::: example ex:ldiv-920 (Uno 0 alla fine)
Calcola $920 \div 4$. $9 \div 4 = 2$, e avanza 1. Abbassa il 2: $12 \div 4 = 3$, e non avanza nulla. Abbassa lo 0: abbiamo 0 unità, e $0 \div 4 = 0$. Scrivi 0 sopra lo 0. Quindi $920 \div 4 = 230$, non 23. Anche l'ultimo 0 occupa un posto.
:::

::: check chk:ldiv-zeros
1. Calcola $618 \div 6$.
2. Calcola $2436 \div 4$. Quante cifre ha il quoziente?
3. Ben trova $840 \div 7 = 12$. Trova il suo errore e il quoziente giusto.
:::
