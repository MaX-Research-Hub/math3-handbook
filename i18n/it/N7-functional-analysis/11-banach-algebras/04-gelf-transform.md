---
title: La trasformata di Gelfand
source: content/N7-functional-analysis/11-banach-algebras/04-gelf-transform.md
source_hash: "6543d687"
translator: agent
reviewed_by: ""
---

Ogni elemento di $A$ diventa ora una funzione continua sullo spazio compatto $\Delta(A)$. In questa sezione $A$ è di nuovo un'algebra di Banach commutativa con unità.

::: definition def:gelf-transform (Trasformata di Gelfand)
La **trasformata di Gelfand** di $a \in A$ è la funzione $\hat{a} \colon \Delta(A) \to \mathbb{C}$, $\hat{a}(\varphi) = \varphi(a)$.
:::

::: lean def:gelf-transform
:::

Per $A = C(K)$, identifica $\Delta(A)$ con $K$ per la @prop:gelf-ck-characters. Allora $\hat{f}(\delta_s) = f(s)$, quindi la trasformata di $f$ è $f$ stessa.

::: theorem thm:gelf-transform (Proprietà della trasformata di Gelfand)
1. Ogni $\hat{a}$ è continua su $\Delta(A)$, e $a \mapsto \hat{a}$ è un omomorfismo di algebre da $A$ a $C(\Delta(A))$, con $\hat{1} = 1$.
2. L'immagine di $\hat{a}$ è $\sigma(a)$.
3. $\lVert \hat{a} \rVert_\infty = r(a) \le \lVert a \rVert$.
4. $a$ è invertibile esattamente quando $\hat{a}$ non ha zeri.
:::

::: proof
Per la parte 1, $\hat{a}$ è continua per la definizione della topologia debole\*. L'applicazione $a \mapsto \hat{a}$ è lineare, $\widehat{a b}(\varphi) = \varphi(a) \varphi(b) = \hat{a}(\varphi) \hat{b}(\varphi)$, e $\hat{1}(\varphi) = \varphi(1) = 1$.

Per la parte 2, $\hat{a}(\varphi) = \varphi(a) \in \sigma(a)$ per il @lem:gelf-character-norm. Sia $z \in \sigma(a)$. Allora $z - a$ non è invertibile, e la parte 2 della @prop:gelf-maximal dà un carattere con $\varphi(z - a) = 0$, cioè $\hat{a}(\varphi) = z$.

La parte 3 segue dalla parte 2 e dalla @prop:gelf-radius, e la parte 4 è la parte 2 con $z = 0$.
:::

::: lean thm:gelf-transform
:::

Quindi la trasformata cambia la domanda «$a$ è invertibile?» nella domanda «$\hat{a}$ si annulla?». La trasformata può non essere iniettiva. La norma di $\hat{a}$ può essere minore di $\lVert a \rVert$. Calcoliamo ora la trasformata per le algebre della Sezione 11.2.

## L'algebra della circonferenza

::: proposition prop:gelf-l1-characters (I caratteri di $\ell^1(\mathbb{Z})$)
Per $w \in \mathbb{T}$, l'applicazione $\varphi_w(x) = \sum_{n \in \mathbb{Z}} x_n w^n$ è un carattere di $\ell^1(\mathbb{Z})$. Ogni carattere ha questa forma, e $w \mapsto \varphi_w$ è un omeomorfismo di $\mathbb{T}$ su $\Delta(\ell^1(\mathbb{Z}))$.
:::

::: proof
Per $|w| = 1$ la serie converge assolutamente, e $\varphi_w(x * y) = \varphi_w(x) \varphi_w(y)$ con lo stesso raggruppamento della Sezione 11.1, con $w$ al posto di $e^{i t}$. Quindi $\varphi_w$ è un carattere. Sia $\varphi$ un carattere e sia $w = \varphi(e_1)$. Allora $|w| \le \lVert e_1 \rVert_1 = 1$ per il @lem:gelf-character-norm. Inoltre $e_1 * e_{-1} = e_0$, quindi $\varphi(e_{-1}) = 1/w$, e $|1/w| \le 1$. Dunque $|w| = 1$, e $\varphi(e_n) = w^n$ per ogni $n \in \mathbb{Z}$. Ogni $x \in \ell^1(\mathbb{Z})$ è la somma $\sum_n x_n e_n$, convergente in $\ell^1(\mathbb{Z})$, e $\varphi$ è continua. Quindi $\varphi(x) = \sum_n x_n w^n = \varphi_w(x)$.

L'applicazione $w \mapsto \varphi_w$ è iniettiva, poiché $\varphi_w(e_1) = w$. È continua rispetto alla topologia debole\*, poiché ogni $w \mapsto \varphi_w(x)$ è un limite uniforme di polinomi in $w$ e $1/w$ su $\mathbb{T}$. Una biiezione continua dello spazio compatto $\mathbb{T}$ sullo spazio di Hausdorff $\Delta(\ell^1(\mathbb{Z}))$ è un omeomorfismo (@thm:tcpt-homeomorphism).
:::

::: lean prop:gelf-l1-characters
:::

La @fig:gelf-circle mostra un carattere come un punto $w$ della circonferenza. I valori $\varphi(e_n) = w^n$ fissano tutti gli altri valori.

::: figure fig:gelf-circle {fig=n7-gelf-circle width=0.5}
Un carattere $\varphi$ di $\ell^1(\mathbb{Z})$ è il punto $w = \varphi(e_1)$ della circonferenza unitaria. Le potenze $w^n = \varphi(e_n)$ per $n = 1, \dots, 5$ girano sulla circonferenza, e $w^{-1} = \varphi(e_{-1})$ è il simmetrico di $w$ rispetto all'asse reale.
:::

Con $w = e^{i t}$, la trasformata di $x$ è $\hat{x}(\varphi_{e^{i t}}) = \sum_n x_n e^{i n t}$. Quindi la trasformata di Gelfand di $\ell^1(\mathbb{Z})$ è la serie di Fourier, e $\Delta(\ell^1(\mathbb{Z}))$ è la circonferenza su cui è definita. Per la parte 2 del @thm:gelf-transform, lo spettro di $x$ è l'immagine della sua serie di Fourier. La @fig:gelf-transform mostra un esempio.

::: figure fig:gelf-transform {fig=n7-gelf-transform width=0.95}
A sinistra: l'elemento $x = e_1 + \frac12 e_{-2}$ di $\ell^1(\mathbb{Z})$. A destra: l'immagine della sua trasformata $e^{i t} + \frac12 e^{-2 i t}$ nel piano complesso, che è $\sigma(x)$. La curva gira attorno a $0$ ma non passa per $0$, quindi $x$ è invertibile.
:::

Lo spettro nella figura è la curva, non la regione al suo interno. Poiché $|e^{i t} + \frac12 e^{-2 i t}| = |e^{3 i t} + \frac12| \ge \frac12$, la trasformata non ha zeri.

## Il lemma di Wiener

::: theorem thm:gelf-wiener (Lemma di Wiener)
Sia $f(t) = \sum_n c_n e^{i n t}$ con $\sum_n |c_n| < \infty$, e supponi che $f(t) \ne 0$ per ogni $t \in \mathbb{R}$. Allora $1/f(t) = \sum_n d_n e^{i n t}$ con $\sum_n |d_n| < \infty$.
:::

::: proof
Sia $x = (c_n) \in \ell^1(\mathbb{Z})$. Per la @prop:gelf-l1-characters, ogni carattere è $\varphi_{e^{i t}}$ per qualche $t$, e $\hat{x}(\varphi_{e^{i t}}) = f(t) \ne 0$. Per la parte 4 del @thm:gelf-transform, $x$ ha un inverso $y = (d_n)$ in $\ell^1(\mathbb{Z})$. Sia $g(t) = \sum_n d_n e^{i n t}$. Per l'@eq:gelf-product, $f g$ è la serie di $x * y = e_0$, quindi $f g = 1$ e $g = 1/f$.
:::

::: lean thm:gelf-wiener
:::

Nella dimostrazione non si stima mai un coefficiente di $1/f$. Tutto il lavoro sta nel teorema di Gelfand-Mazur, nel lemma di Zorn e nella descrizione dei caratteri.

## Calcolo dei coefficienti

Il lemma garantisce che $\sum_n |d_n| < \infty$, ed è questo che rende calcolabili i coefficienti di $1/f$. Prendi i valori di $1/f$ negli $N$ punti $t_j = 2 \pi j / N$ e poni
$$ \tilde{d}_n = \frac{1}{N} \sum_{j = 0}^{N - 1} \frac{e^{-i n t_j}}{f(t_j)} = \sum_{m \in \mathbb{Z}} d_{n + m N} . $$
Per la seconda uguaglianza poni $1/f(t_j) = \sum_k d_k e^{i k t_j}$, che converge assolutamente, e usa il fatto che $\frac{1}{N} \sum_j e^{i (k - n) t_j}$ vale $1$ se $N$ divide $k - n$ e $0$ altrimenti. Quindi per $|n| < N/2$ l'errore $|\tilde{d}_n - d_n|$ è al più $\sum_{|k| > N/2} |d_k|$, che tende a $0$ per $N \to \infty$.

::: algorithm alg:gelf-inverse (I coefficienti di $1/f$)
1. in ingresso i coefficienti non nulli $c_n$ di $f$, in numero finito, e una potenza di due $N$
2. per $j = 0, \dots, N - 1$, calcola $f(t_j)$; se qualche $|f(t_j)| < 10^{-12}$, segnala che $f$ ha uno zero
3. applica la trasformata rapida di Fourier ai valori $1/f(t_j)$, e dividi per $N$
4. restituisci $\tilde{d}_n$ per $-N/2 < n \le N/2$
:::

```go file=examples/N7/gelfand/gelfand.go region=inverse
a := make([]complex128, n)
for j := range n {
    t := 2 * math.Pi * float64(j) / float64(n)
    f := complex(0, 0)
    for k, c := range x.C {
        f += complex(c, 0) * cmplx.Exp(complex(0, float64(x.Lo+k)*t))
    }
    if cmplx.Abs(f) < 1e-12 {
        return nil, ErrZero
    }
    a[j] = 1 / f
}
fft(a)
c := make([]complex128, n)
for m := -n/2 + 1; m <= n/2; m++ {
    c[m+n/2-1] = a[(m+n)%n] / complex(float64(n), 0)
}
return c, nil
```

Il prodotto di due successioni finite è dato dall'@eq:gelf-product, e serve per controllare il risultato.

::: algorithm alg:gelf-convolution (Il prodotto di due successioni finite)
1. in ingresso $x_n$ per $p \le n < p + k$ e $y_m$ per $q \le m < q + l$
2. poni $z_n = 0$ per $p + q \le n < p + q + k + l - 1$
3. per ogni coppia $(n, m)$, aggiungi $x_n y_m$ a $z_{n + m}$
4. restituisci $z$
:::

```go file=examples/N7/gelfand/gelfand.go region=convolution
z := Seq{Lo: x.Lo + y.Lo, C: make([]float64, len(x.C)+len(y.C)-1)}
for i, a := range x.C {
    for j, b := range y.C {
        z.C[i+j] += a * b
    }
}
return z
```

Per $f = 2 + \cos t$ e $N = 64$, i valori $\tilde{d}_n$ coincidono con l'@eq:gelf-two-plus-cos a meno di $10^{-12}$.

## Il disco

Sulla sottoalgebra $\ell^1(\mathbb{N})$ ci sono più caratteri, poiché qui $e_1$ non è invertibile.

::: proposition prop:gelf-disc (I caratteri di $\ell^1(\mathbb{N})$ e dell'algebra del disco)
1. Per $w \in \overline{\mathbb{D}}$, l'applicazione $\varphi_w(x) = \sum_{n \ge 0} x_n w^n$ è un carattere di $\ell^1(\mathbb{N})$. Ogni carattere ha questa forma, e $w \mapsto \varphi_w$ è un omeomorfismo di $\overline{\mathbb{D}}$ su $\Delta(\ell^1(\mathbb{N}))$.
2. I caratteri di $\mathcal{A}(\mathbb{D})$ sono le valutazioni $f \mapsto f(w)$ nei punti $w \in \overline{\mathbb{D}}$, e la stessa applicazione è un omeomorfismo di $\overline{\mathbb{D}}$ su $\Delta(\mathcal{A}(\mathbb{D}))$.
:::

::: proof
Per la parte 1, la serie converge assolutamente per $|w| \le 1$, e $\varphi_w$ è moltiplicativa come nella @prop:gelf-l1-characters. Sia $\varphi$ un carattere e sia $w = \varphi(e_1)$. Allora $|w| \le 1$, $\varphi(e_n) = w^n$ per $n \ge 0$, e $\varphi = \varphi_w$ per continuità. Il resto è come nella @prop:gelf-l1-characters, con $\overline{\mathbb{D}}$ al posto di $\mathbb{T}$.

Per la parte 2, una valutazione in $w \in \overline{\mathbb{D}}$ è un carattere. Sia $\varphi$ un carattere e sia $w = \varphi(u)$ per la funzione $u(z) = z$. Allora $|w| \le \lVert u \rVert_\infty = 1$, e $\varphi(p) = p(w)$ per ogni polinomio $p$. Ogni $f \in \mathcal{A}(\mathbb{D})$ è un limite uniforme di polinomi $p_k$, e $\varphi$ è continua, quindi $\varphi(f) = \lim p_k(w) = f(w)$. L'applicazione è iniettiva, poiché il valore in $u$ è $w$. È continua per la @prop:wtop-dirac con $K = \overline{\mathbb{D}}$, poiché la restrizione a $\mathcal{A}(\mathbb{D})$ conserva la convergenza debole\*. Applica il @thm:tcpt-homeomorphism.
:::

::: lean prop:gelf-disc
:::

Quindi $e_1$ ha spettro $\mathbb{T}$ in $\ell^1(\mathbb{Z})$ e $\overline{\mathbb{D}}$ in $\ell^1(\mathbb{N})$. In generale, per $x \in \ell^1(\mathbb{N})$ la trasformata è la serie di potenze $\hat{x}(w) = \sum_n x_n w^n$ sul disco chiuso. La sua immagine è lo spettro di $x$ in $\ell^1(\mathbb{N})$. In $\ell^1(\mathbb{Z})$ contano solo i valori sulla circonferenza. La @fig:gelf-disc mostra un elemento il cui spettro cambia in questo modo.

::: figure fig:gelf-disc {fig=n7-gelf-disc width=0.95}
A sinistra: le circonferenze di raggi $\frac14$, $\frac12$, $\frac34$ e $1$ nel disco chiuso. A destra: le loro immagini tramite la trasformata $\hat{x}(w) = w + 0.4 w^2$ di $x = e_1 + 0.4 e_2 \in \ell^1(\mathbb{N})$. La regione in ombra è lo spettro di $x$ in $\ell^1(\mathbb{N})$. Il suo spettro in $\ell^1(\mathbb{Z})$ è solo la curva esterna.
:::

Nella figura, $\hat{x}(0) = 0$, quindi $x$ non è invertibile in $\ell^1(\mathbb{N})$. Sulla circonferenza $|w + 0.4 w^2| = |1 + 0.4 w| \ge 0.6$, quindi $x$ è invertibile in $\ell^1(\mathbb{Z})$.

::: check chk:gelf-transform
1. Trova $\sigma(x)$ in $\ell^1(\mathbb{Z})$ per $x = e_1 + e_{-1}$.
2. $e_0 + e_1 + e_2$ è invertibile in $\ell^1(\mathbb{Z})$?
3. Sia $x \in \ell^1(\mathbb{N})$ con $x_n \ge 0$ per ogni $n$. Dimostra che $r(x) = \lVert x \rVert_1$.
:::
