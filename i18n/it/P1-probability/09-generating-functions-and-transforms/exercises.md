---
title: Esercizi
source: content/P1-probability/09-generating-functions-and-transforms/exercises.md
source_hash: "43ac7472"
translator: agent
reviewed_by: ""
---

::: exercise exr:gf-classic-pgfs {level=1}
Trova la funzione generatrice delle probabilità (fgp) di ogni variabile, e poi la sua media da $G'(1)$. Qui $0 < p < 1$, $q = 1 - p$ e $\lambda > 0$.

1. $X + 1$, dove $X \sim \operatorname{Bin}(n, p)$.
2. $2Y$, dove $Y \sim \operatorname{Poisson}(\lambda)$.
3. Il numero di insuccessi prima del primo successo in prove indipendenti con probabilità di successo $p$.
:::

::: exercise exr:gf-read-pmf {level=1}
Trova la legge e il valore atteso di $X$ a partire dalla sua fgp.

1. $G_X(s) = \frac14 (s + s^2)^2$.
2. $G_X(s) = \dfrac{1}{2 - s}$ per $|s| < 2$.
:::

::: exercise exr:gf-classic-mgfs {level=1}
Trova la funzione generatrice dei momenti (fgm) e l'intervallo in cui è finita.

1. $X \sim \operatorname{Bin}(n, p)$.
2. $X \sim \operatorname{Geom}(p)$.
3. $X$ con densità $\frac12 e^{-|x|}$ su $\mathbb{R}$. Poi trova $\operatorname{Var}(X)$ dalla fgm.
:::

::: exercise exr:gf-dice-three {level=1}
Lancia tre dadi equilibrati. Usa la fgp $\big( \frac16 (s + s^2 + \cdots + s^6) \big)^3$ per trovare la probabilità della somma 9, e confrontala con la somma 10 dell'@ex:gf-three-dice. Nel XVII secolo i giocatori d'azzardo chiedevano perché 10 esca più spesso di 9, dato che tutte e due le somme si ottengono in sei modi come somma di tre facce. Spiega la risposta.
:::

::: exercise exr:gf-normal-sum {level=2}
Siano $X \sim \mathcal{N}(\mu_1, \sigma_1^2)$ e $Y \sim \mathcal{N}(\mu_2, \sigma_2^2)$ indipendenti.

1. Usa le fgm per dimostrare che $X + Y \sim \mathcal{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)$.
2. Trova la legge di $X - Y$.
3. Le altezze di donne e uomini in una popolazione sono $\mathcal{N}(165, 7^2)$ e $\mathcal{N}(178, 8^2)$ in centimetri. Scegli in modo indipendente una donna e un uomo. Esprimi la probabilità che la donna sia più alta usando la funzione di ripartizione della normale standard $\Phi$ (della @def:standard-normal-cdf).
:::

::: exercise exr:gf-exponential-moments {level=2}
Sia $X \sim \operatorname{Exp}(\lambda)$.

1. Trova $\mathbb{E}[X^n]$ dalla fgm.
2. Trova $\mathbb{E}[X^n]$ di nuovo con l'integrazione per parti e induzione su $n$.
3. Trova il terzo momento centrale $\mathbb{E}[(X - 1/\lambda)^3]$.
:::

::: exercise exr:gf-pgf-variance {level=2}
1. Usa la @prop:gf-pgf-moments per trovare la varianza di $\operatorname{Geom}(p)$.
2. Usa la fgp di $\operatorname{NegBin}(r, p)$ nella tabella della @sec:gf-sums per trovare il suo valore atteso e la sua varianza.
:::

::: exercise exr:gf-branching-compute {level=2 compute=true}
Questo esercizio usa il pacchetto `examples/P1/branching` dell'@alg:branching.

1. Esegui `Extinction` e `Frequency` per la legge $(\frac14, \frac14, \frac12)$, e controlla i numeri della @sec:gf-branching.
2. Sia la legge di discendenza $\operatorname{Poisson}(1.5)$, troncata a 20 figli: sposta la massa di $\{20, 21, \ldots\}$ su 20. Calcola $q$, e confrontalo con la frazione di esecuzioni estinte su 10000.
3. Sia la legge di discendenza $\operatorname{Poisson}(1)$. Calcola $1 - q_n$ per $n = 10$, 100 e 1000, e confrontalo con $2/n$. Stima la frazione di esecuzioni ancora vive dopo 100 generazioni.
:::

::: exercise exr:gf-lean-mgf-normal {level=2 lean=true}
In Mathlib, `ProbabilityTheory.mgf X P t` è la fgm $\mathbb{E}[e^{tX}]$ rispetto alla misura `P`, e `HasLaw X (gaussianReal μ v) P` afferma che $X$ ha legge $\mathcal{N}(\mu, v)$. Enuncia la @prop:mgf-normal in Lean, e dimostrala con il teorema `ProbabilityTheory.mgf_gaussianReal`. Di che tipo è la varianza $v$?
:::

::: lean exr:gf-lean-mgf-normal
:::

::: exercise exr:gf-binary-branching {level=2}
In un processo di ramificazione, ogni individuo ha due figli con probabilità $p$ e nessun figlio con probabilità $q = 1 - p$.

1. Trova $G$, $\mu$ e i punti fissi di $G$.
2. Dimostra che la probabilità di estinzione è $\min(1, q/p)$.
3. Per $p = 0.6$, trova la probabilità che il processo si estingua, e la probabilità che si estingua entro la seconda generazione.
:::

::: exercise exr:gf-random-sum-mean {level=2}
Sia $S = X_1 + \cdots + X_N$, dove $N, X_1, X_2, \ldots$ sono variabili aleatorie indipendenti, le $X_i$ hanno tutte la stessa legge, e $N$ e $X_1$ hanno varianze finite.

1. Usa la @prop:gf-random-sum per dimostrare che $\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$.
2. Dimostra che $\operatorname{Var}(S) = \mathbb{E}[N] \operatorname{Var}(X_1) + \operatorname{Var}(N) \, \mathbb{E}[X_1]^2$.
3. Verifica la parte 2 sull'@ex:gf-eggs.
:::

::: exercise exr:gf-extinction-markov {level=3}
Sia $(Z_n)$ un processo di ramificazione con valore atteso $\mu$, e sia $p_1 < 1$.

1. Sia $\mu < 1$. Usa $\mathbb{E}[Z_n] = \mu^n$ e il @thm:markov-inequality per dimostrare che $\mathbb{P}(Z_n \ge 1) \le \mu^n$. Deduci che $q = 1$, e che il tempo medio di estinzione è finito.
2. Sia $\mu = 1$. Dimostra che $G(s) > s$ per $0 \le s < 1$, e deduci $q = 1$ senza il @thm:extinction-probability.
3. Sia $\mu > 1$. Dimostra che $G(s) < s$ per $s$ vicino a 1 con $s < 1$, e deduci che $q < 1$.
:::

::: exercise exr:gf-mgf-sum {level=3}
Siano $X_1, \ldots, X_n$ indipendenti con la stessa legge e con fgm $M$ finita in un intorno di 0, e sia $\bar X = (X_1 + \cdots + X_n)/n$.

1. Dimostra che $M_{\bar X}(t) = M(t/n)^n$.
2. Trova la legge di $\bar X$ per $X_i \sim \mathcal{N}(\mu, \sigma^2)$, e per $X_i \sim \operatorname{Exp}(\lambda)$.
3. Sia $X_i$ di media $m$. Dimostra che $M(t/n)^n \to e^{mt}$ per $n \to \infty$, per ogni $t$ fisso vicino a 0. Che cosa suggerisce questo riguardo a $\bar X$?
:::

::: exercise exr:gf-generation-variance {level=3}
Sia la legge di discendenza con valore atteso $\mu$ e varianza $\sigma^2$, e sia $v_n = \operatorname{Var}(Z_n)$.

1. Deriva due volte $G_{n+1} = G_n \circ G$, e dimostra che $v_{n+1} = \mu^2 v_n + \mu^n \sigma^2$.
2. Deduci che $v_n = \sigma^2 \mu^{n-1} (\mu^n - 1)/(\mu - 1)$ per $\mu \ne 1$, e $v_n = n \sigma^2$ per $\mu = 1$.
3. Sia $p_1 < 1$. Per $\mu = 1$ il valore atteso resta 1 e la varianza cresce. Spiega come questo sia coerente con $q = 1$.
:::

::: exercise exr:gf-loaded-dice-impossible {level=3}
Dimostra che non si possono truccare due dadi in modo che la somma delle loro facce sia uniforme su $\{2, 3, \ldots, 12\}$. Suggerimento: scrivi le fgp come $s \, a(s)$ e $s \, b(s)$ con polinomi di grado al più 5, e considera le radici reali di $a$, $b$ e $1 + s + \cdots + s^{10}$.
:::

::: exercise exr:gf-sicherman-dice {level=3}
Un dado ha facce 1, 2, 2, 3, 3, 4, e un altro dado ha facce 1, 3, 4, 5, 6, 8.

1. Dimostra che la somma di questi due dadi ha la stessa legge della somma di due dadi ordinari. Suggerimento: $s + s^2 + \cdots + s^6 = s (1 + s)(1 + s + s^2)(1 - s + s^2)$.
2. Dimostra che questa è l'unica altra coppia di dadi con facce intere positive e questa legge della somma.
:::

::: exercise exr:gf-family-names {level=4 source=watson1875}
Nel 1873 Francis Galton chiese quale fosse la probabilità che un cognome si estingua [@watson1875]. Ogni uomo trasmette il nome ai suoi figli maschi. Sia il numero dei figli con legge $p_0 = \frac12$ e $p_k = \frac15 (\frac35)^{k-1}$ per $k \ge 1$.

1. Verifica che questa è una legge, e trova la sua fgp e il suo valore atteso.
2. Trova la probabilità $q$ che il nome di un uomo si estingua.
3. Trova la probabilità che un cognome posseduto oggi da $m$ uomini si estingua, se le loro famiglie sono indipendenti.
4. Henry William Watson calcolò $G_n$, e concluse che ogni cognome alla fine si estingue. Trova l'errore in questa conclusione usando il @thm:extinction-probability. David Kendall (1966) racconta la storia [@kendall1966].
:::

## Parliamone

- Spiega a qualcuno come un polinomio possa rappresentare una legge di probabilità, e perché moltiplicare due polinomi significa sommare due variabili aleatorie indipendenti.
- Discuti con un compagno: una popolazione con una media di esattamente 1 figlio per individuo ha dimensione media 1 in ogni generazione, ma se $p_1 < 1$ si estingue con probabilità 1. Come possono essere vere tutte e due le cose?
- Discuti in gruppo quali cognomi nel tuo paese sono comuni e quali sono rari. Il @thm:extinction-probability aiuta a spiegare perché pochi cognomi diventano comuni?
- Piccolo progetto: esegui la simulazione di ramificazione per una legge di discendenza che scegli, disegna a mano la curva $G$ e la scala della @fig:gf-extinction-fixed-point, e mostra tutti e due ad altri.
