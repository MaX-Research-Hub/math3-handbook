---
title: Funzioni definite positive
source: content/N8-fourier-analysis/10-pontryagin-duality/05-pont-positive-definite.md
source_hash: "d4abb9c4"
translator: agent
reviewed_by: ""
---

Nell'@ex:pont-decay le trasformate sono positive, quindi $f$ è una somma o un integrale di caratteri con pesi positivi. Questa sezione descrive funzioni di questo tipo senza la trasformata.

::: definition def:pont-positive-definite (Funzione definita positiva)
Sia $G$ un gruppo abeliano. Una funzione $\varphi \colon G \to \mathbb{C}$ è una **funzione definita positiva** se
$$ \sum_{j, k = 1}^{m} \varphi(x_j - x_k) \, z_j \, \overline{z_k} \ge 0 \qquad \text{per ogni }  m \ge 1 , \; x_1, \dots, x_m \in G , \; z_1, \dots, z_m \in \mathbb{C} . $$ {#eq:pont-positive-definite}
:::

::: lean def:pont-positive-definite
:::

Per $m = 1$ ottieni $\varphi(0) \ge 0$. La matrice relativa ai punti $x, 0$ è hermitiana, con determinante maggiore o uguale a $0$, quindi
$$ \varphi(-x) = \overline{\varphi(x)} , \qquad |\varphi(x)| \le \varphi(0) . $$ {#eq:pont-positive-bound}
Ogni carattere è definito positivo, poiché la somma è $\big| \sum_j z_j \chi(x_j) \big|^2$. Le somme e i multipli positivi di funzioni definite positive sono definiti positivi, e così anche i limiti puntuali. Per $f \in C_c(G)$ la funzione $f * f^*$ è definita positiva, perché
$$ \sum_{j, k} (f * f^*)(x_j - x_k) \, z_j \overline{z_k} = \int_G \Big| \sum_j z_j f(x_j + y) \Big|^2 dy . $$ {#eq:pont-square}

::: proposition prop:pont-positive-measure (Trasformate di misure positive) {lean="none: Mathlib has no Fourier-Stieltjes transform of measures on a group"}
Sia $G$ un gruppo LCA e $\nu$ una misura di Radon positiva finita su $\hat G$. Allora
$$ \varphi(x) = \int_{\hat G} \chi(x) \, d\nu(\chi) $$ {#eq:pont-measure}
è una funzione continua definita positiva su $G$ con $\varphi(0) = \nu(\hat G)$.
:::

::: proof
La somma nell'@eq:pont-positive-definite è $\int_{\hat G} \big| \sum_j z_j \chi(x_j) \big|^2 d\nu(\chi) \ge 0$. Per la continuità in $x$ sia $\varepsilon > 0$ e scegli un compatto $C \subseteq \hat G$ con $\nu(\hat G \setminus C) < \varepsilon$. La funzione $(\chi, y) \mapsto \chi(y)$ è continua su $\hat G \times G$ per il @thm:fsp-evaluation. Per il lemma del tubo, $x$ ha un intorno $U$ tale che $|\chi(y) - \chi(x)| < \varepsilon$ per $\chi \in C$ e $y \in U$. Quindi $|\varphi(y) - \varphi(x)| \le \varepsilon \nu(\hat G) + 2\varepsilon$ su $U$.
:::

::: example ex:pont-positive (Funzioni sulla retta)
1. La funzione $\cos 2\pi a x$ è definita positiva, con la misura $\frac12(\delta_a + \delta_{-a})$. Lo è anche $e^{-|x|}$, con la densità $\frac{2}{1 + 4\pi^2\xi^2}$ dell'@ex:pont-decay, per inversione.
2. La funzione a tenda $\max(0, 1 - |x|)$ è $f * f^*$ con $f = 1$ su $[0, 1]$ e $0$ altrove, quindi è definita positiva per l'@eq:pont-square. La sua trasformata è $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2 \ge 0$.
3. La funzione $\varphi$ con $\varphi(x) = 1$ per $|x| \le 1$ e $0$ altrove non è definita positiva. Per i punti $0, 1, 2$ la matrice è $\begin{pmatrix} 1 & 1 & 0 \\ 1 & 1 & 1 \\ 0 & 1 & 1 \end{pmatrix}$, con determinante $-1$.
:::

La @fig:pont-positive-definite confronta gli esempi 2 e 3.

::: figure fig:pont-positive-definite {fig=n8-pont-positive-definite width=0.95}
In alto: la funzione a tenda $\max(0, 1 - |x|)$ e la sua trasformata $\big( \frac{\sin \pi\xi}{\pi\xi} \big)^2$, che non è mai negativa. In basso: la funzione rettangolare di semiampiezza $1$ e la sua trasformata $\frac{\sin 2\pi\xi}{\pi\xi}$. Le parti sotto zero sono in ombra. Il valore minimo è $-0.4345$.
:::

## Teorema di Bochner

Per $G = \mathbb{Z}$ il viceversa della @prop:pont-positive-measure è il teorema di Herglotz (@thm:ltwo-herglotz). Lì $c_n = \int_{\mathbb{T}} e^{-in\theta} d\mu(\theta)$, quindi $\nu$ è l'immagine di $\mu$ con $\theta \mapsto -\theta$. Per $\mathbb{R}^n$ il viceversa è dovuto a Bochner [@bochner1932].

::: theorem thm:pont-bochner (Teorema di Bochner) {lean="none: Mathlib has no Bochner theorem"}
Sia $\varphi$ una funzione continua su $\mathbb{R}^n$. Allora $\varphi$ è definita positiva se e solo se esiste una misura di Borel positiva finita $\nu$ su $\mathbb{R}^n$ tale che
$$ \varphi(x) = \int_{\mathbb{R}^n} e^{2\pi i x \cdot \xi} \, d\nu(\xi) \qquad \text{per ogni }  x \in \mathbb{R}^n . $$ {#eq:pont-bochner}
La misura è unica e $\nu(\mathbb{R}^n) = \varphi(0)$.
:::

::: proof
Moltiplichiamo $\varphi$ per una gaussiana, invertiamo, prendiamo un limite debole\* e controlliamo che non si perda massa. Gli integrali senza limiti sono su $\mathbb{R}^n$, e $\mathcal{S}$, $C_0$, $C_c$ sono spazi di funzioni su $\mathbb{R}^n$. Un'implicazione è la @prop:pont-positive-measure. Sia $\varphi$ continua e definita positiva. Se $\varphi(0) = 0$, allora $\varphi = 0$, quindi possiamo supporre $\varphi(0) = 1$. Per $\varepsilon > 0$ sia $\varphi_\varepsilon(x) = \varphi(x) e^{-\pi \varepsilon |x|^2}$. Questa funzione è continua e integrabile.

Passo 1: $\varphi_\varepsilon$ è definita positiva. Per il @thm:ftr-gaussian, $e^{-\pi\varepsilon|x|^2} = \int g(\xi) e^{2\pi i x \cdot \xi} \, d\xi$ con una funzione $g > 0$. Quindi la somma nell'@eq:pont-positive-definite per $\varphi_\varepsilon$ è l'integrale in $\xi$ di $g(\xi)$ per la somma relativa a $\varphi$ con i numeri $z_j e^{2\pi i x_j \cdot \xi}$. Queste somme sono tutte maggiori o uguali a $0$.

Passo 2: $\hat \varphi_\varepsilon \ge 0$. Sia $Q = [0, R]^n$. L'integrale doppio
$$ \frac{1}{R^n} \int_Q \int_Q \varphi_\varepsilon(x - y) \, e^{-2\pi i (x - y) \cdot \xi} \, dx \, dy = \int \varphi_\varepsilon(t) \, e^{-2\pi i t \cdot \xi} \prod_{j=1}^n \max\Big( 0, 1 - \frac{|t_j|}{R} \Big) \, dt $$
è un limite di somme di Riemann $\sum_{j,k} \varphi_\varepsilon(x_j - x_k) z_j \overline{z_k}$ con $z_j = c \, e^{-2\pi i x_j \cdot \xi}$, quindi è maggiore o uguale a $0$. Al crescere di $R$ il secondo membro tende a $\hat \varphi_\varepsilon(\xi)$ per la convergenza dominata.

Passo 3: $\hat\varphi_\varepsilon$ è integrabile, con $\int \hat\varphi_\varepsilon = 1$. Per la formula di moltiplicazione (@thm:ftr-multiplication) e il @thm:ftr-gaussian, per $\delta > 0$,
$$ \int \hat\varphi_\varepsilon(\xi) \, e^{-\pi \delta |\xi|^2} \, d\xi = \int \varphi_\varepsilon(x) \, \delta^{-n/2} e^{-\pi |x|^2 / \delta} \, dx \le 1 , $$
poiché $|\varphi_\varepsilon| \le 1$. Fai tendere $\delta \to 0$. Per la convergenza monotona $\int \hat\varphi_\varepsilon \le 1$. Quindi l'inversione (@thm:ftr-inversion) si applica alla funzione continua $\varphi_\varepsilon$, e
$$ \varphi_\varepsilon(x) = \int e^{2\pi i x \cdot \xi} \, d\nu_\varepsilon(\xi) , \qquad d\nu_\varepsilon = \hat\varphi_\varepsilon(\xi) \, d\xi . $$ {#eq:pont-regularized}
Per $x = 0$ ottieni $\nu_\varepsilon(\mathbb{R}^n) = 1$.

Passo 4: un limite delle misure. I funzionali $g \mapsto \int g \, d\nu_{1/j}$, $j \ge 1$, appartengono alla palla unitaria del duale di $C_0$, che è compatto nella topologia debole\* (@thm:wtop-alaoglu). Per il @thm:tcpt-fip le chiusure degli insiemi $\{\nu_{1/i} : i \ge j\}$ hanno un punto comune $\Lambda$. Quindi per un numero finito di $g \in C_0$ esistono valori di $j$ arbitrariamente grandi per cui ciascun $\Lambda g$ è vicino a $\int g \, d\nu_{1/j}$ quanto si vuole. In particolare $\Lambda g \ge 0$ per $g \ge 0$. Per il teorema di Riesz (@thm:rmk-riesz) esiste una misura positiva $\nu$ con $\Lambda g = \int g \, d\nu$ per $g \in C_c$. Vale $\nu(\mathbb{R}^n) \le 1$, e la formula vale su $C_0$.

Passo 5: $\nu$ rappresenta $\varphi$. Sia $f \in \mathcal{S}$ e $\check f(\xi) = \int f(x) e^{2\pi i x \cdot \xi} \, dx$, una funzione in $C_0$. Per l'@eq:pont-regularized e il teorema di Fubini $\int f \varphi_{1/j} = \int \check f \, d\nu_{1/j}$. Il primo membro tende a $\int f \varphi$, e il secondo si avvicina quanto si vuole a $\int \check f \, d\nu$ per valori di $j$ arbitrariamente grandi. Quindi
$$ \int f(x) \varphi(x) \, dx = \int \check f \, d\nu = \int f(x) \, \psi(x) \, dx , \qquad \psi(x) = \int e^{2\pi i x \cdot \xi} \, d\nu(\xi) . $$ {#eq:pont-test}
Questo vale per ogni $f \in \mathcal{S}$, quindi $\varphi = \psi$ quasi ovunque.

Passo 6: non si perde massa. Il passo 4 dà solo $\nu(\mathbb{R}^n) \le 1$. Ma $\varphi$ è continua, e lo è anche $\psi$ per la @prop:pont-positive-measure. Quindi $\varphi = \psi$ ovunque, e per $x = 0$ ottieni $\nu(\mathbb{R}^n) = \psi(0) = \varphi(0) = 1$.

Se due misure rappresentano $\varphi$, allora l'@eq:pont-test mostra che danno lo stesso integrale a $\check f$ per ogni $f \in \mathcal{S}$. Queste funzioni sono tutte $\mathcal{S}$, e sono dense in $C_0$. Quindi le misure coincidono per il @thm:rmk-riesz.
:::

La continuità è necessaria. Sia $\varphi(0) = 1$ e $\varphi(x) = 0$ per $x \ne 0$. Per punti distinti la matrice nell'@eq:pont-positive-definite è l'identità, quindi $\varphi$ è definita positiva. Non è continua, quindi per la @prop:pont-positive-measure nessuna misura la rappresenta.

Il teorema vale per ogni gruppo LCA $G$. Una funzione continua è definita positiva se e solo se ha la forma dell'@eq:pont-measure per una misura di Radon positiva finita $\nu$ su $\hat G$, e $\nu$ è unica. La dimostrazione è in [@weil1940]; noi non la diamo.

## Un test su un gruppo finito

Su $\mathbb{Z}/N\mathbb{Z}$ il teorema diventa un calcolo. Sia $Z(l) = \sum_j z_j e^{2\pi i jl/N}$. La formula di inversione, cioè l'@eq:fagr-inversion, dà
$$ \sum_{j, k} f(j - k) \, z_j \overline{z_k} = \frac1N \sum_{l=0}^{N-1} \hat f(l) \, |Z(l)|^2 , \qquad \hat f(l) = \sum_j f(j) e^{-2\pi i jl/N} . $$ {#eq:pont-finite-positive}
Poiché $z \mapsto Z$ è una biiezione di $\mathbb{C}^N$, $f$ è definita positiva se e solo se $\hat f(l) \ge 0$ per ogni $l$.

::: algorithm alg:pont-positive (Controllo della definita positività su $\mathbb{Z}/N\mathbb{Z}$)
1. in ingresso i valori $f(0), \dots, f(N - 1)$ e una tolleranza $\eta \ge 0$.
2. Per $l = 0, \dots, N - 1$ calcola $\hat f(l)$. Se $|\operatorname{Im} \hat f(l)| > \eta$ oppure $\operatorname{Re} \hat f(l) < -\eta$, restituisci falso.
3. Restituisci vero.
:::

```go file=examples/N8/lca/lca.go region=positive
for l := range f {
    c := at(f, l)
    if math.Abs(imag(c)) > tol || real(c) < -tol {
        return false
    }
}
return true
```

Per $f(j) = e^{-|j|}$ su $\mathbb{Z}/64\mathbb{Z}$, con $|j|$ la distanza da $0$, il valore minimo di $\hat f$ è $0.4621$, e il test restituisce vero. Per la funzione rettangolare $f(j) = 1$ per $|j| \le 8$ e $0$ altrove il valore minimo è $-3.5300$, e il test restituisce falso.

::: check chk:pont-positive-definite
1. Dimostra che una funzione definita positiva con $\varphi(0) = 0$ si annulla ovunque.
2. $\sin 2\pi x$ è definita positiva su $\mathbb{R}$?
3. Quale misura corrisponde alla funzione definita positiva $\varphi = 1$ su $\mathbb{R}$?
:::
