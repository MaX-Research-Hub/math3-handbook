---
title: Zeri dei polinomi
source: content/C1-numerical-analysis/02-nonlinear-equations/06-nle-polynomials.md
source_hash: "31ce0a8f"
translator: agent
reviewed_by: ""
---

Un polinomio $p(x) = a_0 + a_1 x + \dots + a_n x^n$ di grado $n$ ha $n$ zeri in $\mathbb{C}$, contati con la loro molteplicità. Il metodo di Newton trova uno zero alla volta. Ha bisogno di $p$ e $p'$ in ogni punto, e gli zeri trovati devono essere eliminati in modo che l'esecuzione successiva ne trovi uno nuovo. Questa sezione fa entrambe le cose con il metodo di Horner del Capitolo 1.

## Il metodo di Newton con il metodo di Horner

Deriva la ricorrenza $q_n = a_n$, $q_i = x q_{i + 1} + a_i$ della @def:flp-horner rispetto a $x$. Ponendo $d_i = q_i'$ si ottiene
$$ d_n = 0 , \qquad d_i = x \, d_{i + 1} + q_{i + 1} \quad (i = n - 1, \dots, 0) , $$ {#eq:nle-horner-deriv}
e $d_0 = p'(x)$. Un solo ciclo fornisce entrambi i valori con $4n$ operazioni:

```go file=examples/C1/roots/newton.go region=horner-deriv
n := len(a) - 1
p = a[n]
for i := n - 1; i >= 0; i-- {
    dp = float64(dp*x) + p // float64(): no fused multiply-add
    p = float64(p*x) + a[i]
}
return p, dp
```

Per $p(x) = x^4 - x^3 - 3x^2 + 5x - 2 = (x - 1)^3 (x + 2)$ in $x = 2$ restituisce $p(2) = 4$ e $p'(2) = 13$. Quando il ciclo viene eseguito in un punto $c$, i numeri $q_1, \dots, q_n$ sono i coefficienti del quoziente di $p$ per $x - c$, come nell'@ex:flp-horner-hand.

## Deflazione

Sia $r$ uno zero calcolato. La deflazione divide $p$ per $x - r$ e continua con il quoziente $b_0 + b_1 x + \dots + b_{n - 1} x^{n - 1}$. Due ricorrenze lo calcolano:
$$ \text{in avanti: } b_{n - 1} = a_n , \; b_{i - 1} = a_i + r b_i ; \qquad \text{all'indietro: } b_0 = -\frac{a_0}{r} , \; b_i = \frac{b_{i - 1} - a_i}{r} . $$ {#eq:nle-deflate}
Entrambe sono esatte se $r$ è uno zero, e differiscono quando non lo è. La deflazione in avanti scarta il resto $a_0 + r b_0$, mentre la deflazione all'indietro scarta il coefficiente di grado massimo. Per $p$ qui sopra e $r = 1$ entrambe danno $x^3 - 3x + 2$.

L'ordine conta. Prendi il polinomio con le 14 radici $2^{-1}, \dots, 2^{-14}$, trova ogni radice con il metodo di Newton sul polinomio deflazionato e deflaziona in avanti. L'esempio Go stampa gli errori relativi delle prime otto radici trovate, prima con le radici piccole e poi con le radici grandi:

```text
[3e-16 3e-16 9e-16 1e-15 2e-15 3e-15 4e-15 3e-15]
[0e+00 1e-16 1e-12 4e-09 4e-06 2e-03 2e-01 2e+00]
```

Con gli zeri grandi per primi, ogni zero perde circa tre cifre in più rispetto al precedente, come mostra la @fig:nle-deflation. Un test Go verifica inoltre che la deflazione all'indietro con gli zeri grandi per primi sia stabile. La regola è di G. Peters e J. Wilkinson: deflaziona in avanti in ordine crescente di modulo, oppure all'indietro in ordine decrescente [@peterswilkinson1971]. Per un polinomio con zeri reali positivi, il metodo di Newton da $x_0 = 0$ converge allo zero più piccolo, quindi fornisce l'ordine stabile per la deflazione in avanti.

::: figure fig:nle-deflation (Errori relativi degli zeri) {fig=c1-nle-deflation width=0.85}
Gli errori relativi degli zeri $2^{-k}$ di un polinomio di grado 14, trovati uno alla volta con deflazione in avanti. Zeri piccoli per primi (linea continua): ogni errore è inferiore a $10^{-14}$. Zeri grandi per primi (linea tratteggiata): $1.4 \cdot 10^{-12}$ per $k = 3$, $2.5 \cdot 10^{-3}$ per $k = 6$ e superiore a $0.1$ da $k = 7$ in poi.
:::

Ogni zero di un polinomio deflazionato dovrebbe essere rifinito con qualche passo di Newton sul polinomio originale $p$, il che elimina gran parte dell'errore che la deflazione introduce.

## Il condizionamento di uno zero

Per l'@eq:flp-root-shift una variazione $\Delta a_k$ sposta uno zero semplice $r$ di circa $-\Delta a_k \, r^k / p'(r)$. Uno zero con $p'(r)$ piccolo è mal condizionato, e uno zero doppio è il caso limite: gli zeri di $(x - 1)^2 - \varepsilon$ sono $1 \pm \sqrt{\varepsilon}$, quindi una variazione di $10^{-16}$ in $a_0$ li sposta di $10^{-8}$. Nessun metodo può fare meglio di quanto il condizionamento consente, ed è per questo che la @fig:nle-multiple-root si ferma vicino a $u^{1/3}$.

## Zeri come autovalori

Gli zeri di $p(x) = x^n + a_{n - 1} x^{n - 1} + \dots + a_0$ sono gli autovalori della sua [[companion-matrix|matrice compagna]], che ha degli $1$ sotto la diagonale, gli elementi $-a_0, \dots, -a_{n - 1}$ nell'ultima colonna e zeri altrove. Il Capitolo 9 calcola tutti gli autovalori di una matrice in una volta con l'algoritmo QR, ed è così che molte librerie trovano tutti gli zeri di un polinomio. Costa $O(n^3)$ operazioni, contro le $O(n^2)$ del metodo di Newton con deflazione, ma non richiede punti iniziali e trova anche gli zeri complessi.

Un caso contrario: il metodo di Newton con un punto di partenza reale non può trovare uno zero complesso. Per $x^2 + 1$ ogni punto di partenza reale genera punti reali, che vagano e non convergono mai.

::: pitfall pit:nle-polish
Non tenere gli zeri dei polinomi deflazionati così come sono. Rifinisci ciascuno con il metodo di Newton sul polinomio originale, altrimenti gli errori dei primi zeri passano in quelli successivi.
:::

::: check chk:nle-polynomials
1. Calcola $p(1)$ e $p'(1)$ per $p(x) = x^3 - 2x - 5$ con l'@eq:nle-horner-deriv.
2. Deflaziona $x^3 - 6x^2 + 11x - 6$ con lo zero $1$, in avanti e all'indietro.
3. Scrivi la matrice compagna di $x^2 - 3x + 2$ e verifica che i suoi autovalori siano 1 e 2.
:::
