---
title: Numeri di rotazione irrazionali
source: content/N10-dynamical-systems/06-circle-homeomorphisms/04-rotn-irrational.md
source_hash: "e01ecae8"
translator: agent
reviewed_by: ""
---

Quando il numero di rotazione $\rho$ è irrazionale, non ci sono punti periodici, e la @prop:rotn-order dice che ogni orbita è disposta sulla circonferenza come un'orbita della rotazione $R_\rho$. Poincaré ne dedusse che l'applicazione è la rotazione vista attraverso un cambiamento monotono di coordinate, che può schiacciare alcuni archi in un punto. Questa sezione dimostra il suo teorema e mostra, con Denjoy, che questo può davvero accadere.

## L'ordine di un'orbita

La @fig:rotn-order confronta un'orbita di un membro della famiglia di Arnold con l'orbita di $0$ rispetto alla rotazione con lo stesso numero di rotazione. I punti sono distribuiti in modo diverso, ma seguono lo stesso ordine attorno alla circonferenza.

::: figure fig:rotn-order {fig=n10-rotn-order panels=2 width=1.0}
(a) I primi $12$ punti $x_0, \ldots, x_{11}$ dell'orbita di $0$ rispetto a $f_{\omega, K}$ con $K = 0.9$ e $\omega = 0.6084$, trovati per bisezione in modo che il numero di rotazione sia $\rho = (\sqrt5 - 1)/2 = 0.6180$ con quattro cifre decimali. (b) I primi $12$ punti $j\rho \bmod 1$ dell'orbita di $0$ rispetto a $R_\rho$. Ogni punto porta il suo indice $j$. Se leggi attorno alla circonferenza a partire da $0$, gli indici seguono lo stesso ordine in entrambi i riquadri.
:::

## Classificazione di Poincaré

::: theorem thm:rotn-poincare (Classificazione di Poincaré)
Sia $f$ un omeomorfismo della circonferenza con numero di rotazione irrazionale $\rho$.

1. Esiste un'applicazione continua $h \colon \mathbb{S} \to \mathbb{S}$ di grado $1$, con un sollevamento non decrescente, tale che $h \circ f = R_\rho \circ h$. Quindi $f$ è semiconiugata alla rotazione $R_\rho$.
2. Se qualche orbita di $f$ è densa, allora $h$ è un omeomorfismo e $f$ è coniugata a $R_\rho$.
3. L'insieme $\Omega = \omega(x)$ è lo stesso per ogni $x \in \mathbb{S}$. O è tutta la circonferenza, o è un insieme chiuso senza punti isolati e senza punti interni, un insieme di Cantor.
:::

::: proof
1. Fissa un sollevamento $F$ con $\rho(F) = \rho$ e un punto $x \in \mathbb{R}$. Sia $A = \{ F^n(x) + m : n, m \in \mathbb{Z} \}$ e $B = \{ n\rho + m : n, m \in \mathbb{Z} \}$. Per la @prop:rotn-order, l'applicazione $H(F^n(x) + m) = n\rho + m$ è una biiezione crescente ben definita da $A$ su $B$. L'insieme $B$ è denso in $\mathbb{R}$, poiché l'orbita di $0$ rispetto a $R_\rho$ è densa per il @thm:orb-irrational-rotation. Prolunga $H$ a $\mathbb{R}$ ponendo
$$ H(y) = \sup \{ H(a) : a \in A, \ a \le y \} . $$
Allora $H$ è non decrescente, e $H(y + 1) = H(y) + 1$, poiché $A + 1 = A$. Supponi che $H$ abbia un salto in un punto $y$, con $H(y^-) < H(y^+)$. L'intervallo aperto tra questi valori contiene infiniti punti di $B$, e quindi un punto $b = H(a) \ne H(y)$. Se $a < y$ allora $b \le H(y^-)$, e se $a > y$ allora $b \ge H(y^+)$; tutte e due sono false. Quindi $H$ è continua. Poiché $F(A) = A$ e $H(F(a)) = H(a) + \rho$ per $a \in A$,
$$ H(F(y)) = \sup \{ H(F(a)) : a \in A, \ F(a) \le F(y) \} = \sup \{ H(a) : a \le y \} + \rho = H(y) + \rho . $$
Quindi $H \circ F = H + \rho$, e $H$ è il sollevamento di un'applicazione $h$ con $h \circ f = R_\rho \circ h$, per il ragionamento del @lem:rotn-lift.
2. Se l'orbita di $\pi(x)$ è densa, allora $A$ è denso in $\mathbb{R}$. Per $y < y'$ esistono $a < a'$ in $A$ tra loro, e $H(y) \le H(a) < H(a') \le H(y')$. Quindi $H$ è strettamente crescente, e $h$ è un omeomorfismo. Se è densa un'altra orbita, quella di $\pi(x')$, vale la stessa dimostrazione con $x'$ al posto di $x$.
3. La dimostrazione è abbozzata nell'@exr:rotn-poincare-limit, con la nozione di intervallo errante qui sotto.
:::

Ogni fibra $h^{-1}(t)$ della semiconiugazione è un punto o un arco chiuso, poiché $H$ è non decrescente. Sia $J = h^{-1}(t)$ un arco. Le sue immagini $f^n(J) = h^{-1}(t + n\rho)$ stanno sopra i punti distinti $t + n\rho$ di un'orbita di $R_\rho$, quindi sono a due a due disgiunti.

::: definition def:rotn-wandering-interval (Intervallo errante)
Un arco aperto $I \subseteq \mathbb{S}$ è un **intervallo errante** di un omeomorfismo $f$ della circonferenza se gli archi $f^n(I)$, $n \in \mathbb{Z}$, sono a due a due disgiunti.
:::

Quindi l'interno di ogni fibra di $h$ che è un arco è un intervallo errante. Viceversa, un intervallo errante $I$ non incontra nessuna orbita densa due volte, quindi i suoi punti non hanno orbita densa, e l'insieme $\Omega$ della parte 3 è il complementare dell'unione di tutti gli intervalli erranti. Se non esistono intervalli erranti, ogni orbita è densa e $f$ è coniugata a $R_\rho$. Se ne esiste uno, $\Omega$ è un insieme di Cantor, nessuna orbita è densa, e $h$ schiaccia ogni intervallo errante in un punto. Nel secondo caso le orbite dei punti di $\Omega$ sono dense in $\Omega$, e le altre orbite si avvicinano a $\Omega$ attraverso i vuoti.

Per un'applicazione con numero di rotazione razionale, gli archi tra un ciclo attrattivo e un ciclo repulsivo possono contenere anche loro intervalli erranti. La nozione è più importante quando $\rho$ è irrazionale.

## L'esempio di Denjoy

Il secondo caso può accadere? Denjoy rispose di sì, con una costruzione che gonfia un'orbita di una rotazione. Fissa un numero irrazionale $\alpha$ e numeri positivi $\ell_n$, $n \in \mathbb{Z}$, con $L = \sum_n \ell_n < 1$. Taglia la circonferenza in ogni punto $n\alpha$ dell'orbita di $0$ e inserisci lì un arco $I_n$ di lunghezza $\ell_n$. Poi restringi il resto del fattore $1 - L$, fuori dai nuovi archi, per ottenere di nuovo una circonferenza di lunghezza $1$. La rotazione, che manda $n\alpha$ in $(n + 1)\alpha$, dà allora un'applicazione che manda ogni $I_n$ in $I_{n+1}$.

::: proposition prop:rotn-denjoy-example (Esempio di Denjoy)
Per ogni $\alpha$ irrazionale esiste un omeomorfismo $f$ della circonferenza con $\rho(f) = \alpha$ che ha un intervallo errante. Il suo insieme $\Omega$ è un insieme di Cantor. Se $\ell_{n+1}/\ell_n \to 1$ per $|n| \to \infty$, possiamo scegliere come $f$ un diffeomorfismo di classe $C^1$.
:::

::: proof
Per $\theta \in [0, 1)$ sia
$$ g(\theta) = (1 - L) \theta + \sum \{ \ell_n : 0 \le \{ n\alpha \} < \theta \} , $$
dove $\{ \cdot \}$ è la parte frazionaria. La funzione $g$ cresce strettamente, e salta di $\ell_n$ in $\theta = \{ n\alpha \}$, da $g(\theta^-)$ al valore $g(\theta^-) + \ell_n$ preso da destra. Sia $I_n$ l'intervallo aperto tra questi due valori. Gli archi $I_n$ sono disgiunti, e la loro lunghezza totale è $L$. Definisci $f$ sulla chiusura $C$ dell'immagine di $g$ ponendo $f(g(\theta)) = g(\theta + \alpha)$, con $\theta$ e $\theta + \alpha$ modulo $1$, e su ogni $I_n$ come l'applicazione affine crescente su $I_{n+1}$. L'applicazione $f$ è crescente e suriettiva, quindi è un omeomorfismo della circonferenza. Ogni $I_n$ è un intervallo errante, poiché $f^k(I_n) = I_{n+k}$.

L'applicazione $\theta \mapsto g(\theta)$ ha come inversa un'applicazione $h$ continua non decrescente, costante su ogni $\overline{I_n}$, e $h \circ f = R_\alpha \circ h$. Quindi $\rho(f) = \rho(R_\alpha) = \alpha$, per il ragionamento della @prop:rotn-conjugacy per un'applicazione di grado $1$ che è solo monotona (@exr:rotn-semiconjugate-rho). L'insieme $\Omega$ è il complementare dell'unione degli $I_n$, che non ha punti interni poiché l'orbita di $0$ rispetto a $R_\alpha$ è densa. Per la versione di classe $C^1$, sostituisci le applicazioni affini sugli $I_n$ con diffeomorfismi la cui derivata è $1$ nei due estremi e vicina a $\ell_{n+1}/\ell_n$ all'interno. La condizione $\ell_{n+1}/\ell_n \to 1$ rende la derivata continua nei punti di $\Omega$. Omettiamo i dettagli, che sono in [@denjoy1932].
:::

Le lunghezze $\ell_n = c/((|n| + 2)(|n| + 3))$ soddisfano la condizione, per un $c > 0$ abbastanza piccolo. La @fig:rotn-denjoy mostra la costruzione per il rapporto aureo $\alpha = (\sqrt5 - 1)/2$, e la @fig:rotn-semiconjugacy mostra la semiconiugazione $h$, una funzione con un gradino piatto sopra ogni arco inserito, come la funzione di Cantor (@prop:bv-cantor-function).

::: figure fig:rotn-denjoy {fig=n10-rotn-denjoy panels=2 width=1.0}
La costruzione di Denjoy per $\alpha = (\sqrt5 - 1)/2$, con $\ell_n = c/((|n| + 2)(|n| + 3))$ e $c = \frac35$, così che $L = \frac12$. (a) Gli archi $I_n$ per $|n| \le 8$, disegnati sulla circonferenza come archi spessi, quelli con $|n| \le 4$ indicati con $n$; l'applicazione manda $I_n$ in $I_{n+1}$. (b) Il grafico dell'applicazione $f$ su $[0, 1)$, affine con pendenza $\ell_{n+1}/\ell_n$ sopra ogni $I_n$, per gli archi con $|n| \le 40$.
:::

::: figure fig:rotn-semiconjugacy {fig=n10-rotn-semiconjugacy panels=1 width=0.6}
La semiconiugazione $h$ dell'esempio di Denjoy della @fig:rotn-denjoy, con $h \circ f = R_\alpha \circ h$. È costante su ogni intervallo errante $I_n$, al valore $\{ n\alpha \}$, e cresce solo sull'insieme di Cantor $\Omega$. I gradini sono disegnati per $|n| \le 40$; coprono $\frac12 - \frac{2c}{43} = 0.47$ della lunghezza di $[0, 1]$.
:::

L'esempio di Denjoy non si può rendere molto più liscio. La @sec:rotn-denjoy mostra che un diffeomorfismo di classe $C^2$ con numero di rotazione irrazionale non ha intervalli erranti.

::: check chk:rotn-irrational
1. Un omeomorfismo della circonferenza con $\rho = \sqrt2 - 1$ può avere un punto $x$ tale che $f^5(x) = x$?
2. Sia $f$ coniugata alla rotazione $R_\rho$ con $\rho$ irrazionale. Perché ogni orbita di $f$ è densa?
3. Nell'esempio di Denjoy, quanto vale $\omega(x)$ per un punto $x$ di $I_0$?
:::
