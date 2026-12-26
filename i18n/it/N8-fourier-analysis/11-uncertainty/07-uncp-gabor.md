---
title: Tempo e frequenza
source: content/N8-fourier-analysis/11-uncertainty/07-uncp-gabor.md
source_hash: "61071583"
translator: agent
reviewed_by: ""
---

La trasformata di una melodia contiene tutte le sue note, ma non mostra quando è stata suonata ciascuna. Per vederlo osserviamo il segnale attraverso una finestra che scorre lungo l'asse del tempo.

::: definition def:uncp-stft (Trasformata di Fourier a finestra)
Siano $f, g \in L^2(\mathbb{R})$. La **trasformata di Fourier a finestra** di $f$ con la finestra $g$ è la funzione su $\mathbb{R}^2$
$$ V_g f(x, \xi) = \int_{\mathbb{R}} f(t) \, \overline{g(t - x)} \, e^{-2\pi i t \xi} \, dt . $$ {#eq:uncp-stft}
:::

::: lean def:uncp-stft
:::

La funzione integranda è un prodotto di due funzioni in $L^2(\mathbb{R})$, quindi l'integrale converge. Con $g_{x, \xi}(t) = e^{2\pi i \xi t} g(t - x)$ vale $V_g f(x, \xi) = \langle g_{x, \xi}, f \rangle$. La funzione $g_{x, \xi}$ è un *atomo tempo-frequenza*. Se $g$ ha medie $\mu(g) = \mu(\hat g) = 0$, allora $g_{x, \xi}$ ha media $x$ e la sua trasformata ha media $\xi$, con le dispersioni di $g$. La funzione $|V_g f|^2$ è lo *spettrogramma* di $f$. In questa sezione poniamo $g(t) = 2^{1/4} e^{-\pi t^2}$ salvo diversa indicazione. La finestra ha norma $1$ e, per la @prop:uncp-equality, il minimo prodotto delle dispersioni.

::: proposition prop:uncp-stft-inversion (Energia e inversione) {lean="none: Mathlib has no short-time Fourier transform and no inversion for it"}
1. Siano $f, g \in L^2(\mathbb{R})$. Allora $\iint |V_g f(x, \xi)|^2 \, d\xi \, dx = \lVert f \rVert^2 \lVert g \rVert^2$.
2. Siano $f, g \in \mathcal{S}(\mathbb{R})$ con $\lVert g \rVert = 1$. Allora per ogni $t \in \mathbb{R}$
$$ f(t) = \int_{\mathbb{R}} \Big( \int_{\mathbb{R}} V_g f(x, \xi) \, g(t - x) \, e^{2\pi i t \xi} \, d\xi \Big) \, dx . $$ {#eq:uncp-stft-inversion}
:::

::: proof
Per $x$ fissato, $\xi \mapsto V_g f(x, \xi)$ è la trasformata di $k_x(t) = f(t) \overline{g(t - x)}$. Per il teorema di Tonelli (@thm:fub-tonelli), $\iint |f(t)|^2 |g(t - x)|^2 \, dx \, dt = \lVert f \rVert^2 \lVert g \rVert^2$. Quindi $k_x \in L^1 \cap L^2$ per quasi ogni $x$, e il teorema di Plancherel in $t$ dà la parte 1. Nella parte 2, $k_x \in \mathcal{S}(\mathbb{R})$. Per il @thm:ftr-inversion l'integrale interno è $g(t - x) \, k_x(t) = f(t) \, |g(t - x)|^2$, e il suo integrale rispetto a $x$ è $f(t)$.
:::

::: example ex:uncp-chirp (Lo spettrogramma di un chirp)
Sia $c > 0$ e $f(t) = e^{i\pi c t^2}$. La fase $\pi c t^2$ ha derivata $2\pi c t$, quindi al tempo $t$ la funzione oscilla con frequenza $ct$. Non appartiene a $L^2(\mathbb{R})$, ma l'integrale nell'@eq:uncp-stft converge per la finestra gaussiana. Con $s = t - x$,
$$ |V_g f(x, \xi)| = 2^{1/4} \Big| \int_{\mathbb{R}} e^{-\pi (1 - ic) s^2} e^{-2\pi i s (\xi - cx)} \, ds \Big| . $$
La trasformata di $e^{-\pi z s^2}$ è $z^{-1/2} e^{-\pi \xi^2 / z}$ per $\operatorname{Re} z > 0$ (@exr:tdis-chirp). Per $z = 1 - ic$, $|z| = \sqrt{1 + c^2}$ e $\operatorname{Re} \frac1z = \frac{1}{1 + c^2}$, quindi
$$ |V_g f(x, \xi)|^2 = \sqrt{\frac{2}{1 + c^2}} \; \exp\!\Big( {-\frac{2\pi (\xi - cx)^2}{1 + c^2}} \Big) . $$ {#eq:uncp-chirp}
Lo spettrogramma è massimo sulla retta $\xi = cx$, cioè alla frequenza del tempo $x$ (@fig:uncp-spectrogram).
:::

::: figure fig:uncp-spectrogram {fig=n8-uncp-spectrogram width=0.95}
A sinistra: la parte reale $\cos 2\pi t^2$ del chirp con $c = 2$. A destra: il suo spettrogramma, con la retta $\xi = 2x$. Le strisce mostrano dove $|V_g f|^2$ è almeno $\frac34$, $\frac12$, $\frac14$ e $\frac1{16}$ del valore massimo $0.6325$.
:::

::: algorithm alg:uncp-stft (Spettrogramma con una finestra gaussiana)
1. in ingresso $f$ su $\mathbb{R}$, un punto $(x, \xi)$, una semiampiezza $T$ della finestra e un numero $N$
2. Poni $h = \frac{2T}{N}$ e $s_j = -T + jh$ per $j = 0, \dots, N$; poni $V = 0$
3. Per ogni $j$ aggiungi $h \, f(x + s_j) \, 2^{1/4} e^{-\pi s_j^2} e^{-2\pi i (x + s_j) \xi}$ a $V$
4. Restituisci $|V|^2$
:::

```go file=examples/N8/uncertainty/uncertainty.go region=stft
h := 2 * t / float64(n)
var v complex128
for j := 0; j <= n; j++ {
    s := -t + float64(j)*h
    g := math.Pow(2, 0.25) * math.Exp(-math.Pi*s*s)
    v += complex(h*g, 0) * f(x+s) * cmplx.Exp(complex(0, -2*math.Pi*(x+s)*xi))
}
return real(v)*real(v) + imag(v)*imag(v)
```

Per il chirp con $c = 2$, $T = 6$ e $N = 1200$ il programma restituisce $0.6325$ in $(1, 2)$ e $0.1800$ in $(1, 3)$, come nell'@eq:uncp-chirp.

Una finestra più lunga precisa meglio la frequenza e peggio il tempo. Per il @thm:uncp-heisenberg il rettangolo di un atomo, con semilati $\Delta(g)$ e $\Delta(\hat g)$, ha area almeno $\frac1\pi$. Quindi nessuna finestra può precisare insieme tempo e frequenza quanto vuoi.

## Il reticolo di Gabor

Nel 1946 Gabor propose di scrivere un segnale come somma di atomi su un reticolo, $g_{m, n}(t) = e^{2\pi i n t} g(t - m)$ con $m, n \in \mathbb{Z}$ e una gaussiana $g$ [@gabor1946]. C'è un atomo per ogni cella di area $1$ (@fig:uncp-gabor). È naturale chiedersi se esista una base ortonormale di questa forma. Per il rettangolo $g = \mathbf{1}_{[0, 1)}$ gli atomi formano una base: sono le basi di Fourier degli intervalli $[m, m + 1)$. Ma $\Delta(\hat g) = \infty$.

::: figure fig:uncp-gabor {fig=n8-uncp-gabor width=0.95}
A sinistra: le parti reali degli atomi $g_{0,0}$ e $g_{2,3}$ per la finestra gaussiana. A destra: il reticolo di Gabor. Ogni rettangolo ha centro in $(m, n)$ e semilati $\Delta(g) = \Delta(\hat g) = 0.2821$, e quelli dei due atomi a sinistra sono colorati.
:::

Il teorema di Balian e Low dice che questo non è un caso. Se le funzioni $e^{2\pi i n t} g(t - m)$, $m, n \in \mathbb{Z}$, formano una base ortonormale di $L^2(\mathbb{R})$, allora $\lVert tg \rVert \, \lVert \xi \hat g \rVert = \infty$. Quindi la finestra ha una dispersione infinita nel tempo o nella frequenza. È enunciato senza dimostrazione. Balian [@balian1981] e Low [@low1985] lo trovarono in modo indipendente. Le loro dimostrazioni avevano una lacuna, colmata successivamente, e [@benedetto1994] dà una dimostrazione. In particolare gli atomi gaussiani su questo reticolo non formano una base ortonormale.

::: check chk:uncp-gabor
1. Sia $f(t) = e^{2\pi i \nu t}$. Trova $|V_g f(x, \xi)|^2$ per la finestra gaussiana.
2. Sia $u(t) = f(t - 5)$. Come è legata $|V_g u|$ a $|V_g f|$?
3. Quale ipotesi del teorema di Balian-Low non vale per le funzioni $e^{2\pi i nt/2} g(t - m)$ con il rettangolo $g = \mathbf{1}_{[0, 1)}$?
:::
