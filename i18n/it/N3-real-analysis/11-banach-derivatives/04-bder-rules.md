---
title: La regola della catena e la disuguaglianza del valor medio
source: content/N3-real-analysis/11-banach-derivatives/04-bder-rules.md
source_hash: "3cd0d47f"
translator: agent
reviewed_by: ""
---

Le regole dell'analisi si estendono alle applicazioni tra spazi normati con le stesse dimostrazioni di N1. Fa eccezione il teorema di Lagrange. La sua forma con l'uguaglianza non vale per applicazioni a valori nel piano, e al suo posto subentra una disuguaglianza.

## La regola della catena

::: theorem thm:bder-chain-rule (Regola della catena)
Siano $U \subseteq X$ e $V \subseteq Y$ aperti, e siano $f \colon U \to Y$ e $g \colon V \to Z$ con $f(U) \subseteq V$. Sia $f$ differenziabile in $a$ e sia $g$ differenziabile in $b = f(a)$. Allora $g \circ f$ è differenziabile in $a$ e
$$ D(g \circ f)(a) = Dg(b) \, Df(a) . $$ {#eq:bder-chain-rule}
:::

::: proof
Siano $A = Df(a)$ e $B = Dg(b)$, e siano $r_f$ e $r_g$ i resti di $f$ in $a$ e di $g$ in $b$. Per $h$ piccolo poniamo $k = f(a + h) - f(a) = A h + r_f(h)$. Allora
$$ g(f(a + h)) - g(f(a)) - B A h = B \, r_f(h) + r_g(k) . $$
Il primo termine ha norma al più $\lVert B \rVert \, \lVert r_f(h) \rVert$, che è $o(\lVert h \rVert)$. Per il secondo termine, scegliamo $\eta > 0$ tale che $\lVert r_f(h) \rVert \le \lVert h \rVert$ per $\lVert h \rVert < \eta$. Allora $\lVert k \rVert \le (\lVert A \rVert + 1) \lVert h \rVert$. Sia $\varepsilon > 0$ e scegliamo $\delta > 0$ tale che $\lVert r_g(k) \rVert \le \varepsilon \lVert k \rVert$ per $\lVert k \rVert < \delta$. Per $\lVert h \rVert < \min(\eta, \delta / (\lVert A \rVert + 1))$ si ottiene $\lVert r_g(k) \rVert \le \varepsilon (\lVert A \rVert + 1) \lVert h \rVert$. Quindi anche il secondo termine è $o(\lVert h \rVert)$, e $BA$ è un operatore lineare limitato per il @thm:nsp-bounded-continuous.
:::

::: lean thm:bder-chain-rule
:::

A parole, la derivata di una composizione è la composizione delle derivate. Per $X = Y = Z = \mathbb{R}$ questa è la regola della catena di N1 (@thm:chain-rule). Per $f$ definita su $\mathbb{R}$, $Df(a) h = h f'(a)$, dove $f'(a) \in Y$ è la velocità della curva $f$.

Somme e multipli di applicazioni differenziabili sono differenziabili, con $D(f + g) = Df + Dg$ e $D(c f) = c \, Df$, poiché i resti si sommano. Un'applicazione $x \mapsto (f(x), g(x))$ a valori in $Y_1 \times Y_2$ con la norma del massimo è differenziabile in $a$ esattamente quando lo sono $f$ e $g$, e la sua derivata è $h \mapsto (Df(a) h, Dg(a) h)$. Con l'@eq:bder-bilinear e la regola della catena si ottiene la regola del prodotto.

::: corollary cor:bder-product-rule (Regola del prodotto)
Sia $b \colon Y_1 \times Y_2 \to Z$ un'applicazione bilineare limitata, e siano $f \colon U \to Y_1$ e $g \colon U \to Y_2$ differenziabili in $a$. Allora $p(x) = b(f(x), g(x))$ è differenziabile in $a$ e
$$ Dp(a) h = b(Df(a) h, g(a)) + b(f(a), Dg(a) h) . $$
:::

::: lean cor:bder-product-rule
:::

La regola del prodotto comprende i prodotti di funzioni reali, il prodotto scalare di due curve in $\mathbb{R}^n$ e il prodotto di due applicazioni a valori in $L(X)$.

## La disuguaglianza del valor medio

Per una funzione derivabile $f \colon [a, b] \to \mathbb{R}$ il teorema di Lagrange dà $f(b) - f(a) = f'(\xi)(b - a)$ per un opportuno $\xi$ (@thm:mean-value). Per le curve nel piano questo non vale. La @fig:bder-mean-value mostra la circonferenza unitaria $f(t) = (\cos t, \sin t)$ su $[0, 2\pi]$: qui $f(2\pi) - f(0) = 0$, ma la velocità $f'(t)$ ha modulo $1$ per ogni $t$. Quel che resta vero è una disuguaglianza.

::: figure fig:bder-mean-value {fig=n3-bder-mean-value width=0.85}
(a) La circonferenza unitaria $f(t) = (\cos t, \sin t)$, $0 \le t \le 2\pi$, con le frecce della velocità. La curva ritorna al punto di partenza e nessuna velocità è nulla. (b) Il quarto di circonferenza su $[0, \pi/2]$. La corda $f(\pi/2) - f(0)$ ha lunghezza $\sqrt2$, e il vettore $\frac{\pi}{2} f'(\pi/4)$ ha la stessa direzione, ma lunghezza $\pi/2$. La corda non è della forma $\frac{\pi}{2} f'(\xi)$, ma il suo modulo è al più $\frac{\pi}{2} \max |f'|$.
:::

::: lemma lem:bder-mean-value-curve (Disuguaglianza del valor medio per le curve)
Sia $\varphi \colon [0, 1] \to Y$ continua e differenziabile in ogni punto di $(0, 1)$, con $\lVert \varphi'(t) \rVert \le M$ in questi punti. Allora $\lVert \varphi(1) - \varphi(0) \rVert \le M$.
:::

::: proof
Sia $\varepsilon > 0$ e sia $T$ l'insieme dei $t \in [0, 1]$ tali che
$$ \lVert \varphi(s) - \varphi(0) \rVert \le (M + \varepsilon) s + \varepsilon \qquad \text{per ogni } s \in [0, t] . $$
L'insieme $T$ è un intervallo che contiene $0$. Sia $c = \sup T$. Per continuità, la disuguaglianza vale in $s = c$, quindi $c \in T$. Per continuità in $0$, $T$ contiene un intervallo $[0, \eta]$ piccolo, dunque $c > 0$. Supponiamo che $c < 1$. Allora $\varphi$ è derivabile in $c$ e per $s > c$ vicino a $c$
$$ \lVert \varphi(s) - \varphi(c) \rVert \le \lVert \varphi'(c) \rVert (s - c) + \varepsilon (s - c) \le (M + \varepsilon)(s - c) . $$
Essendo $c \in T$, ciò dà $\lVert \varphi(s) - \varphi(0) \rVert \le (M + \varepsilon) s + \varepsilon$ per questi $s$. Quindi $T$ contiene punti maggiori di $c$, una contraddizione. Dunque $c = 1$ e $\lVert \varphi(1) - \varphi(0) \rVert \le M + 2 \varepsilon$. Facciamo ora tendere $\varepsilon$ a $0$.
:::

::: lean lem:bder-mean-value-curve
:::

La dimostrazione non usa un punto $\xi$, quindi vale in qualsiasi spazio normato. Il [segmento]{.idx} da $a$ a $b$ in $X$ è l'insieme $[a, b] = \{ a + t (b - a) : 0 \le t \le 1 \}$.

::: theorem thm:bder-mean-value (Disuguaglianza del valor medio)
Sia $U \subseteq X$ aperto, sia $f \colon U \to Y$ differenziabile e sia il segmento $[a, b]$ contenuto in $U$. Allora
$$ \lVert f(b) - f(a) \rVert \le \sup_{x \in [a, b]} \lVert Df(x) \rVert \; \lVert b - a \rVert . $$
Più in generale, per ogni $T \in L(X, Y)$,
$$ \lVert f(b) - f(a) - T (b - a) \rVert \le \sup_{x \in [a, b]} \lVert Df(x) - T \rVert \; \lVert b - a \rVert . $$ {#eq:bder-mean-value}
:::

::: proof
La prima forma è il caso $T = 0$ della seconda. Sia $g(x) = f(x) - T x$, quindi $Dg(x) = Df(x) - T$, e sia $M$ l'estremo superiore nell'@eq:bder-mean-value. Poniamo $\varphi(t) = g(a + t(b - a))$ per $t \in [0, 1]$. L'applicazione $t \mapsto a + t(b - a)$ ha derivata $s \mapsto s (b - a)$, quindi per la regola della catena $\varphi'(t) = Dg(a + t(b - a))(b - a)$, e $\lVert \varphi'(t) \rVert \le M \lVert b - a \rVert$. L'applicazione $\varphi$ è continua per la @prop:bder-unique. Il @lem:bder-mean-value-curve dà $\lVert g(b) - g(a) \rVert \le M \lVert b - a \rVert$, che è l'@eq:bder-mean-value.
:::

::: lean thm:bder-mean-value
:::

La seconda forma è quella che usiamo più spesso. Afferma che $f$ è vicina alla sua parte lineare $T$ su un insieme dove $Df$ è vicina a $T$. Un insieme $C$ è [convesso]{.idx} quando contiene il segmento che unisce due suoi punti qualsiasi. Su un aperto convesso con $\lVert Df \rVert \le M$, l'applicazione $f$ è lipschitziana con costante $M$. Le palle sono convesse, quindi un'applicazione la cui derivata è limitata vicino a ogni punto è localmente lipschitziana.

## Derivata nulla

La disuguaglianza del valor medio e la connessione insieme danno il risultato seguente, annunciato nel Capitolo 6.

::: proposition prop:bder-zero-derivative (Derivata nulla)
Sia $U \subseteq X$ aperto e connesso, e sia $f \colon U \to Y$ differenziabile con $Df(x) = 0$ per ogni $x \in U$. Allora $f$ è costante su $U$.
:::

::: proof
Sia $x \in U$ e sia $B(x, r) \subseteq U$. La palla è convessa, quindi il @thm:bder-mean-value con la stima $0$ mostra che $f$ è costante su $B(x, r)$. Fissiamo $x_0 \in U$ e poniamo $A = \{ x \in U : f(x) = f(x_0) \}$. Ogni punto di $A$ ha una palla in $A$, e ogni punto di $U \setminus A$ ha una palla in $U \setminus A$. Quindi $A$ e $U \setminus A$ sono aperti, e $A$ contiene $x_0$. Poiché $U$ è connesso (@def:mcon-connected), $U \setminus A$ è vuoto, e $f = f(x_0)$ su $U$.
:::

::: lean prop:bder-zero-derivative
:::

È il ragionamento del punto 1 dell'@exr:mcon-discrete-values per le funzioni localmente costanti. L'insieme $U$ deve essere connesso: sull'unione di due palle disgiunte una funzione a due valori ha derivata nulla.

::: check chk:bder-rules
1. Sia $\gamma \colon \mathbb{R} \to \mathbb{R}^n$ differenziabile con $|\gamma(t)| = 1$ per ogni $t$. Usa la regola del prodotto per dimostrare che $\gamma(t) \cdot \gamma'(t) = 0$.
2. Sia $f(A) = A^3$ su $L(X)$. Calcola $Df(A) H$.
3. Sia $f \colon U \to Y$ con $\lVert Df(x) \rVert \le 2$ sulla palla aperta $U = B(0, 1)$. Dimostra che $\lVert f(x) - f(0) \rVert \le 2$ per $x \in U$.
:::
