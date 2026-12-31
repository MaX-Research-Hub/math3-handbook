---
title: Usare l'approssimazione normale
source: content/P1-probability/11-central-limit-theorem/07-clt-uses.md
source_hash: "08032f24"
translator: agent
reviewed_by: ""
---

Questa sezione trasforma il teorema in regole pratiche. La prima regola migliora l'approssimazione per variabili intere. La seconda dà barre d'errore dai dati, senza chiedere che le variabili siano limitate. Tutte e due sono approssimazioni, e la parte finale della sezione mostra dove non funzionano.

## La correzione di continuità

Una variabile intera $S$ concentra la sua massa sui numeri interi, mentre la curva normale la distribuisce lungo la retta. Pensa alla probabilità $\mathbb{P}(S = k)$ come all'area di un rettangolo di larghezza 1 su $[k - \frac12, k + \frac12]$. Allora $\mathbb{P}(S \le b)$ è l'area dei rettangoli fino a $b + \frac12$, e la curva normale dovrebbe essere tagliata in $b + \frac12$, non in $b$. La **correzione di continuità** è questo spostamento di $\frac12$ a ogni estremità di un intervallo di interi. La @fig:clt-continuity-correction la mostra.

::: proposition prop:normal-approximation-binomial (Approssimazione normale con la correzione di continuità)
Sia $S_n$ binomiale con parametri $n$ e $p \in (0, 1)$, e sia $q = 1 - p$. Per interi $a \le b$ poni
$$ N_n(a, b) = \Phi\Big(\frac{b + \frac12 - np}{\sqrt{npq}}\Big) - \Phi\Big(\frac{a - \frac12 - np}{\sqrt{npq}}\Big) . $$
Allora $\sup_{a \le b} \big| \mathbb{P}(a \le S_n \le b) - N_n(a, b) \big| \to 0$ per $n \to \infty$.
:::

::: proof
Sia $F_n$ la funzione di ripartizione di $Z_n = \frac{S_n - np}{\sqrt{npq}}$, e sia $h = \frac{1}{\sqrt{npq}}$. Con $x_k = (k - np)h$,
$$ \mathbb{P}(a \le S_n \le b) = F_n(x_b) - F_n(x_{a-1}) . $$
Per il @thm:de-moivre-laplace e il teorema di Pólya (@prop:clt-polya), $\varepsilon_n = \sup_x |F_n(x) - \Phi(x)| \to 0$. I due argomenti di $\Phi$ in $N_n(a, b)$ sono $x_b + \frac h2$ e $x_{a-1} + \frac h2$. La derivata di $\Phi$ è $\varphi \le \frac{1}{\sqrt{2\pi}} < \frac12$, quindi uno spostamento di $\frac h2$ cambia $\Phi$ di meno di $\frac h4$. Così la differenza nell'enunciato è al più $2\varepsilon_n + \frac h2$, per ogni $a \le b$, e questa tende a 0.
:::

::: lean prop:normal-approximation-binomial
:::

La proposizione dimostra che la correzione non fa danni. Il suo valore sta nella grandezza dell'errore. Quando $p = \frac12$, l'errore con la correzione è dell'ordine di $\frac1n$, mentre senza è dell'ordine di $\frac{1}{\sqrt n}$. Per altri valori di $p$ la correzione elimina l'errore dell'ordine di $\frac{1}{\sqrt n}$ dovuto ai rettangoli, e lascia quello dovuto all'asimmetria. La stessa correzione si applica a ogni variabile con valori interi, come un conteggio di Poisson o una somma di dadi.

::: figure fig:clt-continuity-correction {fig=p1-continuity-correction width=1}
La correzione di continuità per la binomiale $S$ con parametri 20 e $\frac12$. Ogni probabilità $\mathbb{P}(S = k)$ è un rettangolo di larghezza 1 centrato in $k$; i rettangoli per $k \le 8$ sono colorati. L'area colorata sotto la curva normale termina in $8.5$. Esatto: $\mathbb{P}(S \le 8) = 0.2517$. Senza correzione, $\Phi\big(\frac{8 - 10}{\sqrt5}\big) = 0.1855$; con la correzione, $\Phi\big(\frac{8.5 - 10}{\sqrt5}\big) = 0.2512$.
:::

Gli esempi precedenti migliorano nello stesso modo. Per i 10000 lanci dell'@ex:clt-tosses, l'intervallo $[4949.5, 5050.5]$ dà $\Phi(1.01) - \Phi(-1.01) = 0.6875$, uguale al valore esatto fino alla quarta cifra. Per i 600 dadi dell'@ex:clt-dice-600, la somma ha passi di 1, e $\mathbb{P}(S_{600} \ge 2150) \approx 1 - \Phi\big(\frac{2149.5 - 2100}{41.83}\big) = 0.11835$, contro il valore esatto $0.11838$.

::: example ex:clt-airline (Troppi biglietti venduti)
Una compagnia aerea vende 320 biglietti per un volo con 300 posti. Ogni passeggero si presenta con probabilità $0.9$, in modo indipendente dagli altri. Qual è la probabilità che si presentino più passeggeri dei posti?

Il numero $S$ di passeggeri è binomiale con media 288 e deviazione standard $\sqrt{320 \cdot 0.9 \cdot 0.1} = 5.367$. Con la correzione di continuità,
$$ \mathbb{P}(S \ge 301) \approx 1 - \Phi\Big(\frac{300.5 - 288}{5.367}\Big) = 1 - \Phi(2.329) \approx 0.0099 . $$
Il valore esatto è $0.0068$. L'errore assoluto è piccolo, $0.003$, ma l'errore relativo è del 45%. La legge binomiale con $p = 0.9$ è asimmetrica a sinistra, quindi la sua coda destra è più sottile di quella normale. Lontano nella coda, l'approssimazione normale dà l'ordine di grandezza giusto, ma non le cifre giuste. Per decidere quanti biglietti vendere, calcola la somma binomiale esatta.
:::

## Intervalli di confidenza

L'uso più importante del teorema è trovare la grandezza dell'errore di una media campionaria. La legge debole dice che $\overline{X}_n$ è vicino a $\mu$. Il teorema del limite centrale dice quanto vicino: $\overline{X}_n - \mu$ è approssimativamente normale con deviazione standard $\frac{\sigma}{\sqrt n}$, quindi
$$ \mathbb{P}\Big(|\overline{X}_n - \mu| \le 1.96 \frac{\sigma}{\sqrt n}\Big) = \mathbb{P}(|Z_n| \le 1.96) \to \Phi(1.96) - \Phi(-1.96) = 0.95 . $$
Di solito anche $\sigma$ è sconosciuta. Sostituiscila con la deviazione standard campionaria
$$ s_n = \sqrt{\frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X}_n)^2} , $$
che converge a $\sigma$ quasi certamente per la legge forte (@exr:clt-sample-sd). La quantità $\frac{s_n}{\sqrt n}$ è l'**errore standard** della media.

::: definition def:confidence-interval (Intervallo di confidenza)
Sia $\theta$ un numero sconosciuto, e siano $L$ e $U$ variabili aleatorie calcolate dai dati, con $L \le U$. L'intervallo $[L, U]$ è un **intervallo di confidenza** per $\theta$ con livello $1 - \alpha$ quando $\mathbb{P}(L \le \theta \le U) \ge 1 - \alpha$. Una successione di intervalli $[L_n, U_n]$ ha livello asintotico $1 - \alpha$ quando $\mathbb{P}(L_n \le \theta \le U_n) \to 1 - \alpha$.
:::

::: lean def:confidence-interval
:::

Per dati i.i.d. con varianza finita, l'intervallo
$$ \overline{X}_n \pm 1.96 \, \frac{s_n}{\sqrt n} $$ {#eq:clt-interval}
ha livello asintotico $0.95$. Con $\sigma$ al posto di $s_n$, si ottiene il calcolo qui sopra. Il passaggio da $\sigma$ a $s_n$ è una versione della @prop:clt-affine in cui il fattore $\frac{\sigma}{s_n}$ è casuale. È il teorema di Slutsky, dimostrato nel Volume P3. Per altri livelli sostituisci $1.96$ con il numero $z$ tale che $\Phi(z) = 1 - \frac\alpha2$, ad esempio $z = 1.645$ per il 90% e $z = 2.576$ per il 99%.

La probabilità riguarda la procedura, non un singolo intervallo. Prima che i dati arrivino, l'intervallo è casuale e contiene $\mu$ con probabilità $0.95$. Dopo che i dati arrivano, l'intervallo è fisso e contiene $\mu$ oppure no. La @fig:clt-confidence-interval mostra 50 ripetizioni della procedura.

::: figure fig:clt-confidence-interval {fig=p1-confidence-interval width=1}
Cinquanta intervalli di confidenza al 95% per la media di un dado equilibrato. Ognuno viene da 50 lanci, con l'@eq:clt-interval. La linea verticale è la media vera $3.5$. Tre intervalli (ripetizioni 21, 28 e 29, in colore) non la contengono; il numero atteso è $2.5$.
:::

La funzione Go `Coverage` di `examples/P1/galton` ripete la procedura molte volte e conta gli intervalli che contengono $\mu$.

```go file=examples/P1/galton/galton.go region=interval
hits := 0
for r := 0; r < runs; r++ {
    sum, sumsq := 0.0, 0.0
    for i := 0; i < n; i++ {
        x := draw(rng)
        sum += x
        sumsq += x * x
    }
    mean := sum / float64(n)
    s := math.Sqrt((sumsq - float64(n)*mean*mean) / float64(n-1))
    if math.Abs(mean-mu) <= 1.96*s/math.Sqrt(float64(n)) {
        hits++
    }
}
return float64(hits) / float64(runs)
```

Il test genera dati esponenziali con media 1, una legge fortemente asimmetrica, e costruisce 10000 intervalli per ogni $n$. La copertura è $0.813$ per $n = 5$, $0.919$ per $n = 30$ e $0.948$ per $n = 1000$. Il livello $0.95$ vale solo nel limite, e per una legge asimmetrica il limite arriva lentamente.

::: example ex:clt-poll (Il sondaggio, una terza volta)
Per il sondaggio dell'@ex:lln-poll, la frazione campionaria $\hat p$ ha deviazione standard $\sqrt{p(1 - p)/n} \le \frac{1}{2\sqrt n}$. L'errore è al massimo di 3 punti percentuali con probabilità di circa il 95% quando $1.96 \cdot \frac{1}{2\sqrt n} \le 0.03$, cioè
$$ n \ge \Big(\frac{1.96}{0.06}\Big)^2 = 1067.1 . $$
Quindi bastano 1068 persone, contro le 2050 della disuguaglianza di Hoeffding (@ex:lln-poll-hoeffding) e le 5556 della disuguaglianza di Chebyshev. Questa è la dimensione dei sondaggi reali. Il prezzo è che la garanzia ora è approssimata: è un limite, non una disuguaglianza.
:::

::: example ex:clt-monte-carlo (Barre d'errore per il metodo di Monte Carlo)
Nell'@alg:monte-carlo per $\pi$, ogni campione $Y = 4 \cdot \mathbf{1}\{U^2 + V^2 \le 1\}$ ha deviazione standard $\sigma = 4\sqrt{\frac\pi4(1 - \frac\pi4)} \approx 1.642$. Per un errore al massimo di $0.01$ con probabilità di circa il 95%, serve $1.96 \cdot \frac{1.642}{\sqrt n} \le 0.01$, quindi $n \approx 103{,}600$. La disuguaglianza di Hoeffding, che sa solo che $Y$ sta in $[0, 4]$, richiede $295{,}111$ punti. In pratica $\sigma$ è sconosciuta, e il programma scrive la stima $\pm 1.96$ errori standard. L'ultima colonna della tabella nella @sec:lln-monte-carlo è quell'errore standard.
:::

::: pitfall pit:clt-approximate-coverage (Il livello è solo approssimato)
L'intervallo @eq:clt-interval non contiene $\mu$ con probabilità $0.95$ per un $n$ fissato. Per campioni piccoli da una legge asimmetrica non lo contiene molto più spesso, come mostra il test di `Coverage`. Per una coda pesante, il campione potrebbe non contenere nessun valore grande, e allora $s_n$ è molto più piccola di $\sigma$. Con varianza infinita l'intervallo non ha significato. Inoltre, il teorema richiede osservazioni indipendenti: se i dati sono positivamente correlati, l'errore reale è maggiore di $\frac{s_n}{\sqrt n}$ e l'intervallo è troppo corto.
:::

::: check chk:clt-uses
1. Approssima la probabilità di al massimo 40 teste in 100 lanci di una moneta equilibrata, con e senza la correzione di continuità.
2. Un campione di 400 misurazioni ha media $12.3$ e deviazione standard $2.0$. Trova un intervallo di confidenza al 95% per la media vera.
3. Quante persone deve interrogare un sondaggio per un errore al massimo di 1 punto percentuale con probabilità di circa il 95%?
:::
