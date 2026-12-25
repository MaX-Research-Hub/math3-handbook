---
title: "Percentuali che ingannano"
source: content/S22-statistics/11-mistakes/05-mis-percent.md
source_hash: "2021b5f7"
translator: agent
reviewed_by: ""
---

Le percentuali sono facili da calcolare e facili da leggere male. La maggior parte degli errori con le percentuali nasce perché cambia l'intero, cioè la base, senza che nessuno lo dica. Questa sezione usa la [[percent-change|variazione percentuale]] di S9.

## Punti e percentuali

::: definition def:mis-points (Punto percentuale)
Supponiamo che un tasso passi da $p_1\%$ a $p_2\%$. La differenza $p_2 - p_1$ è la variazione in [[percentage-point|punti percentuali]], come nella @sec:sty-bias. La variazione percentuale del tasso è $\frac{p_2 - p_1}{p_1} \cdot 100\%$.
:::

::: example ex:mis-points (Un tasso d'interesse)
Una banca alza il proprio tasso d'interesse dal 4% al 6%. L'aumento è di 2 punti percentuali. La variazione percentuale del tasso è $\frac{6 - 4}{4} = 50\%$. Un resoconto che dice «il tasso è aumentato del 2%» è poco chiaro: il 2% del 4% è appena 0.08 punti percentuali.
:::

I due numeri possono raccontare storie diverse. Un partito che passa dal 2% al 4% dei voti ha guadagnato soltanto 2 punti percentuali, ma ha raddoppiato la propria quota. Un resoconto accurato dà entrambi i valori, oppure dà i due tassi.

## Rischio relativo e rischio assoluto

::: example ex:mis-risk (Un rischio che raddoppia)
I numeri di questo esempio sono inventati. Uno studio rileva che un farmaco aumenta il rischio di un raro effetto collaterale da 1 su 10 000 a 2 su 10 000 persone. Un titolo di giornale dice: «Il farmaco raddoppia il rischio». È un aumento del 100%. L'aumento assoluto è di 1 persona su 10 000, cioè 0.01 punti percentuali. Se il farmaco previene una malattia grave in 1 persona su 100 tra quelle che lo assumono, il beneficio è 100 volte più grande del danno.
:::

Il rapporto tra i due rischi, qui 2, è il rischio relativo, che indica quanto è forte un legame. La differenza tra i rischi, qui 0.0001, è quella che conta per la decisione di assumere il farmaco. Un resoconto che dà solo il rischio relativo di un evento raro fa sembrare grande un cambiamento piccolo.

## Variazioni una dopo l'altra

Un prezzo aumenta del 50% e poi diminuisce del 50%. È tornato al punto di partenza? No. L'enunciato seguente mostra perché.

::: proposition prop:mis-successive (Le variazioni successive si moltiplicano)
Supponiamo che una quantità $x > 0$ vari prima di $a \cdot 100\%$ e poi di $b \cdot 100\%$, con $a > -1$ e $b > -1$. Il suo valore finale è $x(1 + a)(1 + b)$. La variazione totale è $\bigl((1 + a)(1 + b) - 1\bigr) \cdot 100\% = (a + b + ab) \cdot 100\%$, non $(a + b) \cdot 100\%$.
:::

::: proof
Una variazione di $a \cdot 100\%$ trasforma $x$ in $x + a x = x(1 + a)$. La seconda variazione agisce su questo nuovo valore, quindi trasforma $x(1 + a)$ in $x(1 + a)(1 + b)$. Sviluppando si ottiene $(1 + a)(1 + b) - 1 = a + b + ab$.
:::

La seconda percentuale è una percentuale di una nuova base. Ecco perché le variazioni si moltiplicano. Il termine $ab$ è la variazione della variazione. È piccolo quando $a$ e $b$ sono piccoli, quindi per percentuali piccole la somma $a + b$ è una buona approssimazione. Per percentuali grandi non lo è.

::: corollary cor:mis-up-down (Un aumento e una diminuzione uguali)
Un aumento di $p \cdot 100\%$ seguito da una diminuzione di $p \cdot 100\%$, con $0 < p < 1$, lascia $1 - p^2$ del valore iniziale. Quindi la quantità finisce più in basso di dove era partita.
:::

::: proof
Usiamo la @prop:mis-successive con $a = p$ e $b = -p$: $(1 + p)(1 - p) = 1 - p^2 < 1$.
:::

Un prezzo di 200 euro che aumenta del 50% diventa 300 euro. Una diminuzione del 50% toglie poi la metà di 300 e lascia 150 euro. È $1 - 0.5^2 = 0.75$ del valore iniziale. Un aumento del 20% e una diminuzione del 20% lasciano $1 - 0.04 = 0.96$ del valore iniziale. Per annullare un aumento del 25%, il prezzo deve diminuire del 20%, perché $1.25 \cdot 0.8 = 1$.

::: proposition prop:mis-undo (La variazione che annulla una variazione)
Se una quantità aumenta di $a \cdot 100\%$, con $a > 0$, allora per riportarla al punto di partenza serve una diminuzione di $\frac{a}{1 + a} \cdot 100\%$, che è minore di $a \cdot 100\%$.
:::

::: proof
Serve un $b$ tale che $(1 + a)(1 + b) = 1$, quindi $1 + b = \frac{1}{1 + a}$ e $b = \frac{1}{1 + a} - 1 = -\frac{a}{1 + a}$. Poiché $1 + a > 1$, la frazione $\frac{a}{1 + a}$ è minore di $a$.
:::

::: pitfall pit:mis-mean-change (La media delle variazioni percentuali)
Un fondo d'investimento cresce del 10% in un anno e diminuisce del 10% nell'anno seguente. Un resoconto afferma che la sua variazione media in due anni è dello 0%. Ma per il @cor:mis-up-down il fondo vale $0.99$ del valore iniziale: ha perso l'1%. La media delle variazioni percentuali non dà la variazione totale. Moltiplica i fattori $1 + a$.
:::

## Percentuali con una base nascosta

Una percentuale ha un significato solo con la sua base. Un enunciato come «il 60% degli incidenti avviene entro 10 km da casa» sembra un avvertimento sulle strade vicino a casa. Ma la maggior parte dei viaggi in auto si fa vicino a casa, quindi la maggior parte degli incidenti avviene lì. Per confrontare il pericolo serve il tasso per chilometro percorso, non la quota degli incidenti. Allo stesso modo, «metà di chi vince un premio viene dalla scuola A» dice poco, finché non sappiamo quale quota di tutti i candidati viene dalla scuola A.

La stessa domanda spiega i dati di Berkeley della Sezione 2: il 30.4% delle donne è una percentuale di una base che unisce sei dipartimenti con tassi diversi.

::: check chk:mis-percent
1. La quota di alunni che vanno a scuola a piedi passa dal 30% al 24%. Indica la variazione in punti percentuali e la variazione percentuale.
2. Una camicia costa 40 euro. Il prezzo viene aumentato del 25% e poi ridotto del 25%. Trova il prezzo finale.
3. La popolazione di una città diminuisce del 20% in dieci anni. Di quale percentuale deve poi crescere per tornare com'era?
:::
