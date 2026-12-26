---
title: Metriche equivalenti
source: content/N3-real-analysis/02-open-closed/06-mtop-equivalent.md
source_hash: "2bee80ff"
translator: agent
reviewed_by: ""
---

Gli insiemi aperti e le successioni convergenti di uno spazio dipendono dalla sua metrica solo attraverso le palle, e metriche diverse possono dare gli stessi insiemi aperti. Sul piano, $d_1$, $d_2$ e $d_\infty$ danno palle diverse, ma ogni palla di una metrica contiene una palla di ciascuna delle altre metriche con lo stesso centro (@fig:mtop-equivalent-balls).

::: definition def:mtop-equivalent-metrics (Metriche equivalenti)
Due metriche $d$ e $d'$ su un insieme $X$ sono **metriche equivalenti** quando danno gli stessi insiemi aperti.
:::

::: lean def:mtop-equivalent-metrics
:::

::: proposition prop:mtop-equivalent-same-open (Criteri di equivalenza tra metriche)
Per due metriche $d$ e $d'$ su $X$, le seguenti condizioni sono equivalenti:

1. $d$ e $d'$ sono equivalenti;
2. per ogni $x \in X$ e $r > 0$ esiste un $s > 0$ tale che $B_{d'}(x, s) \subseteq B_d(x, r)$, e vale lo stesso con $d$ e $d'$ scambiate;
3. $d$ e $d'$ danno le stesse successioni convergenti con gli stessi limiti.

In particolare, se esistono costanti $a, b > 0$ tali che $a\, d \le d' \le b\, d$, come nell'@eq:ms-comparable, allora $d$ e $d'$ sono equivalenti.
:::

::: proof
Da 1 a 2: la palla $B_d(x, r)$ è aperta per $d$ (@prop:mtop-ball-open), quindi è aperta anche per $d'$ e contiene una palla $B_{d'}(x, s)$. L'altra implicazione è analoga.

Da 2 a 1: sia $U$ aperto per $d$ e sia $x \in U$. Una palla $B_d(x, r)$ è contenuta in $U$ e, per 2, una palla $B_{d'}(x, s)$ è contenuta in $B_d(x, r)$. Dunque $U$ è aperto per $d'$, e il viceversa è analogo.

Da 2 a 3: sia $d'(x_n, x) \to 0$ e $r > 0$. Scegliamo $s$ come in 2. Per $n$ abbastanza grande il punto $x_n$ appartiene a $B_{d'}(x, s)$, quindi a $B_d(x, r)$, e così $d(x_n, x) \to 0$.

Da 3 a 2: supponiamo che 2 non valga per un certo $x$ e $r$, cioè che nessuna palla $B_{d'}(x, s)$ sia contenuta in $B_d(x, r)$. Per ogni $n$ scegliamo $x_n \in B_{d'}(x, 1/n)$ con $d(x_n, x) \ge r$. Allora $x_n \to x$ per $d'$ ma non per $d$, il che contraddice 3.

Per l'ultima affermazione, $B_{d'}(x, a r) \subseteq B_d(x, r)$ e $B_d(x, r/b) \subseteq B_{d'}(x, r)$, quindi 2 vale.
:::

::: lean prop:mtop-equivalent-same-open
:::

::: figure fig:mtop-equivalent-balls {fig=n3-mtop-equivalent-balls width=0.5}
Le palle di raggio 1 centrate nell'origine per $d_1$ (un rombo), $d_2$ (un disco) e $d_\infty$ (un quadrato), con il rombo dentro il disco e il disco dentro il quadrato. Un quadrato di lato $\tfrac12$ sta dentro il rombo, quindi ogni palla di una metrica contiene una palla di ciascuna delle altre metriche.
:::

::: example ex:mtop-equivalent-examples (Metriche equivalenti)
1. Su $\mathbb{R}^n$ le metriche $d_1$, $d_2$ e $d_\infty$ sono equivalenti, poiché $d_\infty \le d_2 \le d_1 \le n\, d_\infty$. Dunque «insieme aperto di $\mathbb{R}^n$» ha un solo significato per tutte e tre.
2. Per ogni metrica $d$, le metriche $d' = \min(d, 1)$ e $d'' = d/(1 + d)$ dell'@exr:ms-truncated-metric sono equivalenti a $d$. Per $d'$, le palle di raggio $r \le 1$ sono quelle di $d$, e il punto 2 della proposizione richiede solo raggi piccoli. Per $d''$, la palla di raggio $r < 1$ è la palla di $d$ di raggio $r/(1 - r)$. Su $\mathbb{R}$ queste metriche sono limitate mentre $d$ non lo è, quindi nessuna disuguaglianza $d \le b\, d'$ vale. Metriche equivalenti possono non essere confrontabili.
3. Su $\mathbb{R}$ la metrica usuale e la metrica discreta non sono equivalenti: l'insieme $\{0\}$ è aperto per la metrica discreta ma non per quella usuale. La successione $1/n$ converge a 0 per la metrica usuale e non ha limite per la metrica discreta.
4. Su $C[0, 1]$ le metriche $d_1$ e $d_\infty$ non sono equivalenti. Le funzioni $x^n$ convergono a $0$ per $d_1$ ma non per $d_\infty$ (@eq:ms-l1-uniform). L'insieme $F$ dell'@ex:mtop-closed-depends è chiuso per una metrica e non per l'altra.
:::

Metriche equivalenti condividono gli insiemi aperti, gli insiemi chiusi, le chiusure, gli insiemi densi e le successioni convergenti, poiché ciascuno di questi è definito a partire dagli insiemi aperti. Possono però non condividere gli insiemi limitati, come mostra il punto 2 dell'esempio. Il Capitolo 3 mostra che possono non condividere nemmeno le successioni di Cauchy. Una proprietà che dipende solo dagli insiemi aperti è una proprietà topologica, e G1 fa degli insiemi aperti il punto di partenza. Le metriche confrontabili dell'@eq:ms-comparable condividono di più: gli insiemi limitati e le successioni di Cauchy.

## Verificare una metrica con un computer

Un computer non può dimostrare che una funzione è una metrica, ma può cercare punti in cui una condizione non vale. Il test seguente verifica le tre condizioni su tutte le coppie e tutte le terne di un elenco finito di punti. Si ammette un piccolo errore $\tau$, poiché il computer approssima i numeri reali.

::: algorithm alg:mtop-axiom-check (Verifica delle condizioni di una metrica)
1. data una funzione $d$, punti $p_1, \dots, p_N$ e una tolleranza $\tau \ge 0$
2. per ogni $i$ e $j$
3. | se $d(p_i, p_j) < -\tau$, oppure $d(p_i, p_j)$ è maggiore di $\tau$ quando $p_i = p_j$ o minore o uguale a $\tau$ quando $p_i \ne p_j$, segnala la positività
4. | se $|d(p_i, p_j) - d(p_j, p_i)| > \tau$, segnala la simmetria
5. | per ogni $k$, se $d(p_i, p_k) > d(p_i, p_j) + d(p_j, p_k) + \tau$, segnala la disuguaglianza triangolare
6. segnala che tutte le condizioni valgono in questi punti
:::

Il test richiede circa $N^3$ valutazioni di $d$. La funzione Go segue l'algoritmo, per punti di un tipo qualsiasi `P`:

```go file=examples/N3/metrics/metrics.go region=check
for _, x := range pts {
    for _, y := range pts {
        dxy := d(x, y)
        if dxy < -tol || (same(x, y) && dxy > tol) || (!same(x, y) && dxy <= tol) {
            return &Violation[P]{"positivity", x, y, zero}
        }
        if math.Abs(dxy-d(y, x)) > tol {
            return &Violation[P]{"symmetry", x, y, zero}
        }
        for _, z := range pts {
            if d(x, z) > dxy+d(y, z)+tol {
                return &Violation[P]{"triangle", x, y, z}
            }
        }
    }
}
return nil
```

Sui punti $0, 1, 2$ di $\mathbb{R}$ il test rifiuta $(x - y)^2$, poiché $(0 - 2)^2 = 4 > 1 + 1$, e rifiuta $|x - 2y|$ per la simmetria. Lo stesso pacchetto contiene una funzione `Ratios` che restituisce il valore minimo e il valore massimo di $d'/d$ sulle coppie di punti. Per $d_1$ rispetto a $d_\infty$ su $\mathbb{R}^4$ i valori restano in $[1, 4]$, come prevede l'@eq:ms-comparable. Per $d/(1 + d)$ rispetto a $d$ il valore minimo tende a 0 per punti lontani, quindi queste due metriche equivalenti non sono confrontabili. I pacchetti successivi del volume usano il test nelle loro verifiche.

::: check chk:mtop-equivalent
1. Trova $s$ tale che $B_{d_\infty}(x, s) \subseteq B_{d_1}(x, r)$ in $\mathbb{R}^3$.
2. La metrica 2-adica su $\mathbb{Q}$ è equivalente alla metrica usuale? Usa la successione $2^n$.
3. Dimostra che le metriche $|x - y|$ e $|x^3 - y^3|$ su $\mathbb{R}$ sono equivalenti ma non confrontabili.
:::
