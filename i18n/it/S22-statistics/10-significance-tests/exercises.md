---
title: Esercizi
source: content/S22-statistics/10-significance-tests/exercises.md
source_hash: "be902826"
translator: agent
reviewed_by: ""
---

::: exercise exr:tst-state {level=1}
Scrivi $H_0$ e $H_a$ per ciascuna domanda. Di' se il test è unilaterale o bilaterale. (a) Un dado mostra un sei più spesso di una volta su sei? (b) L'altezza media degli alunni di una scuola è diversa da 165 cm? (c) Meno della metà degli elettori di un comune sostiene una nuova strada?
:::

::: exercise exr:tst-read-p {level=1}
Un test di $H_0\colon p = 0.5$ dà il valore p 0.08. Quali di queste affermazioni sono vere? (a) Se $p = 0.5$, un risultato estremo almeno quanto il nostro si verifica circa 8 volte su 100. (b) C'è un 8% di probabilità che $p = 0.5$. (c) Il risultato è significativo al livello 0.05. (d) Il risultato è significativo al livello 0.10.
:::

::: exercise exr:tst-z-compute {level=1}
Un campione casuale di 900 adulti contiene 315 persone che leggono un giornale ogni giorno. Calcola la statistica $z$ per $H_0\colon p = 0.4$.
:::

::: exercise exr:tst-sides-p {level=1}
Un test dà $z = 1.5$. Trova il valore p unilaterale per $H_a\colon p > p_0$ e il valore p bilaterale. Qualcuno è significativo al 5%?
:::

::: exercise exr:tst-level-decide {level=1}
Quattro studi danno i valori p 0.003, 0.04, 0.06 e 0.3. Quali sono significativi al livello 0.05? Quali al livello 0.01?
:::

::: exercise exr:tst-errors-name {level=1}
Un rilevatore di fumo verifica $H_0$: «non c'è un incendio». Descrivi un errore di tipo I e un errore di tipo II del rilevatore. Quale dei due è peggiore?
:::

::: exercise exr:tst-tea-six {level=2}
Un degustatore riceve 6 tazze, 3 con il latte versato per primo, in ordine casuale, e deve scegliere le 3 tazze con il latte per primo. Trova la probabilità sotto $H_0$ di ciascun numero $k = 0, 1, 2, 3$ di tazze indovinate. Questo esperimento può mai dare un risultato significativo al livello 0.05?
:::

::: exercise exr:tst-dice {level=2}
Un dado viene lanciato 600 volte e mostra un sei 120 volte. Verifica $H_0\colon p = \frac16$ contro $H_a\colon p > \frac16$. Trova $z$ e il valore p.
:::

::: exercise exr:tst-mean-test {level=2}
Un campione casuale di 100 batterie ha durata media $\bar{x} = 52.1$ ore con $s = 8$ ore. Il produttore afferma $\mu = 50$. Verifica l'affermazione con un test bilaterale e indica il valore p.
:::

::: exercise exr:tst-interval-test {level=2}
Un intervallo di confidenza al 95% per una media, da un campione grande, va da 3.2 a 4.8. Per quali dei valori 3.0, 3.5, 4.0 e 5.0 un test bilaterale al 5% rifiuta $H_0\colon \mu = \mu_0$? Usa il @thm:tst-duality.
:::

::: exercise exr:tst-restate {level=2}
Scrivi con parole tue la lettura in una frase del valore p della Sezione 2. Poi spiega che cosa c'è di sbagliato in ciascuna affermazione. (a) «Il valore p è la probabilità che il risultato sia dovuto al caso.» (b) «Un valore p di 0.2 dimostra che $H_0$ è vera.»
:::

::: exercise exr:tst-power-200 {level=2}
Per il test della moneta dell'@ex:tst-power-coin con $n = 200$ lanci, trova la soglia per $\hat{p}$ e la potenza per $p = 0.6$. Confronta con la @fig:tst-power-n.
:::

::: exercise exr:tst-many-10 {level=2}
Un'azienda confronta 10 nuovi annunci con quello vecchio, ciascuno al livello 0.05, e i test sono indipendenti. Se nessun nuovo annuncio è migliore, qual è la probabilità che almeno un test sia significativo? Quale livello per ogni test rende questa probabilità circa 0.05?
:::

::: exercise exr:tst-big-n {level=2}
Due monete danno entrambe $\hat{p} = 0.51$, la prima in 100 lanci e la seconda in 10 000 lanci. Calcola $z$ e il valore p bilaterale per $H_0\colon p = 0.5$ per ciascuna. Spiega la differenza.
:::

::: exercise exr:tst-t-small {level=2}
Cinque bottiglie hanno volumi 498, 502, 497, 495 e 498 ml. Verifica $H_0\colon \mu = 500$ con un test $t$ bilaterale al 5%. Usa $t^{*} = 2.776$ per 4 gradi di libertà.
:::

::: exercise exr:tst-duality-level {level=3}
Sia $0 < C < 1$ e sia $z^{*} > 0$ tale che $\Phi(z^{*}) = \frac{1 + C}{2}$. Dimostra che il test bilaterale al livello $1 - C$ è significativo esattamente quando $\mu_0$ è fuori dall'intervallo $\bar{x} \pm z^{*}\operatorname{SE}$.
:::

::: exercise exr:tst-half {level=3}
Dimostra che se $z > 0$, il valore p unilaterale per $H_a\colon p > p_0$ è la metà del valore p bilaterale. Qual è il valore p unilaterale quando $z < 0$?
:::

::: exercise exr:tst-tea-general {level=3}
Un degustatore riceve $2m$ tazze, $m$ con il latte versato per primo, e deve scegliere le $m$ tazze con il latte per primo. Dimostra che la probabilità sotto $H_0$ di indovinarle tutte è $\frac{1}{\binom{2m}{m}}$. Trova il più piccolo $m$ per cui questa probabilità è inferiore a 0.01.
:::

::: exercise exr:tst-bonferroni {level=3}
Esegui $k$ test, non necessariamente indipendenti, ciascuno con probabilità $\alpha$ di un errore di tipo I, e supponi che ogni ipotesi nulla sia vera. Dimostra che la probabilità di almeno un risultato significativo è al massimo $k\alpha$. Usa $P(A \text{ oppure } B) \le P(A) + P(B)$.
:::

::: exercise exr:tst-power-grow {level=3}
Nel test della moneta della Sezione 5 con $n$ lanci, dimostra che la potenza per $p = 0.6$ è $1 - \Phi(w)$ con
$$ w = \frac{0.5 + 1.645\sqrt{0.25/n} - 0.6}{\sqrt{0.24/n}} = \frac{0.8225}{\sqrt{0.24}} - \frac{0.1\sqrt{n}}{\sqrt{0.24}} . $$
Deduci che la potenza cresce con $n$ e si avvicina a 1 quanto si vuole.
:::

::: exercise exr:tst-arbuthnot-ex {level=4 source=arbuthnot1710}
L'argomento di Arbuthnot suppone che gli 82 anni siano indipendenti e che ogni anno abbia probabilità $\frac12$ di avere più maschi. Supponi invece che in ogni anno il numero di maschi tra $N$ nascite sia binomiale con $p = \frac12$. Per $N = 10\,000$ nascite all'anno, calcola la probabilità che in un anno i maschi siano più delle femmine. Poi discuti quale parte di $H_0$ i dati di Arbuthnot rifiutano.
:::

::: exercise exr:tst-fisher-tea {level=4 source=fisher1935}
L'esperimento di Fisher dà al degustatore 8 tazze e lo informa che 4 sono di ciascun tipo. In un altro esperimento si lancia una moneta per ciascuna delle 8 tazze per scegliere il tipo, e il degustatore indica il tipo di ogni tazza. Sotto $H_0$, trova la probabilità che il degustatore indovini tutte e 8 le tazze nel secondo esperimento. Quale dei due è più sensibile, e quali sono i limiti di ciascuno?
:::

::: exercise exr:tst-neyman {level=4 source=neyman1933}
Per il test della moneta con $n = 100$ e $H_a\colon p > 0.5$, confronta due regole al livello 0.05: la regola unilaterale «rifiuta quando $z > 1.645$» e la regola bilaterale «rifiuta quando $|z| > 1.96$». Calcola la potenza di ciascuna regola per $p = 0.6$. Spiega perché Neyman e Pearson preferirono la prima regola per questa alternativa.
:::

## Parliamone

1. Spiega a un amico che non ha letto questo capitolo che cosa significa un valore p di 0.01. Usa il test del tè, e non dire «la probabilità che $H_0$ sia vera».
2. Alcuni scienziati vogliono smettere di usare l'espressione «statisticamente significativo» e la soglia 0.05. Dai un motivo a favore della soglia e un motivo contro.
3. Progetto. Trova una notizia su uno studio che definisce un risultato «significativo». Trova la dimensione del campione, l'entità dell'effetto e, se possibile, il valore p o un intervallo di confidenza. Stabilisci se l'effetto è importante e se lo studio potrebbe aver eseguito molti test.
