---
title: Il teorema di contrazione
source: content/N9-partial-differential-equations/10-conservation-laws/05-pcs-contraction.md
source_hash: "73ce82dc"
translator: agent
reviewed_by: ""
---

Esiste una sola soluzione entropica, e dipende continuamente dai dati? Per soluzioni regolari si sottraggono le due equazioni. Qui la differenza $u - v$ non soddisfa nessuna equazione utile. L'idea di Kružkov è di sfruttare la libertà in $k$: nell'enunciato per $u$ si prende come $k$ un valore di $v$, e nell'enunciato per $v$ un valore di $u$ [@kruzkov1970].

::: theorem thm:pcs-kruzkov (Teorema di contrazione di Kružkov) {lean="none: Mathlib has no Kružkov doubling of variables and no L1 contraction for conservation laws"}
Sia $f \in C^1(\mathbb{R})$ e siano $u$ e $v$ soluzioni entropiche dell'@eq:pcs-law con dati $g$ e $h$. Sia $|u|, |v| \le B$ quasi ovunque e sia $M$ il numero dell'@eq:pcs-speed-bound. Allora per quasi ogni $t > 0$ e per ogni $a < b$
$$ \int_a^b |u(x, t) - v(x, t)| \, dx \le \int_{a - Mt}^{b + Mt} |g(x) - h(x)| \, dx . $$ {#eq:pcs-contraction}
Se $g - h$ è integrabile su $\mathbb{R}$, allora per quasi ogni $t > 0$
$$ \int_{-\infty}^\infty |u(x, t) - v(x, t)| \, dx \le \int_{-\infty}^\infty |g(x) - h(x)| \, dx . $$ {#eq:pcs-l1}
:::

Quindi la soluzione su $[a, b]$ al tempo $t$ dipende solo dai dati sulla base di un cono le cui pareti hanno velocità $M$. In media, due soluzioni non si allontanano mai.

::: proof
Il Passo 1 raddoppia le variabili e dimostra
$$ \iint \big( |u - v| \, \varphi_t + Q(u, v) \, \varphi_x \big) \, dx \, dt \ge 0 \qquad \text{per ogni funzione test } \varphi \ge 0 . $$ {#eq:pcs-doubled}
Nel Passo 2 la funzione test è quasi l'indicatrice di un cono. Così l'integrale di $|u - v|$ sulle fette del cono non cresce, in media. Il Passo 3 ricava questa proprietà per quasi tutte le coppie di tempi. Nel Passo 4 il tempo iniziale tende a $0$.

Passo 1. Scrivi $v = v(y, s)$ in altre variabili. Sia $\zeta_\delta \ge 0$ una funzione liscia e pari su $\mathbb{R}$ con $\int \zeta_\delta = 1$ che è $0$ fuori da $[-\delta, \delta]$. Usiamo
$$ \Psi(x, t, y, s) = \varphi(x, t) \, \zeta_\delta(x - y) \, \zeta_\delta(t - s) , $$
dove $\delta$ è abbastanza piccolo perché il supporto di $\Psi$ sia contenuto in $t > 0$, $s > 0$. Per $(y, s)$ fissato questa è una funzione test di $(x, t)$, e prendiamo $k = v(y, s)$ nella disuguaglianza per $u$. Per $(x, t)$ fissato è una funzione test di $(y, s)$, e prendiamo $k = u(x, t)$ nella disuguaglianza per $v$. Integra la prima disuguaglianza rispetto a $(y, s)$ e la seconda rispetto a $(x, t)$, e somma. Le funzioni integrande sono limitate e misurabili con supporto compatto, quindi l'ordine degli integrali non conta (@thm:fub-fubini). Poiché $Q$ è simmetrica,
$$ \iint \!\! \iint \Big( |u(x, t) - v(y, s)| \, (\Psi_t + \Psi_s) + Q\big( u(x, t), v(y, s) \big) (\Psi_x + \Psi_y) \Big) \, dx \, dt \, dy \, ds \ge 0 . $$
Le derivate di $\zeta_\delta$ sono grandi, ma si cancellano nelle somme. In $\Psi_t + \Psi_s$ resta solo $\varphi_t$ al posto di $\varphi$, e in $\Psi_x + \Psi_y$ solo $\varphi_x$. Poni $y = x - z$ e $s = t - \tau$, e per $z, \tau$ piccoli sia
$$ J(z, \tau) = \iint \Big( |u(x, t) - v(x - z, t - \tau)| \, \varphi_t + Q\big( u(x, t), v(x - z, t - \tau) \big) \, \varphi_x \Big) \, dx \, dt . $$
La disuguaglianza dice che $\iint J(z, \tau)\zeta_\delta(z)\zeta_\delta(\tau) \, dz \, d\tau \ge 0$: una media di $J$ su $|z|, |\tau| \le \delta$ è $\ge 0$. Se $J$ è continua in $(0, 0)$, allora passando al limite per $\delta \to 0$ ottieni $J(0, 0) \ge 0$, che è l'@eq:pcs-doubled.

Le funzioni $|u - k|$ e $Q(u, k)$ sono lipschitziane in $k$ con costanti $1$ e $M$. Quindi
$$ |J(z, \tau) - J(0, 0)| \le \big( \max |\varphi_t| + M \max |\varphi_x| \big) \iint_K |v(x - z, t - \tau) - v(x, t)| \, dx \, dt , $$
dove $K$ è il supporto di $\varphi$. Possiamo sostituire $v$ con $0$ fuori da un intorno limitato di $K$. Allora $v$ è integrabile sul piano e l'integrale tende a $0$ per $(z, \tau) \to (0, 0)$ per la continuità delle traslazioni in $L^1$ (@prop:lsp-translation).

Passo 2. Sia $T > 0$ e $a < b$, sia $c = \frac{a + b}{2}$ e $r = \frac{b - a}{2}$. Sia $\lambda_\delta \in C^1(\mathbb{R})$ non crescente, uguale a $1$ per argomenti $\le 0$ e a $0$ per argomenti $\ge \delta$. Sia $\chi \ge 0$ una funzione di classe $C^1$ a supporto compatto in $(0, T)$ e
$$ \varphi(x, t) = \chi(t) \, \lambda_\delta(\rho) , \qquad \rho = |x - c| - r - M(T - t) . $$
Vicino a $x = c$ vale $\rho < 0$ e $\lambda_\delta = 1$, quindi $\varphi$ è di classe $C^1$. Le sue derivate sono $\varphi_t = \chi'\lambda_\delta(\rho) + M\chi\lambda_\delta'(\rho)$ e, a meno del segno, $\varphi_x = \chi\lambda_\delta'(\rho)$. Poiché $\lambda_\delta' \le 0$ e $|Q(u, v)| \le M|u - v|$,
$$ |u - v| \, \varphi_t + Q(u, v) \, \varphi_x \le |u - v| \, \chi'(t) \, \lambda_\delta(\rho) + \chi \, |\lambda_\delta'(\rho)| \, \big( |Q(u, v)| - M|u - v| \big) \le |u - v| \, \chi'(t) \, \lambda_\delta(\rho) . $$
Usa questa disuguaglianza nell'@eq:pcs-doubled e fai tendere $\delta \to 0$. Per la convergenza dominata
$$ \int_0^T \chi'(t) \, m(t) \, dt \ge 0 , \qquad m(t) = \int_{a - M(T - t)}^{b + M(T - t)} |u(x, t) - v(x, t)| \, dx . $$ {#eq:pcs-slices}

Passo 3. La funzione $m$ è limitata e misurabile su $(0, T)$, quindi quasi ogni punto è un punto di Lebesgue (@thm:ldiff-lebesgue-differentiation). Siano $t_1 < t_2$ punti di Lebesgue di $m$ in $(0, T)$. Prendi $\chi$ con $\chi'(t) = \zeta_\delta(t - t_1) - \zeta_\delta(t - t_2)$ e $\chi = 0$ vicino a $0$. Questa $\chi$ sale da $0$ a $1$ in $t_1$ e torna a $0$ in $t_2$. Per l'@eq:pcs-slices la media di $m$ con peso $\zeta_\delta(t - t_1)$ è almeno la media con peso $\zeta_\delta(t - t_2)$. Se scegli $\zeta_\delta(t) = \frac1\delta \zeta_1(\frac t\delta)$, i pesi sono al più $\frac C\delta$ su intervalli di lunghezza $2\delta$, e le medie tendono a $m(t_1)$ e $m(t_2)$. Quindi $m(t_1) \ge m(t_2)$.

Passo 4. Fai tendere $t_1 \to 0$ attraverso punti di Lebesgue esterni agli insiemi di misura nulla della parte 2 della @def:pcs-entropy-solution per $u$ e per $v$. Poiché
$$ m(t_1) \le \int_{a - MT}^{b + MT} \big( |u(x, t_1) - g| + |g - h| + |h - v(x, t_1)| \big) \, dx , $$
ottieni $m(t) \le \int_{a - MT}^{b + MT} |g - h| \, dx$ per quasi ogni $t < T$. L'intervallo in $m(t)$ contiene $[a, b]$. Quindi per quasi ogni $t$ l'integrale di $|u - v|$ su $[a, b]$ è al più questo numero, per ogni $T > t$ razionale e ogni $a < b$ razionale. Fai tendere $T$ a $t$ e approssima $a, b$ reali con numeri razionali. Gli integrali dipendono in modo continuo dagli estremi, e segue l'@eq:pcs-contraction. Per l'@eq:pcs-l1 fai tendere $a \to -\infty$ e $b \to \infty$.
:::

::: corollary cor:pcs-unique (Unicità e confronto) {lean="none: needs Kružkov's contraction theorem, which Mathlib does not have"}
Sia $f \in C^1(\mathbb{R})$.

1. Per ogni $g$ limitata e misurabile, il problema dell'@eq:pcs-law ha al più una soluzione entropica, a meno di modifiche su un insieme di misura $0$.
2. Se $u$ e $v$ sono soluzioni entropiche con dati $g$ e $h$, e $g \le h$ quasi ovunque, allora $u \le v$ quasi ovunque. In particolare $c \le g \le C$ implica $c \le u \le C$.
:::

::: proof
La parte 1 è l'@eq:pcs-contraction con $g = h$. Per la parte 2 ricorda che $u$ e $v$ sono soluzioni integrali, quindi $\iint \big( (u - v)\varphi_t + (f(u) - f(v))\varphi_x \big) = 0$. Somma questa all'@eq:pcs-doubled e dividi per $2$. Allora $|u - v|$ è sostituita da $(u - v)^+ = \max(u - v, 0)$ e $Q(u, v)$ da $f(u) - f(v)$ dove $u > v$ e da $0$ altrove. Questa è in valore assoluto al più $M(u - v)^+$, quindi i Passi 2, 3 e 4 danno
$$ \int_a^b (u - v)^+(x, t) \, dx \le \int_{a - Mt}^{b + Mt} (g - h)^+ \, dx = 0 . $$ {#eq:pcs-comparison}
Le costanti sono soluzioni entropiche, e questo dà l'ultima affermazione.
:::

Che cosa dice questo sul problema ben posto (@def:pcl-well-posed)? Misuriamo i dati con $\int |g - h| \, dx$ e le soluzioni entropiche con $\int |u - v| \, dx$ per quasi ogni tempo. Allora esiste al più una soluzione, e dipende continuamente dai dati. Resta l'esistenza. Per $f$ uniformemente convessa la sezione seguente la dà con una formula. L'esistenza vale anche per una $f \in C^1(\mathbb{R})$ qualsiasi. Si dimostra con il limite $\varepsilon \to 0$ nell'@eq:pcs-viscous-law [@kruzkov1970; @dafermos2016, Capitolo 6], e noi non la usiamo.

::: check chk:pcs-contraction
1. Sia $g = h$ su $[-1, 1]$ e $|u|, |v| \le 1$, con $f(u) = \frac12 u^2$. Dove nel piano $(x, t)$ sono uguali $u$ e $v$?
2. Calcola $\int |u - v| \, dx$ al tempo $t$ per l'equazione di Burgers, se $u$ e $v$ partono da $1$ per $x < 0$ e $x < d$, e da $0$ a destra.
3. In quale passo la dimostrazione usa che $u$ soddisfa la disuguaglianza per ogni $k$, e non solo per uno?
:::
