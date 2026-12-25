---
title: "L'effetto di regressione"
source: content/S22-statistics/07-least-squares-line/03-lsl-regression.md
source_hash: "7633d4e0"
translator: agent
reviewed_by: ""
---

La forma in punteggio z della retta dei minimi quadrati nasconde una sorpresa. Poiché $-1 \le r \le 1$, il punteggio z previsto $r z_x$ non è mai più lontano da 0 di $z_x$. La previsione è più vicina alla media, in deviazioni standard, del valore da cui deriva.

## Più vicino alla media

::: proposition prop:lsl-regression (Le previsioni tornano verso la media)
Consideriamo coppie con $\sigma_x > 0$, $\sigma_y > 0$ e $-1 < r < 1$. Se $x$ ha punteggio z $z_x \ne 0$, la retta dei minimi quadrati prevede per $y$ il punteggio z $r z_x$, e $|r z_x| < |z_x|$.
:::

::: proof
La prima parte è la forma in punteggio z della @sec:lsl-line. Per la seconda parte, $|r z_x| = |r| \cdot |z_x|$, e $|r| < 1$ insieme a $|z_x| > 0$ dà $|r| \cdot |z_x| < |z_x|$.
:::

::: definition def:lsl-regression-effect (Effetto di regressione)
L'**effetto di regressione** è il fatto espresso dalla @prop:lsl-regression: le coppie con $x$ lontano dalla sua media hanno, in media, $y$ più vicino alla sua media, misurato in deviazioni standard.
:::

L'effetto di regressione è chiamato anche regressione verso la media. Non è una legge di natura. È una proprietà di ogni nuvola con $|r| < 1$: i punti sono dispersi attorno alla retta, quindi a un $x$ estremo corrisponde solo in parte un $y$ estremo.

::: example ex:lsl-tests (Due test)
In una classe inventata di 40 alunni, i punteggi di due test hanno medie 59.7 e 60.0, deviazioni standard 9.8 e 9.9, e $r = 0.60$. La @fig:lsl-regression mostra la nuvola.

Gli 8 alunni con 70 punti o più nel primo test avevano media 73.75 in quel test. Nel secondo test, la loro media era 70.25: ancora sopra la media, ma meno. I 6 alunni con 50 punti o meno nel primo test avevano media 45.5 in quel test e 50.2 nel secondo. In media gli alunni migliori sono peggiorati e i peggiori sono migliorati.
:::

::: figure fig:lsl-regression {fig=s22-lsl-regression width=0.6}
Punteggi inventati di 40 alunni in due test, con $r = 0.60$. La retta tratteggiata sale di una deviazione standard del secondo test per ogni deviazione standard della prima. La retta piena è la retta dei minimi quadrati, che sale solo di $r = 0.60$ di quella quantità. I punti vuoti sono le medie degli alunni più forti e più deboli del primo test.
:::

Perché succede? Il punteggio di un test dipende in parte dalla preparazione e in parte dalla fortuna del giorno. Gli alunni con i punteggi più alti nel primo test sono per lo più bravi alunni, ma molti di loro hanno avuto anche una giornata fortunata. Nel secondo test la loro fortuna è nuova e, in media, è quella normale. All'altro estremo succede lo stesso, con gli alunni sfortunati.

La retta tratteggiata nella @fig:lsl-regression passa per il punto delle medie con pendenza $\frac{\sigma_y}{\sigma_x}$. Sembra la tendenza naturale della nuvola. Ma in ogni strato verticale del grafico la media dei punti si trova sulla retta piena, che è meno ripida.

## Galton e le altezze delle famiglie

Francis Galton scoprì l'effetto di regressione nel 1886 nelle altezze dei genitori e dei loro figli adulti [@galton1886]. Genitori alti avevano in media figli alti, ma i figli erano meno lontani dalla media di quanto lo fossero i genitori. Genitori bassi avevano figli bassi, ma non altrettanto. Galton misurò che lo scarto di un figlio dalla media era in media circa due terzi dello scarto della media dei genitori [@galton1886; @stigler1986]. Chiamò l'effetto «regressione verso la mediocrità», e il nome regressione è rimasto associato alla retta.

::: remark rem:lsl-no-shrink
L'effetto di regressione non rende le altezze di un popolo sempre più simili da una generazione all'altra. Nelle due test, la dispersione del secondo, 9.9, è circa uguale a quella del primo, 9.8. L'effetto funziona in entrambe le direzioni: i 6 alunni con 70 punti o più nel secondo test avevano media 75.8 in quel test, ma solo 69.2 nel primo. Gli alunni estremi in un test sono per lo più diversi da quelli estremi nell'altro.
:::

## La fallacia della regressione

::: pitfall pit:lsl-fallacy (La fallacia della regressione)
Dopo un risultato estremo, il risultato successivo è di solito meno estremo, qualunque cosa si faccia. È un errore attribuire questo cambiamento a ciò che si è fatto nel frattempo. Questo errore è la fallacia della regressione.
:::

::: example ex:lsl-coach (Lodi e rimproveri)
Un allenatore inventato loda i giocatori dopo le loro migliori partite e li rimprovera dopo le peggiori. Nota che dopo le lodi i giocatori spesso peggiorano, e dopo i rimproveri spesso migliorano, e conclude che i rimproveri funzionano. Ma le migliori partite dipendevano in parte dalla fortuna, e così le peggiori. Per l'effetto di regressione, la partita successiva è più vicina alla media in entrambi i casi, con le lodi, con i rimproveri o senza niente.
:::

Lo stesso errore appare con i pazienti che iniziano una cura quando si sentono peggio, e con le scuole che ricevono aiuto dopo il loro anno peggiore. Appare anche con le strade dove si mette un autovelox dopo un anno con molti incidenti. Per trovare il vero effetto di un'azione, si confronta con un gruppo di controllo che ha lo stesso punto di partenza estremo ma non riceve l'azione, come nel Capitolo 1.

::: check chk:lsl-regression
Per gli alunni di una scuola grande, i punteggi di due test hanno media 60, deviazione standard 10 e correlazione $r = 0.5$ (numeri inventati). (a) Prevedi il punteggio del secondo test di un alunno che ha preso 80 nel primo. (b) Prevedi il punteggio del secondo test di un alunno che ha preso 45 nel primo. (c) Un alunno ha preso 80 nel secondo test. Prevedi il punteggio del primo.
:::
