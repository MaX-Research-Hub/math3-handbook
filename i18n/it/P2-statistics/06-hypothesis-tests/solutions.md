---
title: Soluzioni
source: content/P2-statistics/06-hypothesis-tests/solutions.md
source_hash: "a740d6d9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hyt-logic
1. $P_0(T \ge 3) = \frac{17}{70} = 0.243$. Solo la regione $\{4\}$, di ampiezza $\frac{1}{70} = 0.014$, è inferiore a 0.05.
2. $\sqrt{25} \cdot \frac12 = 2.5$, quindi la potenza è $\Phi(2.5 - 1.645) = \Phi(0.855) = 0.804$.
3. $n \ge \bigl(\frac{2.326 + 1.282}{0.5}\bigr)^2 = 52.1$, quindi 53 osservazioni.
:::

::: answer chk:hyt-p-values
1. $p = \sum_{k=9}^{30} \binom{30}{k} (\frac16)^k (\frac56)^{30-k} = 0.0506$. Usa la coda superiore.
2. $p(2.1) = 1 - \Phi(2.1) = 0.0179$. Con $z_u = \Phi^{-1}(1 - u)$, $P(p(T) \le u) = P(T \ge z_u) = 1 - \Phi(z_u - 1) = \Phi(1 - z_u)$ per $0 < u < 1$.
3. I valori p sono indipendenti e uniformi, quindi la probabilità è $1 - 0.95^{10} = 0.401$.
:::

::: answer chk:hyt-neyman-pearson
1. $L(x) = 2x$ è crescente, quindi il test migliore rifiuta quando $x > 0.95$, con potenza $1 - 0.95^2 = 0.0975$.
2. L'ampiezza è $P_{1/2}(X \ge 9) = 0.0107$ e la potenza è $P_{0.8}(X \ge 9) = 0.3758$.
3. L'ultimo passaggio limita dal basso $k\,(\alpha - E_0 \phi)$ con 0. Usa $\alpha - E_0 \phi \ge 0$ e richiede $k \ge 0$.
:::

::: answer chk:hyt-ump
1. Per $\lambda < \lambda'$ il rapporto è $(\frac{\lambda'}{\lambda})^n e^{(\lambda' - \lambda) T}$, crescente in $T$. Il test UMP rifiuta quando $\sum_i x_i < \frac12 \chi^2_{2n, 1 - \alpha}$, poiché $2\sum_i X_i \sim \chi^2(2n)$ sotto $\lambda = 1$.
2. No. Il rapporto $\frac{1 + x^2}{1 + (x - 1)^2}$ vale $\frac12$ in $x = 0$, 2 in $x = 1$ e tende a 1 al crescere di $x$.
3. $P_{0.8}(T \ge 15) = 0.0173$, che rifiuta al livello del 5%.
:::

::: answer chk:hyt-t-tests
1. $t = \frac{\sqrt 9 (996 - 1000)}{6} = -2$ e $|t| < 2.306$. Il test non rifiuta $\mu = 1000$.
2. Il test per dati accoppiati ha $10 - 1 = 9$ gradi di libertà, il test con varianze combinate $10 + 10 - 2 = 18$.
3. La potenza in $d$ è $P(|Z + \delta| > c\sqrt{V/k})$ e $|Z - \delta| = |-Z + \delta|$ ha la stessa legge, poiché $-Z$ ha la legge di $Z$.
:::

::: answer chk:hyt-likelihood-ratio
1. $-2 \ln \Lambda = 2\Bigl(x \ln \frac{x}{n p_0} + (n - x) \ln \frac{n - x}{n (1 - p_0)}\Bigr)$, con $0 \ln 0 = 0$.
2. L'ipotesi nulla impone tre vincoli, quindi $r = 3$.
3. $\Lambda_n^{1/5} = \bigl(1 + \frac{2.262^2}{9}\bigr)^{-1} = 0.638$, quindi $\Lambda_n = 0.638^5 = 0.105$.
:::

::: answer chk:hyt-chi-squared
1. $6 - 1 - 2 = 3$.
2. $\sum_j E_{ij} = \frac{R_i}{n} \sum_j C_j = \frac{R_i}{n} \cdot n = R_i$.
3. Per la parte 2, ogni riga e ogni colonna di $O_{ij} - E_{ij}$ ha somma 0, quindi $O_{11} - E_{11} = -(O_{12} - E_{12}) = -(O_{21} - E_{21}) = O_{22} - E_{22}$.
:::

::: answer chk:hyt-duality
1. Rifiuta ogni $\mu_0 < 2.1$ e ogni $\mu_0 > 3.4$.
2. Le soglie sono 0.0125, 0.0167, 0.025 e 0.05. Holm rifiuta le prime tre e la correzione di Bonferroni una sola.
3. La maggiorazione dell'unione vale per eventi qualsiasi e usa solo la legge di ogni valore p.
:::

## Esercizi

::: solution exr:hyt-t-data
$t = \frac{\sqrt{10}\,(17.58 - 18)}{\sqrt{1.753}} = -1.003$ e $|t| < 2.262$, quindi il test non rifiuta. Poiché $|t| < t_{9, 0.10} = 1.383$, il valore p bilaterale è superiore a 0.2; è 0.342. Non dimostra che la media è 18 (@pit:hyt-accept).
:::

::: solution exr:hyt-binomial-p
$p = P_{1/2}(X \le 8) = \sum_{k=0}^{8} \binom{20}{k} 2^{-20} = 0.252$. Il valore p bilaterale è $2 \cdot 0.252 = 0.503$. I dati sono coerenti con $p = \frac12$.
:::

::: solution exr:hyt-size-region
1. $P(X = 5) = \frac1{32} = 0.031$ e $P(X \ge 4) = \frac{6}{32} = 0.1875$.
2. $0.8^5 = 0.328$ e $0.8^5 + 5 \cdot 0.8^4 \cdot 0.2 = 0.737$.
3. Le ampiezze $P(X \ge c)$ sono $1, \frac{31}{32}, \frac{26}{32}, \frac{16}{32}, \frac{6}{32}, \frac{1}{32}$ e 0. Nessun test ha ampiezza 0.05.
:::

::: solution exr:hyt-exponential-np
1. Con $s = \sum_i x_i$, $L = \frac{2^5 e^{-2s}}{e^{-s}} = 32 e^{-s}$, decrescente in $s$. Il test migliore rifiuta quando $s < c$. Sotto $\lambda = 1$, $2S \sim \chi^2(10)$, quindi $P(2S < 3.940) = 0.05$ e $c = 1.970$.
2. Sotto $\lambda = 2$, $4S \sim \chi^2(10)$, quindi la potenza è $P(\chi^2(10) < 7.880) = 0.359$.
3. Il test non dipende dall'alternativa $\lambda = 2$ e la famiglia ha un rapporto di verosimiglianza monotono in $-S$. Si applica il @thm:hyt-karlin-rubin.
:::

::: solution exr:hyt-z-power
1. $n \ge \bigl(\frac{1.645 + 0.842}{0.3}\bigr)^2 = 68.7$, quindi 69.
2. $n \ge \bigl(\frac{1.960 + 0.842}{0.3}\bigr)^2 = 87.2$, quindi 88.
3. $\beta(d) = \Phi\bigl(\sqrt n\,(d - \frac{z_\alpha}{\sqrt n})\bigr)$ è la funzione di ripartizione di $\mathcal N(\frac{z_\alpha}{\sqrt n}, \frac1n)$. La sua mediana è $\frac{z_\alpha}{\sqrt n}$, dove la potenza è $\frac12$.
:::

::: solution exr:hyt-die
Ogni $E_i = 10$, quindi $X^2 = \frac{25 + 4 + 1 + 4 + 0 + 100}{10} = 13.4 > 11.070$. Il test rifiuta che il dado sia equilibrato, con valore p 0.020. La faccia 6 contribuisce per 10 su 13.4.
:::

::: solution exr:hyt-two-by-two
1. Con $E_{11} = \frac{(a + b)(a + c)}{n}$, $a - E_{11} = \frac{a(a + b + c + d) - (a + b)(a + c)}{n} = \frac{ad - bc}{n}$. Per il @chk:hyt-chi-squared tutte e quattro le differenze hanno valore assoluto $\frac{|ad - bc|}{n}$. Quindi $X^2 = \frac{(ad - bc)^2}{n^2} \sum_{ij} \frac{1}{E_{ij}}$. I quattro termini $\frac{n}{R_i C_j}$ danno $\frac{n \cdot n \cdot n}{(a + b)(c + d)(a + c)(b + d)}$, poiché $\sum_i \frac{1}{R_i} = \frac{n}{R_1 R_2}$ e analogamente per le colonne.
2. $a = 30$, $b = 20$, $c = 15$, $d = 35$: $ad - bc = 750$ e $X^2 = \frac{100 \cdot 750^2}{50 \cdot 50 \cdot 45 \cdot 55} = 9.09 > 6.635$. Il test rifiuta l'indipendenza all'1%, con $p = 0.0026$.
:::

::: solution exr:hyt-sleep-paired
1. $t = \frac{\sqrt{10}\,(1.58 - 1)}{1.230} = 1.491 < 1.833$. Il test non rifiuta; il valore p unilaterale è 0.085. I dati mostrano un guadagno, ma non che superi un'ora.
2. $t_W = \frac{2.33 - 0.75}{\sqrt{(3.201 + 4.009)/10}} = 1.861$, con $\nu = 17.8$ e $p = 0.079$, contro 0.0028 del test per dati accoppiati. Le due colonne sono fortemente correlate, poiché un paziente che dorme bene con un farmaco dorme bene anche con l'altro. Il test di Welch considera la variazione tra i pazienti come rumore, mentre l'accoppiamento l'elimina.
:::

::: solution exr:hyt-t-power-compute
1. `TPower` dà potenza 0.782 con $n = 32$, 0.795 con $n = 33$ e 0.808 con $n = 34$, quindi $n = 34$. La formula z dà $\bigl(\frac{1.960 + 0.842}{0.5}\bigr)^2 = 31.4$, quindi 32: ignora il costo della stima di $\sigma$.
2. La potenza simulata ha errore standard $\sqrt{0.8 \cdot 0.2 / 20000} = 0.0028$, quindi i due valori dovrebbero coincidere entro circa 0.006.
3. Per $d = 0.2$, $n = 199$; per $d = 0.8$, $n = 15$. Su scale logaritmiche i punti si dispongono vicino a una retta di pendenza $-2$: $n$ è poco superiore a $\frac{7.85}{d^2}$, la formula z, e la differenza è più rilevante per $d$ grandi.
:::

::: solution exr:hyt-prove-np
1. Il test $\phi \equiv \alpha$ ha ampiezza $\alpha$ e potenza $\alpha$. Poiché $\phi^*$ è il test migliore, $E_1 \phi^* \ge \alpha$.
2. Se $E_1 \phi^* = \alpha$, allora anche $\phi \equiv \alpha$ è un test migliore. Il ragionamento della dimostrazione della @prop:hyt-no-two-sided-ump mostra che ogni test migliore vale 1 dove $f_1 > k f_0$ e 0 dove $f_1 < k f_0$, quasi ovunque. Poiché $\phi \equiv \alpha$ non assume nessuno dei due valori, $f_1 = k f_0$ quasi ovunque. Integrando ottieni $k = 1$, quindi $f_1 = f_0$ quasi ovunque.
3. Su uno spazio campionario numerabile, $E_1 \phi^* - E_1 \phi - k(E_0 \phi^* - E_0 \phi) = \sum_x (\phi^*(x) - \phi(x))(f_1(x) - k f_0(x))$ e ogni termine è almeno 0 per il ragionamento sul segno usato nella dimostrazione.
:::

::: solution exr:hyt-prove-p-uniform
1. Sia $F$ la funzione di ripartizione di $T$ sotto $H_0$. Allora $p = P_0(T \ge t) = 1 - F(t)$, poiché $P_0(T = t) = 0$. Per il @thm:quantile-transform, $F(T)$ è uniforme su $[0, 1]$, quindi anche $1 - F(T)$ è uniforme.
2. Per $U$ uniforme, $P(-2 \ln U > x) = P(U < e^{-x/2}) = e^{-x/2}$, la legge $\chi^2(2)$. Una somma di $k$ variabili indipendenti $\chi^2(2)$ ha legge $\chi^2(2k)$ (@prop:sdist-chi-squared-additive).
3. $-2(\ln 0.08 + \ln 0.11 + \ln 0.06) = 15.09 > 12.592$, quindi il test combinato rifiuta, con $p = 0.020$, benché nessun studio rifiuti da solo.
:::

::: solution exr:hyt-t-lrt
Sia $N = m + n$. Con medie fissate, il miglior $\sigma^2$ è la media dei quadrati degli scarti e il massimo della verosimiglianza è il prodotto di una costante e $(\hat\sigma^2)^{-N/2}$. Su tutto $\Theta$, $N \hat\sigma^2 = \sum_i (x_i - \bar x)^2 + \sum_j (y_j - \bar y)^2 = (N - 2) s_p^2$. Sotto $H_0$ la media comune è $\bar z = \frac{m \bar x + n \bar y}{N}$ e
$$ N \hat\sigma_0^2 = (N - 2) s_p^2 + m(\bar x - \bar z)^2 + n(\bar y - \bar z)^2 = (N - 2) s_p^2 + \frac{mn}{N}(\bar x - \bar y)^2 . $$
Quindi $\Lambda^{-2/N} = \frac{\hat\sigma_0^2}{\hat\sigma^2} = 1 + \frac{mn (\bar x - \bar y)^2}{N (N - 2) s_p^2} = 1 + \frac{T^2}{N - 2}$, poiché $\frac{mn}{N} = (\frac1m + \frac1n)^{-1}$.
:::

::: solution exr:hyt-prove-holm
1. Holm rifiuta $H_{(j)}$ esattamente quando $p_{(i)} \le \frac{\alpha}{m - i + 1}$ per ogni $i \le j$, cioè quando $(m - i + 1) p_{(i)} \le \alpha$ per ogni $i \le j$. Con $\alpha < 1$, questo equivale a $\tilde p_{(j)} \le \alpha$.
2. I prodotti $(m - i + 1) p_{(i)}$ sono 0.010, 0.036, 0.048, 0.063, 0.120, 0.205, 0.48, 0.81, 0.96 e 0.81. I loro massimi crescenti sono 0.010, 0.036, 0.048, 0.063, 0.120, 0.205, 0.48, 0.81, 0.96 e 0.96. Tre sono al massimo 0.05.
3. Sia $j$ la posizione del più piccolo valore p tra le ipotesi nulle vere. Se qualche ipotesi nulla vera viene rifiutata, allora $H_{(j)}$ viene rifiutata, quindi $(m - j + 1) p_{(j)} \le \alpha$. Poiché $m - j + 1 \ge m_0$, questo dà $p_{(j)} \le \frac{\alpha}{m_0}$, un evento di probabilità al massimo $\alpha$ per la maggiorazione dell'unione.
:::

::: solution exr:hyt-uniform-ump
1. Sia $c = (1 - \alpha)^{1/n}$. Per $\theta \ge c$, $\beta(\theta) = P_\theta(\max_i X_i > c) = 1 - (\frac{c}{\theta})^n$, e $\beta(\theta) = 0$ per $\theta < c$. È crescente, quindi l'ampiezza è $\beta(1) = 1 - c^n = \alpha$.
2. Fissa $\theta_1 > 1$ e sia $\psi$ un test di livello $\alpha$. Su $\{\max_i x_i \le 1\}$ la densità sotto $\theta_1$ è $\theta_1^{-n}$ e sotto $\theta = 1$ è 1. Quindi $E_{\theta_1}[\psi \mathbf 1\{\max \le 1\}] = \theta_1^{-n} E_1 \psi \le \theta_1^{-n} \alpha$. Su $\{\max_i x_i > 1\}$, $\psi \le 1$ e quell'insieme ha probabilità $1 - \theta_1^{-n}$. Quindi $E_{\theta_1} \psi \le 1 - \theta_1^{-n}(1 - \alpha) = \beta(\theta_1)$.
3. $c = 0.95^{0.1} = 0.99488$ e $\beta(1.2) = 1 - \frac{0.95}{1.2^{10}} = 0.847$.
:::

::: hint exr:hyt-neyman-pearson-1933
Gli errori appaiono all'inizio dell'articolo, come errori di prima e di seconda specie, e il risultato principale sceglie la regione con il rapporto delle due verosimiglianze. Confronta la loro condizione con la parte 2 del @thm:hyt-neyman-pearson.
:::

::: hint exr:hyt-pearson-1900
La statistica di Pearson è la $X^2$ della @def:sim-chi-squared. Per ogni esempio, conta le celle e i parametri stimati dai dati e confronta $k - 1$ con $k - 1 - d$.
:::

::: hint exr:hyt-holm-1979
La dimostrazione di Holm si basa sulla disuguaglianza di Boole, come la dimostrazione della @prop:hyt-holm. Per la forma pesata, segui la stessa dimostrazione con l'evento che $p_i > \alpha w_i / W_0$ per ogni ipotesi nulla vera $i$, dove $W_0$ è il peso totale delle ipotesi nulle vere.
:::
