---
title: Soluzioni
source: content/N10-dynamical-systems/06-circle-homeomorphisms/solutions.md
source_hash: "c4271afc"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rotn-homeomorphisms
1. Solo la seconda. La derivata di $x + \frac12 \sin 2\pi x$ è $1 + \pi \cos 2\pi x$, che vale $1 - \pi < 0$ in $x = \frac12$, quindi l'applicazione non è crescente. La derivata di $x + \frac{1}{2\pi} \cos 2\pi x$ è $1 - \sin 2\pi x \ge 0$, con zeri solo nei punti $\frac14 + k$, quindi l'applicazione cresce e commuta con la traslazione di $1$. L'applicazione $2x$ ha grado $2$.
2. $F(2) = F(0) + 2 = 2.3$, e $F^{-1}(1.3) = 1$, poiché $F(1) = F(0) + 1 = 1.3$.
3. $F_{\omega, 1}(0) = \omega$, quindi $f_{\omega, 1}(0) = 0$ se e solo se $\omega$ è un numero intero.
:::

::: answer chk:rotn-rotation-number
1. $F^n(x) - x = 3.25 n$, quindi $\rho(F) = 3.25$ e il numero di rotazione dell'applicazione della circonferenza è $\frac14$.
2. Per l'@eq:rotn-error con $x = 0$, $|41.7 - 100 \rho(F)| < 1$, quindi $0.407 < \rho(F) < 0.427$.
3. $(F^k)^n(x) - x = F^{kn}(x) - x$, quindi $\big( (F^k)^n(x) - x \big)/n = k \cdot \big( F^{kn}(x) - x \big)/(kn)$, che tende a $k \rho(F)$.
:::

::: answer chk:rotn-rational
1. Per il @thm:rotn-rational è $p/6$ ai minimi termini, quindi $\frac16$ oppure $\frac56$ modulo $1$.
2. No. Un punto fisso dà $\rho = 0 = 0/1$, e allora ogni punto periodico ha periodo minimo $1$.
3. Il punto $x_j$ occupa il posto di $3j/7 \bmod 1$ per la rotazione. Il punto che segue $0$ è $\frac17$, e $3j \equiv 1 \pmod 7$ dà $j = 5$. Quindi $x_5$ segue $x_0$.
:::

::: answer chk:rotn-irrational
1. No. Il numero $\sqrt2 - 1$ è irrazionale e per il @thm:rotn-rational un'applicazione di questo tipo non ha punti periodici.
2. Una coniugazione $h$ con $h \circ f = R_\rho \circ h$ manda l'orbita di $x$ sull'orbita di $h(x)$, che è densa per il @thm:orb-irrational-rotation. L'omeomorfismo $h^{-1}$ manda un insieme denso in un insieme denso.
3. Per il @thm:rotn-poincare, $\omega(x) = \Omega$, l'insieme di Cantor che resta quando si rimuovono gli archi $I_n$. Il punto $x$ stesso non ci sta.
:::

::: answer chk:rotn-denjoy
1. $F'(x) = 1 + \frac12 \cos 2\pi x$ decresce da $\frac32$ in $x = 0$ a $\frac12$ in $x = \frac12$ e risale a $\frac32$. Quindi $\log F'$ decresce di $\log 3$ e cresce di $\log 3$, e $V = 2 \log 3 = 2.197$.
2. L'esempio ha un intervallo errante, quindi per il teorema $\log f'$ non può avere variazione limitata. In particolare nemmeno la versione di classe $C^1$ è di classe $C^2$. La versione affine non è nemmeno derivabile agli estremi degli archi $I_n$.
3. No. È un omeomorfismo, ma $F_{\omega, 1}'(\frac12) = 0$, quindi la sua inversa non è derivabile in $f(\frac12)$.
:::

::: answer chk:rotn-staircase
1. Lo spostamento $F(x) - x = \omega + \frac{1}{4\pi} \sin 2\pi x$ assume tutti i valori in $[\omega - \frac{1}{4\pi}, \omega + \frac{1}{4\pi}]$. Quindi $f$ ha un punto fisso se e solo se questo intervallo contiene un intero, cioè quando $\omega$ dista al più $1/4\pi = 0.0796$ da un intero: $\omega \in [0, 0.0796] \cup [0.9204, 1)$.
2. Per $K = 0$, $\rho(\omega) = \omega$ cresce strettamente, quindi non è costante su nessun intervallo.
3. $F_{\omega + 1, 1} = F_{\omega, 1} + 1$, quindi $\rho(\omega + 1) = \rho(\omega) + 1$. Il valore $\frac32$ viene assunto su $[1.4630, 1.5370]$.
:::

::: answer chk:rotn-link-t1
1. I quozienti parziali $a_1 = 1$, $a_2 = 2$, $a_3 = 1$, $a_4 = 2$, $a_5 = 1$ danno $q_1 = 1$, $q_2 = 3$, $q_3 = 4$, $q_4 = 11$ e $q_5 = 15$. Quindi i primi cinque tempi di ritorno più vicini sono $1, 3, 4, 11, 15$, con $\| q\rho \| = 0.268$, $0.196$, $0.072$, $0.053$ e $0.019$.
2. L'orbita $(x_0 + t, y_0 + 2t/5)$ ritorna al punto di partenza per la prima volta per $t = 5$. Quindi compie $5$ giri nella direzione $x$ e due nella direzione $y$.
3. Una: i tre archi hanno tutti lunghezza $\frac13$.
:::

## Esercizi

::: solution exr:rotn-rotation-of-rotation
1. $F'(x) = 1 + 8\pi\varepsilon \cos 8\pi x \ge 1 - 8\pi\varepsilon \ge 0$, con al più un numero finito di zeri in $[0, 1]$, quindi $F$ cresce e $F(x + 1) = F(x) + 1$. Per il @lem:rotn-lift è il sollevamento di un omeomorfismo della circonferenza. Poiché $\sin(8\pi x + 2\pi) = \sin 8\pi x$, $F(x + \frac14) = x + \frac12 + \varepsilon \sin 8\pi x = F(x) + \frac14$.
2. $F(0) = \frac14$ e per la parte 1, $F(\frac14) = \frac12$, $F(\frac12) = \frac34$ e $F(\frac34) = 1$. Quindi $F^4(0) = 1$, $F^{4n}(0) = n$ e $\rho(F) = \frac14$.
3. Sia $G(x) = F(x) - \frac14 = x + \varepsilon \sin 8\pi x$. Per la parte 1, $F$ è $G$ seguita dalla traslazione di $\frac14$, che commuta con $G$, quindi $F^4(x) = G^4(x) + 1$. L'applicazione $G$ fissa $0$ e $\frac18$, cresce e ha $G(x) > x$ su $(0, \frac18)$. Quindi manda $(0, \frac18)$ in se stesso e $G^4(\frac{1}{16}) > \frac{1}{16}$. Perciò $F^4(\frac{1}{16}) \ne \frac{1}{16} + 1$ e per il @thm:rotn-rational il punto non è periodico. Ogni punto è periodico per $R_{1/4}$ e una coniugazione manda punti periodici in punti periodici (@thm:orb-conjugacy-keeps), quindi $f$ non è coniugato a $R_{1/4}$.
:::

::: solution exr:rotn-sine-lift
1. $F'(x) = 1 + 0.2\pi \cos 2\pi x \ge 1 - 0.2\pi > 0$ e $F(x + 1) = F(x) + 1$, quindi $F$ è il sollevamento di un omeomorfismo della circonferenza. I punti fissi in $[0, 1)$ risolvono $\sin 2\pi x = 0$: sono $0$ e $\frac12$.
2. $F'(0) = 1 + 0.2\pi = 1.628$, quindi $0$ respinge, e $F'(\frac12) = 1 - 0.2\pi = 0.372$, quindi $\frac12$ attira.
3. Un punto fisso dà $\rho(F) = 0$. Su $(0, \frac12)$ vale $F(x) > x$ e $F$ manda l'intervallo in se stesso, quindi l'orbita di ogni $x$ dell'intervallo cresce verso un punto fisso, che è $\frac12$. Su $(\frac12, 1)$ le orbite decrescono verso $\frac12$. Quindi $\omega(x) = \{ \frac12 \}$ per $x \ne 0$, e $\omega(0) = \{ 0 \}$. Entrambe sono orbite periodiche, come dice la @prop:rotn-rational-limit.
:::

::: solution exr:rotn-fixed-point
1. Scrivi $x_i = F^i(x)$. Allora $F^n(x) - x = \sum_{i < n} (F(x_i) - x_i)$ sta tra $n \min (F(y) - y)$ e $n \max (F(y) - y)$. Dividi per $n$ e fai tendere $n$ a $\infty$.
2. La funzione $F(x) - x$ è continua e ha periodo $1$, quindi raggiunge il suo minimo $c$ su $[0, 1]$, e $c > 0$. Per la parte 1, $\rho(F) \ge c > 0$.
3. Se $\rho(F) = 0$, allora per la parte 2 non può valere $F(x) > x$ per ogni $x$ e, con lo stesso ragionamento, nemmeno $F(x) < x$ per ogni $x$. Quindi $F(x) - x$ non ha sempre lo stesso segno, e per il @thm:intermediate-value si annulla da qualche parte.
:::

::: solution exr:rotn-arnold-half
1. Con $k = K/2\pi$, $F_{1/2, K}(0) = \frac12 + k \sin 0 = \frac12$ e $F_{1/2, K}(\frac12) = 1 + k \sin \pi = 1$. Quindi $F^2(0) = 1$, $F^{2n}(0) = n$ e $\rho = \frac12$.
2. $S(F_{\omega, K}(S(x))) = -(-x + \omega - k \sin 2\pi x) = x - \omega + k \sin 2\pi x = F_{-\omega, K}(x)$. Quindi $F_{-\omega, K}^n = S \circ F_{\omega, K}^n \circ S$ e $F_{-\omega, K}^n(x) - x = -\big( F_{\omega, K}^n(-x) - (-x) \big)$. Dividi per $n$: $\rho(F_{-\omega, K}) = -\rho(F_{\omega, K})$. Poiché $F_{1 - \omega, K} = F_{-\omega, K} + 1$, il @thm:rotn-rotation-number dà $\rho(F_{1 - \omega, K}) = 1 - \rho(F_{\omega, K})$.
3. Per la parte 2, $\rho(F_{1 - \omega, K}) = \frac12$ se e solo se $\rho(F_{\omega, K}) = \frac12$, e $\rho(F_{1 - \omega, K}) = \frac23$ se e solo se $\rho(F_{\omega, K}) = \frac13$. Quindi $(\omega, K) \mapsto (1 - \omega, K)$ manda $T_{1/2}$ in se stessa e $T_{1/3}$ in $T_{2/3}$.
:::

::: solution exr:rotn-rotations-conjugate
1. $S(R_\alpha(S^{-1}(x))) = -(-x + \alpha) = x - \alpha$.
2. L'applicazione $g = h \circ S$ ha grado $(-1)(-1) = 1$, quindi è un omeomorfismo della circonferenza, e $h = g \circ S$ poiché $S^2 = \mathrm{id}$. Allora $h \circ f \circ h^{-1} = g \circ (S \circ f \circ S) \circ g^{-1}$. L'applicazione $S \circ f \circ S$ ha sollevamento $x \mapsto -F(-x)$, che cresce e ha grado $1$, e come nell'@exr:rotn-arnold-half il suo numero di traslazione è $-\rho(F)$. Per la @prop:rotn-conjugacy, $\rho(h \circ f \circ h^{-1}) = \rho(S \circ f \circ S) = -\rho(f)$.
3. Un omeomorfismo della circonferenza ha grado $\pm 1$. Se $h \circ R_\alpha \circ h^{-1} = R_\beta$, allora $\beta \equiv \alpha$ per la @prop:rotn-conjugacy quando il grado è $1$, e $\beta \equiv -\alpha$ per la parte 2 quando è $-1$. Viceversa, l'identità e $S$ danno le coniugazioni.
:::

::: solution exr:rotn-tongue-half
1. $F(x) = x + \frac12 + \delta + k \sin a$, quindi $2\pi F(x) = a + \pi + 2\pi\delta + 2\pi k \sin a$ e $\sin 2\pi F(x) = -\sin(a + 2\pi\delta + 2\pi k \sin a)$. Allora $F^2(x) - x - 1 = (F(x) - x - \frac12) + (\delta + k \sin 2\pi F(x)) - \frac12$ dà la formula.
2. Poni $e = 2\pi\delta + 2\pi k \sin a$. Allora $\sin(a + e) = \sin a + e \cos a + O(e^2)$ e $k \cdot O(e^2)$ è del terzo ordine. Quindi $F^2(x) - x - 1 = 2\delta - k e \cos a = 2\delta - 2\pi k\delta \cos a - \pi k^2 \sin 2a$ a meno di termini del terzo ordine.
3. Se $\omega$ sta sulil gradino, l'espressione della parte 2 assume il valore $0$, quindi $2|\delta| \le 2\pi k |\delta| + \pi k^2 + O(k^3)$ e $\delta = O(k^2)$. Allora $2\pi k\delta \cos a = O(k^3)$ e il massimo e il minimo rispetto ad $a$ sono $2\delta \pm \pi k^2$ a meno di $O(k^3)$. Per l'@eq:rotn-locked il gradino è $|\delta| \le \frac12 \pi k^2 + O(k^3)$, di ampiezza $\pi k^2 = K^2/4\pi$. Per $K = \frac12$ questo dà $0.0199$, vicino al valore calcolato $0.0195$.
:::

::: solution exr:rotn-composition
1. Poiché $F$ e $G$ commutano, $(F \circ G)^n = F^n \circ G^n$. Poni $y = G^n(0)$. Allora $(F \circ G)^n(0) = (F^n(y) - y) + G^n(0)$ e per l'@eq:rotn-error i due termini distano meno di $1$ da $n\rho(F)$ e $n\rho(G)$. Dividi per $n$.
2. $F'(x) = 1 + 0.3\pi \sin 2\pi x \ge 1 - 0.3\pi > 0$ e allo stesso modo $G' > 0$. Le due applicazioni commutano con la traslazione di $1$. $F$ fissa $0$ e $G$ fissa $\frac12$, quindi tutte e due hanno numero di rotazione $0$. Ora $F(y) \ge y$ e $G(y) \ge y$ per ogni $y$, quindi $F(G(x)) \ge G(x) \ge x$. L'uguaglianza richiederebbe $G(x) = x$, quindi $x \in \frac12 + \mathbb{Z}$, e $F(G(x)) = G(x)$, quindi $G(x) \in \mathbb{Z}$; le due condizioni non possono valere insieme. Quindi $F(G(x)) > x$ per ogni $x$ e $\rho(F \circ G) > 0$ per l'@exr:rotn-fixed-point.
3. No. Se commutassero, la parte 1 darebbe $\rho(F \circ G) = 0$.
:::

::: solution exr:rotn-pruefer-zeros
1. La @sec:rotn-homeomorphisms mostra che $|N(nT) - (F^n(x) - x)| \le 1$, dove $x = \theta(0)/\pi$. Dividi per $n$ e usa il @thm:rotn-rotation-number. Il limite non dipende da $x$, quindi è lo stesso per tutte le soluzioni.
2. Le soluzioni sono $y = A \sin(ct + \varphi)$, con zeri distanziati di $\pi/c$. Quindi $N(nT) = ncT/\pi + O(1)$ e $\rho(F) = cT/\pi$.
3. Supponi che $y$ abbia zeri $t_1 < t_2$ e che $y > 0$ su $(t_1, t_2)$, scambiando $y$ con $-y$ se serve. Allora $y'(t_1) > 0$, poiché da $y'(t_1) = 0$ seguirebbe $y \equiv 0$. Su $(t_1, t_2)$, $(p y')' = -Q y \ge 0$, quindi $p y'$ non decresce e resta positivo, e $y$ cresce su $[t_1, t_2]$. Questo contraddice $y(t_2) = 0$. Quindi $N(t) \le 1$ per ogni $t$ e $\rho(F) = 0$.
:::

::: solution exr:rotn-three-gaps
1. $\rho = 0.41421$, quindi $\| \rho \| = 0.4142$, $\| 2\rho \| = 1 - 0.8284 = 0.1716$ e $\| 5\rho \| = 2.0711 - 2 = 0.0711$.
2. Le lunghezze sono $\{ 0.4142, 0.5858 \}$ per $N = 2$, $\{ 0.1716, 0.4142 \}$ per $N = 3$, $\{ 0.1716, 0.2426, 0.4142 \}$ per $N = 4$, $\{ 0.1716, 0.2426 \}$ per $N = 5$, $\{ 0.0711, 0.1716, 0.2426 \}$ per $N = 6$ e $\{ 0.0711, 0.1716 \}$ per $N = 7$. Ce ne sono al più tre, e $0.1716 + 0.2426 = 0.4142$ e $0.0711 + 0.1716 = 0.2427$ sono in accordo con la @prop:rotn-three-distance entro gli arrotondamenti. La lunghezza minima è $\| \rho \|$ per $N = 2$, $\| 2\rho \|$ per $3 \le N \le 5$ e $\| 5\rho \|$ per $N = 6, 7$.
3. $\| \rho \| = \rho$ e $\| 2\rho \| = 1 - 2\rho$, quindi $\| \rho \| - \| 2\rho \| = 3\rho - 1 = 0.2426$ e $\| \rho \| - 2 \| 2\rho \| = 5\rho - 2 = \| 5\rho \|$. In generale $q_{k+1}\rho - p_{k+1} = a_{k+1} (q_k \rho - p_k) + (q_{k-1}\rho - p_{k-1})$, e i due termini hanno segni opposti per la @prop:rotn-closest-returns. Quindi $\| q_{k+1}\rho \| = \| q_{k-1}\rho \| - a_{k+1} \| q_k \rho \|$; qui $k = 1$ e $a_2 = 2$.
:::

::: solution exr:rotn-inverse
1. Da $\pi \circ F = f \circ \pi$ segue $\pi \circ F^{-1} = f^{-1} \circ \pi$, quindi $F^{-1}$ è un sollevamento di $f^{-1}$. Poni $y = F^{-n}(x)$. Allora $F^{-n}(x) - x = -(F^n(y) - y)$, che dista meno di $1$ da $-n\rho(F)$ per l'@eq:rotn-error. Dividi per $n$.
2. $F^{-k} = (F^k)^{-1}$, quindi per la parte 1 e per l'ultima domanda di verifica della @sec:rotn-rotation-number, $\rho(F^{-k}) = -\rho(F^k) = -k\rho(F)$. La proiezione sulla circonferenza dà $\rho(f^{-1}) = -\rho(f)$.
3. $f^n(x) = x$ se e solo se $x = f^{-n}(x)$. Questo è coerente con il @thm:rotn-rational, poiché $p/q$ e $-p/q$ hanno lo stesso denominatore $q$.
:::

::: solution exr:rotn-staircase-compute
1. Per $K = 1$, `Tongue` dà le ampiezze $0.0740$ per $\frac12$, $0.0306$ per $\frac13$ e $\frac23$, $0.0159$ per $\frac14$ e $\frac34$, e $0.0102$ per $\frac25$ e $\frac35$. Con i gradini di $0$ e $1$, di ampiezza totale $1/\pi = 0.318$, i gradini con $q \le 5$ riempiono $0.524$ di $[0, 1]$, e quelli con $q \le 8$ riempiono $0.577$.
2. Per $K = \frac12$ i gradini di $0$ e $1$ hanno ampiezza totale $1/2\pi = 0.159$, il gradino di $\frac12$ ha ampiezza $0.0195$ e quello di $\frac13$ ha ampiezza $0.0042$. I gradini con $q \le 5$ riempiono $0.191$, e quelli con $q \le 8$ riempiono $0.192$.
3. Per $K = 1$ il totale cresce lentamente con $q$, e il teorema di Świątek dice che tende a $1$. Per $K = \frac12$ i nuovi gradini non aggiungono quasi niente, e il totale resta ben lontano da $1$. Questo è coerente col risultato di Arnold secondo cui i numeri di rotazione irrazionali riempiono un insieme di misura positiva per $K < 1$.
:::

::: solution exr:rotn-lean
Mathlib dimostra che la traslazione di $\alpha$ ha numero di rotazione $\alpha$ (`translationNumber_translate`), che il numero di rotazione di una potenza è il multiplo (`translationNumber_pow`) e che la coniugazione con un elemento invertibile non lo cambia (`translationNumber_conj_eq`). Quest'ultimo è la @prop:rotn-conjugacy per i sollevamenti. I tre teoremi seguono per riscrittura. Il file è stato verificato con Mathlib.

```lean
import Mathlib

open CircleDeg1Lift

/-- The lift `x ↦ x + α` of the rotation by `α` has the translation number `α`. -/
theorem tau_translate (α : ℝ) :
    translationNumber (↑(translate (Multiplicative.ofAdd α)) : CircleDeg1Lift) = α :=
  translationNumber_translate α

/-- Its `n`-th power, the lift `x ↦ x + nα`, has the translation number `nα`. -/
theorem tau_translate_pow (α : ℝ) (n : ℕ) :
    translationNumber ((↑(translate (Multiplicative.ofAdd α)) : CircleDeg1Lift) ^ n) = n * α := by
  rw [translationNumber_pow, translationNumber_translate]

/-- A conjugate `h ∘ (x ↦ x + α) ∘ h⁻¹` by an invertible lift still has the number `α`. -/
theorem tau_conj_translate (h : CircleDeg1Liftˣ) (α : ℝ) :
    translationNumber ((h : CircleDeg1Lift) * ↑(translate (Multiplicative.ofAdd α)) * ↑h⁻¹) = α := by
  rw [translationNumber_conj_eq, translationNumber_translate]
```
:::

::: solution exr:rotn-semiconjugate-rho
1. Per $0 \le x < 1$, $H(0) \le H(x) \le H(1) = H(0) + 1$, quindi $H(x) - x - H(0)$ appartiene a $[-x, 1 - x]$ e vale $0$ in $x = 0$, quindi appartiene a $(-1, 1)$. La funzione $H(x) - x$ ha periodo $1$, quindi la disuguaglianza vale per ogni $x$.
2. Per induzione $H \circ F^n = G^n \circ H$. Poni $y = H(0)$. Allora $G^n(y) - y = H(F^n(0)) - H(0)$, che per la parte 1 differisce da $F^n(0)$ di meno di $1$. Dividi per $n$: $\rho(G) = \rho(F)$.
3. Sì. La parte 2 usa solo il fatto che $H(x) - x$ è limitata, e una funzione $H$ continua con $H(x + 1) = H(x) + 1$ ha $H(x) - x$ continua e periodica, quindi limitata.
:::

::: solution exr:rotn-rational-alternate
1. Se $f^q(x) = x$, la regola della catena, usata per $f^q \circ f = f \circ f^q$ in $x$ dà $(f^q)'(f(x)) f'(x) = f'(x) (f^q)'(x)$, e $f'(x) \ne 0$. Questa è la @prop:orb-cycle-derivative.
2. Per il @thm:rotn-rational, $\pi(x)$ è periodica se e solo se $F^q(x) = x + p$, cioè $g(x) = 0$. In uno zero, $g'(x) = (F^q)'(x) - 1 \ne 0$, quindi lo zero è semplice e lì $g$ cambia segno. Tra due zeri consecutivi $g$ ha un solo segno, quindi se $g$ cresce attraversando uno zero, decresce attraversando quello successivo, e $g'$ alterna il segno.
3. Poiché $(f^q)' > 0$, un punto periodico è attrattivo quando $0 < (f^q)' < 1$, cioè $g' < 0$, e repulsivo quando $g' > 0$. Per la parte 2 i due tipi si alternano lungo la circonferenza. Poiché $g$ ha periodo $1$, il numero di zeri in $[0, 1)$ è pari, metà per ogni tipo. Per la parte 1 tutti i $q$ punti di un'orbita sono dello stesso tipo, quindi il numero di orbite attrattive è uguale a quello delle repulsive. Nella @fig:rotn-periodic i cinque punti pieni e i cinque vuoti si alternano.
:::

::: solution exr:rotn-order
1. $F^{n + q}(x) = F^n(F^q(x)) = F^n(x + p) = F^n(x) + p$. Quindi $F^n(x) + m = F^j(x) + m + \ell p$ per $n = j + \ell q$ con $0 \le j < q$.
2. Vale anche $F^q(y) = y + p$, poiché $F^q$ commuta con $F^j$. Se $F^k(y) = y + m$, allora $\pi(y)$ avrebbe periodo $k < q$, e questo è escluso dal @thm:rotn-rational. Supponi $F^k(y) < y + m$. Poiché $F^k$ cresce e commuta con le traslazioni intere, $F^{2k}(y) < F^k(y) + m < y + 2m$, e in $q$ passi $F^{qk}(y) < y + qm$. Ma $F^{qk}(y) = y + kp$, quindi $kp < qm$. Il caso $F^k(y) > y + m$ è uguale, con le disuguaglianze invertite.
3. Per la parte 1 basta confrontare $F^{j}(x) + m$ e $F^{j'}(x) + m'$ con $0 \le j, j' < q$. Se $j = j'$ si confrontano $m$ e $m'$. Altrimenti usa la parte 2 con $y = F^{\min(j, j')}(x)$ e $k = |j - j'|$: mostra che i due punti si confrontano come $jp/q + m$ e $j'p/q + m'$, e che nessuna delle due coppie è uguale. Questo dà l'@eq:rotn-order con $\le$. Leggere i punti $F^j(x) + m$ in ordine crescente su un intervallo di lunghezza $1$ dà l'ordine ciclico dei $x_j$, lo stesso dell'ordine dei punti $jp/q \bmod 1$.
:::

::: solution exr:rotn-poincare-limit
1. Per il @thm:rotn-poincare, $f$ manda la fibra $h^{-1}(t)$ su $h^{-1}(t + \rho)$, quindi manda le fibre ad arco su fibre ad arco e $E$ su $E$. L'interno $J$ di una fibra ad arco è un intervallo errante, come si mostra dopo la dimostrazione del @thm:rotn-poincare. Questi archi aperti sono a due a due disgiunti e ognuno contiene un punto razionale, quindi sono numerabili.
2. Sia $U$ un arco aperto intorno a $y$. Poiché $y \in \Omega$, $U$ non è contenuto in nessuna fibra, quindi $h$ non è costante su $U$ e poiché $h$ è continua con un sollevamento non decrescente, $h(U)$ contiene un arco aperto $V$. L'orbita di $h(x)$ rispetto a $R_\rho$ è densa, quindi $h(f^n(x)) = h(x) + n\rho$ appartiene a $V$ per infiniti $n \ge 0$. Un punto $z$ con $h(z)$ nell'arco aperto $V$ compreso tra i valori di $h$ agli estremi di $U$ appartiene a $U$, per la monotonia del sollevamento. Quindi $f^n(x) \in U$ per infiniti $n$ e $y \in \omega(x)$.
3. Sia $z \in E$, nell'interno $J$ di una fibra ad arco. Se $f^n(x) \in J$ e $f^m(x) \in J$ con $n < m$, allora $f^{m - n}(J)$ incontra $J$, e questo è falso. Quindi l'orbita di $x$ entra nell'intorno $J$ di $z$ al più una volta e $z \notin \omega(x)$. Insieme alla parte 2, $\omega(x) = \Omega$.
4. $\Omega$ è chiuso, poiché $E$ è aperto. Sia $y \in \Omega$. Allora $y \in \omega(y)$ per la parte 2, e i punti $f^n(y)$ stanno in $\Omega$, poiché $f(E) = E$, e sono diversi da $y$, poiché non ci sono punti periodici. Quindi $y$ è un limite di altri punti di $\Omega$. Se $E$ è vuoto, $\Omega$ è la circonferenza. Altrimenti, sia $J \subseteq E$ un intervallo errante e $x \in J$, e supponi che $\Omega$ contenga un arco aperto $U$. Per la parte 2, $f^n(x) \in U$ per qualche $n$, ma $f^n(x) \in f^n(J) \subseteq E$, che è disgiunto da $\Omega$. Quindi $\Omega$ non ha punti interni.
:::

::: solution exr:rotn-denjoy-source
1. Denjoy suppone che l'applicazione di ritorno abbia una derivata di variazione limitata, lontana da $0$: questa è l'ipotesi del @thm:rotn-denjoy, poiché allora anche $\log f'$ ha variazione limitata [@denjoy1932]. Un'applicazione di classe $C^2$ la soddisfa, e anche un'applicazione di classe $C^1$ la cui derivata sia di Lipschitz.
2. Denjoy gonfia un'orbita di una rotazione, come nella @prop:rotn-denjoy-example, con lunghezze $\ell_n$ la cui somma è minore di $1$ e i cui rapporti $\ell_{n+1}/\ell_n$ tendono a $1$, per esempio multipli di $1/(n^2 + 1)$. Su ogni arco inserito prende un'applicazione la cui derivata è $1$ nei due estremi e vicina al rapporto tra le lunghezze all'interno. Allora la derivata è continua nei punti dell'insieme di Cantor.
3. Nel caso eccezionale, Denjoy dice che tutte le curve integrali si accumulano su un insieme chiuso, che incontra la curva della sezione in un insieme perfetto privo di punti interni. Per l'applicazione di ritorno questo significa che $\omega(x)$ è lo stesso insieme di Cantor $\Omega$ per ogni $x$, come nell'@exr:rotn-poincare-limit.
:::

::: solution exr:rotn-arnold-source
1. La figura di Arnold mostra le regioni del numero di rotazione razionale come lingue che partono dai punti $\omega = p/q$ dell'asse $\varepsilon = 0$ e si allargano al crescere di $\varepsilon$ [@arnold1961]. Vicino a $\varepsilon = 0$ la lingua di $p/q$ ha una larghezza dell'ordine di $\varepsilon^q$, come trova l'@exr:rotn-tongue-half per $q = 2$.
2. La condizione è diofantea: $|\rho - p/q| \ge c/q^{2 + \tau}$ per tutte le frazioni, con costanti $c, \tau > 0$. Nel linguaggio della @sec:rotn-link-t1, i quozienti parziali di $\rho$ non devono crescere troppo in fretta, poiché $|\rho - p_k/q_k|$ è circa $1/(a_{k+1} q_k^2)$ per il @thm:cfr-error.
3. Nel senso della misura: per $\varepsilon$ piccolo, l'insieme degli $\omega \in [0, 1]$ con numero di rotazione irrazionale ha una lunghezza che tende a $1$ per $\varepsilon \to 0$.
:::
