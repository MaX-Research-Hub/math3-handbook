---
title: Coniugazione
source: content/N10-dynamical-systems/01-orbits/05-orb-conjugacy.md
source_hash: "e45f0516"
translator: agent
reviewed_by: ""
---

Due applicazioni possono essere la stessa applicazione vista attraverso coordinate diverse. Allora ogni enunciato sulle orbite di una è un enunciato sulle orbite dell'altra. Questa sezione rende precisa questa idea e mostra che l'applicazione a tenda, l'applicazione logistica con $\mu = 4$ e l'applicazione di raddoppio sono, in questo senso, quasi la stessa applicazione.

## Applicazioni coniugate

::: definition def:orb-conjugacy (Coniugazione)
Siano $f \colon X \to X$ e $g \colon Y \to Y$ applicazioni continue tra spazi metrici. Un omeomorfismo $h \colon X \to Y$ tale che
$$ h \circ f = g \circ h $$ {#eq:orb-conjugacy}
è una **coniugazione di applicazioni** da $f$ a $g$, e in tal caso $f$ e $g$ sono applicazioni coniugate. Un'applicazione continua $h$ di $X$ su $Y$ che soddisfa l'@eq:orb-conjugacy è una **semiconiugazione** da $f$ a $g$.
:::

L'@eq:orb-conjugacy dice che il quadrato delle applicazioni commuta: passare da $X$ a $Y$ con $h$ e poi compiere un passo con $g$ equivale a compiere un passo con $f$ e poi applicare $h$. Quindi $g = h \circ f \circ h^{-1}$, e $g$ è $f$ scritta nella coordinata $y = h(x)$. Per induzione, $h \circ f^n = g^n \circ h$ per ogni $n \ge 0$, poiché $h \circ f^{n+1} = h \circ f \circ f^n = g \circ h \circ f^n$. N4 usa la stessa idea per i flussi, con una coniugazione topologica che trasforma le orbite di un flusso nelle orbite dell'altro. Quando esiste una semiconiugazione da $f$ a $g$, $g$ si chiama *fattore* di $f$. Allora $g$ è una copia semplificata di $f$, in cui alcuni punti di $X$ sono fusi insieme.

::: theorem thm:orb-conjugacy-keeps (Che cosa conserva una coniugazione)
Sia $h$ una coniugazione da $f \colon X \to X$ a $g \colon Y \to Y$, e sia $x \in X$. Allora:

1. $h$ trasforma l'orbita in avanti di $x$ nell'orbita in avanti di $h(x)$;
2. $x$ è un punto periodico di periodo minimo $n$ di $f$ se e solo se $h(x)$ lo è di $g$, e $h$ è una biiezione da $\operatorname{Per}_n(f)$ a $\operatorname{Per}_n(g)$;
3. $h(\omega(x)) = \omega(h(x))$;
4. un punto fisso $p$ di $f$ è attrattivo o repulsivo se e solo se $h(p)$ è attrattivo o repulsivo per $g$;
5. l'orbita in avanti di $x$ è densa in $X$ se e solo se l'orbita in avanti di $h(x)$ è densa in $Y$.
:::

::: proof
Per la parte 1, $h(f^n(x)) = g^n(h(x))$ per ogni $n$. Per la parte 2, poiché $h$ è iniettiva, $f^n(x) = x$ vale se e solo se $h(f^n(x)) = h(x)$, cioè $g^n(h(x)) = h(x)$. Quindi $x$ e $h(x)$ hanno gli stessi periodi e lo stesso periodo minimo. Per la parte 5, un omeomorfismo trasforma la chiusura di un insieme nella chiusura della sua immagine, quindi trasforma gli insiemi densi in insiemi densi, e lo stesso vale per l'inversa. Le parti 3 e 4 sono esercizi (@exr:orb-conjugacy-keeps).
:::

Una coniugazione è solo un omeomorfismo e non sempre conserva le derivate. Le applicazioni $x \mapsto 2x$ e $x \mapsto 3x$ su $(0, \infty)$ sono coniugate da una potenza (@exr:orb-power-conjugacy), sebbene le loro derivate siano diverse. Se $h$ è un diffeomorfismo, i moltiplicatori dei cicli vengono conservati. Infatti la derivata di $h \circ f^n = g^n \circ h$ in un punto $x$ di periodo $n$ dà
$$ h'(x) \, (f^n)'(x) = (g^n)'(h(x)) \, h'(x) , $$
e $h'(x) \ne 0$. Quindi una coniugazione liscia è una relazione più forte, e un singolo numero come un moltiplicatore può dimostrare che due applicazioni non sono liscamente coniugate.

Una semiconiugazione conserva meno. Trasforma orbite in orbite e punti periodici in punti periodici, ma il periodo minimo può diminuire, poiché due punti di un'orbita possono avere la stessa immagine. Trasforma un'orbita densa in un'orbita densa, poiché $h(\overline{A}) \subseteq \overline{h(A)}$ e $h$ è suriettiva.

## L'applicazione a tenda e l'applicazione logistica

::: proposition prop:orb-tent-logistic (Tenda e logistica)
L'applicazione $h(x) = \sin^2(\pi x / 2)$ è una coniugazione dall'applicazione a tenda $T$ all'applicazione logistica $L(x) = 4x(1 - x)$ su $[0, 1]$.
:::

::: proof
La funzione $h$ cresce da $h(0) = 0$ a $h(1) = 1$, quindi è un omeomorfismo di $[0, 1]$. Per ogni $\theta$,
$$ L(\sin^2 \theta) = 4 \sin^2 \theta \cos^2 \theta = \sin^2(2\theta) . $$
Con $\theta = \pi x / 2$ vale $L(h(x)) = \sin^2(\pi x)$. Per $x \le \frac12$ vale $h(T(x)) = \sin^2(\pi x)$. Per $x \ge \frac12$ vale $h(T(x)) = \sin^2(\pi (1 - x)) = \sin^2(\pi x)$. Quindi $h \circ T = L \circ h$.
:::

La @fig:orb-tent-logistic disegna le tre applicazioni e segue un punto attorno al quadrato. Grazie al @thm:orb-conjugacy-keeps tutto ciò che sappiamo sull'applicazione a tenda si trasferisce a $L$. Per la @sec:orb-periodic, $L$ ha esattamente $2^n$ punti periodici di periodo $n$, con gli stessi numeri $2, 2, 6, 12, 30, 54, \ldots$ di punti di periodo minimo $n$, e sono densi in $[0, 1]$. Sono i punti $h(x)$ per i punti periodici $x$ di $T$. Per esempio il punto fisso $\frac23$ di $T$ va in $h(\frac23) = \sin^2(\pi/3) = \frac34$, che è il punto fisso $1 - 1/\mu$ di $L$. Il $2$-ciclo $\{ \frac25, \frac45 \}$ di $T$ va nel $2$-ciclo $\{ \sin^2(\pi/5), \sin^2(2\pi/5) \} = \{ 0.3455, 0.9045 \}$ di $L$. Non abbiamo mai risolto l'equazione $L^2(x) = x$ di grado $4$.

::: figure fig:orb-tent-logistic {fig=n10-orb-tent-logistic panels=3 width=1.0}
La coniugazione della @prop:orb-tent-logistic. (a) L'applicazione a tenda $T$. (b) L'omeomorfismo $h(x) = \sin^2(\pi x / 2)$. (c) L'applicazione logistica $L(x) = 4x(1 - x)$. Il punto $x = 0.3$ va in $T(x) = 0.6$, e in $h(x) = 0.2061$; poi $L(h(x)) = h(T(x)) = 0.6545$.
:::

Le orbite di $L$ ereditano anche l'instabilità dell'applicazione a tenda. L'applicazione a tenda raddoppia le piccole distanze, e $h$ le cambia di un fattore limitato lontano dagli estremi. Quindi due orbite vicine di $L$ si separano rapidamente, come nel riquadro (c) della @fig:orb-opening, dove $\mu = 3.9$ è vicino a $4$.

## L'applicazione di raddoppio come copertura

L'applicazione a tenda è un fattore dell'applicazione di raddoppio della circonferenza. Sia $k(x) = 1 - |2x - 1|$, la formula di $T$, letta ora come applicazione dalla circonferenza $\mathbb{R}/\mathbb{Z}$ a $[0, 1]$. È continua sulla circonferenza, poiché $k(x) \to 0 = k(0)$ per $x \to 1$, e $k(x) = k(1 - x)$, quindi è due a uno tranne in $0$ e $\frac12$.

::: example ex:orb-tent-factor
Verifica che $k \circ D = T \circ k$ su $[0, 1)$. Per $x \le \frac12$ i due membri valgono $T(2x)$. Per $x > \frac12$ vale $D(x) = 2x - 1$ e $k(x) = 2 - 2x = 1 - (2x - 1)$, e $T(1 - y) = T(y)$. Quindi $k$ è una semiconiugazione da $D$ a $T$, che fonde i punti $x$ e $1 - x$. Composta con $h$ dà la semiconiugazione $x \mapsto h(k(x)) = \sin^2(\pi x)$ da $D$ a $L$.
:::

Nel piano, la circonferenza è la circonferenza unitaria e l'applicazione di raddoppio è $z \mapsto z^2$, che raddoppia l'angolo. L'applicazione $\sin^2(\pi x) = \frac12 (1 - \cos 2\pi x)$ proietta il punto di angolo $2\pi x$ sull'asse orizzontale e la riscala. L'identità $\cos 2\phi = 2 \cos^2 \phi - 1$ dice allora che la proiezione di $z^2$ dipende solo dalla proiezione di $z$, e questa è la semiconiugazione. L'applicazione di raddoppio è più facile da studiare di $L$, poiché fa scorrere le cifre binarie (@eq:orb-doubling-binary). Il Capitolo 8 rende precisa questa idea con la dinamica simbolica.

Il metodo di Newton per $x^2 + 1$ è anch'esso un'applicazione di raddoppio travestita. La sua applicazione è $N(x) = \frac12 (x - 1/x)$, e l'identità
$$ N(\cot \theta) = \frac{\cot^2 \theta - 1}{2 \cot \theta} = \cot 2\theta $$
dice che $x = \cot(\pi \theta)$ trasforma $N$ nel raddoppio di $\theta$. Il riquadro (b) della @fig:orb-newton mostra un'orbita, che vaga lungo la retta senza assestarsi. L'@exr:orb-newton-doubling trasforma l'identità in una coniugazione.

::: check chk:orb-conjugacy
1. Trova i punti fissi di $L$ a partire dai punti fissi $0$ e $\frac23$ di $T$ e da $h$.
2. L'applicazione $x \mapsto 2x$ su $\mathbb{R}$ è coniugata a $x \mapsto x/2$? (Suggerimento: confronta il punto fisso $0$ delle due applicazioni.)
3. Due applicazioni coniugate di $[0, 1]$ hanno lo stesso numero di punti fissi. Vale lo stesso per due applicazioni legate da una semiconiugazione?
:::
