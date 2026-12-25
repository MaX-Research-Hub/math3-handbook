---
title: La risposta torna?
source: content/S3-multiplying-and-dividing/11-stories-in-two-steps/05-does-it-fit.md
source_hash: "533cb6f3"
translator: agent
reviewed_by: ""
---

Nella @sec:find-the-hidden-number, la mamma di Lan ha comprato 3 scatole da 6 uova e ne ha usate 7, e sono rimaste 11 uova. È giusto 11? Ragiona a ritroso dalla risposta. Annulla prima l'ultimo passaggio: ha usato 7 uova, quindi rimettile: $11 + 7 = 18$. Poi annulla il primo passaggio: 18 uova in 3 scatole fanno $18 \div 3 = 6$ uova in ogni scatola. Torni alle 6 uova della storia, come nella @fig:tws-check. La risposta torna.

::: figure fig:tws-check {fig=s3-tws-check width=1}
Ragiona a ritroso per controllare. La riga in alto va in avanti: 6 uova, per 3 fa 18, meno 7 fa 11. La riga in basso va a ritroso con le operazioni inverse: 11, più 7 fa 18, diviso 3 fa 6.
:::

::: proposition prop:tws-back (Ragionare a ritroso per controllare)
Per controllare la risposta a un problema, parti dalla tua risposta e annulla i passaggi, partendo dall'ultimo. Per ogni passaggio usa l'operazione inversa: se avevi sommato, sottrai; se avevi sottratto, somma; se avevi moltiplicato, dividi; se avevi diviso, moltiplica. Se torni ai numeri della storia, la risposta torna.
:::

::: proof (Perché funziona)
Ogni operazione ha la sua inversa, che la annulla. Togliere annulla l'aggiungere (@prop:bar-four-facts), e dividere annulla il moltiplicare (@prop:shr-tables). L'ultimo passaggio è il primo da annullare, come quando ti togli prima le scarpe e poi i calzini. Quindi i passaggi a ritroso ti riportano dalla risposta ai numeri di partenza.
:::

::: example ex:tws-estimate (Stimare per controllare)
Una scuola compra 4 scatole da 19 palloni. 15 palloni sono sgonfi. Quanti palloni buoni ha la scuola? Passaggio 1: $4 \times 19 = 76$ palloni. Passaggio 2: $76 - 15 = 61$ palloni buoni. Stima: 19 è vicino a 20, e $4 \times 20 = 80$, e $80 - 15 = 65$. La risposta 61 è vicina a 65, quindi può andare.
:::

::: pitfall pit:tws-cannot-be (Una risposta che non può essere vera)
In un sacchetto ci sono 24 caramelle. 4 bambini se le dividono in parti uguali. Ben moltiplica: $24 \times 4 = 96$, e dice che ogni bambino riceve 96 caramelle. Ma una parte di un sacchetto non può essere più grande del sacchetto intero. Rimetti la risposta nella storia. Ha senso? Qui no: ogni bambino riceve $24 \div 4 = 6$ caramelle.
:::

::: check chk:tws-check
1. Kim dice che 3 sacchetti da 8 arance, togliendo 5 arance guaste, fanno 19 arance buone. Ragiona a ritroso per controllare la sua risposta.
2. Stima prima, poi trova la risposta: un cinema ha 6 file di 21 posti, e 30 posti sono vuoti. Quante persone sono sedute al cinema?
3. Ben dice: «4 amici si dividono 36 adesivi, quindi ogni amico ne riceve 40». Senza fare conti, spiega perché la sua risposta non può essere vera.
:::
