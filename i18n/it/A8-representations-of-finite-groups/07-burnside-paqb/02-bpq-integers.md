---
title: Interi algebrici
source: content/A8-representations-of-finite-groups/07-burnside-paqb/02-bpq-integers.md
source_hash: "608eff6e"
translator: agent
reviewed_by: ""
---

I numeri $i$, $\sqrt 2$ e $\omega = e^{2\pi i/3}$ non sono interi, ma ciascuno è radice di un polinomio a coefficienti interi e coefficiente direttore $1$: $x^2 + 1$, $x^2 - 2$ e $x^2 + x + 1$. Il numero $\frac12$ è radice di $2x - 1$, e di nessun altro polinomio di questo tipo. Questa sezione mostra che i numeri del primo tipo formano un anello, che tale anello contiene ogni valore di carattere e che i suoi elementi razionali sono gli interi.

## Definizione ed esempi

::: definition def:bpq-algebraic-integer (Intero algebrico)
Un numero complesso $\alpha$ è un **intero algebrico** se $f(\alpha) = 0$ per un polinomio monico $f = x^n + a_{n-1}x^{n-1} + \dots + a_0$ con $n \ge 1$ e $a_0, \dots, a_{n-1} \in \mathbb{Z}$.
:::

::: lean def:bpq-algebraic-integer
:::

Ogni intero $m$ lo è, essendo radice di $x - m$. Ogni radice dell'unità $\varepsilon$ con $\varepsilon^n = 1$ lo è, essendo radice di $x^n - 1$. Il numero aureo $\varphi = \frac{1 + \sqrt 5}{2}$ lo è, essendo radice di $x^2 - x - 1$. Ogni intero algebrico è un [[algebraic-number|numero algebrico]], ma non ogni numero algebrico è un intero algebrico.

Per $\alpha \in \mathbb{C}$, sia $\mathbb{Z}[\alpha]$ l'insieme dei numeri $f(\alpha)$ con $f \in \mathbb{Z}[x]$. È il più piccolo sottoanello di $\mathbb{C}$ che contiene $\alpha$. Poiché $\omega^2 = -1 - \omega$, ogni potenza di $\omega$ è della forma $a + b\omega$ con $a, b \in \mathbb{Z}$. Quindi $\mathbb{Z}[\omega]$ è l'insieme di questi numeri, un reticolo nel piano (@fig:bpq-lattice). Il prodotto di due punti del reticolo è di nuovo un punto del reticolo. Per esempio,
$$ (2 + \omega)(1 - \omega) = 2 - \omega - \omega^2 = 3 . $$

::: figure fig:bpq-lattice {fig=a8-bpq-lattice width=0.8}
L'anello $\mathbb{Z}[\omega]$, con $\omega = e^{2\pi i/3}$, come reticolo dei punti $a + b\omega$ con $a, b \in \mathbb{Z}$. I punti $2 + \omega$ e $1 - \omega$ hanno prodotto $3$. Come $\mathbb{Z}$-modulo, l'anello ha base $1, \omega$.
:::

## Un criterio tramite moduli

Il reticolo $\mathbb{Z}[\omega]$ è generato come $\mathbb{Z}$-modulo dai due numeri $1$ e $\omega$. Questa generazione finita è il criterio per gli interi algebrici. Per $\frac12$ non funziona, poiché le potenze $2^{-k}$ hanno denominatori sempre crescenti.

::: proposition prop:bpq-module-criterion (Criterio tramite moduli)
Per $\alpha \in \mathbb{C}$ sono equivalenti:

1. $\alpha$ è un intero algebrico.
2. $\mathbb{Z}[\alpha]$ è un $\mathbb{Z}$-modulo finitamente generato.
3. Esiste un $\mathbb{Z}$-sottomodulo $M$ finitamente generato di $\mathbb{C}$ con $1 \in M$ e $\alpha M \subseteq M$.
:::

::: proof
(1) implica (2). Sia $\alpha^n = -(a_{n-1}\alpha^{n-1} + \dots + a_0)$ con $a_i$ interi. Allora ogni potenza $\alpha^k$ con $k \ge n$ è una combinazione a coefficienti interi di potenze inferiori. Per induzione su $k$, ogni $\alpha^k$ appartiene allo $\mathbb{Z}$-sottomodulo generato da $1, \alpha, \dots, \alpha^{n-1}$, e lo stesso vale per $\mathbb{Z}[\alpha]$.

(2) implica (3). Prendiamo $M = \mathbb{Z}[\alpha]$.

(3) implica (2). Siano $m_1, \dots, m_r$ generatori di $M$ e sia $\pi: \mathbb{Z}^r \to M$ l'applicazione che manda $(c_i)$ in $\sum_i c_im_i$. Poiché $1 \in M$ e $\alpha M \subseteq M$, ogni potenza di $\alpha$ appartiene a $M$, quindi $\mathbb{Z}[\alpha] \subseteq M$. L'immagine inversa $N = \pi^{-1}(\mathbb{Z}[\alpha])$ è un sottomodulo di $\mathbb{Z}^r$. È libero di rango finito per il @thm:snf-submodule-free, poiché $\mathbb{Z}$ è un dominio a ideali principali. Le immagini di una base di $N$ generano $\pi(N) = \mathbb{Z}[\alpha]$.

(2) implica (1). Siano $f_1(\alpha), \dots, f_s(\alpha)$ generatori di $\mathbb{Z}[\alpha]$, con $f_i \in \mathbb{Z}[x]$, e sia $K$ maggiore del grado di ogni $f_i$. Allora $\alpha^K = \sum_i c_if_i(\alpha)$ con $c_i$ interi. Quindi $\alpha$ è radice di $x^K - \sum_i c_if_i$, che è un polinomio monico a coefficienti interi.
:::

::: lean prop:bpq-module-criterion
:::

## Somme e prodotti

::: theorem thm:bpq-ring (Gli interi algebrici formano un anello)
Se $\alpha$ e $\beta$ sono interi algebrici, allora anche $\alpha + \beta$, $\alpha\beta$ e $-\alpha$ lo sono. Quindi gli interi algebrici formano un sottoanello di $\mathbb{C}$.
:::

::: proof
Siano $\alpha$ e $\beta$ radici di polinomi monici in $\mathbb{Z}[x]$ di gradi rispettivamente $n$ e $m$. Sia $M$ lo $\mathbb{Z}$-sottomodulo generato dagli $nm$ numeri $\alpha^i\beta^j$ con $0 \le i < n$ e $0 \le j < m$. Allora $1 \in M$. Come nella dimostrazione della @prop:bpq-module-criterion, $\alpha^n$ è una combinazione a coefficienti interi di $1, \dots, \alpha^{n-1}$, quindi $\alpha M \subseteq M$. Allo stesso modo $\beta M \subseteq M$. Dunque $(\alpha + \beta)M \subseteq M$ e $\alpha\beta M \subseteq M$, e il punto 3 della @prop:bpq-module-criterion si applica a $\alpha + \beta$ e ad $\alpha\beta$. Infine $-\alpha$ è radice di $(-1)^nf(-x)$ se $\alpha$ è radice di $f$.
:::

::: lean thm:bpq-ring
:::

La dimostrazione non fornisce un polinomio. Per $\sqrt 2 + \sqrt 3$, elevando al quadrato due volte si ottiene $(x^2 - 5)^2 = 24$, quindi è radice di $x^4 - 10x^2 + 1$.

## Interi algebrici razionali

::: proposition prop:bpq-rational (Interi algebrici razionali)
Sia $\alpha$ un intero algebrico.

1. Il polinomio monico $m \in \mathbb{Q}[x]$ di grado minimo tale che $m(\alpha) = 0$ ha coefficienti interi.
2. Se $\alpha$ è razionale, allora $\alpha \in \mathbb{Z}$.
:::

::: proof
1. Sia $f \in \mathbb{Z}[x]$ monico con $f(\alpha) = 0$. Allora $m$ divide $f$ in $\mathbb{Q}[x]$, diciamo $f = mh$ con $h$ monico. Scegliamo razionali positivi $c$ e $d$ tali che $cm$ e $dh$ appartengano a $\mathbb{Z}[x]$ e siano primitivi, cioè tali che i loro coefficienti non abbiano un fattore primo comune. Per il lemma di Gauss (@thm:pring-gauss-lemma), $cd\,f = (cm)(dh)$ è primitivo. Scriviamo $cd = u/v$ ridotta ai minimi termini. Allora $v$ divide ogni coefficiente di $uf$, e quindi divide anche $u$, poiché $f$ è monico. Dunque $v = 1$, e $u = 1$ poiché $uf$ è primitivo. Ora $cd = 1$, e $c$ e $d$ sono i coefficienti direttori di $cm$ e $dh$, interi positivi. Quindi $c = 1$ e $m = cm \in \mathbb{Z}[x]$.
2. Per $\alpha$ razionale, $m = x - \alpha$. Per il punto 1, $\alpha \in \mathbb{Z}$.
:::

::: lean prop:bpq-rational
:::

Quindi un numero razionale che è radice di un polinomio monico a coefficienti interi è un intero, e $\frac12$ non è un intero algebrico.

## Valori dei caratteri

::: proposition prop:bpq-character-values (I valori dei caratteri sono interi algebrici)
Sia $\chi$ un carattere di $G$. Ogni valore $\chi(g)$ è un intero algebrico. Se $\chi(g)$ è razionale, allora è un intero.
:::

::: proof
Per il punto 2 della @prop:chor-basic, $\chi(g)$ è una somma di radici dell'unità. Ogni radice dell'unità è un intero algebrico, e la somma lo è per il @thm:bpq-ring. La seconda affermazione è il punto 2 della @prop:bpq-rational.
:::

::: lean prop:bpq-character-values
:::

Il valore $\varphi$ di un carattere di grado $3$ di $A_5$ (@thm:ctab-a5) è un intero algebrico non razionale. Un carattere di grado $2$ in un elemento di ordine $5$ assume il valore $\varepsilon_1 + \varepsilon_2$ per due radici quinte dell'unità. La @fig:bpq-sums mostra i $15$ valori possibili. I loro moduli sono $2$, $\varphi$ e $\varphi - 1$.

::: figure fig:bpq-sums {fig=a8-bpq-sums width=0.7}
Le $15$ somme $\zeta^a + \zeta^b$ con $0 \le a \le b \le 4$ e $\zeta = e^{2\pi i/5}$, e la circonferenza goniometrica. I cinque numeri $2\zeta^a$ giacciono sulla circonferenza di raggio $2$. Le cinque somme $\zeta^a + \zeta^{a+1}$ giacciono sulla circonferenza di raggio $\varphi \approx 1.618$, e le cinque somme $\zeta^a + \zeta^{a+2}$ sulla circonferenza di raggio $\varphi - 1 \approx 0.618$. Tutte le $15$ sono interi algebrici.
:::

::: check chk:bpq-integers
1. Trova un polinomio monico in $\mathbb{Z}[x]$ con radice $\sqrt 2 + i$.
2. $\frac{3 + \sqrt 5}{2}$ è un intero algebrico? E $\frac{1 + \sqrt 3}{2}$?
3. Un valore di carattere $\chi(g)$ soddisfa $2\chi(g) = 3$. Perché ciò è impossibile?
:::
