---
title: L'applicazione del gatto
source: content/N10-dynamical-systems/04-structural-stability/03-sst-cat-map.md
source_hash: "2e1149aa"
translator: agent
reviewed_by: ""
---

Un'applicazione con infiniti punti periodici, tutti iperbolici e densi, può essere comunque stabile. Il primo esempio è un'applicazione lineare del toro, che allunga in una direzione e accorcia nell'altra in ogni punto.

## Un'applicazione lineare del toro

Il toro $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ è il quadrato unitario con i lati opposti incollati (@fig:spq-torus). Una matrice $A$ a elementi interi manda $\mathbb{Z}^2$ in sé, quindi $A(x + m) = Ax + Am$ con $Am \in \mathbb{Z}^2$ per $m \in \mathbb{Z}^2$. Così $A$ induce un'applicazione del toro.

::: definition def:sst-cat-map (Automorfismo iperbolico del toro)
Sia $A$ una matrice $2 \times 2$ a elementi interi con $\det A = \pm 1$ e nessun autovalore di modulo $1$. L'applicazione $f_A \colon T^2 \to T^2$, $f_A(x + \mathbb{Z}^2) = Ax + \mathbb{Z}^2$, è un **automorfismo iperbolico del toro**. L'**applicazione del gatto** è $f_A$ con
$$ A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad A^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix} . $$ {#eq:sst-cat-matrix}
:::

Poiché $\det A = \pm 1$, anche l'inversa $A^{-1}$ ha elementi interi, quindi $f_A$ è un diffeomorfismo del toro con inversa $f_{A^{-1}}$. Il suo sollevamento è l'applicazione lineare $A$, e la sua derivata in ogni punto è $A$. Per l'applicazione del gatto la traccia è $3$ e il determinante $1$, quindi gli autovalori sono
$$ \lambda = \frac{3 + \sqrt5}{2} = 2.618 , \qquad \lambda^{-1} = \frac{3 - \sqrt5}{2} = 0.382 , $$
con autovettori $e_u = (1, s)$ e $e_s = (1, -1/s)$, dove $s = (\sqrt5 - 1)/2 = 0.618$. Così ogni punto è iperbolico nel senso che la derivata dilata $e_u$ di un fattore $\lambda$ e contrae $e_s$ di un fattore $\lambda^{-1}$. La @fig:sst-cat-map mostra come $A$ agisce sul quadrato.

::: figure fig:sst-cat-map {fig=n10-sst-cat-map panels=2 width=1.0}
L'applicazione del gatto. (a) Il quadrato unitario (in grigio) e la sua immagine secondo $A$, il parallelogramma con vertici $(0, 0)$, $(2, 1)$, $(3, 2)$ e $(1, 1)$. (b) Le rette $x = 1$, $x = 2$ e $y = 1$ dividono il parallelogramma in quattro pezzi; riportati con vettori interi, ricoprono di nuovo il quadrato. Questa è $f_A$ su $T^2$.
:::

## Punti periodici

Un punto periodico di $f_A$ è una soluzione di $A^k x \equiv x$ modulo $\mathbb{Z}^2$.

::: lemma lem:sst-lattice-count (Conteggio con un determinante)
Sia $B$ una matrice $2 \times 2$ a elementi interi con $\det B \ne 0$. Il numero di punti $x \in T^2$ tali che $Bx \in \mathbb{Z}^2$ è $|\det B|$.
:::

::: proof
L'applicazione $x \mapsto Bx$ è una biiezione dall'insieme delle soluzioni $x \in \mathbb{R}^2$ su $\mathbb{Z}^2$, e manda $\mathbb{Z}^2$ su $B\mathbb{Z}^2$. Quindi le soluzioni in $T^2$ corrispondono alle classi laterali di $B\mathbb{Z}^2$ in $\mathbb{Z}^2$. Sostituire $B$ con $BU$, con $U$ una matrice intera di determinante $\pm 1$, non cambia né $B\mathbb{Z}^2 = BU\mathbb{Z}^2$ né $|\det B|$. Le operazioni sulle colonne «scambia due colonne», «cambia il segno di una colonna» e «aggiungi un multiplo intero di una colonna all'altra» sono di questo tipo. Con l'algoritmo di Euclide sulla prima riga riducono $B$ alla forma
$$ \begin{pmatrix} a & 0 \\ c & d \end{pmatrix} , \qquad a, d > 0 . $$
Ora ogni $(i, j) \in \mathbb{Z}^2$ differisce da uno e un solo punto $(i', j')$ con $0 \le i' < a$ e $0 \le j' < d$ di un elemento $k(a, c) + l(0, d)$ di $B\mathbb{Z}^2$. Prima $k$ è determinato da $0 \le i - ka < a$, poi $l$ da $0 \le j - kc - ld < d$. Quindi ci sono $ad = |\det B|$ classi laterali.
:::

::: proposition prop:sst-cat-periodic (Punti periodici dell'applicazione del gatto)
I punti periodici dell'applicazione del gatto sono i punti di $T^2$ a coordinate razionali, quindi sono densi. Il numero di punti fissi di $f_A^k$ è
$$ |\det(A^k - I)| = \lambda^k + \lambda^{-k} - 2 , $$ {#eq:sst-cat-count}
che vale $1, 5, 16, 45, 121$ per $k = 1, \ldots, 5$. Ogni punto periodico è iperbolico.
:::

::: proof
Sia $x = (a/N, b/N)$ con $a, b$ interi e $N \ge 1$. L'insieme finito $G_N$ dei punti $(i/N, j/N)$ di $T^2$ è portato in sé da $f_A$ e da $f_A^{-1}$, quindi $f_A$ lo permuta. Ogni punto di un insieme finito permutato da una biiezione è periodico. Viceversa, $f_A^k(x) = x$ significa $(A^k - I)x = m$ per qualche $m \in \mathbb{Z}^2$. Gli autovalori $\lambda^k$ e $\lambda^{-k}$ di $A^k$ sono diversi da $1$, quindi $A^k - I$ è una matrice intera invertibile, e $x = (A^k - I)^{-1} m$ ha coordinate razionali per la regola di Cramer.

Per il @lem:sst-lattice-count con $B = A^k - I$, il numero di punti fissi di $f_A^k$ è $|\det(A^k - I)| = |(\lambda^k - 1)(\lambda^{-k} - 1)| = \lambda^k + \lambda^{-k} - 2$. La traccia $t_k = \lambda^k + \lambda^{-k}$ di $A^k$ soddisfa $t_0 = 2$, $t_1 = 3$ e $t_{k+1} = 3t_k - t_{k-1}$, poiché $\lambda$ e $\lambda^{-1}$ sono le radici di $z^2 = 3z - 1$. Questo dà $t_k = 3, 7, 18, 47, 123$. La derivata di $f_A^k$ è $A^k$, che è iperbolica.
:::

Per $k = 1$ l'unico punto fisso è $0$, e per $k = 2$ i quattro punti di periodo minimo $2$ formano due orbite (@exr:sst-cat-period-two).

Un'immagine digitale di $N \times N$ pixel, spostata da $f_A$, si rimescola e ritorna dopo il periodo di $f_A$ su $G_N$, il più piccolo $k$ tale che $A^k \equiv I$ modulo $N$. La matrice $A$ è il quadrato di $M = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$, le cui potenze sono
$$ M^k = \begin{pmatrix} F_{k+1} & F_k \\ F_k & F_{k-1} \end{pmatrix} $$
con i numeri di Fibonacci $F_0 = 0$, $F_1 = 1$, $F_{k+1} = F_k + F_{k-1}$. Quindi $M^k \equiv I$ modulo $N$ se e solo se $F_k \equiv 0$ e $F_{k+1} \equiv 1$, e l'ordine di $M$ modulo $N$ è il periodo $\pi(N)$ dei numeri di Fibonacci modulo $N$, il periodo di Pisano. L'ordine di $A = M^2$ è $\pi(N)/2$ quando $\pi(N)$ è pari, e $\pi(N)$ altrimenti. L'@alg:sst-cat-period segue le orbite sulla griglia, e la @fig:sst-cat-periods disegna il risultato.

::: algorithm alg:sst-cat-period (Il periodo dell'applicazione del gatto su una griglia)
1. In ingresso: $N \ge 1$.
2. Per ogni punto $(i, j)$ di $\{0, \ldots, N - 1\}^2$ non ancora visitato: segui la sua orbita rispetto a $(i, j) \mapsto (2i + j, \, i + j) \bmod N$ finché non ritorna, segna i suoi punti come visitati e annota la sua lunghezza $k$.
3. In uscita: il minimo comune multiplo delle lunghezze annotate, e il numero di orbite di ciascuna lunghezza.
:::

```go file=examples/N10/torus/torus.go region=period
seen := make([]bool, n*n)
lengths := map[int]int{}
period := 1
for s := 0; s < n*n; s++ {
    if seen[s] {
        continue
    }
    i, j, k := s/n, s%n, 0
    for {
        seen[i*n+j] = true
        i, j = Cat(i, j, n)
        k++
        if i*n+j == s {
            break
        }
    }
    lengths[k]++
    period = period / gcd(period, k) * k
}
```

Il pacchetto `torus` calcola anche l'ordine di $A$ modulo $N$ e il periodo di Pisano, e i suoi test verificano che i tre coincidano per $3 \le N \le 120$. Sulla griglia di $5 \times 5$ punti il punto fisso $0$ è un'orbita, e gli altri $24$ punti formano due orbite di lunghezza $2$ e due di lunghezza $10$, quindi il periodo è $10$. Un'immagine di $101 \times 101$ pixel ritorna dopo $25$ passi, e una di $100 \times 100$ pixel solo dopo $150$.

::: figure fig:sst-cat-periods {fig=n10-sst-cat-periods width=0.7}
Il periodo dell'applicazione del gatto sulla griglia di $N \times N$ punti, calcolato dall'@alg:sst-cat-period, per $N = 2, \ldots, 120$, con la retta $3N$ (tratteggiata). Il periodo non supera mai $3N$, e coincide con $3N$ solo per $N = 10$ e $N = 50$. Può essere molto più piccolo: $25$ per $N = 101$ e $12$ per $N = 144$.
:::

## Rette stabili e instabili dense

La retta per $0$ nella direzione $e_u$ è portata in sé da $A$, e $A$ la dilata del fattore $\lambda$. La sua immagine nel toro è formata da punti le cui orbite all'indietro rispetto a $f_A$ tendono a $0$, quindi sta nell'insieme instabile del punto fisso $0$. Analogamente l'immagine della retta nella direzione $e_s$ sta nell'insieme stabile. Queste rette hanno pendenze irrazionali e si avvolgono attorno al toro senza chiudersi (@fig:sst-cat-lines).

::: proposition prop:sst-cat-dense-lines (Le rette sono dense)
Le immagini in $T^2$ delle rette $\{ t e_u : t \ge 0 \}$ e $\{ t e_s : t \ge 0 \}$ sono dense in $T^2$.
:::

::: proof
Prendi la retta instabile, con pendenza $s = (\sqrt5 - 1)/2$, che è irrazionale. Sia $(a, b) \in [0, 1)^2$ e $\varepsilon > 0$. Per ogni intero $n \ge 0$ la retta contiene il punto $(a + n)e_u = (a + n, \, (a + n)s)$, che in $T^2$ è $(a, \, as + ns)$. I numeri $ns$ modulo $1$ formano l'orbita di $0$ rispetto alla rotazione $R_s$, che è densa nella circonferenza per il @thm:orb-irrational-rotation. Quindi esiste $n$ tale che $as + ns$ disti da $b$ meno di $\varepsilon$ modulo $1$, e allora la retta passa a distanza minore di $\varepsilon$ da $(a, b)$. La retta stabile ha pendenza $-1/s = -(1 + s)$, anche questa irrazionale, e vale la stessa dimostrazione.
:::

::: figure fig:sst-cat-lines {fig=n10-sst-cat-lines panels=2 width=1.0}
La retta instabile $t e_u$ (in colore) e la retta stabile $t e_s$ (tratteggiata) dell'applicazione del gatto per $0$, avvolte sul toro. (a) Per $0 \le t \le 3$ alcuni pezzi; alcuni punti del quadrato distano più di $0.2$ dal pezzo instabile. (b) Per $0 \le t \le 30$ ogni punto di una griglia $20 \times 20$ del quadrato dista al più $0.03$ dal pezzo instabile. La retta stabile è disegnata per $0 \le t \le 1.2$ in (a) e $0 \le t \le 6$ in (b).
:::

Gli insiemi stabile e instabile di $0$ si intersecano in un insieme denso di punti (@exr:sst-homoclinic-dense). Ogni intersezione diversa da $0$ è un punto omoclinico di $0$ nel senso del Capitolo 3, e le intersezioni sono trasversali, poiché $e_u$ ed $e_s$ non sono parallele.

## Stabilità strutturale

La dimostrazione del teorema di Hartman-Grobman nel Capitolo 2 confronta un'applicazione lineare iperbolica $A$ di $\mathbb{R}^n$ con una perturbazione $A + F$, dove $F$ è limitata con costante di Lipschitz piccola. Un'applicazione del toro vicina a $f_A$ ha un sollevamento di questa forma con $F$ periodica, e la stessa contrazione costruisce una coniugazione periodica.

::: theorem thm:sst-cat-map (L'applicazione del gatto è strutturalmente stabile)
Ogni automorfismo iperbolico del toro $f_A$ è strutturalmente stabile. Più precisamente, esiste $\varepsilon > 0$ tale che ogni diffeomorfismo $g$ di classe $C^1$ di $T^2$ con $d_1(f_A, g) < \varepsilon$ è coniugato a $f_A$ con un omeomorfismo $h$ di $T^2$ con $h \circ g = f_A \circ h$. La coniugazione $h$ ha un sollevamento della forma $I + u$ con $u$ limitata e periodica.
:::

::: proof
Usa la norma adattata del @thm:hgr-adapted-norm per $A$, e sia $\delta_0$ la costante del @lem:hgr-unique. Poiché tutte le norme su $\mathbb{R}^2$ sono equivalenti, esiste $\varepsilon > 0$ tale che ogni applicazione $\Phi$ con $\sup \lVert D\Phi \rVert < \varepsilon$ nella norma euclidea abbia costante di Lipschitz al più $\delta_0$ nella norma adattata. Sia $g$ un diffeomorfismo con $d_1(f_A, g) < \varepsilon$. Ha un sollevamento $G = A + \Phi$ con $\Phi$ periodica, cioè $\Phi(x + m) = \Phi(x)$ per $m \in \mathbb{Z}^2$. Quindi $\Phi$ è limitata, e la sua costante di Lipschitz è al più $\delta_0$.

Sia $P \subseteq C_b$ l'insieme delle applicazioni periodiche in $C_b$, un sottospazio chiuso. Applica il @lem:hgr-unique con $f = G$ e $g = A$, cioè con le perturbazioni $\Phi$ e $0$. Il suo operatore $T$ dell'@eq:hgr-operator manda $P$ in $P$. Infatti se $u \in P$, allora $\Phi(x) - 0$ è periodica, e da $G(x + m) = G(x) + Am$ si ricava $G^{-1}(y + m) = G^{-1}(y) + A^{-1}m$ con $A^{-1}m \in \mathbb{Z}^2$. Quindi $u \circ G$, $u \circ G^{-1}$ e $\Phi \circ G^{-1}$ sono periodiche. Il punto fisso della contrazione $T$ è il limite delle iterate $T^k(0) \in P$, quindi appartiene a $P$. Così $H = I + u$ con $u$ periodica soddisfa $H \circ G = A \circ H$. Poiché $H(x + m) = H(x) + m$, $H$ induce un'applicazione continua $h$ di $T^2$ con $h \circ g = f_A \circ h$.

Allo stesso modo, il @lem:hgr-unique con $f = A$ e $g = G$ dà $K = I + v$, $v$ periodica, con $K \circ A = G \circ K$. La composizione $H \circ K = I + v + u \circ K$ è l'identità più un'applicazione limitata, e $H \circ K \circ A = H \circ G \circ K = A \circ H \circ K$. Anche l'identità soddisfa questa equazione, quindi per l'unicità nel @lem:hgr-unique, con entrambe le perturbazioni nulle, $H \circ K = I$. Analogamente $K \circ H \circ G = K \circ A \circ H = G \circ K \circ H$, e l'unicità con entrambe le perturbazioni $\Phi$ dà $K \circ H = I$. Quindi $h$ è un omeomorfismo di $T^2$ con inversa indotta da $K$.
:::

La coniugazione è vicina all'identità: $\lVert u \rVert_\infty \le \lVert T(0) \rVert_\infty / (1 - \kappa)$, dove $\kappa < 1$ è la costante di contrazione, e $T(0)$ è costruito solo da $\Phi$, quindi $u \to 0$ per $g \to f_A$.

Una coniugazione vicina all'identità è unica, perché l'applicazione del gatto allontana punti diversi del toro, in avanti o all'indietro nel tempo.

::: definition def:sst-expansive (Applicazione espansiva)
Un omeomorfismo $f$ di uno spazio metrico compatto $X$ è un'**applicazione espansiva** se esiste $c > 0$ tale che per ogni coppia di punti distinti $x \ne y$ di $X$ esista un $n \in \mathbb{Z}$ con $d(f^n(x), f^n(y)) > c$. Il numero $c$ è una costante espansiva di $f$.
:::

::: proposition prop:sst-expansive (L'applicazione del gatto è espansiva)
Con la distanza $d(x, y) = \min_{m \in \mathbb{Z}^2} |\tilde x - \tilde y - m|$ su $T^2$, dove $\tilde x$ e $\tilde y$ sono sollevamenti qualsiasi e $|\cdot|$ è la norma euclidea, l'applicazione del gatto è espansiva con costante $c = \frac14$.
:::

::: proof
Supponi che $d(f_A^n(x), f_A^n(y)) \le \frac14$ per ogni $n \in \mathbb{Z}$. Per ogni $n$ esiste un vettore $v_n \in \mathbb{R}^2$ con $|v_n| \le \frac14$ che rappresenta $f_A^n(x) - f_A^n(y)$. Poiché $Av_n$ rappresenta $f_A^{n+1}(x) - f_A^{n+1}(y)$, il vettore $Av_n - v_{n+1}$ appartiene a $\mathbb{Z}^2$. La matrice $A$ è simmetrica, quindi la sua norma euclidea è $\lambda$, e $|Av_n - v_{n+1}| \le \frac{\lambda}{4} + \frac14 = 0.905 < 1$. L'unico vettore intero di norma minore di $1$ è $0$, quindi $v_{n+1} = Av_n$ per ogni $n$, e $v_n = A^n v_0$. Scrivi $v_0 = a e_u + b e_s$. Allora $A^n v_0 = a \lambda^n e_u + b \lambda^{-n} e_s$ è limitata per $n \to \infty$ solo se $a = 0$, e per $n \to -\infty$ solo se $b = 0$. Quindi $v_0 = 0$ e $x = y$.
:::

Siano ora $h_1$ e $h_2$ due omeomorfismi con $h_i \circ g = f_A \circ h_i$ e $d(h_1(z), h_2(z)) \le \frac14$ per ogni $z$. Per ogni $z$ e ogni $n \in \mathbb{Z}$, $f_A^n(h_i(z)) = h_i(g^n(z))$. Quindi le orbite di $h_1(z)$ e $h_2(z)$ restano a distanza al più $\frac14$ l'una dall'altra, e $h_1(z) = h_2(z)$ per la @prop:sst-expansive.

::: check chk:sst-cat-map
1. Calcola $f_A(0.3, 0.9)$ e $f_A^{-1}(0.3, 0.9)$ per l'applicazione del gatto.
2. Trova $\det(A^3 - I)$ da $A^3$, e verifica l'@eq:sst-cat-count per $k = 3$.
3. L'applicazione del toro data da $\left(\begin{smallmatrix} 1 & 1 \\ 0 & 1 \end{smallmatrix}\right)$ è un automorfismo iperbolico del toro? Quali dei suoi punti sono periodici?
:::
