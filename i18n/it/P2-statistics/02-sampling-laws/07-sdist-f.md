---
title: La F di Snedecor
source: content/P2-statistics/02-sampling-laws/07-sdist-f.md
source_hash: "d41d6fb0"
translator: agent
reviewed_by: ""
---

Tom e Lan fanno funzionare due macchine che tagliano barre d'acciaio. Le due macchine hanno la stessa precisione? Ognuna prende un campione di barre e calcola una varianza campionaria. Per il @thm:sdist-normal-sample, ogni varianza campionaria è un multiplo di una variabile chi-quadrato, e le due sono indipendenti. Il rapporto di due variabili chi-quadrato indipendenti, ognuna divisa per i propri gradi di libertà, ha la legge $F$ di questa sezione. I Capitoli 11 e 12 usano lo stesso rapporto.

## La definizione e la densità

::: definition def:sdist-f (La legge $F$)
Siano $U$ e $V$ indipendenti, con $U \sim \chi^2(m)$ e $V \sim \chi^2(n)$. La legge di
$$ F = \frac{U / m}{V / n} $$
è la **legge F** con $m$ e $n$ gradi di libertà. Scrivi $F \sim F(m, n)$, e $F_{m,n,\alpha}$ per il suo quantile superiore, con $\mathbb{P}(F > F_{m,n,\alpha}) = \alpha$.
:::

::: lean def:sdist-f
:::

L'ordine di $m$ e $n$ conta: $m$ sta al numeratore e $n$ al denominatore. Ognuna delle variabili $\frac Um$ e $\frac Vn$ ha media 1, quindi $F$ è vicino a 1 quando $m$ e $n$ sono grandi.

::: proposition prop:sdist-f-density (La densità della legge $F$ e il suo legame con la legge beta) {lean="none: Mathlib has no F law and no density of a quotient of independent variables; the proof is long"}
Sia $F \sim F(m, n)$. Allora $F$ ha densità
$$ f_{m,n}(x) = \frac{(m/n)^{m/2}}{\mathrm{B}(\frac m2, \frac n2)} \, x^{m/2 - 1} \Big(1 + \frac{m}{n}x\Big)^{-(m+n)/2} , \qquad x > 0 , $$ {#eq:sdist-f-density}
e la variabile $Y = \frac{mF}{mF + n}$ ha legge $\operatorname{Beta}(\frac m2, \frac n2)$.
:::

::: proof
Scrivi $F = \frac{U/m}{V/n}$ come nella definizione. La coppia $(U, V)$ ha densità $g_m(u) g_n(v)$ su $(0, \infty)^2$, con $g_k$ come nell'@eq:sdist-chi-squared-density. Cambia le variabili in $x = \frac{nu}{mv}$ e $w = v$. L'inversa è $u = \frac mn xw$, $v = w$, con jacobiano $\frac mn w$. Per il @thm:jd-change-of-variables, $(F, W)$ ha densità $g_m(\frac mn xw) \, g_n(w) \frac mn w$. Integra rispetto a $w$:
$$ f_{m,n}(x) = \frac{(m/n)^{m/2} x^{m/2 - 1}}{2^{(m+n)/2} \Gamma(\frac m2)\Gamma(\frac n2)} \int_0^\infty w^{\frac{m+n}{2} - 1} \exp\Big(-\frac w2\Big(1 + \frac mn x\Big)\Big) \, dw . $$
L'integrale gamma dà $\Gamma(\frac{m+n}{2}) \, 2^{(m+n)/2} (1 + \frac mn x)^{-(m+n)/2}$ e l'@eq:cl-beta-gamma, cioè $\mathrm{B}(a, b) = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a + b)}$, dà l'@eq:sdist-f-density.

Per la legge beta, osserva che $Y = \frac{mF}{mF + n} = \frac{U}{U + V}$. L'applicazione $x \mapsto y = \frac{mx}{mx + n}$ è crescente da $(0, \infty)$ su $(0, 1)$, con inversa $x = \frac nm \frac{y}{1 - y}$ e $\frac{dx}{dy} = \frac nm \frac{1}{(1 - y)^2}$. Inoltre $1 + \frac mn x = \frac{1}{1 - y}$. Quindi $Y$ ha densità
$$ \begin{aligned} f_{m,n}\Big(\frac nm \frac{y}{1 - y}\Big) \frac nm \frac{1}{(1 - y)^2} &= \frac{1}{\mathrm{B}(\frac m2, \frac n2)} \Big(\frac{y}{1 - y}\Big)^{m/2 - 1} (1 - y)^{(m+n)/2} \frac{1}{(1 - y)^2} \\ &= \frac{y^{m/2 - 1}(1 - y)^{n/2 - 1}}{\mathrm{B}(\frac m2, \frac n2)} , \end{aligned} $$
che è la densità di $\operatorname{Beta}(\frac m2, \frac n2)$ (@def:beta-law).
:::

La @fig:sdist-f-densities mostra quattro densità. Per $m = 1$ e $m = 2$ la densità è massima in 0. Per $m \ge 3$ ha un picco in $\frac{m - 2}{m} \frac{n}{n + 2}$, sotto 1.

::: figure fig:sdist-f-densities {fig=p2-sdist-f-densities width=1}
Le densità di $F(1, 10)$, $F(3, 20)$, $F(10, 10)$ e $F(30, 60)$ su $0 < x \le 5.2$. Il quantile superiore del 5% di ogni legge è segnato sull'asse: 4.965, 3.098, 2.978 e 1.649. Al crescere di tutti e due i gradi di libertà, la legge si concentra intorno a 1.
:::

## Due identità

::: proposition prop:sdist-t-squared-f (Quadrati e inversi)
1. Se $T \sim t(k)$, allora $T^2 \sim F(1, k)$.
2. Se $F \sim F(m, n)$, allora $\frac1F \sim F(n, m)$.

Quindi $F_{1,k,\alpha} = t_{k,\alpha/2}^2$ e $F_{m,n,1-\alpha} = \frac{1}{F_{n,m,\alpha}}$.
:::

::: proof
Per la parte 1, scrivi $T = \frac{Z}{\sqrt{V/k}}$. Allora $T^2 = \frac{Z^2/1}{V/k}$, dove $Z^2 \sim \chi^2(1)$ (@prop:sdist-chi-squared-additive) è indipendente da $V \sim \chi^2(k)$. Questa è la definizione di $F(1, k)$. Per la parte 2, $\frac1F = \frac{V/n}{U/m}$ è un rapporto della stessa forma con i ruoli di $U$ e $V$ scambiati.

Quanto ai quantili: $\mathbb{P}(T^2 > t_{k,\alpha/2}^2) = \mathbb{P}(|T| > t_{k,\alpha/2}) = \alpha$, per la simmetria di $t(k)$. Inoltre $\mathbb{P}(F < \frac{1}{F_{n,m,\alpha}}) = \mathbb{P}(\frac1F > F_{n,m,\alpha}) = \alpha$, quindi $\frac{1}{F_{n,m,\alpha}}$ è il punto con probabilità $1 - \alpha$ al di sopra.
:::

::: lean prop:sdist-t-squared-f
:::

Per esempio $t_{10,0.025}^2 = 2.2281^2 = 4.965 = F_{1,10,0.05}$. Le tavole della $F$ danno solo quantili superiori con $\alpha$ piccolo; la parte 2 dà quelli inferiori.

## Il rapporto di due varianze campionarie

Siano $X_1, \ldots, X_{n_1}$ i.i.d. $\mathcal{N}(\mu_1, \sigma_1^2)$ e $Y_1, \ldots, Y_{n_2}$ i.i.d. $\mathcal{N}(\mu_2, \sigma_2^2)$, con i due campioni indipendenti. Per il @thm:sdist-normal-sample, $\frac{(n_1 - 1)S_1^2}{\sigma_1^2} \sim \chi^2(n_1 - 1)$ e $\frac{(n_2 - 1)S_2^2}{\sigma_2^2} \sim \chi^2(n_2 - 1)$, e sono indipendenti. Dividi ognuna per i propri gradi di libertà:
$$ \frac{S_1^2 / \sigma_1^2}{S_2^2 / \sigma_2^2} \sim F(n_1 - 1, n_2 - 1) . $$ {#eq:sdist-variance-ratio}
Quando $\sigma_1 = \sigma_2$, il rapporto $\frac{S_1^2}{S_2^2}$ delle due varianze campionarie ha legge $F(n_1 - 1, n_2 - 1)$, qualunque sia il valore comune di $\sigma$ e dei valori medi.

::: example ex:sdist-two-machines (Confronto tra due macchine)
Tom misura 10 barre della sua macchina e Lan ne misura 15 della sua. Trovano $s_1^2 = 0.042$ e $s_2^2 = 0.020$ millimetri quadrati, un rapporto di 2.10. Se le macchine hanno lo stesso $\sigma$, il rapporto è un valore di $F(9, 14)$. I quantili superiori del 2.5% e inferiore sono $F_{9,14,0.025} = 3.209$ e $F_{9,14,0.975} = \frac{1}{F_{14,9,0.025}} = \frac{1}{3.798} = 0.263$. Il valore 2.10 sta tra i due: $\mathbb{P}(F > 2.10) = 0.103$ per $F \sim F(9, 14)$.
:::

::: pitfall pit:sdist-f-order (Quali gradi di libertà vengono per primi)
$F(9, 14)$ e $F(14, 9)$ sono leggi diverse: i loro quantili superiori del 2.5% sono 3.209 e 3.798. Il primo numero appartiene alla varianza che sta al numeratore. Un errore comune è mettere un campione al numeratore e scrivere per primi i gradi di libertà dell'altro. Un altro è cercare un quantile inferiore in una tavola di quantili superiori; usa $F_{m,n,1-\alpha} = \frac{1}{F_{n,m,\alpha}}$ con i gradi di libertà scambiati. Per dati con code pesanti la legge del rapporto è lontana dalla $F$, per il motivo spiegato nel @pit:sdist-variance-not-robust.
:::

## Calcolo delle funzioni di ripartizione

Per la @prop:sdist-f-density, $\mathbb{P}(F \le x) = \mathbb{P}(Y \le \frac{mx}{mx + n})$ per una variabile beta $Y$. La funzione di ripartizione della legge beta è la funzione beta incompleta regolarizzata
$$ I_x(a, b) = \frac{1}{\mathrm{B}(a, b)} \int_0^x t^{a-1}(1 - t)^{b-1} \, dt , \qquad 0 \le x \le 1 , $$
quindi $\mathbb{P}(F \le x) = I_{mx/(mx+n)}(\frac m2, \frac n2)$. Per $t$, la parte 1 della @prop:sdist-t-squared-f e la simmetria danno, per $x \ge 0$,
$$ \mathbb{P}(T > x) = \frac12 \mathbb{P}(F(1, k) > x^2) = \frac12 I_{k/(k + x^2)}\Big(\frac k2, \frac12\Big) , $$ {#eq:sdist-t-tail}
dove il último passaggio usa $1 - I_x(a, b) = I_{1-x}(b, a)$, che segue dalla sostituzione $t \mapsto 1 - t$.

Per calcolare $I_x(a, b)$ usiamo una frazione continua [@olver2026, §8.17(v)]:
$$ I_x(a, b) = \frac{x^a(1 - x)^b}{a \, \mathrm{B}(a, b)} \cdot \cfrac{1}{1 + \cfrac{d_1}{1 + \cfrac{d_2}{1 + \cdots}}} , $$ {#eq:sdist-beta-fraction}
con $d_{2m+1} = -\frac{(a + m)(a + b + m)x}{(a + 2m)(a + 2m + 1)}$ e $d_{2m} = \frac{m(b - m)x}{(a + 2m - 1)(a + 2m)}$. Converge in fretta per $x < \frac{a + 1}{a + b + 2}$, il punto vicino alla media della legge beta. Per $x$ più grandi calcoliamo invece $I_{1-x}(b, a)$, che porta l'argomento dalla parte buona.

::: algorithm alg:sdist-incomplete-beta (La funzione beta incompleta regolarizzata)
In ingresso: $a > 0$, $b > 0$ e $0 \le x \le 1$. In uscita: $I_x(a, b)$.

1. Se $x = 0$, restituisci 0. Se $x = 1$, restituisci 1.
2. Se $x \ge \frac{a + 1}{a + b + 2}$, restituisci $1 - I_{1-x}(b, a)$, calcolata con i passi da 3 a 5 con $a$ e $b$ scambiati e $1 - x$ al posto di $x$.
3. Poni $w = \exp\big(\ln\Gamma(a + b) - \ln\Gamma(a) - \ln\Gamma(b) + a\ln x + b\ln(1 - x)\big)$, $C = 1$, $D = \frac{1}{1 + d_1}$ e $h = D$.
4. Per $m = 1, 2, \ldots$: per $d = d_{2m}$ e poi $d = d_{2m+1}$, poni $D = \frac{1}{1 + dD}$, $C = 1 + \frac dC$ e $h = hCD$. Fermati quando $|CD - 1| < \varepsilon$.
5. Restituisci $\frac{wh}{a}$.
:::

Il codice Go in `examples/P2/dist/incbeta.go` segue l'algoritmo riga per riga.

## Calcolo dei quantili

Un quantile superiore è la radice di un'equazione come $\mathbb{P}(T > x) = \alpha$. La coda decresce in $x$ e la sua derivata è meno la densità, quindi si può applicare il metodo di Newton, ma da un punto iniziale cattivo può uscire dal dominio. La bisezione converge sempre, ma lentamente. L'algoritmo mantiene un intervallo che contiene la radice, fa il passo di Newton quando questo cade dentro l'intervallo, e altrimenti dimezza l'intervallo.

::: algorithm alg:sdist-quantile (Punti con passi di Newton dentro un intervallo che contiene la radice)
In ingresso: una funzione continua crescente $g$ su $[\ell, \infty)$ con $g(\ell) \le 0$, la sua derivata $g'$ e un punto iniziale $h > \ell$. In uscita: la radice $x$ di $g$.

1. Finché $g(h) < 0$: poni $\ell = h$ e $h = 2h$. Poni $x = \frac{\ell + h}{2}$.
2. Ripeti:
3. | Calcola $v = g(x)$. Se $v = 0$, restituisci $x$. Se $v < 0$ poni $\ell = x$, altrimenti poni $h = x$.
4. | Poni $x' = x - \frac{v}{g'(x)}$. Se $x'$ non è dentro $(\ell, h)$, poni $x' = \frac{\ell + h}{2}$.
5. | Se $|x' - x| \le 4 \cdot 10^{-16}|x'|$ oppure $h - \ell \le 4 \cdot 10^{-16} h$, restituisci $x'$. Altrimenti poni $x = x'$.
:::

Per il quantile superiore $t_{k,\alpha}$ il programma risolve $g(x) = \alpha - \mathbb{P}(T > x) = 0$ su $[0, \infty)$, con $g' = f_k$. Per $\chi^2$ e $F$ risolve sulla coda più piccola: per $\alpha = 10^{-10}$, l'equazione $\mathbb{P}(V \le x) = 1 - 10^{-10}$ conserva solo circa sei cifre della coda, perché $1 - 10^{-10}$ viene memorizzato con un errore vicino a $10^{-16}$. L'equazione $\mathbb{P}(V > x) = 10^{-10}$ le conserva tutte sedici. Il pacchetto `examples/P2/dist` dà $t_{10,0.025} = 2.2281388520$, $\chi^2_{1,0.05} = 3.8414588207$ e $F_{3,20,0.05} = 3.0983912121$.

::: check chk:sdist-f
1. Usa $t_{20,0.025} = 2.086$ per trovare $F_{1,20,0.05}$.
2. Dato $F_{10,5,0.05} = 4.735$, trova il punto $c$ tale che $\mathbb{P}(F < c) = 0.05$ per $F \sim F(5, 10)$.
3. Sia $Y \sim \operatorname{Beta}(2, 3)$. Quale legge $F$ ha $\frac{3Y}{2(1 - Y)}$?
:::
