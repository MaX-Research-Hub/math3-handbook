---
title: Efficienza
source: content/P2-statistics/08-rank-permutation-tests/08-perm-efficiency.md
source_hash: "7bed9f4c"
translator: agent
reviewed_by: ""
---

Un test dei ranghi mantiene il suo livello per ogni legge continua. Che cosa perde in potenza quando i dati sono normali, e che cosa guadagna quando non lo sono? Questa sezione misura la perdita con un rapporto tra dimensioni del campione e dimostra che per il test di Wilcoxon rispetto al test $t$ la perdita non è mai grande.

## Efficienza relativa asintotica

Prendi un problema con un solo campione di densità $f(x - \theta)$, dove $f$ è simmetrica rispetto a 0 con varianza $\sigma^2$, e testa $H_0 : \theta = 0$ contro $\theta > 0$. Due test di livello $\alpha$ si possono confrontare in base alle dimensioni del campione che richiedono per la stessa [[power-function|potenza]] sotto la stessa alternativa. Per un'alternativa fissa tutte e due le potenze tendono a 1, quindi il confronto usa alternative che tendono a $H_0$ al crescere di $n$.

::: definition def:perm-are (Efficienza relativa asintotica) {lean="none: a limit of the least sample sizes over all levels, powers and sequences of alternatives; the module has no families of tests with their power functions"}
Fissa $\alpha$ e una potenza $\beta \in (\alpha, 1)$. Per alternative $\theta_\nu \to 0$, siano $n_1(\nu)$ e $n_2(\nu)$ le più piccole dimensioni del campione per cui i test 1 e 2 di livello $\alpha$ raggiungono la potenza $\beta$ in $\theta_\nu$. L'**efficienza relativa asintotica** del test 2 rispetto al test 1 è il limite di $\frac{n_1(\nu)}{n_2(\nu)}$, quando esiste e non dipende da $\alpha$, $\beta$ e dalla successione $\theta_\nu$.
:::

Un'efficienza di 0.9 significa che il test 2 richiede circa $\frac{1}{0.9} = 1.11$ volte più osservazioni del test 1. Il metodo di Pitman la calcola a partire dalle medie e dalle varianze delle statistiche [@vandervaart1998, Capitolo 14]. Supponi che un test rifiuti per valori grandi di $T_n$ e che, vicino a $\theta = 0$, $\sqrt n \, (T_n - \mu(\theta))/\tau(\theta)$ tenda alla legge normale standard, in modo abbastanza uniforme in $\theta$, con $\mu$ derivabile e $\tau$ continua. L'**efficacia** del test è $e = \frac{\mu'(0)^2}{\tau(0)^2}$ e l'efficienza del test 2 rispetto al test 1 è $\frac{e_2}{e_1}$. Usiamo questo risultato senza dimostrazione.

::: proposition prop:perm-are-sign (L'efficienza del test dei segni) {lean="none: rests on def:perm-are"}
Sia $f$ continua in 0 con $f(0) > 0$. L'efficienza del test dei segni rispetto al [[t-test|test t]] (@prop:hyt-t-test) è $4 \sigma^2 f(0)^2$. Per la legge normale vale $\frac{2}{\pi} = 0.637$.
:::

::: proof
Per il test $t$ prendi $T_n = \bar X$: $\mu(\theta) = \theta$ e $\tau = \sigma$, quindi $e_t = \frac{1}{\sigma^2}$. Sostituire $\sigma$ con la deviazione standard campionaria non cambia il limite, per il teorema di Slutsky (@thm:sdist-slutsky). Per il test dei segni prendi $T_n = \frac Sn$, una media degli indicatori $1\{X_i > 0\}$: $\mu(\theta) = P_\theta(X > 0) = \int_{-\theta}^\infty f(x) \, dx$, quindi $\mu'(0) = f(0)$ e $\tau(0) = \frac12$. Quindi $e_s = 4 f(0)^2$ e il rapporto è $4 \sigma^2 f(0)^2$. Per la legge normale, $f(0) = \frac{1}{\sigma \sqrt{2\pi}}$ dà $\frac{4}{2\pi}$.
:::

Quindi per dati normali il test dei segni richiede circa $\frac{\pi}{2} = 1.57$ volte più osservazioni del test $t$. Per la legge di Laplace $f(x) = \frac12 e^{-|x|}$, con $\sigma^2 = 2$ e $f(0) = \frac12$, l'efficienza è 2.

Nel test dei ranghi con segno lo stesso metodo dà l'efficacia $12 \bigl(\int f^2\bigr)^2$, e l'efficienza rispetto al test $t$ è
$$ e_{W, t}(f) = 12 \, \sigma^2 \Bigl( \int_{-\infty}^\infty f(x)^2 \, dx \Bigr)^2 . $$ {#eq:perm-are-wilcoxon}
Lo stesso valore vale per il test della somma dei ranghi rispetto al [[two-sample-t-test|test t per due campioni]] (per la @prop:hyt-two-sample) [@hodges1956]. Per la legge normale $\int f^2 = \frac{1}{2 \sigma \sqrt \pi}$, quindi $e_{W,t} = \frac{3}{\pi} = 0.955$. Per la legge di Laplace vale 1.5 e per la [[cauchy-distribution|legge di Cauchy]] il test $t$ non funziona e l'efficienza è infinita.

## Il limite di Hodges e Lehmann

::: theorem thm:perm-hodges-lehmann-bound (L'efficienza del test di Wilcoxon è almeno 0.864)
Per ogni densità $f$ con varianza finita $\sigma^2 > 0$,
$$ 12 \, \sigma^2 \Bigl(\int f^2\Bigr)^2 \ge \frac{108}{125} = 0.864 , $$
con uguaglianza per $f(x) = \frac{3}{20\sqrt5} (5 - x^2)$ su $[-\sqrt5, \sqrt5]$ e 0 altrove.
:::

::: proof
Traslare $f$ non cambia né $\int f^2$ né $\sigma^2$, e $f_c(x) = \frac1c f(\frac xc)$ ha $\int f_c^2 = \frac1c \int f^2$ e varianza $c^2 \sigma^2$. Quindi il primo membro non cambia con queste trasformazioni, e possiamo supporre che $f$ abbia media 0 e varianza 1. Allora $\int f = 1$ e $\int x^2 f = 1$.

Sia $a = \frac{3}{20\sqrt5}$, $g(x) = a(5 - x^2)$ per ogni $x$, e $h = \max(g, 0)$, la densità dell'enunciato. Per ogni $x$, $(f - h)^2 \ge 0$ dà $f^2 \ge 2fh - h^2$, e $f \ge 0$ con $h \ge g$ dà $fh \ge fg$. Quindi
$$ \int f^2 \ge 2 \int f g - \int h^2 = 2a(5 - 1) - \int h^2 = \frac{6}{5\sqrt5} - \int h^2 . $$
Un calcolo diretto dà $\int h^2 = a^2 \int_{-\sqrt5}^{\sqrt5} (5 - x^2)^2 \, dx = a^2 \cdot \frac{80\sqrt5}{3} = \frac{3}{5\sqrt5}$. Quindi $\int f^2 \ge \frac{3}{5\sqrt5}$ e $12 (\int f^2)^2 \ge 12 \cdot \frac{9}{125} = \frac{108}{125}$. Per $f = h$ ogni passaggio è un'uguaglianza, e $h$ ha varianza 1.
:::

::: lean thm:perm-hodges-lehmann-bound
:::

Hodges e Lehmann dimostrarono questa maggiorazione nel 1956 [@hodges1956]. Nel caso peggiore il test di Wilcoxon richiede $\frac{125}{108} = 1.16$ volte più osservazioni del test $t$, e per code pesanti può richiederne molte meno. Il test dei segni non ha un minimo così: per la legge uniforme, $4 \sigma^2 f(0)^2 = \frac13$.

## Potenza per simulazione

L'efficienza è un limite per traslazioni piccole e campioni grandi. La @fig:perm-power calcola la potenza per $n = 20$ per simulazione. Per dati normali il test $t$ e il test di Wilcoxon sono vicini (potenza 0.56 e 0.54 con traslazione 0.5), mentre il test dei segni resta indietro (0.39). Per dati di Cauchy l'ordine si inverte: con traslazione 1, il test $t$ ha potenza 0.18, il test di Wilcoxon 0.51 e il test dei segni 0.62. Per la legge di Cauchy si ha $4 f(0)^2 = \frac{4}{\pi^2}$ contro $12 (\int f^2)^2 = \frac{3}{\pi^2}$ per il test di Wilcoxon, quindi lì il test dei segni è il migliore dei due.

::: figure fig:perm-power {fig=p2-perm-power width=0.82}
La potenza dei test per un campione bilaterali di livello 0.05 per $n = 20$ e una traslazione $\theta$, da 2000 campioni per ogni $\theta$ (seme 85). Le curve sono il test $t$ (tratto pieno), il test dei ranghi con segno di Wilcoxon (tratteggiata) e il test dei segni (linea punteggiata). (a) Dati normali. (b) Dati di Cauchy.
:::

I test dei ranghi costano poco quando i dati sono normali e proteggono dalle code pesanti. È la ragione a loro favore che si legge nei numeri di questa sezione.

::: check chk:perm-efficiency
1. Se l'efficienza del test 2 rispetto al test 1 è 0.637, quante osservazioni richiede circa il test 2 quando il test 1 ne richiede 100?
2. Calcola l'efficienza del test dei segni rispetto al test $t$ per la densità logistica $f(x) = \frac{e^{-x}}{(1 + e^{-x})^2}$, con varianza $\frac{\pi^2}{3}$.
3. Perché la dimostrazione del @thm:perm-hodges-lehmann-bound richiede $h \ge g$ e non soltanto $h = g$ su $[-\sqrt5, \sqrt5]$?
:::
