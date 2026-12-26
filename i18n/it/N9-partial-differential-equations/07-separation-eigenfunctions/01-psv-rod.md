---
title: La barra e la corda
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/01-psv-rod.md
source_hash: "4b85af8a"
translator: agent
reviewed_by: ""
---

## Prodotti

Prendi una barra $0 < x < L$ con entrambe le estremità a temperatura $0$. Esiste una soluzione di $u_t = u_{xx}$ che conserva la forma e cambia solo in grandezza? Poni $u(x, t) = X(x) T(t)$, con $X$ e $T$ non nulli. Allora $X T' = X'' T$, e dove $u \ne 0$ possiamo dividere:
$$ \frac{T'(t)}{T(t)} = \frac{X''(x)}{X(x)} = -\lambda . $$ {#eq:psv-separated}
Il primo membro non dipende da $x$ e il secondo non dipende da $t$, quindi entrambi sono uguali a una costante, che chiamiamo $-\lambda$. Un'equazione alle derivate parziali si è trasformata in due equazioni differenziali ordinarie, $-X'' = \lambda X$ e $T' = -\lambda T$. Le estremità richiedono $X(0) = X(L) = 0$. Per la @prop:bvp-dirichlet-eigen deve essere
$$ \lambda = \Big( \frac{k\pi}{L} \Big)^2 , \qquad X(x) = \sin \frac{k\pi x}{L} , \qquad k = 1, 2, 3, \dots , $$ {#eq:psv-rod-modes}
a meno di un fattore costante, e $T = e^{-\lambda t}$.

::: definition def:psv-separation (Separazione delle variabili) {lean="none: an informal description of a method, not a definition to state"}
Il metodo di **separazione delle variabili**, per un'equazione lineare con condizioni al bordo omogenee, ha due parti. Prima trova tutte le soluzioni che sono prodotti di funzioni di meno variabili. Poi scrivi una soluzione generale come somma, finita o infinita, di questi prodotti.
:::

Le altre due equazioni modello della @sec:pcl-models si separano nello stesso modo, con le stesse funzioni $X$.

- Per la corda, $u_{tt} = c^2 u_{xx}$ dà $T'' = -c^2 \lambda T$, quindi $T = a \cos \omega t + b \sin \omega t$ con $\omega = \frac{ck\pi}{L}$.
- Per la piastra, $u_{xx} + u_{yy} = 0$ con $u = X(x) Y(y)$ dà $Y'' = \lambda Y$, quindi $Y = a \cosh \frac{k\pi y}{L} + b \sinh \frac{k\pi y}{L}$.

Le somme finite di prodotti sono facili da verificare. Il lavoro di questo capitolo sta nella seconda parte del metodo: quali dati sono somme di prodotti, e la somma infinita risolve il problema?

## Calore in una barra

Sia $g$ continua su $[0, L]$ con $g(0) = g(L) = 0$. Cerchiamo $u$ con
$$ u_t = u_{xx} \ \ (0 < x < L, \ t > 0) , \qquad u(0, t) = u(L, t) = 0 , \qquad u(x, 0) = g(x) . $$ {#eq:psv-rod}
I coefficienti dei seni di $g$ e la serie di prodotti sono
$$ b_k = \frac2L \int_0^L g(x) \sin \frac{k\pi x}{L} \, dx , \qquad u(x, t) = \sum_{k=1}^\infty b_k \, e^{-(k\pi/L)^2 t} \sin \frac{k\pi x}{L} \quad (t > 0) . $$ {#eq:psv-rod-series}
C'è una difficoltà per $t = 0$. La serie $\sum_k b_k \sin \frac{k\pi x}{L}$ di una funzione continua può non convergere in ogni punto. Quindi non possiamo porre $t = 0$ nella formula. Ci aiuta il principio del massimo.

::: theorem thm:psv-rod (Calore in una barra) {lean="none: Mathlib has no solution of the heat equation on an interval by a Fourier sine series with differentiation term by term"}
Sia $g$ continua su $[0, L]$ con $g(0) = g(L) = 0$, e sia $u$ data dall'@eq:psv-rod-series per $t > 0$ e da $u(x, 0) = g(x)$.

1. La funzione $u$ ha derivate continue di ogni ordine su $[0, L] \times (0, \infty)$. Si calcolano termine per termine, e $u_t = u_{xx}$. Inoltre $u = 0$ per $x = 0$ e $x = L$.
2. La funzione $u$ è continua su $[0, L] \times [0, \infty)$.
3. Sia $T > 0$. Nella classe delle funzioni continue su $[0, L] \times [0, T]$ con $u_t$, $u_x$, $u_{xx}$ continue su $(0, L) \times (0, T]$, il problema dell'@eq:psv-rod ha questa unica soluzione. Se $u_1$ e $u_2$ sono le soluzioni per i dati $g_1$ e $g_2$, allora $\max |u_1 - u_2| = \max |g_1 - g_2|$.
:::

::: proof
Il piano: per $t > 0$ deriviamo termine per termine. Per la continuità in $t = 0$ approssimiamo $g$ con somme finite di seni, per le quali non ci sono dubbi, e trasportiamo l'approssimazione ai tempi successivi con il principio del massimo.

*Parte 1.* Vale $|b_k| \le 2M$ con $M = \max |g|$. Sia $t \ge \tau > 0$. Ogni derivata del termine numero $k$ è al più $2M (k\pi/L)^m e^{-(k\pi/L)^2 \tau}$ per un $m$, e la somma di questi numeri su $k$ è finita. Quindi la serie e tutte le sue serie derivate convergono uniformemente su $[0, L] \times [\tau, \infty)$, e la derivazione termine per termine è lecita. Ogni termine risolve l'equazione ed è $0$ a entrambe le estremità.

*Parte 2, approssimazione.* Prolunga $g$ a una funzione dispari su $[-L, L]$, e poi a una funzione $G$ su $\mathbb{R}$ di periodo $2L$. Poiché $g(0) = g(L) = 0$, $G$ è continua. Per il teorema di Fejér (@thm:fejr-fejer, sulla circonferenza di lunghezza $2L$) le medie di Fejér di $G$ convergono a $G$ uniformemente. La funzione $G$ è dispari, quindi la sua serie di Fourier contiene solo seni, con coefficienti $b_k$. Le sue medie di Fejér sono
$$ g_N(x) = \sum_{k=1}^{N} \Big( 1 - \frac{k}{N+1} \Big) b_k \sin \frac{k\pi x}{L} . $$ {#eq:psv-fejer}
La somma finita $v_N(x, t) = \sum_{k \le N} \big( 1 - \frac{k}{N+1} \big) b_k \, e^{-(k\pi/L)^2 t} \sin \frac{k\pi x}{L}$ è regolare su $\mathbb{R}^2$. Risolve l'equazione del calore con valori $0$ alle estremità e dato iniziale $g_N$.

*Parte 2, passaggio a tempi successivi.* Per ogni $T > 0$ il principio del massimo (@thm:pht-maximum) per $v_N - v_M$ e $v_M - v_N$ dà
$$ \max_{[0, L] \times [0, T]} |v_N - v_M| \le \max_{[0, L]} |g_N - g_M| . $$
Il secondo membro tende a $0$ per $N, M \to \infty$. Quindi $v_N$ converge uniformemente su $[0, L] \times [0, T]$, e il limite $v$ è continuo, con $v(x, 0) = \lim g_N(x) = g(x)$. Fissa $t > 0$ e $x$. Il termine numero $k$ di $v_N(x, t)$ tende al termine numero $k$ dell'@eq:psv-rod-series per $N \to \infty$, ed è al più $2M e^{-(k\pi/L)^2 t}$ per ogni $N$. La somma di questi limiti è finita, quindi si può passare al limite termine per termine, e $v(x, t) = u(x, t)$. Quindi $u = v$ è continua.

*Parte 3.* Questo è il @cor:pht-uniqueness-bounded per $U = (0, L)$, applicato a $u_1$ e $u_2$. Il massimo al primo membro è almeno quello al secondo, poiché $t = 0$ è incluso.
:::

::: example ex:psv-ice (Una barra con entrambe le estremità nel ghiaccio)
Sia $L = 1$ e $g(x) = 4x(1 - x)$, quindi la temperatura massima iniziale è $1$. Due integrazioni per parti danno $b_k = \frac{32}{(k\pi)^3}$ per $k$ dispari e $b_k = 0$ per $k$ pari. La temperatura al centro è
$$ u\big( \tfrac12, t \big) = \frac{32}{\pi^3} \Big( e^{-\pi^2 t} - \frac{1}{27} e^{-9\pi^2 t} + \frac{1}{125} e^{-25\pi^2 t} - \cdots \Big) . $$
Per $t = 0.1$ il primo termine è $0.38465$ e il secondo è circa $-5 \cdot 10^{-6}$. Quindi conta solo il primo termine, e il centro si è raffreddato a $0.01$ quando $e^{-\pi^2 t} = 0.01 \cdot \frac{\pi^3}{32}$, cioè per $t = 0.470$. Nell'@ex:pht-rod il principio del massimo ha dato il tempo sicuro $t \ge 2.01$ senza usare una serie. Per una barra di ferro di lunghezza $1$ m con diffusività $2.3 \cdot 10^{-5}$ m²/s, il tempo $0.470$ corrisponde a $0.470 / (2.3 \cdot 10^{-5}) = 20400$ secondi, cioè $5.7$ ore.
:::

## La corda

Una corda di lunghezza $L$ è fissata a entrambe le estremità. Parte con lo spostamento $g$ e la velocità $h$:
$$ u_{tt} = c^2 u_{xx} , \qquad u(0, t) = u(L, t) = 0 , \qquad u(x, 0) = g(x) , \quad u_t(x, 0) = h(x) . $$ {#eq:psv-string}
Qui nessun fattore rende piccoli i termini per $k$ grande, quindi la regolarità deve venire dai dati.

::: proposition prop:psv-string (La corda con dati regolari) {lean="none: Mathlib has no solution of the wave equation on an interval by a Fourier sine series with differentiation term by term"}
Sia $g$ di classe $C^2$ e $h$ di classe $C^1$ su $[0, L]$, con le condizioni di compatibilità $g = g'' = h = 0$ in $x = 0$ e $x = L$. Siano $a_k$ e $b_k$ i coefficienti dei seni di $g$ e $h$, e $\omega_k = \frac{ck\pi}{L}$. Allora
$$ u(x, t) = \sum_{k=1}^\infty \Big( a_k \cos \omega_k t + \frac{b_k}{\omega_k} \sin \omega_k t \Big) \sin \frac{k\pi x}{L} $$ {#eq:psv-string-series}
converge assolutamente e uniformemente su $[0, L] \times \mathbb{R}$, dove è di classe $C^2$, e risolve l'@eq:psv-string.
:::

::: proof
Siano $G$ e $H$ i prolungamenti dispari di $g$ e $h$ di periodo $2L$. Per le condizioni di compatibilità, $G$ è di classe $C^2$ e $H$ è di classe $C^1$ su $\mathbb{R}$. L'integrazione per parti, due volte per $g$ e una volta per $h$, mostra che $k^2 a_k$ e $k b_k$ sono limitati. Quindi $\sum |a_k|$ e $\sum \frac{|b_k|}{\omega_k}$ sono finite, e l'@eq:psv-string-series converge assolutamente e uniformemente.

Una serie di Fourier che converge uniformemente ha come somma la funzione continua a cui appartiene. Quindi $G(x) = \sum a_k \sin \frac{k\pi x}{L}$ su $\mathbb{R}$. Sia $P$ la primitiva di $H$ la cui media su un periodo è $0$. È periodica perché $H$ è dispari, e $P(x) = -\sum b_k \frac{L}{k\pi} \cos \frac{k\pi x}{L}$. Ora usa $2 \sin A \cos B = \sin(A + B) + \sin(A - B)$ e $2 \sin A \sin B = \cos(A - B) - \cos(A + B)$ in ogni termine:
$$ u(x, t) = \frac{G(x + ct) + G(x - ct)}{2} + \frac{P(x + ct) - P(x - ct)}{2c} . $$ {#eq:psv-dalembert}
Il secondo membro è di classe $C^2$. Due derivate in $t$ danno $c^2$ volte due derivate in $x$. Per $t = 0$ è $G$, e la sua derivata in $t$ è $P' = H$. Ogni termine della serie è $0$ agli estremi.
:::

Le condizioni di compatibilità non si possono togliere. Una soluzione di classe $C^2$ ha $u_{tt} = 0$ alle estremità, quindi lì $c^2 g'' = 0$. La formula dell'@eq:psv-dalembert è quella di d'Alembert: la corda è somma di due onde che corrono verso destra e verso sinistra e tornano indietro dalle estremità. Ogni termine ha frequenza $\frac{\omega_k}{2\pi} = k \cdot \frac{c}{2L}$, un multiplo della più bassa. Quindi tutti i moti della corda hanno il periodo comune $\frac{2L}{c}$, e sentiamo una nota ben definita.

## Altre estremità, altre barre

A un'estremità isolata non scorre calore, quindi $u_x = 0$. Con due estremità isolate le funzioni sono $\cos \frac{k\pi x}{L}$ con $k \ge 0$ (@prop:bvp-dirichlet-eigen), e l'@exr:psv-insulated risolve questo caso. Per una barra il cui materiale varia da punto a punto l'equazione è $w u_t = (p u_x)_x - q u$. I prodotti portano a un problema di Sturm-Liouville regolare
$$ -(p X')' + q X = \lambda w X $$
con condizioni a entrambe le estremità. Per il @thm:strm-expansion le sue autofunzioni $\varphi_k$ sviluppano ogni funzione $g$ di classe $C^2$ che soddisfa queste condizioni, con convergenza assoluta e uniforme, e $u = \sum c_k e^{-\lambda_k t} \varphi_k(x)$.

::: check chk:psv-rod
1. Trova tutti i prodotti che risolvono $u_t = u_{xx} - u$ su $0 < x < \pi$ con $u = 0$ a entrambe le estremità.
2. Una barra di lunghezza $L$ impiega un tempo $\tau$ per raffreddarsi al centro da $1$ a $0.01$. Quanto impiega una barra di lunghezza $2L$, partendo dalla stessa forma?
3. In quale punto della dimostrazione del @thm:psv-rod si usa che $g(0) = g(L) = 0$?
4. La serie dell'@eq:psv-string-series dà una soluzione di classe $C^2$ per $g(x) = x(L - x)$ e $h = 0$?
:::
