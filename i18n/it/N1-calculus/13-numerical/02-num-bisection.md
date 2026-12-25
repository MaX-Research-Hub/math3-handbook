---
title: Il metodo di bisezione e la velocità di convergenza
source: content/N1-calculus/13-numerical/02-num-bisection.md
source_hash: "7ae86fd7"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha trovato la radice $p = 1.3247\ldots$ di $f(x) = x^3 - x - 1$ con il metodo di bisezione su $[1, 2]$: 20 passi dell'@alg:bisection danno un intervallo di lunghezza $2^{-20} < 10^{-6}$. Nella @fig:num-digits gli errori dei punti medi non diminuiscono in modo regolare: il punto medio dopo 10 passi è più vicino a $p$ del punto medio dopo 11 passi. La stima invece diminuisce in modo regolare.

::: proposition prop:bisection-rate (Velocità del metodo di bisezione)
Sia $f$ continua su $[a, b]$ con $f(a) < 0 < f(b)$, e sia $m_n$ il punto medio dell'intervallo $[a_n, b_n]$ che l'@alg:bisection ottiene dopo $n$ dimezzamenti, con $[a_0, b_0] = [a, b]$. Allora esiste una radice $p$ di $f$ in $[a, b]$ tale che
$$ \lvert m_n - p \rvert \le \frac{b - a}{2^{n+1}} \qquad \text{per ogni } n \ge 0 . $$ {#eq:num-bisection-rate}
:::

::: proof
Gli intervalli sono incapsulati, $[a_{n+1}, b_{n+1}] \subseteq [a_n, b_n]$, e $b_n - a_n = (b - a)/2^n$. La dimostrazione del @thm:intermediate-value mostra che hanno un punto comune $p$ e che $f(p) = 0$. Poiché $p$ e $m_n$ appartengono entrambi a $[a_n, b_n]$ e $m_n$ è il suo punto medio, $\lvert m_n - p \rvert \le (b_n - a_n)/2 = (b - a)/2^{n+1}$.
:::

::: lean prop:bisection-rate
:::

La stima $B_n = (b - a)/2^{n+1}$ soddisfa $B_{n+1} = B_n/2$. Ridursi di un fattore fisso a ogni passo è la velocità più lenta che sia ancora utile in pratica. La definizione seguente dà un nome a queste velocità; $e_n = x_n - p$ è l'errore dell'$n$-esimo termine.

::: definition def:order-of-convergence (Ordine di convergenza)
Sia $x_n \to p$ e $e_n = x_n - p$. La successione ha **ordine di convergenza** $q \ge 1$ se esistono una costante $C > 0$ e un indice $N$ tali che
$$ \lvert e_{n+1} \rvert \le C \lvert e_n \rvert^q \qquad \text{per ogni } n \ge N , $$ {#eq:num-order}
dove per $q = 1$ richiediamo $C < 1$. L'ordine 1 è **convergenza lineare** di velocità $C$, e l'ordine 2 è **convergenza quadratica**.
:::

::: example ex:num-orders (Ordini di convergenza)
1. $x_n = 2^{-n}$ tende a $0$ con $e_{n+1} = e_n/2$: lineare, con velocità $\tfrac12$. Le stime $B_n$ del metodo di bisezione si comportano allo stesso modo.
2. $x_n = 2^{-2^n}$ tende a 0 con $e_{n+1} = 2^{-2^{n+1}} = e_n^2$: quadratica, con $C = 1$. Il numero di cifre binarie corrette raddoppia a ogni passo.
3. Un controesempio: $x_n = 1/n$ tende a 0, ma $e_{n+1}/e_n = n/(n+1) \to 1$, quindi nessuna costante $C < 1$ va bene per tutti gli $n$ abbastanza grandi. La convergenza è più lenta di quella lineare.
:::

Sia $d_n = -\log_{10} \lvert e_n \rvert$ il numero di cifre decimali corrette. Prendendo $-\log_{10}$ nell'@eq:num-order si ottiene
$$ d_{n+1} \ge q \, d_n - \log_{10} C . $$ {#eq:num-digits}
Per $q = 1$ ogni passo aggiunge almeno $-\log_{10} C > 0$ cifre: $\log_{10} 2 \approx 0.30$ cifre per la velocità $\tfrac12$ del metodo di bisezione, quindi circa $3.3$ passi per ogni cifra decimale. Per $q = 2$ ogni passo più o meno raddoppia le cifre.

La stima del metodo di bisezione vale fin dal primo passo, per ogni $f$ continua con un cambio di segno; i metodi più veloci delle sezioni seguenti non hanno questa proprietà. Vicino alla radice il valore calcolato di $f(m)$ è piccolo, e il suo errore di arrotondamento può essere maggiore del valore stesso, quindi il segno calcolato può essere sbagliato. La proposizione seguente mostra che cosa resta valido.

::: proposition prop:num-bisection-rounding (Bisezione con una funzione calcolata)
Sia $f$ continua su $[a, b]$, e sia $F$ una funzione su $[a, b]$ con $\lvert F(x) - f(x) \rvert \le \eta$ per ogni $x$; pensa a $F$ come al programma che calcola $f$. Esegui l'@alg:bisection con i segni di $F$ al posto dei segni di $f$, partendo da $F(a) < 0 < F(b)$, e sia $[a_n, b_n]$ il suo intervallo dopo $n$ passi.

1. Esiste un punto $c \in [a_n, b_n]$ con $\lvert f(c) \rvert \le \eta$.
2. Se inoltre $f(a) < 0 < f(b)$, e $f$ è derivabile su $(a, b)$ con $\lvert f'(x) \rvert \ge \mu > 0$ per ogni $x$, allora $f$ ha esattamente una radice $p$ in $[a, b]$, e il punto medio $m_n$ di $[a_n, b_n]$ soddisfa
$$ \lvert m_n - p \rvert \le \frac{b - a}{2^{n+1}} + \frac{\eta}{\mu} . $$ {#eq:num-bisection-computed}
:::

::: proof
1. Il ciclo mantiene $F(a_n) < 0 \le F(b_n)$. Quindi $f(a_n) < F(a_n) + \eta < \eta$ e $f(b_n) \ge F(b_n) - \eta \ge -\eta$. Se $\lvert f(a_n) \rvert \le \eta$, prendiamo $c = a_n$; se $\lvert f(b_n) \rvert \le \eta$, prendiamo $c = b_n$. Nel caso che resta $f(a_n) < -\eta$ e $f(b_n) > \eta$, e il @thm:intermediate-value dà un $c \in [a_n, b_n]$ con $f(c) = 0$.
2. Il @thm:intermediate-value dà una radice $p$. Per $x < y$ in $[a, b]$, il teorema di Lagrange (@thm:mean-value) dà un $\xi$ compreso tra loro con $\lvert f(y) - f(x) \rvert = \lvert f'(\xi) \rvert (y - x) \ge \mu (y - x)$. Quindi $f$ è iniettiva, e $p$ è la sua unica radice. Con il $c$ del punto 1,
$$ \mu \lvert c - p \rvert \le \lvert f(c) - f(p) \rvert = \lvert f(c) \rvert \le \eta , $$
quindi $\lvert c - p \rvert \le \eta/\mu$. Poiché $c$ e $m_n$ appartengono a $[a_n, b_n]$, $\lvert m_n - c \rvert \le (b - a)/2^{n+1}$, e la disuguaglianza triangolare dà la stima.
:::

Quindi il metodo della bisezione con arrotondamento trova la radice a meno di un errore dell'ordine di $\eta/\mu$, e non meglio. Per $f(x) = x^3 - x - 1$ su $[1, 2]$ si ha $f'(x) = 3x^2 - 1 \ge 2$, quindi $\mu = 2$. Contando gli arrotondamenti nelle quattro operazioni di `x*x*x - x - 1` si ottiene la stima $\eta = 30u < 4 \cdot 10^{-15}$, con l'unità di arrotondamento $u = 2^{-53}$ della @prop:num-rounding; una verifica in molti punti di $[1, 2]$ ha trovato errori fino a circa $11.5u$. Quindi i punti medi si avvicinano a $p$ fino a circa $2 \cdot 10^{-15}$, e altri passi non migliorano questa stima. Qualsiasi metodo che vede solo i valori calcolati di $f$ ha lo stesso limite.

Se $f'$ è piccola vicino alla radice, allora $\eta/\mu$ è grande: il grafico è piatto, e molti punti hanno valori minori dell'errore di arrotondamento. Una radice doppia, con $f(p) = f'(p) = 0$, è il caso peggiore (@exr:num-double-root).

::: pitfall pit:num-tolerance (Una tolleranza più piccola della distanza tra i numeri in virgola mobile)
Un ciclo che si ferma quando $b - a \le 10^{-20}$ non si ferma mai per una radice vicina a $1.3$. I numeri in virgola mobile lì distano $2^{-52} \approx 2.2 \cdot 10^{-16}$, quindi dopo circa 52 passi $a$ e $b$ sono consecutivi, e il punto medio calcolato è uguale ad $a$ o a $b$. Un ciclo sicuro conta i propri passi, come fa l'@eq:int-bisection-steps, oppure si ferma quando il punto medio coincide con un estremo.
:::

::: check chk:num-bisection
1. Quanti passi del metodo di bisezione rendono la stima dell'@eq:num-bisection-rate minore di $10^{-9}$ su $[1, 2]$?
2. Una successione soddisfa $\lvert e_{n+1} \rvert \le 10 \lvert e_n \rvert^2$ e $\lvert e_0 \rvert = 10^{-2}$. Stima $\lvert e_3 \rvert$.
3. La successione $x_n = 3^{-n^2}$ converge linearmente a 0? Converge quadraticamente?
:::
