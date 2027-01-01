---
title: Valutazione di un polinomio
source: content/C1-numerical-analysis/01-floating-point/07-flp-horner.md
source_hash: "dc30dcb5"
translator: agent
reviewed_by: ""
---

Sviluppa $(x - 2)^9$ con il teorema del binomio:
$$ p(x) = x^9 - 18 x^8 + 144 x^7 - 672 x^6 + 2016 x^5 - 4032 x^4 + 5376 x^3 - 4608 x^2 + 2304 x - 512 . $$
I coefficienti sono memorizzati esattamente. Per $x = 2.01$ la doppia precisione dà $-3.752 \cdot 10^{-12}$, mentre il valore esatto è $10^{-18}$. Questa sezione valuta un polinomio nel modo migliore noto, spiega perché il risultato è comunque sbagliato e fa in modo che sia il programma a dircelo.

## Il metodo di Horner

I coefficienti di un polinomio $p(x) = a_0 + a_1 x + \dots + a_n x^n$ si possono raccogliere uno dentro l'altro:
$$ p(x) = a_0 + x \Bigl( a_1 + x \bigl( a_2 + \dots + x (a_{n - 1} + x a_n) \cdots \bigr) \Bigr) . $$ {#eq:flp-nested}

::: definition def:flp-horner (Metodo di Horner)
Il **metodo di Horner** valuta $p(x) = \sum_{i = 0}^{n} a_i x^{i}$ mediante la ricorrenza
$$ q_n = a_n , \qquad q_i = x \, q_{i + 1} + a_i \quad (i = n - 1, \dots, 0) , $$ {#eq:flp-horner}
e restituisce $q_0 = p(x)$.
:::

::: lean def:flp-horner
:::

Richiede $n$ moltiplicazioni e $n$ addizioni, contro $2n$ moltiplicazioni per la somma dei termini con una potenza corrente $x^{i}$. A. Ostrowski dimostrò nel 1954 per $n \le 4$, e V. Pan nel 1966 per ogni $n$, che nessun metodo con addizioni e moltiplicazioni richiede meno di $n$ moltiplicazioni per ogni polinomio [@knuth1997, Sezione 4.6.4].

::: example ex:flp-horner-hand (Metodo di Horner a mano)
Prendi $p(x) = 2x^3 - 6x^2 + 2x - 1$ in $x = 3$. Allora $q_3 = 2$, $q_2 = 3 \cdot 2 - 6 = 0$, $q_1 = 3 \cdot 0 + 2 = 2$ e $q_0 = 3 \cdot 2 - 1 = 5$, quindi $p(3) = 5$. I numeri $2, 0, 2$ danno il quoziente: $p(x) = (x - 3)(2x^2 + 2) + 5$. Questa è la divisione sintetica, che il Capitolo 2 usa per togliere una radice da un polinomio.
:::

Un caso contrario: la forma $(x - 2)^9$ non è il metodo di Horner. Vicino a $x = 2$ la sottrazione $x - 2$ è esatta per il @lem:flp-sterbenz, quindi questa forma ha un errore relativo al più $\gamma_8$. La forma sviluppata descrive peggio la stessa funzione, come i coefficienti del polinomio di Wilkinson.

## L'errore all'indietro del metodo di Horner

::: theorem thm:flp-horner-backward (Il metodo di Horner è stabile all'indietro)
Siano $a_0, \dots, a_n$ e $x$ numeri di $F$ con $2nu < 1$, e sia $\hat{q}_0$ il valore di $p(x)$ calcolato con l'@eq:flp-horner nel modello standard. Allora
$$ \hat{q}_0 = \sum_{i = 0}^{n} a_i (1 + \theta_i) x^{i} , \qquad \lvert \theta_i \rvert \le \gamma_{2n} , $$ {#eq:flp-horner-backward}
e quindi
$$ \lvert \hat{q}_0 - p(x) \rvert \le \gamma_{2n} \sum_{i = 0}^{n} \lvert a_i \rvert \lvert x \rvert^{i} . $$ {#eq:flp-horner-forward}
:::

::: proof
Ogni passo produce due arrotondamenti: $\hat{q}_i = \bigl( x \hat{q}_{i + 1} (1 + \epsilon_i) + a_i \bigr)(1 + \delta_i)$ con $\lvert \epsilon_i \rvert, \lvert \delta_i \rvert \le u$, e $\hat{q}_n = a_n$. Applica più volte la ricorrenza da $i = n - 1$ fino a $0$:
$$ \hat{q}_0 = \sum_{i = 0}^{n - 1} a_i x^{i} (1 + \delta_i) \prod_{j = 0}^{i - 1} (1 + \epsilon_j)(1 + \delta_j) + a_n x^{n} \prod_{j = 0}^{n - 1} (1 + \epsilon_j)(1 + \delta_j) . $$
Il coefficiente $a_i$ con $i < n$ porta $2i + 1 \le 2n - 1$ fattori, e $a_n$ ne porta $2n$. Per il @lem:nla-gamma ogni prodotto è $1 + \theta_i$ con $\lvert \theta_i \rvert \le \gamma_{2n}$. Il limite sull'errore in avanti segue dalla disuguaglianza triangolare.
:::

::: lean thm:flp-horner-backward
:::

Quindi il valore calcolato è esatto per coefficienti modificati di al più $\gamma_{2n}$, oppure $\gamma_n$ se prodotto e somma vengono fusi in una sola operazione. Il numero di condizionamento di $p(x)$ rispetto a variazioni relative dei coefficienti è
$$ \operatorname{cond}(p, x) = \frac{\sum_{i = 0}^{n} \lvert a_i x^{i} \rvert}{\lvert p(x) \rvert} , $$ {#eq:flp-cond-poly}
e l'@eq:flp-horner-forward è la regola del @thm:flp-forward-backward: l'errore relativo è al più $\gamma_{2n} \operatorname{cond}(p, x)$. Per $(x - 2)^9$ i segni si alternano, quindi la somma è $(x + 2)^9$ e $\operatorname{cond}(p, 2.01) = 401^9 \approx 2.7 \cdot 10^{23}$. Anche $u$ volte questo valore è $3 \cdot 10^{7}$, quindi nessuna cifra è affidabile.

## Un limite d'errore in esecuzione

Il limite dell'@eq:flp-horner-forward è noto prima di eseguire il programma ed spesso è pessimista di un fattore vicino a $n$. Un limite d'errore in esecuzione si calcola invece insieme al valore, a partire dai numeri che via via compaiono [@higham2002, Sezione 5.1]. Per la seconda forma del modello, $t_i = \operatorname{fl}(x \hat{q}_{i + 1})$ soddisfa $t_i (1 + \epsilon_i) = x \hat{q}_{i + 1}$ e $\hat{q}_i (1 + \delta_i) = t_i + a_i$. Quindi
$$ \hat{q}_i = x \hat{q}_{i + 1} + a_i + f_i , \qquad f_i = -\epsilon_i t_i - \delta_i \hat{q}_i , \qquad \lvert f_i \rvert \le u \bigl( \lvert t_i \rvert + \lvert \hat{q}_i \rvert \bigr) . $$
Gli errori $e_i = \hat{q}_i - q_i$ soddisfano $e_n = 0$ e $e_i = x e_{i + 1} + f_i$, quindi $e_0 = \sum_{i = 0}^{n - 1} x^{i} f_i$. Con $\lvert t_i \rvert \le \lvert x \rvert \lvert \hat{q}_{i + 1} \rvert$ al primo ordine questo dà
$$ \lvert \hat{q}_0 - p(x) \rvert \le u \Bigl( 2 \sum_{i = 0}^{n} \lvert \hat{q}_i \rvert \lvert x \rvert^{i} - \lvert \hat{q}_0 \rvert - \lvert \hat{q}_n \rvert \lvert x \rvert^{n} \Bigr) . $$ {#eq:flp-running}
La somma viene calcolata con una ricorrenza di Horner tutta sua, $\mu_n = \lvert \hat{q}_n \rvert / 2$ e $\mu_i = \lvert x \rvert \mu_{i + 1} + \lvert \hat{q}_i \rvert$. Allora $2 \mu_0 - \lvert \hat{q}_0 \rvert$ è l'espressione tra parentesi dell'@eq:flp-running.

::: algorithm alg:flp-horner-running (Metodo di Horner con limite d'errore in esecuzione)
1. $q \leftarrow a_n$, $\mu \leftarrow \lvert q \rvert / 2$
2. per $i = n - 1, \dots, 0$
3. | $q \leftarrow x q + a_i$
4. | $\mu \leftarrow \lvert x \rvert \mu + \lvert q \rvert$
5. restituisci $q$ e il limite $u (2 \mu - \lvert q \rvert)$
:::

Il limite trascura termini dell'ordine di $u^2$, come gli errori di arrotondamento di $\mu$, e raddoppia il lavoro. In Go:

```go file=examples/C1/floating/horner.go region=horner
n := len(a) - 1
p = a[n]
mu := math.Abs(p) / 2
for i := n - 1; i >= 0; i-- {
    p = float64(p*x) + a[i] // float64(): no fused multiply-add
    mu = mu*math.Abs(x) + math.Abs(p)
}
bound = U * (2*mu - math.Abs(p))
return p, bound
```

La conversione `float64(p*x)` impedisce a Go di fondere il prodotto e la somma, così le cifre sono le stesse su ogni processore. Per $(x - 2)^9$ in $x = 2.01$ l'esempio Go stampa il valore, il limite in esecuzione e il valore esatto:

```text
-3.752e-12 2.971e-11 1.000e-18
```

Il valore è sbagliato, ma il programma lo sa: il limite è maggiore del valore. Il limite a priori è $\gamma_{18} \, 4.01^9 \approx 5.4 \cdot 10^{-10}$, diciotto volte più grande. La @fig:flp-horner mostra molti punti vicino a $2$.

::: figure fig:flp-horner {fig=c1-flp-horner width=0.9}
I valori di $(x - 2)^9$ in forma sviluppata calcolati con il metodo di Horner in doppia precisione su 8000 punti di $[1.92, 2.08]$ (punti), in unità di $10^{-10}$. La curva esatta è in colore, tra le linee sottili a più e meno il limite d'errore in esecuzione dell'@alg:flp-horner-running, e ogni valore calcolato si trova tra loro.
:::

Vicino a una radice multipla i valori sono rumore di grandezza circa $u \sum \lvert a_i x^{i} \rvert$. Il Capitolo 2 incontra questo rumore come limite di accuratezza del metodo di Newton e usa il limite in esecuzione per fermarlo.

::: pitfall pit:flp-power-form
Non memorizzare un polinomio con i suoi coefficienti monomiali quando conosci una forma migliore. Mantieni la forma fattorizzata, oppure usa le basi dei Capitoli 3 e 4, che sono ben condizionate su un intervallo.
:::

::: check chk:flp-horner
1. Valuta $p(x) = x^3 - 2x + 5$ in $x = -2$ con il metodo di Horner e trova il quoziente di $p$ per $x + 2$.
2. Quanti arrotondamenti fa il calcolo dell'@eq:flp-horner per un polinomio di grado $n$?
3. Calcola $\operatorname{cond}(p, x)$ dell'@eq:flp-cond-poly per $p(x) = 1 + x + x^2$ in $x = 1$ e spiega il valore.
:::
