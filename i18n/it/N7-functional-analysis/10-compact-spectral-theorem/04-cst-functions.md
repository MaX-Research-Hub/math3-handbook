---
title: Funzioni di un operatore compatto autoaggiunto
source: content/N7-functional-analysis/10-compact-spectral-theorem/04-cst-functions.md
source_hash: "21f96a6f"
translator: agent
reviewed_by: ""
---

Una funzione $f$ agisce su una matrice diagonale elemento per elemento. Lo sviluppo @eq:cst-expansion le permette di agire allo stesso modo su un operatore compatto autoaggiunto.

## Funzioni tramite lo sviluppo

Sia $T \in B(H)$ compatto e autoaggiunto, con $\mu_n$ ed $e_n$ come nel @thm:cst-spectral, e sia $P_0$ la proiezione ortogonale su $\ker T$. Sia $f$ una funzione limitata sull'insieme dei $\mu_n$ e di $0$. Definisci
$$ f(T) x = \sum_n f(\mu_n) \langle e_n, x \rangle \, e_n + f(0) P_0 x . $$ {#eq:cst-function}
Per la parte 3 del @thm:cst-spectral e il @thm:hilb-parseval, $\lVert f(T) x \rVert^2 = \sum_n |f(\mu_n)|^2 |\langle e_n, x \rangle|^2 + |f(0)|^2 \lVert P_0 x \rVert^2$. Quindi $f(T)$ è limitato, con $\lVert f(T) \rVert \le \sup |f|$. Per $f(\mu) = \mu^k$ con $k \ge 1$ ottieni $T^k$, poiché $T^k e_n = \mu_n^k e_n$ e $T^k P_0 = 0$, e per $f(\mu) = 1$ ottieni $I$. Se $f$ è reale, allora $f(T)$ è autoaggiunto.

Supponi che $f(0) = 0$ e $f(\mu_n) \to 0$. Sia $f_N(T)$ la somma dei primi $N$ termini dell'@eq:cst-function. Ha rango finito, e $\lVert f(T) - f_N(T) \rVert \le \sup_{n > N} |f(\mu_n)| \to 0$. Gli operatori compatti formano un sottospazio chiuso di $B(H)$ (@prop:fred-ideal), quindi $f(T)$ è compatto.

## Radici quadrate

Un operatore autoaggiunto $T$ è [[positive-operator|positivo]] se $\langle x, T x \rangle \ge 0$ per ogni $x$. Allora ogni $\mu_n = \langle e_n, T e_n \rangle$ è positivo.

::: proposition prop:cst-square-root (La radice quadrata di un operatore compatto positivo)
Sia $T \in B(H)$ compatto, autoaggiunto e positivo. Allora l'operatore
$$ R x = \sum_n \sqrt{\mu_n} \, \langle e_n, x \rangle \, e_n $$
è compatto, autoaggiunto e positivo, e $R^2 = T$. È l'unico operatore positivo in $B(H)$ il cui quadrato sia $T$.
:::

::: proof
$R$ è l'@eq:cst-function per $f(\mu) = \sqrt{\mu}$, con $f(0) = 0$ e $\sqrt{\mu_n} \to 0$. Quindi $R$ è compatto e autoaggiunto, $\langle x, R x \rangle = \sum_n \sqrt{\mu_n} |\langle e_n, x \rangle|^2 \ge 0$, e $R^2 = T$ poiché $R^2 e_n = \mu_n e_n$ e $R^2 P_0 = 0$.

Sia $S \in B(H)$ positivo con $S^2 = T$. Allora $S T = S^3 = T S$. Quindi $S$ manda ogni autospazio $\ker(\mu - T)$ in se stesso: se $T x = \mu x$, allora $T S x = S T x = \mu S x$. Per $\mu \ne 0$ questo autospazio è di dimensione finita, e la restrizione di $S$ a questo è un operatore positivo il cui quadrato è $\mu I$. Per il @thm:spec-square-root è uguale a $\sqrt{\mu} \, I$. Per $x \in \ker T$, $\lVert S x \rVert^2 = \langle x, S^2 x \rangle = \langle x, T x \rangle = 0$. Quindi $S$ e $R$ coincidono su ogni $e_n$ e su $\ker T$. Entrambi sono continui, quindi $S = R$ per la parte 3 del @thm:cst-spectral.
:::

::: lean prop:cst-square-root
:::

L'operatore $R$ è la [[operator-square-root|radice quadrata]] $\sqrt{T}$, come in A2. L'@exr:cst-sqrt-k determina $\sqrt{K}$.

## Valori singolari

Siano ora $H_1$ e $H_2$ spazi di Hilbert, e sia $T \colon H_1 \to H_2$ compatto. Allora $T^* T$ è compatto (@prop:fred-ideal), autoaggiunto e positivo, poiché $\langle x, T^* T x \rangle = \lVert T x \rVert^2$. Inoltre $\ker T^* T = \ker T$ per la stessa identità.

::: definition def:cst-singular-values (Valori singolari di un operatore compatto)
Sia $T \colon H_1 \to H_2$ un operatore compatto tra spazi di Hilbert. I [[singular-value|valori singolari]] di $T$ sono i numeri $s_1(T) \ge s_2(T) \ge \cdots > 0$ i cui quadrati sono gli autovalori non nulli di $T^* T$, ciascuno elencato tante volte quanta è la dimensione del suo autospazio.
:::

::: lean def:cst-singular-values
:::

Quindi per $T \ne 0$, $s_1(T)^2 = \lVert T^* T \rVert = \lVert T \rVert^2$ per la @prop:cst-norm-eigenvalue e il @thm:sptr-adjoint, e $s_1(T) = \lVert T \rVert$. Per una matrice questi sono i valori singolari di A1. Se $T$ è autoaggiunto, allora $T^* T = T^2$ ha gli autovalori $\mu_n^2$, e $s_n(T) = |\mu_n|$ dopo che i $\mu_n$ sono ordinati per modulo.

::: theorem thm:cst-schmidt (Sviluppo di Schmidt)
Sia $T \colon H_1 \to H_2$ un operatore compatto tra spazi di Hilbert, con valori singolari $s_n = s_n(T)$. Sia $(e_n)$ una base ortonormale di autovettori di $T^* T$ con $T^* T e_n = s_n^2 e_n$, come nel @thm:cst-spectral, e sia $\tilde e_n = T e_n / s_n$. Allora $(\tilde e_n)$ è ortonormale in $H_2$, e per ogni $x \in H_1$
$$ T x = \sum_n s_n \langle e_n, x \rangle \, \tilde e_n . $$ {#eq:cst-schmidt}
Se gli $s_n$ sono infiniti, allora la somma dei primi $N$ termini differisce da $T$ per un operatore di norma $s_{N+1}$.
:::

::: proof
Per prima cosa, $\langle \tilde e_m, \tilde e_n \rangle = \langle T e_m, T e_n \rangle / (s_m s_n) = \langle e_m, T^* T e_n \rangle / (s_m s_n) = (s_n / s_m) \langle e_m, e_n \rangle$, che vale $1$ per $m = n$ e $0$ altrimenti. Per la parte 3 del @thm:cst-spectral applicata a $T^* T$, ogni $x \in H_1$ è $x = \sum_n \langle e_n, x \rangle e_n + x_0$ con $x_0 \in \ker T^* T = \ker T$. Applica $T$, che è continuo. Poiché $T e_n = s_n \tilde e_n$, questo dà l'@eq:cst-schmidt. La coda della serie è $\sum_{n > N} s_n \langle e_n, x \rangle \tilde e_n$. La sua norma è al più $s_{N+1} \lVert x \rVert$ per la disuguaglianza di Bessel, con uguaglianza per $x = e_{N+1}$.
:::

::: lean thm:cst-schmidt
:::

Quindi lo sviluppo di Schmidt dà una seconda dimostrazione della @prop:fred-finite-rank-limit. L'@exr:cst-schmidt-best mostra che nessun operatore di rango $N$ dista da $T$ meno di $s_{N+1}$.

## I valori singolari di $V$

L'operatore di Volterra $V f(x) = \int_0^x f$ non ha autovalori (@ex:sptr-volterra-no-eigenvalue), ma i suoi valori singolari sono espliciti. Per l'@ex:sptr-volterra-adjoint, $V^* g(x) = \int_x^1 g$.

::: proposition prop:cst-volterra-norm (I valori singolari di $V$) {lean="none: Mathlib does not have the complete system of cosines with half-integer frequencies on an interval"}
L'operatore $V^* V$ è l'operatore integrale su $L^2[0, 1]$ con nucleo $1 - \max(x, y)$. I suoi autovalori sono $1/((n - \frac12)^2 \pi^2)$, $n \ge 1$, con autofunzioni $\sqrt2 \cos((n - \frac12) \pi x)$, e queste formano un sistema ortonormale completo di $L^2[0, 1]$. Quindi
$$ s_n(V) = \frac{1}{(n - \frac12) \pi} , \qquad \lVert V \rVert = s_1(V) = \frac{2}{\pi} . $$
:::

::: proof
Per $g \in L^2[0, 1]$, per il teorema di Fubini (@thm:fub-fubini),
$$ V^* V g(x) = \int_x^1 \! \int_0^t g(y) \, dy \, dt = \int_0^1 g(y) \big( 1 - \max(x, y) \big) \, dy , $$
poiché per $y$ fissato la variabile $t$ percorre $[\max(x, y), 1]$. Sia $w = V^* V u$ per una $u$ continua. Allora $w'(x) = -\int_0^x u$ e $w'' = -u$, con $w'(0) = 0$ e $w(1) = 0$.

Ora sia $V^* V u = \mu u$ con $u \ne 0$. Allora $\mu > 0$, poiché $\mu \lVert u \rVert^2 = \lVert V u \rVert^2$ e $V$ è iniettivo (@prop:bop-volterra-range). Quindi $u = V^* V u / \mu$ è continua, poi derivabile due volte con continuità, e $-u'' = u/\mu$ con $u'(0) = 0$ e $u(1) = 0$. Con $\omega = 1/\sqrt{\mu}$ questo dà $u = c \cos(\omega x)$ con $\cos \omega = 0$, quindi $\omega = (n - \frac12) \pi$. Viceversa, per $u = \cos(\omega x)$, $d = u - \omega^2 V^* V u$ è lineare con $d'(0) = d(1) = 0$, quindi $d = 0$. Il nucleo di $V^* V$ è $\ker V = \{0\}$, e il @cor:cst-eigenbasis dà il sistema completo.
:::

Questa è una seconda dimostrazione di $\lVert V \rVert = 2/\pi$ (@ex:bop-volterra-norm). Spiega anche i pesi del criterio di Schur nel Capitolo 3. La coppia $\cos(\pi x/2)$, $\sin(\pi x/2)$ è la prima coppia di Schmidt di $V$, con $V e_1 = s_1 \tilde e_1$ e $V^* \tilde e_1 = s_1 e_1$, quindi il criterio di Schur con questi pesi è esatto. Allo stesso modo $\sin(\pi x)$ è un autovettore di $K$ per $\lVert K \rVert$. La @fig:cst-volterra mostra le prime quattro autofunzioni.

::: figure fig:cst-volterra {fig=n7-cst-volterra width=0.6}
Le autofunzioni $\cos((n - \frac12) \pi x)$ di $V^* V$ su $[0, 1]$ per $n = 1, 2, 3, 4$.
:::

Una discretizzazione dà gli stessi numeri. La formula dei trapezi con i nodi $x_i = i/n$ e i pesi $w_i$ trasforma il problema agli autovalori in $\sum_j w_j k(x_i, x_j) u_j = \mu u_i$, che è simmetrico nelle incognite $\sqrt{w_i} u_i$.

::: algorithm alg:cst-kernel (Gli autovalori di un nucleo discretizzato)
Sia $k$ un nucleo continuo simmetrico su $[0, 1]^2$. Forma la matrice $a_{ij} = \sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$, determinane gli autovalori e gli autovettori unitari con l'@alg:cst-jacobi, e dividi le componenti di ogni autovettore per $\sqrt{w_i}$. Ottieni autovalori approssimati dell'operatore integrale e le sue autofunzioni nei nodi.

```go file=examples/N7/compactspec/compactspec.go region=kernel
a := make([][]float64, n+1)
for i := range n + 1 {
    a[i] = make([]float64, n+1)
    for j := range n + 1 {
        a[i][j] = math.Sqrt(w[i]) * k(x[i], x[j]) * math.Sqrt(w[j])
    }
}
vals, vecs := Jacobi(a)
for _, u := range vecs {
    for i := range u {
        u[i] /= math.Sqrt(w[i])
    }
}
```
:::

Per il nucleo $1 - \max(x, y)$ con $n = 200$ i due autovalori più grandi sono $0.405287$ e $0.045034$, contro $4/\pi^2 = 0.405285$ e $4/(9 \pi^2) = 0.045032$.

::: check chk:cst-functions
1. Per $K$, scrivi $K^2$ nella forma @eq:cst-function, e determina i suoi autovalori.
2. Sia $T$ compatto e autoaggiunto con autovalori $1/n$ per $n$ dispari e $-1/n$ per $n$ pari, tutti semplici. Determina $s_1(T)$, $s_2(T)$ e $s_3(T)$.
3. $V V^*$ è compatto? Qual è la sua norma?
:::
