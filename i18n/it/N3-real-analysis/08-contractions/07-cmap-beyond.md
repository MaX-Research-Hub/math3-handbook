---
title: Punti fissi senza contrazione
source: content/N3-real-analysis/08-contractions/07-cmap-beyond.md
source_hash: "9a37d2d8"
translator: agent
reviewed_by: ""
---

Il principio delle contrazioni richiede un fattore uniforme $L < 1$, e l'@ex:cmap-no-fixed-point ha mostrato che la condizione più debole $d(f(x), f(y)) < d(x, y)$ non basta su $\mathbb{R}$. Su uno spazio compatto invece basta.

::: proposition prop:cmap-edelstein (Teorema di Edelstein)
Sia $X$ uno spazio metrico compatto non vuoto e sia $f \colon X \to X$ tale che
$$ d(f(x), f(y)) < d(x, y) \qquad \text{per ogni } x, y \in X \text{ con } x \ne y . $$
Allora $f$ ha esattamente un punto fisso $p$ e per ogni $x_0 \in X$ le iterate $f^n(x_0)$ convergono a $p$.
:::

::: proof
L'applicazione $f$ è lipschitziana con costante $1$, quindi è continua, e lo è anche $g(x) = d(x, f(x))$. Per il @thm:mcont-extreme-value, $g$ ammette un minimo in un punto $p$. Se $f(p) \ne p$, allora
$$ g(f(p)) = d(f(p), f(f(p))) < d(p, f(p)) = g(p) , $$
il che contraddice la scelta di $p$. Dunque $f(p) = p$. Se $q$ fosse un secondo punto fisso, si avrebbe $d(p, q) = d(f(p), f(q)) < d(p, q)$ a meno che $p = q$. La convergenza delle iterate è oggetto dell'@exr:cmap-edelstein-iterates.
:::

::: lean prop:cmap-edelstein
:::

Il teorema non dà alcuna velocità di convergenza, e le iterate possono essere lente.

::: example ex:cmap-sine (Iterate del seno)
Sia $f = \sin$ su $X = [0, 1]$. Per il teorema di Lagrange, $|\sin x - \sin y| = |\cos \xi| \, |x - y|$ per un opportuno $\xi$ compreso tra $x$ e $y$, e $|\cos \xi| < 1$ a meno che $\xi = 0$. Dunque $|\sin x - \sin y| < |x - y|$ per $x \ne y$ e le iterate convergono al punto fisso $0$. Poiché $\sin'(0) = 1$, il seno non è una contrazione di $[0, 1]$. Partendo da $x_0 = 1$, i valori $x_{10}$, $x_{100}$ e $x_{1000}$ sono circa $0.463$, $0.169$ e $0.0546$. Sono vicini a $\sqrt{3/n}$ e l'errore decresce come $n^{-1/2}$, non come $L^n$.
:::

## Teorema di Brouwer

Il Capitolo 6 ha trovato un punto fisso di ogni applicazione continua $f \colon [0, 1] \to [0, 1]$ mediante il teorema dei valori intermedi (@ex:mcon-fixed-point). Non serviva alcuna condizione sulle distanze. Il prezzo è che il punto fisso può non essere unico, come per l'identità, e che le iterate possono non trovarlo. Per $f(x) = 1 - x$ le iterate partendo da $x_0 = 0$ saltano tra $0$ e $1$, mentre il punto fisso è $\tfrac12$.

L'intervallo è la palla unitaria chiusa di $\mathbb{R}$. Brouwer dimostrò lo stesso enunciato in ogni dimensione [@brouwer1911].

::: theorem thm:cmap-brouwer (Teorema del punto fisso di Brouwer)
Sia $\bar B$ la palla unitaria chiusa di $\mathbb{R}^n$. Ogni applicazione continua $f \colon \bar B \to \bar B$ ha un punto fisso.
:::

La dimostrazione per $n \ge 2$ richiede strumenti che questo volume non costruisce. Il volume di topologia, G1, dimostra il caso $n = 2$ con il gruppo fondamentale e il caso generale con l'omologia. Il risultato è una proprietà topologica della palla (@def:mcont-topological-property), quindi vale per ogni insieme omeomorfo a $\bar B$, come un quadrato chiuso o un triangolo chiuso. Il volume di analisi funzionale, N7, lo estende agli insiemi convessi compatti degli spazi di Banach, ed è il teorema di Schauder, e lo usa per equazioni differenziali con secondi membri continui ma non lipschitziani. Il teorema di Brouwer garantisce solo l'esistenza e le sue dimostrazioni non forniscono in generale un metodo veloce.

::: check chk:cmap-beyond
1. L'applicazione $f(x) = \sqrt{x^2 + 1}$ soddisfa la condizione della @prop:cmap-edelstein su $[0, 10]$? Perché la proposizione non si applica?
2. Dai un esempio di applicazione continua di $[0, 1]$ in sé con esattamente tre punti fissi.
3. Ogni applicazione continua della circonferenza in sé ha un punto fisso?
:::

## Contrazioni in $\mathbb{R}^n$ {#sec:cmap-link-n2 link=N2}

N2 ha dimostrato il teorema del punto fisso per una [[contraction|contrazione]] di un insieme chiuso di $\mathbb{R}^n$ (@thm:contraction-rn). Un insieme chiuso di $\mathbb{R}^n$ è completo, quindi questo è il caso $X = E$ del @thm:cmap-banach, con la stessa dimostrazione. N2 ha trovato costanti di contrazione a partire da una maggiorante della derivata su una palla chiusa (@prop:inv-derivative-contraction) e ha usato il principio per dimostrare il teorema della funzione inversa (@thm:inverse-function). La dimostrazione risolve $f(x) = y$ come punto fisso dell'applicazione $x \mapsto x + Df(a)^{-1} (y - f(x))$ su una palla piccola. Il Capitolo 11 di questo volume ripete quella dimostrazione per applicazioni tra spazi di Banach, con il @cor:cmap-invertible-open per l'inversa della derivata.
