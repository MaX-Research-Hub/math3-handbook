---
title: Esercizi
source: content/P1-probability/04-expectation/exercises.md
source_hash: "4f2b0f7a"
translator: agent
reviewed_by: ""
---

::: exercise exr:exp-means-variances {level=1}
Trova la media e la varianza di ogni variabile aleatoria.

1. $X$ uniforme su $\{1, 2, \ldots, n\}$.
2. $X$ con densità $3x^2$ su $[0, 1]$.
3. $X$ con $\mathbb{P}(X = -1) = \mathbb{P}(X = 1) = \frac14$ e $\mathbb{P}(X = 0) = \frac12$.
:::

::: exercise exr:exp-lotus-compute {level=1}
Sia $X$ uniforme su $[0, 2]$. Usa il @thm:lotus per trovare $\mathbb{E}[X^3]$, $\mathbb{E}[e^X]$ e $\mathbb{E}\big[\frac{1}{1 + X}\big]$. Confronta ognuno con la funzione di $\mathbb{E}[X] = 1$.
:::

::: exercise exr:exp-indicators {level=1}
Siano $A$ e $B$ eventi.

1. Dimostra che $\mathbb{E}[\mathbf{1}_A^k] = \mathbb{P}(A)$ per ogni $k \ge 1$.
2. Per quale valore di $\mathbb{P}(A)$ la $\operatorname{Var}(\mathbf{1}_A)$ è massima?
3. Dimostra che $\mathbf{1}_A \mathbf{1}_B = \mathbf{1}_{A \cap B}$ e $\mathbf{1}_{A \cup B} = \mathbf{1}_A + \mathbf{1}_B - \mathbf{1}_{A \cap B}$. Passa ai valori attesi e confronta con il @thm:probability-properties.
:::

::: exercise exr:exp-markov-chebyshev {level=1}
Il numero $X \ge 0$ di clienti in un negozio in un'ora ha media 5.

1. Maggiora $\mathbb{P}(X \ge 20)$ con la disuguaglianza di Markov.
2. Supponi ora anche che $\operatorname{Var}(X) = 4$. Maggiora $\mathbb{P}(X \ge 20)$ con la disuguaglianza di Chebyshev.
3. Trova una minorazione per $\mathbb{P}(1 < X < 9)$.
:::

::: exercise exr:exp-geometric-tail {level=2}
Sia $N$ il numero di lanci fino alla prima testa di una moneta con probabilità di testa $q \in (0, 1]$.

1. Trova $\mathbb{P}(N \ge n)$ e usa la @prop:tail-formula per trovare $\mathbb{E}[N]$.
2. Per un intero $m \ge 1$, trova $\mathbb{E}[\min(N, m)]$ con la formula della coda.
3. Un giocatore lancia fino alla prima testa, ma al massimo $m$ volte. Quanto deve essere grande $m$ perché il numero medio di lanci sia almeno il $99\%$ di $\mathbb{E}[N]$ quando $q = \frac12$?
:::

::: exercise exr:exp-affine-variance {level=2}
1. Dimostra $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$ dalla @def:variance, senza usare la formula $\mathbb{E}[X^2] - \mathbb{E}[X]^2$.
2. Un punteggio $X$ ha media 50 e deviazione standard 10. Trova numeri $a > 0$ e $b$ tali che $aX + b$ abbia media 100 e deviazione standard 15.
3. Sia $\sigma_X > 0$. Dimostra che $Z = (X - \mu)/\sigma_X$ ha media 0 e varianza 1.
:::

::: exercise exr:exp-empty-boxes {level=2}
Metti $n$ palline in $n$ scatole, ogni pallina in una scatola scelta a caso con probabilità uniforme, in modo indipendente dalle altre.

1. Usa le indicatrici per mostrare che il numero atteso di scatole vuote è $n (1 - \frac1n)^n$.
2. Dimostra che questo numero diviso per $n$ tende a $\frac1e$.
3. Trova il numero atteso di scatole con esattamente una pallina.
:::

::: exercise exr:exp-best-constant {level=2}
Sia $\mathbb{E}[X^2] < \infty$ e $\mu = \mathbb{E}[X]$.

1. Dimostra che $\mathbb{E}[(X - c)^2] = \operatorname{Var}(X) + (\mu - c)^2$ per ogni numero $c$.
2. Concludi che la media è la costante che approssima meglio $X$ nel senso dell'errore quadratico medio.
3. Per $X$ uniforme su $\{0, 1, 5\}$, confronta l'errore quadratico medio della previsione $\mu$ con quello della mediana 1.
:::

::: exercise exr:exp-exponential-moments {level=2}
Sia $X$ esponenziale con parametro $\lambda > 0$. Dimostra per induzione su $k$, con integrazione per parti, che $\mathbb{E}[X^k] = \frac{k!}{\lambda^k}$ per $k = 0, 1, 2, \ldots$. Poi trova il terzo momento centrale $\mathbb{E}[(X - \frac1\lambda)^3]$.
:::

::: exercise exr:exp-running-means {level=2 compute=true}
Questo esercizio usa il pacchetto `examples/P1/runningmean`.

1. Sia $U$ uniforme in $(0, 1)$. Dimostra che $\tan(\pi(U - \frac12))$ ha funzione di ripartizione $\frac12 + \frac1\pi \arctan x$, quindi ha legge di Cauchy.
2. Scrivi un programma che calcoli le medie mobili di $10^6$ campioni di Cauchy e di $10^6$ campioni normali standard. Stampa i valori per $n = 10, 100, \ldots, 10^6$ e confronta con la tabella della @sec:exp-densities.
3. Fai 400 prove di 1000 campioni e conta le prove in cui la media finale cade fuori da $[-1, 1]$, per tutte e due le leggi. Spiega i conteggi.
:::

::: exercise exr:exp-lean-chebyshev {level=2 lean=true}
In Mathlib, il valore atteso di `X` rispetto alla misura `P` è l'integrale `P[X]`, e `variance X P` è la varianza. La condizione `MemLp X 2 P` afferma che $\mathbb{E}[X^2] < \infty$. La disuguaglianza di Chebyshev è il teorema `ProbabilityTheory.meas_ge_le_variance_div_sq`. Completa la dimostrazione.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : Ω → ℝ) (hX : MemLp X 2 P) (t : ℝ) (ht : 0 < t) :
    P {ω | t ≤ |X ω - P[X]|} ≤ ENNReal.ofReal (variance X P / t ^ 2) := by
  sorry
```
:::

::: lean exr:exp-lean-chebyshev
:::

::: exercise exr:exp-jensen-cases {level=3}
Dimostra il @thm:jensen senza la @def:expectation-general, nei due casi di questo capitolo.

1. Sia $X$ discreta con valori in un intervallo aperto $I$, e sia $\varphi$ convessa su $I$, con $\sum |x| \, p_X(x) < \infty$ e $\sum |\varphi(x)| \, p_X(x) < \infty$. Dimostra $\varphi(\mathbb{E}[X]) \le \mathbb{E}[\varphi(X)]$ usando solo somme.
2. Fai lo stesso per $X$ con densità, usando solo integrali.
3. Sia $\varphi$ strettamente convessa. Dimostra che l'uguaglianza vale solo quando $\mathbb{P}(X = \mathbb{E}[X]) = 1$.
:::

::: exercise exr:exp-cauchy-no-mean {level=3}
Sia $f(x) = \frac{1}{\pi(1 + x^2)}$ la densità di Cauchy.

1. Dimostra che $\int_{-b}^{b} x f(x) \, dx = 0$ per ogni $b > 0$.
2. Dimostra che $\int_{-b}^{2b} x f(x) \, dx \to \frac{\ln 2}{\pi}$ per $b \to \infty$.
3. Per ogni numero $L$, trova un modo di far tendere gli estremi all'infinito in modo che gli integrali tendano a $L$. Spiega perché questo dimostra che la legge di Cauchy non ha valore atteso.
4. Dimostra che $\mathbb{E}[|X|^r] < \infty$ per $0 < r < 1$.
:::

::: exercise exr:exp-lyapunov {level=3}
Siano $0 < r < s$ e $\mathbb{E}[|X|^s] < \infty$. Usa il @thm:jensen con $\varphi(y) = y^{s/r}$ su $(0, \infty)$ per dimostrare
$$ \big(\mathbb{E}[|X|^r]\big)^{1/r} \le \big(\mathbb{E}[|X|^s]\big)^{1/s} . $$
Fai attenzione al caso $\mathbb{P}(X = 0) > 0$. Confronta con la @prop:exp-lower-moments.
:::

::: exercise exr:exp-tail-moments {level=3}
1. Sia $N$ a valori in $\{0, 1, 2, \ldots\}$. Dimostra che $\mathbb{E}[N^2] = \sum_{n \ge 1} (2n - 1) \, \mathbb{P}(N \ge n)$.
2. Sia $X \ge 0$ con densità continua a tratti. Dimostra che $\mathbb{E}[X^k] = \int_0^\infty k x^{k-1} \, \mathbb{P}(X > x) \, dx$ per $k \ge 1$.
3. Usa la parte 1 per trovare la varianza della prima testa $N$ di una moneta con probabilità di testa $q$.
:::

::: exercise exr:exp-st-petersburg {level=4 source=feller1945}
Nel gioco di San Pietroburgo della @sec:exp-tail, il premio di una partita è $Y = 2^N$ [@bernoulli1738]. Sia $S_n$ il premio totale di $n$ partite indipendenti. William Feller dimostrò nel 1945 che $\frac{S_n}{n \log_2 n} \to 1$ in probabilità: per ogni $\varepsilon > 0$, $\mathbb{P}\big(\big|\frac{S_n}{n \log_2 n} - 1\big| > \varepsilon\big) \to 0$.

1. Sia $b_n = n \log_2 n$, e taglia ogni pagamento a $b_n$: $Y' = Y$ quando $Y \le b_n$, e $Y' = 0$ altrimenti. Dimostra che la probabilità che qualcuno degli $n$ pagamenti superi $b_n$ tende a 0.
2. Dimostra che $\mathbb{E}[Y'] = \log_2 b_n + O(1)$ e $\operatorname{Var}(Y') \le \mathbb{E}[Y'^2] \le 2 b_n$.
3. Usa la disuguaglianza di Chebyshev per la somma $S_n'$ dei pagamenti troncati, con il fatto (Capitolo 7) che le varianze di variabili indipendenti si sommano, per completare la dimostrazione.
4. Che cosa dice il risultato su un prezzo equo per ogni partita quando giochi $n$ partite?
:::

## Parliamone

- Spiega a qualcuno perché una media di 3.5 ha senso per un dado che non mostra mai 3.5. Usa l'immagine della bilancia della @fig:exp-balance.
- Discuti con un compagno: pagheresti 20 euro per giocare una volta al gioco di San Pietroburgo? E 20 euro per partita per un milione di partite? Confronta le tue risposte con le tre risposte della @sec:exp-tail.
- Spiega a qualcuno che non conosce la probabilità la differenza tra «il reddito medio» e «un reddito tipico». Quale dei due si muove di più quando un miliardario si trasferisce in una città?
- Cerca nelle notizie una quantità di cui si riporta solo la media. Che cosa ti servirebbe sapere sulla sua dispersione? Usa la disuguaglianza di Chebyshev per spiegare che cosa ti dice la media senza altri dati.
- Piccolo progetto: raccogli 100 tempi di attesa (per un autobus, un ascensore o una pagina web). Calcola la media mobile e la deviazione standard, disegna la media mobile in funzione di $n$ e mostra se si stabilizza.
