---
title: Test di permutazione
source: content/P2-statistics/08-rank-permutation-tests/05-perm-permutation.md
source_hash: "f339194f"
translator: agent
reviewed_by: ""
---

I ranghi danno test le cui leggi sotto l'ipotesi nulla si possono tabulare una volta per tutte. Un test di permutazione conserva i valori stessi e calcola la legge sotto l'ipotesi nulla dai dati a disposizione. Si può usare qualsiasi statistica e il livello resta esatto. Questa sezione dimostra il fatto e poi mostra che un campione casuale delle permutazioni mantiene anch'esso il livello esatto.

## Il test esatto

Siano $Z = (Z_1, \dots, Z_N)$ i dati e $T$ una statistica i cui valori grandi sono contro $H_0$. Nel problema a due campioni, $Z$ elenca gli $m$ valori del primo gruppo e poi gli $n$ valori del secondo, e $T(Z)$ potrebbe essere $|\bar X - \bar Y|$.

::: definition def:perm-permutation-test (Test di permutazione)
Il [[p-value|valore p]] di permutazione dei dati $z$ è la frazione delle permutazioni che danno a $T$ un valore almeno pari a quello osservato:
$$ p(z) = \frac{1}{N!} \, \#\{\pi : T(z \circ \pi) \ge T(z)\} . $$
Il **test di permutazione** al livello $\alpha$ rifiuta $H_0$ quando $p(z) \le \alpha$.
:::

::: lean def:perm-permutation-test
:::

Quando $T$ dipende solo da quali valori cadono in ogni gruppo, ognuna delle $\binom{N}{m}$ suddivisioni nasce da $m! \, n!$ permutazioni, e $p(z)$ è una frazione delle suddivisioni. Il valore p è la coda superiore della distribuzione di permutazione di $T$ (@def:perm-permutation-distribution) nel suo valore osservato. Il livello si fonda su un fatto di conteggio.

::: lemma lem:perm-count (Pochi valori stanno in una coda superiore sottile)
Siano $t_1, \dots, t_M$ numeri reali, $q_k = \frac1M \#\{j : t_j \ge t_k\}$, e $\alpha \in (0, 1)$. Allora $\#\{k : q_k \le \alpha\} \le \alpha M$.
:::

::: proof
Se nessun $q_k$ è minore o uguale ad $\alpha$, non c'è niente da dimostrare. Altrimenti, tra i $k$ con $q_k \le \alpha$, scegli $k^*$ con il più piccolo $t_k$. Ogni $k$ così ha $t_k \ge t_{k^*}$, quindi appartiene all'insieme $\{j : t_j \ge t_{k^*}\}$, che ha $M q_{k^*} \le \alpha M$ elementi.
:::

::: lean lem:perm-count
:::

::: theorem thm:perm-exact-level (I test di permutazione hanno il loro livello)
Se $Z$ è interscambiabile sotto $H_0$, allora $P_{H_0}(p(Z) \le \alpha) \le \alpha$ per ogni $\alpha \in (0, 1)$ e per ogni statistica $T$.
:::

::: proof
Sia $\Sigma$ una permutazione aleatoria uniforme, indipendente da $Z$. Per ogni evento $A$, l'interscambiabilità dà $P(Z \circ \Sigma \in A) = \frac{1}{N!} \sum_\sigma P(Z \circ \sigma \in A) = P(Z \in A)$, quindi $Z \circ \Sigma$ ha la legge di $Z$. Quindi
$$ P(p(Z) \le \alpha) = P(p(Z \circ \Sigma) \le \alpha) . $$
Fissa un valore $z$ di $Z$ e scrivi $t_\sigma = T(z \circ \sigma)$. Quando $\pi$ percorre tutte le permutazioni, le percorre anche $\sigma \circ \pi$, quindi $p(z \circ \sigma) = \frac{1}{N!} \#\{\pi : t_\pi \ge t_\sigma\}$. Per il @lem:perm-count con $M = N!$, al più $\alpha N!$ permutazioni $\sigma$ hanno $p(z \circ \sigma) \le \alpha$, e $\Sigma$ è una di queste con probabilità al più $\alpha$. La media rispetto alla legge di $Z$ dà la tesi.
:::

::: lean thm:perm-exact-level
:::

I valori di $T$ possono anche essere uguali, e nessun modello dei dati entra nella dimostrazione. Il prezzo è l'ipotesi: l'interscambiabilità di tutti gli $N$ valori sotto $H_0$.

::: example ex:perm-beans (I fagioli di Sara)
Sara coltiva 8 piante di fagiolo e ne sceglie 4 a caso per ricevere un fertilizzante. Dopo tre settimane le altezze in centimetri sono 31, 32, 30, 28 per le piante trattate e 24, 22, 25, 29 per le altre (le altezze sono simulate, con seme 7). La differenza delle medie è $30.25 - 25 = 5.25$. La @fig:perm-opening elenca tutte le 70 suddivisioni delle 8 altezze in due gruppi di 4. Due di esse danno una differenza di 5.25 o maggiore: la suddivisione osservata e la suddivisione che scambia 28 e 29, che dà 5.75. Il valore p unilaterale è $\frac{2}{70} = 0.029$, e quello bilaterale, con $|\bar x - \bar y|$, è $\frac{4}{70} = 0.057$.
:::

Per le attese dell'autobus dell'@ex:perm-bus-rank-sum, $T = |\bar X - \bar Y| = 0.949$. Ci sono $\binom{27}{12} = 17\,383\,860$ suddivisioni. Un programma che conta le suddivisioni per la somma del primo gruppo, con una tabella che ha come indice la somma in centesimi, trova 1 295 982 suddivisioni con $T \ge 0.949$. Il valore p esatto è 0.075, maggiore di 0.041 del test dei ranghi. La differenza delle medie dà peso ai pochi tempi lunghi, e il gruppo in cui cadono dipende dal caso. Il Capitolo 9 ha permutato la differenza studentizzata dell'@ex:boot-two-sample e ha trovato 0.050, quindi la scelta della statistica conta, e va fatta prima di vedere i dati.

## Il test Monte Carlo

Quasi sempre $N!$ è troppo grande per elencare tutte le permutazioni. Estrai invece $B$ permutazioni casuali.

::: algorithm alg:perm-monte-carlo (Un test di permutazione Monte Carlo)
1. Calcola $t = T(z)$.
2. Per $b = 1, \dots, B$, estrai una permutazione aleatoria uniforme $\Pi_b$ con un [[pseudorandom-generator|generatore]] con seme fissato, e calcola $T_b = T(z \circ \Pi_b)$.
3. Restituisci $\hat p = \frac{1 + \#\{b : T_b \ge t\}}{1 + B}$.
:::

```go file=examples/P2/rank/perm.go region=monte-carlo
t := stat(x, y)
z := slices.Concat(x, y)
m := len(x)
count := 0
for range B {
    rng.Shuffle(len(z), func(i, j int) { z[i], z[j] = z[j], z[i] })
    if stat(z[:m], z[m:]) >= t {
        count++
    }
}
return float64(1+count) / float64(1+B)
```

Il valore p $\hat p$ è una [[monte-carlo-estimator|stima Monte Carlo]] di $p(z)$, con deviazione standard $\sqrt{p(1-p)/B}$ vicina a $p$ (@thm:monte-carlo-error). L'1 al numeratore e al denominatore non serve solo a evitare $\hat p = 0$: mantiene esatto il livello.

::: proposition prop:perm-monte-carlo-valid (Il valore p Monte Carlo è valido)
Se $Z$ è interscambiabile sotto $H_0$ e $\Pi_1, \dots, \Pi_B$ sono permutazioni uniformi indipendenti, indipendenti da $Z$, allora $P_{H_0}(\hat p \le \alpha) \le \alpha$ per ogni $\alpha \in (0, 1)$ e per ogni $B$.
:::

::: proof
Sia $\Sigma$ un'altra permutazione uniforme, indipendente dalle altre. L'applicazione $(\sigma, \pi_1, \dots, \pi_B) \mapsto (\sigma, \sigma \circ \pi_1, \dots, \sigma \circ \pi_B)$ è una biiezione delle $(B+1)$-uple di permutazioni. Quindi $\Sigma, \Sigma \circ \Pi_1, \dots, \Sigma \circ \Pi_B$ sono indipendenti e uniformi. Fissato $Z$, i valori $T(Z \circ \Sigma), T(Z \circ \Sigma \circ \Pi_1), \dots, T(Z \circ \Sigma \circ \Pi_B)$ sono allora i.i.d., quindi interscambiabili. Come nella dimostrazione del @thm:perm-exact-level, $(Z \circ \Sigma, \Pi_1, \dots, \Pi_B)$ ha la legge congiunta di $(Z, \Pi_1, \dots, \Pi_B)$. Quindi $T_0 = T(Z), T_1, \dots, T_B$ sono interscambiabili.

Ora $\hat p = \frac{1}{B+1} \#\{k : T_k \ge T_0\}$, con $k$ da 0 a $B$. Scrivi $q_k$ per la stessa frazione con $T_k$ al posto di $T_0$. Per interscambiabilità $P(q_0 \le \alpha) = P(q_k \le \alpha)$ per ogni $k$, quindi
$$ P(\hat p \le \alpha) = \frac{1}{B+1} E \, \#\{k : q_k \le \alpha\} \le \alpha $$
per il @lem:perm-count con $M = B + 1$.
:::

::: lean prop:perm-monte-carlo-valid
:::

Il Capitolo 9 ha dimostrato la stessa maggiorazione per repliche interscambiabili tutte diverse (@prop:boot-test-level). Qui i valori uguali sono ammessi, e le repliche vengono da permutazioni dei dati. Per le attese dell'autobus, $B = 999$ suddivisioni casuali (generatore numpy, seed 80) hanno dato 67 valori con $T_b \ge 0.949$ e $\hat p = \frac{68}{1000} = 0.068$. La @fig:perm-mc-pvalue mostra come $\hat p$ si assesti vicino al valore esatto 0.075 al crescere di $B$.

::: figure fig:perm-mc-pvalue {fig=p2-perm-mc-pvalue width=0.68}
Il valore p Monte Carlo dei dati dell'autobus in funzione del numero $B$ di suddivisioni casuali, su scala logaritmica, da un'esecuzione di 20 000 suddivisioni (seed 80). La fascia è il valore p esatto 0.0746 più e meno due deviazioni standard $\sqrt{p(1-p)/B}$.
:::

::: pitfall pit:perm-unequal-spread (Medie uguali non bastano per l'interscambiabilità)
Il test di permutazione su $|\bar X - \bar Y|$ è esatto quando le due leggi sono uguali sotto $H_0$. Se la domanda è se le medie sono uguali e le dispersioni possono differire, i valori non sono interscambiabili sotto $H_0$. Allora il livello può essere lontano da $\alpha$, sopra di esso quando il gruppo più piccolo ha la dispersione maggiore. Per quella domanda usa un test costruito per dispersioni disuguali. Il [[welch-test|test di Welch]] del Capitolo 6 è uno, e il test bootstrap del Capitolo 9 è un altro.
:::

::: check chk:perm-permutation
1. Campioni $x = (5, 7)$ e $y = (1, 2)$. Elenca le 6 suddivisioni e trova il valore p di permutazione unilaterale di $\bar x - \bar y$.
2. Con $B = 19$, qual è il più piccolo $\hat p$ possibile?
3. Un test Monte Carlo con $B = 999$ dà $\hat p = 0.04$. Trova la deviazione standard di $\hat p$ come stima di $p(z)$.
:::
