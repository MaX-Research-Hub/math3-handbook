---
title: Tavole e regoli calcolatori
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/05-logl-tables.md
source_hash: "eccff041"
translator: agent
reviewed_by: ""
---

Per 350 anni, le proprietà dei logaritmi sono state uno strumento di lavoro quotidiano. Marinai, astronomi, ingegneri e banchieri moltiplicavano numeri grandi con un libro di tavole o con un righello. Questa sezione mostra come facevano.

## Moltiplicare sommando

La proprietà del prodotto trasforma un prodotto in una somma: $\log(xy) = \log x + \log y$. Una tavola dei logaritmi dà i logaritmi di molti numeri, e la tavola si può leggere anche al contrario. Quindi un prodotto richiede tre passi:

1. Trova $\log x$ e $\log y$ nella tavola.
2. Sommali.
3. Trova il numero che ha questa somma come logaritmo.

La somma è molto più veloce della moltiplicazione in colonna e produce meno errori. La divisione usa una sottrazione, e una radice usa una divisione: $\log \sqrt[n]{x} = \frac{1}{n} \log x$.

## Perché una tavola breve basta

Una tavola di [[common-logarithm|logaritmi decimali]] dà i logaritmi solo dei numeri da 1 a 10. Ogni altro numero positivo è un numero da 1 a 10 moltiplicato per una potenza di 10. Per la proprietà del prodotto, il suo logaritmo è un numero intero più un logaritmo della tavola:
$$ \log 28.6 = \log(10 \cdot 2.86) = 1 + \log 2.86 \approx 1 + 0.4564 = 1.4564. $$
Il numero intero conta le cifre, e la tavola dà i decimali. I vecchi libri chiamano il numero intero caratteristica e i decimali mantissa. Per un numero minore di 1, la caratteristica è negativa: $\log 0.0286 = -2 + 0.4564$. Briggs scelse la base 10 proprio per questo motivo. Con un'altra base, ogni numero avrebbe bisogno dei propri decimali. La @fig:logl-table mostra una parte di una tavola di questo tipo.

::: figure fig:logl-table {fig=s18-logl-table width=1}
La riga 2.4 e la colonna 7 danno $\log 2.47 \approx 0.3927$. La riga 2.8 e la colonna 6 danno $\log 2.86 \approx 0.4564$.
:::

::: example ex:logl-table-product (Un prodotto con una tavola)
Calcola $2.47 \cdot 28.6$ con la tavola della @fig:logl-table.

La tavola dà $\log 2.47 \approx 0.3927$ e $\log 28.6 \approx 1.4564$. La somma è $1.8491$. Quindi il prodotto è $10^{1.8491} = 10 \cdot 10^{0.8491}$. La riga del 7 della tavola completa dà $\log 7.06 \approx 0.8488$ e $\log 7.07 \approx 0.8494$, quindi $10^{0.8491} \approx 7.065$. Il prodotto è circa $70.65$. Il prodotto esatto è $70.642$.
:::

::: example ex:logl-table-root (Una radice cubica con una tavola)
Calcola $\sqrt[3]{5}$.

Una tavola dà $\log 5 \approx 0.6990$. Un terzo è $0.2330$, e la tavola dà $\log 1.71 \approx 0.2330$. Quindi $\sqrt[3]{5} \approx 1.71$. Verifica: $1.71^3 \approx 5.000$.
:::

## Nepero e Briggs

John Napier (Nepero), un proprietario terriero scozzese, pubblicò la prima tavola dei logaritmi nel 1614, in un libro dal titolo latino *Mirifici logarithmorum canonis descriptio* [@oconnor1998na]. I suoi logaritmi non erano in nessuna base che usiamo oggi, e diventavano più piccoli al crescere dei numeri. Henry Briggs, professore a Londra, lesse il libro e viaggiò a Edimburgo per incontrare Nepero nel 1615. Briggs propose la base 10, e Nepero propose $\log 1 = 0$ [@oconnor1999bg]. Insieme, le due proposte danno anche $\log 10 = 1$: è il nostro logaritmo decimale. Nepero morì nel 1617. Nello stesso anno Briggs stampò i logaritmi dei numeri da 1 a 1000. Nel 1624 la sua *Arithmetica logarithmica* diede i logaritmi dei numeri da 1 a 20 000 e da 90 000 a 100 000, con 14 decimali [@oconnor1999bg]. Nel 1628 il tipografo olandese Adriaan Vlacq completò la parte mancante, da 20 000 a 90 000. Le tavole basate su questo lavoro furono usate per più di tre secoli.

## Il righello di Gunter

Una scala logaritmica colloca ogni numero $x$ alla distanza $k \log x$ dal segno 1, come nella @sec:logl-product. Su questa scala, la proprietà del prodotto diventa una regola sulle lunghezze: la lunghezza da 1 a $xy$ è la lunghezza da 1 a $x$ più la lunghezza da 1 a $y$. Intorno al 1620 l'astronomo inglese Edmund Gunter costruì un righello con una scala di questo tipo, e lo descrisse nel 1623 [@oconnor2017gu]. Con un compasso a due punte si misurava la lunghezza da 1 a $y$ e la si riportava a partire dal segno $x$ (@fig:logl-gunter).

::: figure fig:logl-gunter {fig=s18-logl-gunter width=1}
Il compasso prende la lunghezza da 1 a 3 e la riporta a partire dal segno 2. L'estremo della lunghezza si trova sul segno 6, perché $\log 2 + \log 3 = \log 6$.
:::

## Il regolo calcolatore

William Oughtred, un insegnante di matematica inglese, mise due scale logaritmiche una accanto all'altra, in modo che una potesse scorrere lungo l'altra. Non serviva più il compasso. Richard Delamain descrisse un regolo calcolatore circolare nel 1630, e il libro di Oughtred *The Circles of Proportion* del 1632 descrisse un regolo circolare e una coppia di regoli rettilinei [@oconnor2017o]. I due litigarono per molti anni su chi avesse avuto l'idea per primo.

Su un regolo calcolatore moderno, la scala fissa è la scala D e la scala scorrevole è la scala C. Entrambe vanno da 1 a 10. Per moltiplicare $x$ per $y$, sposta la scala C in modo che il suo 1 sia sopra il segno $x$ sulla scala D. Poi leggi sulla scala D sotto il segno $y$ della scala C (@fig:logl-slide).

::: figure fig:logl-slide {fig=s18-logl-slide width=1}
L'1 della scala C (sopra) è sopra il 2 della scala D (sotto). Sotto il 3.5 della scala C, la scala D mostra 7. Nella stessa posizione il regolo mostra $2 \cdot 2 = 4$, $2 \cdot 3 = 6$ e $2 \cdot 4.5 = 9$.
:::

::: proposition prop:logl-slide (Il regolo calcolatore moltiplica)
Su due scale con la stessa unità $k$, poni il segno 1 della scala C sul segno $x$ della scala D. Allora il segno $y$ della scala C si trova sul segno $xy$ della scala D, per ogni $y$ con $xy \le 10$.
:::

::: proof
Il segno $y$ della scala C si trova alla distanza $k \log x + k \log y$ dal segno 1 della scala D. Per la proprietà del prodotto, questa distanza è $k \log(xy)$, che è la posizione del segno $xy$ sulla scala D.
:::

Un regolo calcolatore dà tre cifre, e l'utilizzatore mette la virgola al posto giusto. Per $20 \cdot 350$, il regolo mostra 7, e una stima approssimata dà 7000. Con la stessa posizione si può dividere: la scala D mostra $7$ sotto $3.5$, quindi $\frac{7}{3.5} = 2$, che è il numero sotto l'1 della scala C. Gli ingegneri usarono regoli calcolatori fino agli anni Settanta del Novecento, quando le calcolatrici elettroniche li sostituirono. Una calcolatrice non usa tavole, ma usa comunque le proprietà dei logaritmi nei suoi programmi.

::: check chk:logl-tables
1. Usa la @fig:logl-table per trovare $\log 2.93$ e $\log 0.0293$.
2. Usa la tavola per calcolare $\log 2.2 + \log 2.5$. Confronta la somma con $\log 5.5 \approx 0.7404$ e spiega il risultato.
3. Su un regolo calcolatore, l'1 della scala C è sopra il 3 della scala D. Quale numero della scala D si trova sotto il 2.5 della scala C?
4. Perché la scala di un regolo calcolatore non è uniforme? Perché i segni 1 e 2 sono più lontani dei segni 9 e 10?
:::
