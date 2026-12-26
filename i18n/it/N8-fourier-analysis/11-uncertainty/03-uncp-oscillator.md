---
title: L'oscillatore armonico
source: content/N8-fourier-analysis/11-uncertainty/03-uncp-oscillator.md
source_hash: "f12dac45"
translator: agent
reviewed_by: ""
---

La disuguaglianza di Heisenberg limita un prodotto. Anche la somma $\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2$ ha una minorazione, e questo è un problema di autovalori. Per $f \in \mathcal{S}(\mathbb{R})$ poni
$$ A f = -f'' + 4\pi^2 x^2 f . $$ {#eq:uncp-oscillator}
In meccanica quantistica questo operatore è, a meno delle unità, l'energia di una particella su una molla, e si chiama *oscillatore armonico*. Troviamo i suoi autovalori con due operatori del primo ordine,
$$ C f = xf - \frac{1}{2\pi} f' , \qquad D f = xf + \frac{1}{2\pi} f' . $$ {#eq:uncp-ladder}
Si chiamano operatore di *creazione* e di *annichilazione*. La Sezione 6.4 ha usato $C$ sulle funzioni di Hermite, con $C h_n = \frac{1}{\sqrt{2\pi}} h_{n+1}$, e l'@exr:plch-oscillator dà $D h_n = \frac{2n}{\sqrt{2\pi}} h_{n-1}$.

Poiché $(xf)' = f + x f'$,
$$ C D f = x^2 f - \frac{1}{4\pi^2} f'' - \frac{1}{2\pi} f , \qquad D C f = x^2 f - \frac{1}{4\pi^2} f'' + \frac{1}{2\pi} f . $$ {#eq:uncp-commutator}
Quindi $DC - CD = \frac1\pi I$ e $A = 4\pi^2 CD + 2\pi I = 4\pi^2 DC - 2\pi I$.

::: proposition prop:uncp-oscillator (L'oscillatore) {lean="none: Mathlib has no harmonic oscillator and no Hermite functions"}
Sia $A$ l'operatore dell'@eq:uncp-oscillator su $\mathcal{S}(\mathbb{R})$.

1. $A h_n = 2\pi (2n + 1) h_n$ per $n \ge 0$. Se $A f = \lambda f$ con $f \in \mathcal{S}(\mathbb{R})$ e $f \ne 0$, allora $\lambda = 2\pi(2n + 1)$ per un certo $n$, e $f$ è un multiplo di $h_n$.
2. $\widehat{A f} = A \hat f$ per $f \in \mathcal{S}(\mathbb{R})$.
3. Per $f \in \mathcal{S}(\mathbb{R})$,
$$ \langle f, A f \rangle = 4\pi^2 \big( \lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \big) \ge 2\pi \lVert f \rVert^2 , $$ {#eq:uncp-energy}
con uguaglianza esattamente per i multipli di $h_0 = e^{-\pi x^2}$.
:::

::: proof
Parte 1. Poiché $h_0' = -2\pi x h_0$, vale $D h_0 = 0$ e $A h_0 = 2\pi h_0$. Inoltre $A C = 4\pi^2 C D C + 2\pi C = C (4\pi^2 D C + 2\pi I) = C (A + 4\pi I)$. Quindi se $A h_n = \lambda_n h_n$, allora $A C h_n = (\lambda_n + 4\pi) C h_n$. Poiché $C h_n$ è un multiplo di $h_{n+1}$, l'induzione dà $\lambda_n = 2\pi(2n + 1)$.

L'integrazione per parti dà $\langle f, A g \rangle = \langle A f, g \rangle$ su $\mathcal{S}(\mathbb{R})$. Poiché $\langle f, Af \rangle \ge 0$, un autovalore $\lambda$ è reale. Se $A f = \lambda f$, allora $\lambda \langle h_n, f \rangle = \langle h_n, A f \rangle = \langle A h_n, f \rangle = \lambda_n \langle h_n, f \rangle$. Quindi $f \perp h_n$ per ogni $n$ con $\lambda_n \ne \lambda$. Le funzioni di Hermite sono complete (@thm:plch-hermite-basis), quindi $f \ne 0$ richiede $\lambda = \lambda_n$ per un certo $n$, e allora $f$ è un multiplo di $h_n$.

Parte 2. Per la @prop:ftr-derivative, la trasformata di $-f''$ è $4\pi^2 \xi^2 \hat f$, e quella di $4\pi^2 x^2 f$ è $-\hat f''$. I due termini si scambiano di posto.

Parte 3. L'integrazione per parti dà $\langle f, -f'' \rangle = \lVert f' \rVert^2 = 4\pi^2 \lVert \xi \hat f \rVert^2$. Allo stesso modo $\langle f, C g \rangle = \langle D f, g \rangle$, quindi
$$ \langle f, A f \rangle = 4\pi^2 \langle f, C D f \rangle + 2\pi \lVert f \rVert^2 = 4\pi^2 \lVert D f \rVert^2 + 2\pi \lVert f \rVert^2 . $$
Questo dà la disuguaglianza. L'uguaglianza vuol dire $D f = 0$, cioè $f' = -2\pi x f$, quindi $f = c \, e^{-\pi x^2}$.
:::

Ogni applicazione di $C$ alza l'autovalore di $4\pi$, e ogni applicazione di $D$ lo abbassa di $4\pi$, finché $D h_0 = 0$ arresta la discesa. La @fig:uncp-oscillator mostra i primi quattro livelli. La parte 2 spiega perché $h_n$ è anche autofunzione della trasformata di Fourier. La trasformata commuta con $A$, quindi manda in se stesso l'autospazio di $\lambda_n$, che è una retta.

::: figure fig:uncp-oscillator {fig=n8-uncp-oscillator width=0.75}
La parabola $4\pi^2 x^2$ e i livelli $2\pi, 6\pi, 10\pi, 14\pi$ dell'oscillatore. Sul livello di $n$ sta la funzione di Hermite normalizzata $e_n$, disegnata con il livello come linea dello zero.
:::

## Il livello più basso è la stima di Heisenberg

Entrambe le disuguaglianze dicono la stessa cosa. Poiché $2st \le s^2 + t^2$, l'@eq:uncp-heisenberg dà $\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \ge \frac{1}{2\pi} \lVert f \rVert^2$, che è l'@eq:uncp-energy.

Viceversa, sia $f \in \mathcal{S}(\mathbb{R})$, $f \ne 0$, e $f_t(x) = f(tx)$ per $t > 0$. Un cambio di variabile dà $\lVert f_t \rVert^2 = t^{-1} \lVert f \rVert^2$, $\lVert x f_t \rVert^2 = t^{-3} \lVert xf \rVert^2$ e $\lVert \xi \hat f_t \rVert^2 = t \, \lVert \xi \hat f \rVert^2$. Applica l'@eq:uncp-energy a $f_t$ e moltiplica per $t$:
$$ \frac{\lVert xf \rVert^2}{t^2} + t^2 \, \lVert \xi \hat f \rVert^2 \ge \frac{1}{2\pi} \lVert f \rVert^2 . $$ {#eq:uncp-dilated}
Per $t^2 = \lVert xf \rVert / \lVert \xi \hat f \rVert$ i due termini del primo membro sono uguali, e la loro somma è $2 \lVert xf \rVert \lVert \xi \hat f \rVert$. Questa è la disuguaglianza di Heisenberg. Quindi la sua costante $4\pi$ viene dall'autovalore più basso $2\pi$ dell'oscillatore.

::: check chk:uncp-oscillator
1. Quanto vale $\langle f, A f \rangle$ per $f = e_3$, la funzione di Hermite normalizzata?
2. Calcola $D C h_0$ con l'@eq:uncp-commutator, senza derivate.
3. Per quali $f \in \mathcal{S}(\mathbb{R})$ vale $\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 = \frac{1}{2\pi} \lVert f \rVert^2$?
:::
