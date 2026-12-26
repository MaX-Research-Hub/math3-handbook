---
title: Soluzioni
source: content/N8-fourier-analysis/10-pontryagin-duality/solutions.md
source_hash: "a1c2b146"
translator: agent
reviewed_by: ""
---

## Controlla se hai capito

::: answer chk:pont-examples
1. L'equazione dà $\chi(0) = 1$ e $\chi(n) = \chi(1)^n$ per ogni $n \in \mathbb{Z}$.
2. I valori sono $3$ e $\frac13$.
3. No. Vale $0$ in $x = \frac{1}{4\xi}$, e una soluzione ha modulo $1$.
:::

::: answer chk:pont-lca
1. $\mathbb{T}^2$ è compatto, $\mathbb{Z}$ è discreto e $\mathbb{R} \times \mathbb{Z}/2\mathbb{Z}$ non è né compatto né discreto.
2. È $N$ in $0$ e $0$ altrove.
3. $(f * f)(x)$ è la lunghezza di $[0, 1] \cap [x - 1, x]$. Vale $x$ su $[0, 1]$, $2 - x$ su $[1, 2]$ e $0$ altrove.
:::

::: answer chk:pont-dual
1. Per $\xi \in \mathbb{Z}$, poiché $\chi_\xi(1) = e^{2\pi i \xi}$.
2. Prendi $K = \{1\}$. Poiché $|e^{i\theta} - 1| = 2 \big| \sin \frac{\theta}{2} \big|$, il numero cercato è $\varepsilon = 2 \sin \frac{\pi}{12}$.
3. È $\varphi_\chi$ con $\chi = 1$, quindi si applica l'@eq:pont-multiplicative.
:::

::: answer chk:pont-fourier
1. $\hat f(1) = \int_G f(x) \, dx$.
2. Sì, per la parte 2 del @thm:pont-compact-discrete.
3. Sulla diagonale $e^{i(n_1 \theta_1 + n_2 \theta_2)}$ è $e^{i(n_1 + n_2)\theta}$. È costante quando $n_2 = -n_1$.
:::

::: answer chk:pont-positive-definite
1. Per l'@eq:pont-positive-bound vale $|\varphi(x)| \le \varphi(0) = 0$.
2. No. Il suo valore in $0$ è $0$, ma non è la funzione nulla.
3. La massa unitaria $\delta_0$ in $\xi = 0$.
:::

::: answer chk:pont-plancherel
1. Il fattore su $\mathbb{T}$ è $2\pi$, quindi ogni punto di $\mathbb{Z}$ ha massa $\frac{1}{2\pi}$.
2. È $\sum_n 4^{-|n|} = \frac{1}{2\pi} \int_{-\pi}^{\pi} \frac{9}{(5 - 4\cos\theta)^2} \, d\theta$. Il primo membro è $1 + 2 \cdot \frac13 = \frac53$.
3. Serve $\frac{1}{100 h} = h$, quindi $h = \frac{1}{10}$.
:::

::: answer chk:pont-duality
1. $e_\theta(n) = e^{in\theta}$ su $\mathbb{Z}$, e $e_\theta e_\eta = e_{\theta + \eta}$.
2. $H^\perp$ è l'insieme degli angoli $\frac{2\pi k}{5}$, $0 \le k < 5$. L'applicazione $\theta \mapsto 5\theta$ dà $\mathbb{T}/H^\perp \cong \mathbb{T}$, il duale di $5\mathbb{Z} \cong \mathbb{Z}$.
3. Sì. Per il @thm:pont-duality è $G = \hat{\mathbb{Q}}$, ed è compatto per il @thm:pont-compact-discrete.
:::

::: answer chk:pont-link-p3
1. $\frac12(\delta_1 + \delta_{-1})$. La variabile vale $1$ oppure $-1$, ciascuna con probabilità $\frac12$.
2. La matrice di questi punti ha righe $(1, \frac34, 0)$, $(\frac34, 1, \frac34)$, $(0, \frac34, 1)$. Il suo determinante è $\frac{7}{16} - \frac{9}{16} = -\frac18 < 0$.
3. La funzione integranda è $0$ per $s < |t|$. Quindi l'integrale è $\int_{|t|}^\infty (s - |t|) e^{-s} \, ds = e^{-|t|} \int_0^\infty u e^{-u} \, du = e^{-|t|}$.
:::

## Soluzioni

::: solution exr:pont-z6
I caratteri sono $\chi_k(j) = e^{2\pi i jk/6}$, con valori $\chi_k(1) = e^{\pi i k/3}$ per $k = 0, \dots, 5$. Il gruppo duale è generato da $\chi_1$ e da $\chi_5$. Poiché $\chi_k(3) = (-1)^k$, i caratteri che valgono $1$ su $\{0, 3\}$ sono $\chi_0, \chi_2, \chi_4$.
:::

::: solution exr:pont-torus
Poiché $A$ ha coefficienti interi, l'applicazione $\theta \mapsto A\theta$ è ben definita su $\mathbb{R}^m / 2\pi\mathbb{Z}^m$. Vale $n \cdot A\theta = (A^{\mathsf T} n) \cdot \theta$, e quindi $\chi_n(A\theta) = e^{i (A^{\mathsf T} n) \cdot \theta} = \chi_{A^{\mathsf T} n}(\theta)$.
:::

::: solution exr:pont-circle-haar
L'integrale vale $1$ per $n = 0$. Per $n \ne 0$ vale $0$ per l'@eq:pont-orthogonal. L'immagine $\mu'$ di $\mu$ con $z \mapsto z^2$ ha massa $1$. È invariante per moltiplicazione per $w^2$, perché $\mu$ è invariante per moltiplicazione per $w$. Ogni punto della circonferenza è un quadrato, quindi $\mu'$ è una misura di Haar di massa $1$, e $\mu' = \mu$.
:::

::: solution exr:pont-dual-z
Sia $H$ un sottogruppo chiuso di $\mathbb{T}$. L'annullatore $H^\perp$ è un sottogruppo di $\mathbb{Z}$, quindi è $m\mathbb{Z}$ con $m \ge 0$. Per la parte 2 della @prop:pont-subgroups, $H = (H^\perp)^\perp$ è l'insieme dei $\theta$ con $m\theta \in 2\pi\mathbb{Z}$. Per $m = 0$ è $\mathbb{T}$. Per $m \ge 1$ è il gruppo degli $m$ angoli $\frac{2\pi k}{m}$.

La parte 2 usa la dualità per $\mathbb{T}/H$. Il risultato è chiaro anche senza la dualità. Se $H$ contiene angoli positivi piccoli quanto si vuole, $H$ è denso e coincide con $\mathbb{T}$. Altrimenti $H$ è generato dal suo più piccolo angolo positivo $a \le 2\pi$, e $2\pi$ è un multiplo di $a$.
:::

::: solution exr:pont-dual-r
Il logaritmo è un isomorfismo di gruppi topologici da $G$ su $\mathbb{R}$. Con $t = \log x$ manda $\frac{dx}{x}$ in $dt$. Quindi i caratteri sono $x \mapsto x^{i\lambda} = e^{i\lambda t}$ con $\lambda \in \mathbb{R}$. Poiché $\lambda = 2\pi \xi$, la misura duale è $\frac{d\lambda}{2\pi}$. La trasformata è
$$ \hat f(\lambda) = \int_0^\infty x e^{-x} x^{-i\lambda} \, \frac{dx}{x} = \int_0^\infty x^{-i\lambda} e^{-x} \, dx = \Gamma(1 - i\lambda) . $$
:::

::: solution exr:pont-total-mass
1. Vale $\hat 1(\chi) = \int_G \overline{\chi} \, d\mu$. Questo integrale vale $M$ per $\chi = 1$ e $0$ per ogni altro $\chi$ per l'@eq:pont-orthogonal. Il gruppo $\hat G$ è discreto, e ogni punto ha la stessa massa duale $c$. La formula di inversione per la funzione $1$ dà $1 = cM$.
2. Sia $f(0) = 1$ e $f(x) = 0$ per $x \ne 0$. Allora $\hat f(\chi) = m$ per ogni $\chi$, che è una funzione integrabile sul gruppo compatto $\hat G$. L'inversione in $0$ dà $1 = m \, \nu(\hat G)$, dove $\nu$ è la misura duale.
:::

::: solution exr:pont-exp-positive
Per $x \ge 0$ ottieni $(f * f^*)(x) = \int f(x + y) f(y) \, dy = \int_0^\infty e^{-x - 2y} \, dy = \frac12 e^{-x}$. Per $x < 0$ l'integrale è su $y > -x$ e vale $\frac12 e^{x}$. Quindi $e^{-|x|} = 2 (f * f^*)(x)$. Il calcolo dell'@eq:pont-square vale per questa $f$, poiché tutti gli integrali convergono assolutamente.
:::

::: solution exr:pont-schur
Fissa i punti $x_j$, e poni $a_{jk} = \varphi(x_j - x_k)$ e $b_{jk} = \psi(x_j - x_k)$. La matrice $(b_{jk})$ è hermitiana e semidefinita positiva. Per il teorema spettrale $b_{jk} = \sum_l v_{lj} \overline{v_{lk}}$ per opportuni numeri complessi $v_{lj}$. Quindi
$$ \sum_{j, k} a_{jk} b_{jk} \, z_j \overline{z_k} = \sum_l \sum_{j, k} a_{jk} \, (z_j v_{lj}) \, \overline{(z_k v_{lk})} \ge 0 . $$
Quindi $\varphi\psi$ è definita positiva, e lo è ogni potenza $\varphi^n$. Le somme parziali di $e^\varphi = \sum_n \frac{\varphi^n}{n!}$ sono definite positive, e lo è anche il loro limite.
:::

::: solution exr:pont-which
- $\cos^2 2\pi x = \frac12 + \frac12 \cos 4\pi x$ è definita positiva, con la misura $\frac12 \delta_0 + \frac14 (\delta_2 + \delta_{-2})$.
- $\frac{1}{1 + x^2}$ è definita positiva, con la densità $\pi e^{-2\pi|\xi|}$. Infatti $2\pi \int_0^\infty e^{-2\pi\xi} \cos 2\pi x\xi \, d\xi = \frac{1}{1 + x^2}$.
- $e^{-x^4}$ non lo è. Supponi che $\nu$ la rappresenti. Allora $\int \frac{4 \sin^2 \pi x\xi}{x^2} \, d\nu(\xi) = \frac{2 - 2e^{-x^4}}{x^2}$, che tende a $0$ per $x \to 0$. Per il lemma di Fatou $\int 4\pi^2 \xi^2 \, d\nu(\xi) = 0$, quindi $\nu$ è un multiplo di $\delta_0$ e la funzione sarebbe costante.
- $\varphi(x) = \cos 2\pi x - \frac12$ non lo è. Vale $\varphi(0) = \frac12$ e $\varphi(\frac12) = -\frac32$, in contraddizione con l'@eq:pont-positive-bound.
:::

::: hint exr:pont-dual-examples
Nella parte 1 qualche $a > 0$ soddisfa $\int_0^a \chi \ne 0$, altrimenti $\chi = 0$ quasi ovunque. Poi usa la prima formula nella dimostrazione del @thm:pont-dual-examples. Nella parte 2 prendi una base di $\mathbb{R}$ su $\mathbb{Q}$ che contenga $1$. La base dà un'applicazione $\mathbb{Q}$-lineare $g \colon \mathbb{R} \to \mathbb{Q}$ con $g(1) = 0$ e $g \ne 0$, quindi $g$ è suriettiva. Allora $\chi = e^{2\pi i g}$ vale $1$ su $\mathbb{Q}$. Se fosse continua, varrebbe $1$ ovunque, ma $g(x) = \frac12$ per qualche $x$.
:::

::: hint exr:pont-compact-discrete
Nella parte 1 lo spazio $L^2(G)$ è separabile, e per l'@eq:pont-orthogonal i caratteri formano un sistema ortonormale. Nella parte 2 siano $x_1, x_2, \dots$ i punti di $G$. Dimostra che $d(\chi, \psi) = \sum_k 2^{-k} |\chi(x_k) - \psi(x_k)|$ è una metrica per la topologia della convergenza in ogni punto.
:::

::: hint exr:pont-plancherel
Le combinazioni lineari finite di caratteri formano un'algebra che contiene le costanti ed è chiusa per coniugio. Per il teorema di Stone-Weierstrass è densa in $C(G)$, quindi i caratteri formano una base ortonormale di $L^2(G)$. Questo dà l'@eq:pont-plancherel, e l'applicazione è suriettiva perché si può ottenere ogni famiglia di coefficienti a quadrato sommabile. Se $\sum |\hat f(\chi)| < \infty$, la serie $\sum \hat f(\chi) \chi$ converge uniformemente a una funzione con trasformata $\hat f$. Una funzione di $L^1(G)$ con trasformata $0$ è nulla, poiché il suo integrale per ogni funzione continua vale $0$.
:::

::: hint exr:pont-duality
Sia $K = \hat{\hat G}$. È compatto, e $x \mapsto e_x$ è un omeomorfismo da $G$ su un sottogruppo chiuso $A$ di $K$. Per $\gamma \in \hat G$ poni $E_\gamma(\omega) = \omega(\gamma)$ su $K$. Le funzioni $E_\gamma$ separano i punti di $K$, quindi le loro combinazioni lineari sono dense in $C(K)$. Per $\gamma \ne 1$ l'integrale di $E_\gamma$ è $0$ rispetto alla misura di Haar di $K$, e anche rispetto a quella di $A$. Quindi le due misure di massa $1$ coincidono. Se $A \ne K$, una funzione continua $g \ge 0$ con $g = 0$ su $A$ e $g \ne 0$ porta a una contraddizione.
:::

::: hint exr:pont-krein
La forma $\langle z, w \rangle = \sum_{j,k} \varphi(x_j - x_k) z_j \overline{w_k}$ su $\mathbb{C}^3$ per i punti $x, y, 0$ è semidefinita positiva. Applica la disuguaglianza di Cauchy-Schwarz a $z = (1, -1, 0)$ e $w = (0, 0, 1)$. Il secondo membro dell'enunciato dipende solo da $x - y$.
:::

::: hint exr:pont-pontryagin
1. Estendi un carattere da $H$ a $H + \mathbb{Z}x$. Se $n \ge 1$ è il più piccolo numero con $nx \in H$, il valore in $x$ è una radice $n$-esima di $\chi(nx)$; se non c'è nessun $n$ di questo tipo, va bene un valore qualsiasi. Poi usa il lemma di Zorn. Le funzioni $e_x$ separano i punti del gruppo compatto $\hat G$, quindi le loro combinazioni lineari sono dense in $C(\hat G)$. Per l'@eq:pont-orthogonal un altro carattere di $\hat G$ sarebbe ortogonale a tutte loro.
2. Il nucleo $f(x - y)$ è continuo su $G \times G$. Gli autospazi con autovalori $\ne 0$ hanno dimensione finita. Le traslazioni agiscono su questi spazi con operatori unitari che commutano tra loro, e un autovettore comune è un multiplo di un carattere. Se tutti i caratteri valgono $1$ in $x$, allora $\tau_x(f * g) = f * g$ per tutte queste $f$ e ogni $g$. Fai tendere $g$ a una massa unitaria, e scegli $f$ con supporto piccolo intorno a $0$.
:::

::: hint exr:pont-weil
1. Per $F \in C_c(G/H)$ prendi $g \ge 0$ in $C_c(G)$ con $g^\flat > 0$ sul supporto di $F$, e dividi $g \cdot (F \circ \pi)$ per $g^\flat \circ \pi$. Il funzionale $f^\flat \mapsto \int_G f$ è ben definito, poiché $\int_G u \cdot (f^\flat \circ \pi) = \int_G f \cdot (u^\flat \circ \pi)$. Scegli $u$ con $u^\flat = 1$ sull'immagine del supporto di $f$.
2. La trasformata di $f^\flat$ su $\widehat{G/H} \cong H^\perp$ è la restrizione di $\hat f$. L'inversione per $f^\flat$ in $0$ è la formula $\int_H f = \int_{H^\perp} \hat f$. Prendi $f \in C_c(G)$ con $\hat f$ integrabile su $H^\perp$.
:::

::: solution exr:pont-scaling-compute
Gli errori massimi, calcolati con il test del pacchetto, sono:

| $N$ | $16$ | $64$ | $256$ | $1024$ |
| --- | --- | --- | --- | --- |
| Gaussiana | $2.7 \cdot 10^{-6}$ | sotto $10^{-14}$ | sotto $10^{-14}$ | sotto $10^{-14}$ |
| $e^{-\lvert x \rvert}$ | $0.26167$ | $0.03408$ | $0.00123$ | $0.00029$ |

Ci sono due errori. La somma omette i punti con $|x| \ge \frac{\sqrt N}{2}$. La somma su tutti i punti $jh$ è $\sum_m \hat f(\xi + m\sqrt N)$ per la formula di somma di Poisson, mentre serve solo $m = 0$. Per la gaussiana entrambi gli errori sono dell'ordine di $e^{-\pi N/4}$. Questo numero vale $3.5 \cdot 10^{-6}$ per $N = 16$ e meno di $10^{-21}$ per $N = 64$.

Per $e^{-|x|}$ i punti omessi danno un errore di al più circa $2 e^{-\sqrt N / 2}$, che è piccolo per $N = 1024$. L'altro errore è massimo in $\xi = -\frac{\sqrt N}{2}$. Con $\hat f(\xi) \approx \frac{1}{2\pi^2 \xi^2}$ vale circa
$$ \frac{1}{2\pi^2 N} \sum_{m \ne 0} \frac{1}{(m - \frac12)^2} = \frac{\pi^2 - 4}{2\pi^2 N} \approx \frac{0.297}{N} , $$
poiché $\sum_{m \in \mathbb{Z}} (m - \frac12)^{-2} = \pi^2$.
:::

::: solution exr:pont-lean
In Mathlib `AddChar G ℂ` è il gruppo dei caratteri di un gruppo abeliano finito $G$, e `AddChar.doubleDualEmb` è l'applicazione $x \mapsto e_x$.

```lean
import Mathlib.Analysis.Fourier.FiniteAbelian.PontryaginDuality

example (G : Type*) [AddCommGroup G] [Finite G] :
    Function.Bijective
      fun x : G => (AddChar.doubleDualEmb x : AddChar (AddChar G ℂ) ℂ) :=
  AddChar.doubleDualEmb_bijective

example (G : Type*) [AddCommGroup G] (x : G) (χ : AddChar G ℂ) :
    (AddChar.doubleDualEmb x : AddChar (AddChar G ℂ) ℂ) χ = χ x :=
  AddChar.doubleDualEmb_apply x χ
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
