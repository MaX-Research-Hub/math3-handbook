---
title: Misure e successioni definite positive
source: content/N8-fourier-analysis/03-l2-theory/06-ltwo-measures.md
source_hash: "7a585f84"
translator: agent
reviewed_by: ""
---

Un coefficiente di Fourier è un integrale di $e^{-in\theta}$, e l'integrale si può fare rispetto a una misura invece che a $f(\theta) \, d\theta / 2\pi$. La circonferenza $\mathbb{T}$ è uno spazio metrico compatto, quindi ogni misura di Borel finita su $\mathbb{T}$ è una misura di Radon (@thm:rmk-regular). Una misura complessa su $\mathbb{T}$ è $\mu = \nu_1 + i \nu_2$ con $\nu_1, \nu_2$ misure con segno (@def:radn-signed) sugli insiemi di Borel, e $\int f \, d\mu = \int f \, d\nu_1 + i \int f \, d\nu_2$.

::: definition def:ltwo-fourier-stieltjes (Coefficienti di Fourier-Stieltjes) {lean="none: Mathlib has no Fourier-Stieltjes coefficients of complex measures on the circle"}
Sia $\mu$ una misura complessa su $\mathbb{T}$. I suoi **coefficienti di Fourier-Stieltjes** sono
$$ \hat\mu(n) = \int_{\mathbb{T}} e^{-in\theta} \, d\mu(\theta) , \qquad n \in \mathbb{Z} . $$
:::

Non c'è il fattore $\frac{1}{2\pi}$. Se $d\mu = f(\theta) \, d\theta / 2\pi$ con $f \in L^1(\mathbb{T})$, allora $\hat\mu(n) = \hat f(n)$. I coefficienti sono limitati, con $|\hat\mu(n)| \le |\nu_1|(\mathbb{T}) + |\nu_2|(\mathbb{T})$, e $|\hat\mu(n)| \le \mu(\mathbb{T}) = \hat\mu(0)$ per una $\mu$ positiva. Non è necessario che tendano a $0$. La misura di Dirac $\delta_a$ ha $\hat\delta_a(n) = e^{-ina}$, di modulo $1$ per ogni $n$, quindi il lemma di Riemann-Lebesgue (@thm:fser-riemann-lebesgue) non vale per le misure. La @fig:ltwo-measure mostra una misura con due atomi.

::: figure fig:ltwo-measure {fig=n8-ltwo-measure width=0.95}
(a) La misura $\mu = \delta_0 + \delta_{\pi/2}$, due atomi di massa $1$. (b) I moduli $|\hat\mu(n)| = |1 + (-i)^n|$ per $|n| \le 12$. I valori $2, \sqrt 2, 0, \sqrt 2$ si ripetono con periodo $4$ e non decrescono.
:::

I coefficienti determinano la misura, come determinano una funzione integrabile (@thm:fser-uniqueness).

::: proposition prop:ltwo-measure-unique (Unicità per le misure) {lean="none: Mathlib has no Fourier-Stieltjes coefficients of complex measures"}
Se $\mu$ è una misura complessa su $\mathbb{T}$ con $\hat\mu(n) = 0$ per ogni $n$, allora $\mu = 0$.
:::

::: proof
Per linearità $\int p \, d\mu = 0$ per ogni polinomio trigonometrico $p$. Sia $f$ continua su $\mathbb{T}$. Le sue medie di Fejér $\sigma_N f$ convergono a $f$ uniformemente per la parte 1 del @thm:fejr-fejer, e
$$ \Big| \int f \, d\mu \Big| = \Big| \int (f - \sigma_N f) \, d\mu \Big| \le \lVert f - \sigma_N f \rVert_\infty \big( |\nu_1|(\mathbb{T}) + |\nu_2|(\mathbb{T}) \big) \to 0 . $$
Per $f$ reale, la parte reale e la parte immaginaria danno $\int f \, d\nu_1 = \int f \, d\nu_2 = 0$. Per l'unicità nel @thm:rmk-dual, $\nu_1 = \nu_2 = 0$.
:::

Per il @thm:rmk-dual, applicato alla parte reale e a quella immaginaria, i funzionali lineari limitati su $C(\mathbb{T})$ sono le applicazioni $f \mapsto \int f \, d\mu$. Quindi le misure complesse formano lo spazio duale di $C(\mathbb{T})$, e $\hat\mu(n)$ è il valore del funzionale in $e_{-n}$. Quali successioni sono i coefficienti di una misura positiva? La risposta è una condizione di positività su matrici finite.

::: definition def:ltwo-positive-definite (Successione definita positiva)
Una successione $(c_n)_{n \in \mathbb{Z}}$ di numeri complessi è una **successione definita positiva** se
$$ \sum_{j, k = 0}^{N} c_{j-k} \, z_j \, \overline{z_k} \ge 0 \qquad \text{per ogni } N \ge 0 \text{ e tutti gli } z_0, \dots, z_N \in \mathbb{C} . $$
:::

::: lean def:ltwo-positive-definite
:::

Quindi ogni matrice di Toeplitz $(c_{j-k})_{j,k=0}^{N}$ è semidefinita positiva. Con $N = 0$ ottieni $c_0 \ge 0$. Poiché la forma è reale, le matrici sono hermitiane, quindi $c_{-m} = \overline{c_m}$. La matrice $2 \times 2$ degli indici $0$ e $m$ ha determinante $c_0^2 - |c_m|^2 \ge 0$, quindi $|c_m| \le c_0$.

::: theorem thm:ltwo-herglotz (Teorema di Herglotz) {lean="none: Mathlib has no positive definite sequences and no Herglotz theorem"}
Una successione $(c_n)_{n \in \mathbb{Z}}$ è definita positiva se e solo se esiste una misura di Borel positiva finita $\mu$ su $\mathbb{T}$ con $\hat\mu(n) = c_n$ per ogni $n$. Questa misura è unica, e $\mu(\mathbb{T}) = c_0$.
:::

Questo è il **teorema di Herglotz** [@herglotz1911]. Un'implicazione è un calcolo. L'altra costruisce la misura come limite delle densità positive $p_N$ qui sotto, che sono le medie di Fejér della serie formale $\sum c_n e_n$. Il limite è un funzionale positivo su $C(\mathbb{T})$, e il @thm:rmk-riesz lo trasforma in una misura.

::: proof
Sia $\mu$ una misura positiva finita con $\hat\mu = c$. Poiché $e^{-i(j-k)\theta} = e^{-ij\theta} \, \overline{e^{-ik\theta}}$,
$$ \sum_{j,k=0}^{N} c_{j-k} \, z_j \, \overline{z_k} = \int_{\mathbb{T}} \Big| \sum_{j=0}^{N} z_j e^{-ij\theta} \Big|^2 d\mu(\theta) \ge 0 . $$
Per questa implicazione le medie di Fejér non servono.

Viceversa, sia $c$ definita positiva. Prendi $z_j = e^{ij\theta}$ e dividi per $N + 1$. Ogni $n$ con $|n| \le N$ compare come $j - k$ per $N + 1 - |n|$ coppie, quindi
$$ p_N(\theta) = \frac{1}{N+1} \sum_{j,k=0}^{N} c_{j-k} \, e^{i(j-k)\theta} = \sum_{|n| \le N} \Big( 1 - \frac{|n|}{N+1} \Big) c_n e^{in\theta} \ge 0 . $$
Questi sono i pesi del nucleo di Fejér nella parte 2 della @prop:fejr-fejer-formula. Per $f \in C(\mathbb{T})$ sia $\Lambda_N f = \frac{1}{2\pi} \int_{-\pi}^{\pi} f p_N$. Allora $\Lambda_N$ è positivo, $\Lambda_N 1 = c_0$, e $|\Lambda_N f| \le c_0 \lVert f \rVert_\infty$. Per ogni $n$, $\Lambda_N e_{-n} = (1 - \frac{|n|}{N+1}) c_n \to c_n$, quindi $\Lambda_N p$ converge per ogni polinomio trigonometrico $p$.

Ora passa al limite debole\*. Sia $f \in C(\mathbb{T})$ e $\varepsilon > 0$. Per la parte 1 del @thm:fejr-fejer esiste un polinomio trigonometrico $p$ con $\lVert f - p \rVert_\infty < \varepsilon$. Allora
$$ |\Lambda_N f - \Lambda_M f| \le 2 c_0 \varepsilon + |\Lambda_N p - \Lambda_M p| , $$
che è inferiore a $(2 c_0 + 1) \varepsilon$ per $N$ e $M$ grandi. Quindi $\Lambda f = \lim_N \Lambda_N f$ esiste, e $\Lambda_N \to \Lambda$ nella topologia debole\* del duale di $C(\mathbb{T})$ (@def:wtop-weak-star). Il limite $\Lambda$ è lineare e positivo, e $\Lambda e_{-n} = c_n$.

Sulle funzioni continue reali, $\Lambda$ è un funzionale lineare positivo, e $\mathbb{T}$ è compatto. Per il @thm:rmk-riesz esiste una misura di Radon $\mu$ con $\Lambda f = \int f \, d\mu$ per $f$ reale, quindi per $f$ complessa per linearità. Allora $\mu(\mathbb{T}) = \Lambda 1 = c_0$ e $\hat\mu(n) = \Lambda e_{-n} = c_n$. Se due misure positive finite hanno i coefficienti $c_n$, la loro differenza ha coefficienti nulli, e la @prop:ltwo-measure-unique mostra che sono uguali.
:::

La successione $c_n = (1 - \frac{|n|}{4})^{+}$, uguale a $0$ per $|n| \ge 4$, ha $\sum_n c_n e^{in\theta} = F_3(\theta)$, il nucleo di Fejér della @def:fejr-fejer-kernel. Poiché $F_3 \ge 0$, la successione è definita positiva, con $d\mu = F_3(\theta) \, d\theta / 2\pi$ (@fig:ltwo-herglotz). Analogamente i coefficienti $r^{|n|}$ del nucleo di Poisson danno una successione definita positiva (@exr:ltwo-poisson-positive).

::: figure fig:ltwo-herglotz {fig=n8-ltwo-herglotz width=0.95}
(a) La successione definita positiva $c_n = (1 - |n|/4)^{+}$ per $|n| \le 6$. (b) La sua misura ha densità $F_3 \ge 0$, con $F_3(0) = 4$ e zeri in $\pm \pi/2$ e $\pi$.
:::

::: check chk:ltwo-measures
1. Calcola $\hat\delta_\pi(n)$. La successione $((-1)^n)$ è definita positiva?
2. Sia $c_0 = c_1 = c_{-1} = 1$ e $c_n = 0$ altrimenti. Calcola la forma della @def:ltwo-positive-definite con $N = 2$ e $z = (1, -1, 1)$. La successione $c$ è quella dei coefficienti di una misura positiva?
3. Quale misura ha $\hat\mu(n) = 1$ per ogni $n$?
:::
