---
title: Derivate parziali continue
source: content/N2-multivariable-calculus/04-total-derivative/05-tot-c1.md
source_hash: "ff18e4ef"
translator: agent
reviewed_by: ""
---

La definizione di derivata totale richiede un limite su tutte le direzioni contemporaneamente, ed è spesso difficile da verificare a mano. Le derivate parziali sono facili da calcolare, ma, come si vede nella @sec:tot-not-enough la loro esistenza non basta. Questa sezione mostra che la loro continuità invece basta.

::: definition def:class-c1-rn (Classe $C^1$)
Una funzione $\mathbf{f} \colon U \to \mathbb{R}^m$ è di classe $C^1$ su $U$, o **continuamente differenziabile**, se tutte le derivate parziali $\partial_j f_i$ esistono in ogni punto di $U$ e sono continue su $U$. Indichiamo con $C^1(U)$ l'insieme di queste funzioni.
:::

::: lean def:class-c1-rn
:::

::: theorem thm:c1-implies-differentiable (Derivate parziali continue danno una derivata)
Sia $\mathbf{f} \colon U \to \mathbb{R}^m$ di classe $C^1$ su $U$. Allora $\mathbf{f}$ è differenziabile in ogni punto $\mathbf{a}$ di $U$, e $D\mathbf{f}(\mathbf{a})\mathbf{h} = J_{\mathbf{f}}(\mathbf{a})\mathbf{h}$.
:::

::: lean thm:c1-implies-differentiable
:::

L'idea della dimostrazione è di andare da $\mathbf{a}$ a $\mathbf{a} + \mathbf{h}$ lungo gli assi, una coordinata alla volta, come nella @fig:tot-c1-proof-path. Su ogni pezzo del percorso si muove solo una coordinata, quindi si può applicare il teorema di Lagrange di N1. La continuità delle derivate parziali tiene poi sotto controllo gli errori.

::: figure fig:tot-c1-proof-path {fig=n2-c1-proof-path width=0.6}
Il percorso della dimostrazione per $n = 2$. Esso va da $\mathbf{a}$ a $\mathbf{p}_1 = \mathbf{a} + h_1\mathbf{e}_1$ parallelamente all'asse $x$, e poi a $\mathbf{p}_2 = \mathbf{a} + \mathbf{h}$ parallelamente all'asse $y$. Il percorso resta nella palla $B(\mathbf{a}, r)$. Il teorema di Lagrange fornisce un punto $\mathbf{q}_1$ sul primo pezzo e un punto $\mathbf{q}_2$ sul secondo pezzo.
:::

::: proof
Per la @prop:tot-coordinates è sufficiente trattare il caso $m = 1$, quindi sia $f \colon U \to \mathbb{R}$. Scegliamo $r > 0$ con $B(\mathbf{a}, r) \subseteq U$, e sia $\lVert \mathbf{h} \rVert < r$. Poniamo $\mathbf{p}_0 = \mathbf{a}$ e $\mathbf{p}_k = \mathbf{a} + h_1\mathbf{e}_1 + \dots + h_k\mathbf{e}_k$ per $k = 1, \dots, n$, così che $\mathbf{p}_n = \mathbf{a} + \mathbf{h}$. Ciascun punto del segmento da $\mathbf{p}_{k-1}$ a $\mathbf{p}_k$ differisce da $\mathbf{a}$ per un vettore le cui coordinate sono in valore assoluto al più quelle di $\mathbf{h}$. Quindi la sua distanza da $\mathbf{a}$ è al più $\lVert \mathbf{h} \rVert$, e il segmento è contenuto in $B(\mathbf{a}, r)$.

Fissiamo $k$ e poniamo $\varphi(t) = f(\mathbf{p}_{k-1} + t\mathbf{e}_k)$ per $t$ compreso tra 0 e $h_k$. Il rapporto incrementale di $\varphi$ in $t$ è il rapporto incrementale di $f$ lungo $\mathbf{e}_k$ nel punto $\mathbf{p}_{k-1} + t\mathbf{e}_k$. Quindi $\varphi'(t) = \partial_k f(\mathbf{p}_{k-1} + t\mathbf{e}_k)$, e $\varphi$ è derivabile, dunque continua, su questo intervallo. Per il teorema di Lagrange (@thm:mean-value), esiste un punto $\mathbf{q}_k$ sul segmento da $\mathbf{p}_{k-1}$ a $\mathbf{p}_k$ tale che
$$ f(\mathbf{p}_k) - f(\mathbf{p}_{k-1}) = \varphi(h_k) - \varphi(0) = h_k \, \partial_k f(\mathbf{q}_k) . $$
Per $h_k = 0$ ciò vale con $\mathbf{q}_k = \mathbf{p}_{k-1}$. Sommiamo queste equazioni per $k = 1, \dots, n$. La somma a primo membro è telescopica, e otteniamo
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) - \sum_{k=1}^n \partial_k f(\mathbf{a}) \, h_k = \sum_{k=1}^n \big( \partial_k f(\mathbf{q}_k) - \partial_k f(\mathbf{a}) \big) h_k . $$
Per la disuguaglianza di Cauchy-Schwarz dell'@eq:rn-cauchy-schwarz, il valore assoluto del secondo membro è al più $\lVert \mathbf{h} \rVert \, \rho(\mathbf{h})$, dove
$$ \rho(\mathbf{h}) = \Big( \sum_{k=1}^n \big( \partial_k f(\mathbf{q}_k) - \partial_k f(\mathbf{a}) \big)^2 \Big)^{1/2} . $$
Ogni $\mathbf{q}_k$ soddisfa $\lVert \mathbf{q}_k - \mathbf{a} \rVert \le \lVert \mathbf{h} \rVert$. Sia $\varepsilon > 0$. Ciascuna $\partial_k f$ è continua in $\mathbf{a}$, quindi esiste un $\delta$ con $0 < \delta \le r$ tale che $|\partial_k f(\mathbf{x}) - \partial_k f(\mathbf{a})| < \varepsilon/\sqrt{n}$ per ogni $k$ e per ogni $\mathbf{x}$ con $\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$. Per $0 < \lVert \mathbf{h} \rVert < \delta$ si ottiene allora $\rho(\mathbf{h}) < \varepsilon$. Ciò dimostra l'@eq:tot-derivative per l'applicazione lineare $\mathbf{h} \mapsto \sum_k \partial_k f(\mathbf{a}) h_k$, la cui matrice è $J_f(\mathbf{a})$.
:::

La dimostrazione usa meno di quanto il teorema suppone. Essa richiede le derivate parziali in una palla intorno a $\mathbf{a}$, e la loro continuità nel solo punto $\mathbf{a}$. L'@exr:tot-weaker-c1 indebolisce ulteriormente l'ipotesi.

::: example ex:tot-c1-examples (Applicazioni di classe $C^1$)
I polinomi in $x_1, \dots, x_n$ sono di classe $C^1$ su $\mathbb{R}^n$: le loro derivate parziali sono a loro volta polinomi, che sono continui per la @prop:top-continuity-rules. Somme, prodotti e quozienti di funzioni $C^1$ sono di classe $C^1$ dove sono definiti. Lo sono anche le funzioni $e^{g}$, $\sin g$ e $\cos g$ per una funzione $g$ di classe $C^1$, per le regole di N1 in una variabile. Per esempio, l'applicazione polare $\mathbf{P}$ dell'@ex:tot-polar-jacobian è di classe $C^1$ su $\mathbb{R}^2$, quindi è differenziabile in ogni punto. Lo stesso vale per $g(x, y, z) = x e^{yz}$ dell'@ex:tot-partial-examples.

La funzione $f$ dell'@ex:tot-bad-function è di classe $C^1$ sull'insieme aperto $\mathbb{R}^2 \setminus \{\mathbf{0}\}$. La sua derivata parziale
$$ f_x(x, y) = \frac{y(y^2 - x^2)}{(x^2 + y^2)^2} \qquad \big((x, y) \ne (0, 0)\big) $$
non è continua nell'origine. Essa vale $1/y$ sulla retta $x = 0$, mentre $f_x(0, 0) = 0$.
:::

Le implicazioni tra le nostre nozioni formano una catena:
$$ \begin{aligned} C^1 \text{ in un intorno di } \mathbf{a} &\;\Longrightarrow\; \text{differenziabile in } \mathbf{a} \\ &\;\Longrightarrow\; \text{tutte le derivate direzionali in } \mathbf{a} \\ &\;\Longrightarrow\; \text{tutte le derivate parziali in } \mathbf{a} . \end{aligned} $$
Gli esempi della @sec:tot-not-enough mostrano che le ultime due frecce non si possono invertire.

::: pitfall pit:tot-c1-not-necessary (Una funzione differenziabile non è sempre di classe $C^1$)
Neanche la prima freccia si può invertire. Sia $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 \sin(1/\lVert \mathbf{x} \rVert)$ per $\mathbf{x} \ne \mathbf{0}$ in $\mathbb{R}^2$, e $f(\mathbf{0}) = 0$. Allora $|f(\mathbf{h})| \le \lVert \mathbf{h} \rVert^2$, quindi $f$ è differenziabile in $\mathbf{0}$ con $Df(\mathbf{0}) = 0$. Ma $f_x$ non ha limite nell'origine, come mostra l'@exr:tot-differentiable-not-c1. Questo è l'esempio $x^2 \sin(1/x)$ di N1 in due variabili.
:::

::: check chk:tot-c1
Spiega perché $f(x, y) = \sin(x^2 y) + e^{x - y}$ è differenziabile in ogni punto di $\mathbb{R}^2$, e trova $Df(0, 0)$.
:::
