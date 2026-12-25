---
title: Numeri in virgola mobile
source: content/N1-calculus/13-numerical/01-num-floating.md
source_hash: "9a189898"
translator: agent
reviewed_by: ""
---

Digita `0.1 + 0.2` in Go, Python o in un foglio di calcolo che mostra tutte le cifre. Il risultato è `0.30000000000000004`, e il confronto `0.1 + 0.2 == 0.3` è falso. Il computer memorizza la maggior parte dei numeri reali con un piccolo errore, e ogni operazione aggiunge un altro piccolo errore. Questa sezione dimostra una stima di questi errori, e al resto del capitolo serve solo questa stima.

Un programma in Go memorizza un numero reale nel tipo `float64`, che è il formato binary64 dello standard IEEE 754. Il formato ha 64 bit: uno per il segno, 11 per una potenza di 2 e 52 per le cifre.

::: definition def:num-float (Numero in virgola mobile)
Un **numero in virgola mobile** di `float64` è $0$ oppure un numero $x = \pm m \cdot 2^{e}$ con $m$ ed $e$ interi, dove $2^{52} \le m < 2^{53}$ e $-1074 \le e \le 971$. L'intero $m$ ha 53 cifre binarie; queste sono le cifre significative di $x$.
:::

Ogni potenza di 2 è un numero in virgola mobile, così come $3$. Il numero $0.1$ non lo è: il suo sviluppo binario $0.000110011001100\ldots$ non termina, mentre $m \cdot 2^e$ con interi $m$ ed $e$ ha sempre uno sviluppo finito. Il numero in virgola mobile più grande è $(2^{53} - 1) \cdot 2^{971} \approx 1.8 \cdot 10^{308}$, e il più piccolo positivo della definizione è $2^{52} \cdot 2^{-1074} = 2^{-1022}$. Il formato contiene anche numeri più piccoli con meno cifre, due infiniti e il valore NaN («not a number», cioè «non è un numero»), che questo capitolo non usa.

Tra $2^E$ e $2^{E+1}$ i numeri in virgola mobile sono $2^E + k \cdot 2^{E - 52}$ per $k = 0, 1, \dots, 2^{52}$. Sono equidistanti, con passo $2^{E - 52}$. Tra 1 e 2 il passo è $2^{-52} \approx 2.22 \cdot 10^{-16}$. Tra $2^{53}$ e $2^{54}$ è 2. Quindi il passo cresce con il numero, ma il passo diviso per il numero resta compreso tra $2^{-53}$ e $2^{-52}$. Questo è il significato di «53 cifre binarie significative», circa 16 cifre decimali.

Un numero reale $x$ compreso tra il numero in virgola mobile più piccolo e quello più grande viene memorizzato come $\operatorname{fl}(x)$, il numero in virgola mobile più vicino a $x$. Quando $x$ è esattamente a metà strada tra due numeri in virgola mobile, la regola sceglie quello con $m$ pari.

::: proposition prop:num-rounding (L'errore di arrotondamento è relativo)
Sia $u = 2^{-53}$. Per ogni reale $x$ con $2^{-1022} \le \lvert x \rvert \le (2^{53} - 1) \cdot 2^{971}$ esiste un $\delta$ con $\lvert \delta \rvert \le u$ tale che
$$ \operatorname{fl}(x) = x (1 + \delta) . $$ {#eq:num-rounding}
:::

::: proof
Sia $x > 0$; per $x < 0$ si usa $-x$. Scegliamo l'intero $E$ con $2^E \le x < 2^{E+1}$. I numeri in virgola mobile in $[2^E, 2^{E+1}]$ sono distanziati di $2^{E - 52}$ (vicino al massimo del formato, $x$ non supera il numero in virgola mobile più grande, che fa da vicino superiore). Quindi $x$ sta tra due vicini distanti $2^{E - 52}$, e il più vicino dei due dista al massimo la metà:
$$ \lvert \operatorname{fl}(x) - x \rvert \le 2^{E - 53} \le 2^{-53} x . $$
Poniamo $\delta = (\operatorname{fl}(x) - x)/x$. Allora $\lvert \delta \rvert \le 2^{-53} = u$, e $\operatorname{fl}(x) = x(1 + \delta)$.
:::

::: lean prop:num-rounding
:::

Il numero $u$ è l'unità di arrotondamento di `float64`. La stima è relativa: un numero vicino a $10^{20}$ viene memorizzato con un errore vicino a $10^{4}$, e un numero vicino a $10^{-20}$ con un errore vicino a $10^{-36}$. Entrambi gli errori sono circa $u$ volte il numero.

::: remark rem:num-ieee (Ogni operazione è arrotondata una volta)
Lo standard IEEE 754 richiede più della @prop:num-rounding [@goldberg1991; @higham2002, Capitolo 2]. Per due numeri in virgola mobile $x$ e $y$, la somma calcolata è $\operatorname{fl}(x + y)$, la somma esatta arrotondata una volta; lo stesso vale per $x - y$, $xy$, $x/y$ e $\sqrt{x}$. Quindi ogni operazione ha un errore relativo al massimo $u$, purché il risultato stia nell'intervallo della @prop:num-rounding.
:::

I valori memorizzati di $0.1$ e $0.2$ sono un po' troppo grandi, e la loro somma esatta viene arrotondata al più grande dei due numeri vicini a $0.3$, che viene stampato come `0.30000000000000004`. Il numero $1 + 2^{-53}$ si trova esattamente a metà strada tra $1$ e $1 + 2^{-52}$, e viene arrotondato a $1$, il cui $m = 2^{52}$ è pari. Quindi l'addizione non è associativa:
$$ (1 + 2^{-53}) + 2^{-53} = 1 , \qquad 1 + (2^{-53} + 2^{-53}) = 1 + 2^{-52} . $$

Un errore di arrotondamento è piccolo, ma la differenza tra due numeri quasi uguali conserva il loro errore assoluto e perde gran parte della loro grandezza. Per $f(x) = x^3$ il rapporto
$$ q(h) = \frac{(1 + h)^3 - 1}{h} = 3 + 3h + h^2 $$
tende a $f'(1) = 3$ per $h \to 0$. L'errore di troncamento $3h + h^2$ diminuisce al diminuire di $h$. In `float64` il numero $(1 + h)^3$ porta un errore di circa $u$, la sottrazione lo conserva, e la divisione per $h$ lo trasforma in un errore di arrotondamento di circa $u/h$, che cresce al diminuire di $h$ (@fig:num-float-difference).

::: figure fig:num-float-difference {fig=n1-float-difference width=0.75}
L'errore $\lvert q(h) - 3 \rvert$ del rapporto calcolato $q(h) = ((1 + h)^3 - 1)/h$ in `float64`, per $h$ da $1$ a $10^{-15}$, con potenze di dieci su entrambi gli assi. A destra l'errore segue il troncamento $3h$; a sinistra segue l'errore di arrotondamento $2u/h$. L'errore minimo, $4.0 \cdot 10^{-9}$, si ha per $h = 10^{-8}$, vicino a $\sqrt{u}$. Per $h = 10^{-15}$ l'errore è $0.33$.
:::

Il passo ottimale bilancia i due errori: $3h \approx u/h$ dà $h \approx \sqrt{u/3} \approx 6 \cdot 10^{-9}$, con un errore vicino a $\sqrt{u} \approx 10^{-8}$. Quindi un rapporto incrementale in `float64` fornisce circa 8 cifre corrette, non 16, per quanto piccolo si scelga $h$.

Ogni metodo numerico presenta questi due tipi di errore. I teoremi di questo capitolo stimano l'errore del metodo, e parlano di numeri reali esatti. Gli errori di arrotondamento della maggior parte dei metodi in questo capitolo restano vicini a $u$ volte la grandezza dei numeri, e il testo lo segnala dove non è così.

::: pitfall pit:num-equality
Non chiederti mai se due numeri calcolati sono uguali. Il confronto `x == 0.3` è falso per `x = 0.1 + 0.2`, e un ciclo `for x != 1 { x += 0.1 }` che parte da 0 non si ferma mai. Confrontali con una tolleranza adatta alla grandezza dei numeri: $\lvert x - y \rvert \le \tau$ con $\tau$ qualche unità di $u \lvert y \rvert$ o più, e ferma i cicli con un contatore o con una disuguaglianza.
:::

::: check chk:num-floating
1. Qual è il passo dei numeri in virgola mobile vicino a $10^6$? Vicino a $10^{-3}$?
2. $1 + 2^{-52}$ è un numero in virgola mobile? Quanto vale $\operatorname{fl}(1 + 3 \cdot 2^{-54})$?
3. Nella @fig:num-float-difference l'errore per $h = 10^{-12}$ è $2.7 \cdot 10^{-4}$. Confronta questo valore con $2u/h$.
:::
