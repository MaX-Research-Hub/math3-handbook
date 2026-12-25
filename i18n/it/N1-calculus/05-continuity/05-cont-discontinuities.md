---
title: Tipi di discontinuità
source: content/N1-calculus/05-continuity/05-cont-discontinuities.md
source_hash: "7a9eb159"
translator: agent
reviewed_by: ""
---

Un parcheggio fa pagare 2 euro per ogni ora iniziata. Una sosta di $t$ ore costa $f(t) = 2\lceil t \rceil$ euro per $t > 0$: 2 euro per $t = 1$, ma 4 euro per $t = 1.01$. Il grafico è a gradini e a ogni ora piena il prezzo salta di 2. In $t = 1$ la funzione ha i due limiti laterali, 2 da sinistra e 4 da destra, e sono diversi. È il modo più comune di non essere continua, ed è il primo dei tre casi della @fig:cont-failures all'inizio del capitolo.

::: definition def:jump-discontinuity (Discontinuità di salto)
Sia $f$ definita su un intorno di $a$. Se entrambi i limiti laterali $f(a^-) = \lim_{x \to a^-} f(x)$ e $f(a^+) = \lim_{x \to a^+} f(x)$ esistono e sono diversi, allora $f$ ha una **discontinuità di salto** in $a$, e il numero $f(a^+) - f(a^-)$ è il salto di $f$ in $a$.
:::

::: definition def:cont-removable (Discontinuità eliminabile)
Se $\lim_{x \to a} f(x) = L$ esiste ma $f(a) \ne L$, allora $f$ ha una **discontinuità eliminabile** in $a$.
:::

Il nome dice che cosa possiamo fare: se cambiamo il solo valore $f(a)$ e lo poniamo uguale a $L$, la nuova funzione è continua in $a$. Allo stesso modo una funzione non definita in $a$, ma che in $a$ ha limite, può essere estesa a una funzione continua in $a$. La funzione $(x^2 - 1)/(x - 1)$, con il valore 2 in 1, diventa $x + 1$. Un salto non può essere eliminato in questo modo: nessun valore in $a$ è vicino sia a $f(a^-)$ sia a $f(a^+)$.

Ogni altra discontinuità ha almeno un limite laterale che non esiste. Una discontinuità di questo tipo si dice a volte essenziale. Si presenta quando la funzione cresce oltre ogni numero, come $1/x$ vicino a 0 con qualsiasi valore in 0, o quando oscilla, come $\sin(1/x)$ nella @fig:cont-failures (c).

::: example ex:cont-classify (Classificare le discontinuità)
1. La funzione parte intera $\lfloor x \rfloor$, il più grande intero $\le x$ (@def:reals-integer-part), è continua in ogni $a$ che non è intero: sull'intervallo $(\lfloor a \rfloor, \lfloor a \rfloor + 1)$ è costante. In un intero $n$ si ha $f(n^-) = n - 1$ e $f(n^+) = n = f(n)$, un salto di 1.
2. Sia $f(x) = x^2$ per $x \ne 1$ e $f(1) = 2$. Il limite in 1 è 1, e la discontinuità è eliminabile, come nella @fig:cont-failures (b).
3. La funzione segno, $-1$ per $x < 0$, $0$ in 0 e $1$ per $x > 0$, ha un salto di 2 in 0. Nessuna scelta del valore in 0 la rende continua.
4. Sia $f(x) = 1/x$ per $x \ne 0$ e $f(0) = 0$. Allora $f(x) \to \infty$ per $x \to 0^+$, quindi il limite da destra non esiste, e la discontinuità è essenziale.
:::

Per una funzione crescente è possibile solo il primo tipo. Una funzione crescente non può oscillare, e vicino ad $a$ è limitata dai valori che assume in due punti ai due lati di $a$. Quindi ha i limiti laterali, come una successione monotona e limitata ha un limite (@thm:monotone-convergence).

::: proposition prop:cont-monotone-one-sided (Limiti laterali delle funzioni monotone)
Sia $f$ crescente su un intervallo aperto $I$, cioè $f(x) \le f(y)$ ogni volta che $x < y$ in $I$, e sia $a \in I$. Allora esistono entrambi i limiti laterali, e
$$ f(a^-) = \sup\{f(x) : x \in I,\ x < a\} \le f(a) \le \inf\{f(x) : x \in I,\ x > a\} = f(a^+) . $$
Quindi $f$ è continua in $a$, oppure ha una discontinuità di salto in $a$ con salto $f(a^+) - f(a^-) > 0$.
:::

::: proof
L'insieme $\{f(x) : x < a\}$ non è vuoto ed è maggiorato da $f(a)$, quindi ha un estremo superiore $s \le f(a)$ (@def:reals-supremum). Sia $\varepsilon > 0$. Poiché $s - \varepsilon$ non è un maggiorante, esiste un $c < a$ in $I$ con $f(c) > s - \varepsilon$. Per ogni $x$ con $c < x < a$, la funzione è crescente, quindi $s - \varepsilon < f(c) \le f(x) \le s$. Con $\delta = a - c$ questo dimostra che $\lim_{x \to a^-} f(x) = s$. Il limite da destra è l'estremo inferiore, con lo stesso ragionamento ma con l'ordine invertito. Se i due limiti laterali sono uguali, allora entrambi valgono $f(a)$, che sta fra loro, e la @prop:cont-two-sides dà la continuità in $a$. Altrimenti c'è un salto.
:::

::: lean prop:cont-monotone-one-sided
:::

Una funzione decrescente ha la stessa proprietà, poiché $-f$ è crescente. Una funzione crescente può comunque avere molti salti: $\lfloor x \rfloor$ ne ha uno a ogni intero, e l'@exr:cont-jumps-at-rationals ne costruisce una con un salto a ogni numero razionale. Ma i suoi salti sono al più un'infinità numerabile.

::: proposition prop:monotone-discontinuities-countable (Le discontinuità di una funzione monotona sono al più numerabili)
L'insieme dei punti di discontinuità di una funzione monotona su un intervallo aperto $I$ è finito o numerabile.
:::

::: proof
Sia $f$ crescente; per una $f$ decrescente si usa $-f$. Per la @prop:cont-monotone-one-sided ogni discontinuità $a$ è un salto, quindi l'intervallo aperto $J_a = (f(a^-), f(a^+))$ non è vuoto. Per il @thm:reals-rationals-dense possiamo scegliere un numero razionale $r(a)$ in $J_a$. Per due discontinuità $a < b$, prendiamo un punto $c$ con $a < c < b$; allora
$$ f(a^+) \le f(c) \le f(b^-) , $$
quindi ogni punto di $J_a$ è minore di ogni punto di $J_b$. Gli intervalli sono disgiunti, e quindi $r(a) \ne r(b)$. L'applicazione $a \mapsto r(a)$ è un'iniezione dall'insieme delle discontinuità in $\mathbb{Q}$. I razionali sono numerabili (F1, Capitolo 10), e quindi l'insieme delle discontinuità è finito o numerabile.
:::

La dimostrazione non dà un elenco delle discontinuità, solo un'iniezione in $\mathbb{Q}$. L'@exr:cont-monotone-jumps fornisce una seconda dimostrazione che conta i salti grandi.

::: pitfall pit:cont-jump-needs-both-limits
Una funzione discontinua in $a$ non ha sempre un salto in $a$. La parola «salto» richiede che esistano entrambi i limiti laterali. La funzione $\sin(1/x)$, con qualsiasi valore in 0, non ha un salto in 0, e nemmeno $1/x$. La proposizione sulle funzioni monotone è utile proprio perché esclude questi casi.
:::

::: check chk:cont-discontinuities
1. Classifica la discontinuità in 0 di $f(x) = x/|x|$ con $f(0) = 0$, e di $g(x) = x^2/|x|$ con $g(0) = 1$.
2. Per $f(x) = \lfloor 2x \rfloor$, elenca le discontinuità in $[0, 2]$ e i loro salti.
3. Una funzione crescente su $(0, 1)$ può avere una discontinuità eliminabile? Usa la @prop:cont-monotone-one-sided.
:::
