---
title: La biforcazione di Neimark-Sacker
source: content/N10-dynamical-systems/05-bifurcations/06-bif-neimark-sacker.md
source_hash: "331692fc"
translator: agent
reviewed_by: ""
---

Il terzo modo in cui un punto fisso di un'applicazione del piano perde l'iperbolicità è una coppia di moltiplicatori complessi $\lambda, \bar\lambda$ che attraversano la circonferenza unitaria. Questo è l'analogo per le applicazioni della biforcazione di Hopf, con una differenza. Quello che nasce è una curva chiusa invariante, e l'applicazione su quella curva è un omeomorfismo della circonferenza, le cui orbite possono essere periodiche o dense. Quindi la dinamica dopo la biforcazione è determinata dal numero di rotazione del Capitolo 6.

::: definition def:bif-neimark-sacker (Biforcazione di Neimark-Sacker)
Sia $f(x, \mu)$ una famiglia di applicazioni di $\mathbb{R}^2$ con un punto fisso $p(\mu)$ i cui moltiplicatori sono $\rho(\mu) e^{\pm i\theta(\mu)}$, con $0 < \theta(\mu) < \pi$. La famiglia ha una **biforcazione di Neimark-Sacker** in $\mu_0$ se $\rho(\mu_0) = 1$ e vale quanto segue. Da un lato di $\mu_0$ esiste una curva chiusa invariante attorno a $p(\mu)$ che si riduce a $p(\mu_0)$ per $\mu \to \mu_0$, e dall'altro lato non ce n'è nessuna vicino a $p(\mu_0)$.
:::

## La forma normale

Usa la coordinata complessa $z$ in cui la parte lineare è $z \mapsto \lambda z$. Come nella @sec:bif-normal-forms la seconda variabile è $\bar z$, con moltiplicatore $\bar\lambda$. Sia $\lambda_0 = e^{i\theta_0}$ il moltiplicatore in $\mu_0$. Un monomio $z^p \bar z^q$ nell'equazione per $z$ è risonante quando $\lambda_0 = \lambda_0^p \bar\lambda_0^q = \lambda_0^{p - q}$, cioè $\lambda_0^{p - q - 1} = 1$. Per $p = q + 1$ questo vale sempre, quindi $z|z|^2$ è risonante, come per la biforcazione di Hopf. Per gli altri monomi di grado $2$ e $3$, $p - q - 1$ è uno tra $\pm 1$, $\pm 2$, $-3$ e $-4$. Quindi se
$$ \lambda_0^k \ne 1 \qquad \text{per } k = 1, 2, 3, 4 , $$ {#eq:bif-strong-resonance}
si possono eliminare tutti, e l'applicazione prende la forma
$$ z \mapsto \lambda(\mu) z + c_1(\mu) \, z|z|^2 + O(|z|^4) . $$ {#eq:bif-ns-normal}
I moltiplicatori esclusi $1$, $-1$, $e^{\pm 2\pi i/3}$ e $\pm i$ sono le **risonanze forti**. In coordinate polari $z = re^{i\varphi}$ la forma normale dà
$$ r \mapsto \rho(\mu) r + d(\mu) r^3 + O(r^4) , \qquad \varphi \mapsto \varphi + \theta(\mu) + O(r^2) , $$ {#eq:bif-ns-polar}
con $d(\mu) = \operatorname{Re}(\bar\lambda c_1)/\rho(\mu)$, che vale $\operatorname{Re}(\bar\lambda_0 c_1)$ in $\mu = 0$. Questo viene da $|\lambda z + c_1 z|z|^2| = |\lambda| r \, \big| 1 + (c_1/\lambda) r^2 \big|$.

::: theorem thm:bif-neimark-sacker (Biforcazione di Neimark-Sacker)
Sia $f(x, \mu)$ una famiglia di classe $C^\infty$ di applicazioni di $\mathbb{R}^2$ con $f(0, \mu) = 0$, i cui moltiplicatori in $0$ sono $\rho(\mu) e^{\pm i\theta(\mu)}$ con $\rho(0) = 1$ e $\rho'(0) \ne 0$. Supponi che $\lambda_0 = e^{i\theta(0)}$ soddisfi l'@eq:bif-strong-resonance e che $d(0) \ne 0$ nell'@eq:bif-ns-polar. Allora per $\mu$ piccolo con $\rho'(0)\mu/d(0) < 0$ l'applicazione $f_\mu$ ha un'unica curva chiusa invariante vicino a $0$. La curva circonda $0$, a una distanza dell'ordine di $\sqrt{|\mu|}$, e attira le orbite vicine se $d(0) < 0$ e le respinge se $d(0) > 0$. Per $\mu \ne 0$ piccolo dell'altro segno non esistono curve chiuse invarianti vicino a $0$.
:::

La dimostrazione è in [@kuznetsov2004, Sezioni 4.6 e 4.7]; Neimark annunciò il risultato [@neimark1959], e Sacker lo dimostrò in un articolo che viene dalla sua tesi [@sacker1965]. L'idea è visibile nell'@eq:bif-ns-polar. Senza i termini $O(r^4)$, il raggio non dipende dall'angolo, e $r \mapsto \rho r + d r^3$ ha il punto fisso $r^2 = (1 - \rho)/d$, che è positivo quando $\rho - 1$ e $d$ hanno segni opposti. La circonferenza di questo raggio è invariante, e l'applicazione la ruota di $\theta(\mu) + O(r^2)$. I termini $O(r^4)$ legano $r$ a $\varphi$. Il lavoro della dimostrazione consiste nel mostrare che una curva chiusa sopravvive, come punto fisso di una contrazione su uno spazio di curve $r = R(\varphi)$, nello spirito della trasformazione del grafico della @sec:stm-graph-transform. A differenza della biforcazione di Hopf, non esiste una dimostrazione breve con un'applicazione di Poincaré: il ritorno a un raggio richiede un numero diverso di passi per punti diversi.

## Il moto sulla curva

L'applicazione manda la curva invariante in se stessa e ne conserva l'orientamento, quindi è un omeomorfismo della circonferenza nel senso del Capitolo 6, con un numero di rotazione $\varrho_\mu$ (@def:rotn-rotation-number). Vicino alla biforcazione $\varrho_\mu$ è vicino a $\theta(0)/2\pi$ oppure a $1 - \theta(0)/2\pi$, a seconda del verso in cui l'applicazione ruota. Se $\varrho_\mu$ è irrazionale, $f_\mu$ non ha punti periodici sulla curva (@thm:rotn-rational), e ogni orbita sulla curva la riempie in modo denso, quando la restrizione è abbastanza liscia per il teorema di Denjoy (@thm:rotn-denjoy). Se $\varrho_\mu = p/q$, la curva contiene cicli di periodo $q$, di solito uno attrattivo e uno di tipo sella, e le altre orbite sulla curva tendono ai cicli attrattivi. Mentre $\mu$ si allontana dalla biforcazione, il numero di rotazione cambia e si blocca su ogni valore razionale per un intervallo di $\mu$. In una famiglia con due parametri questi intervalli riempiono regioni come le lingue di Arnold della @def:rotn-tongue. Le lingue nascono sulla curva su cui il modulo $\rho$ dei moltiplicatori è $1$, nei punti in cui $\theta/2\pi = p/q$. Le risonanze forti (@eq:bif-strong-resonance) sono le lingue con $q \le 4$. Vicino alla curva sono così larghe che lì il quadro del teorema non vale.

::: example ex:bif-delayed-logistic (L'applicazione logistica con ritardo)
Un modello di popolazione con ritardo, analizzato in [@kuznetsov2004, Sezione 4.7], è
$$ (x, y) \mapsto \big( y, \, \mu y (1 - x) \big) , $$
l'applicazione logistica in cui il termine di affollamento è preso dalla generazione precedente. Per $\mu > 1$ ha il punto fisso $(p, p)$ con $p = 1 - 1/\mu$, e la matrice jacobiana in questo punto è
$$ \begin{pmatrix} 0 & 1 \\ -\mu p & \mu(1 - p) \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 1 - \mu & 1 \end{pmatrix} . $$
Il suo polinomio caratteristico è $\lambda^2 - \lambda + (\mu - 1)$. Per $\mu > \frac54$ i moltiplicatori sono complessi, con $|\lambda|^2 = \det = \mu - 1$. Attraversano quindi la circonferenza unitaria in $\mu = 2$, con $\rho(\mu) = \sqrt{\mu - 1}$, $\rho'(2) = \frac12$, e $\lambda^2 - \lambda + 1 = 0$ dà $\lambda_0 = e^{\pm i\pi/3}$. Poiché $\lambda_0^6 = 1$ ma $\lambda_0^k \ne 1$ per $k \le 4$, la condizione dell'@eq:bif-strong-resonance è soddisfatta. Numericamente, per $\mu$ leggermente maggiore di $2$ le orbite vicino a $(p, p)$ si avvicinano a una curva invariante, quindi $d(0) < 0$ e la biforcazione è supercritica (@fig:bif-neimark-sacker). Le orbite ruotano attorno a $(p, p)$ in senso orario. La frazione di giro per passo, misurata in senso orario, vicino a $\theta_0/2\pi = \frac16$ in $\mu = 2$, è $0.1648$ in $\mu = 2.02$, $0.1618$ in $\mu = 2.05$ e $0.1561$ in $\mu = 2.1$. Nella convenzione antioraria della @def:rotn-rotation-number il numero di rotazione è $1$ meno questa frazione. Per $2.18 \le \mu \le 2.2$ la frazione si blocca su $\frac17$, e lì le orbite tendono a un ciclo attrattivo di periodo $7$ sulla curva.
:::

::: figure fig:bif-neimark-sacker {fig=n10-bif-neimark-sacker panels=3 width=1.0}
L'applicazione logistica con ritardo $(x, y) \mapsto (y, \mu y(1 - x))$. (a) Per $\mu = 1.95$ l'orbita di un punto vicino al punto fisso $(p, p)$ (croce) gli ruota attorno e si avvicina. (b) Per $\mu = 2.1$ le orbite di un punto vicino a $(p, p)$ e di un punto più esterno (in grigio) si avvicinano alla curva invariante (in colore) dall'interno e dall'esterno. (c) Il numero di rotazione del moto sulla curva, in giri per passo in senso orario, in funzione di $\mu$: decresce da $\frac16$ e resta su $\frac17$ su un intervallo di $\mu$ attorno a $2.19$.
:::

::: check chk:bif-neimark-sacker
1. Per l'applicazione lineare $z \mapsto (1 + \mu) e^{2\pi i/5} z$, che cosa accade quando $\mu$ attraversa $0$? Esiste una curva chiusa invariante?
2. Una famiglia ha moltiplicatori che attraversano la circonferenza unitaria in $\pm i$. Quale condizione del @thm:bif-neimark-sacker non è soddisfatta?
3. Per l'applicazione logistica con ritardo, a quale valore di $\mu$ i moltiplicatori in $(p, p)$ diventano complessi, e qual è il loro modulo in $\mu = 2.1$?
:::
