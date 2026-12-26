---
title: Soluzioni
source: content/N10-dynamical-systems/08-symbolic-dynamics/solutions.md
source_hash: "44a77cb7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:symb-sequences
1. Le successioni differiscono nelle posizioni $2$ e $3$, quindi $d(s, t) = \frac14 + \frac18 = \frac38$.
2. Il raggio $\frac14$ è $2^{-(3-1)}$, quindi per la @prop:symb-cylinders la palla è contenuta nel cilindro $[101]$.
3. L'insieme è $[00] \cup [11]$, unione di due cilindri, quindi è aperto. Il suo complementare $[01] \cup [10]$ è anch'esso aperto, quindi l'insieme è anche chiuso.
:::

::: answer chk:symb-shift
1. Gli otto punti sono $\overline{w}$ per le parole $w$ di lunghezza $3$. Le orbite sono $\{ \overline{0} \}$, $\{ \overline{1} \}$, $\{ \overline{001}, \overline{010}, \overline{100} \}$ e $\{ \overline{011}, \overline{110}, \overline{101} \}$.
2. Le controimmagini sono $0\overline{0} = \overline{0}$, $1\overline{0}$ e $2\overline{0}$.
3. La successione inizia con $0\,1\,0\,0\,0\,1\,1\,0\,1\,1 \ldots$, con le posizioni contate da $0$. Il primo $11$ inizia alla posizione $5$, dentro le parole $01\, 10$, quindi $k = 5$.
:::

::: answer chk:symb-sft
1. La matrice è $J - I$, con $0$ sulla diagonale e $1$ altrove. $\operatorname{tr}(J - I) = 0$, quindi non ci sono punti fissi.
2. $\operatorname{tr} B^3 = 4$ e i punti sono $\overline{0}$, $\overline{012}$, $\overline{120}$ e $\overline{201}$.
3. L'insieme non è chiuso: i punti $0^k 1 1 \overline{0}$ ci stanno e convergono a $\overline{0}$, che invece non ci sta. Lo shift non manda nemmeno l'insieme in se stesso, poiché $\sigma(1 1 \overline{0}) = 1 \overline{0}$.
:::

::: answer chk:symb-perron
1. Gli autovalori sono $2$ e $0$, quindi $\lambda = 2$. Ogni parola è ammessa, e $W_n = 2^n$.
2. No. Il simbolo $0$ può seguire $0$, e $1$ può seguire $0$ e $1$, ma $0$ non segue mai $1$. Quindi $\Sigma_A$ è composto da $\overline{0}$ e i punti $0^k \overline{1}$ per $k \ge 0$. Nessun punto di $[1]$ viene mai mandato in $[0]$, e $A$ è riducibile.
3. $W_{21} \approx \varphi \cdot 17711 = 28657.0$, e infatti $W_{21} = F_{23} = 28657$.
:::

::: answer chk:symb-logistic
1. $1 - 4/\mu = \frac19$, quindi $a = (1 - \frac13)/2 = \frac13$ e $1 - a = \frac23$.
2. L'itinerario $\overline{0}$ appartiene al punto fisso $0$ e $\overline{1}$ al punto fisso $1 - 1/\mu$ in $I_1$.
3. Per la coniugazione e il @thm:symb-shift ci sono $2^4 = 16$ punti tali che $f^4(x) = x$. Di questi, $2^2 = 4$ soddisfano $f^2(x) = x$, quindi $12$ hanno periodo minimo $4$.
:::

::: answer chk:symb-markov
1. $\pi(\overline{01}) = 0.0101\ldots$ in base due, cioè $\frac13$. Allora $D(\frac13) = \frac23 = 0.1010\ldots = \pi(\overline{10})$.
2. No. L'applicazione a tenda non è monotona su $[\frac13, 1]$, che contiene il vertice $\frac12$, e $T(\frac13) = \frac23$ non è uno dei punti.
3. $M^2$ ha la diagonale $2, 1, 2$, quindi $\operatorname{tr} M^2 = 5$. I cammini chiusi danno i codici $\overline{1}$ per il punto $0$, $\overline{13}$ e $\overline{31}$ per l'orbita $\{ \frac25, \frac45 \}$, e $\overline{23}$ e $\overline{32}$, che codificano tutti e due il punto $\frac23$. Quindi i cinque codici nominano i quattro punti con $T^2(x) = x$.
:::

::: answer chk:symb-zeta
1. $\Sigma_A$ ha i due punti $\overline{01}$ e $\overline{10}$, quindi $N_n = 0$ per $n$ dispari e $N_n = 2$ per $n$ pari. La definizione dà $\exp(\sum_k t^{2k}/k) = 1/(1 - t^2)$, e $\det(I - tA) = 1 - t^2$.
2. Qui $N_n = 3^n$, quindi $N_1 = 3$ e $N_2 = 9$, e ci sono $9 - 3 = 6$ punti di periodo minimo $2$.
3. I coefficienti sono $1, 1, 1$. Lo shift di $B$ ha un punto fisso $\overline{0}$ e nessuna orbita di lunghezza $2$, poiché $N_2 = 1$. Quindi le uniche somme di lunghezze di orbita sono quella vuota per $t^0$, $\overline{0}$ per $t^1$ e $\overline{0}$ due volte per $t^2$.
:::

## Esercizi

::: solution exr:symb-distance
1. $s = 0101\ldots$ e $t$ differiscono nelle posizioni dispari, quindi $d(s, t) = \frac12 + \frac18 + \cdots = \frac23$. Le successioni $t$ e $r$ differiscono in ogni posizione $i \ge 1$, quindi $d(t, r) = 1$. Le successioni $s$ e $r$ differiscono nelle posizioni pari $i \ge 2$, quindi $d(s, r) = \frac14 + \frac1{16} + \cdots = \frac13$. La disuguaglianza triangolare $d(t, r) \le d(t, s) + d(s, r)$ vale con uguaglianza, mentre le altre due sono strette.
2. $r$ e $s$ coincidono nelle posizioni $0$ e $1$ e differiscono nella posizione $2$, quindi $n = 2$. La prima differenza nella posizione $2$ dà $\frac14 \le d(s, r) \le \frac12$, e $\frac13$ è compreso tra questi valori.
3. L'applicazione $\beta$ è una biiezione, con l'inversa che legge le cifre binarie a coppie. Se $s$ e $t$ coincidono nei primi $n$ simboli, allora $\beta(s)$ e $\beta(t)$ coincidono nei primi $2n$ simboli, e viceversa la coincidenza in $2n$ simboli implica quella in $n$. Per la @prop:symb-cylinders $\beta$ e $\beta^{-1}$ sono continue.
:::

::: solution exr:symb-period-three
1. I punti sono le otto successioni $\overline{w}$ con $w$ di lunghezza $3$, nelle quattro orbite del @chk:symb-shift.
2. $\pi(\overline{0}) = 0$ e $\pi(\overline{1}) = 0.111\ldots = 1 \equiv 0$. Gli altri danno $\pi(\overline{001}) = \frac17$, $\pi(\overline{010}) = \frac27$, $\pi(\overline{100}) = \frac47$, $\pi(\overline{011}) = \frac37$, $\pi(\overline{110}) = \frac67$ e $\pi(\overline{101}) = \frac57$. Questi sono i $2^3 - 1 = 7$ punti $\frac{k}{7}$ della @prop:orb-doubling-periodic. Sono solo sette, perché i due punti fissi dello shift vanno tutti e due in $0$.
3. $\Sigma_3$ ha $27$ punti con $\sigma^3(s) = s$, e $3$ di questi sono fissi. Quindi $24$ punti hanno periodo minimo $3$, in $8$ orbite.
:::

::: solution exr:symb-golden-trace
1. $A^2 = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$, $A^4 = \begin{bmatrix} 5 & 3 \\ 3 & 2 \end{bmatrix}$ e $A^5 = \begin{bmatrix} 8 & 5 \\ 5 & 3 \end{bmatrix}$, quindi $\operatorname{tr} A^5 = 11$.
2. I punti sono $\overline{w}$ per le parole cicliche $w$ di lunghezza $5$ senza due $1$ contigui. Sono $00000$; le cinque parole con un $1$, da $10000$ a $00001$; e le cinque parole con due $1$, $10100$, $01010$, $00101$, $10010$ e $01001$. Tre $1$ non stanno su un ciclo di lunghezza $5$ senza che due siano adiacenti.
3. $A$ ha autovalori $\varphi$ e $-1/\varphi$, e la traccia di $A^n$ è la somma delle loro potenze $n$-esime. Per $n = 5$, $\varphi^5 = 11.0902$ e $(-1/\varphi)^5 = -0.0902$.
:::

::: solution exr:symb-prime-six
1. Con $N_d = 2^d$, $P_6 = N_6 - N_3 - N_2 + N_1 = 64 - 8 - 4 + 2 = 54$, in $54/6 = 9$ orbite.
2. Con $N_d = \operatorname{tr} A^d$, i numeri di Lucas $1, 3, 4, \ldots, 18$, $P_6 = 18 - 4 - 3 + 1 = 12$, in $2$ orbite. Sono le orbite di $\overline{000001}$ e $\overline{000101}$, le parole cicliche di lunghezza $6$ senza $11$ che non sono ripetizioni.
3. Ogni orbita di periodo minimo $n$ ha $n$ punti, quindi il numero di orbite è $P_n / n$, e l'@eq:orb-divisor-sum dà la formula. Un'orbita $\{ \overline{w}, \overline{\sigma w}, \ldots \}$ è l'insieme delle rotazioni della parola $w$, una collana. Il periodo minimo è $n$ se e solo se $w$ non è una ripetizione di una parola più corta.
:::

::: solution exr:symb-not-mixing
1. Il grafo ha gli archi $0 \to 1$, $1 \to 0$, $0 \to 2$ e $2 \to 0$. Ogni vertice raggiunge ogni altro attraverso $0$, quindi $A$ è irriducibile. Ogni arco unisce $0$ a $\{ 1, 2 \}$, quindi i cammini passano ogni volta da $0$ a $\{ 1, 2 \}$ o viceversa. Un cammino di lunghezza dispari da $0$ termina in $\{ 1, 2 \}$, quindi $(A^n)_{00} = 0$ per $n$ dispari, e nessuna potenza di $A$ è positiva.
2. I cammini chiusi hanno lunghezza pari per la parte 1. $A^2$ ha i blocchi $2$ e $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, quindi $A^{2k}$ ha i blocchi $2^k$ e $2^{k-1} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, con traccia $2^k + 2^k = 2^{k+1}$.
3. La transitività segue dal @thm:symb-transitive. In ogni punto di $\Sigma_A$ il simbolo $0$ occupa o tutte le posizioni pari o tutte le posizioni dispari. Sia $U = V = [0] \cap \Sigma_A$. Se $s \in U$, allora $\sigma^n(s)$ inizia con $1$ o $2$ per $n$ dispari, quindi $\sigma^n(U) \cap V = \emptyset$.
4. Un punto di $\Sigma_A \cap [0]$ è $0\, a_1\, 0\, a_2\, 0 \ldots$ con $a_k \in \{ 1, 2 \}$, e $\sigma^2$ lo manda in $0\, a_2\, 0\, a_3 \ldots$. L'applicazione $s \mapsto a_1 a_2 \ldots$, con $1, 2$ rinominati $0, 1$, è un omeomorfismo su $\Sigma_2$ che trasforma $\sigma^2$ in $\sigma$.
:::

::: solution exr:symb-golden-entropy
1. Una parola ammessa di lunghezza $n + 2$ termina con $0$ oppure con $01$. Nel primo caso il resto è una qualsiasi parola ammessa di lunghezza $n + 1$, nel secondo una qualsiasi parola ammessa di lunghezza $n$. Quindi $W_{n+2} = W_{n+1} + W_n$, e con $W_1 = 2 = F_3$ e $W_2 = 3 = F_4$ segue $W_n = F_{n+2}$.
2. Per la formula di Binet $F_{n+2} = (\varphi^{n+2} - (-1/\varphi)^{n+2})/\sqrt5$, quindi $\log W_n = (n + 2) \log \varphi - \log \sqrt5 + o(1)$, e $\frac1n \log W_n \to \log \varphi = 0.4812$.
3. Le parole vietate sono $11$ e $101$. Prendi come simboli le parole ammesse $00$, $01$, $10$ di lunghezza $2$, con transizione $ab \to bc$ ammessa quando $abc$ è ammessa. Allora $00 \to 00$, $00 \to 01$, $01 \to 10$ e $10 \to 00$, che è la matrice $B$ dell'@eq:symb-matrix-b. Quindi il tasso di crescita è $1.4656$, la radice reale di $t^3 - t^2 - 1$.
:::

::: solution exr:symb-tent-third
1. Un punto di $[0, 1]$ resta in $[0, 1]$ dopo un passo di $T_3$ se e solo se appartiene a $I_0 \cup I_1$. Su $I_0$ l'applicazione è $x \mapsto 3x$, mentre su $I_1$ è $x \mapsto 1 - (3x - 2)$. Tutte e due spostano le cifre ternarie di $x$ di una posizione verso sinistra, e la seconda scambia anche le cifre $0$ e $2$. Quindi l'orbita resta in $[0, 1]$ se e solo se nessuna cifra ternaria è $1$, cioè quando $x \in C$.
2. $\frac13 \in I_0$, $T_3(\frac13) = 1 \in I_1$ e $T_3(1) = 0$, che è fisso: l'itinerario è $01\overline{0}$. $\frac14 \in I_0$ e $T_3(\frac14) = \frac34$, un punto fisso in $I_1$: gli itinerari sono $0\overline{1}$ e $\overline{1}$.
3. La dimostrazione del @thm:symb-logistic funziona con $c = 3$: i rami inversi $y \mapsto y/3$ e $y \mapsto 1 - y/3$ contraggono del fattore $\frac13$, quindi gli intervalli delle parole di lunghezza $n$ hanno lunghezza $3^{-n}$. Il punto con $\overline{01}$ soddisfa $x \in I_0$ e $3 - 9x = x$, quindi $x = \frac{3}{10}$, con orbita $\{ \frac{3}{10}, \frac{9}{10} \}$.
:::

::: solution exr:symb-tent-markov
1. Siano $J_1 = [0, \frac13]$, $J_2 = [\frac13, \frac12]$, $J_3 = [\frac12, \frac23]$ e $J_4 = [\frac23, 1]$. L'applicazione a tenda è monotona su ciascuno di questi intervalli e trasforma $0, \frac13, \frac12, \frac23, 1$ in $0, \frac23, 1, \frac23, 0$. Quindi $T(J_1) = T(J_4) = J_1 \cup J_2 \cup J_3$ e $T(J_2) = T(J_3) = J_4$, e
$$ M = \begin{bmatrix} 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 \\ 1 & 1 & 1 & 0 \end{bmatrix} . $$
2. Con $\ell = (\frac13, \frac16, \frac16, \frac13)$, $M \ell = (\frac23, \frac13, \frac13, \frac23) = 2 \ell$.
3. Il polinomio caratteristico è $t^2 (t - 2)(t + 1)$, quindi $\operatorname{tr} M^n = 2^n + (-1)^n$: $1, 5, 7$ contro $2, 4, 8$. Il punto fisso $0$ ha l'unico codice $\overline{1}$, e i punti dei cicli $\{ \frac25, \frac45 \}$, $\{ \frac29, \frac49, \frac89 \}$ e $\{ \frac27, \frac47, \frac67 \}$ hanno ciascuno un solo codice, come $\overline{24}$, $\overline{124}$ e $\overline{134}$. Il punto fisso $\frac23$ appartiene a $J_3$ e $J_4$, con $M_{33} = M_{44} = 0$. I suoi codici sono $\overline{34}$ e $\overline{43}$, contati due volte per $n$ pari e mai per $n$ dispari.
:::

::: solution exr:symb-invariants
1. Se $\sigma^n(s) = s$, allora $\sigma^n(h(s)) = h(\sigma^n(s)) = h(s)$, e lo stesso vale per $h^{-1}$. Quindi $h$ è una biiezione tra i due insiemi di punti con $\sigma^n = \mathrm{id}$, e il @thm:symb-trace dà $\operatorname{tr} A^n = \operatorname{tr} A'^n$.
2. Il numero di punti fissi è $2$, $1$ e $1$, e il numero di punti di periodo $2$ è $4$, $3$ e $\operatorname{tr} B^2 = 1$. Quindi i tre shift non sono coniugati a due a due.
3. $\operatorname{tr} (A^{\mathsf T})^n = \operatorname{tr} (A^n)^{\mathsf T} = \operatorname{tr} A^n$. Una successione bilatera $s$ appartiene a $\Sigma_A$ quando $A_{s_i s_{i+1}} = 1$ per ogni $i$. Per $t = R(s)$ questo si scrive $(A^{\mathsf T})_{t_{i} t_{i+1}} = A_{s_{-i-1} s_{-i}} = 1$, quindi $R$ manda $\Sigma_A$ su $\Sigma_{A^{\mathsf T}}$, e $R^{-1} = R$. Infine $(R \sigma s)_i = s_{1-i} = (R s)_{i-1} = (\sigma^{-1} R s)_i$, quindi $R \circ \sigma = \sigma^{-1} \circ R$.
:::

::: solution exr:symb-zeta-golden
1. $1/(1 - t - t^2) = 1 + t + 2t^2 + 3t^3 + 5t^4 + 8t^5 + 13t^6 + \cdots$. Le tracce $1, 3, 4, 7, 11, 18$ danno il numero di orbite $O_1 = O_2 = O_3 = O_4 = 1$ e $O_5 = O_6 = 2$. Il prodotto $(1 - t)^{-1} (1 - t^2)^{-1} (1 - t^3)^{-1} (1 - t^4)^{-1} (1 - t^5)^{-2} (1 - t^6)^{-2}$ ha gli stessi coefficienti fino a $t^6$. Per esempio, $t^4$ viene da $4 = 1{+}1{+}1{+}1 = 1{+}1{+}2 = 2{+}2 = 1{+}3 = 4$, cinque modi.
2. $\frac{d}{dt} \log \zeta(t) = \frac{1 + 2t}{1 - t - t^2} = 1 + 3t + 4t^2 + 7t^3 + 11t^4 + \cdots$, e il coefficiente di $t^{n-1}$ è $\operatorname{tr} A^n$.
3. La derivata logaritmica è $\frac{2 + 2t}{1 - 2t - t^2} = 2 + 6t + \cdots$, quindi $N_1 = 2$ e $N_2 = 6$. L'applicazione ha $2$ punti fissi e $4$ punti di periodo minimo $2$.
:::

::: solution exr:symb-count-compute
1. Per la matrice dell'@exr:symb-not-mixing, $W_n = 3, 4, 6, 8, 12, 16, \ldots$ e $N_n = 0, 4, 0, 8, 0, 16, \ldots$. Per $C$, $W_n = 4, 7, 13, 24, 44, 81, 149, 274, 504, 927, 1705, 3136$ e $N_n = 1, 3, 7, 11, 21, 39, 71, 131, 241, 443, 815, 1499$. `Search` dà gli stessi numeri.
2. $W_{12}/W_{11} = 1.8393$. Qui $\det(tI - C) = t (t^3 - t^2 - t - 1)$, la cui radice maggiore è $1.8393$. La matrice $C$ codifica le successioni senza $111$, con le parole $00, 01, 10, 11$ come simboli.
3. $\det(I - tC) = 1 - t - t^2 - t^3$ e i coefficienti della sua inversa sono $1, 1, 2, 4, 7, 13, 24, 44, 81$, gli stessi di $\exp(\sum N_n t^n/n)$ in aritmetica esatta.
:::

::: solution exr:symb-lean
```lean
import Mathlib.LinearAlgebra.Matrix.Trace
import Mathlib.LinearAlgebra.Matrix.Notation

def goldenMean : Matrix (Fin 2) (Fin 2) ℕ := !![1, 1; 1, 0]

theorem goldenMean_trace_pow_five : Matrix.trace (goldenMean ^ 5) = 11 := by
  rw [show (5 : ℕ) = 0 + 1 + 1 + 1 + 1 + 1 from rfl]
  simp only [pow_succ, pow_zero, one_mul]
  simp [goldenMean, Matrix.trace_fin_two]
```

Le prime due righe scrivono la quinta potenza come prodotto di cinque copie della matrice. Poi `simp` moltiplica le matrici $2 \times 2$ della notazione `!![...]` elemento per elemento e aggiunge la diagonale con `Matrix.trace_fin_two`. Il file è stato verificato con Mathlib.
:::

::: solution exr:symb-shift-proof
1. Se $s \in [w_0 \ldots w_{n-1}]$, allora $\sigma(s)$ inizia con $w_1 \ldots w_{n-1}$. Viceversa, un punto $t$ di $[w_1 \ldots w_{n-1}]$ è $\sigma(w_0 t)$, e $w_0 t \in [w_0 \ldots w_{n-1}]$. Per $n = 1$ ogni $t$ è $\sigma(w_0 t)$. Le controimmagini di $s$ sono le successioni $j s$, una per ogni simbolo $j$.
2. Ogni aperto è unione di cilindri per la @prop:symb-cylinders, e ogni cilindro viene mandato su un cilindro o su $\Sigma_N$, che sono aperti.
3. $\sigma^n(s)$ e $\sigma^n(t)$ differiscono nella posizione $0$, quindi $d(\sigma^n(s), \sigma^n(t)) \ge 1$.
4. Per lo shift a due lati, siano $s$ e $t$ diverse nella posizione $n \in \mathbb{Z}$. Allora $\sigma^n(s)$ e $\sigma^n(t)$ differiscono nella posizione $0$ e la loro distanza è almeno $1$. Per lo shift a un lato, prendi $s = \overline{0}$ e $t = 0^m 1 \overline{0}$ con $m \ge 1$. Le distanze $d(\sigma^n(s), \sigma^n(t))$ valgono $2^{n - m} \le 1$ per $n \le m$, e $0$ dopo. Quindi nessuna costante maggiore di $1$ va bene per tutte le coppie.
:::

::: solution exr:symb-edge-shift
1. Gli archi sono i simboli, e $A_{ef} = 1$ se e solo se l'arco $e$ termina nel vertice in cui inizia $f$. Allora le successioni di $\Sigma_A$ sono i cammini di archi.
2. Un punto con $\sigma^n(s) = s$ è un cammino chiuso di $n$ archi, e $(M^n)_{ii}$ conta i cammini chiusi di $n$ archi in $i$, contando separatamente gli archi paralleli. La somma è $\operatorname{tr} M^n$.
3. Per la parte 2 e il @thm:symb-trace, $\operatorname{tr} A^n = \operatorname{tr} M^n$ per ogni $n$. Quindi $\det(I - tA) = 1/\zeta(t)$ per l'@eq:symb-zeta-det. La dimostrazione del @thm:symb-zeta usa solo le tracce delle potenze, quindi dà anche $\det(I - tM) = 1/\zeta(t)$ per la matrice $M$ a interi non negativi. Le due uguaglianze valgono tra serie di potenze, e i due determinanti sono polinomi, quindi coincidono.
4. Siano $a, b$ i due cappi in $1$, $c$ l'arco $1 \to 2$, $d$ l'arco $2 \to 1$ ed $e$ il cappio in $2$. Gli archi che possono seguire $a$, $b$ o $d$ sono $a, b, c$, e quelli che possono seguire $c$ o $e$ sono $d, e$. Quindi
$$ A = \begin{bmatrix} 1 & 1 & 1 & 0 & 0 \\ 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 \\ 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 \end{bmatrix} , $$
e $\operatorname{tr} A^n = \operatorname{tr} M^n = \lambda^n + \lambda^{-n}$ con $\lambda = \varphi^2$.
:::

::: solution exr:symb-transitive-proof
1. La riga $i$ contiene un $1$, quindi qualche $j$ può seguire $i$; la riga $j$ contiene un $1$, e così via. Questo dà un punto di $\Sigma_A$ che inizia con $i$.
2. Gli insiemi $U$ e $V$ sono aperti e non vuoti per la parte 1. Se $s \in U$ e $\sigma^n(s) \in V$, allora $s_0 s_1 \ldots s_n$ è un cammino da $i$ a $j$. Quindi esiste un cammino da ogni vertice a ogni vertice, e $A$ è irriducibile.
3. Usa la definizione di mescolante per $[i] \cap \Sigma_A$ e $[j] \cap \Sigma_A$: esiste un cammino di ogni lunghezza $n \ge n_{ij}$ da $i$ a $j$, quindi $(A^n)_{ij} > 0$. Con $m = \max_{i,j} n_{ij}$ vale $A^m > 0$.
4. Il simbolo $1$ non può essere seguito da niente, quindi $\Sigma_A = \{ \overline{0} \}$. Uno spazio con un solo punto ha come unico aperto non vuoto $\Sigma_A$, e lo shift è mescolante. La matrice non è irriducibile, poiché non esiste un cammino da $1$ a $0$. La parte 1 non vale: $[1] \cap \Sigma_A$ è vuoto, quindi la parte 2 non si può usare per $j = 1$.
:::

::: solution exr:symb-logistic-proof
1. $a = (1 - \sqrt{1 - 4/4.1})/2 = 0.4219$, e $|f'(a)| = \sqrt{4.1^2 - 4 \cdot 4.1} = \sqrt{0.41} = 0.640$. Quindi $|f'| < 1$ vicino agli estremi interni $a$ e $1 - a$.
2. Ogni intervallo $I_w$ con $w$ di lunghezza $2$ è $g_{w_0}(g_{w_1}([0, 1]))$. Il calcolo di $|f'(x) f'(f(x))|$ in 20 001 punti $x = g_{w_0}(g_{w_1}(y))$, con $y$ equidistanti in $[0, 1]$, dà il minimo $1.733$ sui quattro intervalli. La griglia è abbastanza fitta, rispetto alla grandezza di $(f^2)''$, perché il minimo sugli intervalli interi resti sopra $1.7$.
3. Sia $w$ di lunghezza $n$ e siano $x, y \in I_w$. Per $k \le n - 2$ i punti $f^k(x)$ e $f^k(y)$ stanno in uno stesso intervallo di $\Lambda_2$, quindi $|(f^2)'| \ge 1.7$ lungo le due orbite in questi passi. Per la regola della catena vale $|(f^{n-1})'| \ge 0.64 \cdot 1.7^{(n-2)/2}$ su $I_w$, con il fattore $0.64$ per l'eventuale passo che avanza. Il teorema di Lagrange dà $|I_w| \le C \cdot 1.7^{-n/2}$ con $C = a \cdot 1.7 / 0.64$.
4. La dimostrazione del @thm:symb-logistic vale con la stima della parte 3 al posto dell'@eq:symb-length: gli intervalli annidati si riducono a punti, $S$ è un omeomorfismo e $\Lambda$ non contiene nessun intervallo.
:::

::: solution exr:symb-morse-source
1. Morse e Hedlund tagliano la superficie in pezzi e registrano i pezzi, o i lati, che una geodetica attraversa uno dopo l'altro. Seguire la geodetica fino all'attraversamento successivo è lo shift della successione.
2. Una successione è ricorrente quando ogni suo blocco ricompare a distanza limitata. La successione di Morse è ricorrente e non periodica. La chiusura della sua orbita non è $\Sigma_2$: la successione è costruita con i blocchi $01$ e $10$ e non contiene il blocco $000$, quindi l'aperto $[000]$ non incontra la chiusura dell'orbita.
3. Il teorema dice che una successione con al più $n$ blocchi distinti di lunghezza $n$, per qualche $n$, è definitivamente periodica. Quindi una successione che non è definitivamente periodica ha almeno $n + 1$ blocchi di lunghezza $n$ per ogni $n$. I conti $W_n$ di un sottoshift di tipo finito con matrice irriducibile e $\lambda > 1$ crescono come $\lambda^n$, molto più in fretta di $n + 1$.
:::

::: solution exr:symb-bowen-source
1. Bowen e Lanford trattano le restrizioni dello shift a sottoinsiemi chiusi invarianti e dimostrano che $\zeta = 1/\det(I - tA)$ per un sottoshift di tipo finito con matrice $A$.
2. Il loro ragionamento conta. Mostrano che le funzioni zeta dei sottoshift assumono un numero non numerabile di valori, mentre le funzioni razionali a coefficienti razionali sono solo un'infinità numerabile. Quindi alcuni sottoshift hanno funzioni zeta non razionali.
3. Per il teorema di Cayley-Hamilton $A^N = c_1 A^{N-1} + \cdots + c_N I$, dove $\det(tI - A) = t^N - c_1 t^{N-1} - \cdots - c_N$. Moltiplica per $A^{n-N}$ e prendi le tracce: $N_n = c_1 N_{n-1} + \cdots + c_N N_{n-N}$ per $n > N$. Per $B$ questo dà $N_n = N_{n-1} + N_{n-3}$. Allora $q(t) \sum_n N_n t^{n-1}$ è un polinomio per $q(t) = 1 - c_1 t - \cdots - c_N t^N$. Quindi $\frac{d}{dt} \log \zeta$ è razionale. Per dire che $\zeta$ stessa è razionale serve di più, cioè gli autovalori della dimostrazione del @thm:symb-zeta.
:::
