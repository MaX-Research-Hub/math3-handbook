---
title: Quanto è veloce la convergenza
source: content/P1-probability/11-central-limit-theorem/08-clt-berry-esseen.md
source_hash: "8b49a44b"
translator: agent
reviewed_by: ""
---

Il teorema del limite centrale è un enunciato limite: non dice quanto debba essere grande $n$. Per un enunciato relativo a un $n$ fissato, abbiamo bisogno di una maggiorazione dell'errore
$$ D_n = \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| . $$
Gli esempi di questo capitolo suggeriscono che $D_n$ decresce come $\frac{1}{\sqrt n}$ e che la costante dipende dall'asimmetria della legge. Nel 1941 e nel 1942 Andrew Berry e Carl-Gustav Esseen dimostrarono questo fatto, indipendentemente l'uno dall'altro [@berry1941] [@esseen1942].

## La maggiorazione di Berry-Esseen

::: proposition prop:berry-esseen (Maggiorazione di Berry-Esseen)
Siano $X_1, X_2, \ldots$ i.i.d. con media $\mu$, varianza $\sigma^2 > 0$ e terzo momento centrale assoluto finito $\rho = \mathbb{E}\big[|X_1 - \mu|^3\big]$. Sia $Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$. Allora per ogni $n \ge 1$,
$$ \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| \le \frac{C \rho}{\sigma^3 \sqrt n} \qquad \text{con } C = 0.4748 . $$ {#eq:clt-berry-esseen}
:::

::: lean prop:berry-esseen
:::

La dimostrazione confronta le funzioni caratteristiche di $Z_n$ e di $Z$, e una disuguaglianza di Esseen trasforma la loro distanza in una maggiorazione delle funzioni di ripartizione. Si trova nel Volume P3. Il valore della costante ha una lunga storia. Esseen dimostrò la maggiorazione con $C = 7.59$, e molti autori resero la costante più piccola. Il valore $0.4748$ è dovuto a Irina Shevtsova nel 2011 [@shevtsova2011]. Esseen dimostrò inoltre che nessuna costante inferiore a $0.4097$ funziona per tutte le leggi. Il rapporto $\frac{\rho}{\sigma^3}$ non dipende dalle unità di misura ed è almeno 1, per la disuguaglianza di Jensen (@thm:jensen) applicata a $|X_1 - \mu|^2$ e alla funzione convessa $y \mapsto y^{3/2}$.

La maggiorazione vale per ogni $n$, senza ulteriori condizioni. Alcuni valori di $\frac{\rho}{\sigma^3}$:

| legge | $\frac{\rho}{\sigma^3}$ | maggiorazione $\frac{0.4748 \rho}{\sigma^3 \sqrt n}$ per $n = 100$ |
|:---|---:|---:|
| moneta equilibrata, Bernoulli $\frac12$ | 1 | 0.047 |
| dado equilibrato | 1.280 | 0.061 |
| esponenziale | 2.415 | 0.115 |
| Bernoulli $0.1$ | 2.733 | 0.130 |

Per una legge di Bernoulli con parametro $p$, $\frac{\rho}{\sigma^3} = \frac{p^2 + q^2}{\sqrt{pq}}$, che tende a infinito per $p \to 0$. Questo è in accordo con il @pit:clt-small-p: un $p$ piccolo richiede un $n$ grande.

## La maggiorazione è precisa?

La @fig:clt-berry-esseen confronta la distanza effettiva $D_n$ con la maggiorazione per tre leggi. Tutte e tre le distanze decrescono come $\frac{1}{\sqrt n}$, quindi la potenza $\frac12$ nell'@eq:clt-berry-esseen è corretta.

::: figure fig:clt-berry-esseen {fig=p1-berry-esseen width=1}
La distanza $D_n = \sup_x |\mathbb{P}(Z_n \le x) - \Phi(x)|$ in funzione di $n$, su scale logaritmiche, per la legge di Bernoulli con $p = 0.1$, la moneta equilibrata e la legge esponenziale. Le linee tratteggiate sono le maggiorazioni di Berry-Esseen $\frac{0.4748 \rho}{\sigma^3\sqrt n}$. Tutte le linee hanno pendenza $-\frac12$. Per $n = 1000$, $\sqrt n \, D_n$ vale $0.841$, $0.399$ e $0.133$; le maggiorazioni danno $1.298$, $0.475$ e $1.146$.
:::

Per la moneta equilibrata, la maggiorazione è quasi raggiunta. L'errore maggiore è nel salto nella media: per un $n$ pari, $D_n$ è circa la metà di $\mathbb{P}(S_n = \frac n2)$, che vale $\frac12\sqrt{\frac{2}{\pi n}} = \frac{0.399}{\sqrt n}$ per la forma locale del @thm:de-moivre-laplace. La maggiorazione è $\frac{0.4748}{\sqrt n}$. Quindi per le leggi su un reticolo, i salti da soli impongono un errore dell'ordine di $\frac{1}{\sqrt n}$, e non si può fare di meglio.

Per la legge esponenziale, l'errore effettivo è molto minore della maggiorazione. Questa legge ha una densità, quindi non ci sono salti, e l'errore deriva dall'asimmetria. Un'analisi più fine, lo sviluppo di Edgeworth, dà
$$ \mathbb{P}(Z_n \le x) = \Phi(x) - \frac{\gamma}{6\sqrt n}(x^2 - 1)\varphi(x) + o\Big(\frac{1}{\sqrt n}\Big) $$
per una legge con densità e $\gamma = \mathbb{E}[Y^3]$, l'asimmetria della @sec:clt-statement. Il valore massimo di $|x^2 - 1|\varphi(x)$ è $\varphi(0) = 0.399$, in $x = 0$. Per la legge esponenziale $\gamma = 2$, quindi $\sqrt n \, D_n \to \frac{2 \cdot 0.399}{6} = 0.133$, il valore nella figura.

## Misurare la distanza per simulazione

Quando la legge di $S_n$ non ha una formula, possiamo stimare $D_n$ per simulazione. Estrai $m$ copie indipendenti di $Z_n$ e confronta la loro funzione di ripartizione empirica con $\Phi$. La funzione Go `StandardizedSums` in `examples/P1/galton` estrae le copie:

```go file=examples/P1/galton/galton.go region=standardize
z := make([]float64, reps)
scale := sigma * math.Sqrt(float64(n))
for j := range z {
    s := 0.0
    for i := 0; i < n; i++ {
        s += draw(rng)
    }
    z[j] = (s - float64(n)*mu) / scale
}
return z
```

La funzione `SupDistance` calcola la distanza massima tra la funzione di ripartizione empirica di un campione e una data $F$. La funzione empirica salta in ogni valore ordinato $x_{(i)}$ da $\frac{i - 1}{m}$ a $\frac im$, e $F$ è continua e crescente. Quindi la distanza massima è in uno di questi salti, da un lato o dall'altro:

```go file=examples/P1/galton/galton.go region=sup
xs := slices.Clone(samples)
slices.Sort(xs)
m := float64(len(xs))
d := 0.0
for i, x := range xs {
    // The empirical function jumps at x from i/m (or less, at ties) to (i+1)/m.
    d = max(d, float64(i+1)/m-F(x), F(x)-float64(i)/m)
}
return d
```

Con $m = 100000$ copie, il test del pacchetto ha trovato le seguenti distanze. La simulazione aggiunge un rumore dell'ordine di $\frac{1}{\sqrt m} \approx 0.003$, quindi solo le prime due cifre sono significative per i valori più piccoli.

| $n$ | dadi: distanza | dadi: maggiorazione | esponenziale: distanza | esponenziale: maggiorazione |
|---:|---:|---:|---:|---:|
| 1 | 0.1450 | 0.6077 | 0.1587 | 1.1464 |
| 5 | 0.0526 | 0.2718 | 0.0586 | 0.5127 |
| 20 | 0.0277 | 0.1359 | 0.0307 | 0.2563 |
| 100 | 0.0129 | 0.0608 | 0.0144 | 0.1146 |

Ogni distanza è minore della sua maggiorazione, di un fattore tra 4 e 9. Da $n = 5$ a $n = 100$, $n$ cresce di un fattore 20 e le distanze diminuiscono di un fattore $4.1$, vicino a $\sqrt{20} = 4.5$.

::: pitfall pit:clt-rule-of-thirty (La regola dei trenta)
Una regola pratica diffusa afferma che l'approssimazione normale è buona per $n \ge 30$. Per il centro della legge questo è spesso vero. Nelle code è falsa per le leggi asimmetriche. Per la media di 30 variabili esponenziali, l'approssimazione normale dà $\mathbb{P}(Z_{30} > 2.326) \approx 0.0100$. Il valore effettivo è $0.0170$, e la coda inferiore $\mathbb{P}(Z_{30} < -2.326)$ è $0.0034$. Errori di questa entità sono rilevanti in un test al livello dell'1%. La maggiorazione di Berry-Esseen per $n = 30$ è $0.21$, il che non dice niente sulle probabilità dell'ordine di $0.01$. La maggiorazione controlla l'errore assoluto, e una probabilità piccola può avere un errore relativo grande.
:::

::: check chk:clt-berry-esseen
1. Calcola $\frac{\rho}{\sigma^3}$ per la legge uniforme su $[0, 1]$.
2. Quanto deve essere grande $n$ perché la maggiorazione di Berry-Esseen per la moneta equilibrata sia inferiore a $0.01$?
3. Perché la distanza $D_n$ per una legge sui numeri interi non può essere minore di circa la metà del salto più grande della funzione di ripartizione di $Z_n$?
:::
