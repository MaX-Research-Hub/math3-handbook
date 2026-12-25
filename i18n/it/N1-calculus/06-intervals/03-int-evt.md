---
title: Il teorema di Weierstrass
source: content/N1-calculus/06-intervals/03-int-evt.md
source_hash: "76c42d5f"
translator: agent
reviewed_by: ""
---

A scuola il valore massimo di $x(1 - x)$ su $[0, 1]$ è $\tfrac14$, in $x = \tfrac12$, e il metodo lo trova ponendo la derivata uguale a zero. Il metodo presuppone che esista un valore massimo. La @fig:int-evt-failures mostra tre funzioni su un intervallo per le quali non esiste. La funzione $1/x$ su $(0, 1]$ non ha maggioranti. La funzione $x$ su $(0, 1)$ ha estremo superiore 1, ma nessun punto dà il valore 1. La terza funzione è definita sull'intervallo chiuso $[0, 1]$, ma salta nel punto in cui i suoi valori si avvicinano all'estremo superiore.

::: figure fig:int-evt-failures {fig=n1-evt-failures width=1}
Tre funzioni senza valore massimo. (a) $1/x$ su $(0, 1]$ è continua e non limitata. (b) $x$ su $(0, 1)$ è continua e limitata, ma l'estremo superiore 1 non è tra i valori; il punto vuoto segna l'estremo mancante. (c) La funzione con $f(x) = x$ per $x < 1$ e $f(1) = 0$ è definita su $[0, 1]$, e anche qui l'estremo superiore 1 non è un valore, perché $f$ salta in 1.
:::

::: definition def:int-extremum (Massimo e minimo)
Sia $f : D \to \mathbb{R}$ e $c \in D$. La funzione $f$ ha un **massimo** in $c$ quando $f(x) \le f(c)$ per ogni $x \in D$, e un **minimo** in $c$ quando $f(x) \ge f(c)$ per ogni $x \in D$. Il numero $f(c)$ è allora il valore massimo, o il valore minimo, di $f$ su $D$.
:::

Il valore massimo è l'estremo superiore dell'insieme dei valori, quando questo estremo superiore è un valore. Il teorema che segue dice che per una funzione continua su un intervallo chiuso e limitato nessuno dei tre casi può presentarsi. La dimostrazione ha due passi. Il primo esclude il caso del pannello (a).

::: lemma lem:int-bounded (Le funzioni continue su intervalli chiusi sono limitate)
Sia $f$ continua su $[a, b]$. Esiste allora un numero $K$ tale che $|f(x)| \le K$ per ogni $x \in [a, b]$.
:::

::: proof
Supponiamo il contrario. Allora per ogni $n$ esiste un $x_n \in [a, b]$ con $|f(x_n)| > n$. La successione $(x_n)$ è limitata, quindi per il @thm:bolzano-weierstrass ammette una sottosuccessiona $(x_{n_k})$ con limite $c$. Poiché $a \le x_{n_k} \le b$ per ogni $k$, la @prop:limit-preserves-le dà $a \le c \le b$. Per il @cor:cont-sequential, $f(x_{n_k}) \to f(c)$. Una successione convergente è limitata (@prop:convergent-bounded), ma $|f(x_{n_k})| > n_k \ge k$ per ogni $k$. È una contraddizione.
:::

::: lean lem:int-bounded
:::

L'ipotesi che l'intervallo sia chiuso entra nella dimostrazione in un punto: il limite $c$ resta in $[a, b]$, dove $f$ è continua. Per $1/x$ su $(0, 1]$ i punti $x_n = 1/(n + 1)$ hanno limite $0$, che non appartiene al dominio.

::: theorem thm:extreme-value (Teorema di Weierstrass)
Sia $f$ continua su $[a, b]$. Allora $f$ ha un massimo e un minimo su $[a, b]$: esistono $c, d \in [a, b]$ tali che $f(d) \le f(x) \le f(c)$ per ogni $x \in [a, b]$.
:::

::: proof
Per il @lem:int-bounded l'insieme dei valori $\{f(x) : x \in [a, b]\}$ è limitato superiormente, quindi ha un estremo superiore $M$ (@def:reals-supremum). Per ogni $n \ge 1$ il numero $M - 1/n$ non è un maggiorante (@prop:reals-sup-approx), quindi esiste un $x_n \in [a, b]$ tale che
$$ M - \frac1n < f(x_n) \le M . $$
Per il @thm:bolzano-weierstrass una sottosuccessiona $(x_{n_k})$ ha limite $c$, e $c \in [a, b]$ come nella dimostrazione del lemma. Per il @cor:cont-sequential, $f(x_{n_k}) \to f(c)$. Le disuguaglianze $M - 1/n_k < f(x_{n_k}) \le M$ e la @prop:limit-preserves-le danno $M \le f(c) \le M$. Quindi $f(c) = M$, e $f$ ha un massimo in $c$. Per il minimo, applichiamo il risultato a $-f$.
:::

La @fig:int-evt mostra i due punti del teorema per un polinomio di terzo grado. Il teorema assicura che i punti esistono, ma non dice dove si trovano.

::: figure fig:int-evt {fig=n1-evt width=0.8}
La funzione $f(x) = 1.2 + 1.5x - 1.1x^2 + 0.2x^3$ su $[a, b] = [0, 3.3]$. Ha il suo valore massimo $M$ in $c \approx 0.905$ e il suo valore minimo $m$ in $d \approx 2.761$. Le linee tratteggiate alle altezze $M$ e $m$ racchiudono l'intero grafico.
:::

::: example ex:int-cubic-extremes (Un massimo senza derivate)
Sia $f(x) = x^3 - 3x$ su $[-2, 2]$. Il teorema dice che esistono un massimo e un minimo. Le fattorizzazioni
$$ 2 - f(x) = (2 - x)(x + 1)^2 , \qquad f(x) + 2 = (x + 2)(x - 1)^2 $$
mostrano che $f(x) \le 2$ e $f(x) \ge -2$ per $x \in [-2, 2]$. Il valore massimo 2 è raggiunto in $x = -1$ e all'estremo $x = 2$, e il valore minimo $-2$ in $x = 1$ e all'estremo $x = -2$. Un metodo che guarda solo i punti in cui la derivata è zero trova $-1$ e $1$, e perde i due estremi dell'intervallo. Qui non è un problema, ma per $f(x) = x$ su $[0, 1]$ il massimo e il minimo si trovano soltanto agli estremi.
:::

Con il @cor:int-image-interval i due teoremi si riuniscono in un unico enunciato sulle immagini.

::: corollary cor:int-image-closed (L'immagine di un intervallo chiuso)
Sia $f$ continua su $[a, b]$, con valore minimo $m$ e valore massimo $M$. Allora $f([a, b]) = [m, M]$.
:::

::: proof
I valori appartengono a $[m, M]$ per la definizione di $m$ e $M$. Sia $m$ che $M$ sono valori, e per il @thm:intermediate-value sull'intervallo compreso tra i punti $d$ e $c$, lo è anche ogni numero compreso tra i due.
:::

Ogni ipotesi del @thm:extreme-value è necessaria, e la @fig:int-evt-failures mostra che cosa va storto quando ne manca una. Anche su un intervallo non limitato il teorema non vale: $x$ su $[0, \infty)$ non ha massimo, e $1/(1 + x^2)$ su $[0, \infty)$ ha massimo 1 in 0 ma non ha minimo, poiché i suoi valori tendono a 0 senza mai raggiungerlo.

::: pitfall pit:int-evt-location
Il teorema è un enunciato di esistenza. Non dice che il massimo si trovi in un punto dove la derivata è zero, e non dà un metodo per trovarlo. Su $[a, b]$ il massimo e il minimo possono trovarsi agli estremi dell'intervallo, come per $x$ su $[0, 1]$, oppure in punti dove $f$ non ha derivata, come per $|x|$ su $[-1, 1]$, il cui minimo è in 0. Il Capitolo 8 elenca i tre tipi di candidati: estremi dell'intervallo, punti con derivata zero e punti senza derivata.
:::

::: check chk:int-evt
1. $x^2$ ha un massimo su $(-1, 2]$? Un minimo? Il teorema si applica?
2. Dai un esempio di funzione continua su $(0, 1)$ che ha sia massimo sia minimo, e uno di funzione che non ha né l'uno né l'altro.
3. In quale punto della dimostrazione del @thm:extreme-value si usa che $f$ è continua nel punto $c$?
:::
