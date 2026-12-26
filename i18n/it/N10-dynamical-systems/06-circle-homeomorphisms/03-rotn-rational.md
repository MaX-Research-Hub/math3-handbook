---
title: Numeri di rotazione razionali
source: content/N10-dynamical-systems/06-circle-homeomorphisms/03-rotn-rational.md
source_hash: "94c28ddc"
translator: agent
reviewed_by: ""
---

Una rotazione di $p/q$ ha solo orbite periodiche, tutte di periodo minimo $q$. Un omeomorfismo della circonferenza con numero di rotazione $p/q$ ha almeno un'orbita periodica, e tutte le sue orbite periodiche hanno periodo minimo $q$. Si dispongono sulla circonferenza nell'ordine di un'orbita della rotazione, e ogni altra orbita tende a una di esse.

## Punti periodici

Scrivi i numeri razionali in forma irriducibile, $p/q$ con $q \ge 1$. Le due disuguaglianze nel lemma seguente sono gli strumenti di questa sezione.

::: lemma lem:rotn-compare (Confronto con un numero razionale)
Sia $F$ un sollevamento di un omeomorfismo della circonferenza, e siano $p$ e $q \ge 1$ interi.

1. Se $F^q(x) \ge x + p$ per qualche $x$, allora $\rho(F) \ge p/q$. Se $F^q(x) > x + p$ per ogni $x$, allora $\rho(F) > p/q$.
2. Se $F^q(x) \le x + p$ per qualche $x$, allora $\rho(F) \le p/q$. Se $F^q(x) < x + p$ per ogni $x$, allora $\rho(F) < p/q$.
:::

::: proof
Sia $F^q(x) \ge x + p$. Poiché $F^q$ è crescente e commuta con le traslazioni intere, $F^{2q}(x) \ge F^q(x + p) = F^q(x) + p \ge x + 2p$, e per induzione $F^{jq}(x) \ge x + jp$. Allora $\rho(F) = \lim_j (F^{jq}(x) - x)/(jq) \ge p/q$. Se $F^q(x) - x - p > 0$ per ogni $x$, questa funzione continua di periodo $1$ ha un minimo positivo $\delta$. La stessa induzione dà $F^{jq}(x) \ge x + j(p + \delta)$, e $\rho(F) \ge (p + \delta)/q$. La parte 2 è uguale, con le disuguaglianze invertite.
:::

::: theorem thm:rotn-rational (Numeri di rotazione razionali)
Sia $f$ un omeomorfismo della circonferenza e $p/q$ una frazione irriducibile.

1. Se $\rho(f) = p/q$ modulo $1$, allora $f$ ha un punto periodico di periodo minimo $q$, e per il sollevamento $F$ con $\rho(F) = p/q$ il punto $x$ è periodico se e solo se $F^q(x) = x + p$. Viceversa, se $f$ ha un punto periodico di periodo minimo $q$, allora $\rho(f) = k/q$ modulo $1$ per un intero $k$ coprimo con $q$.
2. Se $\rho(f) = p/q$, ogni punto periodico di $f$ ha periodo minimo $q$.
3. Se $\rho(f)$ è irrazionale, $f$ non ha punti periodici.
:::

::: proof
Sia $F$ un sollevamento con $\rho(F) = p/q$, e sia $G = F^q - p$. È il sollevamento di $f^q$ con $\rho(G) = q\rho(F) - p = 0$, per il @thm:rotn-rotation-number.

L'applicazione $G$ ha un punto fisso. Altrimenti $G(x) - x$ avrebbe segno costante, e per il @lem:rotn-compare con $q = 1$ e $p = 0$ varrebbe $\rho(G) > 0$ oppure $\rho(G) < 0$. Un punto fisso di $G$ è un punto con $F^q(x) = x + p$, e la sua immagine sulla circonferenza soddisfa $f^q(\pi(x)) = \pi(x)$. Quindi $f$ ha un punto periodico.

Ora sia $\pi(x)$ un punto periodico qualsiasi di $f$, con $f^n(\pi(x)) = \pi(x)$ per un $n \ge 1$. Allora $F^n(x) = x + k$ per un intero $k$, quindi $F^{jn}(x) = x + jk$, e $\rho(F) = k/n$. Quindi $k/n = p/q$, e $n = dq$ e $k = dp$ per un intero $d \ge 1$. Allora $G^d(x) = F^{dq}(x) - dp = x$. Se $G(x) > x$, allora $G^2(x) > G(x)$, poiché $G$ è crescente, e alla fine $G^d(x) > x$. Questo è falso, e così pure $G(x) < x$. Quindi $G(x) = x$, cioè $F^q(x) = x + p$, e il periodo minimo $r$ di $\pi(x)$ divide $q$. Allo stesso modo, $F^r(x) = x + s$ dà $\rho(F) = s/r$, e $r = q$ poiché $p/q$ è irriducibile. Questo dimostra 2 e il resto di 1.

Se $f$ ha un punto periodico di periodo minimo $q$, il ragionamento sopra dà $\rho(F) = k/q$ per un intero $k$, e $\rho(f)$ è razionale. Questo dimostra 3 e il viceversa in 1, dove il numeratore è coprimo con $q$: se $k/q = p'/q'$ con $q' < q$, i punti periodici avrebbero periodo minimo $q'$ per la parte 2.
:::

La prima parte è in Mathlib come `CircleDeg1Lift.translationNumber_eq_rat_iff`: per un sollevamento continuo, il numero di traslazione è $m/n$ se e solo se $F^n(x) = x + m$ per qualche $x$. In particolare, $\rho(f) = 0$ se e solo se $f$ ha un punto fisso.

## L'ordine di un'orbita periodica

La rotazione di $p/q$ sposta i punti di un'orbita di $p$ posizioni in avanti tra i $q$ punti dell'orbita, nell'ordine ciclico. Un'orbita periodica di $f$ è disposta nello stesso modo.

::: proposition prop:rotn-order (Le orbite sono ordinate come per la rotazione)
Sia $F$ un sollevamento di un omeomorfismo della circonferenza con $\rho(F) = \rho$, e sia $x \in \mathbb{R}$. Se $\rho$ è irrazionale, allora per tutti gli interi $n_1, m_1, n_2, m_2$
$$ F^{n_1}(x) + m_1 < F^{n_2}(x) + m_2 \iff n_1 \rho + m_1 < n_2 \rho + m_2 . $$ {#eq:rotn-order}
Se $\rho = p/q$ e $F^q(x) = x + p$, la stessa cosa vale con $\le$ al posto delle due disuguaglianze strette.
:::

::: proof
Sia $\rho$ irrazionale, e supponi che $F^{n_1}(x) + m_1 < F^{n_2}(x) + m_2$. Poni $y = F^{n_2}(x)$, $k = n_1 - n_2$ e $m = m_2 - m_1$. Allora $F^k(y) < y + m$. Se $k = 0$, allora $m > 0$ e l'affermazione è vera. Se $k > 0$, la funzione continua $F^k(z) - z - m$ non ha zeri, poiché uno zero sarebbe un punto periodico e $\rho$ sarebbe razionale per il @thm:rotn-rational. È negativa in $y$, quindi è negativa ovunque. Per il @lem:rotn-compare, $\rho < m/k$, cioè $n_1 \rho + m_1 < n_2 \rho + m_2$. Se $k < 0$, poni $z = F^k(y)$; allora $F^{-k}(z) > z - m$ con $-k > 0$, e nello stesso modo $-k\rho > -m$, con la stessa conclusione. Il viceversa segue scambiando gli indici, poiché nessuna delle due relazioni può essere un'uguaglianza: $F^{n_1}(x) + m_1 = F^{n_2}(x) + m_2$ con $n_1 \ne n_2$ renderebbe $\pi(x)$ periodico. Il caso razionale è l'@exr:rotn-order.
:::

Quindi l'applicazione $n\rho + m \mapsto F^n(x) + m$ conserva l'ordine. Sulla circonferenza questo significa che i punti $x_j = f^j(x)$ si susseguono nello stesso ordine ciclico dei punti $j\rho$ dell'orbita di $0$ rispetto alla rotazione. Per un'orbita periodica con $\rho = p/q$, il punto successivo dell'orbita dopo $x_0$, percorrendo la circonferenza in senso positivo, è $x_j$ con $jp \equiv 1 \pmod q$.

## Dove vanno le altre orbite

::: proposition prop:rotn-rational-limit (Ogni orbita tende a un'orbita periodica)
Sia $f$ un omeomorfismo della circonferenza con $\rho(f) = p/q$. Per ogni punto $x$, l'insieme $\omega$-limite $\omega(x)$ è un'orbita periodica.
:::

::: proof
Sia $F$ un sollevamento con $\rho(F) = p/q$ e $G = F^q - p$, come nella dimostrazione del @thm:rotn-rational. Il suo insieme $\Phi$ dei punti fissi è chiuso, non vuoto e invariante per la traslazione di $1$. Sia $x \notin \Phi$, diciamo $G(x) > x$, e sia $z$ il punto più piccolo di $\Phi$ maggiore di $x$. Poiché $G$ è crescente, $x < G(x) < G(z) = z$, e per induzione $G^n(x)$ cresce e resta minore di $z$. Il suo limite $w$ soddisfa $G(w) = w$ per continuità, quindi $w \in \Phi$, e $w = z$. Il caso $G(x) < x$ è analogo. Quindi $f^{qn}(\pi(x))$ tende al punto periodico $\pi(z)$, e $f^{qn + j}(\pi(x))$ tende a $f^j(\pi(z))$ per ogni $j$. Quindi $\omega(x)$ è l'orbita di $\pi(z)$.
:::

La @fig:rotn-periodic mostra questo fatto per un membro della famiglia di Arnold con numero di rotazione $\frac25$. Ha due orbite periodiche, una attrattiva e una repulsiva. Ogni altra orbita lascia l'orbita repulsiva e si avvicina a quella attrattiva. Ogni orbita, periodica o meno, visita i cinque archi tra i punti dell'orbita attrattiva nell'ordine della rotazione di $\frac25$.

::: figure fig:rotn-periodic {fig=n10-rotn-periodic panels=2 width=1.0}
L'applicazione $f_{\omega, K}$ dell'@eq:rotn-arnold con $\omega = 0.405$ e $K = 0.9$, che ha $\rho = \frac25$. (a) Il grafico di $F^5(x) - x - 2$ su $[0, 1]$. I suoi cinque zeri con pendenza negativa formano il $5$-ciclo attrattivo, che passa per $0.0322$, e i suoi cinque zeri con pendenza positiva formano un $5$-ciclo repulsivo. (b) Il ciclo attrattivo sulla circonferenza, con i punti numerati nell'ordine dell'orbita: ogni passo sposta di due posizioni in avanti tra i cinque punti, come fa la rotazione di $\frac25$.
:::

Il @thm:rotn-rational è il motivo per cui il numero di rotazione si può calcolare esattamente in molti casi: una volta trovata un'orbita periodica, il numero di rotazione è noto. È anche il motivo per cui il numero di rotazione è così spesso razionale per una famiglia di applicazioni, come la @sec:rotn-staircase dice con precisione.

::: check chk:rotn-rational
1. Un omeomorfismo della circonferenza ha un punto di periodo minimo $6$. Che cosa può essere il suo numero di rotazione?
2. Un omeomorfismo della circonferenza può avere un punto fisso e un punto di periodo minimo $2$?
3. Un'orbita periodica con $\rho = \frac37$ è $x_0, \ldots, x_6$. Quale punto segue $x_0$ in senso positivo sulla circonferenza?
:::
