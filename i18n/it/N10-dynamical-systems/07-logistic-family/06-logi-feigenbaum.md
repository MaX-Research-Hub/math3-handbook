---
title: Le costanti di Feigenbaum
source: content/N10-dynamical-systems/07-logistic-family/06-logi-feigenbaum.md
source_hash: "cc196102"
translator: agent
reviewed_by: ""
---

Gli intervalli tra i parametri $\mu_n$ della cascata si riducono di un fattore vicino a $4.67$ a ogni passo. Nel 1975 Feigenbaum trovò lo stesso fattore in altre famiglie di applicazioni con un massimo, come $\mu \sin(\pi x)$, e lo spiegò [@feigenbaum1978]. Questa sezione calcola il fattore con molte cifre e dice che cosa se ne sa.

## Cicli superstabili

I parametri $\mu_n$ sono difficili da calcolare, poiché per $\mu_n$ un ciclo ha moltiplicatore $-1$ e le orbite gli si avvicinano lentamente (@pit:logi-near-flip). C'è una successione migliore. Un ciclo $\{ q_0, \ldots, q_{m-1} \}$ di $f_\mu$ è un **ciclo superstabile** se il suo moltiplicatore $f_\mu'(q_0) \cdots f_\mu'(q_{m-1})$ vale $0$.

::: proposition prop:logi-superstable (Cicli superstabili)
Sia $1 < \mu \le 4$.

1. Un ciclo di $f_\mu$ è superstabile se e solo se contiene $\frac12$. In questo caso è attrattivo, ed è l'unico ciclo attrattivo di $f_\mu$.
2. Per ogni $m \ge 1$, il numero $f_\mu^m(\frac12) - \frac12$ è un polinomio in $\mu$ di grado $2^m - 1$. Quindi ci sono al più $2^m - 1$ parametri $\mu$ per cui $\frac12$ appartiene a un ciclo il cui periodo divide $m$.
:::

::: proof
Il prodotto $f_\mu'(q_0) \cdots f_\mu'(q_{m-1})$ si annulla se e solo se qualche $f_\mu'(q_j) = \mu (1 - 2 q_j)$ si annulla, cioè $q_j = \frac12$. Un moltiplicatore $0$ appartiene a $(-1, 1)$, quindi il ciclo è attrattivo per la @prop:orb-cycle-derivative, e il @cor:logi-one-cycle mostra che nessun altro ciclo è attrattivo.

Per la parte 2, sia $x_0 = \frac12$ e $x_{k+1} = \mu x_k (1 - x_k)$. Allora $x_1 = \frac{\mu}{4}$ ha grado $1$ in $\mu$. Se $x_k$ ha grado $d_k$ e coefficiente direttivo $c_k$, allora $\mu x_k - \mu x_k^2$ ha grado $2 d_k + 1$ e coefficiente direttivo $-c_k^2 \ne 0$. Quindi $d_{k+1} = 2 d_k + 1$ e $d_m = 2^m - 1$. Un polinomio non nullo di grado $2^m - 1$ ha al più $2^m - 1$ radici.
:::

Lungo la cascata, il ciclo di periodo $2^n$ nasce in $\mu_n$ con moltiplicatore $1$, il quadrato del moltiplicatore $-1$ del ciclo da cui proviene. Muore in $\mu_{n+1}$ con moltiplicatore $-1$. In mezzo il moltiplicatore passa per $0$, e lì il ciclo contiene $\frac12$. Indica con $s_n$ questo parametro. Così $s_0 = 2$, dove $p_2 = \frac12$, e l'@exr:logi-superstable-two mostra che $s_1 = 1 + \sqrt5$. Per $n \ge 1$ i parametri si alternano con quelli della cascata, $\mu_n < s_n < \mu_{n+1}$, e hanno lo stesso limite $\mu_\infty$.

## Calcolo dei parametri superstabili

Il parametro $s_n$ è una radice di $G(\mu) = f_\mu^m(\frac12) - \frac12$ con $m = 2^n$. Il metodo di Newton lo trova in fretta, purché tu parta da un valore vicino. La derivata di $G$ viene dalla regola della catena lungo l'orbita: se $x_k = f_\mu^k(\frac12)$ e $x_k'$ è la sua derivata rispetto a $\mu$, allora
$$ x_{k+1} = \mu x_k (1 - x_k) , \qquad x_{k+1}' = x_k (1 - x_k) + \mu (1 - 2 x_k) \, x_k' , $$ {#eq:logi-parameter-derivative}
con $x_0 = \frac12$ e $x_0' = 0$. Per il valore iniziale usiamo proprio la riduzione degli intervalli. Se il rapporto successivo tra gli intervalli è vicino all'ultimo, $\delta_{n-2}$, l'intervallo successivo dovrebbe essere circa $(s_{n-1} - s_{n-2})/\delta_{n-2}$.

::: algorithm alg:logi-superstable (Parametri superstabili)
1. In ingresso: un numero $k \ge 1$.
2. Poni $s_0 \leftarrow 2$, $s_1 \leftarrow 1 + \sqrt5$, $\delta \leftarrow 4$.
3. Per $n = 2, \ldots, k$ esegui i passi da 4 a 6.
4. Poni $m \leftarrow 2^n$ e $\mu \leftarrow s_{n-1} + (s_{n-1} - s_{n-2})/\delta$.
5. Calcola $x_m$ e $x_m'$ con l'@eq:logi-parameter-derivative e poni $\mu \leftarrow \mu - (x_m - \frac12)/x_m'$. Ripeti finché la correzione non è minore di $10^{-15} \mu$.
6. Poni $s_n \leftarrow \mu$ e $\delta \leftarrow (s_{n-1} - s_{n-2})/(s_n - s_{n-1})$.
7. In uscita: $s_0, \ldots, s_k$.
:::

Il valore iniziale è importante. Il polinomio $G$ ha grado $2^m - 1$, e oltre $\mu_\infty$ oscilla in fretta, con radici nei parametri superstabili delle finestre. Se parti da un valore poco preciso, il metodo di Newton può convergere a una di queste. La funzione `Superstable` del pacchetto `logistic` segue l'algoritmo.

```go file=examples/N10/logistic/logistic.go region=superstable
s := []float64{2, 1 + math.Sqrt(5)}
delta := 4.0
for n := 2; n <= k; n++ {
    gap := s[n-1] - s[n-2]
    mu, err := Newton(s[n-1]+gap/delta, 1<<n)
    if err != nil {
        return s, err
    }
    s = append(s, mu)
    delta = gap / (mu - s[n-1])
}
return s[:k+1], nil
```

I test confrontano $s_0, \ldots, s_7$ con valori pubblicati con precisione $10^{-10}$ e verificano che $\frac12$ abbia periodo minimo $2^n$ in $s_n$. Danno i seguenti valori.

| $n$ | $s_n$ | $\delta_n = \dfrac{s_n - s_{n-1}}{s_{n+1} - s_n}$ |
| --- | --- | --- |
| $0$ | $2$ | |
| $1$ | $3.2360679775$ | $4.708943$ |
| $2$ | $3.4985616993$ | $4.680771$ |
| $3$ | $3.5546408628$ | $4.662960$ |
| $4$ | $3.5666673799$ | $4.668404$ |
| $5$ | $3.5692435316$ | $4.668954$ |
| $6$ | $3.5697952937$ | $4.669157$ |
| $7$ | $3.5699134654$ | $4.669191$ |
| $8$ | $3.5699387742$ | $4.669199$ |
| $9$ | $3.5699441946$ | |

I rapporti si stabilizzano a $4.6692$, come mostra la @fig:logi-feigenbaum. Se gli intervalli si riducono di un fattore $\delta$ da un certo punto in poi, la somma degli intervalli dopo $s_n$ è $(s_n - s_{n-1})/(\delta - 1)$. Con $n = 9$ questo dà $\mu_\infty \approx 3.56994567$, in accordo con l'@eq:logi-mu-infinity.

::: figure fig:logi-feigenbaum {fig=n10-logi-feigenbaum panels=2 width=1.0}
I parametri superstabili. (a) Gli intervalli $s_n - s_{n-1}$ per $n = 1, \ldots, 9$ su scala logaritmica. Stanno su una retta di pendenza $-\log_{10} \delta$. (b) I rapporti $\delta_n$ tra intervalli consecutivi, che si stabilizzano a $\delta = 4.6692$ (tratteggiata).
:::

## Il teorema di Feigenbaum

C'è anche un secondo numero. In $s_n$ il punto critico $\frac12$ appartiene al ciclo di periodo $2^n$. Sia $d_n = f_{s_n}^{2^{n-1}}(\frac12) - \frac12$ la distanza da $\frac12$ al punto del ciclo a metà giro. I valori sono $0.30902$, $-0.11640$, $0.045975$, $-0.018326$, $0.0073184$, e i rapporti $d_n/d_{n+1}$ sono $-2.6547$, $-2.5318$, $-2.5087$, $-2.5041$, $-2.5032$, $-2.5030$, e poi $-2.5029$ da $n = 7$ in poi. A ogni passo l'immagine vicino a $\frac12$ si rimpicciolisce di un fattore circa $2.5$ e si capovolge.

::: theorem thm:logi-feigenbaum (Teorema di Feigenbaum)
Esistono costanti
$$ \delta = 4.6692016091\ldots , \qquad \alpha = 2.5029078750\ldots $$ {#eq:logi-feigenbaum}
tali che, per la famiglia logistica,
$$ \frac{s_n - s_{n-1}}{s_{n+1} - s_n} \to \delta , \qquad \frac{d_n}{d_{n+1}} \to -\alpha , $$
e lo stesso vale per $\mu_n$ al posto di $s_n$. I limiti sono gli stessi per ogni famiglia a un parametro di applicazioni lisce con un massimo quadratico che attraversa una cascata di raddoppio del periodo nello stesso modo, come $\mu \sin(\pi x)$.
:::

Il numero $\delta$ è la **costante di Feigenbaum**. Non dimostriamo il teorema, ma possiamo dire da dove vengono le costanti. La @fig:logi-self-similar mostra il motivo: vicino a $\mu_\infty$, il diagramma di biforcazione si ripete su scala più piccola. Ristretta a un intervallo adatto intorno a $\frac12$, l'applicazione $f_\mu^2$ ha un solo punto di piega, un minimo in $\frac12$. Capovolta e ingrandita alla dimensione di partenza, è un'applicazione con un massimo, come $f_\mu$. Quando $\mu$ varia da $s_n$ a $s_{n+1}$, questa applicazione ripete circa quello che ha fatto $f_\mu$ da $s_{n-1}$ a $s_n$. Questo passo definisce un operatore sulle applicazioni, la *rinormalizzazione*
$$ (\mathcal{R} g)(x) = -\alpha \, g\bigl( g(-x/\alpha) \bigr) , $$ {#eq:logi-renormalization}
scritta per applicazioni pari $g$ di $[-1, 1]$ con massimo $g(0) = 1$, dove $\alpha = -1/g(1)$. Feigenbaum osservò che $\mathcal{R}$ ha un punto fisso
$$ g^*(x) = 1 - 1.5276330 \, x^2 + 0.1048152 \, x^4 + \cdots , $$
e che la derivata di $\mathcal{R}$ in $g^*$ ha uno e un solo autovalore fuori dalla circonferenza unitaria. Quell'autovalore è $\delta$, e $\alpha = -1/g^*(1)$. Nessuno dei due numeri dipende dalla famiglia. Una famiglia che attraversa una cascata incontra la varietà stabile di $g^*$, e i parametri $s_n$ si avvicinano all'intersezione al tasso determinato da $\delta$.

Lanford dimostrò con l'aiuto di un calcolatore che $g^*$ esiste e che la derivata ha gli autovalori indicati [@lanford1982]. Una dimostrazione senza calcolatore, e valida per ogni famiglia del teorema, viene dal lavoro di Sullivan, McMullen e Lyubich negli anni novanta, con l'analisi complessa. Le misure di cascate nella convezione dei fluidi e nei circuiti elettrici danno rapporti vicini a $\delta$.

::: figure fig:logi-self-similar {fig=n10-logi-self-similar panels=2 width=1.0}
La somiglianza vicino a $\mu_\infty$. (a) Il diagramma di biforcazione per $3 \le \mu \le \mu_\infty$ e $0.2 \le x \le 0.95$. (b) Il diagramma per $\mu_\infty - (\mu_\infty - 3)/\delta \le \mu \le \mu_\infty$ intorno a $x = \frac12$, dilatato di $\delta$ in orizzontale e di $\alpha$ in verticale, e capovolto. Le due immagini quasi coincidono.
:::

::: check chk:logi-feigenbaum
1. Usa $\mu_3 = 3.544090$, $\mu_4 = 3.564407$ e $\delta \approx 4.669$ per prevedere $\mu_5$.
2. Stima $\mu_\infty$ a partire da $s_2$, $s_3$ e $\delta$.
3. Per $\mu = s_2$, qual è il moltiplicatore del ciclo di periodo $4$, e può $f_{s_2}$ avere un secondo ciclo attrattivo?
:::
