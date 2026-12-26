---
title: Il semispazio
source: content/N9-partial-differential-equations/04-green-poisson/03-pgn-half-space.md
source_hash: "f1ae449b"
translator: agent
reviewed_by: ""
---

## Una carica e la sua immagine

Sia $\mathbb{R}^n_+ = \{ x \in \mathbb{R}^n : x_n > 0 \}$. Una carica si trova in $x \in \mathbb{R}^n_+$, e il piano di bordo è un conduttore a potenziale $0$. Cerchiamo una funzione armonica nel semispazio e uguale a $\Phi(y - x)$ sul piano. Sia
$$ x^* = (x_1, \dots, x_{n-1}, -x_n) $$
l'immagine speculare di $x$. Un punto $y$ del piano ha la stessa distanza da $x$ e da $x^*$. Quindi $\Phi(y - x^*)$ assume i valori giusti sul piano. La sua singolarità è in $x^*$, fuori dal semispazio. Questo è il **metodo delle immagini**: si sostituisce il conduttore con cariche esterne alla regione (@fig:pgn-images).

::: figure fig:pgn-images {fig=n9-pgn-images width=0.95}
(a) La carica $+1$ in $x$ e la sua immagine $-1$ in $x^*$, con le curve equipotenziali nel semipiano superiore. Sul piano i due potenziali si cancellano. (b) Il nucleo di Poisson del semipiano rispetto a $y$, per punti alle quote $1$, $\frac12$ e $\frac14$. Sotto ogni curva l'area è $1$.
:::

Definiamo
$$ G(x, y) = \Phi(y - x) - \Phi(y - x^*) , \qquad x \in \mathbb{R}^n_+ , \ y \in \overline{\mathbb{R}^n_+} , \ y \ne x . $$ {#eq:pgn-half-space-green}
Il semispazio non è limitato, quindi la @def:pgn-green non lo comprende. Ma $G$ ha le stesse proprietà. Si annulla per $y_n = 0$. È positiva all'interno, perché $y$ è più vicino a $x$ che a $x^*$ e $\Phi$ decresce con la distanza. È simmetrica, poiché $|y - x^*| = |y^* - x|$. Per ogni $n \ge 2$ tende a $0$ per $|y| \to \infty$.

La normale esterna è $-e_n$, quindi $-\partial_\nu G$ è la derivata di $G$ rispetto a $y_n$. Per l'@eq:pgn-gradient, per $y_n = 0$,
$$ -\partial_\nu G(x, y) = \frac{x_n}{n\omega_n |x - y|^n} + \frac{x_n}{n\omega_n |x^* - y|^n} = \frac{2 x_n}{n \omega_n |x - y|^n} . $$ {#eq:pgn-half-space-kernel}
Chiamiamo questa funzione $P(x, y)$, con $x \in \mathbb{R}^n_+$ e $y \in \mathbb{R}^{n-1}$ come punto del piano. Qui $-P(x, y)$ è la densità di carica che $x$ induce sul piano.

## Formula di Poisson

L'@eq:pgn-green-solution suggerisce la soluzione $\int P(x, y) g(y) \, dy$. La formula non è stata dimostrata per un insieme non limitato, quindi verifichiamo direttamente il risultato.

La massa totale del nucleo è $1$. Per vederlo, poni $y = x' + x_n w$ con $x' = (x_1, \dots, x_{n-1})$. I fattori $x_n$ si cancellano, e le coordinate polari in $\mathbb{R}^{n-1}$ con $|w| = \tan\theta$ danno
$$ \int_{\mathbb{R}^{n-1}} P(x, y) \, dy = \frac{2}{n\omega_n} \int_{\mathbb{R}^{n-1}} \frac{dw}{(1 + |w|^2)^{n/2}} = \frac{2 (n - 1) \omega_{n-1}}{n \omega_n} \int_0^{\pi/2} \sin^{n-2}\theta \, d\theta . $$ {#eq:pgn-half-space-mass}
Sia $W_m = \int_0^{\pi/2} \sin^m \theta \, d\theta$. Le fette della palla unitaria danno $\omega_n = 2\omega_{n-1} W_n$, e l'integrazione per parti dà $n W_n = (n - 1) W_{n-2}$. Quindi $n \omega_n = 2 (n - 1) \omega_{n-1} W_{n-2}$, e la massa è $1$.

::: proposition prop:pgn-half-space (Formula di Poisson per il semispazio) {lean="none: Mathlib has no Poisson kernel of the half-space and no boundary limits of its integral"}
Sia $g$ limitata e continua su $\mathbb{R}^{n-1}$, e sia
$$ u(x) = \int_{\mathbb{R}^{n-1}} P(x, y) \, g(y) \, dy = \frac{2 x_n}{n\omega_n} \int_{\mathbb{R}^{n-1}} \frac{g(y)}{|x - y|^n} \, dy , \qquad x_n > 0 . $$ {#eq:pgn-half-space-formula}
Allora $u$ è armonica su $\mathbb{R}^n_+$, $|u| \le \sup |g|$, e $u(x) \to g(y_0)$ per $x \to (y_0, 0)$, per ogni $y_0 \in \mathbb{R}^{n-1}$. Tra le funzioni limitate, questa è l'unica funzione armonica su $\mathbb{R}^n_+$ con questi valori al bordo.
:::

La dimostrazione è l'oggetto dell'@exr:pgn-half-space. La parte di esistenza ha gli stessi passi della dimostrazione del @thm:pgn-poisson-ball per la palla, che la sezione successiva dà per intero. La parte di unicità usa la @prop:pgn-reflection, la cui dimostrazione dipende dalla formula per la palla e non da questa sezione.

Senza la parola «limitata» l'affermazione è falsa: la funzione $x_n$ è armonica, ed è $0$ sul piano.

::: example ex:pgn-half-plane (Il semipiano)
Per $n = 2$ vale $n\omega_n = 2\pi$. La funzione di Green del semipiano superiore e il suo nucleo di Poisson sono
$$ G(x, y) = \frac{1}{2\pi} \log \frac{|y - x^*|}{|y - x|} , \qquad P(x, y) = \frac{1}{\pi} \, \frac{x_2}{(x_1 - y)^2 + x_2^2} . $$ {#eq:pgn-half-plane}
Sia la semiretta $y > 0$ del bordo a temperatura $1$, e la semiretta $y < 0$ a temperatura $0$. L'integrale è $u = \frac12 + \frac1\pi \arctan \frac{x_1}{x_2}$. Questo è $1 - \frac{\theta}{\pi}$ con l'angolo polare $\theta$ di $x$. La funzione $g$ ha un salto in $0$, e lì $u$ non ha limite: lungo ogni semiretta da $0$ ha un valore costante diverso. In tutti gli altri punti del bordo $u$ prende i valori di $g$.
:::

## Più di uno specchio

Due conduttori ad angolo retto richiedono tre immagini.

::: example ex:pgn-quarter-plane (Il quarto di piano)
Sia $Q = \{ x_1 > 0, \ x_2 > 0 \}$ e $x = (a, b) \in Q$. Poni la carica $-1$ in $(a, -b)$ per rendere il potenziale $0$ sull'asse $x_2 = 0$. Questo guasta l'altro asse. Poni $-1$ in $(-a, b)$ e $+1$ in $(-a, -b)$. I due assi sono ora assi di simmetria sui quali i quattro potenziali si cancellano a coppie. Quindi
$$ G(x, y) = \frac{1}{2\pi} \log \frac{|y - (a, -b)| \, |y - (-a, b)|}{|y - (a, b)| \, |y - (-a, -b)|} . $$ {#eq:pgn-quarter-plane}
Per $x = (1, 1)$ e $y = (2, 1)$ questo è $\frac{1}{2\pi} \log \frac{\sqrt5 \cdot 3}{1 \cdot \sqrt{13}} = 0.0988$. Nel semipiano $x_2 > 0$ il valore è $\frac{1}{2\pi} \log \sqrt5 = 0.1281$. La seconda parete fredda lo abbassa.
:::

Un angolo di $60°$ richiede cinque immagini, e un angolo $\frac{\pi}{k}$ richiede $2k - 1$. Per la maggior parte degli angoli le immagini non finiscono mai, oppure una di loro cade nella regione stessa. Per una striscia tra due piani c'è una serie infinita di immagini.

::: check chk:pgn-half-space
1. Una carica unitaria si trova all'altezza $a$ sopra un piano conduttore in $\mathbb{R}^3$. In quale punto la densità di carica sul piano è massima in valore assoluto, e quanto vale lì?
2. Quanto vale $\int_{|y| < x_n} P(x, y) \, dy$ per $x = (0, x_n)$ e $n = 2$?
3. Sia $g \to 0$ per $|y| \to \infty$. Dimostra che $u(0, x_n) \to 0$ per $x_n \to \infty$.
:::
