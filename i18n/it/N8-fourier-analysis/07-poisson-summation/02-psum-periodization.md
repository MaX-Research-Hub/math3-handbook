---
title: Periodizzazione
source: content/N8-fourier-analysis/07-poisson-summation/02-psum-periodization.md
source_hash: "a784d3b7"
translator: agent
reviewed_by: ""
---

Avvolgi la retta attorno alla circonferenza. I punti che differiscono di un numero intero di giri cadono sullo stesso punto, e i loro valori si sommano.

Questo capitolo usa la circonferenza $\mathbb{R}/\mathbb{Z}$ di lunghezza $1$, con variabile $x$, poiché gli interi sono allora i punti che contano. I capitoli da 1 a 4 usavano l'angolo $\theta = 2\pi x$. Una funzione $F$ di periodo $1$ è la funzione $\theta \mapsto F(\frac{\theta}{2\pi})$ di periodo $2\pi$, e $e^{in\theta}$ diventa $e^{2\pi i n x}$. Per la @def:fser-fourier-coefficient il coefficiente $k$-esimo è
$$ c_k(F) = \int_0^1 F(x) e^{-2\pi i k x} \, dx , $$ {#eq:psum-coefficient}
e la media sulla circonferenza è $\int_0^1 F$. Con questo cambio di variabile, ogni teorema dei capitoli da 1 a 4 si applica alle funzioni di periodo $1$. Nelle Sezioni da 7.2 a 7.6 la notazione $\hat f$ serve solo per la trasformata sulla retta.

::: definition def:psum-periodization (Periodizzazione)
Sia $f \in L^1(\mathbb{R})$. La **periodizzazione** di $f$ è la funzione di periodo $1$
$$ f_{\mathrm{per}}(x) = \sum_{n \in \mathbb{Z}} f(x + n) , $$ {#eq:psum-periodization}
definita in ogni $x$ dove la serie converge assolutamente.
:::

::: lean def:psum-periodization
:::

Il rettangolo $f = \mathbf{1}_{[0, 1)}$ ha $f_{\mathrm{per}} = 1$ ovunque: per ogni $x$ c'è uno e un solo $n$ con $x + n \in [0, 1)$. Anche il triangolo $\Lambda(x) = \max(1 - |x|, 0)$ ha $\Lambda_{\mathrm{per}} = 1$, poiché per $0 \le x < 1$ i due termini non nulli sono $1 - x$ e $x$. Quindi funzioni diverse possono avere la stessa periodizzazione.

La @fig:psum-periodization mostra due gaussiane di integrale $1$. Per quella larga della forma non resta quasi niente. La proposizione seguente dice che cosa resta: i valori di $\hat f$ negli interi.

::: figure fig:psum-periodization {fig=n8-psum-periodization width=0.95}
La gaussiana $f(x) = \frac1\sigma e^{-\pi x^2/\sigma^2}$ (linea tratteggiata) e la sua periodizzazione (linea continua). (a) $\sigma = 0.2$: le copie traslate si sovrappongono pochissimo, e $f_{\mathrm{per}}$ è una fila di gobbe separate di altezza $5$. (b) $\sigma = 1$: le copie si sovrappongono, e $f_{\mathrm{per}}$ resta compresa tra $0.9136$ e $1.0864$.
:::

::: proposition prop:psum-periodization-coefficients (Coefficienti di una periodizzazione) {lean="none: Mathlib has Poisson summation for Schwartz functions but no periodization of an L1 function"}
Sia $f \in L^1(\mathbb{R})$.

1. La serie dell'@eq:psum-periodization converge assolutamente per quasi ogni $x$, e $\int_0^1 |f_{\mathrm{per}}| \le \lVert f \rVert_1$.
2. Per ogni $k \in \mathbb{Z}$, $c_k(f_{\mathrm{per}}) = \hat f(k)$.
3. Supponi che $f$ sia continua e $|f(x)| \le C (1 + |x|)^{-1-\delta}$ per certi $C, \delta > 0$ e per ogni $x$. Allora la serie converge assolutamente in ogni $x$ e uniformemente su $[0, 1]$, e $f_{\mathrm{per}}$ è continua.
:::

::: proof
Parte 1. Per il teorema di Tonelli (@thm:fub-tonelli),
$$ \int_0^1 \sum_{n \in \mathbb{Z}} |f(x + n)| \, dx = \sum_{n \in \mathbb{Z}} \int_n^{n+1} |f(y)| \, dy = \lVert f \rVert_1 < \infty . $$
Quindi la somma dei valori assoluti è finita per quasi ogni $x$, e maggiora $|f_{\mathrm{per}}|$.

Parte 2. La funzione $\sum_n |f(x + n)|$ è integrabile su $[0, 1]$ e maggiora il modulo di tutte le somme parziali. Per la convergenza dominata (@thm:mct-dominated) puoi scambiare la somma e l'integrale. Poiché $e^{-2\pi i k x} = e^{-2\pi i k (x + n)}$,
$$ c_k(f_{\mathrm{per}}) = \sum_{n \in \mathbb{Z}} \int_0^1 f(x + n) e^{-2\pi i k (x + n)} \, dx = \sum_{n \in \mathbb{Z}} \int_n^{n+1} f(y) e^{-2\pi i k y} \, dy = \hat f(k) . $$

Parte 3. Per $0 \le x \le 1$ si ha $|x + n| \ge |n| - 1$, quindi $|f(x + n)| \le C |n|^{-1-\delta}$ per $n \ne 0$. Queste maggiorazioni hanno somma finita. La serie converge uniformemente su $[0, 1]$, e un limite uniforme di funzioni continue è continuo. Se trasli $x$ di un intero, i termini cambiano solo numero, quindi lo stesso vale su ogni intervallo limitato.
:::

La dimostrazione della parte 2 richiede che $e^{-2\pi i k x}$ abbia lo stesso valore in $x$ e in $x + n$, quindi funziona solo per frequenze intere. Tra gli interi, $\hat f$ va perduta: il rettangolo $\mathbf{1}_{[-1/2, 1/2]}$ e il triangolo $\Lambda$ hanno trasformate diverse, $\frac{\sin \pi\xi}{\pi\xi}$ e il suo quadrato, che coincidono in ogni intero.

## Il nucleo del calore è positivo

La Sezione 4.6 ha definito il [[heat-kernel-circle|nucleo del calore sulla circonferenza]] con la sua serie di Fourier, $H_t(\theta) = \sum_n e^{-n^2 t} e^{in\theta}$. La serie non mostra che $H_t > 0$, e quella dimostrazione passava per l'equazione del calore. La periodizzazione lo mostra subito.

::: proposition prop:psum-heat-positive (Il nucleo del calore come somma di gaussiane) {lean="none: Mathlib has no heat kernel on the circle"}
Per $t > 0$ e ogni $\theta$ reale,
$$ H_t(\theta) = \sqrt{\frac{\pi}{t}} \, \sum_{k \in \mathbb{Z}} e^{-(\theta - 2\pi k)^2/(4t)} . $$ {#eq:psum-heat}
In particolare $H_t(\theta) > 0$.
:::

::: proof
Sia $g(x) = \sqrt{\pi/t} \; e^{-\pi^2 x^2/t}$. Questa è $\sqrt{\pi/t} \; e^{-\pi\delta x^2}$ con $\delta = \frac{\pi}{t}$, quindi per il @thm:ftr-gaussian si ha $\hat g(\xi) = \sqrt{\pi/t} \, \sqrt{t/\pi} \; e^{-t\xi^2} = e^{-t\xi^2}$. Per la @prop:psum-periodization-coefficients, $g_{\mathrm{per}}$ è continua con coefficienti $e^{-k^2 t}$. La loro somma è finita, quindi per il @thm:fser-absolute-convergence la serie di Fourier di $g_{\mathrm{per}}$ converge alla funzione in ogni punto, e $g_{\mathrm{per}}(x) = \sum_k e^{-k^2 t} e^{2\pi i k x} = H_t(2\pi x)$. Poni $x = \frac{\theta}{2\pi}$. Allora $\frac{\pi^2 (x + n)^2}{t} = \frac{(\theta + 2\pi n)^2}{4t}$, e con $n = -k$ ottieni l'@eq:psum-heat. Ogni termine è positivo.
:::

La gaussiana $\frac{1}{\sqrt{4\pi t}} e^{-x^2/(4t)}$ è il nucleo del calore della retta (@exr:ftr-heat). Sulla circonferenza si somma il calore che ha fatto $k$ giri, per ogni $k$, come mostra la @fig:psum-heat. Il fattore è $2\pi$ volte più grande perché la media di $H_t$ sulla circonferenza è $1$, non il suo integrale.

::: figure fig:psum-heat {fig=n8-psum-heat width=0.85}
Il nucleo del calore $H_1$ su $[-\pi, \pi]$ (linea continua) come somma delle gaussiane $\sqrt\pi \, e^{-(\theta - 2\pi k)^2/4}$ per $k = -1, 0, 1$ (linee tratteggiate). In $\theta = 0$ la gaussiana centrale dà $1.77245$ di $H_1(0) = 1.77264$. In $\theta = \pi$ due gaussiane danno ciascuna $0.15031$, e insieme $H_1(\pi) = 0.30063$.
:::

Per $t$ grande bastano pochi termini della serie di Fourier, e per $t$ piccolo bastano pochi termini della somma di gaussiane. Con $t = 0.1$ e $\theta = \pi$ i termini della serie di Fourier arrivano in valore assoluto a $1$, e si cancellano fino a un valore dell'ordine di $10^{-10}$. La somma di gaussiane dà questo valore con due termini (@exr:psum-heat-small).

## Il nucleo di Poisson

Lo stesso passaggio applicato alla densità di Cauchy dà il [[poisson-kernel|nucleo di Poisson]] del disco. Per $y > 0$ sia $q_y(x) = \frac{y}{\pi(x^2 + y^2)}$, il nucleo di Poisson del semipiano superiore all'altezza $y$. È $\frac1y C(\frac xy)$ con la densità di Cauchy $C$, quindi per l'@ex:ftr-four e la @prop:ftr-rules si ha $\hat q_y(\xi) = e^{-2\pi y|\xi|}$. Con $r = e^{-2\pi y}$ i coefficienti della periodizzazione sono $r^{|k|}$, come quelli di $P_r$ (@prop:fejr-poisson-good). Quindi, per ogni $x$,
$$ \sum_{n \in \mathbb{Z}} \frac{y}{\pi \big( (x + n)^2 + y^2 \big)} = \sum_{k \in \mathbb{Z}} r^{|k|} e^{2\pi i k x} = \frac{1 - r^2}{1 - 2r \cos 2\pi x + r^2} . $$ {#eq:psum-poisson-kernel}
L'applicazione $z \mapsto e^{2\pi i z}$ avvolge il semipiano attorno al disco privato del centro, e manda l'altezza $y$ nel raggio $r$.

::: check chk:psum-periodization
1. Sia $f = \mathbf{1}_{[0, 5/2)}$. Trova $f_{\mathrm{per}}$ su $[0, 1)$ e controlla che $c_0(f_{\mathrm{per}}) = \hat f(0)$.
2. Sia $f \in L^1(\mathbb{R})$ e $g(x) = f(x - h)$. Esprimi $c_k(g_{\mathrm{per}})$ con $\hat f(k)$.
3. Poni $x = \frac12$ nell'@eq:psum-poisson-kernel e fai tendere $y \to \infty$. Qual è il limite, e perché?
:::
