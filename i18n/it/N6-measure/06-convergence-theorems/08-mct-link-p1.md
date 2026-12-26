---
title: "Collegamento: limiti di valori attesi"
source: content/N6-measure/06-convergence-theorems/08-mct-link-p1.md
source_hash: "9bd924bb"
translator: agent
reviewed_by: ""
---

P1 ha usato diversi limiti di valori attesi e ne ha dimostrati alcuni solo per variabili discrete. Questa sezione li dimostra in generale con i teoremi di questo capitolo. I capitoli successivi non ne dipendono.

## I teoremi di convergenza per i valori attesi {#sec:mct-probability link=P1}

### Tre teoremi nel linguaggio di P1

Il valore atteso di P1 (@def:expectation-general) è l'integrale su uno spazio di probabilità $(\Omega, \mathcal{F}, \mathbb{P})$, quindi questo capitolo si applica con $\mu = \mathbb{P}$. Siano $X_1, X_2, \dots$ e $X$ variabili casuali con $X_n \to X$ quasi certamente.

- Se $0 \le X_1 \le X_2 \le \cdots$, allora $\mathbb{E}[X_n] \to \mathbb{E}[X]$ in $[0, \infty]$ (@thm:mct-monotone).
- Se $X_n \ge 0$, allora $\mathbb{E}[X] \le \liminf_n \mathbb{E}[X_n]$ (@thm:mct-fatou).
- Se $|X_n| \le Y$ con $\mathbb{E}[Y] < \infty$, allora $\mathbb{E}[X_n] \to \mathbb{E}[X]$ (@thm:mct-dominated).

Poiché $\mathbb{P}(\Omega) = 1$, una costante è integrabile. Quindi per variabili limitate non serve altro: se $|X_n| \le c$ per ogni $n$, allora $\mathbb{E}[X_n] \to \mathbb{E}[X]$ (@cor:mct-bounded). E il teorema di Vitali (@thm:mct-vitali) si applica senza condizioni sullo spazio. Per esempio, se $\mathbb{E}[X_n^2] \le C$ per ogni $n$, allora le $X_n$ sono uniformemente integrabili e $\mathbb{E}[X_n] \to \mathbb{E}[X]$.

### La formula della coda

Per una variabile casuale $N$ a valori in $\{0, 1, 2, \dots\}$, ogni valore $k$ è il numero di $i \ge 1$ con $i \le k$. Quindi $N = \sum_{i \ge 1} \mathbf{1}_{\{N \ge i\}}$, e la @prop:mct-series dà in una riga la parte 1 della @prop:tail-formula:
$$ \mathbb{E}[N] = \sum_{i=1}^{\infty} \mathbb{P}(N \ge i) . $$

### L'identità di Wald in generale

P1 ha dimostrato l'identità di Wald (@thm:wald-identity) per termini discreti e ha enunciato la versione con un tempo di arresto. Ecco una dimostrazione di entrambe senza condizioni sulla legge dei termini.

::: example ex:mct-wald
Siano $X_1, X_2, \dots$ indipendenti con la stessa legge e $\mathbb{E}[|X_1|] < \infty$, con media $m = \mathbb{E}[X_1]$. Sia $N$ a valori in $\{0, 1, 2, \dots\}$ con $\mathbb{E}[N] < \infty$. Supponi che, per ogni $i$, l'evento $\{N \ge i\}$ sia indipendente da $X_i$. Questo vale se $N$ è indipendente dalla successione, e anche se $N$ è un tempo di arresto, perché allora $\{N \ge i\}$ è determinato da $X_1, \dots, X_{i-1}$. Sia
$$ S = X_1 + \cdots + X_N = \sum_{i=1}^{\infty} X_i \mathbf{1}_{\{N \ge i\}} . $$
Per ogni $\omega$, tutti i termini dopo i primi $N(\omega)$ sono nulli. Prendi prima i valori assoluti. Sia $T = \sum_i |X_i| \mathbf{1}_{\{N \ge i\}}$. Per la @prop:mct-series, l'indipendenza (@thm:expectation-product-independent) e la formula della coda,
$$ \mathbb{E}[T] = \sum_{i=1}^{\infty} \mathbb{E}[|X_i|] \, \mathbb{P}(N \ge i) = \mathbb{E}[|X_1|] \, \mathbb{E}[N] < \infty . $$
Quindi $T$ è un inviluppo integrabile delle somme parziali $\sum_{i \le n} X_i \mathbf{1}_{\{N \ge i\}}$, che tendono a $S$. Per il @thm:mct-dominated, o direttamente per il @cor:mct-series-signed,
$$ \mathbb{E}[S] = \sum_{i=1}^{\infty} \mathbb{E}[X_i] \, \mathbb{P}(N \ge i) = m \, \mathbb{E}[N] . $$
:::

Questo conclude la dimostrazione che P1 ha lasciato all'@exr:ce-wald-proof, senza una maggiorazione di $N$ e senza una condizione di segno sulle $X_i$.

### La regola della torre per una condizione discreta

La dimostrazione del @thm:wald-identity usava anche la regola della torre (@thm:tower-rule) per un $N$ discreto e una somma $S$ che non è necessariamente discreta. Con l'integrale generale è un'altra serie. Sia $N$ a valori $n$ con $\mathbb{P}(N = n) > 0$, e sia $\mathbb{E}[|S|] < \infty$. Gli eventi $\{N = n\}$ sono disgiunti con unione $\Omega$, quindi $S = \sum_n S \mathbf{1}_{\{N = n\}}$, e $\sum_n \mathbb{E}[|S| \mathbf{1}_{\{N = n\}}] = \mathbb{E}[|S|] < \infty$. Per il @cor:mct-series-signed,
$$ \mathbb{E}[S] = \sum_n \mathbb{E}[S \mathbf{1}_{\{N = n\}}] = \sum_n \mathbb{E}[S \mid N = n] \, \mathbb{P}(N = n) , $$
dove $\mathbb{E}[S \mid N = n] = \mathbb{E}[S \mathbf{1}_{\{N = n\}}] / \mathbb{P}(N = n)$. Questa è la regola della torre.

::: check chk:mct-link-p1
1. Sia $X_n = X \mathbf{1}_{\{|X| \le n\}}$ per una $X$ integrabile. Quale teorema dà $\mathbb{E}[X_n] \to \mathbb{E}[X]$?
2. Lancia un dado equilibrato fino al primo 6. Usa l'@ex:mct-wald per trovare la media della somma dei lanci.
3. Perché il controesempio di P1, dove $N$ legge $X_2$ per decidere se fermarsi dopo $X_1$, non soddisfa la condizione dell'@ex:mct-wald?
:::
