---
title: Linearità e valore atteso di una funzione
source: content/P1-probability/04-expectation/04-exp-linearity.md
source_hash: "823b0262"
translator: agent
reviewed_by: ""
---

A una festa, $n$ ospiti lasciano i loro cappelli all'ingresso. Alla fine, i cappelli tornano in ordine casuale: ognuna delle $n!$ disposizioni ha la stessa probabilità. In media, quanti ospiti ritrovano il proprio cappello? La distribuzione di questo numero non è semplice: la probabilità che nessuno ritrovi il proprio cappello si calcola con le dismutazioni di D1. Ma la media è 1, per ogni $n$, e per dimostrarlo bastano due righe. Usa la regola più utile di questo capitolo: il valore atteso di una somma è la somma dei valori attesi.

## Linearità e monotonia

::: theorem thm:linearity-expectation (Linearità e monotonia)
Siano $X$ e $Y$ variabili aleatorie integrabili su uno stesso spazio di probabilità, e siano $a, b \in \mathbb{R}$. Allora $aX + bY$ è integrabile e
$$ \mathbb{E}[aX + bY] = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$
Se $X \le Y$ per ogni esito, allora $\mathbb{E}[X] \le \mathbb{E}[Y]$.
:::

::: proof
La dimostrazione ha tre passaggi. Il primo è completo qui. Il secondo usa la parte 1 del @thm:exp-general-agrees, che è dimostrata in N6.

Passo 1: un numero finito di valori. Sia $X$ a valori $s \in S$ e $Y$ a valori $t \in T$, con $S$ e $T$ finiti. Gli eventi $A_{st} = \{X = s, Y = t\}$ sono disgiunti e la loro unione è $\Omega$. Quindi $\mathbb{P}(X = s) = \sum_{t} \mathbb{P}(A_{st})$ e $\mathbb{E}[X] = \sum_{s, t} s \, \mathbb{P}(A_{st})$, e nello stesso modo $\mathbb{E}[Y] = \sum_{s, t} t \, \mathbb{P}(A_{st})$. La variabile $Z = aX + bY$ vale $z$ sull'unione degli eventi $A_{st}$ con $as + bt = z$. Quindi
$$ \mathbb{E}[Z] = \sum_{z} z \sum_{as + bt = z} \mathbb{P}(A_{st}) = \sum_{s, t} (as + bt) \, \mathbb{P}(A_{st}) = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$

Passo 2: $X, Y \ge 0$ e $a, b \ge 0$. Poni $X_n = \psi_n(X)$ e $Y_n = \psi_n(Y)$. Le variabili $a X_n + b Y_n$ hanno un numero finito di valori, sono almeno 0 e crescono verso $aX + bY$. Per la parte 1 del @thm:exp-general-agrees e per il Passo 1,
$$ \mathbb{E}[aX + bY] = \lim_n \mathbb{E}[a X_n + b Y_n] = \lim_n \big(a \, \mathbb{E}[X_n] + b \, \mathbb{E}[Y_n]\big) = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] , $$
anche quando alcuni valori sono $\infty$. In particolare, $0 \le X \le Y$ dà $\mathbb{E}[Y] = \mathbb{E}[X] + \mathbb{E}[Y - X] \ge \mathbb{E}[X]$.

Passo 3: il caso generale. Da $|aX + bY| \le |a| \, |X| + |b| \, |Y|$ e dal Passo 2, $\mathbb{E}[|aX + bY|] \le |a| \, \mathbb{E}[|X|] + |b| \, \mathbb{E}[|Y|] < \infty$, quindi $aX + bY$ è integrabile. Per $a = -1$: $(-X)^+ = X^-$ e $(-X)^- = X^+$, quindi $\mathbb{E}[-X] = -\mathbb{E}[X]$. Per $a > 0$: $(aX)^\pm = a X^\pm$, quindi $\mathbb{E}[aX] = a \, \mathbb{E}[X]$ per il Passo 2. Per la somma, poni $Z = X + Y$. Allora $Z^+ - Z^- = X^+ - X^- + Y^+ - Y^-$, quindi
$$ Z^+ + X^- + Y^- = Z^- + X^+ + Y^+ . $$
Tutti e due i membri sono somme di variabili integrabili non negative. Il Passo 2 dà $\mathbb{E}[Z^+] + \mathbb{E}[X^-] + \mathbb{E}[Y^-] = \mathbb{E}[Z^-] + \mathbb{E}[X^+] + \mathbb{E}[Y^+]$, e tutti questi numeri sono finiti. Riordinando: $\mathbb{E}[Z] = \mathbb{E}[X] + \mathbb{E}[Y]$. Infine, se $X \le Y$, allora $Y - X \ge 0$, quindi $\mathbb{E}[Y] - \mathbb{E}[X] = \mathbb{E}[Y - X] \ge 0$.
:::

::: lean thm:linearity-expectation
:::

Per induzione, $\mathbb{E}[X_1 + \cdots + X_n] = \mathbb{E}[X_1] + \cdots + \mathbb{E}[X_n]$ per variabili integrabili $X_1, \ldots, X_n$. Vale anche $\mathbb{E}[X + c] = \mathbb{E}[X] + c$ per una costante $c$, e $|\mathbb{E}[X]| \le \mathbb{E}[|X|]$, da $-|X| \le X \le |X|$. Non serve l'indipendenza: le variabili possono essere correlate in qualsiasi modo.

::: example ex:exp-hats (Un esempio svolto: i cappelli)
Sia $I_k$ l'indicatrice dell'evento «l'ospite $k$ ritrova il proprio cappello». Ogni cappello ha la stessa probabilità di andare a ogni ospite, quindi $\mathbb{E}[I_k] = \mathbb{P}(I_k = 1) = \frac1n$. Il numero di ospiti che ritrovano il proprio cappello è $N = I_1 + \cdots + I_n$. Per linearità,
$$ \mathbb{E}[N] = \sum_{k=1}^{n} \mathbb{E}[I_k] = n \cdot \frac1n = 1 . $$
Gli eventi non sono indipendenti: se $n - 1$ ospiti hanno il proprio cappello, anche l'ultimo ospite ha il proprio. Per la linearità questo non conta.
:::

Allo stesso modo, il numero di teste in $n$ lanci di una moneta con probabilità $p$ di testa è una somma di $n$ indicatrici, ognuno con media $p$. Quindi la sua media è $np$. Il Capitolo 5 ottiene questo risultato dalle probabilità binomiali con più lavoro.

## Il valore atteso di una funzione di X

Sia $X$ un dado equilibrato. Quanto vale $\mathbb{E}[X^2]$? La variabile $Y = X^2$ ha valori 1, 4, 9, 16, 25, 36, ognuno con probabilità $\frac16$, quindi $\mathbb{E}[Y] = \frac{91}{6}$. Non abbiamo bisogno della distribuzione di $Y$: possiamo pesare i valori $x^2$ per le probabilità $p_X(x)$ di $X$. Quando $g$ non è iniettiva, più valori di $X$ danno lo stesso valore di $g(X)$, e le loro probabilità si sommano, come nella @fig:exp-lotus. Gli statistici usavano questa regola molto prima che qualcuno la dimostrasse, e per questo porta il nome di «legge dello statistico inconsapevole».

::: figure fig:exp-lotus {fig=p1-lotus width=1}
La legge dello statistico inconsapevole per $X$ uniforme su $\{-2, -1, 0, 1, 2\}$ e $g(x) = x^2$. (a) La funzione di massa di $X$, con frecce verso i valori di $g$. (b) La funzione di massa di $Y = X^2$: le barre in 1 e 4 raccolgono ognuna due barre. Tutti e due i modi danno $\mathbb{E}[X^2] = 2$.
:::

::: theorem thm:lotus (Legge dello statistico inconsapevole)
Sia $X$ una variabile aleatoria e $g : \mathbb{R} \to \mathbb{R}$ una funzione tale che $g(X)$ sia una variabile aleatoria.

1. Se $X$ è discreta a valori $x \in S$, allora $g(X)$ è integrabile esattamente quando $\sum_{x \in S} |g(x)| \, p_X(x) < \infty$, e in tal caso
$$ \mathbb{E}[g(X)] = \sum_{x \in S} g(x) \, p_X(x) . $$
2. Se $X$ ha densità $f_X$ e $g$ è continua a tratti, allora $g(X)$ è integrabile esattamente quando $\int_{-\infty}^{\infty} |g(x)| f_X(x) \, dx < \infty$, e in tal caso
$$ \mathbb{E}[g(X)] = \int_{-\infty}^{\infty} g(x) \, f_X(x) \, dx . $$
:::

::: proof
Parte 1. La variabile $Y = g(X)$ è discreta, a valori $y \in g(S)$. L'evento $\{Y = y\}$ è l'unione disgiunta degli eventi $\{X = x\}$ con $g(x) = y$, quindi $p_Y(y) = \sum_{x : g(x) = y} p_X(x)$. Una somma di termini non negativi può essere raggruppata in qualsiasi modo, quindi
$$ \sum_{y} |y| \, p_Y(y) = \sum_{y} \sum_{x : g(x) = y} |g(x)| \, p_X(x) = \sum_{x \in S} |g(x)| \, p_X(x) . $$
Questo dimostra la condizione. Quando le somme sono finite, raggruppa i termini con $g(x) > 0$ e i termini con $g(x) < 0$ nello stesso modo, e sottrai.

Parte 2. La dimostrazione generale è in N6. Dimostriamo il caso in cui $g$ è derivabile su un intervallo aperto $J$ che contiene i valori di $X$, con $g' > 0$ e $g'$ continua. Allora $g$ è strettamente crescente, e per il @thm:density-transform la variabile $Y = g(X)$ ha densità $f_Y(y) = f_X(h(y)) \, h'(y)$ su $g(J)$, dove $h$ è l'inversa di $g$. La sostituzione $y = g(x)$, $x = h(y)$ dà
$$ \int_{g(J)} |y| \, f_Y(y) \, dy = \int_{g(J)} |y| \, f_X(h(y)) \, h'(y) \, dy = \int_J |g(x)| \, f_X(x) \, dx , $$
e lo stesso senza i valori assoluti.
:::

::: lean thm:lotus
:::

::: example ex:exp-lotus-examples (Valori attesi di funzioni)
1. Per $X$ uniforme su $[0, 1]$: $\mathbb{E}[X^2] = \int_0^1 x^2 \, dx = \frac13$, e $\mathbb{E}[X^2]$ non è $\mathbb{E}[X]^2 = \frac14$.
2. Per $X$ esponenziale di parametro $\lambda$ e $t < \lambda$: $\mathbb{E}[e^{tX}] = \int_0^\infty e^{tx} \lambda e^{-\lambda x} \, dx = \frac{\lambda}{\lambda - t}$. Per $t \ge \lambda$ l'integrale diverge e $e^{tX}$ non è integrabile.
3. Per la prima testa $N$ con una moneta equilibrata: $\mathbb{E}[2^{-N}] = \sum_n 2^{-n} 2^{-n} = \frac13$.
:::

Un controesempio: il valore atteso non è moltiplicativo. Sia $X$ uguale a $1$ o $-1$, ognuno con probabilità $\frac12$, e sia $Y = X$. Allora $\mathbb{E}[X] \, \mathbb{E}[Y] = 0$, ma $XY = X^2 = 1$, quindi $\mathbb{E}[XY] = 1$. Il Capitolo 7 mostra che $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ vale per variabili indipendenti.

::: pitfall pit:exp-g-of-mean (La media di g(X) non è g della media)
In generale $\mathbb{E}[g(X)] \ne g(\mathbb{E}[X])$. La legge uniforme dà $\mathbb{E}[X^2] = \frac13$ e $\mathbb{E}[X]^2 = \frac14$. Un'automobile che percorre metà del tragitto a 30 km/h e metà a 90 km/h non ha velocità media 60 km/h. Il tempo è la media di $1/v$, non $1/$ la media di $v$. L'uguaglianza vale per $g(x) = ax + b$, per linearità. Per una $g$ convessa, la @sec:exp-jensen dice quale membro è maggiore.
:::

::: check chk:exp-linearity
1. Trova la media della somma di due dadi equilibrati in due modi: dalle 36 combinazioni di esiti, e per linearità.
2. Si lanciano dieci dadi equilibrati. Trova il numero atteso di sei.
3. Sia $X$ uniforme su $\{1, 2, 3\}$. Trova $\mathbb{E}[1/X]$ e confrontalo con $1/\mathbb{E}[X]$.
:::
