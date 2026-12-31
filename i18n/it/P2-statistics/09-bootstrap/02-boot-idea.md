---
title: L'idea del bootstrap
source: content/P2-statistics/09-bootstrap/02-boot-idea.md
source_hash: "26320510"
translator: agent
reviewed_by: ""
---

Siano $X_1, \dots, X_n$ i.i.d. da $F$ e sia $\hat\theta = s(X_1, \dots, X_n)$ una statistica. La sua distribuzione campionaria dipende da $F$, che non conosciamo. Il suo errore standard, la sua distorsione e i quantili di $\hat\theta - \theta$ sono tutti funzionali di $F$. Il bootstrap stima ognuno di essi con il suo valore per sostituzione: la stessa quantità calcolata come se i dati provenissero da $F_n$ (@fig:boot-two-worlds).

::: figure fig:boot-two-worlds {fig=p2-boot-two-worlds width=0.68}
Il mondo reale (in alto) e il mondo bootstrap (in basso). Nel mondo reale una legge ignota $F$ genera il campione e la stima $\hat\theta$. Nel mondo bootstrap la legge empirica $F_n$ dei dati fa da $F$. Genera campioni bootstrap e repliche $\hat\theta^*$, e se ne possono produrre quante se ne vogliono.
:::

## Campioni bootstrap e legge bootstrap

D'ora in poi i dati $x_1, \dots, x_n$ sono fissi. Scrivi $P^*$, $E^*$ e $\operatorname{Var}^*$ per la probabilità, la media e la varianza di un'estrazione da $F_n$, dati i dati.

::: definition def:boot-bootstrap-law (Campione bootstrap e legge bootstrap)
Un **campione bootstrap** è un campione $X_1^*, \dots, X_n^*$ i.i.d. da $F_n$: ogni $X_j^* = x_{J_j}$, dove $J_1, \dots, J_n$ sono indipendenti e uniformi su $\{1, \dots, n\}$. Il valore $\hat\theta^* = s(X_1^*, \dots, X_n^*)$ è una **replica bootstrap** di $\hat\theta$. La sua legge sotto $P^*$ è la **legge bootstrap** di $\hat\theta$. Il **bootstrap** stima una proprietà della distribuzione campionaria di $\hat\theta$ con la stessa proprietà della legge bootstrap.
:::

::: lean def:boot-bootstrap-law
:::

Un campione bootstrap si chiama anche **ricampionamento**. È determinato dai conteggi $M_i = \#\{j : J_j = i\}$, il numero di copie di $x_i$. Il vettore $(M_1, \dots, M_n)$ ha legge multinomiale con $n$ prove e probabilità $\frac1n$, quindi un ricampionamento con conteggi $m_1, \dots, m_n$ ha probabilità
$$ \frac{n!}{m_1! \cdots m_n!} \cdot \frac{1}{n^n} . $$ {#eq:boot-multinomial}

::: theorem thm:boot-distinct-resamples (Il numero di ricampionamenti distinti)
Conta come uguali due ricampionamenti che hanno gli stessi conteggi $(m_1, \dots, m_n)$. Allora ci sono $\binom{2n - 1}{n}$ ricampionamenti distinti di $n$ punti.
:::

::: proof
Un ricampionamento è un vettore di interi $m_i \ge 0$ con $m_1 + \dots + m_n = n$. Scrivilo come una fila di $n$ stelle e $n - 1$ barre: $m_1$ stelle, una barra, $m_2$ stelle, una barra, e così via. Ogni vettore dà una fila di $2n - 1$ simboli, e ogni fila con $n$ stelle dà un vettore. Una fila è determinata dalle posizioni delle sue $n$ stelle tra le $2n - 1$ posizioni, quindi ci sono $\binom{2n-1}{n}$ file.
:::

::: lean thm:boot-distinct-resamples
:::

Per $n = 3$ ci sono 10 ricampionamenti distinti, per $n = 10$ ce ne sono 92378, e per $n = 20$ circa $6.9 \cdot 10^{10}$. Il ricampionamento più probabile è quello uguale ai dati, con tutti i conteggi pari a 1, ma anche questo ha probabilità piccola: $\frac{n!}{n^n}$, che vale $0.00036$ per $n = 10$.

::: example ex:boot-three-points (Tutti i ricampionamenti di tre punti)
Prendi i dati 1, 2, 6, con $\bar x = 3$ e $\hat\sigma^2 = \frac{4 + 1 + 9}{3} = \frac{14}{3}$. Per l'@eq:boot-multinomial, il ricampionamento 1, 2, 6 ha probabilità $\frac{3!}{27} = \frac{6}{27}$. Un ricampionamento con conteggi 2, 1, 0 in qualche ordine ha probabilità $\frac{3}{27}$, e un ricampionamento con un valore ripetuto tre volte ha probabilità $\frac{1}{27}$. La @fig:boot-exact-n3 mostra le dieci medie dei ricampionamenti. La legge bootstrap di $\bar x^*$ ha media
$$ E^* \bar X^* = \tfrac{1}{27}\big( 1 + 2 + 6 \big) + \tfrac{3}{27}\big( \tfrac43 + \tfrac53 + \tfrac83 + \tfrac{10}{3} + \tfrac{13}{3} + \tfrac{14}{3} \big) + \tfrac{6}{27} \cdot 3 = 3 $$
e varianza $\frac{14}{9} = \frac{\hat\sigma^2}{3}$. Non è un caso: le $X_j^*$ sono i.i.d. con media $\bar x$ e varianza $\hat\sigma^2$ sotto $P^*$, quindi $E^* \bar X^* = \bar x$ e $\operatorname{Var}^* \bar X^* = \frac{\hat\sigma^2}{n}$ per ogni insieme di dati.
:::

::: figure fig:boot-exact-n3 {fig=p2-boot-exact-n3 width=0.68}
La legge bootstrap esatta della media dei dati 1, 2, 6. Ogni asta corrisponde a uno dei 10 ricampionamenti distinti, scritto accanto: sta sulla sua media e ha altezza $27 P^*$.
:::

Quindi per la media l'errore standard bootstrap è $\frac{\hat\sigma}{\sqrt n}$, il valore per sostituzione di $\frac{\sigma}{\sqrt n}$ (@prop:boot-plug-in-variance). Per una statistica come la mediana non esiste una formula, e i ricampionamenti sono troppi per elencarli tutti quando $n$ supera circa 15.

## L'approssimazione Monte Carlo

Approssimiamo la legge bootstrap campionando da essa, con il [[monte-carlo-estimator|metodo di Monte Carlo]] di P1 (@def:monte-carlo-estimator). Un computer estrae $B$ campioni bootstrap indipendenti e calcola le repliche $\hat\theta_1^*, \dots, \hat\theta_B^*$. Il loro istogramma approssima la legge bootstrap, come nella @fig:boot-opening. Il pacchetto Go di questo capitolo estrae un ricampionamento con un generatore con seme fissato:

```go file=examples/P2/bootstrap/bootstrap.go region=resample
n := len(x)
xs := make([]float64, n)
for i := range xs {
    xs[i] = x[rng.IntN(n)]
}
return xs
```

La funzione `Replicates` la chiama $B$ volte e applica la statistica. Il risultato contiene quindi due errori. L'errore statistico è la differenza tra la legge bootstrap e la vera distribuzione campionaria. Deriva dal fatto che $F_n \ne F$, e solo più dati lo riducono. L'errore Monte Carlo è la differenza tra le $B$ repliche e la legge bootstrap. Deriva dal fatto che $B < \infty$, e più calcoli lo riducono.

::: proposition prop:boot-mc-error (I due errori)
Fissa $x \in \mathbb{R}$. Sia $G_n(x) = P^*(\hat\theta^* - \hat\theta \le x)$, la stima bootstrap di $P(\hat\theta - \theta \le x)$, e sia $\hat G_B(x) = \frac1B \#\{b : \hat\theta_b^* - \hat\theta \le x\}$ la sua stima di Monte Carlo. Dati i dati,
$$ E\big(\hat G_B(x) \mid \text{dati}\big) = G_n(x) , \qquad \operatorname{Var}\big(\hat G_B(x) \mid \text{dati}\big) = \frac{G_n(x)(1 - G_n(x))}{B} \le \frac{1}{4B} . $$
Con i dati aleatori, $\operatorname{Var} \hat G_B(x) = \operatorname{Var} G_n(x) + \frac1B E\big[G_n(x)(1 - G_n(x))\big]$.
:::

::: proof
Dati i dati, gli indicatori $\mathbf{1}\{\hat\theta_b^* - \hat\theta \le x\}$ sono variabili di Bernoulli indipendenti con parametro $G_n(x)$. Quindi $B \hat G_B(x)$ è binomiale con $B$ prove, da cui la media e la varianza condizionate, e $p(1 - p) \le \frac14$. La legge della varianza totale (@thm:total-variance) dà
$$ \operatorname{Var} \hat G_B(x) = E\big[\operatorname{Var}(\hat G_B(x) \mid \text{dati})\big] + \operatorname{Var}\big(E(\hat G_B(x) \mid \text{dati})\big) , $$
che è l'ultima formula.
:::

::: lean prop:boot-mc-error
:::

Il primo termine non dipende da $B$, e il secondo decresce come $\frac1B$. Quindi una volta che $B$ è grande rispetto a $n$, aggiungere ricampionamenti non serve: l'errore statistico domina.

::: pitfall pit:boot-no-new-data (Il ricampionamento non produce nuovi dati)
I campioni bootstrap non contengono informazioni oltre quelle dei dati. La legge bootstrap di $\hat\theta^*$ è centrata vicino a $\hat\theta$, non vicino a $\theta$, quindi la media delle repliche non è una stima migliore di $\theta$. Il bootstrap stima la dispersione e la forma dell'errore $\hat\theta - \theta$, non il valore di $\theta$.
:::

::: check chk:boot-idea
1. Quanti ricampionamenti distinti ha un campione di 4 valori distinti? Qual è la probabilità del ricampionamento uguale ai dati?
2. Un ricampionamento di 10 punti ha conteggi $(2, 2, 1, 1, 1, 1, 1, 1, 0, 0)$. Qual è la sua probabilità?
3. Dati i dati, quanto deve essere grande $B$ perché la deviazione standard di Monte Carlo di $\hat G_B(x)$ sia al più 0.005 per ogni $x$?
:::
