---
title: Consistenza
source: content/C1-numerical-analysis/11-multistep-methods/03-lmm-consistency.md
source_hash: "f47edb6f"
translator: agent
reviewed_by: ""
---

Un metodo a un passo è consistente se la sua funzione incremento tende a $f$ per $h \to 0$ (@def:osm-consistent). Per un metodo a più passi la stessa idea diventa una coppia di condizioni sui polinomi caratteristici.

## Due condizioni sui coefficienti

Chiamiamo il metodo @eq:lmm-method un [[consistent-method|metodo consistente]] se
$$ \rho(1) = 0 \qquad \text{e} \qquad \rho'(1) = \sigma(1) . $$ {#eq:lmm-consistent}
La prima condizione dice che le soluzioni costanti di $y' = 0$ soddisfano il metodo con $f = 0$: poni $y_{n + j} = c$ nell'@eq:lmm-method, il primo membro è $c \rho(1)$. La seconda dice che lo soddisfa anche la soluzione $y = t$ di $y' = 1$: con $y_{n + j} = t_n + jh$ e $f_{n + j} = 1$, il primo membro è $t_n \rho(1) + h \rho'(1)$ e il secondo è $h \sigma(1)$. Per $k = 1$ e $\rho(\zeta) = \zeta - 1$, la condizione $\sigma(1) = 1$ dice che $\beta_0 + \beta_1 = 1$, e la funzione incremento del metodo a un passo $y_{n + 1} = y_n + h (\beta_0 f_n + \beta_1 f_{n + 1})$ tende a $(\beta_0 + \beta_1) f$. Quindi le due nozioni coincidono.

::: proposition prop:lmm-consistency (Consistenza)
1. Il metodo @eq:lmm-method è consistente se e solo se $C_0 = C_1 = 0$, e se e solo se ha ordine almeno 1.
2. Sia il metodo consistente e sia la soluzione $y$ dell'@eq:osm-ivp in $C^{1}[t_0, T]$. Sia $\omega(\delta)$ il valore massimo di $\lvert y'(s) - y'(t) \rvert$ per $s, t \in [t_0, T]$ con $\lvert s - t \rvert \le \delta$. Allora
$$ \lvert \tau_{n + k} \rvert \le c \, h \, \omega(kh) , \qquad c = \sum_{j = 0}^{k} \big( j \lvert \alpha_j \rvert + \lvert \beta_j \rvert \big) , $$ {#eq:lmm-tau-small}
per ogni $n$ con $t_{n + k} \le T$, e $\omega(kh) \to 0$ per $h \to 0$.
:::

::: proof
Per l'@eq:lmm-constants, $C_0 = \sum_j \alpha_j = \rho(1)$ e $C_1 = \sum_j j \alpha_j - \sum_j \beta_j = \rho'(1) - \sigma(1)$. Quindi la parte 1 è il @thm:lmm-order-conditions con $p = 1$. Per la parte 2, poni $t = t_n$ e
$$ y(t + jh) = y(t) + jh \, y'(t) + \int_0^{jh} \big( y'(t + s) - y'(t) \big) \, ds , \qquad y'(t + jh) = y'(t) + r_j , $$
dove l'integrale ha modulo al più $jh \, \omega(kh)$ e $\lvert r_j \rvert \le \omega(kh)$. Sostituisci questo nell'@eq:lmm-operator. I termini con $y(t)$ e $h y'(t)$ hanno i fattori $C_0 = 0$ e $C_1 = 0$, e ciò che resta è al più $\sum_j (j \lvert \alpha_j \rvert h + \lvert \beta_j \rvert h) \, \omega(kh)$. Infine $y'$ è continua sull'intervallo chiuso, quindi è [[uniform-continuity|uniformemente continua]], e $\omega(\delta) \to 0$ per $\delta \to 0$.
:::

::: lean prop:lmm-consistency
:::

La parte 2 richiede solo $y \in C^{1}$, e questo vale ogni volta che $f$ è continua. È la forma che usiamo nella dimostrazione di convergenza: gli errori locali sono $o(h)$, quindi la loro somma su $(T - t_0)/h$ passi tende a 0.

## Un metodo che risolve l'equazione sbagliata

Un metodo con $\rho(1) = 0$ ma $\rho'(1) \ne \sigma(1)$ può convergere, ma alla funzione sbagliata. Prendi
$$ y_{n + 2} - y_n = h f_{n + 1} , \qquad \rho(\zeta) = \zeta^{2} - 1 , \quad \sigma(\zeta) = \zeta . $$
Qui $\rho'(1) = 2$ e $\sigma(1) = 1$. Dividi per 2: $y_{n + 2} - y_n = 2h \cdot \frac{1}{2} f_{n + 1}$. Questa è la regola del punto medio esplicita per l'equazione $y' = \frac{1}{2} f(t, y)$. La regola del punto medio converge, quindi su $y' = y$, $y(0) = 1$ questo metodo dà valori vicini a $e^{t/2}$, non a $e^{t}$. Nella @sec:lmm-equivalence mostriamo in generale che un metodo convergente deve soddisfare $\rho'(1) = \sigma(1)$.

## La consistenza non basta

Il metodo della @fig:lmm-opening ha ordine 3, quindi è consistente, eppure non funziona. Il suo primo polinomio caratteristico $\rho(\zeta) = (\zeta - 1)(\zeta + 5)$ ha la radice 1, come esige la consistenza, e una seconda radice $-5$. La @fig:lmm-roots mostra le radici di $\rho$ per quattro metodi a due passi. Gli altri tre metodi convergono, e la loro seconda radice sta nel disco unitario chiuso.

::: figure fig:lmm-roots {fig=c1-lmm-roots width=0.85}
Le radici del primo polinomio caratteristico $\rho$ con la circonferenza goniometrica, per quattro metodi consistenti a 2 passi. (a) AB2, radici $0$ e $1$; (b) BDF2, radici $\frac{1}{3}$ e $1$; (c) Milne-Simpson, radici $-1$ e $1$, entrambe sulla circonferenza; (d) il metodo della @fig:lmm-opening, radici $1$ e $-5$ (in colore), ben fuori.
:::

La radice 1 appartiene alla soluzione: porta l'approssimazione di $y$. Le altre radici appartengono solo alla ricorrenza, e si chiamano [radici parassite]{.idx}. La sezione successiva mostra come una radice di $\rho$ si trasformi in una soluzione del metodo, e perché una radice esterna al disco è fatale.

::: check chk:lmm-consistency
1. Verifica le condizioni @eq:lmm-consistent per AB3, BDF2 e il metodo di Milne-Simpson.
2. È consistente $y_{n + 2} - y_{n + 1} = h (2 f_{n + 1} - f_n)$? Qual è il suo ordine?
3. Trova $\beta_0$ in modo che $y_{n + 2} - y_n = h (f_{n + 2} + \beta_0 f_n)$ sia consistente.
:::
