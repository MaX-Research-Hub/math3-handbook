---
title: La formula di somma di Poisson
source: content/N8-fourier-analysis/07-poisson-summation/03-psum-formula.md
source_hash: "e575987a"
translator: agent
reviewed_by: ""
---

La periodizzazione $f_{\mathrm{per}}$ ha coefficienti $\hat f(k)$. Se la sua serie di Fourier converge alla funzione in ogni punto, puoi calcolarle entrambe in $x = 0$.

::: theorem thm:psum-poisson (Formula di somma di Poisson)
Sia $f$ continua su $\mathbb{R}$ e siano $C, \delta > 0$ tali che per ogni $x$ e $\xi$ reali
$$ |f(x)| \le \frac{C}{(1 + |x|)^{1 + \delta}} \quad \text{e} \quad |\hat f(\xi)| \le \frac{C}{(1 + |\xi|)^{1 + \delta}} . $$ {#eq:psum-decay}
Allora per ogni $x \in \mathbb{R}$
$$ \sum_{n \in \mathbb{Z}} f(x + n) = \sum_{k \in \mathbb{Z}} \hat f(k) \, e^{2\pi i k x} , $$ {#eq:psum-poisson}
ed entrambe le serie convergono assolutamente. In particolare,
$$ \sum_{n \in \mathbb{Z}} f(n) = \sum_{k \in \mathbb{Z}} \hat f(k) . $$ {#eq:psum-poisson-zero}
Questo vale per ogni $f \in \mathcal{S}(\mathbb{R})$.
:::

::: proof
La prima disuguaglianza garantisce che $f$ sia integrabile. Per la @prop:psum-periodization-coefficients il primo membro dell'@eq:psum-poisson converge assolutamente a una funzione continua $f_{\mathrm{per}}$, con coefficienti $\hat f(k)$. Per la seconda disuguaglianza $\sum_k |\hat f(k)| < \infty$. Quindi il @thm:fser-absolute-convergence si applica alla funzione continua $f_{\mathrm{per}}$: la sua serie di Fourier converge alla funzione uniformemente. Questa è l'@eq:psum-poisson, e $x = 0$ dà l'@eq:psum-poisson-zero.

Se $f \in \mathcal{S}(\mathbb{R})$, allora $\hat f \in \mathcal{S}(\mathbb{R})$ per il @thm:ftr-schwartz-invariant, ed entrambe le funzioni soddisfano l'@eq:psum-decay con $\delta = 1$.
:::

::: lean thm:psum-poisson
:::

L'identità nell'@eq:psum-poisson è la **formula di somma di Poisson**. Il caso gaussiano è quello che N5, *Analisi complessa*, enuncia per la sua funzione theta; ci torna la Sezione 7.4.

::: proposition prop:psum-coth (Una somma della Sezione 3.4) {lean="none: Mathlib has the series of the cotangent but not this sum in terms of coth"}
$$ \sum_{n \in \mathbb{Z}} \frac{1}{1 + n^2} = \pi \coth \pi = 3.1533481\ldots $$ {#eq:psum-coth}
Quindi la costante $C_1$ del @thm:ltwo-sobolev-embedding per $s = 1$ è $(\pi \coth \pi)^{1/2} = 1.7757669\ldots$
:::

::: proof
La funzione $f(x) = \frac{1}{1 + x^2}$ è continua con $f(x) \le \frac{2}{(1 + |x|)^2}$, e $\hat f(\xi) = \pi e^{-2\pi|\xi|}$ per l'@ex:ftr-four. Quindi si applica l'@eq:psum-poisson-zero, e la serie geometrica $\sum_k \pi e^{-2\pi|k|}$ è stata sommata nella Sezione 7.1. Nella Sezione 3.4 abbiamo visto che $C_1^2 = \sum_n \frac{1}{1 + n^2}$.
:::

## Una funzione per cui non vale

Senza il decadimento dell'@eq:psum-decay la formula può non valere, anche quando $f$ è continua e integrabile ed entrambe le serie convergono assolutamente.

::: example ex:psum-failure (Entrambe le somme convergono, ma sono diverse)
Scegli punti $x_j \in (0, 1)$, $j \in \mathbb{Z}$, che crescono da $0$ a $1$: poni $x_j = 2^{j-1}$ per $j \le 0$ e $x_j = 1 - 2^{-j-1}$ per $j \ge 0$. Sia $T_j$ la funzione a tenda su $[0, 1]$ con $T_j(x_j) = 1$ che si annulla fuori da $(x_{j-1}, x_{j+1})$ ed è lineare tra punti vicini. Su $(0, 1)$ le tende hanno somma $1$. Metti la tenda $j$-esima sull'intervallo $[j, j + 1]$: sia $f(x) = T_j(x - j)$ per $j \le x \le j + 1$. Ogni $T_j$ si annulla vicino a $0$ e vicino a $1$, quindi $f$ è continua su $\mathbb{R}$, con $f(n) = 0$ per ogni intero $n$. Inoltre $f \ge 0$ e $\int f = \sum_j \int_0^1 T_j = 1$. Per $0 < x < 1$, $f_{\mathrm{per}}(x) = \sum_j T_j(x) = 1$. Per la @prop:psum-periodization-coefficients, $\hat f(0) = 1$ e $\hat f(k) = 0$ per $k \ne 0$. Quindi $\sum_n f(n) = 0$ e $\sum_k \hat f(k) = 1$. Le gobbe di $f$ hanno altezza $1$ anche molto lontano, quindi la prima disuguaglianza dell'@eq:psum-decay non vale.
:::

L'@exr:psum-poisson-variation dà un'altra condizione sufficiente, con un'ipotesi su $f'$ al posto della disuguaglianza su $\hat f$.

## La formula dei trapezi

Sia $f$ tale che valga l'@eq:psum-decay e sia $h > 0$. La funzione $g(x) = h f(hx)$ soddisfa disuguaglianze dello stesso tipo, e $\hat g(\xi) = \hat f(\xi/h)$ per la @prop:ftr-rules. Quindi
$$ h \sum_{n \in \mathbb{Z}} f(nh) = \sum_{k \in \mathbb{Z}} \hat f\Big( \frac kh \Big) = \int_{-\infty}^{\infty} f(x) \, dx + \sum_{k \ne 0} \hat f\Big( \frac kh \Big) . $$ {#eq:psum-trapezoid}
Il primo membro è la formula dei trapezi con passo $h$ sulla retta reale. Il suo errore è una somma di valori di $\hat f$ in $\pm\frac1h, \pm\frac2h, \dots$, ed è piccolo quando $\hat f$ decade rapidamente. Per $f(x) = e^{-\pi x^2}$ l'errore è $2 e^{-\pi/h^2} + 2 e^{-4\pi/h^2} + \cdots$: per $h = \frac12$ è $7.0 \cdot 10^{-6}$, e per $h = \frac14$ è $3 \cdot 10^{-22}$. Questa è l'accuratezza osservata nelle Sezioni 5.4 e 5.7. Per la trasformata in $\xi$, applica l'@eq:psum-trapezoid a $f(x) e^{-2\pi i x\xi}$, i cui termini d'errore sono $\hat f(\xi + \frac kh)$.

Per $f(x) = e^{-|x|}$ l'errore è $\sum_{k \ne 0} \frac{2h^2}{h^2 + 4\pi^2 k^2}$, vicino a $\frac{4h^2}{4\pi^2} \cdot \frac{\pi^2}{6} = \frac{h^2}{6}$, come nell'@exr:ftr-trapezoid. Il punto angoloso in $0$ fa sì che $\hat f$ decada solo come $\xi^{-2}$.

## Reticoli in $\mathbb{R}^n$

Per una matrice reale invertibile $A$ di ordine $n$, l'insieme $L = A\mathbb{Z}^n$ delle combinazioni a coefficienti interi delle colonne di $A$ è un [[period-lattice|reticolo]] in $\mathbb{R}^n$. La sua cella $A[0, 1)^n$ ha volume $\operatorname{vol}(L) = |\det A|$. Se $A\mathbb{Z}^n = B\mathbb{Z}^n$, allora $A^{-1}B$ e la sua inversa $B^{-1}A$ hanno elementi interi. I loro determinanti sono interi con prodotto $1$, quindi $|\det A| = |\det B|$, e $\operatorname{vol}(L)$ dipende solo da $L$.

::: definition def:psum-lattice-dual (Reticolo duale)
Sia $L$ un reticolo in $\mathbb{R}^n$. Il **reticolo duale** di $L$ è
$$ L^* = \{ w \in \mathbb{R}^n : w \cdot v \in \mathbb{Z} \text{ per ogni }  v \in L \} . $$ {#eq:psum-lattice-dual}
:::

::: lean def:psum-lattice-dual
:::

Per $L = A\mathbb{Z}^n$ la condizione su $w$ è $w \cdot Am = (A^{\mathsf T} w) \cdot m \in \mathbb{Z}$ per ogni $m \in \mathbb{Z}^n$. Questo vuol dire che $A^{\mathsf T} w \in \mathbb{Z}^n$. Quindi
$$ L^* = A^{-\mathsf T} \mathbb{Z}^n, \qquad \operatorname{vol}(L^*) = \frac{1}{\operatorname{vol}(L)}, \qquad (L^*)^* = L . $$ {#eq:psum-dual-matrix}
I vettori $w \in L^*$ sono le frequenze per cui l'onda $e^{2\pi i w \cdot x}$ non cambia con le traslazioni di vettori di $L$.

::: example ex:psum-hexagonal (Il reticolo esagonale)
Sia $L$ generato da $(1, 0)$ e $(\frac12, \frac{\sqrt3}{2})$, quindi $\operatorname{vol}(L) = \frac{\sqrt3}{2} = 0.8660$. Le colonne di $A^{-\mathsf T}$ sono $(1, -\frac{1}{\sqrt3})$ e $(0, \frac{2}{\sqrt3})$. Entrambe hanno lunghezza $\frac{2}{\sqrt3} = 1.1547$, e l'angolo tra loro è $120^\circ$. Quindi $L^*$ è di nuovo esagonale, più grande del fattore $\frac{2}{\sqrt3}$ e ruotato di $30^\circ$. La @fig:psum-lattice mostra entrambi.
:::

::: figure fig:psum-lattice {fig=n8-psum-lattice width=0.9}
(a) Il reticolo esagonale $L$ con una cella di area $0.8660$. (b) Il suo duale $L^*$ con una cella di area $1.1547$. I vettori più corti di $L^*$ sono perpendicolari alle righe di $L$, e la loro lunghezza $1.1547$ è l'inverso della distanza $0.8660$ tra le righe.
:::

::: theorem thm:psum-lattice (Formula di somma di Poisson per un reticolo) {lean="none: Mathlib has Poisson summation on the line only, not for a lattice in Rn"}
Sia $L$ un reticolo in $\mathbb{R}^n$. Sia $f$ continua su $\mathbb{R}^n$ con $|f(x)| \le C (1 + |x|)^{-n-\delta}$ e $|\hat f(\xi)| \le C (1 + |\xi|)^{-n-\delta}$ per opportuni $C, \delta > 0$. Allora per ogni $x \in \mathbb{R}^n$
$$ \sum_{v \in L} f(x + v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \hat f(w) \, e^{2\pi i w \cdot x} , $$ {#eq:psum-lattice}
ed entrambe le serie convergono assolutamente. Questo vale per ogni $f \in \mathcal{S}(\mathbb{R}^n)$.
:::

::: proof
Sia prima $L = \mathbb{Z}^n$. Il numero di $m \in \mathbb{Z}^n$ con $\max_j |m_j| = r$ è al più una costante moltiplicata per $r^{n-1}$, quindi $\sum_m (1 + |m|)^{-n-\delta} < \infty$. Come nella @prop:psum-periodization-coefficients, $F(x) = \sum_{m \in \mathbb{Z}^n} f(x + m)$ converge uniformemente su $[0, 1]^n$ a una funzione continua con periodo $1$ in ogni variabile, e i suoi coefficienti sono $\int_{[0, 1]^n} F(x) e^{-2\pi i k \cdot x} \, dx = \hat f(k)$ per $k \in \mathbb{Z}^n$. La serie $G(x) = \sum_k \hat f(k) e^{2\pi i k \cdot x}$ converge uniformemente anche lei, per la disuguaglianza su $\hat f$. Integrando termine a termine vedi che $G$ ha gli stessi coefficienti. Quindi $D = F - G$ è continua e periodica, e tutti i suoi coefficienti sono $0$. Dimostriamo che $D = 0$ per induzione su $n$. Per $n = 1$ questo è il @thm:fser-uniqueness. Per $n > 1$ scrivi $x = (x_1, x')$ e fissa $k' \in \mathbb{Z}^{n-1}$. La funzione $x_1 \mapsto \int_{[0, 1]^{n-1}} D(x_1, x') e^{-2\pi i k' \cdot x'} \, dx'$ è continua e periodica, e per il teorema di Fubini i suoi coefficienti sono coefficienti di $D$, quindi sono $0$. Per il caso $n = 1$ questa funzione è $0$ per ogni $x_1$. Quindi per ogni $x_1$ fissato tutti i coefficienti di $D(x_1, \cdot)$ sono $0$, e $D(x_1, \cdot) = 0$ per l'ipotesi induttiva.

Ora sia $L = A\mathbb{Z}^n$ e $g(y) = f(Ay)$. Per la @prop:ftr-rules, $\hat g(\eta) = |\det A|^{-1} \hat f(A^{-\mathsf T} \eta)$. Poiché $|y| \le \lVert A^{-1} \rVert \, |Ay|$, e analogamente per $A^{-\mathsf T}$, le funzioni $g$ e $\hat g$ soddisfano disuguaglianze della stessa forma. Il primo caso, in $y = A^{-1}x$, dà
$$ \sum_{m \in \mathbb{Z}^n} f(x + Am) = \frac{1}{|\det A|} \sum_{k \in \mathbb{Z}^n} \hat f(A^{-\mathsf T} k) \, e^{2\pi i k \cdot A^{-1} x} . $$
Qui $k \cdot A^{-1}x = (A^{-\mathsf T} k) \cdot x$, e $w = A^{-\mathsf T} k$ percorre $L^*$.
:::

Il termine $w = 0$ a destra è $\int f$ diviso per il volume di una cella.

::: check chk:psum-formula
1. Sia $f(x) = e^{-\pi x^2}$ e $L = 2\mathbb{Z}$. Scrivi entrambi i membri dell'@eq:psum-lattice in $x = 0$, e calcolali con cinque decimali.
2. Poni $x = \frac12$ nell'@eq:psum-poisson. Quale somma di $f$ dà $\sum_k (-1)^k \hat f(k)$?
3. Nell'@ex:psum-failure la serie $\sum_k \hat f(k) e^{2\pi i k x}$ converge per ogni $x$. Per quali $x$ vale l'@eq:psum-poisson?
:::
