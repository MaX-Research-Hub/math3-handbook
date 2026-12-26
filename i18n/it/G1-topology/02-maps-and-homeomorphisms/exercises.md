---
title: Esercizi
source: content/G1-topology/02-maps-and-homeomorphisms/exercises.md
source_hash: "40a8e6c9"
translator: agent
reviewed_by: ""
---

::: exercise exr:tmap-finite-maps {level=1}
Sia $X = \{ a, b, c \}$ con gli insiemi aperti $\varnothing$, $\{ a \}$, $\{ a, b \}$ e $X$.

1. Stabilisci quali di queste applicazioni $X \to X$ sono continue: $f$ scambia $a$ e $b$ e fissa $c$; $g$ manda $a, b, c$ in $a, a, b$; $h$ manda $a, b, c$ in $a, c, c$.
2. Dimostra che l'identità è l'unico omeomorfismo $X \to X$.
:::

::: exercise exr:tmap-intervals {level=1}
1. Dimostra che $t \mapsto a + (b - a) t$ è un omeomorfismo da $[0, 1]$ su $[a, b]$ per $a < b$.
2. Dimostra che $t \mapsto t/(1 - t)$ è un omeomorfismo da $[0, 1)$ su $[0, \infty)$.
:::

::: exercise exr:tmap-identity {level=1}
Su $\mathbb{R}$ considera le topologie cofinita, conumerabile, usuale e discreta. Per quali coppie ordinate di queste l'applicazione identità è continua? Usa l'osservazione dopo l'@ex:tmap-sierpinski.
:::

::: exercise exr:tmap-sierpinski {level=1}
Sia $S$ lo spazio di Sierpiński dell'@ex:tmap-sierpinski. Dimostra che un'applicazione $f \colon X \to S$ è continua esattamente quando $f^{-1}(1)$ è aperto. Deducine che $U \mapsto$ (l'applicazione che vale $1$ su $U$ e $0$ fuori da $U$) è una biiezione dagli insiemi aperti di $X$ alle applicazioni continue $X \to S$.
:::

::: exercise exr:tmap-pasting-proof {level=2}
1. Dimostra il @thm:tmap-pasting per un ricoprimento finito di $X$ con insiemi chiusi $A_1, \dots, A_k$.
2. Dimostralo per un ricoprimento qualsiasi di $X$ con insiemi aperti $U_i$. Usa gli insiemi aperti.
:::

::: exercise exr:tmap-graph-closed {level=2}
Chiama $Y$ di Hausdorff quando due punti distinti di $Y$ appartengono a insiemi aperti disgiunti; il Capitolo 5 studia questi spazi. Dai a $X \times Y$ la topologia con base gli insiemi $U \times V$, con $U$ aperto in $X$ e $V$ aperto in $Y$.

1. Sia $Y$ di Hausdorff e $f \colon X \to Y$ continua. Dimostra che il grafico $\{ (x, f(x)) : x \in X \}$ è chiuso in $X \times Y$.
2. Sia $S$ lo spazio di Sierpiński. Dimostra che il grafico dell'applicazione identità di $S$ non è chiuso in $S \times S$.
:::

::: exercise exr:tmap-closure-image {level=2}
Dimostra che per un'applicazione $f \colon X \to Y$ sono equivalenti: $f$ è continua; $f(\overline{A}) \subseteq \overline{f(A)}$ per ogni $A \subseteq X$; $\overline{f^{-1}(B)} \subseteq f^{-1}(\overline{B})$ per ogni $B \subseteq Y$.
:::

::: exercise exr:tmap-open-closed-examples {level=2}
Stabilisci se ogni applicazione è aperta e se è chiusa.

1. L'applicazione $x \mapsto x^2$ da $\mathbb{R}$ a $\mathbb{R}$.
2. L'applicazione $x \mapsto (\cos x, \sin x)$ da $\mathbb{R}$ su $S^1$.
3. L'applicazione $(x, y) \mapsto x + y$ da $\mathbb{R}^2$ a $\mathbb{R}$.
:::

::: exercise exr:tmap-subbasis-order {level=2}
1. Siano $f, g \colon X \to \mathbb{R}$ continue. Dimostra con la @prop:tmap-subbasis-test che $\max(f, g)$ e $\min(f, g)$ sono continue.
2. Chiama $f \colon X \to \mathbb{R}$ semicontinua inferiormente quando ogni insieme $\{ f > a \}$ è aperto. Dimostra che l'estremo superiore di qualsiasi famiglia di funzioni continue, se è finito in ogni punto, è una funzione semicontinua inferiormente, e che può non essere continuo.
:::

::: exercise exr:tmap-lean {level=2 lean=true}
In Mathlib, `Continuous f` afferma che un'applicazione `f : X → Y` tra spazi topologici è continua, e `IsClosed s` afferma che `s` è chiuso. Dimostra in Lean che $f$ è continua esattamente quando la controimmagine di ogni insieme chiuso è chiusa, e che la composta di due applicazioni continue è continua.
:::

::: lean exr:tmap-lean
:::

::: exercise exr:tmap-initial-proof {level=3}
1. Dimostra il @thm:tmap-initial-universal.
2. Sia $\mathcal{T}'$ una topologia su $X$ tale che, per ogni spazio $Z$, un'applicazione $g \colon Z \to (X, \mathcal{T}')$ è continua esattamente quando ogni $f_i \circ g$ è continua. Dimostra che $\mathcal{T}'$ è la topologia iniziale. Usa le applicazioni identità di $X$.
:::

::: exercise exr:tmap-cofinite {level=3}
Sia $\mathbb{R}_f$ l'insieme $\mathbb{R}$ con la topologia cofinita.

1. Dimostra che un'applicazione $\mathbb{R}_f \to \mathbb{R}_f$ è continua esattamente quando è costante o ogni sua fibra $f^{-1}(y)$ è finita. Deducine che ogni applicazione polinomiale è continua.
2. Dimostra che ogni applicazione continua da $\mathbb{R}_f$ a $\mathbb{R}$ con la sua topologia usuale è costante.
:::

::: exercise exr:tmap-interval-not-homeomorphic {level=3}
Usa il fatto che un sottoinsieme di $\mathbb{R}$ è connesso esattamente quando è un intervallo (@thm:mcon-intervals), e che un omeomorfismo conserva gli insiemi connessi.

1. Dimostra che $(0, 1)$ e $[0, 1)$ non sono omeomorfi. Togli un punto a ognuno.
2. Dimostra che $[0, 1)$ e $[0, 1]$ non sono omeomorfi.
3. Dimostra che $\mathbb{R}$ e $\mathbb{R}^2$ non sono omeomorfi.
:::

::: exercise exr:tmap-embedding-criterion {level=3}
Sia $f \colon X \to Y$ iniettiva e continua.

1. Dimostra che $f$ è un'immersione quando è aperta o chiusa.
2. Sia $r \colon Y \to X$ continua con $r \circ f = \mathrm{id}_X$. Dimostra che $f$ è un'immersione, e che $f$ in generale non è aperta.
:::

::: exercise exr:tmap-frechet {level=4 source=frechet1906}
Nella sua tesi, Fréchet studiò gli insiemi in cui alcune successioni hanno un limite. Adottò due regole: una successione costante $x, x, \dots$ ha limite $x$, e ogni sottosuccessione di una successione di limite $x$ ha limite $x$. Li chiamò classi (L). Chiama chiuso un insieme $A$ di una di queste classi quando contiene i limiti di tutte le successioni di suoi punti.

1. Dimostra che i complementari degli insiemi chiusi formano una topologia.
2. Dimostra che un'applicazione tra due classi (L) che conserva i limiti è continua rispetto a queste topologie.
3. Su $\mathbb{R}$ prendi i limiti della topologia conumerabile. Dimostra che la topologia del punto 1 è discreta, non conumerabile.
:::
