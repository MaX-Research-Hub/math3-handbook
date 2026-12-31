---
title: Esercizi
source: content/P2-statistics/01-descriptive-statistics/exercises.md
source_hash: "024e7db2"
translator: agent
reviewed_by: ""
---

::: exercise exr:desc-apples {level=1}
Lan pesa otto mele di uno stesso albero, in grammi: 152, 160, 148, 171, 155, 163, 149, 158. Trova la media, la mediana, la varianza campionaria $s^2$, la deviazione standard campionaria $s$, i quartili secondo la regola di S13 e lo scarto interquartile.
:::

::: exercise exr:desc-sleep-box {level=1}
Disegna il diagramma a scatola dei dati sul sonno dell'@ex:desc-sleep-data. Dai la sintesi a cinque numeri, le due barriere e gli estremi dei baffi. Poi disegna il diagramma a scatola della prima colonna dell'@ex:desc-sleep-pairs e confronta i due.
:::

::: exercise exr:desc-horse-ecdf {level=1}
Per i dati sui calci di cavallo dell'@ex:desc-horse-kicks, trova $F_{200}(0)$, $F_{200}(1.5)$ e $F_{200}(3)$. Trova i quantili campionari d'ordine $0.5$, $0.9$ e $0.99$.
:::

::: exercise exr:desc-median-pairs {level=2}
Questo esercizio dà una seconda dimostrazione della @prop:desc-median-minimizes.

1. Dimostra che $\lvert a - c \rvert + \lvert b - c \rvert \ge b - a$ per $a \le b$, con uguaglianza se e solo se $a \le c \le b$.
2. Accoppia $x_{(1)}$ con $x_{(n)}$, $x_{(2)}$ con $x_{(n-1)}$, e così via. Usa la parte 1 per ogni coppia per trovare il valore minimo di $\sum_i \lvert x_i - c \rvert$ e l'insieme dei punti in cui viene raggiunto.
:::

::: exercise exr:desc-maximum {level=2}
Siano $X_1, \ldots, X_n$ tempi di attesa i.i.d. con tasso 1, quindi $F(x) = 1 - e^{-x}$ per $x \ge 0$.

1. Trova la funzione di ripartizione di $X_{(n)}$ e la sua mediana per $n = 5$.
2. Dimostra che il minimo $X_{(1)}$ è un tempo di attesa con tasso $n$.
3. Dimostra che $\mathbb{P}(X_{(n)} - \ln n \le x) \to \exp(-e^{-x})$ per ogni reale $x$ per $n$ che tende a infinito.
:::

::: exercise exr:desc-ecdf-covariance {level=2}
Siano $X_1, \ldots, X_n$ un campione i.i.d. da $F$, e sia $x \le y$.

1. Dimostra che $\operatorname{Cov}(F_n(x), F_n(y)) = \frac{F(x) (1 - F(y))}{n}$.
2. Trova la correlazione tra $F_n(x)$ e $F_n(y)$ quando $F(x) = 0.2$ e $F(y) = 0.8$.
3. Spiega a parole perché gli errori di $F_n$ in due punti vicini sono fortemente correlati.
:::

::: exercise exr:desc-variance-of-s2 {level=2}
Siano $X_1, \ldots, X_n$ un campione i.i.d. con media $\mu$, varianza $\sigma^2$ e quarto momento centrale $\mu_4 = \mathbb{E}[(X - \mu)^4] < \infty$. Poni $\mu = 0$, il che non cambia niente.

1. Scrivi $(n - 1) S_n^2 = \sum_i X_i^2 - n \overline{X}_n^2$, e dimostra che $\mathbb{E}[(\sum_i X_i^2)^2] = n \mu_4 + n(n-1) \sigma^4$.
2. Trova $\mathbb{E}[\overline{X}_n^4]$ e $\mathbb{E}[\overline{X}_n^2 \sum_i X_i^2]$ nello stesso modo.
3. Deduci che $\operatorname{Var}(S_n^2) = \frac1n \bigl( \mu_4 - \frac{n-3}{n-1} \sigma^4 \bigr)$, e che $\operatorname{Var}(S_n^2) = \frac{2\sigma^4}{n - 1}$ per un campione normale.
:::

::: exercise exr:desc-reaction-times {level=2}
Tom misura il suo tempo di reazione dieci volte, in millisecondi: 212, 198, 225, 240, 205, 219, 2000, 231, 208, 222. In una prova si è distratto.

1. Trova la media, la mediana e le medie troncate con $\alpha = 0.1$ e $\alpha = 0.2$.
2. Trova $s$ e $1.4826 \cdot \operatorname{MAD}$.
3. Elimina il valore 2000 e trova gli stesse sintesi per gli altri nove valori. Quali sintesi sono cambiate meno?
:::

::: exercise exr:desc-kde-moments {level=2}
Sia $\hat{f}_h$ la stima a nucleo dei dati $x_1, \ldots, x_n$ con nucleo normale.

1. Dimostra che $\hat{f}_h$ è la densità di $X^* + hZ$, dove $X^*$ è un valore scelto a caso tra i dati, $Z$ è normale standard, e $X^*$ e $Z$ sono indipendenti.
2. Deduci che la legge con densità $\hat{f}_h$ ha media $\bar{x}$ e varianza $\hat{\sigma}_n^2 + h^2$.
:::

::: exercise exr:desc-welford-run {level=2 compute=true}
Questo esercizio usa il pacchetto `examples/P2/describe`.

1. Genera $10^5$ valori $10^9 + Z$ con $Z$ normale standard e un seme fisso. Calcola la varianza con `OnePass`, con `TwoPass` e con `Welford`. Come riferimento, sottrai $10^9$ da ogni valore e usa `TwoPass`.
2. I numeri float64 vicino a $10^{23}$ sono distanziati di $2^{24}$. Usa questo fatto per spiegare la grandezza dell'errore di `OnePass`.
3. Sottrai il primo valore $x_1$ da ogni valore prima di `OnePass`. Spiega perché la varianza non cambia in aritmetica esatta, e verifica che l'errore scompare.
:::

::: exercise exr:desc-gc-continuous {level=3}
Sia $F$ continua.

1. Dimostra che i punti $t_j = F^{-1}(\frac{j}{k})$ soddisfano $F(t_j) = \frac{j}{k}$, e riscrivi la dimostrazione del @thm:desc-glivenko-cantelli usando solo i valori $F_n(t_j)$.
2. Sia $F$ continua e strettamente crescente in $q = F^{-1}(p)$, in modo che $F(q - \delta) < p < F(q + \delta)$ per ogni $\delta > 0$. Usa il teorema per dimostrare che il quantile campionario d'ordine $p$ converge a $q$ quasi certamente.
:::

::: exercise exr:desc-breakdown {level=3}
Il punto di rottura di una sintesi è la frazione minima degli $n$ valori che, modificati, possono spostare la sintesi quanto si vuole. Trovalo, come funzione di $n$, per la media, la mediana, la media troncata al livello $\alpha$, la deviazione standard campionaria, lo scarto interquartile di S13 e la MAD. Quali misure di dispersione possono essere portate a 0 modificando circa metà dei valori?
:::

::: exercise exr:desc-glivenko-free {level=4 source=glivenko1933}
Glivenko dimostrò il @thm:desc-glivenko-cantelli per una $F$ continua nel 1933. Questo esercizio segue un percorso attraverso la legge uniforme. Sia $G_n$ la funzione di ripartizione empirica di $n$ valori uniformi i.i.d. su $(0, 1)$.

1. Usa la griglia $u_j = \frac{j}{k}$ e la monotonia di $G_n$ per dimostrare che $\sup_u \lvert G_n(u) - u \rvert \le \max_j \lvert G_n(u_j) - u_j \rvert + \frac1k$.
2. Deduci che $\sup_u \lvert G_n(u) - u \rvert \to 0$ quasi certamente.
3. Sia $F$ continua e poni $U_i = F(X_i)$. Dimostra che gli $U_i$ sono uniformi i.i.d., e che $F_n(x) = G_n(F(x))$ per ogni $x$ tranne su un evento di probabilità 0, dove $G_n$ ora appartiene agli $U_i$. Concludi che $D_n \to 0$ quasi certamente.
:::

::: exercise exr:desc-cantelli-any {level=4 source=cantelli1933}
Cantelli estese il teorema a ogni $F$ nello stesso anno. Ecco un percorso breve attraverso il caso uniforme. Siano $U_1, U_2, \ldots$ uniformi i.i.d. su $(0, 1)$, e poni $X_i = F^{-1}(U_i)$ con una qualsiasi funzione di ripartizione $F$.

1. Dimostra che $X_1, X_2, \ldots$ sono i.i.d. da $F$, e che $\{X_i \le x\} = \{U_i \le F(x)\}$.
2. Deduci $F_n(x) = G_n(F(x))$, dove $G_n$ è la funzione di ripartizione empirica degli $U_i$, e $D_n \le \sup_u \lvert G_n(u) - u \rvert$.
3. Concludi che il teorema per la legge uniforme implica il teorema per ogni $F$. Perché questo dimostra il teorema per ogni campione i.i.d. da $F$, e non solo per campioni formati da valori uniformi?
:::

::: exercise exr:desc-dkw-consequences {level=4 source=massart1990}
Usa il @thm:desc-dkw con la costante di Massart.

1. Dimostra che $\sum_n \mathbb{P}(D_n > \varepsilon) < \infty$ per ogni $\varepsilon > 0$, e deduci il @thm:desc-glivenko-cantelli dal primo lemma di Borel e Cantelli, il @thm:borel-cantelli-first.
2. Dimostra che $\mathbb{E}[D_n] \le \sqrt{\frac{\pi}{2n}}$.
3. Dimostra che per ogni $t > 0$, $\mathbb{P}(\sqrt{n} D_n > t) \le 2e^{-2t^2}$, quindi $\sqrt{n} D_n$ resta limitata in probabilità.
:::

## Approfondimento

- Un amico dice: «Con un campione grande media e mediana coincidono, quindi la mediana è inutile.» Quando è vero e quando è falso?
- Perché il diagramma a scatola evidenzia i valori oltre le barriere, e non i valori oltre due deviazioni standard dalla media?
- Il teorema di Glivenko-Cantelli non richiede alcuna ipotesi su $F$. Che cosa non dice il teorema a uno scienziato che ha 30 valori?
- Un programma disegna un istogramma con 10 classi e un altro con 50 classi sugli stessi dati, e i due sembrano diversi. Quale ha ragione?
- Quando una correlazione di 0.8 tra due variabili è un motivo per pensare che una causi l'altra?
