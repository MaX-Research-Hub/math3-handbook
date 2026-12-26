---
title: Soluzioni
source: content/N3-real-analysis/13-lebesgue/solutions.md
source_hash: "06ece119"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:leb-measure-zero
1. L'intervallo $(0, \varepsilon/2)$ contiene tutti i punti $\frac1n$ con $n > 2/\varepsilon$. Gli altri punti sono in numero finito, diciamo $m$. Copriamo ciascuno con un intervallo aperto di lunghezza $\varepsilon / (2m + 2)$. La lunghezza totale è minore di $\varepsilon$.
2. Entrambi gli insiemi sono numerabili: $\mathbb{Z}$ è numerabile e il secondo insieme è l'immagine dell'insieme numerabile dei razionali positivi tramite $q \mapsto \sqrt q$. Si applica la @prop:leb-countable-union.
3. Se $A$ ha misura nulla, anche ogni suo sottoinsieme ha misura nulla. Viceversa, $A$ è l'unione degli insiemi $A \cap [-n, n]$ e si applica la @prop:leb-countable-union.
:::

::: answer chk:leb-oscillation
1. Per $\lfloor x \rfloor$, ogni intorno di $0$ contiene i valori $-1$ e $0$, quindi $\omega_f(0) = 1$. Per $x \sin(1/x)$ si ha $|f(x)| \le |x|$, quindi $f$ è continua in $0$ e $\omega_f(0) = 0$.
2. La funzione è continua in ogni punto tranne che in $\frac12$, dove ha un salto di $1$. Quindi $D_\varepsilon = \{ \frac12 \}$ per $0 < \varepsilon \le 1$.
3. Per il punto 3 dell'@ex:leb-oscillations, $\omega_T = T$. Quindi $D_{1/3}$ è l'insieme delle frazioni con denominatore al più $3$: $\{0, \frac13, \frac12, \frac23, 1\}$.
:::

::: answer chk:leb-criterion
1. La funzione è limitata ed è continua in ogni punto tranne che in $0$ e nei punti $\frac1n$. Questo insieme è numerabile, quindi ha misura nulla, e la funzione è integrabile.
2. La funzione è continua in ogni punto esterno all'insieme di Cantor $C$, che è chiuso, e discontinua in ogni punto di $C$, poiché $C$ non contiene intervalli. L'insieme $C$ ha misura nulla (@ex:leb-cantor-null), quindi la funzione è integrabile. Ogni pezzo di una partizione contiene punti esterni a $C$, quindi le somme inferiori sono $0$ e l'integrale è $0$.
3. Il ragionamento con l'@eq:leb-gap conta solo i pezzi il cui interno contiene un punto di $D_{1/n}$. Un punto $x_i$ di $P$ può avere oscillazione $\frac1n$ mentre i due pezzi adiacenti hanno oscillazione minore. Un esempio è una funzione che vale $0$ a sinistra di $x_i$, $\frac{1}{2n}$ in $x_i$ e $\frac1n$ a destra. Questi punti, in numero finito, richiedono intervalli a parte.
:::

::: answer chk:leb-consequences
1. Sì. La radice quadrata è continua su $[0, 1]$, quindi $\sqrt T$ è integrabile per la @prop:leb-compositions. Ogni pezzo di una partizione contiene un punto irrazionale, quindi le somme inferiori sono $0$ e l'integrale è $0$.
2. Un ricoprimento dell'insieme più grande è anche un ricoprimento del sottoinsieme.
3. No. Se $\mathbf 1_G = 1 - \mathbf 1_S$ fosse integrabile, allora $\mathbf 1_S = 1 - \mathbf 1_G$ sarebbe a sua volta integrabile, in contraddizione con la @prop:leb-fat-cantor.
:::

::: answer chk:leb-almost-everywhere
1. No. Sia $g$ continua su $[0, 1]$ con $g = f$ quasi ovunque. Sia $x \in (0, 1]$. L'insieme dove $g \ne f$ non contiene intervalli, quindi esistono punti $y_k \to x$ con $g(y_k) = f(y_k)$. Entrambe le funzioni sono continue in $x$, quindi $g(x) = f(x)$. Allora $g = \sin(1/x)$ su $(0, 1]$ e questa funzione non ha limite in $0$, quindi $g$ non è continua in $0$.
2. Sia $\varphi = c_i$ sul pezzo aperto $(x_{i-1}, x_i)$. Allora $c_i \ge 0$ e $\sum_i c_i (x_i - x_{i-1}) = 0$, quindi ogni $c_i = 0$. Dunque $\varphi = 0$ tranne che nei punti $x_i$.
3. Si ha $\varphi_0 = 1$ e $\varphi_k \le 1$, quindi $d_1(\varphi_0, \varphi_k) = 1 - (\frac12 + 2^{-k-1}) = \frac12 - 2^{-k-1}$.
:::

::: answer chk:leb-riesz-integral
1. La funzione vale $0$ quasi ovunque, poiché i razionali hanno misura nulla. Quindi è una funzione superiore con $\varphi_n = 0$ e il suo integrale è $0$.
2. Sì. Se $\varphi_n \uparrow f$ quasi ovunque con integrali limitati, allora $\varphi_n - \varphi \uparrow f - \varphi$ quasi ovunque e gli integrali $\int \varphi_n - \int \varphi$ sono limitati.
3. Un punto $x = (2j + 1)/2^{n+1}$ appartiene a $P_{n+1}$ ma non a $P_n$. Con il valore $0$ nei punti delle partizioni, $s_{n+1}(x) = 0$, mentre $s_n(x)$ è l'estremo inferiore di $f$ su un pezzo, che è positivo. Quindi $s_n \le s_{n+1}$ non vale in questi punti.
:::

::: answer chk:leb-next
1. Si ha $x^n \to 0$ per $0 \le x < 1$, quindi quasi ovunque, e $|x^n| \le 1$. La costante $1$ è integrabile, quindi il @thm:leb-dominated-convergence dà $\int_0^1 x^n \, dx \to 0$.
2. Una $g$ di questo tipo soddisferebbe $g \ge f_n$ quasi ovunque per ogni $n$. Per $0 < x < 1$ sia $n$ il più grande intero tale che $x < \frac1n$. Allora $f_n(x) = n \ge \frac1x - 1$. Quindi $g + 1 \ge \frac1x$ quasi ovunque, e $g + 1$ non è integrabile, dunque nemmeno $g$, per il punto 2 dell'@exr:leb-improper con $s = 1$.
3. La funzione indicatrice degli irrazionali in $[0, 1]$ è uguale a $1$ quasi ovunque. Quindi $\lambda = \int_0^1 1 = 1$.
:::

## Esercizi

::: solution exr:leb-covers
1. Gli intervalli $(-0.001, 0.001)$, $(0.499, 0.501)$ e $(0.999, 1.001)$ hanno lunghezza totale $0.006$.
2. Elenchiamo i numeri per $n$ e poi per $k$, saltando quelli già elencati: $0, 1, \frac12, \frac14, \frac34, \frac18, \frac38, \dots$. Copriamo il $j$-esimo numero con un intervallo aperto di lunghezza $\varepsilon / 2^{j+1}$. La lunghezza totale è $\varepsilon / 2$.
3. Un polinomio non identicamente nullo ha un numero finito di radici. I polinomi a coefficienti interi sono numerabili e un'unione numerabile di insiemi finiti è numerabile. Quindi l'insieme delle radici è numerabile e ha misura nulla per la @prop:leb-countable-union.
:::

::: solution exr:leb-oscillations-practice
1. La funzione ha un salto di $1$ in $1$ e in $2$. All'estremo $3$ l'intervallo $J_\delta = (3 - \delta, 3]$ contiene i valori $2$ e $3$, quindi $\omega_f(3) = 1$. In tutti gli altri punti $\omega_f = 0$.
2. La funzione è continua in ogni $x \ne 0$ e $|f(x)| \le |x|$ dà la continuità in $0$. Quindi $\omega_f = 0$ ovunque.
3. Vicino a $x$ i razionali danno valori vicini a $x$ e gli irrazionali danno il valore $0$. Quindi $\omega_f(x) = |x|$.
4. Vicino a $x$ i razionali danno valori vicini a $x$ e gli irrazionali danno valori vicini a $1 - x$. Quindi $\omega_f(x) = |2x - 1|$ e $f$ è continua solo in $\frac12$.
:::

::: solution exr:leb-integrable-or-not
1. La funzione è discontinua in ogni punto di $(0, 1]$. Questo insieme non ha misura nulla (@thm:leb-interval-not-null), quindi la funzione non è integrabile.
2. La funzione è limitata ed è continua tranne che in $0$ e nei punti $1/(k\pi)$. Questo insieme è numerabile, quindi la funzione è integrabile.
3. È integrabile, come nel @chk:leb-criterion.
4. Non è integrabile, per la @prop:leb-fat-cantor.
5. Ogni intervallo contiene razionali con denominatore grande, in cui $f$ è piccola, e irrazionali, in cui $f = 1$. Quindi $f$ è discontinua in ogni punto: in un punto irrazionale i valori vicini tendono a $0$, e in un punto razionale $p/q$ con $q \ge 2$ i valori vicini includono $1$. In $0$ e $1$ il valore è $1$ e i valori vicini tendono a $0$. La funzione non è integrabile.
:::

::: solution exr:leb-interval-kinds
1. Sia $[c_k, d_k]$ un ricoprimento di $A$ con lunghezza totale minore di $\varepsilon$. Gli intervalli aperti $(c_k - \varepsilon 2^{-k-1}, d_k + \varepsilon 2^{-k-1})$ ricoprono $A$ con lunghezza totale minore di $2 \varepsilon$.
2. Lo stesso ingrandimento funziona per $[c_k, d_k)$.
3. Un intervallo aperto $(c, d)$ è l'unione degli intervalli diadici chiusi $[k 2^{-n}, (k + 1) 2^{-n}]$ contenuti in $(c, d)$ e non contenuti in uno più grande dello stesso tipo. Questi hanno interni disgiunti e lunghezza totale $d - c$. I loro interni ricoprono $(c, d)$ tranne gli estremi degli intervalli diadici, che appartengono alla chiusura. Procediamo così per ogni intervallo di un ricoprimento di $A$ con lunghezza totale minore di $\varepsilon$.
:::

::: solution exr:leb-digit-seven
1. Per ogni scelta di $n$ cifre $d_1, \dots, d_n$ diverse da $7$, prendiamo l'intervallo dei numeri il cui sviluppo decimale inizia con $0.d_1 \dots d_n$. È $[0.d_1 \dots d_n, 0.d_1 \dots d_n + 10^{-n}]$. Esistono $9^n$ scelte di questo tipo, e questi intervalli ricoprono $A$.
2. La lunghezza totale è $(9/10)^n$, che tende a $0$. Per l'@exr:leb-interval-kinds gli intervalli chiusi sono ammessi.
3. Associamo a ogni successione di cifre $0$ e $2$ il numero con quelle cifre decimali. Due successioni diverse danno numeri diversi, poiché uno sviluppo senza la cifra $9$ è unico. Le successioni di $0$ e $2$ formano un insieme non numerabile, per il ragionamento diagonale, quindi $A$ non è numerabile.
:::

::: solution exr:leb-monotone-jumps
1. Siano $x_1 < \dots < x_m$ punti in cui $f$ ha un salto di almeno $\frac1n$. La somma dei salti $f(x_j^+) - f(x_j^-)$ è al più $f(b) - f(a)$, quindi $m / n \le f(b) - f(a)$. In una discontinuità di una funzione crescente si ha $f(x^-) < f(x^+)$ (@prop:cont-monotone-one-sided). Quindi le discontinuità formano un'unione numerabile di insiemi finiti. Sono numerabili e il @thm:leb-criterion mostra che $f$ è integrabile.
2. Ogni termine $2^{-k} \mathbf 1_{[r_k, 1]}$ è crescente, quindi $f$ è crescente. Per $y < r_k$ si ha $f(r_k) - f(y) \ge 2^{-k}$, quindi $f$ non è continua a sinistra in $r_k$. È integrabile perché è monotona e le sue discontinuità sono numerabili.
:::

::: solution exr:leb-ae-examples
1. Vero. L'insieme dove $f \ne h$ è contenuto nell'unione degli insiemi dove $f \ne g$ e dove $g \ne h$.
2. Vero. Se $f(x) \ne g(x)$, allora $f_n(x) \ne g_n(x)$ per qualche $n$. Quindi l'insieme dove $f \ne g$ è contenuto in un'unione numerabile di insiemi di misura nulla.
3. Vero. L'insieme dove $f \ne 0$ è aperto in $[0, 1]$. Se non è vuoto, contiene un intervallo di lunghezza positiva, che non ha misura nulla.
4. Falso. La funzione $f = \mathbf 1_{\{1\}}$ è crescente e vale $0$ quasi ovunque, ma $f(1) = 1$.
5. Vero. La funzione $g \circ f$ è continua in ogni punto in cui $f$ è continua.
:::

::: solution exr:leb-compute
1. Il programma dà $\beta_n(0.1) = 0.048$, $0.0048$ e $0.00048$. Una cella è cattiva quando contiene una frazione $p/q$ con $q \le 10$. Per $n = 10^k$ con $k \ge 3$, nessuna cella contiene due di queste frazioni. Gli estremi $0$ e $1$ appartengono ciascuno a una cella. Le $15$ frazioni in $(0, 1)$ con $q \in \{2, 4, 5, 8, 10\}$ sono estremi di due celle. Le altre $16$ frazioni stanno ciascuna all'interno di una cella. Questo dà $2 + 30 + 16 = 48$ celle cattive.
2. Le lunghezze cattive sono le seguenti.

| $n$ | $16$ | $64$ | $256$ | $1024$ | $4096$ | $16384$ | $65536$ |
|---|---|---|---|---|---|---|---|
| $\beta_n(\frac12)$ | $0.875$ | $0.71875$ | $0.61719$ | $0.56055$ | $0.53076$ | $0.51550$ | $0.50778$ |

Coincidono esattamente con $\beta_n(\frac12) = \frac12 + 2/\sqrt n - 2/n$.

3. Le stime sono $0.11$, $0.034$, $0.0108$ e $0.00346$ per $n = 10^2, \dots, 10^5$, e $\sqrt n \, \beta_n(0.5)$ vale $1.10$, $1.08$, $1.08$ e $1.09$. Una cella $[x, x + h]$ con $x > 0$ ha un'oscillazione grande quando $1/x$ varia di circa $1$ o più su di essa, cioè quando $h / x^2$ è almeno circa $1$. Quindi le celle cattive sono contenute in $[0, c\sqrt h]$ per una costante $c$, e $\beta_n$ è dell'ordine di $1/\sqrt n$. La stima è la differenza tra il valore massimo e il valore minimo di alcuni valori di $f$ sulla cella, quindi è al più l'oscillazione. Per $n = 10^5$ il valore esatto è $0.00354$.
:::

::: solution exr:leb-lean
L'insieme dei razionali è l'immagine di una funzione da un tipo numerabile, quindi è numerabile. Per gli irrazionali, togliere un insieme di misura nulla non cambia la misura.

```lean
import Mathlib

open Set MeasureTheory

theorem rationals_null : volume (range ((↑) : ℚ → ℝ)) = 0 :=
  (countable_range _).measure_zero volume

theorem irrationals_unit :
    volume (Icc (0 : ℝ) 1 \ range ((↑) : ℚ → ℝ)) = 1 := by
  rw [measure_sdiff_null rationals_null, Real.volume_Icc]
  simp
```
:::

::: solution exr:leb-bad-length
1. Su una cella $J$, l'estremo inferiore di $T$ è $0$ e l'estremo superiore è $1/q$ per il più piccolo denominatore $q$ di una frazione in $J$. Quindi $J$ è cattiva esattamente quando contiene una frazione con $1/q \ge \varepsilon$. Ciascuna di queste frazioni appartiene al più a due celle, quindi ci sono al più $2 N(\varepsilon)$ celle cattive, ciascuna di lunghezza $1/n$.
2. Una cella che incontra $S$ non è contenuta in $S$, quindi l'oscillazione di $\mathbf 1_S$ su di essa è $1 \ge \varepsilon$. Le celle cattive ricoprono $S$. Ingrandiamole di poco fino a intervalli aperti, con un totale di $\eta$ in più. Insieme agli intervalli rimossi ricoprono $[0, 1]$, quindi $\beta_n + \eta + \frac12 \ge 1$ per il @thm:leb-interval-not-null. Facciamo tendere $\eta$ a $0$.
3. Siano $c_1, \dots, c_m$ le discontinuità, sia $|f| \le B$ e sia $\eta > 0$. Sia $G$ l'unione degli intervalli $(c_j - \eta, c_j + \eta)$ e sia $K = [a, b] \setminus G$. Per ogni $x \in K$ un opportuno $\delta_x$ dà $\operatorname{osc}(f, J_{\delta_x}) < \varepsilon$. Sia $\delta$ un numero di Lebesgue di questo ricoprimento di $K$, come nella dimostrazione del @thm:leb-criterion. Per $h < \delta$, una cella cattiva incontra $G$, e le celle che incontrano $G$ hanno lunghezza totale al più $m (2\eta + 2h)$. Quindi $\limsup \beta_n(\varepsilon) \le 2 m \eta$ per ogni $\eta$.
:::

::: solution exr:leb-fat-cantor-general
1. Dopo $k - 1$ stadi ogni intervallo ha lunghezza $L_{k-1} = \big( 1 - \sum_{j < k} 2^{j-1} r_j \big) / 2^{k-1}$. Questa vale $\big( 1 - c + \sum_{j \ge k} 2^{j-1} r_j \big) / 2^{k-1} > r_k$, quindi lo stadio $k$ è possibile. Il resto è la dimostrazione della @prop:leb-fat-cantor, con $L_k \le 2^{-k}$, e con $c$ e $1 - c$ al posto di $\frac12$.
2. L'indicatrice dell'unione $G$ degli intervalli rimossi è una funzione superiore con integrale $c$, come nella @sec:leb-riesz-integral. Quindi $\lambda(S) = \int_0^1 (1 - \mathbf 1_G) = 1 - c$.
3. Sia $F_m$ l'insieme per $c = 1/m$ e sia $E = \bigcup_m F_m$. Per ogni $m$ l'insieme $[0, 1] \setminus E$ è contenuto nel complementare di $F_m$, che è coperto dagli intervalli aperti rimossi di lunghezza totale $1/m$. Quindi $[0, 1] \setminus E$ ha misura nulla. Ciascun $F_m$ è chiuso senza punti interni, quindi $E$ è un'unione numerabile di insiemi rari, cioè un insieme di prima categoria nel senso del Capitolo 9.
:::

::: solution exr:leb-composition-fails
1. La funzione $f$ ha una discontinuità e $T$ è integrabile per la @sec:leb-consequences. Poiché $T > 0$ esattamente sui razionali, $f \circ T$ vale $1$ sui razionali e $0$ sugli irrazionali. Questa è la funzione di Dirichlet, che non è integrabile.
2. La distanza da un insieme è $1$-lipschitziana, quindi $g$ è continua. Poiché $S$ è chiuso, $g(x) = 0$ esattamente quando $x \in S$. Quindi $f \circ g = \mathbf 1_G = 1 - \mathbf 1_S$, che non è integrabile per il @chk:leb-consequences.
:::

::: solution exr:leb-zero-integral
1. Sia $f$ continua in $x$ con $f(x) > 0$. Allora $f > f(x)/2$ su un intervallo $J \subseteq [a, b]$ di lunghezza $\ell > 0$. Poiché $f \ge 0$, l'integrale è almeno $\ell f(x)/2 > 0$. Quindi $f(x) = 0$ in ogni punto di continuità e questi punti formano il complementare di un insieme di misura nulla per il @thm:leb-criterion.
2. Applichiamo il punto 1 a $|f - g|$, che è integrabile. Il viceversa è la @prop:leb-ae-zero-integral.
3. La funzione è una funzione superiore con $\varphi_n = 0$ e il suo integrale è $0$. Prendiamo $u = f$ e $v = 0$.
:::

::: solution exr:leb-upper-not-symmetric
1. Sia $\varphi = c_i$ sul pezzo aperto $(x_{i-1}, x_i)$. Il pezzo non è contenuto in $S$, quindi incontra l'aperto $G$ in un intervallo aperto di lunghezza positiva. Questo intervallo non ha misura nulla, quindi contiene un punto in cui $\varphi \le -\mathbf 1_G = -1$. Quindi $c_i \le -1$.
2. Supponiamo che $\varphi_n \uparrow -\mathbf 1_G$ quasi ovunque. Una successione crescente sta sotto il suo limite, quindi $\varphi_n \le -\mathbf 1_G$ quasi ovunque. Per il punto 1, $\varphi_n \le -1$ tranne che su un insieme numerabile $Q$. Allora il limite è al più $-1$ fuori da $Q$ e fuori da un insieme di misura nulla. Ma $-\mathbf 1_G = 0$ su $S$, e $S$ non ha misura nulla, quindi la successione non converge a $-\mathbf 1_G$ su un insieme che non ha misura nulla.
3. No. Se $\varphi_n \uparrow \mathbf 1_S$, allora $\varphi_n - 1 \uparrow -\mathbf 1_G$, in contraddizione con il punto 2.
:::

::: solution exr:leb-improper
1. Usiamo le funzioni a gradini $s_n$ dell'@ex:leb-unbounded con $k^{-s}$ al posto di $k^{-1/2}$. Con $N = 2^n$, il confronto con $\int t^{-s} \, dt$ dà
$$ \frac{(N + 1)^{1 - s} - 1}{(1 - s) N^{1 - s}} \le \int_0^1 s_n = N^{s - 1} \sum_{k=1}^{N} k^{-s} \le \frac{1}{1 - s} , $$
e il primo membro tende a $1/(1 - s)$.
2. La funzione $\min(f, N)$ è limitata e continua tranne che in $0$, quindi è integrabile secondo Riemann. Il suo integrale è $1 + \ln N$ per $s = 1$, e $N^{1 - 1/s} + (N^{1 - 1/s} - 1)/(s - 1)$ per $s > 1$. Entrambi tendono a $\infty$. Se $f$ fosse integrabile secondo Lebesgue, allora $\int_0^1 f \ge \int_0^1 \min(f, N)$ per ogni $N$, il che è impossibile.
3. Sia $\delta_n \to 0$. La funzione $f_n = f \mathbf 1_{[\delta_n, 1]}$ è limitata, poiché $f$ è continua su $[\delta_n, 1]$, e ha al più una discontinuità. Quindi è integrabile secondo Riemann, con integrale $\int_{\delta_n}^1 f$. Inoltre $f_n \to f$ su $(0, 1]$ e $|f_n| \le |f|$. Per il @thm:leb-dominated-convergence, $\int_{\delta_n}^1 f \to \int_0^1 f$.
:::

::: solution exr:leb-volterra
1. Per $x > 0$, $h'(x) = 2x \sin(1/x) - \cos(1/x)$, quindi $|h'(x)| \le 2x + 1 \le 3$ su $(0, 1]$. In $0$, $h(x)/x = x \sin(1/x) \to 0$, quindi $h'(0) = 0$. Nei punti $1/(k\pi)$ il valore di $h'$ è $\mp 1$, quindi l'oscillazione in $0$ è $2$.
2. La funzione $h'$ cambia segno su ogni intervallo $[1/((k+1)\pi), 1/(k\pi)]$, quindi ha zeri in $(0, \ell/2]$. Il loro estremo superiore $c$ è positivo ed è uno zero per continuità. In $\alpha + c$ la derivata sinistra è $h'(c) = 0$, che è la derivata destra della parte costante, e $\beta - c$ è analogo. In $\alpha$ e $\beta$ le derivate unilaterali sono $h'(0) = 0$. La stima di $\psi'$ segue dal punto 1. Poiché $|h(t)| \le t^2$, la stima di $\psi$ vale nelle parti esterne, e nella parte centrale $|h(c)| \le c^2 \le \min(x - \alpha, \beta - x)^2$.
3. Sia $x \in S$ e $y \in [0, 1]$. Se $y \in S$, allora $V(y) = 0$. Se $y$ appartiene a un intervallo rimosso $(\alpha, \beta)$, allora $x$ non vi appartiene, quindi $|y - x| \ge \min(y - \alpha, \beta - y)$, e il punto 2 dà $|V(y)| \le |y - x|^2$. Quindi $|V(y) - V(x)| / |y - x| \le |y - x| \to 0$. All'interno degli intervalli rimossi, $V$ è derivabile per il punto 2.
4. Sia $\alpha$ l'estremo sinistro di un intervallo rimosso. Allora $V'(\alpha) = 0$ e $V'(x) = h'(x - \alpha)$ per $x$ poco a destra di $\alpha$, e quindi assume valori vicini a $1$ e a $-1$. Quindi $\omega_{V'}(\alpha) \ge 2$ e vale lo stesso per gli estremi destri. Ogni intorno di un punto di $S$ incontra $G$, quindi contiene un estremo di un intervallo rimosso. Quindi gli estremi sono densi in $S$ e l'insieme chiuso $D_2$ di $V'$ contiene $S$ (@prop:leb-oscillation-closed). La derivata è limitata da $3$ e il suo insieme di discontinuità contiene $S$, che non ha misura nulla. Per il @thm:leb-criterion, $V'$ non è integrabile secondo Riemann.
:::

::: solution exr:leb-l1-complete
1. Per ogni $k$ esiste $N_k$ tale che $d_1(f_m, f_l) < 2^{-k}$ per $m, l \ge N_k$. Poniamo $n_k = \max(N_1, \dots, N_k) + k$.
2. Le $g_m$ crescono e sono integrabili secondo Lebesgue, e $\int g_m \le \int |f_{n_1}| + \sum_k 2^{-k} \le \int |f_{n_1}| + 1$. Quindi si applica il @thm:leb-monotone-convergence.
3. Dove $g(x)$ è finita, la serie $f_{n_1}(x) + \sum_k \big( f_{n_{k+1}}(x) - f_{n_k}(x) \big)$ converge assolutamente. Le sue somme parziali sono le $f_{n_m}(x)$, quindi convergono a un limite $f(x)$, e $|f_{n_m}(x)| \le g_m(x) \le g(x)$. Poniamo $f = 0$ sull'insieme di misura nulla dove $g = \infty$. Allora $|f| \le g$, il @thm:leb-dominated-convergence mostra che $f$ è integrabile, e la disuguaglianza $|f_{n_k} - f| \le 2g$ con $|f_{n_k} - f| \to 0$ quasi ovunque dà $d_1(f_{n_k}, f) \to 0$.
4. Sia $\varepsilon > 0$. Per $n$ e $k$ grandi, $d_1(f_n, f_{n_k}) < \varepsilon$ e $d_1(f_{n_k}, f) < \varepsilon$. Quindi $d_1(f_n, f) < 2 \varepsilon$.
5. Poiché $\varphi_n \le u$ quasi ovunque, $d_1(\varphi_n, u) = \int (u - \varphi_n) = \int u - \int \varphi_n \to 0$. Una funzione $f = u - v$ integrabile secondo Lebesgue dista quindi meno di $\varepsilon$ da $\varphi - \psi$, se $\varphi$ e $\psi$ sono funzioni a gradini che distano meno di $\varepsilon/2$ da $u$ e da $v$.
:::
