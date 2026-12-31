---
title: Prove, compleanni e figurine
source: content/D1-discrete-mathematics/15-probability/06-birthdays-coupons.md
source_hash: "36eb918b"
translator: agent
reviewed_by: ""
---

Questa sezione applica gli strumenti del capitolo a quattro esperimenti classici. Prove indipendenti danno le distribuzioni binomiale e geometrica. Il problema del compleanno e il collezionista di figurine sono due domande su estrazioni casuali con ripetizione, ed entrambe hanno risposte che sorprendono quasi tutti.

## La distribuzione binomiale

Siano date $n$ prove indipendenti, ciascuna con probabilità di successo $q$, nello spazio prodotto della Sezione 3. Sia $X$ il numero di successi.

::: proposition prop:dp-binomial (La distribuzione binomiale)
Per $k = 0, 1, \dots, n$,
$$ \mathbb{P}(X = k) = \binom{n}{k} q^k (1 - q)^{n - k} . $$
La media di $X$ è $nq$ e la sua varianza è $nq(1 - q)$.
:::

::: proof
Un esito è una parola di lunghezza $n$ su $\{0, 1\}$, e una parola con $k$ uni ha peso $q^k (1 - q)^{n - k}$. Per il @thm:count-subsets ci sono $\binom{n}{k}$ parole di questo tipo. La media e la varianza derivano dall'@ex:dp-variance-trials.
:::

::: lean prop:dp-binomial
:::

Le probabilità hanno somma $(q + (1 - q))^n = 1$ per il teorema binomiale. Questa è la distribuzione binomiale $\operatorname{Bin}(n, q)$, e la @fig:binomial-bars la rappresenta per $n = 10$.

::: figure fig:binomial-bars {fig=d1-binomial-bars width=1.0}
Le distribuzioni binomiali per $n = 10$ e probabilità di successo $q = 0.2$, $0.5$ e $0.8$. Ogni barra è $\mathbb{P}(X = k)$. Il picco si trova vicino alla media $nq$, indicata da un triangolo. Il caso $q = 0.8$ è il caso $q = 0.2$ allo specchio, poiché successi e insuccessi si scambiano.
:::

## In attesa di un successo

Ora sia $W$ il numero della prova con il primo successo, in una lunga serie di prove. Il primo successo arriva alla prova $k$ esattamente quando le prime $k$ prove falliscono, quindi
$$ \mathbb{P}(W > k) = (1 - q)^k \qquad \text{e} \qquad \mathbb{P}(W = k) = (1 - q)^{k - 1} q . $$ {#eq:dp-geometric}
Questa è la distribuzione geometrica. In uno spazio di $n$ prove, $W$ è definita solo quando almeno una prova riesce. Quindi consideriamo $W_n = \min(W, n + 1)$, che vale $n + 1$ quando tutte le $n$ prove falliscono. Una somma di indicatrici dà la sua media.

::: proposition prop:dp-tail-sum (Medie dalle code)
Una variabile aleatoria $Y$ a valori in $\{0, 1, \dots, m\}$ soddisfa $\mathbb{E}[Y] = \sum_{k=0}^{m-1} \mathbb{P}(Y > k)$. In particolare
$$ \mathbb{E}[W_n] = \sum_{k=0}^{n} (1 - q)^k = \frac{1 - (1 - q)^{n+1}}{q} . $$
:::

::: proof
Per ogni esito, $Y = \sum_{k=0}^{m-1} \chi_{\{Y > k\}}$, poiché esattamente $Y$ indicatrici valgono 1: quelle con $k < Y$. Prendi il valore atteso per linearità. Per $W_n$, con $m = n + 1$, l'evento $\{W_n > k\}$ è «le prime $k$ prove falliscono» per $k \le n$, e la somma geometrica dà la forma chiusa.
:::

::: lean prop:dp-tail-sum
:::

Al crescere di $n$, $\mathbb{E}[W_n]$ aumenta verso $1/q$. Quindi, a lungo andare, si attendono $1/q$ prove per un successo di probabilità $q$: in media 6 lanci di un dado per ottenere un 6. Uno spazio con infiniti esiti contiene tutta la successione di prove e dà esattamente $\mathbb{E}[W] = 1/q$. P1 costruisce questi spazi, e useremo il valore $1/q$ più avanti.

## Il problema del compleanno

Quante persone devono trovarsi in una stanza perché sia probabile che due di loro abbiano lo stesso compleanno? Supponi che ci siano $N$ compleanni ugualmente probabili, $N = 365$, e che le persone siano indipendenti. Gli $n$ compleanni formano una parola di lunghezza $n$ su $N$ lettere, e tutte le parole hanno lo stesso peso $N^{-n}$.

::: proposition prop:birthday (Il problema del compleanno)
La probabilità che $n$ persone abbiano $n$ compleanni diversi è
$$ q_n = \frac{N (N - 1) \cdots (N - n + 1)}{N^n} = \prod_{i=0}^{n-1} \Bigl(1 - \frac{i}{N}\Bigr) \le \exp\Bigl(-\frac{n(n - 1)}{2N}\Bigr) . $$ {#eq:dp-birthday}
Il numero atteso di coppie di persone con lo stesso compleanno è $\binom{n}{2} / N$.
:::

::: proof
Le parole con $n$ lettere diverse sono le iniezioni da $n$ persone in $N$ giorni, e ce ne sono $N^{\underline{n}}$ per il @thm:count-injections. Dividi per $N^n$. Per la stima, usa $1 - x \le e^{-x}$ per ogni fattore, e $0 + 1 + \dots + (n - 1) = n(n - 1)/2$. Per le coppie, sia $A_{ij}$ l'evento che le persone $i$ e $j$ condividano il compleanno. La sua probabilità è $1/N$, e l'@eq:dp-count-mean somma $\binom{n}{2}$ termini di questo tipo.
:::

::: lean prop:birthday
:::

Per $N = 365$, la probabilità $1 - q_n$ di un compleanno in comune supera $1/2$ per $n = 23$, dove vale circa $0.507$. Con 23 persone ci sono $\binom{23}{2} = 253$ coppie, e ogni coppia coincide con probabilità $1/365$, quindi in media coincidono $0.69$ coppie. La @fig:birthday-curve mostra tutta la curva, che cresce rapidamente: con 50 persone un compleanno in comune è quasi certo. La stima spiega il motivo. Una collisione diventa probabile quando $n^2$ è confrontabile con $N$, quindi dopo circa $\sqrt{N}$ estrazioni, non $N$.

::: figure fig:birthday-curve {fig=d1-birthday-curve width=0.9}
La probabilità $1 - q_n$ che fra $n$ persone ce ne siano due con lo stesso compleanno, per $N = 365$. La curva tratteggiata, la stima dal basso $1 - \exp(-n(n-1)/730)$ dell'@eq:dp-birthday, le è quasi sovrapposta. I punti sono stime dell'@alg:simulate-finite con $T = 20\,000$ esecuzioni. La probabilità supera $1/2$ per $n = 23$.
:::

La simulazione estrae compleanni finché uno si ripete:

```go file=examples/D1/simulate/simulate.go region=birthday
seen := make([]bool, days)
for i := 0; i < n; i++ {
    d := r.IntN(days) // the birthday of person i
    if seen[d] {
        return true
    }
    seen[d] = true
}
return false
```

## Il collezionista di figurine

Ogni scatola di cereali contiene una figurina di uno tra $n$ tipi, ciascun tipo con probabilità $1/n$, in modo indipendente. Quante scatole devi comprare in media per collezionare tutti e $n$ i tipi? Sia $T$ questo numero di scatole. Indichiamo con $H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$ l'$n$-esimo numero armonico.

::: proposition prop:coupon-collector (Il collezionista di figurine)
Il numero atteso di scatole è $\mathbb{E}[T] = n H_n$.
:::

::: proof
Suddividi le scatole in fasi. La fase $i$, per $i = 0, 1, \dots, n - 1$, inizia quando hai $i$ tipi e termina con la scatola che porta un nuovo tipo. Sia $T_i$ il numero di scatole nella fase $i$, quindi $T = T_0 + T_1 + \dots + T_{n-1}$. Nella fase $i$ ogni scatola porta un nuovo tipo con probabilità $(n - i)/n$, indipendentemente dalle scatole precedenti. Quindi $T_i$ è un tempo di attesa per un successo con questa probabilità, e la sua media è $n/(n - i)$. Per linearità,
$$ \mathbb{E}[T] = \sum_{i=0}^{n-1} \frac{n}{n - i} = n \Bigl(\frac{1}{n} + \frac{1}{n - 1} + \dots + \frac{1}{1}\Bigr) = n H_n . $$
:::

::: lean prop:coupon-collector
:::

Le ultime fasi sono le più lente: l'ultimo tipo da solo richiede in media $n$ scatole. Il Capitolo 16 mostra che $H_n$ è compreso tra $\ln n$ e $\ln n + 1$, quindi $\mathbb{E}[T]$ è vicino a $n \ln n$. Per $n = 50$ tipi, $\mathbb{E}[T] = 50 H_{50} \approx 225$. La @fig:coupon-collector confronta la formula con una simulazione.

::: figure fig:coupon-collector {fig=d1-coupon-collector width=0.9}
(a) Il numero atteso di scatole $n H_n$ per $n$ tipi di figurine (linea continua), la curva $n \ln n$ (tratteggiata) e medie simulate di 2000 esecuzioni (punti). (b) Per $n = 10$, le medie $10/(10 - i)$ delle dieci fasi, che hanno somma $10 H_{10} \approx 29.3$; l'ultima fase è la più lunga.
:::

La simulazione conta le estrazioni finché ogni tipo è apparso:

```go file=examples/D1/simulate/simulate.go region=coupons
have := make([]bool, n)
kinds, draws := 0, 0
for kinds < n {
    c := r.IntN(n) // the kind of the next coupon
    draws++
    if !have[c] {
        have[c] = true
        kinds++
    }
}
return draws
```

::: check chk:dp-trials
1. Una moneta equilibrata viene lanciata 6 volte. Trova la probabilità di esattamente 3 teste e di almeno una testa.
2. Quante persone servono perché il numero atteso di coppie con lo stesso compleanno sia almeno 1?
3. Trova $\mathbb{E}[T]$ per il collezionista di figurine con $n = 4$.
:::
