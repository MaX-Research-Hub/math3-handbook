---
title: Valori p
source: content/P2-statistics/06-hypothesis-tests/02-hyt-p-values.md
source_hash: "9b42f867"
translator: agent
reviewed_by: ""
---

Un test al livello 0.05 dà un solo bit: rifiutare o non rifiutare. Due studi possono tutti e due rifiutare, uno con la statistica appena oltre il valore critico e l'altro molto oltre. Il valore p conserva questa informazione. È il più piccolo livello al quale i dati rifiutano.

In tutta la sezione, valori grandi della statistica del test $T$ parlano contro $H_0$, e i test hanno le regioni $R_c = \{T \ge c\}$.

::: definition def:hyt-p-value (Valore p)
Sia $t$ il valore osservato di $T$. Il **valore p** dei dati è
$$ p(t) = \sup_{\theta \in \Theta_0} P_\theta(T \ge t) . $$
Per un'ipotesi nulla semplice $\Theta_0 = \{\theta_0\}$, è la probabilità sotto $H_0$ di un valore di $T$ almeno così estremo come quello osservato.
:::

::: lean def:hyt-p-value
:::

S22 ha definito il valore p come la probabilità di un risultato almeno così estremo come quello osservato, se l'ipotesi nulla è vera. Questa definizione aggiunge l'estremo superiore, che serve per un'ipotesi nulla composta.

Il valore p è il più piccolo livello al quale i dati rifiutano. Il test con regione $R_c$ ha ampiezza $\alpha(c) = \sup_{\Theta_0} P_\theta(T \ge c)$, una funzione non crescente di $c$. I dati rifiutano al livello $\alpha$ quando $t \ge c$ per qualche $c$ con $\alpha(c) \le \alpha$. La scelta $c = t$ è quella più grande che ancora rifiuta, e la sua ampiezza è $\alpha(t) = p(t)$. Quindi i dati rifiutano al livello $\alpha$ esattamente quando $p(t) \le \alpha$.

::: example ex:hyt-coin (Una moneta)
Una moneta dà testa 15 volte su 20 lanci. È sbilanciata verso testa? Sia $X$ il numero di teste, binomiale con parametri 20 e $p$, e testa $H_0 : p \le \frac12$ contro $H_1 : p > \frac12$. Per ogni $c$, $P_p(X \ge c)$ cresce in $p$, quindi l'estremo superiore su $p \le \frac12$ è in $p = \frac12$:
$$ p(15) = \sum_{k=15}^{20} \binom{20}{k} 2^{-20} = \frac{21700}{1048576} = 0.0207 . $$
I dati rifiutano al 5% ma non all'1%. Se la domanda fosse stata «la moneta è equilibrata?», valori molto inferiori a 10 sarebbero anch'essi contro $H_0$. Il valore p bilaterale raddoppia la coda, $0.0414$, perché la legge è simmetrica per $p = \frac12$.
:::

La funzione `BinomialUpper` di `examples/P2/hypothesis` calcola $P(X \ge k)$ dalla beta incompleta regolarizzata, senza somma su $k$.

## La legge di un valore p

Il valore p è una statistica, una funzione dei dati, quindi ha una legge. Quando l'ipotesi nulla è vera, la legge è uniforme, o più spostata verso 1 di quella uniforme.

::: theorem thm:hyt-p-uniform (Valori p sotto l'ipotesi nulla)
Per ogni $\theta \in \Theta_0$ e ogni $u \in [0, 1]$,
$$ P_\theta\bigl(p(T) \le u\bigr) \le u . $$
Se $\Theta_0 = \{\theta_0\}$ e $T$ ha una funzione di ripartizione continua sotto $\theta_0$, allora $p(T)$ ha legge uniforme su $[0, 1]$ sotto $\theta_0$.
:::

::: proof
Fissa $\theta \in \Theta_0$ e poni $G(t) = P_\theta(T \ge t)$. Poiché $p(t) \ge G(t)$ per ogni $t$, l'evento $\{p(T) \le u\}$ è contenuto in $\{G(T) \le u\}$, e basta mostrare che $P_\theta(G(T) \le u) \le u$. Per $u = 1$ non c'è niente da dimostrare, quindi sia $u < 1$.

La funzione $G$ è non crescente, e $G(t) \to 1$ per $t \to -\infty$. Quindi l'insieme $A = \{t : G(t) \le u\}$ è o vuoto o una semiretta verso destra con estremo $t^* = \inf A$. Se $A$ è vuoto, la probabilità è 0. Se $t^* \in A$, allora $A = [t^*, \infty)$ e $P_\theta(T \in A) = G(t^*) \le u$. Se $t^* \notin A$, allora $A = (t^*, \infty)$, e $P_\theta(T > t^*)$ è il limite di $G(s)$ quando $s$ decresce a $t^*$ restando in $A$, un limite di numeri al più $u$.

Ora supponi che $T$ abbia una funzione di ripartizione continua $F$ sotto $\theta_0$, e sia $0 < u < 1$. Allora $G = 1 - F$ è continua, con limiti 1 e 0 in $-\infty$ e $+\infty$. Quindi $A$ non è vuoto, $A = [t^*, \infty)$ è chiuso, e la continuità dà $G(t^*) = u$, poiché $G > u$ a sinistra di $t^*$. Quindi $P_{\theta_0}(p(T) \le u) = G(t^*) = u$ per ogni $u \in (0, 1)$, che è la legge uniforme.
:::

::: lean thm:hyt-p-uniform
:::

La seconda parte è la trasformazione dei quantili di P1 in un'altra forma: $F(T)$ è uniforme quando $F$ è continua (@thm:quantile-transform), e $p(T) = 1 - F(T)$. La prima parte dice che un test che rifiuta quando $p \le \alpha$ ha livello $\alpha$ in ogni modello, discreto o no. La @fig:hyt-p-uniform mostra la legge del valore p sotto l'ipotesi nulla e sotto un'alternativa.

::: figure fig:hyt-p-uniform {fig=p2-hyt-p-uniform width=1}
Istogrammi di 10 000 valori p del test z unilaterale, simulati con un seme fisso. A sinistra: $Z \sim \mathcal N(0, 1)$, l'ipotesi nulla; l'istogramma è piatto. A destra: $Z \sim \mathcal N(2, 1)$; i valori p si addensano vicino a 0, e il 64% di essi è sotto 0.05, la potenza $\Phi(2 - 1.645) = 0.639$.
:::

Sotto un'alternativa, la legge del valore p si sposta verso 0, e la probabilità che $p \le 0.05$ è la potenza del test al livello 0.05.

Per una statistica discreta la disuguaglianza è stretta per la maggior parte degli $u$. Sia $X$ binomiale con parametri 10 e $\frac12$. I valori p $P(X \ge k)$ assumono solo undici valori, e il più grande di essi che è al più 0.05 è $P(X \ge 9) = 0.0107$. Quindi un test che rifiuta quando $p \le 0.05$ ha ampiezza 0.0107, molto inferiore al suo livello. La @sec:hyt-neyman-pearson torna su questo scarto.

## Che cosa non dice un valore p

Nel 2016 l'American Statistical Association ha pubblicato una dichiarazione sui valori p con sei principi [@wasserstein2016]. Il secondo dice che un valore p non misura la probabilità che l'ipotesi studiata sia vera. Non misura nemmeno la probabilità che i dati siano dovuti al caso. Il terzo dice che le decisioni «non dovrebbero basarsi solo sul fatto che un valore p superi una soglia specifica», nelle sue parole. Il quinto dice che un valore p non misura la grandezza di un effetto né l'importanza di un risultato. Il sesto dice: «Di per sé, un valore p non dà una buona misura dell'evidenza a favore di un modello o di un'ipotesi.»

Questi principi seguono dalla definizione. Il valore p è una probabilità che riguarda i dati, calcolata sotto $H_0$, non una probabilità che riguarda $H_0$. Lo stesso effetto dà un valore p più piccolo con più dati.

::: pitfall pit:hyt-p-not-probability (Un valore p non è la probabilità che l'ipotesi nulla sia vera)
Supponi che in un campo di ricerca si facciano test su 1000 ipotesi nulle, di cui 900 vere e 100 false, con test al livello 0.05 e potenza 0.5. Vengono rifiutate circa 45 ipotesi vere e 50 false. Quindi 45 dei 95 rifiuti, il 47%, sono errati, benché ognuno abbia $p \le 0.05$. La probabilità che un'ipotesi nulla rifiutata sia vera dipende da quante ipotesi nulle sono vere fin dall'inizio, cosa che il valore p non sa. Il Capitolo 7 calcola queste probabilità con una legge a priori.
:::

::: check chk:hyt-p-values
1. Un dado dà 6 in 9 lanci su 30. Scrivi il valore p per $H_0 : p = \frac16$ contro $p > \frac16$ come una somma, e indica quale coda usa.
2. Sotto $H_0$ la statistica $T$ ha legge $\mathcal N(0, 1)$, e il test rifiuta per $T$ grandi. Dai il valore p di $t = 2.1$, e la legge di $p(T)$ quando $T \sim \mathcal N(1, 1)$, come funzione di ripartizione.
3. Dieci studi indipendenti verificano ognuno un'ipotesi nulla vera al livello 0.05. Qual è la probabilità che almeno uno riporti $p \le 0.05$?
:::
