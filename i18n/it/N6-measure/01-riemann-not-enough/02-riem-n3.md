---
title: Che cosa ha fatto N3 e che cosa resta
source: content/N6-measure/01-riemann-not-enough/02-riem-n3.md
source_hash: "179d24e5"
translator: agent
reviewed_by: ""
---

N3 ha già incontrato gli esempi della @sec:riem-limits e ha riparato l'integrale su un intervallo. Questa sezione ricorda che cosa ha fatto e che cosa non dà.

## Coprire i razionali

Cominciamo da un calcolo. Metti un intervallo aperto attorno a ciascun picco della @fig:riem-rational-spikes, centrato in $r_n$ e di lunghezza $\varepsilon 2^{-n-1}$. Per $\varepsilon = \frac1{10}$ i primi cinque intervalli hanno lunghezze
$$ 0.025, \quad 0.0125, \quad 0.00625, \quad 0.003125, \quad 0.0015625 , $$
e per quanti ne prendiamo la somma resta al più $\frac{\varepsilon}{2} = 0.05$. Poiché $\varepsilon$ era arbitrario, i razionali di $[0, 1]$ hanno [[measure-zero|misura nulla]] nel senso di N3: per ogni $\varepsilon > 0$ stanno in un'unione di intervalli aperti $I_1, I_2, \dots$ con $\sum_k |I_k| < \varepsilon$ (@def:leb-measure-zero).

Lo stesso ricoprimento funziona per ogni elenco.

::: proposition prop:riem-rationals-null (Gli insiemi numerabili hanno misura nulla)
Ogni insieme [[countable-set|numerabile]] $A \subseteq \mathbb{R}$ ha misura nulla. In particolare l'insieme $\mathbb{Q}$ di tutti i razionali e l'insieme $\mathbb{Q} \cap [0, 1]$ hanno misura nulla.
:::

::: proof
Se $A$ è finito o vuoto, elenca i suoi punti come $a_1, \dots, a_m$; altrimenti elencali come $a_1, a_2, \dots$ (@def:countable). Sia $\varepsilon > 0$ e sia $I_n$ l'intervallo aperto di lunghezza $\varepsilon 2^{-n-1}$ centrato in $a_n$. Allora $A \subseteq \bigcup_n I_n$ e $\sum_n |I_n| \le \varepsilon \sum_{n \ge 1} 2^{-n-1} = \frac{\varepsilon}{2} < \varepsilon$. L'insieme $\mathbb{Q}$ è numerabile (@thm:rationals-countable), e lo è anche il suo sottoinsieme $\mathbb{Q} \cap [0, 1]$.
:::

L'elenco $r_1, r_2, \dots$ della @fig:riem-rational-spikes ordina i razionali di $[0, 1]$ per denominatore, e il programma `slices` lo costruisce in questo ordine.

::: algorithm alg:riem-rationals (I razionali dell'intervallo unitario per denominatore)
1. dato un denominatore massimo $Q$
2. inizia l'elenco con $0 = \frac01$ e $1 = \frac11$
3. per $q = 2, \dots, Q$
4. | per $p = 1, \dots, q - 1$
5. | | se $\gcd(p, q) = 1$, aggiungi $\frac{p}{q}$ all'elenco
6. restituisci l'elenco
:::

```go file=examples/N6/slices/slices.go region=rationals
rs := []Frac{{0, 1}, {1, 1}}
for q := 2; q <= qmax; q++ {
    for p := 1; p < q; p++ {
        if gcd(p, q) == 1 {
            rs = append(rs, Frac{p, q})
        }
    }
}
return rs
```

Il test del pacchetto verifica che $Q = 8$ produce $23$ razionali senza ripetizioni. Verifica inoltre che il ricoprimento della dimostrazione, calcolato da `Cover`, ha lunghezza totale inferiore a $\varepsilon / 2$ e mette ogni $r_n$ dentro il proprio intervallo.

Un intervallo $[a, b]$ con $a < b$ non ha misura nulla (@thm:leb-interval-not-null), mentre l'[[cantor-set|insieme di Cantor]], non numerabile, sì (@ex:leb-cantor-null): la misura nulla riguarda la grandezza, non il conteggio.

## Il criterio di Lebesgue

Il primo risultato di N3 che spiega gli esempi è il criterio di Lebesgue: una funzione limitata su $[a, b]$ è integrabile secondo Riemann esattamente quando i suoi punti di discontinuità formano un insieme di misura nulla (@thm:leb-criterion). La funzione di Dirichlet è discontinua su tutto $[0, 1]$, $\mathbf 1_S$ e la $V'$ di Volterra sull'insieme di Cantor grasso $S$. La [[thomae-function|funzione di Thomae]], d'altra parte, è discontinua esattamente nei razionali, un insieme di misura nulla per la @prop:riem-rationals-null, ed è integrabile.

Il criterio suggerisce anche una cura. Se il valore di una funzione su un insieme di misura nulla non deve contare, allora $D$, che vale $0$ tranne che sull'insieme di misura nulla $\mathbb{Q} \cap [0, 1]$, dovrebbe avere integrale $0$.

## L'integrale di Riesz

N3 ha quindi costruito un integrale in cui ciò accade. Una funzione a gradini $\varphi$ ha integrale $\sum_i c_i (x_i - x_{i-1})$ (@def:leb-step-function). Una funzione superiore è un limite quasi ovunque di una successione crescente di funzioni a gradini con integrali limitati. Una funzione è [[lebesgue-integrable|integrabile secondo Lebesgue]] se è differenza di due funzioni superiori, con la differenza dei loro integrali come suo integrale (@def:leb-integrable, @def:leb-integral). Per una funzione integrabile secondo Riemann il nuovo integrale coincide con quello vecchio (@thm:leb-riemann-agree).

Con questo integrale tutti e tre gli esempi della @sec:riem-limits sono riparati. La funzione di Dirichlet è $0$ [[almost-everywhere|quasi ovunque]], quindi è integrabile con integrale $0$. L'indicatrice $\mathbf 1_S$ è $1 - u$ per la funzione superiore $u = \lim (1 - \varphi_k)$, quindi è integrabile con integrale $1 - \frac12 = \frac12$. N3 ha enunciato la convergenza monotona e quella dominata (@thm:leb-monotone-convergence, @thm:leb-dominated-convergence) e la completezza di $L^1$ (@thm:leb-l1-complete); i Capitoli 6 e 8 le dimostrano.

## Che cosa resta

L'integrale di Riesz è stato costruito a partire da funzioni a gradini su un singolo intervallo, e questo lo limita in quattro modi.

1. Misure degli insiemi. N3 decide solo se un insieme ha misura nulla.
2. Altri spazi, come la sfera o lo spazio dei lanci di moneta.
3. Altre misure, come la misura di conteggio o la misura $dF$ di una funzione crescente.
4. Una teoria generale: i teoremi di limite, il teorema di Fubini e la derivazione per ogni misura.

Il resto di questo capitolo si chiede quale sia la nozione più naturale di grandezza su $\mathbb{R}$, e scopre che non si può definire su tutti gli insiemi.

::: check chk:riem-n3
1. Ricopri l'insieme $\{1, \frac12, \frac13, \dots\}$ con intervalli aperti di lunghezza totale inferiore a $\frac1{100}$.
2. L'insieme dei numeri in $[0, 1]$ con sviluppo decimale finito ha misura nulla?
3. La funzione di Thomae vale $0$ negli irrazionali. Qual è il suo integrale di Riemann su $[0, 1]$, e perché?
:::
