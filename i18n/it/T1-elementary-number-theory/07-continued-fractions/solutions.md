---
title: Soluzioni
source: content/T1-elementary-number-theory/07-continued-fractions/solutions.md
source_hash: "93668c5a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cfr-finite
1. $43/19 = [2; 3, 1, 4]$ e $19/43 = [0; 2, 3, 1, 4]$. Poiché $19/43 = 0 + 1/(43/19)$, il secondo sviluppo è il primo con uno 0 davanti.
2. $[3; 4] = \frac{13}{4}$, quindi $[2; 3, 4] = 2 + \frac{4}{13} = \frac{30}{13}$ e $[1; 2, 3, 4] = 1 + \frac{13}{30} = \frac{43}{30}$.
3. $5/3 = [1; 1, 2] = [1; 1, 1, 1]$.
:::

::: answer chk:cfr-convergents
1. Con $a_n = 2, 3, 1, 4$, la tabella dà $p_n = 2, 7, 9, 43$ e $q_n = 1, 3, 4, 19$. Per $n = 3$, $p_3 q_2 - p_2 q_3 = 43 \cdot 4 - 9 \cdot 19 = 172 - 171 = 1 = (-1)^2$.
2. $x = 4$, $y = 9$ è una soluzione. Come nella @sec:cfr-convergents, tutte le soluzioni sono $x = 4 + 19t$, $y = 9 + 43t$ con $t \in \mathbb{Z}$.
3. Per $n \geq 1$, $q_n = a_n q_{n-1} + q_{n-2} \geq q_{n-1}$, poiché $a_n \geq 1$ e $q_{n-2} \geq 0$. Per $n \geq 2$, $q_{n-2} \geq 1$, quindi la disuguaglianza è stretta.
:::

::: answer chk:cfr-infinite
1. $\sqrt 2 - 1 = [0; 2, 2, 2, \dots]$ e $1/\sqrt 2 = [0; 1, 2, 2, 2, \dots]$, poiché $1/x = [0; a_0, a_1, \dots]$ per $x > 1$.
2. $41/29 = p_4/q_4$ e $q_5 = 70$. Quindi $1/(29 \cdot 99) < |\sqrt 2 - 41/29| < 1/(29 \cdot 70)$, cioè tra $1/2871$ e $1/2030$. Il valore esatto è circa $1/2378$.
3. Le convergenti dispari $\frac32$ e $\frac{17}{12}$ sono maggiori di $\sqrt 2$. Quelle pari, $1$ e $\frac75$, sono minori.
:::

::: answer chk:cfr-best
1. $\frac75 = p_2/q_2$ è una convergente con $n \geq 1$, quindi è una migliore approssimazione. $\frac43$ non lo è: $|2\sqrt 2 - 3| \approx 0.172$ è minore di $|3\sqrt 2 - 4| \approx 0.243$, con denominatore minore 2.
2. $|\pi - 22/7| \approx 0.00126$ e $1/(2 \cdot 7^2) \approx 0.0102$. Il criterio è soddisfatto e infatti $\frac{22}{7} = p_1/q_1$.
3. Le convergenti sono $\frac11, \frac32, \frac75$ e il denominatore successivo 12 supera 10. Quindi $t = \lfloor (10 - 2)/5 \rfloor = 1$ e la frazione intermedia è $\frac{3 + 7}{2 + 5} = \frac{10}{7}$. Poiché $|\sqrt 2 - \frac75| \approx 0.01421$ e $|\sqrt 2 - \frac{10}{7}| \approx 0.01436$, la risposta è $\frac75$.
:::

::: answer chk:cfr-periodic
1. $y = [\overline{2; 1}]$ soddisfa $y = 2 + 1/(1 + 1/y) = 2 + y/(y + 1)$, quindi $y^2 - 2y - 2 = 0$ e $y = 1 + \sqrt 3$, con $P = Q = 1$ e $d = 3$.
2. Le terne $(P_k, Q_k, a_k)$ sono $(0, 1, 3)$, $(3, 5, 1)$, $(2, 2, 2)$, $(2, 5, 1)$, $(3, 1, 6)$ e poi di nuovo $(3, 5, 1)$. Quindi $\sqrt{14} = [3; \overline{1, 2, 1, 6}]$.
3. No: il suo coniugato $(1 - \sqrt{13})/2 \approx -1.30$ è minore di $-1$. Quindi lo sviluppo non è puramente periodico. Infatti $(1 + \sqrt{13})/2 = [2; \overline{3}]$ e $x_1 = (3 + \sqrt{13})/2$ è ridotto.
:::

::: answer chk:cfr-famous
1. Con $a_n = 2, 1, 2, 1, 1, 4$, la ricorrenza dà $p_n = 2, 3, 8, 11, 19, 87$ e $q_n = 1, 1, 3, 4, 7, 32$.
2. Lo sviluppo è infinito, quindi $e$ è irrazionale e $A \neq 0$. Una radice di un'equazione di questo tipo con $A \neq 0$ sarebbe un irrazionale quadratico, con sviluppo periodico per il @thm:cfr-lagrange-periodic. Uno sviluppo periodico assume solo un numero finito di valori, ma i quozienti parziali $2k$ di $e$ non sono limitati.
3. $\log_2 \frac43 + \log_2 \frac98 + \log_2 \frac{16}{15} = \log_2 \frac{4 \cdot 9 \cdot 16}{3 \cdot 8 \cdot 15} = \log_2 \frac{576}{360} = \log_2 \frac85$.
:::

## Esercizi

::: solution exr:cfr-expand-rationals
$355/113 = [3; 7, 16]$, con le convergenti $3, \frac{22}{7}, \frac{355}{113}$. Poi, $89/55 = [1; 1, 1, 1, 1, 1, 1, 1, 2]$, con le convergenti $1, 2, \frac32, \frac53, \frac85, \frac{13}{8}, \frac{21}{13}, \frac{34}{21}, \frac{89}{55}$, quozienti di numeri di Fibonacci. Infine, $-17/5 = -4 + \frac35$, quindi $-17/5 = [-4; 1, 1, 2]$, con le convergenti $-4, -3, -\frac72, -\frac{17}{5}$.
:::

::: solution exr:cfr-sqrt-small
Per $\sqrt 3$ le terne $(P_k, Q_k, a_k)$ sono $(0, 1, 1)$, $(1, 2, 1)$, $(1, 1, 2)$, quindi $\sqrt 3 = [1; \overline{1, 2}]$. Le convergenti sono $\frac11, \frac21, \frac53, \frac74, \frac{19}{11}, \frac{26}{15}, \frac{71}{41}$ e $p^2 - 3q^2$ assume i valori $-2, 1, -2, 1, -2, 1, -2$.

Per $\sqrt 7$ le terne sono $(0, 1, 2)$, $(2, 3, 1)$, $(1, 2, 1)$, $(1, 3, 1)$, $(2, 1, 4)$, quindi $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$. Le convergenti sono $\frac21, \frac31, \frac52, \frac83, \frac{37}{14}, \frac{45}{17}, \frac{82}{31}, \frac{127}{48}$ e $p^2 - 7q^2$ assume i valori $-3, 2, -3, 1, -3, 2, -3, 1$. In tutti e due i casi il valore 1 compare alla fine di ogni periodo.
:::

::: solution exr:cfr-linear
$43/19 = [2; 3, 1, 4]$ ha $p_2/q_2 = 9/4$ e $43 \cdot 4 - 19 \cdot 9 = 1$. Moltiplica per 5: $x = 20$, $y = 45$ risolve $43x - 19y = 5$. Come nella @sec:cfr-convergents, il lemma di Euclide dà tutte le soluzioni $x = 20 + 19t$, $y = 45 + 43t$ con $t \in \mathbb{Z}$.

Per $89/55$, la penultima convergente è $34/21$ e $89 \cdot 21 - 34 \cdot 55 = -1$. Quindi $89 \cdot (-21) + 55 \cdot 34 = 1$ e tutte le soluzioni sono $x = -21 + 55t$, $y = 34 - 89t$ con $t \in \mathbb{Z}$.
:::

::: solution exr:cfr-value
Sia $y = [\overline{2; 3}]$. Allora $y = 2 + 1/(3 + 1/y) = 2 + y/(3y + 1)$, quindi $3y^2 - 6y - 2 = 0$ e $y = 1 + \sqrt{15}/3$, la radice positiva. Allora
$$
[1; \overline{2, 3}] = 1 + \frac1y = 1 + \frac{3}{3 + \sqrt{15}} = 1 + \frac{3(\sqrt{15} - 3)}{6} = \frac{-1 + \sqrt{15}}{2} .
$$
Come verifica, $(\sqrt{15} - 1)/2 \approx 1.4365$ e lo sviluppo inizia con $1, 2, 3, 2, 3$.
:::

::: solution exr:cfr-constant
Il valore $x = [a; a, a, \dots]$ soddisfa $x = a + 1/x$, poiché lo sviluppo di $x_1$ è quello di $x$. Quindi $x^2 - ax - 1 = 0$ e $x > 0$ dà $x = \bigl(a + \sqrt{a^2 + 4}\bigr)/2$. Per $a = 1$ ottieni $\varphi = (1 + \sqrt 5)/2$ e per $a = 2$ ottieni $(2 + \sqrt 8)/2 = 1 + \sqrt 2$.
:::

::: solution exr:cfr-sqrt-families
Poiché $a^2 < a^2 + 1 < (a + 1)^2$, la parte intera di $\sqrt{a^2 + 1}$ è $a$. Allora $x_1 = 1/(\sqrt{a^2 + 1} - a) = \sqrt{a^2 + 1} + a$, con parte intera $2a$, e $x_1 - 2a = \sqrt{a^2 + 1} - a = 1/x_1$. Quindi $x_2 = x_1$ e $\sqrt{a^2 + 1} = [a; \overline{2a}]$.

Poiché $a^2 < a^2 + 2 < (a + 1)^2$ per $a \geq 1$, si ha di nuovo $a_0 = a$. Ora $x_1 = 1/(\sqrt{a^2 + 2} - a) = (\sqrt{a^2 + 2} + a)/2$. Il numeratore è compreso tra $2a$ e $2a + 2$, quindi $a_1 = a$ e $x_1 - a = (\sqrt{a^2 + 2} - a)/2$. Allora $x_2 = 2/(\sqrt{a^2 + 2} - a) = \sqrt{a^2 + 2} + a$, quindi $a_2 = 2a$ e $x_3 = 1/(\sqrt{a^2 + 2} - a) = x_1$. Quindi $\sqrt{a^2 + 2} = [a; \overline{a, 2a}]$.

Per $a \geq 2$, gli stessi passaggi danno $\sqrt{a^2 - 1} = [a - 1; \overline{1, 2a - 2}]$. Qui $x_1 = (\sqrt{a^2 - 1} + a - 1)/(2a - 2)$ ha parte intera 1 e $x_2 = \sqrt{a^2 - 1} + a - 1$. Per $a = 2$ ottieni $\sqrt 3 = [1; \overline{1, 2}]$.
:::

::: solution exr:cfr-between
Sia $\delta = p_{n+1} q_n - p_n q_{n+1} = \pm 1$. Il determinante è $\pm 1$, quindi esistono interi $u$ e $v$ tali che $p = u p_n + v p_{n+1}$ e $q = u q_n + v q_{n+1}$. Allora
$$
p q_n - p_n q = v \delta, \qquad p_{n+1} q - p q_{n+1} = u \delta .
$$
Poiché $p/q$ è strettamente compreso tra le due convergenti, $p/q - p_n/q_n$ e $p_{n+1}/q_{n+1} - p/q$ hanno tutti e due il segno di $\delta$. Quindi $u \geq 1$ e $v \geq 1$, e $q = u q_n + v q_{n+1} \geq q_n + q_{n+1} > q_{n+1}$. Il denominatore minimo si ottiene per $u = v = 1$, cioè la frazione $(p_n + p_{n+1})/(q_n + q_{n+1})$.
:::

::: solution exr:cfr-reverse
Per $n = 0$, $p_0/p_{-1} = a_0 = [a_0]$. Per $n \geq 1$, la ricorrenza dà
$$
\frac{p_n}{p_{n-1}} = a_n + \frac{p_{n-2}}{p_{n-1}} = a_n + \frac{1}{p_{n-1}/p_{n-2}} ,
$$
e l'induzione su $n$ dà la tesi. Qui $a_0 \geq 1$ garantisce che tutti i $p_n \geq 1$. Lo stesso ragionamento funziona per $q_n/q_{n-1}$, partendo da $q_1/q_0 = a_1$. Per $67/29 = [2; 3, 4, 2]$, $p_3/p_2 = 67/30 = [2; 4, 3, 2]$ e $q_3/q_2 = 29/13 = [2; 4, 3]$.
:::

::: solution exr:cfr-periods
Un ciclo su $d$ con `Sqrt` richiede meno di un secondo. Tra i non quadrati $d \leq 10^5$, 11486 periodi hanno lunghezza dispari. Il periodo più lungo ha lunghezza 750, per $d = 95131$. Per $d \leq 200$, il più lungo ha lunghezza 22, per $d = 166$, come nella @fig:cfr-sqrt-periods.
:::

::: solution exr:cfr-best-converse
Sia $p/q$ una migliore approssimazione. Poiché $q \geq 1 = q_0$ e $q_n \to \infty$, esiste un $n$ massimo tale che $q_n \leq q$, e allora $q < q_{n+1}$. Supponi $p/q \neq p_n/q_n$. Allora il @thm:cfr-best-approximation dà $|qx - p| > |q_n x - p_n|$. Ma $q_n \leq q$, quindi ciò contraddice la definizione di migliore approssimazione. Quindi $p/q = p_n/q_n$.

La convergente $p_0/q_0 = a_0$ non è sempre una migliore approssimazione. Per $x = \varphi \approx 1.618$, $|1 \cdot x - 2| \approx 0.382$ è minore di $|1 \cdot x - 1| \approx 0.618$. In generale $a_0$ non funziona esattamente quando $a_1 = 1$.
:::

::: solution exr:cfr-two-consecutive
Per la @prop:cfr-alternating, $x$ è strettamente compreso tra le due convergenti, quindi per la @prop:cfr-determinant
$$
\left| x - \frac{p_n}{q_n} \right| + \left| x - \frac{p_{n+1}}{q_{n+1}} \right| = \left| \frac{p_{n+1}}{q_{n+1}} - \frac{p_n}{q_n} \right| = \frac{1}{q_n q_{n+1}} .
$$
Supponi che tutti e due gli errori siano almeno $1/(2q^2)$, ognuno con il suo $q$. Allora $1/(q_n q_{n+1}) \geq 1/(2q_n^2) + 1/(2q_{n+1}^2)$. Ma $1/(2q_n^2) + 1/(2q_{n+1}^2) \geq 1/(q_n q_{n+1})$, poiché la differenza è $(1/q_n - 1/q_{n+1})^2/2$. Quindi vale l'uguaglianza ovunque e $|x - p_n/q_n| = 1/(2q_n^2)$. Questo rende $x$ razionale, una contraddizione.
:::

::: solution exr:cfr-gauss-measure
La parte frazionaria $y$ di $1/x$ è al più $t$ esattamente quando $1/(k + t) \leq x < 1/k$ per qualche intero $k \geq 1$. Questi eventi si escludono a vicenda, quindi, con $G(s) = \log_2(1 + s)$,
$$
P(y \leq t) = \sum_{k \geq 1} \Bigl( G\bigl(\tfrac1k\bigr) - G\bigl(\tfrac{1}{k + t}\bigr) \Bigr) = \sum_{k \geq 1} \Bigl( \log_2 \frac{k + 1}{k} - \log_2 \frac{k + 1 + t}{k + t} \Bigr) .
$$
La somma per $k \leq K$ è telescopica e vale $\log_2(K + 1) - \log_2 \frac{K + 1 + t}{1 + t}$, che tende a $\log_2(1 + t)$. Analogamente, $\lfloor 1/x \rfloor = k$ esattamente quando $1/(k + 1) < x \leq 1/k$, con probabilità
$$
\log_2 \frac{k + 1}{k} - \log_2 \frac{k + 2}{k + 1} = \log_2 \frac{(k + 1)^2}{k(k + 2)} = \log_2 \Bigl( 1 + \frac{1}{k(k + 2)} \Bigr) .
$$
Quindi se $x = [0; a_1, a_2, \dots]$ ha questa distribuzione, la stessa cosa vale per tutti i suoi quozienti completi privati della parte intera, e ogni $a_n$ ha esattamente la legge di Gauss-Kuzmin. Il teorema di Kuzmin afferma che la distribuzione di $x_n - a_n$ tende a questa per ogni distribuzione iniziale ragionevole, come quella uniforme.
:::

::: solution exr:cfr-hurwitz-proof
Supponi $|x - p_k/q_k| \geq 1/(\sqrt 5\, q_k^2)$ per $k = n$ e $k = n + 1$. Come nell'@exr:cfr-two-consecutive,
$$
\frac{1}{q_n q_{n+1}} = \left| x - \frac{p_n}{q_n} \right| + \left| x - \frac{p_{n+1}}{q_{n+1}} \right| \geq \frac{1}{\sqrt 5} \left( \frac{1}{q_n^2} + \frac{1}{q_{n+1}^2} \right) .
$$
Moltiplicando per $\sqrt 5\, q_n q_{n+1}$ ottieni $\lambda + 1/\lambda \leq \sqrt 5$ con $\lambda = q_{n+1}/q_n$. Quindi $\lambda^2 - \sqrt 5 \lambda + 1 \leq 0$ e $\lambda$ è compreso tra le radici $1/\varphi$ e $\varphi$. Poiché $\lambda$ è razionale, $\lambda < \varphi$.

Se la stima non valesse nemmeno per $k = n + 2$, lo stesso ragionamento darebbe $\mu = q_{n+2}/q_{n+1} < \varphi$. Ma $\mu = a_{n+2} + q_n/q_{n+1} \geq 1 + 1/\lambda > 1 + 1/\varphi = \varphi$. Quindi una convergente su tre consecutive soddisfa la stima e ci sono infinite frazioni di questo tipo.
:::

::: solution exr:cfr-galois
Passo 1. Sia $x$ ridotto, con $a_0 = \lfloor x \rfloor \geq 1$. Allora $x_1 = 1/(x - a_0) > 1$ e coniugando ottieni $x_1' = 1/(x' - a_0)$. Poiché $x' < 0$, $x' - a_0 < -1$, quindi $-1 < x_1' < 0$. Quindi $x_1$ è ridotto e per induzione lo è ogni $x_k$.

Passo 2. Da $x' = a_0 + 1/x_1'$ si ricava $-1/x_1' = a_0 - x'$, che è compreso tra $a_0$ e $a_0 + 1$, poiché $-1 < x' < 0$. Quindi $a_0 = \lfloor -1/x_1' \rfloor$ e $x = a_0 + 1/x_1$ sono determinati da $x_1$.

Passo 3. Per il @thm:cfr-lagrange-periodic, $x_j = x_{j+l}$ per qualche $j \geq 0$ e $l \geq 1$. Se $j \geq 1$, allora $x_{j-1}$ e $x_{j-1+l}$ sono ridotti per il passo 1 e il passo 2 dà $x_{j-1} = x_{j-1+l}$. Scendendo, $x_0 = x_l$, quindi lo sviluppo di $x$ è puramente periodico.

Passo 4. Sia $x = [\overline{a_0; \dots, a_{k-1}}]$. Allora $a_0 = a_k \geq 1$, quindi $x > 1$. Inoltre $x = [a_0; \dots, a_{k-1}, x]$, quindi per il @thm:cfr-recurrence $x$ è una radice di $f(t) = q_{k-1} t^2 + (q_{k-2} - p_{k-1}) t - p_{k-2}$. L'altra radice è $x'$. Ora $f(0) = -p_{k-2} < 0$ e $f(-1) = (q_{k-1} - q_{k-2}) + (p_{k-1} - p_{k-2}) > 0$, poiché $a_0 \geq 1$. Quindi $f$ ha una radice in $(-1, 0)$, ed è $x'$, poiché $x > 1$. Quindi $x$ è ridotto.

Per il periodo invertito, il prodotto di matrici della @sec:cfr-convergents dà
$$
\begin{pmatrix} p_{k-1} & p_{k-2} \\ q_{k-1} & q_{k-2} \end{pmatrix} = \begin{pmatrix} a_0 & 1 \\ 1 & 0 \end{pmatrix} \cdots \begin{pmatrix} a_{k-1} & 1 \\ 1 & 0 \end{pmatrix} .
$$
Ogni fattore è simmetrico, quindi la trasposta è il prodotto nell'ordine invertito. Allora $z = [\overline{a_{k-1}; \dots, a_0}]$ soddisfa $z = (p_{k-1} z + q_{k-1})/(p_{k-2} z + q_{k-2})$, cioè $p_{k-2} z^2 + (q_{k-2} - p_{k-1}) z - q_{k-1} = 0$. Ponendo $z = -1/t$ e moltiplicando per $-t^2$ ottieni $f(t) = 0$. Le radici di $f$ sono $x$ e $x'$, quindi $-1/z$ è $x$ o $x'$. Poiché $z > 1$, $-1/z$ appartiene a $(-1, 0)$, quindi $-1/z = x'$ e $z = -1/x'$.
:::

::: solution exr:cfr-niven
Sviluppa $(a - bx)^n$: $f(x) = \frac{1}{n!} \sum_{j=n}^{2n} c_j x^j$ con interi $c_j$. Quindi $f^{(j)}(0) = 0$ per $j < n$ e per $j > 2n$, e $f^{(j)}(0) = j!\, c_j/n!$ è un intero per $n \leq j \leq 2n$. Inoltre $f(\pi - x) = f(x)$, poiché $a - b(a/b - x) = bx$. Quindi $f^{(j)}(\pi) = (-1)^j f^{(j)}(0)$ è anch'esso un intero, e così anche $F(0)$ e $F(\pi)$.

Poiché $f^{(2n+2)} = 0$, si ha $F'' + F = f$. Quindi
$$
\frac{d}{dx} \bigl( F'(x) \sin x - F(x) \cos x \bigr) = F''(x) \sin x + F(x) \sin x = f(x) \sin x ,
$$
e $\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$, un intero.

Per $0 < x < \pi$ si ha $x^n < \pi^n$ e $0 < a - bx < a$, quindi $0 < f(x) \sin x < \pi^n a^n/n!$. L'integrale è quindi strettamente compreso tra 0 e $\pi (\pi a)^n/n!$, che è minore di 1 per $n$ sufficientemente grande. Nessun intero è strettamente compreso tra 0 e 1, quindi $\pi$ è irrazionale.
:::
