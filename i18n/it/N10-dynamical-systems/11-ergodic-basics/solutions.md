---
title: Soluzioni
source: content/N10-dynamical-systems/11-ergodic-basics/solutions.md
source_hash: "170aa530"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:erg-averages
1. L'orbita percorre $0, \frac14, \frac12, \frac34$ con i valori $1, 0, -1, 0$. Quindi $A_n \varphi(0) = 1/n$ quando $n \equiv 1$ oppure $2 \pmod 4$, e $0$ altrimenti.
2. L'orbita tende a $0$ con tasso $S(x) \approx 3x^2$, quindi $\sum_k x_k$ converge a circa $2.128$, e $A_n = (\sum_{k<n} x_k)/n$.
3. $|\omega^n - 1| \le 2$ e $|\omega - 1| = |e^{\pi i k \alpha}| \, |e^{\pi i k \alpha} - e^{-\pi i k \alpha}| = 2|\sin \pi k\alpha|$.
:::

::: answer chk:erg-invariant-integrals
1. I funzionali $(1 - t)\varphi(0) + t\varphi(1)$, $t \in [0, 1]$. Se $\psi \ge 0$ si annulla fuori da $[c^2, c]$, con $0 < c < 1$, i supporti delle $\psi \circ f^k$ hanno in comune al più gli estremi. Quindi $J(\psi) = J(A_n \psi) \le \|\psi\|/n$, e $J$ vale $0$ su ogni funzione che si annulla vicino a $0$ e $1$.
2. Il ragionamento diagonale va bene per una quantità numerabile di funzioni; una quantità non numerabile di sottosuccessioni non si può mettere una dentro l'altra in questo modo.
3. No, in tutti e due i casi: $T(\frac12) = L(\frac12) = 1$, quindi $\frac12$ non è fisso.
:::

::: answer chk:erg-unique
1. Uno spazio di un punto ha solo $J(\varphi) = \varphi(p)$, quindi sì. Uno spazio di due punti ha $(1 - t)\varphi(p) + t\varphi(q)$ per ogni $t$, quindi no.
2. Solo per $\alpha$ intero, quando $R_\alpha$ è l'identità; altrimenti $\varphi(0) \ne \varphi(\alpha)$ per qualche $\varphi$.
3. Per il @thm:erg-unique-uniform, $\max_x A_n \varphi(x) \to J(\varphi) = 0$, e $A_n \varphi \ge 0$.
:::

::: answer chk:erg-weyl
1. I punti ordinati $0, \frac13, \frac23$ danno i massimi interni $\frac13, \frac13, \frac13$, quindi $D_3^* = \frac13$.
2. No. $e^{2\pi i k/n} \to 1$, quindi le medie nella condizione 3 tendono a $1$.
3. Se $x_{(i)} = x_{(i+1)}$, il conteggio salta di $2/N$ in quel punto, e i termini dell'@eq:erg-sorted in $i$ e in $i + 1$ tengono conto del salto.
:::

::: answer chk:erg-applications
1. $2^{10} = 1024$ ha cifra iniziale $1$, e $10 \log_{10} 2 = 3.0103$, quindi la parte frazionaria $0.0103$ sta in $[0, \log_{10} 2)$.
2. $3^n$ sì, poiché $\log_{10} 3$ è irrazionale ($3^q \ne 10^p$). $10^n$ no: la sua cifra iniziale è sempre $1$.
3. Le fibre che sono archi sono disgiunte, quindi per ogni $k \ge 1$ meno di $k + 1$ di questi archi sono più lunghi di $1/k$. Ogni arco è più lungo di qualche $1/k$.
:::

::: answer chk:erg-recurrence
1. Gli insiemi minimali sono $\{0\}$ e $\{1\}$, e i punti ricorrenti sono $0$ e $1$, poiché ogni altra orbita tende a $0$.
2. No. Se $M$ è minimale e $p \in M$ è isolato, l'orbita di $f(p)$ è densa in $M$, quindi incontra $p$, e $p$ è periodico. Allora l'orbita di $p$ è un sottoinsieme chiuso invariante, quindi coincide con $M$, che è finito. L'insieme dato è infinito.
3. Il ciclo repulsivo $\{0, \frac13, \frac23\}$ della @fig:erg-minimal è un insieme minimale di un omeomorfismo della circonferenza, e ha tre punti.
:::

## Esercizi

::: solution exr:erg-periodic-average
1. I primi $mp$ punti dell'orbita percorrono $m$ volte il ciclo, quindi la somma è $m p J_x(\varphi)$.
2. I valori lungo l'orbita $0, \frac13, \frac23$ sono $1, -\frac12, -\frac12$. Quindi $A_n = 1/n$ per $n \equiv 1 \pmod 3$, $\frac1{2n}$ per $n \equiv 2$ e $0$ per $n \equiv 0$.
:::

::: solution exr:erg-identity-integrals
1. Poiché $\varphi \circ \mathrm{id} = \varphi$, l'invarianza è automatica. Su un insieme finito un $J$ positivo con $J(1) = 1$ è $J(\varphi) = \sum_i t_i \varphi(i)$ con $t_i = J(\mathbf{1}_{\{i\}}) \ge 0$ e $\sum_i t_i = 1$.
2. Stesso motivo. L'identità è unicamente ergodica se e solo se $X$ ha un punto, poiché due punti $p \ne q$ danno i due integrali $\varphi(p)$ e $\varphi(q)$.
:::

::: solution exr:erg-n-sevenths
1. No. L'intervallo $[\frac1{14}, \frac2{14})$ non contiene punti, quindi la frequenza è $0$, non $\frac1{14}$.
2. I punti $0, \frac17, \ldots, \frac67$ compaiono $10$ volte ognuno. In $x_{(1)} = 0$ il primo termine dell'@eq:erg-sorted è $\frac1{70} - 0$, e in $x_{(10)} = 0$ è $\frac{10}{70} = \frac17$. Gli altri termini sono al più $\frac17$, quindi $D_{70}^* = \frac17$, come dà il codice. Per ogni $N$ gli archi fra punti distinti della successione hanno lunghezza $\frac17$ o maggiore, quindi $D_N^* \ge g_{\max}/2 \ge \frac1{14}$.
:::

::: solution exr:erg-benford-seven
1. Per la dimostrazione della @prop:erg-benford la cifra è $7$ quando $n \log_{10} 2 \bmod 1 \in [\log_{10} 7, \log_{10} 8)$, un intervallo di lunghezza $\log_{10} \frac87 = 0.05799$. Il conteggio $5797$ è $0.05797 \cdot 10^5$. Il più piccolo $n$ è $46$: $2^{46} = 70368744177664$, e $46 \log_{10} 2 = 13.8474$.
2. $2^n$ inizia con $77$ quando la parte frazionaria sta in $[\log_{10} 7.7, \log_{10} 7.8)$, quindi il limite è $\log_{10} \frac{78}{77} = 0.00560$.
:::

::: solution exr:erg-tent-average
1. $T(\frac15) = \frac25$, $T(\frac25) = \frac45$ e $T(\frac45) = \frac25$. Da $n = 2$ in poi l'orbita percorre il ciclo di periodo $2$, quindi le medie tendono a $\frac12 (\frac25 + \frac45) = \frac35$.
2. $L^k(h(y)) = h(T^k y)$ per la @prop:orb-tent-logistic, quindi le due somme coincidono termine per termine.
3. Il numero in virgola mobile più vicino a $0.3$ è $m/2^{54}$ con $m$ intero. I calcoli di $2y$ e di $2 - 2y$ sono esatti in virgola mobile e dimezzano il denominatore, quindi dopo $53$ passi il punto è un multiplo di $\frac12$, poi $1$, poi $0$. L'orbita resta nel punto fisso $0$, e le sue medie tendono a $0$. Questo è il @pit:erg-float-orbit nella sua forma peggiore.
:::

::: solution exr:erg-unique-not-minimal
1. Sia $\varphi \in C[0, 1]$. Per la continuità uniforme $|\varphi(x/2^k) - \varphi(0)| \le \sup_{|t| \le 2^{-k}} |\varphi(t) - \varphi(0)|$ per ogni $x$, e il secondo membro tende a $0$. Quindi $A_n \varphi \to \varphi(0)$ uniformemente, e il viceversa nel @thm:erg-unique-uniform dà l'unica ergodicità. L'insieme $\{0\}$ è chiuso e invariante, quindi $[0, 1]$ non è minimale.
2. $f(x) = x + c \sin^2 \pi x \bmod 1$ con $0 < c < 1/\pi$, in modo che $F' > 0$. Il suo unico punto fisso è $0$, e ogni orbita tende a $0$. Ogni orbita visita un arco chiuso $K \subset (0, 1)$ al più $C(K)$ volte, quindi ogni integrale invariante vale $0$ sulle funzioni con supporto in $K$, e $J(\varphi) = \varphi(0)$.
:::

::: solution exr:erg-logistic-invariance
1. La derivata di $\frac2\pi \arcsin \sqrt c$ è $\frac2\pi \cdot \frac1{\sqrt{1 - c}} \cdot \frac1{2\sqrt c} = \rho(c)$, e i due membri si annullano per $c = 0$.
2. $4x(1 - x) \le c$ se e solo se $x \le u$ oppure $x \ge 1 - u$, dove $u$ e $1 - u$ sono le radici di $4x^2 - 4x + c$. Per simmetria la massa della controimmagine è $\frac4\pi \arcsin \sqrt u$. Sia $\theta = \arcsin \sqrt u \le \frac\pi4$. Allora $\sin 2\theta = 2\sqrt{u(1 - u)} = \sqrt{L(u)} = \sqrt c$, quindi $2\theta = \arcsin \sqrt c$ e le masse coincidono. Per differenza, vale lo stesso per ogni intervallo $[a, b]$.
:::

::: solution exr:erg-doubling-many
1. Ogni orbita periodica ne dà uno per la @prop:erg-periodic-integral, e $D$ ha orbite periodiche di ogni periodo (@prop:orb-doubling-periodic).
2. Finché $D^k(x)$ sta in un blocco di zeri con almeno $j$ zeri ancora da leggere, $D^k(x) < 2^{-j}$ e $\cos 2\pi D^k(x)$ è vicino a $1$. Dentro un blocco di $01$ con $j$ coppie ancora da leggere, $D^k(x)$ dista al più $2^{-2j}$ da $\frac13$ o $\frac23$, dove il coseno vale $-\frac12$. Con $m_k = k!$ il $k$-esimo blocco ha almeno $k!$ cifre, e i blocchi precedenti hanno al più $2 \sum_{j<k} j! \le 4 (k-1)!$ in totale. Quindi il blocco che termina al tempo $n$ è almeno la frazione $k/(k + 4)$ delle prime $n$ cifre. Quindi le medie alla fine dei blocchi di zeri tendono a $1$, e alla fine degli altri blocchi a $-\frac12$. Poiché $-\frac12 \le \cos 2\pi D^k(x) \le 1$ per ogni $k$ tranne una frazione che tende a zero, questi sono il $\liminf$ e il $\limsup$.
:::

::: solution exr:erg-kac-two-state
1. Il primo ritorno richiede un passo con probabilità $1 - a$. Per $k \ge 2$ la catena deve andare al secondo stato, rimanervi $k - 2$ passi e tornare, con probabilità $a (1 - b)^{k-2} b$.
2. La media è $(1 - a) + a \sum_{k \ge 2} k (1 - b)^{k-2} b = (1 - a) + a(1 + 1/b) = 1 + a/b$. Poiché $q_1 = b/(a + b)$, questo è $(a + b)/b = 1/q_1$.
:::

::: solution exr:erg-sqrt-n
1. $\sqrt n - m \in [a, b)$ significa $(m + a)^2 \le n < (m + b)^2$. Questo intervallo ha lunghezza $2m(b - a) + b^2 - a^2$ e contiene questo numero di interi, a meno di $1$.
2. Per $M^2 \le N < (M + 1)^2$ i blocchi completi $m < M$ contribuiscono $(b - a) M^2 + O(M)$, e l'ultimo blocco al più $2M + 1$. La divisione per $N = M^2 + O(M)$ dà $b - a + O(1/M)$, uniformemente in $a, b$.
3. I valori con $\log n \bmod 1 \in [0, \frac12)$ sono gli $n$ in $[e^m, e^{m + 1/2})$. Per $N = \lfloor e^{m + 1/2} \rfloor$ la loro proporzione tende a $(e^{1/2} - 1)/(e^{1/2} - e^{-1/2}) = 0.62$, non $\frac12$.
:::

::: solution exr:erg-compute
1. Per il numero aureo vale $N D_N^* = 1.098, 2.078, 1.347, 2.908, 2.613$, e per $\sqrt2$ vale $1.289, 1.893, 1.908, 2.511, 2.821$. In tutti e due i casi la crescita è all'incirca come $\log N$, e $N D_N^* / \log N$ resta sotto $\frac12$ per il numero aureo. I due numeri hanno quozienti parziali limitati.
2. Le due tabelle coincidono, con i conteggi della @sec:erg-applications. La minima distanza per $4 \le n \le 10^5$ è $1.66 \times 10^{-6}$.
3. La somma semplice differisce da $10^6$ di $1.61 \times 10^{-4}$, mentre la somma compensata dà $10^6$ fino all'ultimo bit.
:::

::: solution exr:erg-lean
```lean
import Mathlib.Dynamics.BirkhoffSum.Basic

open Function

/-- At a fixed point the Birkhoff sum over `n` steps is `n • g x`. -/
theorem birkhoffSum_fixed {α M : Type*} [AddCommMonoid M] {f : α → α} {x : α}
    (h : IsFixedPt f x) (g : α → M) (n : ℕ) :
    birkhoffSum f g n x = n • g x := by
  induction n with
  | zero => simp
  | succ n ih => rw [birkhoffSum_succ_apply, ih, (h.iterate n).eq, succ_nsmul]

/-- The same statement from Mathlib. -/
example {α M : Type*} [AddCommMonoid M] {f : α → α} {x : α}
    (h : IsFixedPt f x) (g : α → M) (n : ℕ) :
    birkhoffSum f g n x = n • g x :=
  h.birkhoffSum_eq g n
```

Il passo usa che $x$ è un punto fisso di ogni iterata, `IsFixedPt.iterate`, quindi il nuovo termine `g (f^[n] x)` è `g x`. Questa è la parte 1 dell'@exr:erg-periodic-average con $p = 1$. Il file è stato verificato rispetto a Mathlib.
:::

::: solution exr:erg-krylov-limits
1. I polinomi sono densi in $C[0, 1]$ per il teorema di Weierstrass, e le medie di un polinomio convergono quando convergono quelle di ogni $x^m$. Scegli la sottosuccessione per $x^0, x^1, x^2, \ldots$ con il ragionamento diagonale; il resto della dimostrazione non cambia.
2. Se $A_{n_i} \varphi(x) \to c$, usa il @thm:erg-krylov-bogolyubov con $x_i = x$ e $n_i$. Un'altra sottosuccessione dà un integrale invariante $J$, e $J(\varphi) = c$.
3. Ogni punto limite della successione limitata $A_n \varphi(x)$ è il valore comune $J(\varphi)$, quindi la successione converge.
:::

::: solution exr:erg-strictly-ergodic
1. Questo è il @thm:erg-unique-uniform con il massimo scritto esplicitamente; ragiona per assurdo con il @thm:erg-krylov-bogolyubov.
2. Sia $x \in X$ e sia $U$ un aperto non vuoto. Scegli $\psi \ge 0$, non identicamente $0$, che si annulla fuori da $U$. Allora $A_n \psi(x) \to J(\psi) > 0$, quindi $f^k(x) \in U$ per qualche $k$. Ogni aperto incontra l'orbita.
3. Sia $\psi \ge 0$ con $\psi(x_0) = 2c > 0$ e $U = \{\psi > c\}$. Ogni orbita incontra $U$, quindi gli aperti $f^{-j}(U)$ coprono $X$ e per compattezza bastano $j \le N$. Allora $\sum_{j \le N} \psi \circ f^j \ge c$ e l'invarianza dà $(N + 1) J(\psi) \ge c$. Per $x \mapsto x/2$ le orbite di $x > 0$ evitano $(x, 1]$ e $J(\psi) = \psi(0) = 0$ quando $\psi$ si annulla in $0$.
:::

::: solution exr:erg-weyl-torus
1. La dimostrazione del @thm:erg-weyl si estende con i prodotti $e_k(x) e_l(y)$. Le loro combinazioni sono dense nelle funzioni continue di periodo $1$ in ogni variabile (@thm:sw-stone-weierstrass), e i rettangoli $[a, b) \times [c, d)$ stanno tra due funzioni continue.
2. La media di $e^{2\pi i n (k\alpha + l\beta)}$ per $n \le N$ tende a $0$ quando $k\alpha + l\beta \notin \mathbb{Z}$, per la somma geometrica, e vale $1$ altrimenti.
3. Se $k(\sqrt2 - 1) + l(\sqrt3 - 1) = m$, allora $k\sqrt2 + l\sqrt3$ è un intero. Il suo quadrato è $2k^2 + 3l^2 + 2kl\sqrt6$, quindi $kl = 0$, e allora $k = l = 0$ poiché $\sqrt2$ e $\sqrt3$ sono irrazionali. Quindi l'orbita è equidistribuita, ogni rettangolo contiene punti dell'orbita con indici grandi quanto si vuole, e $(0, 0) \in \omega((0, 0))$.
:::

::: solution exr:erg-recurrence-proofs
1. Ogni $Y_m$ è non vuoto, chiuso e invariante, quindi anche $M = \bigcap_m Y_m$ lo è, per la compattezza. Se $K \subsetneq M$ fosse non vuoto, chiuso e invariante, scegli $x \in M \setminus K$ e un $U_m$ con $x \in U_m$ e $U_m \cap K = \emptyset$. Allora $K \subseteq Y_{m-1}$ evita $U_m$, quindi $Y_m$ evita $U_m$ per costruzione, e questo contraddice $x \in M \subseteq Y_m$.
2. L'insieme $M \setminus \bigcup_{n \ge 0} f^{-n}(U)$ è chiuso e invariante, ed evita $U \cap M \ne \emptyset$. Per minimalità è vuoto. Quindi gli aperti $f^{-n}(U)$ coprono il compatto $M$, e ne basta un numero finito.
3. Usa la parte 2 per il punto $f^k(x) \in M$: qualche $f^{k + j}(x)$ con $0 \le j \le N$ appartiene a $U$.
:::

::: solution exr:erg-weyl-paper
1. Weyl approssima l'indicatrice di un intervallo dall'alto e dal basso con funzioni continue, e queste con polinomi trigonometrici, come nella dimostrazione del @thm:erg-weyl; (3) implica (1). I passaggi sono gli stessi, nel linguaggio degli integrali di Riemann.
2. Siano $u_n = e^{2\pi i k n^2 \alpha}$ e $1 \le H \le N$. Scrivi $\sum_{n \le N} u_n$ come media sugli spostamenti $u_{n + h}$, $0 \le h < H$; la disuguaglianza di Cauchy-Schwarz dà
$$ \Bigl| \frac1N \sum_{n \le N} u_n \Bigr|^2 \le \frac{C}{H} + \frac{C}{H} \sum_{h = 1}^{H} \Bigl| \frac1N \sum_{n \le N} u_{n + h} \overline{u_n} \Bigr| + \frac{CH}{N} . $$
Qui $u_{n + h} \overline{u_n} = e^{2\pi i k (2hn\alpha + h^2\alpha)}$, la cui media su $n$ è al più $1/(N |\sin 2\pi h k \alpha|)$. Fai tendere $N$ a $\infty$ con $H$ fisso, poi $H$ a $\infty$.
:::

::: solution exr:erg-birkhoff-paper
1. I moti ricorrenti di Birkhoff sono i punti uniformemente ricorrenti della parte 3 dell'@exr:erg-recurrence-proofs. Ognuno di questi punti sta in un insieme minimale, la chiusura della sua orbita. La @def:erg-recurrent chiede meno: solo che l'orbita ritorni vicino al punto di partenza, senza condizioni sugli intervalli di tempo fra i ritorni.
2. Birkhoff passa a sottoinsiemi chiusi invarianti più piccoli finché è possibile, e il processo si conclude perché c'è una base numerabile. La parte 1 organizza la stessa idea in un'unica successione, con gli indici della base. Il lemma di Zorn sostituisce la successione con un elemento massimale.
:::
