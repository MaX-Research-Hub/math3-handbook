---
title: Il metodo di Perron
source: content/N10-dynamical-systems/03-stable-manifolds/04-stm-perron.md
source_hash: "d426dc31"
translator: agent
reviewed_by: ""
---

Il metodo di Hadamard muove grafici interi. Il metodo di Perron lavora con singole orbite [@perron1929]. Un punto appartiene alla varietà stabile quando la sua orbita in avanti resta limitata, e le orbite limitate sono le soluzioni di un'equazione in cui la parte instabile è una somma che viene dal futuro. N4 usava questa idea per un punto di sella di un flusso nel piano (@prop:lzn-planar-saddle). Qui dà la varietà stabile di un'applicazione in qualsiasi dimensione e completa così la dimostrazione del teorema della varietà stabile per i flussi.

## Orbite come punti fissi

Supponi che $f = A + F$ soddisfi l'@eq:stm-small. Una successione $(x_k)_{k \ge 0}$ è un'orbita quando $x_{k+1} = A x_k + F(x_k)$ per ogni $k$. Nella parte stabile questa è una ricorrenza da percorrere in avanti, e la somma dei passi dà $x_{k,s} = A_s^k x_{0,s} + \sum_{i < k} A_s^{k-1-i} F_s(x_i)$. Nella parte instabile ricava $x_{k,u} = A_u^{-1}(x_{k+1,u} - F_u(x_k))$ e percorri la ricorrenza all'indietro, dal futuro. Dopo $m$ passi,
$$ x_{k,u} = A_u^{-m} x_{k+m,u} - \sum_{j=0}^{m-1} A_u^{-(j+1)} F_u(x_{k+j}) . $$
Se l'orbita è limitata, il primo termine tende a $0$ per $m \to \infty$, poiché $\lVert A_u^{-m} \rVert \le \lambda^m$. Quindi un'orbita limitata con $x_{0,s} = \xi$ soddisfa
$$ x_k = A_s^k \xi + \sum_{i=0}^{k-1} A_s^{k-1-i} F_s(x_i) - \sum_{j \ge 0} A_u^{-(j+1)} F_u(x_{k+j}) \qquad (k \ge 0) , $$ {#eq:stm-sum}
dove i primi due termini stanno in $E^s$ e l'ultimo in $E^u$. Viceversa, una soluzione limitata dell'@eq:stm-sum è un'orbita, come si verifica calcolando $x_{k+1} - A x_k$.

::: proposition prop:stm-perron (Equazione di somma di Perron)
Supponi che valga l'@eq:stm-small e, per $\xi \in E^s$, sia $T_\xi$ l'applicazione che manda una successione limitata $(x_k)$ nel secondo membro dell'@eq:stm-sum. Allora $T_\xi$ è una contrazione dello spazio $\ell^\infty$ delle successioni limitate in $\mathbb{R}^n$, con costante $\delta / (1 - \lambda) < \frac12$. Il suo punto fisso $x(\xi)$ è l'unica orbita limitata con parte stabile $\xi$ in $k = 0$, e l'insieme dei punti con orbita in avanti limitata è il grafico di
$$ \psi(\xi) = -\sum_{j \ge 0} A_u^{-(j+1)} F_u\big( x(\xi)_j \big) , $$ {#eq:stm-perron-psi}
un'applicazione da $E^s$ a $E^u$ con $\psi(0) = 0$ e costante di Lipschitz $1$. Per ogni $\theta$ con $\lambda + \delta < \theta < 1$ esiste una costante $C$ tale che $\lVert x(\xi)_k \rVert \le C \theta^k \lVert \xi \rVert$.
:::

::: proof
Per successioni limitate $x$ e $y$, le parti stabili di $T_\xi x - T_\xi y$ hanno norma al più $\sum_{i < k} \lambda^{k-1-i} \delta \lVert x - y \rVert_\infty \le \frac{\delta}{1 - \lambda} \lVert x - y \rVert_\infty$, e le parti instabili al più $\sum_{j \ge 0} \lambda^{j+1} \delta \lVert x - y \rVert_\infty \le \frac{\lambda\delta}{1 - \lambda} \lVert x - y \rVert_\infty$. Con la norma del massimo la costante è $\delta / (1 - \lambda)$, che è minore di $\frac12$ per l'@eq:stm-small. Per il @thm:cmap-banach, $T_\xi$ ha uno e un solo punto fisso, che per la discussione sopra è l'unica orbita limitata con parte stabile $\xi$. Il suo punto iniziale è $\xi + \psi(\xi)$.

Gli operatori $T_\xi$ e $T_\eta$ differiscono per il termine $A_s^k(\xi - \eta)$, di norma al più $\lVert \xi - \eta \rVert$, quindi $\lVert x(\xi) - x(\eta) \rVert_\infty \le \lVert \xi - \eta \rVert + \frac12 \lVert x(\xi) - x(\eta) \rVert_\infty$, e $\lVert x(\xi) - x(\eta) \rVert_\infty \le 2 \lVert \xi - \eta \rVert$. Allora l'@eq:stm-perron-psi dà $\lVert \psi(\xi) - \psi(\eta) \rVert \le \frac{\lambda\delta}{1 - \lambda} \cdot 2 \lVert \xi - \eta \rVert \le \lVert \xi - \eta \rVert$. Poiché $T_0$ lascia fissa la successione nulla, $\psi(0) = 0$.

Per il decadimento, usa la norma $\lVert x \rVert_\theta = \sup_k \theta^{-k} \lVert x_k \rVert$. Le stesse somme, con i pesi, danno per questa norma una costante di $T_\xi$ al più uguale a $\delta / (\theta - \lambda) < 1$, e $\theta^{-k} \lVert A_s^k \xi \rVert \le \lVert \xi \rVert$. Quindi $T_\xi$ ha un punto fisso con $\lVert x \rVert_\theta < \infty$, che è $x(\xi)$, e $\lVert x(\xi) \rVert_\theta \le \lVert \xi \rVert / \big( 1 - \delta / (\theta - \lambda) \big)$.
:::

Per l'applicazione della @prop:stm-parabola, $F = (0, -\frac74 x^2)$ non ha parte stabile, quindi $x_k = \xi / 2^k$ e la somma dà tutta l'orbita in un colpo solo:
$$ y_k = \sum_{j \ge 0} 2^{-(j+1)} \cdot \frac74 \cdot \frac{\xi^2}{4^{k+j}} = \frac{7 \xi^2}{8 \cdot 4^k} \sum_{j \ge 0} 8^{-j} = \frac{\xi^2}{4^k} = x_k^2 . $$
Quando $F_u$ dipende anche dalla coordinata instabile, il punto fisso va trovato per iterazione. La @fig:stm-perron mostra le prime iterate $T_\xi^m(0)$ per un'applicazione di questo tipo.

::: figure fig:stm-perron {fig=n10-stm-perron panels=2 width=1.0}
Metodo di Perron per $f(x, y) = (x/2, \, 2y - x^2 + y^2)$. (a) La varietà stabile del punto $0$, calcolata dall'@eq:stm-perron-psi (in colore), e l'orbita di $x(\xi)$ per $\xi = 0.8$. (b) Le parti instabili riscalate $4^k y_k$ delle successioni $T_\xi^m(0)$ per $m = 1, 2, 3, 4$ (dal chiaro allo scuro) e del punto fisso (in colore), per $k = 0, \dots, 7$. Tendono a $\frac47 \xi^2$, quindi $y_k$ decade come $4^{-k}$, e convergono al crescere di $m$.
:::

## Flussi

::: theorem thm:stm-stable-manifold-flows (Teorema della varietà stabile per i flussi)
Il @thm:lzn-stable-manifold è vero. Sia $p$ un equilibrio iperbolico di $x' = f(x)$ con $f$ di classe $C^k$, $k \ge 1$. L'insieme stabile locale in una palla piccola attorno a $p$ è il grafico di un'applicazione $\psi$ di classe $C^k$ da un intorno di $0$ in $E^s$ a $E^u$, con $\psi(0) = 0$ e $D\psi(0) = 0$. Le soluzioni su questo insieme tendono a $p$ con rapidità esponenziale.
:::

::: proof
Porta $p$ in $0$ e scrivi $z' = Bz + G(z)$. Per il @lem:lzn-adapted, applicato alle restrizioni di $B$ e $-B$ a $E^s$ e $E^u$, esistono norme su $E^s$ e $E^u$ e un $\alpha > 0$ tali che $\lVert e^{tB} v \rVert \le e^{-\alpha t} \lVert v \rVert$ per $v \in E^s$ e $\lVert e^{-tB} v \rVert \le e^{-\alpha t} \lVert v \rVert$ per $v \in E^u$, per ogni $t \ge 0$. Tronca $G$ come nella @prop:hgr-cutoff, in modo che abbia costante di Lipschitz $\delta \le \alpha / 4$ su tutto $\mathbb{R}^n$.

*Esistenza.* La variazione delle costanti trasforma le soluzioni limitate con parte stabile $\xi$ in $t = 0$ nei punti fissi di
$$ T_\xi(z)(t) = e^{tB} \xi + \int_0^t e^{(t - \tau) B} G_s(z(\tau)) \, d\tau - \int_t^\infty e^{(t - \tau) B} G_u(z(\tau)) \, d\tau $$ {#eq:stm-perron-flow}
sulle applicazioni continue limitate da $[0, \infty)$ a $\mathbb{R}^n$, l'analogo integrale dell'@eq:stm-sum. La dimostrazione della @prop:lzn-planar-saddle funziona con $\alpha$ al posto dei due tassi e con le norme sopra al posto dei valori assoluti. $T_\xi$ è una contrazione con costante $\delta / \alpha \le \frac14$, il suo punto fisso $z_\xi$ è l'unica soluzione limitata, le soluzioni limitate partono dal grafico di $\psi(\xi) = -\int_0^\infty e^{-\tau B} G_u(z_\xi(\tau)) \, d\tau$, e $\lVert z_\xi(t) \rVert \le 2 e^{-\alpha t / 2} \lVert \xi \rVert$.

*Regolarità.* L'applicazione al tempo uno $\varphi_1$ del sistema troncato è un diffeomorfismo di classe $C^k$ per il @thm:dep-differentiable, con punto fisso iperbolico $0$ e $D\varphi_1(0) = e^B$ (@prop:hgr-time-one), i cui sottospazi stabile e instabile sono $E^s$ ed $E^u$. Per il @thm:stm-smooth il suo insieme stabile locale in una palla piccola $B_r$ è il grafico di un'applicazione di classe $C^k$ su $E^s$, tangente a $E^s$. Un punto di quell'insieme ha un'orbita limitata sotto $\varphi_1$, e per la disuguaglianza di Grönwall (@thm:dep-gronwall) su ogni intervallo $[m, m + 1]$ la sua soluzione non supera un multiplo fisso del suo valore in $m$. Quindi la soluzione è limitata e il punto appartiene al grafico di $\psi$. Viceversa, un punto $\xi + \psi(\xi)$ con $\lVert \xi \rVert < r/2$ soddisfa $\lVert z_\xi(t) \rVert < r$ per ogni $t \ge 0$, quindi appartiene all'insieme stabile locale di $\varphi_1$. I due insiemi sono grafici su $E^s$, quindi vicino a $0$ l'applicazione $\psi$ coincide con un'applicazione di classe $C^k$ tangente a $E^s$.
:::

La dimostrazione per i flussi usa il teorema per le applicazioni, attraverso l'applicazione al tempo uno, per ottenere la regolarità. Potremmo ottenerla direttamente dall'@eq:stm-perron-flow, poiché il punto fisso di una contrazione che dipende liscamente da un parametro dipende liscamente dal parametro. Questa strada richiede la derivabilità di $z \mapsto G \circ z$ su uno spazio di funzioni, che è l'argomento della @prop:bder-superposition.

::: check chk:stm-perron
1. Ricava la parte instabile dell'@eq:stm-sum per $m = 2$ da $x_{k+1} = A x_k + F(x_k)$.
2. Per $f(x, y) = (x/2, \, 2y + x^2)$, risolvi l'@eq:stm-sum e trova l'insieme stabile.
3. Perché il metodo non funziona per un'orbita non limitata? Quale passaggio del ragionamento non regge più?
:::
