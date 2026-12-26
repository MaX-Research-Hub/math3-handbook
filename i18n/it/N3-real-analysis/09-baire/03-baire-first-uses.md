---
title: Prime applicazioni
source: content/N3-real-analysis/09-baire/03-baire-first-uses.md
source_hash: "fe0f561e"
translator: agent
reviewed_by: ""
---

Questa sezione trae tre conseguenze del teorema di Baire sulla categoria.

## Spazi completi senza punti isolati

::: proposition prop:baire-perfect-uncountable (Spazi completi senza punti isolati)
Sia $X$ uno spazio metrico completo non vuoto in cui nessun punto è isolato. Allora $X$ è non numerabile.
:::

::: proof
Supponiamo che $X$ sia numerabile, diciamo $X = \{ a_1, a_2, a_3, \dots \}$, con un elenco finito se $X$ è finito. Ogni insieme $\{a_n\}$ è raro, poiché $a_n$ non è isolato (@ex:baire-nowhere-dense, punto 6). Dunque $X$ è un'unione numerabile di insiemi rari, cioè è magro in se stesso. Ciò contraddice il punto 2 del @cor:baire-category.
:::

::: lean prop:baire-perfect-uncountable
:::

Questo è il ragionamento della @sec:cmpl-nested nel linguaggio della categoria. Con $X = \mathbb{R}$ dimostra di nuovo che $\mathbb{R}$ è non numerabile. L'insieme di Cantor è chiuso in $\mathbb{R}$, quindi è completo, e non ha punti isolati. Ciascun punto $x$ di $C$ ha cifre ternarie $0$ e $2$ (@prop:cpt-cantor-digits), e una modifica della $n$-esima cifra dà un punto di $C$ alla distanza $2 \cdot 3^{-n}$ da $x$. Dunque la proposizione dimostra di nuovo che $C$ è non numerabile.

## I razionali non sono un insieme G-delta

::: proposition prop:baire-rationals (I razionali non sono un insieme $G_\delta$)
L'insieme $\mathbb{Q}$ non è un insieme $G_\delta$ di $\mathbb{R}$. Dunque l'insieme dei numeri irrazionali non è un insieme $F_\sigma$ di $\mathbb{R}$.
:::

::: proof
Supponiamo che $\mathbb{Q} = \bigcap_n U_n$ con ogni $U_n$ aperto in $\mathbb{R}$. Ciascun $U_n$ contiene $\mathbb{Q}$, quindi è denso. Per ogni razionale $q$ l'insieme $V_q = \mathbb{R} \setminus \{q\}$ è aperto e denso. La famiglia di tutti gli $U_n$ e di tutti i $V_q$ è numerabile, e la loro intersezione è
$$ \bigcap_n U_n \cap \bigcap_{q \in \mathbb{Q}} V_q = \mathbb{Q} \setminus \mathbb{Q} = \varnothing . $$
Ciò contraddice il @thm:baire-category, poiché $\mathbb{R}$ è completo. La seconda affermazione segue prendendo i complementari.
:::

::: lean prop:baire-rationals
:::

La stessa dimostrazione mostra che un sottoinsieme numerabile e denso di uno spazio completo non vuoto senza punti isolati non è mai un insieme $G_\delta$. I razionali formano un insieme $F_\sigma$ magro, e gli irrazionali formano un insieme $G_\delta$ residuale. Le due classi di insiemi della @sec:baire-meagre stanno quindi da parti opposte.

## I punti di continuità

Sia $f \colon X \to Y$ un'applicazione tra spazi metrici. Dimostriamo che l'insieme dei punti in cui $f$ è continua è un insieme $G_\delta$. L'idea è di misurare, in ogni punto, di quanto $f$ varia intorno a quel punto. Qui ci servono solo gli insiemi dove questa variazione è minore di $1/n$.

::: theorem thm:baire-continuity-points (I punti di continuità formano un insieme $G_\delta$)
Sia $f \colon X \to Y$ un'applicazione tra spazi metrici. Per $n \ge 1$ sia $G_n$ l'insieme dei punti $x \in X$ per cui esiste un $r > 0$ tale che
$$ d(f(y), f(z)) < \tfrac1n \qquad \text{per ogni } y, z \in B(x, r) . $$ {#eq:baire-small-variation}
Allora ogni $G_n$ è aperto, e $f$ è continua in $x$ esattamente quando $x \in \bigcap_n G_n$. In particolare l'insieme dei punti di continuità di $f$ è un insieme $G_\delta$ di $X$.
:::

::: proof
Sia $x \in G_n$, con $r$ come nell'@eq:baire-small-variation, e sia $x' \in B(x, r)$. La palla $B(x', r - d(x, x'))$ è contenuta in $B(x, r)$ per la disuguaglianza triangolare, quindi l'@eq:baire-small-variation vale in $x'$ con raggio $r - d(x, x')$. Dunque $B(x, r) \subseteq G_n$, e $G_n$ è aperto.

Supponiamo che $f$ sia continua in $x$, e sia $n \ge 1$. Esiste un $r > 0$ tale che $d(f(y), f(x)) < \tfrac{1}{2n}$ per $y \in B(x, r)$. Per $y, z \in B(x, r)$ la disuguaglianza triangolare dà $d(f(y), f(z)) < \tfrac1n$. Dunque $x \in G_n$ per ogni $n$.

Viceversa, sia $x \in \bigcap_n G_n$, e sia $\varepsilon > 0$. Scegliamo $n$ con $\tfrac1n < \varepsilon$, e $r$ come nell'@eq:baire-small-variation. Con $z = x$ si ottiene $d(f(y), f(x)) < \varepsilon$ per $y \in B(x, r)$. Dunque $f$ è continua in $x$.
:::

::: lean thm:baire-continuity-points
:::

La dimostrazione non usa il teorema di Baire, e il risultato vale in ogni spazio metrico. Passando ai complementari si ottiene un enunciato sui punti di discontinuità: formano un insieme $F_\sigma$, l'unione dei chiusi $X \setminus G_n$.

::: example ex:baire-continuity-sets (Insiemi di punti di continuità)
1. La funzione di Dirichlet $\mathbf{1}_{\mathbb{Q}}$ non è continua in nessun punto (@prop:cont-dirichlet). Ogni palla contiene un punto razionale e uno irrazionale, dove i valori sono $1$ e $0$. Dunque $G_n = \varnothing$ per ogni $n \ge 1$, e l'insieme dei punti di continuità è $\varnothing$.
2. Sia $\mathbf{1}_C$ la funzione che vale $1$ sull'insieme di Cantor $C$ e $0$ altrove. È continua in ogni punto dell'aperto $\mathbb{R} \setminus C$, dove vale $0$ in tutto un intorno del punto. In un punto di $C$ non è continua, poiché ogni palla intorno al punto contiene un buco di $C$ (@fig:baire-cantor-nowhere-dense). Dunque i suoi punti di discontinuità formano il chiuso $C$.
3. La funzione di Thomae $T$ vale $1/q$ in un razionale $p/q$ scritto come frazione ridotta ai minimi termini, e $0$ negli irrazionali. È continua esattamente nei punti irrazionali (@prop:cont-thomae). Dunque i suoi punti di continuità formano l'insieme $G_\delta$ degli irrazionali.
:::

La @fig:baire-thomae mostra perché la funzione di Thomae è continua in un punto irrazionale $x$. Solo un numero finito di punti del suo grafico su $[0, 1]$ sta sopra la retta $y = \tfrac18$. Dunque qualche intorno di $x$ non contiene la prima coordinata di nessuno di loro, e su questo intorno $0 \le T < \tfrac18$. Lo stesso vale con ogni $\varepsilon$ al posto di $\tfrac18$.

::: figure fig:baire-thomae {fig=n3-baire-thomae width=0.6}
La funzione di Thomae su $[0, 1]$: i punti $(p/q, 1/q)$ per le frazioni ridotte ai minimi termini con $q \le 30$. Solo i $19$ punti con $q \le 7$ stanno sopra la retta tratteggiata $y = \tfrac18$, quindi vicino a ogni punto irrazionale la funzione è inferiore a $\tfrac18$.
:::

Una funzione può fare il contrario, ed essere continua esattamente nei punti razionali? Il teorema e la @prop:baire-rationals dicono di no.

::: corollary cor:baire-no-rational-continuity (Nessuna funzione è continua esattamente nei razionali)
Non esiste un'applicazione $f \colon \mathbb{R} \to Y$, verso uno spazio metrico qualsiasi $Y$, che sia continua in ogni punto razionale e discontinua in ogni punto irrazionale.
:::

::: proof
Per un'applicazione di questo tipo l'insieme dei punti di continuità sarebbe $\mathbb{Q}$. Per il @thm:baire-continuity-points sarebbe un insieme $G_\delta$, e per la @prop:baire-rationals $\mathbb{Q}$ non lo è.
:::

::: lean cor:baire-no-rational-continuity
:::

N1 ha posto questa domanda nell'@exr:cont-thomae-volterra. Vito Volterra rispose nel 1881 con una dimostrazione diversa, prima che esistesse il teorema di Baire [@oconnor2013v]. Il teorema dà di più. Se $f \colon \mathbb{R} \to Y$ è continua in ogni punto di un insieme denso $D$, allora il suo insieme $\bigcap_n G_n$ dei punti di continuità è un insieme $G_\delta$ denso, quindi è residuale e non numerabile (@exr:baire-dense-g-delta).

::: check chk:baire-first-uses
1. L'insieme $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$, con la distanza di $\mathbb{R}$, è uno spazio completo senza punti isolati?
2. Trova gli insiemi $G_1$ e $G_2$ del @thm:baire-continuity-points per la funzione $f(x) = 0$ per $x < 0$ e $f(x) = 1$ per $x \ge 0$.
3. L'insieme $\mathbb{Z}$ è un insieme $G_\delta$ di $\mathbb{R}$?
:::
