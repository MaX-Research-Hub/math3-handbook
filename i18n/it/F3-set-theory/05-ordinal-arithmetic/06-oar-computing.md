---
title: Calcolo con forme normali
source: content/F3-set-theory/05-ordinal-arithmetic/06-oar-computing.md
source_hash: "183bf4b8"
translator: agent
reviewed_by: ""
---

Una forma normale è un oggetto finito quando il suo albero è finito. Allora un programma può confrontare due ordinali, sommarli e moltiplicarli, lavorando sugli alberi e su nient'altro. Questa sezione dà le regole e gli algoritmi, e poi trova l'ordinale $\varepsilon_0$ dove gli alberi smettono di essere finiti.

## Confronto

::: proposition prop:oar-normal-compare (Confronto tra forme normali)
Siano $\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k$ e $\alpha' = \omega^{\beta'_1} \cdot c'_1 + \dots + \omega^{\beta'_m} \cdot c'_m$ in forma normale di Cantor. Allora $\alpha < \alpha'$ esattamente quando vale una delle condizioni seguenti:

1. i termini di $\alpha$ sono i primi $k$ termini di $\alpha'$, e $k < m$;
2. al primo indice $i$ in cui i termini differiscono, $\beta_i < \beta'_i$, oppure $\beta_i = \beta'_i$ e $c_i < c'_i$.
:::

::: proof
Sia $\delta$ la somma dei termini che le due forme condividono all'inizio, così che $\alpha = \delta + \rho$ e $\alpha' = \delta + \rho'$. Per il punto 3 della @prop:oar-add-laws, $\alpha < \alpha'$ esattamente quando $\rho < \rho'$. Nel caso 1, $\rho = 0 < \rho'$. Nel caso 2, siano $\omega^\beta \cdot c$ e $\omega^{\beta'} \cdot c'$ i termini dominanti di $\rho$ e $\rho'$. Se $\beta < \beta'$, allora il @lem:oar-normal-bound dà $\rho < \omega^{\beta + 1} \le \omega^{\beta'} \le \rho'$. Se $\beta = \beta'$ e $c < c'$, il lemma dà $\rho < \omega^\beta \cdot (c + 1) \le \omega^\beta \cdot c' \le \rho'$. I due casi e i loro simmetrici coprono tutte le coppie $\alpha \ne \alpha'$, quindi vale anche il viceversa.
:::

Quindi le forme normali si confrontano come parole in un dizionario, con gli esponenti confrontati secondo la stessa regola, un livello più in basso nell'albero.

::: algorithm alg:oar-compare (Confrontare due forme normali)
1. per $i = 1, 2, \dots$ finché sia $\alpha$ sia $\alpha'$ hanno un termine $i$-esimo
2. | confronta $\beta_i$ con $\beta'_i$ con questo algoritmo; se differiscono, restituisci il risultato
3. | se $c_i \ne c'_i$: restituisci $\alpha < \alpha'$ quando $c_i < c'_i$, e $\alpha > \alpha'$ altrimenti
4. se $\alpha'$ ha più termini: restituisci $\alpha < \alpha'$
5. se $\alpha$ ha più termini: restituisci $\alpha > \alpha'$
6. restituisci $\alpha = \alpha'$
:::

Il pacchetto `examples/F3/cnf` memorizza un ordinale come la lista dei suoi termini, e ogni termine come un esponente, che è a sua volta una tale lista, e un coefficiente. La lista vuota è $0$. La funzione `Compare` è l'@alg:oar-compare:

```go file=examples/F3/cnf/cnf.go region=compare
for i := 0; i < len(a) && i < len(b); i++ {
    if c := Compare(a[i].Exp, b[i].Exp); c != 0 {
        return c // the larger leading exponent wins
    }
    if a[i].Coef != b[i].Coef {
        if a[i].Coef < b[i].Coef {
            return -1
        }
        return +1
    }
}
switch {
case len(a) < len(b):
    return -1 // a is an initial part of b
case len(a) > len(b):
    return +1
}
return 0
```

La ricorsione si ferma perché ogni chiamata scende di un livello negli alberi, e gli alberi sono finiti.

## Somma e prodotto

La somma di due forme normali usa un fatto in più: un ordinale piccolo a sinistra di una potenza di $\omega$ scompare.

::: lemma lem:oar-absorb (Assorbimento)
Se $\xi < \omega^\gamma$, allora $\xi + \omega^\gamma = \omega^\gamma$.
:::

::: proof
Per il punto 6 della @prop:oar-add-laws, $\xi + \omega^\gamma \ge \omega^\gamma$; dimostriamo $\le$ per induzione su $\gamma$. Per $\gamma = 0$, $\xi < 1$ dà $\xi = 0$. Sia $\gamma = \delta + 1$. Allora $\omega^\gamma = \omega^\delta \cdot \omega = \sup_n \omega^\delta \cdot n$, quindi $\xi < \omega^\delta \cdot n$ per un certo $n$. Per il punto 7 della @prop:oar-add-laws,

$$
\xi + \omega^\gamma = \sup_m (\xi + \omega^\delta \cdot m) \le \sup_m \omega^\delta \cdot (n + m) = \omega^\gamma .
$$

Sia $\gamma$ un limite. Allora $\xi < \omega^\delta$ per un certo $\delta < \gamma$, e l'ipotesi induttiva dà $\xi + \omega^\eta = \omega^\eta$ per $\delta \le \eta < \gamma$. Prendendo l'estremo superiore su questi $\eta$ si ottiene $\xi + \omega^\gamma = \omega^\gamma$.
:::

::: lean lem:oar-absorb
:::

::: lemma lem:oar-normal-arith (Somma e prodotto di forme normali)
Sia $\alpha = \omega^{\beta_1} \cdot c_1 + \rho$ in forma normale di Cantor, con $\rho < \omega^{\beta_1}$ il resto dei suoi termini.

1. Se $\beta < \beta_1$ e $c \ge 1$, allora $\omega^\beta \cdot c + \omega^{\beta_1} = \omega^{\beta_1}$. Quindi in una somma $\alpha + \alpha'$, ogni termine di $\alpha$ con esponente minore dell'esponente dominante $\beta'$ di $\alpha'$ viene assorbito, e un termine con esponente $\beta'$ si fonde con il termine dominante di $\alpha'$: $\omega^{\beta'} \cdot c + \omega^{\beta'} \cdot c' = \omega^{\beta'} \cdot (c + c')$.
2. Per un numero naturale $n \ge 1$, $\alpha \cdot n = \omega^{\beta_1} \cdot (c_1 n) + \rho$.
3. Per $\beta \ge 1$, $\alpha \cdot \omega^\beta = \omega^{\beta_1 + \beta}$.
:::

::: proof
1. Il termine $\omega^\beta \cdot c$ è inferiore a $\omega^{\beta + 1} \le \omega^{\beta_1}$; applichiamo il @lem:oar-absorb. I termini di $\alpha$ con esponente minore di $\beta'$ hanno somma un ordinale inferiore a $\omega^{\beta'}$, per il @lem:oar-normal-bound, quindi vengono assorbiti da $\omega^{\beta'}$ e, per associatività, dal termine dominante di $\alpha'$. La fusione è la distributività a sinistra.
2. Per induzione su $n$. Il caso $n = 1$ è chiaro. Allora $\alpha \cdot (n + 1) = \alpha \cdot n + \alpha = \omega^{\beta_1} \cdot (c_1 n) + \rho + \omega^{\beta_1} \cdot c_1 + \rho$, e $\rho + \omega^{\beta_1} \cdot c_1 = \omega^{\beta_1} \cdot c_1$ per il punto 1. La distributività a sinistra dà $\omega^{\beta_1} \cdot (c_1 n + c_1) + \rho$.
3. Per il punto 2 e il @lem:oar-normal-bound, $\omega^{\beta_1} \cdot n \le \alpha \cdot n < \omega^{\beta_1 + 1}$ per ogni $n \ge 1$. Prendendo gli estremi superiori, $\alpha \cdot \omega = \omega^{\beta_1} \cdot \omega = \omega^{\beta_1 + 1}$. Per $\beta \ge 1$ scrivi $\beta = 1 + \beta'$ per il @thm:oar-division. Allora $\alpha \cdot \omega^\beta = \alpha \cdot \omega \cdot \omega^{\beta'} = \omega^{\beta_1 + 1} \cdot \omega^{\beta'} = \omega^{\beta_1 + \beta}$, per il punto 2 della @prop:oar-exp-laws.
:::

::: lean lem:oar-normal-arith
:::

Il punto 1 dà la somma, e i punti 2 e 3 con la distributività a sinistra danno il prodotto:

$$
\alpha \cdot (\omega^{\beta'_1} \cdot c'_1 + \dots + \omega^{\beta'_m} \cdot c'_m) = \alpha \cdot \omega^{\beta'_1} \cdot c'_1 + \dots + \alpha \cdot \omega^{\beta'_m} \cdot c'_m ,
$$

dove ogni $\alpha \cdot \omega^{\beta'_i} \cdot c'_i$ è $\omega^{\beta_1 + \beta'_i} \cdot c'_i$, salvo un ultimo termine con $\beta'_m = 0$ che dà $\alpha \cdot c'_m$.

::: algorithm alg:oar-add (Somma di due forme normali)
1. se $\alpha' = 0$: restituisci $\alpha$
2. sia $\omega^{\beta'} \cdot c'$ il termine dominante di $\alpha'$, e sia $s$ una lista vuota
3. per ogni termine $\omega^\beta \cdot c$ di $\alpha$, in ordine
4. | se $\beta > \beta'$: aggiungi $\omega^\beta \cdot c$ a $s$
5. | se $\beta = \beta'$: aggiungi $\omega^{\beta'} \cdot (c + c')$ e gli altri termini di $\alpha'$ a $s$, e restituisci $s$
6. | se $\beta < \beta'$: aggiungi i termini di $\alpha'$ a $s$, e restituisci $s$
7. aggiungi i termini di $\alpha'$ a $s$, e restituisci $s$
:::

::: algorithm alg:oar-mul (Prodotto di due forme normali)
1. se $\alpha = 0$ o $\alpha' = 0$: restituisci $0$
2. sia $\omega^{\beta_1} \cdot c_1$ il termine dominante di $\alpha$, e $\rho$ il resto di $\alpha$
3. poni $p = 0$
4. per ogni termine $\omega^\beta \cdot c$ di $\alpha'$, in ordine
5. | se $\beta = 0$: poni $p = p + (\omega^{\beta_1} \cdot (c_1 c) + \rho)$, per l'@alg:oar-add
6. | altrimenti: poni $p = p + \omega^{\beta_1 + \beta} \cdot c$, per l'@alg:oar-add
7. restituisci $p$
:::

L'esponente $\beta_1 + \beta$ alla riga 6 è una somma di forme normali, quindi l'@alg:oar-mul chiama l'@alg:oar-add un livello più in basso. In Go:

```go file=examples/F3/cnf/cnf.go region=add
if b.IsZero() {
    return a
}
e := b[0].Exp
var s Ord
for _, t := range a {
    switch c := Compare(t.Exp, e); {
    case c > 0:
        s = append(s, t) // a term above the head of b survives
    case c == 0:
        s = append(s, Term{Exp: e, Coef: t.Coef + b[0].Coef})
        return append(s, b[1:]...)
    default:
        return append(s, b...) // the rest of a is absorbed by b
    }
}
return append(s, b...)
```

```go file=examples/F3/cnf/cnf.go region=mul
if a.IsZero() || b.IsZero() {
    return nil
}
var p Ord
for _, t := range b { // a · (ω^β₁·c₁ + ⋯) = a·ω^β₁·c₁ + ⋯, by left distributivity
    if t.Exp.IsZero() {
        // a · c = ω^α₁·(a₁·c) + the rest of a, for a natural c > 0
        q := append(Ord{{Exp: a[0].Exp, Coef: a[0].Coef * t.Coef}}, a[1:]...)
        p = Add(p, q)
    } else {
        // a · ω^β = ω^(α₁ + β): the lower terms of a are absorbed
        p = Add(p, Ord{{Exp: Add(a[0].Exp, t.Exp), Coef: t.Coef}})
    }
}
return p
```

::: example ex:oar-computing (Un prodotto)
Siano $\alpha = \omega^2 + \omega$ e $\alpha' = \omega \cdot 2 + 3$. Il termine dominante di $\alpha$ è $\omega^2$, e $\rho = \omega$. Il termine $\omega \cdot 2$ di $\alpha'$ dà $\omega^{2 + 1} \cdot 2 = \omega^3 \cdot 2$. Il termine $3$ dà $\omega^2 \cdot 3 + \omega$. Quindi $\alpha \cdot \alpha' = \omega^3 \cdot 2 + \omega^2 \cdot 3 + \omega$. I test del pacchetto confrontano risultati di questo tipo con le leggi: estraggono forme normali casuali e verificano l'associatività di entrambe le operazioni e la distributività a sinistra.
:::

## L'ordinale $\varepsilon_0$

Gli alberi delle forme normali sono finiti fintanto che ogni esponente è minore dell'ordinale a cui appartiene. Il primo ordinale in cui questo non vale è un punto fisso di $\beta \mapsto \omega^\beta$.

::: definition def:oar-epsilon-number (Numero epsilon)
Un **numero epsilon** è un ordinale $\varepsilon$ con $\omega^\varepsilon = \varepsilon$.
:::

::: lean def:oar-epsilon-number
:::

L'applicazione $\beta \mapsto \omega^\beta$ è una funzione normale, per i punti 4 e 7 della @prop:oar-exp-laws. Quindi il @thm:tfr-fixed-point dice che ha punti fissi sopra ogni ordinale, e che il più piccolo è l'estremo superiore delle iterate dell'applicazione. La torre parte da $\omega$:

$$
e_0 = \omega , \qquad e_{n + 1} = \omega^{e_n} , \qquad \varepsilon_0 = \sup \{e_n : n < \omega\} .
$$ {#eq:oar-epsilon-zero}

Quindi $\varepsilon_0$ è il limite di $\omega, \omega^\omega, \omega^{\omega^\omega}, \dots$, come mostra la @fig:oar-epsilon-tower.

::: figure fig:oar-epsilon-tower {fig=f3-oar-epsilon-tower width=0.9}
La torre $\omega$, $\omega^\omega$, $\omega^{\omega^\omega}$ e così via, disegnata come segni sulla retta degli ordinali che si affollano verso $\varepsilon_0$. Ogni segno è $\omega$ elevato al segno precedente. Il primo ordinale dopo tutti questi è $\varepsilon_0$, e $\omega^{\varepsilon_0} = \varepsilon_0$.
:::

::: proposition prop:oar-epsilon-zero (Il più piccolo numero epsilon)
1. $\omega^{\varepsilon_0} = \varepsilon_0$, e ogni numero epsilon $\varepsilon$ soddisfa $\varepsilon_0 \le \varepsilon$.
2. Se $0 < \alpha < \varepsilon_0$, gli esponenti nella forma normale di Cantor di $\alpha$ sono minori di $\alpha$.
3. Quindi ogni ordinale minore di $\varepsilon_0$ è un albero finito di forme normali, come nella @fig:oar-cnf-tree. Viceversa, ogni albero finito in cui gli esponenti in ogni nodo decrescono strettamente è la forma normale di un ordinale minore di $\varepsilon_0$.
:::

::: proof
1. L'ordinale $\varepsilon_0$ è un limite, e gli $e_n$ vi sono cofinali, quindi il punto 7 della @prop:oar-exp-laws dà $\omega^{\varepsilon_0} = \sup_n \omega^{e_n} = \sup_n e_{n + 1} = \varepsilon_0$. Sia $\omega^\varepsilon = \varepsilon$. Nessun numero naturale $n$ soddisfa $\omega^n = n$, quindi $\varepsilon \ge \omega = e_0$. Se $e_n \le \varepsilon$, allora $e_{n + 1} = \omega^{e_n} \le \omega^\varepsilon = \varepsilon$. Quindi ogni $e_n \le \varepsilon$, e $\varepsilon_0 \le \varepsilon$.
2. Sia $\beta_1$ l'esponente dominante. Allora $\omega^{\beta_1} \le \alpha$, e $\beta_1 \le \omega^{\beta_1}$ per il punto 6 della @prop:oar-exp-laws. Se $\beta_1 = \alpha$, allora $\omega^\alpha = \alpha$, un numero epsilon minore di $\varepsilon_0$, che il punto 1 esclude. Quindi gli esponenti sono al più $\beta_1 < \alpha$.
3. Per il punto 2, ogni esponente di $\alpha$ è minore di $\alpha$, ciascuno dei suoi esponenti è a sua volta minore, e così via. Una successione decrescente di ordinali è finita (@prop:wo-basic-facts), quindi ogni ramo dell'albero termina, e l'albero è finito per induzione su $\alpha$. Per il viceversa, usiamo l'induzione sull'altezza dell'albero. L'albero vuoto è $0$. Se gli esponenti di un albero sono minori di $\varepsilon_0$, sono in numero finito, quindi sono tutti minori di un $e_n$. Allora il @lem:oar-normal-bound colloca l'albero sotto $\omega^{\beta_1 + 1} \le \omega^{e_n} = e_{n + 1}$.
:::

::: lean prop:oar-epsilon-zero
:::

Il numero epsilon successivo $\varepsilon_1$ è il limite di $\varepsilon_0 + 1$, $\omega^{\varepsilon_0 + 1}$, $\omega^{\omega^{\varepsilon_0 + 1}}$, e così via. La forma normale di $\varepsilon_0$ è $\omega^{\varepsilon_0}$, un albero che non termina mai. Il pacchetto `examples/F3/cnf` conosce solo alberi finiti, quindi si ferma sotto $\varepsilon_0$.

::: check chk:oar-computing
1. Confronta $\omega^{\omega} \cdot 2 + 1$ con $\omega^{\omega + 1}$, e $\omega^3 \cdot 5 + \omega$ con $\omega^3 \cdot 5 + 7$.
2. Calcola $(\omega^3 + \omega \cdot 2 + 1) + (\omega^2 \cdot 4 + 3)$ e $(\omega + 1) \cdot (\omega + 1) \cdot (\omega + 1)$.
3. $\omega^{\omega^{\omega^\omega}} + 1$ è minore di $\varepsilon_0$? $\varepsilon_0 + 1$ è un numero epsilon?
:::
