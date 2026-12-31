---
title: Il principio di Hamilton
source: content/C8-classical-mechanics/03-variational-principles/04-varp-hamilton.md
source_hash: "d65566ae"
translator: agent
reviewed_by: ""
---

Sia $(Q, L)$ un sistema lagrangiano del Capitolo 2, con $L$ liscia su $TQ$, oppure su $TQ \times J$ quando dipende dal tempo. I suoi moti sono le curve che soddisfano le equazioni di Lagrange in ogni carta. Ora li descriviamo senza carte [@arnold1989, §13], [@marsdenratiu1999, Capitolo 8].

## L'azione

::: definition def:varp-action (Funzionale azione)
Il **funzionale azione** di $(Q, L)$ associa a ogni curva liscia $\gamma \colon [a, b] \to Q$ il numero
$$ S(\gamma) = \int_a^b L(\gamma(t), \gamma'(t), t) \, dt , $$ {#eq:varp-action}
la sua azione. Una variazione di $\gamma$ con estremi fissi è un'applicazione liscia $(-\varepsilon, \varepsilon) \times [a, b] \to Q$, $(s, t) \mapsto \gamma_s(t)$, con $\gamma_0 = \gamma$, $\gamma_s(a) = \gamma(a)$ e $\gamma_s(b) = \gamma(b)$. La curva $\gamma$ è stazionaria per $S$ se $S(\gamma_s)$ ha derivata $0$ in $s = 0$ per ognuna di esse.
:::

::: lean def:varp-action
:::

Per un sistema naturale $L = T - U$. L'azione è l'integrale dell'energia cinetica meno l'energia potenziale, non dell'energia totale. Gli estremi e i tempi $a$, $b$ restano fissi, e le curve variate possono non avere l'energia di $\gamma$.

::: theorem thm:varp-hamilton-principle (Principio di Hamilton) {lean="none: the proof joins variations in several charts along one curve on a manifold, which is not done in Lean"}
Una curva liscia $\gamma \colon [a, b] \to Q$ è un moto di $(Q, L)$ se e solo se è stazionaria per l'azione.
:::

Questo è il **principio di Hamilton**. Quando una carta contiene tutta la curva, equivale al @thm:varp-euler-lagrange. La dimostrazione generale spezza $[a, b]$ in pezzi, e la svolgi nell'@exr:varp-hamilton-principle. L'enunciato non nomina alcuna carta. Quindi una curva che soddisfa le equazioni di Lagrange in una famiglia di carte le soddisfa in ogni carta. Questa è una seconda dimostrazione del @thm:lagm-coordinate-free.

## Stazionario non significa minimo

Per l'oscillatore $x'' = -x$ la lagrangiana è $L = \frac12 v^2 - \frac12 x^2$. Sia $x$ un moto su $[0, T]$ e sia $h$ di classe $C^1$ con $h(0) = h(T) = 0$. Sviluppa il quadrato e integra $x'h'$ per parti:
$$ S(x + h) = S(x) + \int_0^T (x'h' - xh) \, dt + \tfrac12 I(h) = S(x) + \tfrac12 I(h) , \qquad I(h) = \int_0^T (h'^2 - h^2) \, dt . $$ {#eq:varp-second-variation}
Quindi il segno di $I$ stabilisce se l'azione di $x$ è minima.

::: proposition prop:varp-short-minimum (L'oscillatore per tempi brevi e lunghi)
Sia $h$ una funzione di classe $C^1$ su $[0, T]$ con $h(0) = h(T) = 0$.

1. Se $T < \pi$, allora $I(h) \ge (1 - T^2/\pi^2)\int_0^T h'^2 \, dt$, e $I(h) > 0$ per $h \ne 0$. Il moto è l'unica curva con azione minima.
2. Se $T = \pi$, allora $I(h) \ge 0$, con uguaglianza esattamente per $h = c\sin t$.
3. Se $T > \pi$, allora $I$ assume valori negativi e positivi. Il moto rende l'azione né minima né massima.
:::

::: lean prop:varp-short-minimum
:::

La dimostrazione è nell'@exr:varp-short-minimum. Il caso $T = \pi$ è speciale in un altro senso. Tutti i moti con $x(0) = 0$ hanno $x(\pi) = 0$. Quindi infiniti moti collegano $0$ a $0$ nel tempo $\pi$, e nessun moto collega $0$ a $1$.

::: example ex:varp-oscillator (I tempi 1 e 4)
Se $T$ non è un multiplo di $\pi$, il moto da $x(0) = 0$ a $x(T) = 1$ è $x = \sin t/\sin T$. La sua azione è $\frac12\int_0^T \cos 2t \, dt/\sin^2 T = \frac12\cot T$, cioè $0.321046$ per $T = 1$ e $0.431846$ per $T = 4$. Prendi $h = \sin(\pi t/T)$. Allora
$$ I(h) = \frac{T}{2} \Big( \frac{\pi^2}{T^2} - 1 \Big) . $$ {#eq:varp-second-variation-sine}
Questo vale $4.434802$ per $T = 1$ e $-0.766299$ per $T = 4$. Quindi per $T = 4$ la curva $x + h$ ha azione minore, $0.431846 - 0.383150 = 0.048696$, come mostra la @fig:varp-action-oscillator.
:::

::: figure fig:varp-action-oscillator {fig=c8-varp-action-oscillator width=0.7}
L'azione di $x + sh$ per l'oscillatore, con $x = \sin t/\sin T$ e $h = \sin(\pi t/T)$. Tutti e due i grafici hanno pendenza $0$ in $s = 0$. Il moto ha l'azione minima della famiglia per $T = 1$ e la massima per $T = 4$.
:::

::: pitfall pit:varp-least-action (Il nome «principio della minima azione»)
Il principio di Hamilton è spesso chiamato principio della minima azione. L'azione di un moto è stazionaria. È minima per l'oscillatore quando il tempo è minore di $\pi$, e non lo è quando il tempo è maggiore. Nessun teorema dice che la natura risparmi l'azione.
:::

## L'azione discreta

Il principio di Hamilton dà anche un metodo numerico. Sia $L = \frac12 v^2 - U(q)$ su $\mathbb{R}$, e fissa gli estremi $q(0) = q_a$ e $q(T) = q_b$. Con $h = T/n$ e valori $q_0 = q_a, q_1, \dots, q_n = q_b$, l'azione discreta è
$$ S_h(q_1, \dots, q_{n-1}) = \sum_{j=0}^{n-1} \Big( \frac{(q_{j+1} - q_j)^2}{2h} - h\,\frac{U(q_j) + U(q_{j+1})}{2} \Big) . $$ {#eq:varp-discrete-action}
È una funzione di $n - 1$ numeri, e
$$ \frac{\partial S_h}{\partial q_j} = -\frac{q_{j+1} - 2q_j + q_{j-1}}{h} - h\,U'(q_j) . $$ {#eq:varp-discrete-gradient}
Uno zero del gradiente risolve $(q_{j+1} - 2q_j + q_{j-1})/h^2 = -U'(q_j)$. Questa è l'equazione del moto di Newton con la derivata seconda sostituita da un rapporto incrementale. L'hessiana di $S_h$ è tridiagonale, con $2/h - hU''(q_j)$ sulla diagonale e $-1/h$ accanto. Il metodo di Newton risolve un sistema tridiagonale a ogni passo, per eliminazione come nell'@alg:bvp-tridiagonal.

::: algorithm alg:varp-discrete-action (Un punto stazionario dell'azione discreta)
1. In ingresso: $U'$, $U''$, gli estremi $q_a$, $q_b$, il tempo $T > 0$, il numero $n \ge 2$ di passi, una tolleranza $\varepsilon > 0$
2. poni $h = T/n$ e $q_j = q_a + (q_b - q_a)j/n$ per $0 \le j \le n$
3. ripeti al massimo $50$ volte:
4. $\quad$ per $j = 1, \dots, n - 1$: poni $p_j = 2/h - hU''(q_j)$ e $r_j = (q_{j+1} - 2q_j + q_{j-1})/h + hU'(q_j)$; se $j > 1$, sottrai $1/(h^2 p_{j-1})$ da $p_j$ e aggiungi $r_{j-1}/(h\,p_{j-1})$ a $r_j$; se $p_j = 0$, fermati e segnala il fallimento
5. $\quad$ poni $d_n = 0$; per $j = n - 1, \dots, 1$: poni $d_j = (r_j + d_{j+1}/h)/p_j$ e aggiungi $d_j$ a $q_j$
6. $\quad$ se $\max_j \lvert d_j \rvert \le \varepsilon$, restituisci $q_0, \dots, q_n$
7. segnala il fallimento
:::

I numeri $p_j$ sono i pivot dell'hessiana. Se sono tutti positivi all'ultimo passo, l'hessiana è definita positiva (@thm:positive-definite-tests) e il punto è vicino a un minimo locale di $S_h$. La funzione `DiscretePath` restituisce il numero di pivot negativi insieme ai valori. Il passo 4 è questo ciclo, con gli array `p` e `r`.

```go file=examples/C8/variational/variational.go region=newton
neg := 0
for j := 1; j < n; j++ {
    p[j] = 2/h - h*d2U(q[j])
    r[j] = (q[j+1]-2*q[j]+q[j-1])/h + h*dU(q[j])
    if j > 1 {
        p[j] -= 1 / (h * h * p[j-1])
        r[j] += r[j-1] / (h * p[j-1])
    }
    if p[j] == 0 {
        return nil, 0, ErrPivot
    }
    if p[j] < 0 {
        neg++
    }
}
```

::: example ex:varp-discrete (L'oscillatore da 0 a 1)
Per $U = \frac12 q^2$, $q_a = 0$ e $q_b = 1$, l'errore massimo rispetto a $\sin t/\sin T$ è il seguente.

| $T$ | $n$ | Errore massimo | Pivot negativi |
| --- | --- | --- | --- |
| $1$ | $10$ | $6.58 \cdot 10^{-5}$ | $0$ |
| $1$ | $200$ | $1.65 \cdot 10^{-7}$ | $0$ |
| $4$ | $10$ | $3.58 \cdot 10^{-2}$ | $1$ |
| $4$ | $200$ | $9.05 \cdot 10^{-5}$ | $1$ |

Con un numero di passi $20$ volte maggiore l'errore cala di circa $400$ volte. Per $T = 4$ il metodo trova il moto, che non è un minimo dell'azione. Un metodo che cerca solo valori minori di $S_h$ non lo troverebbe. La @fig:varp-discrete mostra un cammino discreto del pendolo.
:::

::: figure fig:varp-discrete {fig=c8-varp-discrete width=0.7}
Il pendolo $q'' = -\sin q$ con $q(0) = 0$ e $q(2) = 1$. I punti sono il punto stazionario dell'azione discreta con $n = 10$, e la curva è il moto esatto. Il segmento tratteggiato è la prima approssimazione del passo 2.
:::

::: check chk:varp-hamilton
1. Un punto libero di massa $m$ sulla retta va da $0$ a $d$ nel tempo $T$. Trova l'azione del suo moto e dimostra che è la minima.
2. L'oscillatore può restare fermo in $x = 0$ per il tempo $T = 4$. Trova una curva con gli stessi estremi e azione minore, e una con azione maggiore.
3. Come cambia l'azione quando si aggiunge una costante $c$ a $U$? Quali curve sono ora stazionarie?
:::
