---
title: Soluzioni
source: content/P2-statistics/01-descriptive-statistics/solutions.md
source_hash: "2fa9f575"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:desc-samples
1. Solo approssimativamente. Gli allievi non sono stati estratti a caso: hanno la stessa età e frequentano la stessa scuola. Se prendiamo $F$ come la legge delle altezze degli allievi di quella età nella regione, il modello è una prima ipotesi ragionevole. Le sue barre d'errore saranno troppo corte se la classe differisce dalla regione.
2. No. Senza reinserimento la stessa carta non può uscire due volte, quindi le estrazioni sono dipendenti. Ogni singola estrazione ha comunque la stessa legge, uniforme sulle 52 carte. Con reinserimento i 5 valori sono un campione i.i.d. da questa legge.
3. È la media degli indicatori $\mathbf{1}\{X_i = 0\}$, che vale $F_{200}(0)$. Il suo valore è $\frac{109}{200} = 0.545$.
:::

::: answer chk:desc-summaries
1. La somma è 53, quindi la media è $\frac{53}{7} \approx 7.571$. La mediana è il quarto valore, 4. Per $\alpha = 0.2$, $g = \lfloor 1.4 \rfloor = 1$, quindi eliminiamo 2 e 30 e otteniamo $\frac{3 + 3 + 4 + 5 + 6}{5} = 4.2$.
2. I quadrati degli scarti da 7.571 danno una somma di 597.71, quindi $s^2 = \frac{597.71}{6} \approx 99.62$. Le distanze dalla mediana 4 sono 2, 1, 1, 0, 1, 2, 26, con mediana 1. Quindi la MAD è 1.
3. Ogni valore $x_i + b$ si sposta di $b$, e l'ordine non cambia. Quindi i valori ordinati, la mediana e ogni parte troncata si spostano di $b$, e così pure le loro medie. Le deviazioni $x_i - \bar{x}$ e $x_i - m$ non cambiano, quindi $s^2$ e la MAD non cambiano.
:::

::: answer chk:desc-order
1. $\mathbb{P}(X_{(3)} \le \frac12) = (\frac12)^3 = \frac18$. L'evento $X_{(2)} \le \frac12$ significa che almeno due dei tre valori sono al più $\frac12$, quindi la sua probabilità è $\frac38 + \frac18 = \frac12$.
2. I dati ordinati sono 1, 2, 3, 4, 5. Per definizione, $\lceil 5 \cdot 0.2 \rceil = 1$ dà 1, e $\lceil 4.5 \rceil = 5$ dà 5. Con la regola lineare, $h = 4 \cdot 0.2 = 0.8$ dà 1.8, e $h = 3.6$ dà 4.6.
3. I cinque numeri sono 2, 3, 4, 6, 30. Lo scarto interquartile è 3, quindi le barriere sono $3 - 4.5 = -1.5$ e $6 + 4.5 = 10.5$. Solo 30 è esterno.
:::

::: answer chk:desc-ecdf
1. $F_5(0) = 0$, $F_5(1) = \frac25$, $F_5(3.5) = \frac35$ e $F_5(5) = 1$.
2. $400 F_{400}(2)$ è binomiale con parametri 400 e 0.3. Quindi $F_{400}(2)$ ha media 0.3 e deviazione standard $\sqrt{0.3 \cdot 0.7 / 400} \approx 0.0229$.
3. Gli indicatori $\mathbf{1}\{X_i > x\}$ sono i.i.d. con media $1 - F(x)$, quindi la legge forte si applica a essi. Oppure: $1 - F_n(x) \to 1 - F(x)$ segue dal @thm:desc-ecdf-pointwise.
:::

::: answer chk:desc-glivenko
1. $\ln \frac{2}{0.1} = \ln 20 \approx 2.996$. Per $n = 50$ la semiampiezza è $\sqrt{2.996 / 100} \approx 0.173$, e per $n = 5000$ è $0.0173$.
2. Serve $\frac{\ln 200}{2n} \le 0.0025$, cioè $n \ge 1060$.
3. $F$ può avere un salto in $t_j$. Per $x$ compreso tra $t_{j-1}$ e $t_j$ la dimostrazione limita $F_n(x)$ con $F_n(t_j^-)$, e $F_n(t_j)$ può essere maggiore di un salto intero. I valori nei punti della griglia non possono rilevare questo.
:::

::: answer chk:desc-density
1. L'altezza è $\frac{40}{500 \cdot 0.2} = 0.4$.
2. $\min(2, \frac{2.7}{1.34}) = 2$, quindi $h = 0.9 \cdot 2 \cdot 1000^{-1/5} \approx 0.452$.
3. Ogni gobba è una densità normale con area 1, moltiplicata per $\frac{1}{10}$. Dieci gobbe di area $\frac{1}{10}$ danno area 1.
:::

::: answer chk:desc-qq
1. L'intercetta stima la media, e la pendenza stima la deviazione standard. Quindi la media è circa 3 e la deviazione standard è circa 2.
2. I quadrati sono almeno 0 e hanno una lunga coda a destra. I punti iniziano piatti a sinistra e si incurvano verso l'alto a destra, una curva convessa.
3. Le posizioni sono 0.125, 0.375, 0.625, 0.875. I quantili normali sono $-1.150$, $-0.319$, $0.319$, $1.150$.
:::

::: answer chk:desc-bivariate
1. $\bar{x} = \bar{y} = 2.5$. I prodotti delle deviazioni sono $0.75$ ognuno, quindi $s_{xy} = \frac{3}{3} = 1$. Tutte e due le varianze sono $\frac53$, quindi $r = \frac{1}{5/3} = 0.6$.
2. $s_{xy}$ viene moltiplicato per $b$, e $s_y$ per $\lvert b \rvert$. Quindi $r$ cambia segno ma mantiene il valore assoluto.
3. Sviluppa il quadrato: $\bigl( (x_i - \bar{x}) - (y_i - \bar{y}) \bigr)^2 = (x_i - \bar{x})^2 + (y_i - \bar{y})^2 - 2 (x_i - \bar{x})(y_i - \bar{y})$. Somma su $i$ e dividi per $n - 1$.
:::

## Esercizi

::: solution exr:desc-apples
I pesi ordinati sono 148, 149, 152, 155, 158, 160, 163, 171. La somma è 1256, quindi la media è 157 g. La mediana è $\frac{155 + 158}{2} = 156.5$ g.

Gli scarti da 157 sono $-9, -8, -5, -2, 1, 3, 6, 14$, e la somma dei loro quadrati è 416. Quindi $s^2 = \frac{416}{7} \approx 59.43$ g² e $s \approx 7.71$ g.

La metà inferiore 148, 149, 152, 155 ha mediana $Q_1 = 150.5$ g. La metà superiore 158, 160, 163, 171 ha mediana $Q_3 = 161.5$ g. Lo scarto interquartile è 11 g.
:::

::: solution exr:desc-sleep-box
Le differenze di sonno sono i cinque numeri 0.0, 1.0, 1.3, 1.8, 4.6. Lo scarto interquartile è 0.8, quindi le barriere sono $1.0 - 1.2 = -0.2$ e $1.8 + 1.2 = 3.0$. Il baffo inferiore termina a 0.0 e quello superiore a 2.4. Il valore 4.6 è rappresentato come punto singolo.

La prima colonna, ordinata, è $-1.6, -1.2, -0.2, -0.1, 0.0, 0.7, 0.8, 2.0, 3.4, 3.7$. I suoi cinque numeri sono $-1.6$, $-0.2$, 0.35, 2.0, 3.7. Lo scarto interquartile è 2.2, quindi le barriere sono $-3.5$ e 5.3, e nessun valore è esterno. I baffi terminano a $-1.6$ e 3.7.

La scatola della colonna è quasi tre volte più larga della scatola delle differenze. I pazienti differiscono molto tra loro, e la differenza elimina questa parte della dispersione.
:::

::: solution exr:desc-horse-ecdf
Ci sono 109 zeri, 174 valori al più 1, 196 al più 2 e 199 al più 3. Quindi $F_{200}(0) = 0.545$, $F_{200}(1.5) = 0.87$ e $F_{200}(3) = 0.995$.

Il quantile di ordine $p$ è $x_{(\lceil 200p \rceil)}$. Per $p = 0.5$ è $x_{(100)} = 0$, poiché ci sono 109 zeri. Per $p = 0.9$ è $x_{(180)} = 2$, poiché $174 < 180 \le 196$. Per $p = 0.99$ è $x_{(198)} = 3$, poiché $196 < 198 \le 199$.
:::

::: solution exr:desc-median-pairs
1. Per la disuguaglianza triangolare, $\lvert a - c \rvert + \lvert c - b \rvert \ge \lvert a - b \rvert = b - a$. Se $a \le c \le b$, il primo membro è $(c - a) + (b - c) = b - a$. Se $c < a$, è $(a - c) + (b - c) = b - a + 2(a - c) > b - a$, e il caso $c > b$ è analogo.
2. Sia $m = \lfloor \frac{n}{2} \rfloor$. Per ogni $k \le m$, la parte 1 dà $\lvert x_{(k)} - c \rvert + \lvert x_{(n+1-k)} - c \rvert \ge x_{(n+1-k)} - x_{(k)}$. Se $n$ è dispari, il termine centrale $\lvert x_{(m+1)} - c \rvert$ è almeno 0. Somma:
$$ \sum_i \lvert x_i - c \rvert \ge \sum_{k=1}^{m} \bigl( x_{(n+1-k)} - x_{(k)} \bigr) . $$
Il secondo membro non dipende da $c$. L'uguaglianza vale esattamente quando $c$ appartiene a ogni intervallo $[x_{(k)}, x_{(n+1-k)}]$ e, per $n$ dispari, $c = x_{(m+1)}$. Questi intervalli sono annidati, quindi l'uguaglianza richiede $c$ nel più piccolo. Per $n$ dispari il valore minimo è raggiunto solo nella mediana $x_{(m+1)}$. Per $n$ pari è raggiunto in ogni punto di $[x_{(m)}, x_{(m+1)}]$.
:::

::: solution exr:desc-maximum
1. Per la @prop:desc-order-statistic-cdf con $k = n$, $\mathbb{P}(X_{(n)} \le x) = F(x)^n = (1 - e^{-x})^n$ per $x \ge 0$. Per $n = 5$ la mediana risolve $(1 - e^{-x})^5 = \frac12$, quindi $x = -\ln(1 - 2^{-1/5}) \approx 2.04$.
2. $\mathbb{P}(X_{(1)} > x) = \mathbb{P}(\text{ogni } X_i > x) = (e^{-x})^n = e^{-nx}$ per $x \ge 0$. Questa è la coda di un tempo di attesa con tasso $n$.
3. Fissa $x$. Per $n > e^{-x}$ il punto $x + \ln n$ è positivo, e
$$ \mathbb{P}(X_{(n)} - \ln n \le x) = \bigl( 1 - e^{-x - \ln n} \bigr)^n = \Bigl( 1 - \frac{e^{-x}}{n} \Bigr)^n \to \exp(-e^{-x}) . $$
Il massimo cresce come $\ln n$, e la sua dispersione attorno a $\ln n$ non si riduce.
:::

::: solution exr:desc-ecdf-covariance
1. Scrivi $A_i = \mathbf{1}\{X_i \le x\}$ e $B_i = \mathbf{1}\{X_i \le y\}$. Per $i \ne j$ le coppie sono indipendenti, quindi $\operatorname{Cov}(A_i, B_j) = 0$. Poiché $x \le y$, $A_i B_i = A_i$, quindi $\operatorname{Cov}(A_i, B_i) = F(x) - F(x) F(y)$. Allora
$$ \operatorname{Cov}(F_n(x), F_n(y)) = \frac{1}{n^2} \sum_{i, j} \operatorname{Cov}(A_i, B_j) = \frac{F(x) (1 - F(y))}{n} . $$
2. Le varianze sono $\frac{F(x)(1 - F(x))}{n}$ e $\frac{F(y)(1 - F(y))}{n}$, tutte e due $\frac{0.16}{n}$. La covarianza è $\frac{0.04}{n}$, quindi la correlazione è $\frac{0.04}{0.16} = 0.25$.
3. Quando $y$ è vicino a $x$, $F_n(x)$ e $F_n(y)$ contano quasi gli stessi valori. Se il campione ha troppi valori sotto $x$, ne ha anche troppi sotto $y$. Gli errori di $F_n$ formano onde lunghe, non come rumore indipendente in ogni punto.
:::

::: solution exr:desc-variance-of-s2
1. Sia $A = \sum_i X_i^2$. Allora $A^2 = \sum_i X_i^4 + \sum_{i \ne j} X_i^2 X_j^2$. La prima somma ha media $n \mu_4$. La seconda ha $n(n-1)$ termini con media $\sigma^4$ ognuno, per indipendenza.
2. Sviluppa $(\sum_i X_i)^4$. Un termine con un indice che appare una sola volta ha media 0. Ciò che resta è $n$ termini $X_i^4$ e $3n(n-1)$ termini $X_i^2 X_j^2$ con $i \ne j$. Quindi
$$ \mathbb{E}[\overline{X}_n^4] = \frac{n \mu_4 + 3n(n-1)\sigma^4}{n^4} . $$
Allo stesso modo, $\mathbb{E}[(\sum_i X_i)^2 \sum_j X_j^2] = n \mu_4 + n(n-1) \sigma^4$, quindi $\mathbb{E}[\overline{X}_n^2 A] = \frac{\mu_4 + (n-1) \sigma^4}{n}$.
3. Sia $Q = (n-1) S_n^2 = A - n \overline{X}_n^2$. Allora
$$ \mathbb{E}[Q^2] = \mathbb{E}[A^2] - 2n \, \mathbb{E}[\overline{X}_n^2 A] + n^2 \, \mathbb{E}[\overline{X}_n^4] = \frac{(n-1)^2}{n} \mu_4 + \frac{(n-1)(n^2 - 2n + 3)}{n} \sigma^4 . $$
Sottrai $(\mathbb{E}Q)^2 = (n-1)^2 \sigma^4$ e dividi per $(n-1)^2$:
$$ \operatorname{Var}(S_n^2) = \frac{\mu_4}{n} + \frac{(n^2 - 2n + 3) - n(n-1)}{n(n-1)} \sigma^4 = \frac1n \Bigl( \mu_4 - \frac{n-3}{n-1} \sigma^4 \Bigr) . $$
Per un campione normale $\mu_4 = 3\sigma^4$, e la parentesi è $\frac{3(n-1) - (n-3)}{n-1} \sigma^4 = \frac{2n}{n-1} \sigma^4$. Quindi $\operatorname{Var}(S_n^2) = \frac{2\sigma^4}{n-1}$.
:::

::: solution exr:desc-reaction-times
1. La somma è 3960, quindi la media è 396 ms. I valori ordinati sono 198, 205, 208, 212, 219, 222, 225, 231, 240, 2000, quindi la mediana è 220.5 ms. Per $\alpha = 0.1$ eliminiamo 198 e 2000 e otteniamo 220.25 ms. Per $\alpha = 0.2$ eliminiamo anche 205 e 240 e otteniamo 219.5 ms.
2. $s \approx 563.7$ ms. Le distanze da 220.5 hanno mediana 11.5, quindi $1.4826 \cdot \operatorname{MAD} \approx 17.0$ ms.
3. Senza 2000, la media è 217.8 ms, la mediana 219 ms, la media troncata a $\alpha = 0.1$ è 217.8 ms ($g = 0$), e a $\alpha = 0.2$ è 217.4 ms. Inoltre $s \approx 13.3$ ms e $1.4826 \cdot \operatorname{MAD} \approx 16.3$ ms, poiché la MAD è 11. La mediana, le medie troncate e la MAD si sono spostate al massimo di 3 ms. La media si è spostata di 178 ms, e $s$ è calata a circa un quarantesimo.
:::

::: solution exr:desc-kde-moments
1. Dato $X^* = x_i$, la variabile $x_i + hZ$ ha densità $\frac1h K(\frac{x - x_i}{h})$. Ogni $i$ ha probabilità $\frac1n$, quindi la densità di $X^* + hZ$ è la media di queste, cioè $\hat{f}_h$.
2. $\mathbb{E}[X^* + hZ] = \bar{x} + 0$. Per indipendenza, $\operatorname{Var}(X^* + hZ) = \operatorname{Var}(X^*) + h^2$. La varianza di un valore scelto a caso dai dati è $\frac1n \sum_i (x_i - \bar{x})^2 = \hat{\sigma}_n^2$.
:::

::: solution exr:desc-welford-run
1. Con il seme di `TestLargeMeanRandom`, `TwoPass` e `Welford` concordano con il riferimento a circa otto cifre, vicino a 0.996. `OnePass` dà un valore nell'ordine delle decine di migliaia, senza nessuna cifra corretta.
2. La somma dei quadrati è circa $10^5 \cdot 10^{18} = 10^{23}$. Ogni addizione arrotonda a un multiplo di $2^{24} \approx 1.7 \cdot 10^7$, quindi può introdurre un errore di circa $8 \cdot 10^6$. Dopo $10^5$ addizioni gli errori si sommano a circa $10^9$ o più. Il valore vero della differenza $\sum_i x_i^2 - n \bar{x}^2$ è solo circa $10^5$, quindi il risultato è rumore dell'ordine di $\frac{10^9}{10^5} = 10^4$.
3. La varianza dipende solo dalle deviazioni $x_i - \bar{x}$, e queste non cambiano quando ogni valore si sposta di $-x_1$. I valori traslati sono dell'ordine di poche unità, quindi i loro quadrati e le loro somme sono esatti a circa 15 cifre. L'errore scompare.
:::

::: hint exr:desc-gc-continuous
1. $F(F^{-1}(u)) = u$ quando $F$ è continua. Quindi $F(t_j^-) = F(t_j)$, e la maggiorazione su $F_n(t_j^-) - F(t_j^-)$ segue da quella in $t_j$, poiché $F_n(t_j^-) \le F_n(t_j)$ e $F_n(t_j^-) \ge F_n(t_{j-1})$.
2. Fissa $\delta > 0$ e sia $\eta$ il minore tra $p - F(q - \delta)$ e $F(q + \delta) - p$. Quando $D_n < \eta$, si ha $F_n(q - \delta) < p$ e $F_n(q + \delta) > p$. Allora il quantile campionario appartiene a $(q - \delta, q + \delta]$.
:::

::: hint exr:desc-breakdown
Per le misure di posizione: la media $\frac1n$, la mediana $\frac{\lceil n/2 \rceil}{n}$, la media troncata $\frac{g + 1}{n}$. Per la dispersione, conta quanti valori devono spostarsi per rendere $s$, $Q_3$ o la mediana delle distanze grandi quanto si vuole. La deviazione standard cede con un solo valore. Lo scarto interquartile cede a circa $\frac14$, e la MAD a circa $\frac12$. Per rendere una dispersione pari a 0, fissa più della metà dei valori a un unico numero.
:::

::: hint exr:desc-glivenko-free
1. Per $u$ in $[u_{j-1}, u_j]$, $G_n(u_{j-1}) - u_j \le G_n(u) - u \le G_n(u_j) - u_{j-1}$.
2. Usa il @thm:desc-ecdf-pointwise nei $k + 1$ punti della griglia, poi fai tendere $k \to \infty$ tra gli interi.
3. $F(X_i)$ è uniforme per la seconda parte del @thm:inverse-transform. $X_i \le x$ implica $F(X_i) \le F(x)$. L'implicazione inversa può fallire solo quando $X_i$ appartiene a un intervallo in cui $F$ è piatta, e un intervallo così ha probabilità 0.
:::

::: hint exr:desc-cantelli-any
1. Questo è il @thm:inverse-transform: $F^{-1}(u) \le x$ se e solo se $u \le F(x)$.
2. Conta gli indici con $U_i \le F(x)$. I valori $F(x)$ appartengono a $[0, 1]$, quindi l'estremo superiore su $x$ è al massimo l'estremo superiore su tutti gli $u$.
3. La legge della successione $(F_n)$ è la stessa per ogni successione i.i.d. da $F$. L'evento $D_n \to 0$ dipende solo dalla successione $(X_i)$, quindi la sua probabilità dipende solo dalla legge congiunta della successione.
:::

::: hint exr:desc-dkw-consequences
1. $\sum_n 2 e^{-2n\varepsilon^2}$ è una serie geometrica. Per il primo lemma $D_n > \varepsilon$ accade solo un numero finito di volte, quasi certamente. Prendi $\varepsilon = \frac1m$ per $m = 1, 2, \ldots$.
2. $\mathbb{E}[D_n] = \int_0^\infty \mathbb{P}(D_n > t) \, dt \le \int_0^\infty 2 e^{-2nt^2} \, dt$, e $\int_0^\infty e^{-at^2} \, dt = \frac12 \sqrt{\frac{\pi}{a}}$.
3. Sostituisci $\varepsilon = \frac{t}{\sqrt n}$ nella maggiorazione.
:::
