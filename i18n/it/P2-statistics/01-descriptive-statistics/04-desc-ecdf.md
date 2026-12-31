---
title: La funzione di ripartizione empirica
source: content/P2-statistics/01-descriptive-statistics/04-desc-ecdf.md
source_hash: "cb639586"
translator: agent
reviewed_by: ""
---

Ogni sintesi delle ultime due sezioni conserva una parte dei dati. Una funzione li conserva tutti tranne l'ordine: per ogni $x$, la quota del campione minore o uguale a $x$. Il Capitolo 3 di P1 l'ha disegnata per 20 tempi di attesa simulati. Qui diventa la stima principale di $F$.

## Definizione

::: definition def:desc-ecdf (Funzione di ripartizione empirica)
Siano $X_1, \ldots, X_n$ un campione. La sua **funzione di ripartizione empirica** è
$$ F_n(x) = \frac1n \sum_{i=1}^n \mathbf{1}\{X_i \le x\} , \qquad x \in \mathbb{R} . $$
:::

::: lean def:desc-ecdf
:::

Per ogni esito $\omega$, $x \mapsto F_n(x)$ è una funzione a gradini. Vale 0 a sinistra di $X_{(1)}$, vale 1 da $X_{(n)}$ in poi, e salta di $\frac{m}{n}$ in un valore che compare $m$ volte nel campione. Non decresce, è continua a destra e ha per limiti 0 e 1. Quindi è una [[distribution-function|funzione di ripartizione]]. È la funzione di ripartizione di un valore scelto a caso tra i dati, ognuno dei $n$ posti con probabilità $\frac1n$. Chiamiamo questa legge la legge empirica del campione. La @fig:desc-ecdf-steps disegna $F_{10}$ per i dati sul sonno.

::: figure fig:desc-ecdf-steps {fig=p2-desc-ecdf-steps width=1}
La funzione di ripartizione empirica dei dati sul sonno. Salta di $\frac{1}{10}$ a ogni valore e di $\frac{2}{10}$ a 1.3, che compare due volte. Ogni gradino è chiuso a sinistra e aperto a destra. Le linee tratteggiate danno $F_{10}(1) = 0.3$ e il quantile campionario d'ordine $0.5$, che è 1.3.
:::

::: example ex:desc-ecdf-three-points (Tre valori della funzione del sonno)
Per i dati sul sonno della @fig:desc-ecdf-steps, tre valori sono minori o uguali a 1: 0.0, 0.8 e 1.0. Quindi $F_{10}(1) = 0.3$. Sei valori sono minori o uguali a 1.3, quindi $F_{10}(1.3) = 0.6$, mentre $F_{10}(1.29) = 0.4$. Nove valori sono minori o uguali a 2.4, quindi $F_{10}(3) = 0.9$.
:::

Le sintesi delle Sezioni 2 e 3 sono sintesi della legge empirica. La sua media è $\int x \, dF_n(x) = \frac1n \sum_i X_i = \overline{X}_n$ e la sua varianza è $\hat{\sigma}_n^2$. La sua funzione quantile è il quantile campionario.

::: proposition prop:desc-ecdf-quantile (Il quantile campionario è un quantile della legge empirica)
Per $0 < p \le 1$ e $k = \lceil np \rceil$, $\inf \{ x : F_n(x) \ge p \} = X_{(k)}$.
:::

::: proof
Il numero $n F_n(x)$ dei valori del campione minori o uguali a $x$ è un numero intero. Quindi $F_n(x) \ge p$ vale esattamente quando $n F_n(x) \ge \lceil np \rceil = k$, e questo vale esattamente quando $X_{(k)} \le x$. Quindi l'insieme $\{ x : F_n(x) \ge p \}$ è $[X_{(k)}, \infty)$ e il suo punto più piccolo è $X_{(k)}$.
:::

::: lean prop:desc-ecdf-quantile
:::

Questo dà una regola generale per costruire stimatori. Se un numero $T(F)$ descrive la legge, come la sua media, un quantile o $\mathbb{P}(X > 3)$, allora $T(F_n)$ lo stima. La regola si chiama principio di sostituzione (in inglese *plug-in*). Il Capitolo 9 l'applica una seconda volta, alla legge di uno stimatore, e chiama il risultato bootstrap.

## Un punto alla volta

Fissa un punto $x$. Allora $n F_n(x)$ è il numero di successi in $n$ prove indipendenti, ognuna con probabilità $F(x)$. Per i primi risultati basta questo.

::: proposition prop:desc-ecdf-moments (Media e varianza della funzione di ripartizione empirica)
Siano $X_1, \ldots, X_n$ un campione i.i.d. da $F$ e fissa $x$. Allora $n F_n(x)$ ha la legge binomiale con parametri $n$ e $F(x)$. Quindi
$$ \mathbb{E}[F_n(x)] = F(x), \qquad \operatorname{Var}(F_n(x)) = \frac{F(x) \bigl(1 - F(x)\bigr)}{n} \le \frac{1}{4n} . $$
:::

::: proof
Gli indicatori $\mathbf{1}\{X_i \le x\}$ sono indipendenti, come funzioni di variabili indipendenti, e ognuno vale 1 con probabilità $F(x)$. La loro somma è binomiale con parametri $n$ e $F(x)$, con media $nF(x)$ e varianza $nF(x)(1 - F(x))$. Dividi la media per $n$ e la varianza per $n^2$. La maggiorazione vale perché $t(1 - t) \le \frac14$ per ogni $t$.
:::

::: lean prop:desc-ecdf-moments
:::

Quindi $F_n(x)$ è giusta in media e la sua deviazione standard è al più $\frac{1}{2\sqrt n}$. Con 100 valori, $F_n(x)$ sta tipicamente entro 0.05 da $F(x)$, e con 10000 valori entro 0.005. L'errore è massimo dove $F(x)$ è vicino a $\frac12$ e minimo nelle code, dove sia $F$ sia $1 - F$ sono piccoli.

::: theorem thm:desc-ecdf-pointwise (Convergenza in ogni punto)
Siano $X_1, X_2, \ldots$ i.i.d. con funzione di ripartizione $F$ e fissa $x$. Allora $F_n(x) \to F(x)$ quasi certamente, e $F_n(x^-) \to F(x^-)$ quasi certamente, dove $G(x^-)$ è il limite di $G$ a sinistra di $x$.
:::

::: proof
Gli indicatori $\mathbf{1}\{X_i \le x\}$ sono i.i.d., limitati e hanno media $F(x)$. Per la legge forte dei grandi numeri, il @thm:strong-law, la loro media $F_n(x)$ converge quasi certamente a $F(x)$. Questo è il @cor:lln-frequency per l'evento $\{X \le x\}$. Per la seconda affermazione usa gli indicatori $\mathbf{1}\{X_i < x\}$, con media $\mathbb{P}(X_1 < x) = F(x^-)$. La loro media è $F_n(x^-)$, il limite a sinistra della funzione a gradini in $x$.
:::

::: lean thm:desc-ecdf-pointwise
:::

La @fig:desc-ecdf-converge mostra il teorema all'opera per campioni normali di ampiezza 10, 100 e 1000. La funzione a gradini si avvicina alla curva di $\Phi$ in ogni punto, non in un solo punto. Il teorema così come è enunciato è più debole dell'immagine. Dà un evento di probabilità 1 per ogni $x$, e i punti sono infiniti non numerabili. Una famiglia numerabile di punti non è un problema: l'intersezione di un insieme numerabile di eventi di probabilità 1 ha probabilità 1. Quindi $F_n(q) \to F(q)$ per ogni $q$ razionale insieme, quasi certamente. Il passo da un insieme numerabile a tutta la retta, con una distanza uniforme, è l'oggetto della Sezione 5.

::: figure fig:desc-ecdf-converge {fig=p2-desc-ecdf-converge width=1}
Le funzioni di ripartizione empiriche di campioni normali standard simulati di ampiezza 10, 100 e 1000, con la curva $\Phi$ tratteggiata. Un breve segmento scuro indica la distanza verticale massima $D_n$ tra i gradini e la curva. È circa 0.15, 0.06 e 0.03.
:::

::: pitfall pit:desc-ecdf-not-density (I gradini non sono una densità)
I salti di $F_n$ sono nei dati, quindi $F_n$ non ha densità, anche quando $F$ ce l'ha. La sua derivata è 0 tra i valori dei dati. Per stimare una densità dobbiamo renderla liscia, e la Sezione 6 mostra come. La funzione $F_n$ stima bene $F$ senza questo passo.
:::

::: check chk:desc-ecdf
1. Per i dati 3, 1, 4, 1, 5, calcola $F_5(0)$, $F_5(1)$, $F_5(3.5)$ e $F_5(5)$.
2. Un campione di 400 valori proviene da una legge con $F(2) = 0.3$. Calcola la media e la deviazione standard di $F_{400}(2)$.
3. Spiega perché $\frac1n \sum_i \mathbf{1}\{X_i > x\} = 1 - F_n(x)$ converge quasi certamente a $1 - F(x)$.
:::
