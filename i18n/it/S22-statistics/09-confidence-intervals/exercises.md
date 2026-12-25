---
title: Esercizi
source: content/S22-statistics/09-confidence-intervals/exercises.md
source_hash: "94fe64e6"
translator: agent
reviewed_by: ""
---

::: exercise exr:cfi-margin {level=1}
Un campione casuale di 200 telefoni di una fabbrica mostra che il 30% ha un graffio. Trova l'errore standard stimato, il margine d'errore al 95% e l'intervallo di confidenza al 95% per la proporzione di tutti i telefoni con un graffio.
:::

::: exercise exr:cfi-read {level=1}
Una relazione dice: «il 41% degli studenti va a scuola a piedi, con un margine d'errore di 4 punti al 95%». Dai l'intervallo di confidenza al 95% e il valore di $\hat{p}$.
:::

::: exercise exr:cfi-levels {level=1}
Un sondaggio condotto su 900 persone rileva $\hat{p} = 0.64$. Trova i margini d'errore al 90% e al 99%.
:::

::: exercise exr:cfi-mean-large {level=1}
Un campione casuale di 225 sacchi di farina ha massa media 1003 g e deviazione standard 15 g. Trova l'intervallo di confidenza al 95% per la massa media di tutti i sacchi.
:::

::: exercise exr:cfi-size-4 {level=1}
Quante persone deve interrogare un sondaggio per un margine d'errore al 95% di al massimo 4 punti, per ogni $p$?
:::

::: exercise exr:cfi-t-small {level=1}
Un campione di 10 valori da una popolazione normale ha $\bar{x} = 20$ e $s = 3$. Trova l'intervallo di confidenza al 95% per $\mu$ con $t^{*}$.
:::

::: exercise exr:cfi-true-false {level=2}
Un intervallo di confidenza al 95% per la proporzione di tutti gli elettori che sostengono una legge è da 0.46 a 0.52. Di' se ogni frase è corretta, e correggi quelle errate. (a) Il 95% degli elettori sostiene la legge con una probabilità compresa tra il 46% e il 52%. (b) Il metodo fornisce un intervallo che contiene la proporzione vera nel 95% di tutti i campioni. (c) C'è il 95% di probabilità che il prossimo sondaggio dia un valore da 0.46 a 0.52. (d) L'intervallo mostra che meno della metà degli elettori sostiene la legge.
:::

::: exercise exr:cfi-90-size {level=2}
Quante persone deve interrogare un sondaggio per un margine d'errore al 90% di al massimo 3 punti? Confronta con le 1068 persone per il 95%.
:::

::: exercise exr:cfi-halve {level=2}
Un sondaggio su 600 persone dà un margine d'errore di 4 punti. Quante persone servono per un margine di 2 punti? Di 1 punto?
:::

::: exercise exr:cfi-small-t {level=2}
Un campione di 20 corridori ha tempo medio 52 minuti e $s = 6$ minuti. Trova l'intervallo al 95% per il tempo medio con $t^{*}$ e con $z^{*}$. Quale intervallo va riportato, e perché?
:::

::: exercise exr:cfi-mean-size {level=2}
La deviazione standard delle altezze degli adulti è di circa 12 cm. Quanti adulti deve misurare uno studio perché il margine d'errore al 95% sull'altezza media sia di 2 cm? Usa $\frac{1.96\sigma}{\sqrt{n}} \le 2$.
:::

::: exercise exr:cfi-count-misses {level=2}
Venti studenti calcolano ciascuno un intervallo al 95% da un campione casuale diverso. Trova la probabilità che tutti e venti gli intervalli contengano $p$. Usa $0.95^{20} \approx 0.358$.
:::

::: exercise exr:cfi-bias {level=2}
Un sito web chiede ai propri lettori di votare su una questione, e 12 000 lettori rispondono. Il 70% dice sì. Il sito web riporta un margine d'errore di 0.8 punti. Spiega perché il margine d'errore qui non dice quasi nulla.
:::

::: exercise exr:cfi-unbiased-small {level=2}
Una popolazione ha tre elementi, con valori 1, 3 e 5. Elenca i 9 campioni di dimensione 2 estratti con reinserimento, calcola $s^2$ per ciascuno e verifica che la media dei nove valori di $s^2$ sia $\sigma^2$.
:::

::: exercise exr:cfi-spreadsheet-99 {level=2}
Modifica il foglio di calcolo della Sezione 3 in modo che calcoli intervalli al 99%. Quale cella cambia e quale proporzione di intervalli corretti ti aspetti?
:::

::: exercise exr:cfi-diff-hospital {level=2}
In un campione casuale di 200 pazienti dell'ospedale A, 30 hanno un effetto collaterale di un farmaco. In un campione casuale indipendente di 300 pazienti dell'ospedale B, 33 lo hanno. Trova l'intervallo di confidenza al 95% per $p_A - p_B$. I dati mostrano una differenza tra gli ospedali?
:::

::: exercise exr:cfi-divisor-n {level=3}
Sia $v = \frac{1}{n}\sum_i (X_i - \bar{x})^2$, con divisore $n$. Usa il @thm:cfi-variance-unbiased per trovare $E(v)$ e la distorsione di $v$ come stima di $\sigma^2$. Che cosa succede alla distorsione al crescere di $n$?
:::

::: exercise exr:cfi-quarter-check {level=3}
Senza il lemma, dimostra da $(2p - 1)^2 \ge 0$ che $4p(1 - p) \le 1$. Poi dimostra che il margine $1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$ è al massimo $\frac{0.98}{\sqrt{n}}$.
:::

::: exercise exr:cfi-length {level=3}
Dimostra che la lunghezza dell'intervallo al 95% per una proporzione è $3.92\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$ e che, a $\hat{p}$ fissato, un campione quattro volte più grande dà metà della lunghezza.
:::

::: exercise exr:cfi-both {level=3}
Due studi indipendenti calcolano ciascuno un intervallo al 95%, per due parametri diversi. Trova la probabilità che entrambi gli intervalli siano corretti. Quanto deve essere alto il livello di ciascun intervallo perché la probabilità che entrambi siano corretti sia 0.95?
:::

::: exercise exr:cfi-zero {level=3}
In un campione di 20, nessun elemento ha la caratteristica, quindi $\hat{p} = 0$. Quale intervallo dà la @def:cfi-proportion-interval? Spiega perché questo intervallo è inutile e quale regola del capitolo mette in guardia da questo caso.
:::

::: exercise exr:cfi-overlap {level=3}
Due campioni indipendenti danno gli intervalli al 95% $\hat{p}_1 \pm m_1$ e $\hat{p}_2 \pm m_2$. Dimostra che se i due intervalli non si sovrappongono, allora l'intervallo al 95% per $p_1 - p_2$ della @def:cfi-difference-interval non contiene 0. Usa la @fig:cfi-two per mostrare che il viceversa è falso.
:::

::: exercise exr:cfi-wilson {level=4 source=wilson1927}
Invece di mettere $\hat{p}$ nell'errore standard, lascia $p$. Dimostra che l'insieme di tutti i $p$ da 0 a 1 con $|\hat{p} - p| \le 1.96\sqrt{\frac{p(1 - p)}{n}}$ è un intervallo e trova i suoi estremi risolvendo una disequazione di secondo grado in $p$. Calcola l'intervallo per $\hat{p} = 0$ e $n = 20$ e confrontalo con l'@exr:cfi-zero.
:::

::: exercise exr:cfi-gosset {level=4 source=student1908}
Con un computer, simula 10 000 campioni di dimensione 5 da una popolazione normale con $\mu = 0$ e $\sigma = 1$. Per ogni campione, calcola $\bar{x}$ e $s$, e verifica se $\bar{x} \pm 1.96\frac{s}{\sqrt5}$ contiene 0, e se $\bar{x} \pm 2.776\frac{s}{\sqrt5}$ contiene 0. Quali proporzioni ottieni? Spiega il risultato.
:::

## Parliamone

1. Spiega a un amico con parole tue che cosa significa «abbiamo una confidenza del 95% che $p$ è compreso tra 0.489 e 0.551». Usa i cinquanta intervalli della @fig:cfi-fifty.
2. Una città di 20 000 abitanti e un paese di 80 milioni hanno bisogno dello stesso campione per lo stesso margine d'errore. Perché è così, e perché sembra strano a molti?
3. Progetto. Trova un sondaggio pubblicato su un giornale o sul sito web di una società di sondaggi, con la dimensione del campione e il margine d'errore. Verifica il margine con la formula di questo capitolo. Poi trova il risultato delle elezioni o il dato ufficiale successivo, e verifica se l'intervallo lo conteneva.
