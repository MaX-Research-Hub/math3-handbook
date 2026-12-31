---
title: Test, intervalli e molti test
source: content/P2-statistics/06-hypothesis-tests/08-hyt-duality.md
source_hash: "05c47a17"
translator: agent
reviewed_by: ""
---

I dati sul sonno hanno dato l'intervallo $t$ al 95% $[0.70, 2.46]$ nel Capitolo 5 e il valore p 0.0028 per $\mu = 0$ nella @sec:hyt-t-tests. I due risultati concordano: 0 è fuori dall'intervallo e il test rifiuta 0 al livello 0.05. Non è un caso. Un insieme di confidenza è l'insieme dei valori del parametro che una famiglia di test non rifiuta.

## Dualità

::: theorem thm:hyt-duality (Test e insiemi di confidenza)
1. Per ogni $\theta_0 \in \Theta$, sia $A(\theta_0)$ la regione di accettazione di un test di livello $\alpha$ per $H_0 : \theta = \theta_0$. Allora
$$ C(x) = \{\theta_0 \in \Theta : x \in A(\theta_0)\} $$
è un insieme di confidenza di livello $1 - \alpha$.
2. Sia $C(X)$ un insieme di confidenza di livello $1 - \alpha$. Per ogni $\theta_0$, il test che rifiuta $H_0 : \theta = \theta_0$ quando $\theta_0 \notin C(X)$ ha livello $\alpha$.
:::

::: proof
Per la parte 1, $\theta \in C(x)$ vale esattamente quando $x \in A(\theta)$. Quindi per ogni $\theta$,
$$ P_\theta\bigl(\theta \in C(X)\bigr) = P_\theta\bigl(X \in A(\theta)\bigr) \ge 1 - \alpha , $$
dato che il test di $\theta$ rifiuta un $\theta$ vero con probabilità al più $\alpha$. Questa è la @def:cint-confidence-set. Per la parte 2, il test rifiuta un $\theta_0$ vero con probabilità $P_{\theta_0}(\theta_0 \notin C(X)) \le \alpha$.
:::

::: lean thm:hyt-duality
:::

La dimostrazione è di due righe, ma il teorema collega ogni test di questo capitolo a un intervallo e viceversa. La @fig:hyt-duality lo mostra per la varianza di un campione normale. Nel piano $(\sigma^2, s^2)$, il test di $\sigma^2 = \sigma_0^2$ con 9 gradi di libertà accetta quando
$$ 0.300\, \sigma_0^2 \le s^2 \le 2.114\, \sigma_0^2 , $$
dato che $\frac{9 s^2}{\sigma_0^2}$ ha legge $\chi^2(9)$ sotto $H_0$, con $\chi^2_{9, 0.975} = 2.700$ e $\chi^2_{9, 0.025} = 19.023$. Queste regioni formano una fascia. Un taglio verticale della fascia in $\sigma_0^2$ è la regione di accettazione di un test. Un taglio orizzontale in corrispondenza dell'$s^2$ osservato è l'insieme di confidenza. Per le differenze sul sonno, $s^2 = 1.513$, e il taglio è $[0.716, 5.042]$, l'intervallo della @prop:cint-variance-interval.

::: figure fig:hyt-duality {fig=p2-hyt-duality width=1}
La fascia di accettazione dei test di $\sigma^2 = \sigma_0^2$ al livello 0.05 con 9 gradi di libertà, tra le rette $s^2 = 0.300\,\sigma_0^2$ e $s^2 = 2.114\,\sigma_0^2$. Il segmento verticale in $\sigma_0^2 = 2$ è la regione di accettazione $[0.600, 4.227]$ di un test. Il segmento orizzontale in $s^2 = 1.513$ è l'intervallo di confidenza al 95% $[0.716, 5.042]$.
:::

Gli intervalli del Capitolo 5 si ottengono dai test in questo modo. L'intervallo $t$ è l'insieme dei $\mu_0$ che il test t bilaterale accetta. L'intervallo di verosimiglianza è l'insieme dei $\theta_0$ che il test del rapporto di verosimiglianza della @sec:hyt-likelihood-ratio accetta. L'intervallo di Wilson inverte il test del punteggio. Un intervallo riporta più di un test: mostra ogni valore che i dati non rifiutano, non solo uno.

## Molti test

Uno studio che verifica $m$ ipotesi, ognuna al livello $\alpha$, ha una probabilità maggiore di produrre almeno un rifiuto falso. Con 20 test indipendenti su ipotesi nulle vere al livello 0.05, la probabilità di almeno un rifiuto è $1 - 0.95^{20} = 0.64$.

::: definition def:hyt-fwer (Tasso di errore complessivo)
Per test di $m$ ipotesi nulle $H_1, \ldots, H_m$, il **tasso di errore complessivo** è la probabilità che almeno un'ipotesi nulla vera venga rifiutata. Una procedura lo controlla al livello $\alpha$ quando questa probabilità è al più $\alpha$, qualunque sia l'insieme delle ipotesi nulle vere.
:::

::: lean def:hyt-fwer
:::

S22 ha applicato la correzione di Bonferroni: ogni ipotesi si verifica al livello $\frac{\alpha}{m}$. Per la maggiorazione dell'unione (@thm:union-bound), il tasso di errore complessivo è al più $m_0 \cdot \frac\alpha m \le \alpha$, dove $m_0$ è il numero delle ipotesi nulle vere. Questa è la versione per i test della @prop:cint-bonferroni, e Carlo Emilio Bonferroni dimostrò le disuguaglianze che la giustificano nel 1936 [@bonferroni1936]. La correzione rende ogni test molto più severo. Sture Holm trovò nel 1979 una procedura con la stessa garanzia che rifiuta di più [@holm1979].

::: algorithm alg:hyt-holm (Procedura di Holm)
In ingresso: valori p $p_1, \ldots, p_m$ e un livello $\alpha$. In uscita: l'insieme delle ipotesi rifiutate.

1. Ordina i valori p: $p_{(1)} \le p_{(2)} \le \cdots \le p_{(m)}$, con le ipotesi $H_{(1)}, \ldots, H_{(m)}$.
2. Per $j = 1, 2, \ldots, m$: se $p_{(j)} \le \frac{\alpha}{m - j + 1}$, rifiuta $H_{(j)}$; altrimenti fermati.
3. Restituisci le ipotesi rifiutate.
:::

La prima soglia è la soglia di Bonferroni $\frac\alpha m$. Ogni rifiuto elimina un'ipotesi dal conteggio e la soglia successiva divide $\alpha$ per il numero rimasto. La funzione Go `Holm` in `examples/P2/hypothesis` esegue i passaggi.

```go file=examples/P2/hypothesis/hypothesis.go region=holm
m := len(p)
idx := make([]int, m)
for i := range idx {
    idx[i] = i
}
sort.Slice(idx, func(a, b int) bool { return p[idx[a]] < p[idx[b]] })
rej := make([]bool, m)
for k, i := range idx {
    if p[i] > alpha/float64(m-k) {
        break // the first acceptance stops the procedure
    }
    rej[i] = true
}
```

::: proposition prop:hyt-holm (La procedura di Holm controlla il tasso di errore complessivo)
Sia ogni $p_i$ tale che $P(p_i \le u) \le u$ per ogni $u \in [0, 1]$ quando $H_i$ è vera. Allora la procedura di Holm controlla il tasso di errore complessivo al livello $\alpha$, per qualsiasi dipendenza tra i valori p. Rifiuta ogni ipotesi che la correzione di Bonferroni rifiuta.
:::

::: proof
Sia $I_0$ l'insieme delle ipotesi nulle vere, con $m_0 \ge 1$ elementi; se $m_0 = 0$ non c'è rifiuto falso. Sia $E$ l'evento che $p_i > \frac{\alpha}{m_0}$ per ogni $i \in I_0$. Per la maggiorazione dell'unione e l'ipotesi,
$$ P(E^c) \le \sum_{i \in I_0} P\Bigl(p_i \le \frac{\alpha}{m_0}\Bigr) \le m_0 \cdot \frac{\alpha}{m_0} = \alpha . $$
Mostriamo che su $E$ la procedura non rifiuta nessuna ipotesi nulla vera. Sia $j$ la posizione nell'elenco ordinato del più piccolo valore p tra le ipotesi nulle vere. Le $j - 1$ ipotesi che la precedono sono ipotesi nulle false, quindi $j - 1 \le m - m_0$, e $\frac{\alpha}{m - j + 1} \le \frac{\alpha}{m_0}$. Su $E$, $p_{(j)} > \frac{\alpha}{m_0} \ge \frac{\alpha}{m - j + 1}$, quindi la procedura si ferma al passaggio $j$ o prima, e nessuna ipotesi nulla vera viene rifiutata. Così la probabilità di un rifiuto falso è al più $P(E^c) \le \alpha$.

Per la seconda affermazione, la correzione di Bonferroni rifiuta le ipotesi con $p_i \le \frac\alpha m$, che sono le prime nell'elenco ordinato. Ogni soglia $\frac{\alpha}{m - j + 1}$ è almeno $\frac{\alpha}{m}$, quindi la procedura di Holm non si ferma prima di averle tutte rifiutate.
:::

::: lean prop:hyt-holm
:::

L'ipotesi sui $p_i$ vale per il @thm:hyt-p-uniform. Questa è la **procedura di Holm**. La dimostrazione non usa l'indipendenza: la maggiorazione dell'unione vale per qualsiasi evento. Un test Go verifica la seconda affermazione su 2000 insiemi di valori p casuali con un seme fisso.

::: example ex:hyt-ten-p-values (Dieci valori p)
Uno studio confronta dieci misure tra due gruppi e trova i valori p ordinati
$$ 0.001, \; 0.004, \; 0.006, \; 0.009, \; 0.020, \; 0.041, \; 0.12, \; 0.27, \; 0.48, \; 0.81 . $$
Sei di essi sono inferiori a 0.05. La soglia di Bonferroni è 0.005 e ne rifiuta due. Le soglie di Holm sono $\frac{0.05}{10} = 0.005$, $\frac{0.05}{9} = 0.00556$, $\frac{0.05}{8} = 0.00625$ e $\frac{0.05}{7} = 0.00714$. I primi tre valori p passano, e 0.009 non passa, quindi Holm ne rifiuta tre (@fig:hyt-multiple).
:::

::: figure fig:hyt-multiple {fig=p2-hyt-multiple width=1}
I dieci valori p ordinati dell'@ex:hyt-ten-p-values su scala logaritmica, con la soglia di Bonferroni 0.005 (tratteggiata) e le soglie crescenti di Holm $\frac{0.05}{10 - j + 1}$ (a gradini). Bonferroni rifiuta i primi due, Holm i primi tre; il quarto valore p, 0.009, si trova sopra la linea a gradini e ferma la procedura.
:::

::: pitfall pit:hyt-significant-not-important (Significativo non è importante)
Con $n = 10{,}000$ valori e $\sigma = 1$, una media di 0.03 dà $z = \sqrt{10000} \cdot 0.03 = 3$ e il valore p 0.0027. L'effetto è reale ma potrebbe essere troppo piccolo per avere importanza. S22, nel Capitolo 11, avvertiva di non leggere «significativo» come «grande». Riporta la stima e il suo intervallo di confidenza, qui $0.03 \pm 0.0196$, e lascia al lettore il giudizio sulla sua grandezza.
:::

::: check chk:hyt-duality
1. Un intervallo di confidenza al 95% per una media è $[2.1, 3.4]$. Quali valori di $\mu_0$ rifiuta il test bilaterale corrispondente al livello 0.05?
2. Applica la procedura di Holm al livello 0.05 ai valori p 0.010, 0.013, 0.020 e 0.400.
3. Perché la dimostrazione della @prop:hyt-holm non richiede che i valori p siano indipendenti?
:::
