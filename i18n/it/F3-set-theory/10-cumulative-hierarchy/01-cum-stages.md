---
title: Gli stadi $V_\alpha$
source: content/F3-set-theory/10-cumulative-hierarchy/01-cum-stages.md
source_hash: "110bd7ae"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha costruito gli insiemi ereditariamente finiti a stadi $H_0 \subseteq H_1 \subseteq \dots$, ciascuno uguale all'insieme delle parti del precedente. Ora continuiamo gli stadi oltre $\omega$. In un ordinale limite prendiamo l'unione di tutti gli stadi precedenti.

::: definition def:cum-stage (Stadi della gerarchia cumulativa)
Gli **stadi** $V_\alpha$, uno per ogni ordinale $\alpha$, sono definiti per ricorsione transfinita:
$$
V_0 = \emptyset, \qquad V_{\alpha + 1} = \mathcal{P}(V_\alpha), \qquad V_\lambda = \bigcup_{\alpha < \lambda} V_\alpha \text{ per un ordinale limite } \lambda .
$$ {#eq:cum-stages}
La **gerarchia cumulativa** è la classe $V = \bigcup_{\alpha} V_\alpha$ degli insiemi $x$ tali che $x \in V_\alpha$ per qualche ordinale $\alpha$.
:::

::: lean def:cum-stage
:::

La ricorsione ha tre casi, come nella @prop:tfr-three-cases, e il @thm:tfr-recursion dà una e una sola successione di insiemi che soddisfa l'@eq:cum-stages. Ogni $V_\alpha$ è un insieme, ma $V$ è una classe: la Sezione 10.2 mostra che contiene ogni ordinale, quindi non è un insieme. I primi stadi sono
$$
V_1 = \{\emptyset\}, \qquad V_2 = \{\emptyset, \{\emptyset\}\}, \qquad V_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\} .
$$
La @fig:cum-small-stages rappresenta gli elementi di questi stadi come alberi.

::: figure fig:cum-small-stages {fig=f3-cum-small-stages width=0.9}
Gli elementi di $V_1$, $V_2$ e $V_3$ come alberi. Un insieme è un nodo, e i suoi elementi pendono sotto di esso; l'insieme vuoto è un singolo nodo. Ogni stadio contiene gli alberi dello stadio precedente, e i nuovi alberi sono in colore.
:::

::: proposition prop:cum-stage-transitive (Gli stadi sono transitivi e crescono)
Per tutti gli ordinali $\alpha$ e $\beta$:

1. $V_\alpha$ è transitivo;
2. se $\beta \le \alpha$, allora $V_\beta \subseteq V_\alpha$;
3. se $\beta < \alpha$, allora $V_\beta \in V_\alpha$.
:::

::: proof
Dimostriamo i punti 1 e 2 insieme per induzione su $\alpha$ (@thm:tfr-induction). Per $\alpha = 0$ valgono entrambi, poiché $V_0$ è vuoto.

Sia $\alpha = \gamma + 1$. Sia $y \in x \in V_{\gamma + 1}$. Allora $x \subseteq V_\gamma$, quindi $y \in V_\gamma$, e $y \subseteq V_\gamma$ poiché $V_\gamma$ è transitivo. Quindi $y \in \mathcal{P}(V_\gamma) = V_{\gamma + 1}$, e $V_{\gamma + 1}$ è transitivo. Lo stesso ragionamento mostra che ogni $y \in V_\gamma$ appartiene a $V_{\gamma + 1}$, quindi $V_\gamma \subseteq V_{\gamma + 1}$. Con il punto 2 per $\gamma$, si ottiene $V_\beta \subseteq V_\alpha$ per ogni $\beta \le \alpha$.

Sia $\alpha$ un limite. Un'unione di insiemi transitivi è un insieme transitivo, quindi $V_\alpha$ è transitivo. Ogni $V_\beta$ con $\beta < \alpha$ è uno degli insiemi nell'unione, quindi $V_\beta \subseteq V_\alpha$.

Per il punto 3, sia $\beta < \alpha$. Allora $V_\beta \in \mathcal{P}(V_\beta) = V_{\beta + 1}$, e $V_{\beta + 1} \subseteq V_\alpha$ per il punto 2.
:::

::: lean prop:cum-stage-transitive
:::

I primi stadi sono gli insiemi $H_n$ del Capitolo 1: la ricorsione è la stessa. Quindi $V_\omega = \bigcup_n H_n$ è l'insieme $\mathrm{HF}$ degli insiemi ereditariamente finiti (@def:zfc-hereditarily-finite). Il @thm:zfc-ackermann codifica questi insiemi con i numeri naturali: il codice di $x$ è la somma di $2^{c(y)}$ sugli elementi $y$ di $x$. Con questa codifica, $V_n$ è l'insieme dei codici minori di $|V_n|$.

::: proposition prop:cum-stage-sizes (Le cardinalità degli stadi)
Siano $t(0) = 0$ e $t(n + 1) = 2^{t(n)}$. Allora $|V_n| = t(n)$ per ogni $n \in \omega$, e gli elementi di $V_n$ hanno i codici $0, 1, \dots, t(n) - 1$. Quindi $|V_n|$ vale $0, 1, 2, 4, 16, 65536$ per $n \le 5$. Lo stadio $V_\omega$ è numerabile, e $|V_{\omega + \alpha}| = \beth_\alpha$ per ogni ordinale $\alpha$.
:::

::: proof
Un insieme con $m$ elementi ha $2^m$ sottoinsiemi, quindi $|V_{n+1}| = 2^{|V_n|}$, e $|V_n| = t(n)$ per induzione. Per i codici, si usa di nuovo l'induzione. Gli elementi di $V_{n+1}$ sono i sottoinsiemi di $V_n$. I loro codici sono le somme di potenze distinte $2^c$ con $c < t(n)$, che sono i numeri minori di $2^{t(n)} = t(n + 1)$. Lo stadio $V_\omega$ è un'unione numerabile di insiemi finiti, e i codici di Ackermann elencano i suoi elementi come gli insiemi con codici $0, 1, 2, \dots$. Quindi $V_\omega$ è numerabile, e la dimostrazione non usa l'assioma della scelta. Allora $|V_{\omega + 1}| = 2^{\aleph_0} = \beth_1$, e l'ultima affermazione segue per induzione su $\alpha$ con la @def:crd-beth; l'@exr:cum-v-omega-countable chiede i dettagli.
:::

::: lean prop:cum-stage-sizes
:::

Le grandezze crescono come una torre di potenze di $2$. La @fig:cum-stage-sizes rappresenta $\log_2 \log_2 |V_n|$, perché le grandezze stesse sono troppo diverse per stare in un'unica figura. Lo stadio $V_6$ ha $2^{65536}$ elementi, un numero con 19729 cifre decimali.

::: figure fig:cum-stage-sizes {fig=f3-cum-stage-sizes width=0.7}
Le grandezze $|V_n|$ per $2 \le n \le 5$, rappresentate come $\log_2 \log_2 |V_n|$. Dopo il primo valore $0$, i valori $1, 2, 4$ raddoppiano a ogni passo, quindi su questa scala la torre $4, 16, 65536$ cresce di un fattore $2$ a ogni passo.
:::

La dimostrazione della @prop:cum-stage-sizes è anche un algoritmo. Elenca i codici degli elementi di $V_{n+1}$ a partire da quelli di $V_n$: ogni sottoinsieme di $V_n$ dà un codice.

::: algorithm alg:cum-stage (I codici dello stadio $V_n$)
1. dati: un numero $n \le 5$
2. $v \gets$ la lista vuota
3. ripeti $n$ volte:
4. | $w \gets$ la lista vuota
5. | per ogni sottoinsieme $s$ della lista $v$:
6. | | aggiungi $\sum_{m \in s} 2^m$ a $w$
7. | $v \gets w$, in ordine crescente
8. restituisci $v$
:::

Il pacchetto `examples/F3/hfset` contiene i codici di Ackermann del Capitolo 1, e questo capitolo aggiunge un file al pacchetto. Un sottoinsieme di $v$ è una maschera di bit sulle posizioni in $v$.

```go file=examples/F3/hfset/cum.go region=stage
v := []uint64{} // V_0 is the empty set
for k := 0; k < n; k++ {
    next := make([]uint64, 0, 1<<len(v))
    for mask := uint64(0); mask < 1<<len(v); mask++ { // each subset of V_k
        var c uint64
        for i, m := range v {
            if mask>>i&1 == 1 {
                c |= 1 << m // the member with code m is in the subset: add 2^m
            }
        }
        next = append(next, c)
    }
    sort.Slice(next, func(i, j int) bool { return next[i] < next[j] })
    v = next // V_(k+1) = P(V_k)
}
```

I test verificano che $V_n$ abbia i codici $0, 1, \dots, t(n) - 1$ per $n \le 5$, quindi $|V_5| = 65536$. Per $n = 6$ i codici non entrano in una parola di macchina.

::: check chk:cum-stages
1. $\{\{\{\emptyset\}\}\}$ appartiene a $V_3$? Appartiene a $V_4$? Qual è il suo codice di Ackermann?
2. Quali elementi di $V_3$ non sono in $V_2$?
3. Perché $V_\omega$ non è un elemento di $V_\omega$?
:::
