---
title: Somme di Riemann
source: content/N1-calculus/10-riemann-integral/07-ri-riemann-sums.md
source_hash: "244cc423"
translator: agent
reviewed_by: ""
---

Le somme inferiori e superiori richiedono l'estremo inferiore e l'estremo superiore di $f$ su ogni pezzo, e per la maggior parte delle funzioni questi sono difficili da calcolare. Un calcolatore, o una persona con una tabella di valori, prende un solo valore di $f$ in ogni pezzo. È la forma che Riemann diede all'integrale nel 1854.

::: definition def:riemann-sum (Somma di Riemann)
Sia $P = \{x_0, \dots, x_n\}$ una partizione di $[a, b]$. Una scelta di punti $t_k \in [x_{k-1}, x_k]$, uno in ogni pezzo, è un insieme di punti scelti, e $P$ con i punti scelti $t = (t_1, \dots, t_n)$ è una **partizione puntata**. La **somma di Riemann** di $f$ per la partizione puntata è
$$ S(f, P, t) = \sum_{k=1}^{n} f(t_k) \, \Delta x_k . $$
:::

Poiché $m_k \le f(t_k) \le M_k$ per ogni $k$, ogni somma di Riemann sta tra la somma inferiore e la somma superiore:
$$ L(f, P) \le S(f, P, t) \le U(f, P) . $$ {#eq:ri-riemann-between}
Per una funzione crescente, gli estremi sinistri come punti scelti danno la somma inferiore e gli estremi destri danno la somma superiore. In generale la somma inferiore non è necessariamente una somma di Riemann, poiché l'estremo inferiore non è necessariamente un valore assunto. La @fig:ri-riemann-sum-tags mostra quattro somme di Riemann per una stessa partizione.

::: figure fig:ri-riemann-sum-tags {fig=n1-riemann-sum-tags width=1}
La funzione $f(x) = 0.6 + 1.2x - 0.35x^2$ su $[0, 3]$ con cinque pezzi uguali. Ogni rettangolo ha altezza $f(t_k)$ nel punto scelto $t_k$, segnato sul grafico. (a) Estremi sinistri, (b) estremi destri, (c) punti medi, (d) punti scelti nelle frazioni $0.15$, $0.8$, $0.45$, $0.9$, $0.3$ dei pezzi. L'integrale è $4.05$, e le quattro somme sono $3.8520$, $4.1220$, $4.0815$ e $3.9950$.
:::

Le quattro somme sono diverse, ma tutte e quattro distano meno di $0.2$ dall'integrale $4.05$, che il Capitolo 11 calcola. La somma dei punti medi è la più vicina, con un errore di $0.0315$. Per $x^2$ su $[0, 1]$ con $n$ pezzi uguali la somma dei punti medi è
$$ \frac1n \sum_{k=1}^{n} \Big( \frac{k - \tfrac12}{n} \Big)^2 = \frac13 - \frac{1}{12 n^2} , $$
e i test del programma Go lo verificano per $n \le 40$. Il suo errore decresce come $1/n^2$, mentre l'errore delle somme inferiori e superiori decresce come $1/n$. Il Capitolo 13 spiega la differenza.

Per dire che le somme di Riemann «tendono all'integrale quando i pezzi diventano piccole», abbiamo bisogno di una misura della dimensione dei pezzi.

::: definition def:mesh (Maglia)
La **maglia** di una partizione $P$ è l'ampiezza delil suo pezzo più larga:
$$ \operatorname{mesh}(P) = \max \{ \Delta x_k : k = 1, \dots, n \} . $$
:::

Un raffinamento ha una maglia non maggiore. La partizione in $n$ pezzi uguali ha maglia $(b - a)/n$. Una maglia piccola è una richiesta più forte di un piccolo scarto per una singola partizione: esige che tutti i pezzi siano corti, ovunque si trovino.

::: theorem thm:riemann-sums-converge (Le somme di Riemann convergono all'integrale)
Sia $f$ limitata su $[a, b]$ e sia $I$ un numero reale. Le seguenti condizioni sono equivalenti.

1. La funzione $f$ è integrabile su $[a, b]$ e $\int_a^b f = I$.
2. Per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $|S(f, P, t) - I| < \varepsilon$ per ogni partizione $P$ con $\operatorname{mesh}(P) < \delta$ e per ogni scelta dei punti $t$.
:::

::: proof
Prima dimostriamo che 1 implica 2. Sia $\varepsilon > 0$. Per il @thm:riemann-criterion esiste una partizione $P_0 = \{y_0, \dots, y_N\}$ con $U(f, P_0) - L(f, P_0) < \varepsilon/2$. Sia $B > 0$ un limite con $|f(x)| \le B$ su $[a, b]$ e poniamo
$$ \delta = \frac{\varepsilon}{8NB} . $$
Sia $P$ una partizione con $\operatorname{mesh}(P) < \delta$ e sia $P' = P \cup P_0$. Confrontiamo $U(f, P)$ con $U(f, P')$. Un pezzo di $P$ che non contiene punti di $P_0$ al suo interno, estremi esclusi, è anche un pezzo di $P'$, e dà lo stesso termine in entrambe le somme. Un pezzo di $P$ che contiene punti di $P_0$ al suo interno viene suddiviso in pezzi più piccoli in $P'$. Il suo termine $M_k \Delta x_k$ in $U(f, P)$ e la somma dei termini dei suoi pezzi più piccoli in $U(f, P')$ stanno entrambi in $[-B \Delta x_k, B \Delta x_k]$, quindi differiscono al massimo di $2B \Delta x_k < 2B\delta$. Solo gli $N - 1$ punti interni $y_1, \dots, y_{N-1}$ di $P_0$ possono stare all'interno di un pezzo di $P$, e ciascuno sta all'interno di al massimo un pezzo, quindi al massimo $N - 1$ pezzi di $P$ vengono suddivisi. Dunque
$$ U(f, P) < U(f, P') + 2NB\delta \le U(f, P_0) + 2NB\delta , $$
dove il secondo passo usa il @lem:ri-refinement. Allo stesso modo $L(f, P) > L(f, P_0) - 2NB\delta$. Sottraendo:
$$ U(f, P) - L(f, P) < U(f, P_0) - L(f, P_0) + 4NB\delta < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon . $$
Sia $I$ sia $S(f, P, t)$ stanno in $[L(f, P), U(f, P)]$, per la @prop:ri-lower-le-upper e per l'@eq:ri-riemann-between, quindi $|S(f, P, t) - I| < \varepsilon$.

Ora dimostriamo che 2 implica 1. Sia $\varepsilon > 0$, prendiamo $\delta$ come in 2 e fissiamo una partizione $P$ con $\operatorname{mesh}(P) < \delta$. Su ogni pezzo, $M_k - \varepsilon/(b - a)$ non è un maggiorante dei valori, quindi esiste un punto $t_k$ con $f(t_k) > M_k - \varepsilon/(b - a)$ (@prop:reals-sup-approx). Con questi punti scelti,
$$ S(f, P, t) > \sum_{k=1}^{n} \Big( M_k - \frac{\varepsilon}{b - a} \Big) \Delta x_k = U(f, P) - \varepsilon , $$
quindi $U(f, P) < S(f, P, t) + \varepsilon < I + 2\varepsilon$. Allo stesso modo, con punti scelti dove $f$ è vicina agli estremi inferiori, $L(f, P) > I - 2\varepsilon$. Quindi $U(f, P) - L(f, P) < 4\varepsilon$, e $f$ è integrabile per il @thm:riemann-criterion. Il suo integrale sta in $[L(f, P), U(f, P)] \subseteq (I - 2\varepsilon, I + 2\varepsilon)$ per ogni $\varepsilon > 0$, quindi è $I$.
:::

::: lean thm:riemann-sums-converge
:::

Il teorema dice che la definizione di Darboux, tramite le somme inferiori e superiori, e la definizione di Riemann, tramite le somme con punti scelti e maglia piccola, danno le stesse funzioni integrabili e gli stessi integrali. La prima forma è più comoda per le dimostrazioni, la seconda per il calcolo. Con le successioni si enuncia così.

::: corollary cor:ri-riemann-sequence (Limiti di somme di Riemann)
Sia $f$ integrabile su $[a, b]$ e siano $(P_n, t^{(n)})$ partizioni puntate con $\operatorname{mesh}(P_n) \to 0$. Allora $S(f, P_n, t^{(n)}) \to \int_a^b f$. In particolare, per pezzi uguali ed estremi destri come etichette,
$$ \lim_{n \to \infty} \frac{b - a}{n} \sum_{k=1}^{n} f\Big( a + k \, \frac{b - a}{n} \Big) = \int_a^b f . $$
:::

::: proof
Sia $\varepsilon > 0$ e prendiamo $\delta$ dal @thm:riemann-sums-converge. Poiché $\operatorname{mesh}(P_n) \to 0$, esiste un $N$ tale che $\operatorname{mesh}(P_n) < \delta$ per $n \ge N$, e allora $|S(f, P_n, t^{(n)}) - \int f| < \varepsilon$.
:::

Il corollario trasforma alcuni limiti di somme in integrali. Il trucco è riconoscere nella somma una somma di Riemann.

::: example ex:ri-limit-of-sum (Un limite come integrale)
Calcola $\lim_{n \to \infty} \sum_{k=1}^{n} \frac{k^2}{n^3}$. Scrivi il termine come $\frac1n \big( \frac kn \big)^2$. Questa è la somma di Riemann di $x^2$ su $[0, 1]$ con $n$ pezzi uguali ed estremi destri come punti scelti, quindi il limite è $\int_0^1 x^2 \, dx = \tfrac13$.

Allo stesso modo,
$$ \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} = \frac1n \sum_{k=1}^{n} \frac{1}{1 + k/n} \to \int_0^1 \frac{dx}{1 + x} = \int_1^2 \frac{dt}{t} . $$
La funzione $1/(1 + x)$ è continua, quindi il limite esiste. Il Capitolo 11 mostra che questo integrale è $\ln 2 \approx 0.693$; il Capitolo 16 sviluppa la funzione $\ln$.
:::

::: pitfall pit:ri-one-sequence
La convergenza delle somme di Riemann lungo una singola successione di partizioni con punti scelti fissati non dimostra l'integrabilità. Per la funzione di Dirichlet della @sec:ri-not-integrable con pezzi uguali ed estremi destri come punti scelti, tutti i punti scelti sono razionali e ogni somma vale 1, quindi le somme convergono. Altri punti danno altri limiti. La parte 2 del @thm:riemann-sums-converge riguarda tutte le partizioni con una maglia piccola e tutte le scelte dei punti.
:::

::: check chk:ri-riemann-sums
1. Calcola la somma di Riemann di $f(x) = x^2$ su $[0, 2]$ per $P = \{0, \tfrac12, 1, 2\}$ con i punti medi come punti scelti.
2. Qual è la maglia della partizione $\{0, 0.1, 0.5, 0.6, 1\}$? Indica un raffinamento con maglia $0.2$.
3. Scrivi $\lim_{n \to \infty} \sum_{k=1}^{n} \frac{n + k}{n^2}$ come integrale e calcolalo.
:::
