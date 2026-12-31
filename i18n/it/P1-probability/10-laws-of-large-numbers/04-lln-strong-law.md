---
title: La legge forte dei grandi numeri
source: content/P1-probability/10-laws-of-large-numbers/04-lln-strong-law.md
source_hash: "7acd565d"
translator: agent
reviewed_by: ""
---

La legge debole dice che per ogni $n$ grande fissato, la media $\overline{X}_n$ è vicina a $\mu$ con probabilità elevata. Non dice che una singola esecuzione dell'esperimento si stabilizzi. In teoria un'esecuzione potrebbe uscire dalla banda $\mu \pm \varepsilon$ più e più volte, a momenti sempre più rari, come la macchina da scrivere dell'@ex:lln-typewriter. La legge forte esclude questa possibilità: con probabilità 1, la successione $\overline{X}_1, \overline{X}_2, \ldots$ converge a $\mu$. Questo è l'enunciato che corrisponde alla @fig:lln-running-mean, dove ogni esecuzione si stabilizza.

## Il teorema

::: theorem thm:strong-law (La legge forte dei grandi numeri)
Siano $X_1, X_2, \ldots$ variabili aleatorie i.i.d. con $\mathbb{E}[|X_1|] < \infty$ e media $\mu$. Allora $\overline{X}_n \to \mu$ quasi certamente.
:::

::: lean thm:strong-law
:::

Kolmogorov dimostrò questo teorema nel 1930. La dimostrazione generale richiede gli strumenti di N6, e si trova lì. Qui lo dimostriamo sotto una condizione più forte, un quarto momento limitato. La dimostrazione è breve e copre variabili limitate, come le indicatrici di eventi, e anche variabili normali, esponenziali e di Poisson.

::: theorem thm:strong-law-fourth-moment (La legge forte con un quarto momento)
Siano $X_1, X_2, \ldots$ variabili aleatorie indipendenti con la stessa media $\mu$, e supponi che $\mathbb{E}[(X_i - \mu)^4] \le K$ per ogni $i$, per una costante $K$. Allora $\overline{X}_n \to \mu$ quasi certamente.
:::

::: proof
Sia $Y_i = X_i - \mu$, quindi $\mathbb{E}[Y_i] = 0$ e $\mathbb{E}[Y_i^4] \le K$, e sia $T_n = Y_1 + \cdots + Y_n = S_n - n\mu$. Per la @prop:exp-lower-moments, $Y_i$ ha momenti finiti di ordine 1, 2 e 3. Calcoliamo $\mathbb{E}[T_n^4]$. Sviluppando la quarta potenza si ottiene
$$ \mathbb{E}[T_n^4] = \sum_{i, j, k, l = 1}^{n} \mathbb{E}[Y_i Y_j Y_k Y_l] . $$
Guarda un termine. Se un indice, diciamo $i$, è diverso dai tre altri, allora $Y_i$ è indipendente dal prodotto degli altri tre, e il termine è $\mathbb{E}[Y_i] \, \mathbb{E}[Y_j Y_k Y_l] = 0$ (@thm:expectation-product-independent). Restano quindi solo due tipi di termini. Nel primo tipo tutti e quattro gli indici sono uguali: ci sono $n$ termini di questo tipo, e ognuno vale $\mathbb{E}[Y_i^4] \le K$. Nel secondo tipo gli indici formano due coppie con valori diversi, come $i = k \ne j = l$. Ci sono 3 modi per dividere le quattro posizioni in due coppie, e $n(n-1)$ modi per scegliere i due valori in ordine, quindi ci sono $3n(n-1)$ termini di questo tipo. Ognuno vale $\mathbb{E}[Y_i^2] \, \mathbb{E}[Y_j^2]$ con $i \ne j$. Per la disuguaglianza di Jensen (@thm:jensen) $\mathbb{E}[Y_i^2]^2 \le \mathbb{E}[Y_i^4] \le K$, quindi $\mathbb{E}[Y_i^2] \le \sqrt K$, e il termine è al più $K$. Quindi
$$ \mathbb{E}[T_n^4] \le nK + 3n(n-1)K \le 3n^2 K . $$
Ora fissa $\varepsilon > 0$. Per la disuguaglianza di Markov (@thm:markov-inequality) applicata a $T_n^4$,
$$ \mathbb{P}\big(|\overline{X}_n - \mu| > \varepsilon\big) = \mathbb{P}\big(T_n^4 > n^4 \varepsilon^4\big) \le \frac{3n^2 K}{n^4 \varepsilon^4} = \frac{3K}{\varepsilon^4 n^2} . $$
La serie $\sum_n \frac{1}{n^2}$ converge, quindi $\sum_n \mathbb{P}(|\overline{X}_n - \mu| > \varepsilon) < \infty$ per ogni $\varepsilon > 0$. Per il @lem:lln-fast-convergence, $\overline{X}_n \to \mu$ quasi certamente.
:::

::: lean thm:strong-law-fourth-moment
:::

La disuguaglianza di Chebyshev darebbe la maggiorazione $\frac{\sigma^2}{n\varepsilon^2}$, e $\sum \frac1n$ diverge. Il quarto momento dà il fattore $\frac1n$ che rende la serie convergente. La @fig:lln-borel-cantelli mostra il meccanismo per una singola esecuzione: i tempi $n$ nei quali la media è fuori dalla banda $\mu \pm \varepsilon$ sono finiti.

::: figure fig:lln-borel-cantelli {fig=p1-borel-cantelli-strong width=1}
Una singola esecuzione di una moneta equilibrata, $n$ da 1 a 10000 su scala logaritmica. (a) La frazione di teste, con la banda $\frac12 \pm 0.02$. Le tacche colorate sotto l'asse indicano i tempi $n$ nei quali la frazione è fuori dalla banda. Sono 931, e l'ultimo è $n = N = 1511$. (b) Due maggiorazioni per la probabilità che la frazione sia fuori dalla banda al tempo $n$, su scala logaritmica. La maggiorazione di Chebyshev $\frac{625}{n}$ (in grigio) ha somma infinita. La maggiorazione $\frac{3K}{\varepsilon^4 n^2}$ della dimostrazione, con $K = \frac{1}{16}$ (in colore), ha somma finita. È minore di 1 da $n = 1083$ in poi, e minore della prima dopo $n = 1875$, dove le due sono uguali.
:::

## Frequenze

La legge forte dà una forma precisa all'idea di probabilità come frequenza. Ripeti un esperimento in modo indipendente, e sia $A_i$ l'evento che un dato risultato si verifichi nella prova $i$, con $\mathbb{P}(A_i) = p$ per ogni $i$. Le indicatrici $\mathbf{1}_{A_i}$ sono indipendenti, appartengono a $[0, 1]$, e quindi $\mathbb{E}[(\mathbf{1}_{A_i} - p)^4] \le 1$.

::: corollary cor:lln-frequency (Le frequenze convergono alle probabilità)
Siano $A_1, A_2, \ldots$ eventi indipendenti con la stessa probabilità $p$, e sia $N_n$ il numero di $i \le n$ con $A_i$. Allora $\frac{N_n}{n} \to p$ quasi certamente.
:::

::: proof
Applica il @thm:strong-law-fourth-moment alle indicatrici $X_i = \mathbf{1}_{A_i}$, con $\mu = p$ e $K = 1$.
:::

::: lean cor:lln-frequency
:::

Nel Capitolo 1 abbiamo preso gli assiomi della probabilità come regole per numeri che si comportano come frequenze. Il corollario chiude il cerchio: nel modello costruito su questi assiomi, le frequenze convergono alle probabilità. Non dimostra che il mondo reale segue il modello. Mostra che il modello è coerente con l'esperienza che è stato costruito per descrivere.

Lo stesso ragionamento si applica a una funzione di ogni prova. Sia $g$ limitata, e siano $X_1, X_2, \ldots$ i.i.d. Allora $\frac1n \sum_{i \le n} g(X_i) \to \mathbb{E}[g(X_1)]$ quasi certamente. Prendendo $g = \mathbf{1}_{(-\infty, x]}$ si vede che la funzione di ripartizione empirica del Capitolo 3 converge alla funzione di ripartizione in ogni punto $x$.

::: example ex:lln-bits (Cifre di un numero casuale)
Sia $U$ uniforme su $[0, 1)$, e scrivi $U = 0.B_1 B_2 B_3 \ldots$ in base 2. I bit $B_1, B_2, \ldots$ sono indipendenti, e ognuno vale 1 con probabilità $\frac12$: questo è il modello del lancio di moneta del Capitolo 2 (@thm:cp-coin-tossing). Per il @cor:lln-frequency, la frazione di uni tra i primi $n$ bit tende a $\frac12$ per ogni $U$ esterno a un evento di probabilità 0. Quindi quasi ogni numero in $[0, 1)$ ha tanti uni quanti zeri in base 2, nel limite. Tuttavia $\frac13 = 0.010101\ldots$ ha questa proprietà, mentre $\frac14 = 0.01000\ldots$ non ce l'ha. Borel usò questo ragionamento nel 1909, in tutte le basi insieme, per dimostrare che quasi ogni numero è normale (@exr:lln-borel-normal).
:::

::: pitfall pit:lln-almost-surely (Quasi certamente non significa certamente)
«Quasi certamente» significa «fuori da un evento di probabilità 0», e un evento di questo tipo può non essere vuoto. L'esecuzione «tutte teste» è un esito possibile del modello, e su di essa la frazione di teste è 0. La legge forte dice che l'insieme di tutte queste esecuzioni sfavorevoli ha probabilità 0. Inoltre, la legge forte non dà una velocità: non dice quanto debba essere grande $n$. Per la velocità e le barre d'errore, usa le maggiorazioni della @sec:lln-weak-law e della @sec:lln-exponential-bounds.
:::

::: check chk:lln-strong-law
1. Siano $X_i$ i.i.d. e uniformi su $[0, 1]$. Trova una costante $K$ per il @thm:strong-law-fourth-moment.
2. Nella dimostrazione, perché i termini $\mathbb{E}[Y_1^3 Y_2]$ e $\mathbb{E}[Y_1^2 Y_2 Y_3]$ sono uguali a 0?
3. Siano $X_i$ i.i.d. esponenziali con media 1. Qual è il limite quasi certo di $\frac1n \sum_{i \le n} X_i^2$?
:::
