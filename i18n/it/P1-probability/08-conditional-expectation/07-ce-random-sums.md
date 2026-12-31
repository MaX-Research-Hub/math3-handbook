---
title: Somme aleatorie e identità di Wald
source: content/P1-probability/08-conditional-expectation/07-ce-random-sums.md
source_hash: "32684710"
translator: agent
reviewed_by: ""
---

Una compagnia di assicurazioni riceve $N$ richieste di risarcimento in un anno, e le richieste hanno importi $X_1, X_2, \dots$ in euro. Il totale che la compagnia paga è
$$ S = X_1 + X_2 + \cdots + X_N , $$
una somma con un numero casuale di termini, e $S = 0$ quando $N = 0$. Il gioco del dado e delle monete dell'introduzione è una somma di questo tipo: $H$ è la somma di $N$ indicatrici di testa. La @fig:ce-random-sum mostra sei partite e la legge di $H$.

::: figure fig:ce-random-sum {fig=p1-random-sum width=1}
Una somma con un numero casuale di termini. (a) Sei partite del dado e delle monete: ogni riga ha $N$ lanci, un quadrato pieno per una testa, e il totale $H$ a destra. (b) La legge di $H$, $\mathbb{P}(H = h) = \frac16 \sum_{n=1}^{6} \binom{n}{h} 2^{-n}$, con la sua media $\frac74$ indicata da un triangolo.
:::

Se $N$ fosse un numero fisso $n$, la media sarebbe $n\mu$, dove $\mu$ è la media di un termine. Quando $N$ è casuale ma indipendente dai termini, la media condizionata dato $N = n$ è $n\mu$, e la regola della torre dà $\mathbb{E}[S] = \mathbb{E}[N\mu] = \mathbb{E}[N] \, \mu$: il numero medio di termini moltiplicato per la media di un termine.

## Identità di Wald

::: theorem thm:wald-identity (Identità di Wald)
Siano $X_1, X_2, \dots$ variabili aleatorie indipendenti con una legge comune e media $\mu$, e sia $N$ una variabile aleatoria a valori in $\{0, 1, 2, \dots\}$ con $\mathbb{E}[N] < \infty$, indipendente dalla successione $X_1, X_2, \dots$. Sia $S = X_1 + \cdots + X_N$. Allora
$$ \mathbb{E}[S] = \mathbb{E}[N] \, \mu . $$
Se inoltre $\operatorname{Var}(X_1) = \sigma^2 < \infty$ e $\mathbb{E}[N^2] < \infty$, allora
$$ \operatorname{Var}(S) = \mathbb{E}[N] \, \sigma^2 + \mu^2 \operatorname{Var}(N) . $$
:::

::: proof
Diamo la dimostrazione quando le $X_i$ sono discrete; allora $S$ è discreta, e gli strumenti delle Sezioni 1-4 si applicano alla coppia $(N, S)$. Il caso generale richiede la regola della torre per una $N$ discreta e una $S$ integrabile qualsiasi, che segue nello stesso modo dall'integrale generale di N6.

Fissa $n$ con $\mathbb{P}(N = n) > 0$. L'evento $\{N = n\}$ è indipendente da $(X_1, \dots, X_n)$, quindi
$$ \mathbb{P}(S = s \mid N = n) = \frac{\mathbb{P}(N = n, \, X_1 + \cdots + X_n = s)}{\mathbb{P}(N = n)} = \mathbb{P}(X_1 + \cdots + X_n = s) . $$
Dato $N = n$, la somma $S$ ha la legge di $S_n = X_1 + \cdots + X_n$. Quindi $\mathbb{E}[S \mid N = n] = n\mu$ per il @thm:linearity-expectation, e nello stesso modo $\mathbb{E}\big[\sum_{i \le N} |X_i| \bigm| N = n\big] = n \, \mathbb{E}[|X_1|]$.

La regola della torre richiede $\mathbb{E}[|S|] < \infty$. Per la variabile non negativa $T = \sum_{i \le N} |X_i|$, la dimostrazione del @thm:tower-rule funziona senza alcuna condizione, perché una serie doppia a termini non negativi può essere sommata in qualsiasi ordine. Quindi $\mathbb{E}[T] = \sum_n n \, \mathbb{E}[|X_1|] \, \mathbb{P}(N = n) = \mathbb{E}[N] \, \mathbb{E}[|X_1|] < \infty$. Poiché $|S| \le T$, la variabile $S$ ha valore atteso, e la regola della torre dà $\mathbb{E}[S] = \mathbb{E}[\mathbb{E}[S \mid N]] = \mathbb{E}[N\mu] = \mathbb{E}[N] \, \mu$.

Per la varianza, dato $N = n$ la somma ha varianza $n\sigma^2$, perché le varianze di variabili indipendenti si sommano (@thm:variance-of-sum). Quindi $\mathbb{E}[S^2 \mid N = n] = n\sigma^2 + n^2\mu^2$, e lo stesso argomento con termini non negativi dà $\mathbb{E}[S^2] = \mathbb{E}[N] \sigma^2 + \mu^2 \mathbb{E}[N^2] < \infty$. Ora il @thm:total-variance con $\mathbb{E}[S \mid N] = N\mu$ e $\operatorname{Var}(S \mid N) = N\sigma^2$ dà
$$ \operatorname{Var}(S) = \mathbb{E}[N\sigma^2] + \operatorname{Var}(N\mu) = \mathbb{E}[N] \, \sigma^2 + \mu^2 \operatorname{Var}(N) . $$
:::

::: lean thm:wald-identity
:::

Per il dado e le monete, $\mu = \frac12$, $\sigma^2 = \frac14$, $\mathbb{E}[N] = \frac72$ e $\operatorname{Var}(N) = \frac{35}{12}$, quindi $\operatorname{Var}(H) = \frac78 + \frac{35}{48} = \frac{77}{48}$, come nella Sezione 4.

::: example ex:ce-wald-examples (Somme aleatorie)
1. Un assicuratore prevede $\mathbb{E}[N] = 200$ richieste di risarcimento con varianza $\operatorname{Var}(N) = 200$, come per un conteggio di Poisson (@def:poisson). Le richieste hanno media 1000 euro e deviazione standard 1500 euro. Allora $\mathbb{E}[S] = 200\,000$ euro e $\operatorname{Var}(S) = 200 \cdot 1500^2 + 1000^2 \cdot 200 = 6.5 \cdot 10^8$, una deviazione standard di circa $25\,500$ euro.
2. Una gallina depone $N$ uova, e ogni uovo si schiude con probabilità $p$, indipendentemente. Con il numero dei pulcini nati $K = \mathbf{1}_1 + \cdots + \mathbf{1}_N$, ottieni $\mathbb{E}[K] = p \, \mathbb{E}[N]$ e $\operatorname{Var}(K) = p(1 - p) \, \mathbb{E}[N] + p^2 \operatorname{Var}(N)$. Per un $N$ di Poisson con media $\lambda$, tutti e due valgono $p\lambda$; l'@exr:ce-poisson-split mostra che $K$ è allora di Poisson con media $p\lambda$.
:::

## Quando il numero dei termini dipende dai termini

In molti contesti $N$ non è indipendente dai termini. Un giocatore gioca finché una regola non dice di fermarsi, e la regola guarda i risultati ottenuti fino a quel momento. Il teorema originale di Wald copre anche questo caso. Chiamiamo $N$ un tempo d'arresto quando, per ogni $n$, l'evento $\{N = n\}$ è determinato da $X_1, \dots, X_n$: sai quando fermarti senza guardare il futuro. Wald dimostrò che $\mathbb{E}[S] = \mathbb{E}[N] \, \mu$ vale ancora per un tempo d'arresto $N$ con $\mathbb{E}[N] < \infty$ [@wald1944]. L'idea è scrivere $S = \sum_{i \ge 1} X_i \mathbf{1}_{\{N \ge i\}}$. L'evento $\{N \ge i\}$ è il complementare di $\{N \le i - 1\}$, quindi è determinato da $X_1, \dots, X_{i-1}$, ed è indipendente da $X_i$. Quindi ogni termine ha media $\mu \, \mathbb{P}(N \ge i)$, e la formula della coda (@prop:tail-formula) le somma fino a $\mu \, \mathbb{E}[N]$. L'@exr:ce-wald-proof ti chiede di completare la dimostrazione quando $N$ è limitata.

::: example ex:ce-wald-stopping (Lanci fino al primo sei)
Lancia un dado equilibrato fino al primo 6, e sia $S$ la somma di tutti i lanci, 6 incluso. Il numero di lanci $N$ è un tempo d'arresto con $\mathbb{E}[N] = 6$, quindi $\mathbb{E}[S] = 6 \cdot 3.5 = 21$. Una verifica: gli $N - 1$ lanci precedenti al 6 sono uniformi su $\{1, \dots, 5\}$ con media 3, quindi $\mathbb{E}[S] = 3 \cdot 5 + 6 = 21$.
:::

Ecco un controesempio. Siano $X_1, X_2, \dots$ bit casuali indipendenti con $\mathbb{P}(X_i = 1) = \mathbb{P}(X_i = 0) = \frac12$, e sia $N = 2$ se $X_2 = 1$ e $N = 1$ altrimenti. Questa $N$ guarda avanti: per decidere se fermarsi dopo il primo bit, legge il secondo. Allora $S = X_1 + X_2$ in tutti e due i casi, quindi $\mathbb{E}[S] = 1$. Ma $\mathbb{E}[N] \, \mu = \frac32 \cdot \frac12 = \frac34$. L'identità non vale.

::: pitfall pit:ce-wald-independence (Controlla come $N$ dipende dai termini)
L'identità di Wald richiede $N$ indipendente dai termini, oppure un tempo d'arresto, e $\mathbb{E}[N] < \infty$. Non usare $\mathbb{E}[S] = \mathbb{E}[N] \mu$ per un numero $N$ che guarda i termini futuri, come nel controesempio. E la formula per la varianza richiede l'indipendenza di $N$ dai termini: per un tempo d'arresto può non valere (@exr:ce-random-sum-variance).
:::

::: check chk:ce-random-sums
1. Un autobus trasporta $N$ passeggeri, con $\mathbb{E}[N] = 30$ e $\operatorname{Var}(N) = 25$, e ognuno paga 2 euro. Trova la media e la varianza dell'incasso. E se ogni passeggero paga 2 o 3 euro con probabilità $\frac12$ ognuna, indipendentemente dagli altri?
2. Lancia una moneta equilibrata fino alla prima testa, e sia $S$ il numero di croci. Usa l'identità di Wald con $X_i$ indicatrice di croce al lancio $i$.
3. Sia $N$ il numero del lancio precedente alla prima testa. Perché $N$ non è un tempo d'arresto?
:::
