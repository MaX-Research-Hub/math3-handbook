---
title: Continuità
source: content/G1-topology/02-maps-and-homeomorphisms/01-tmap-continuity.md
source_hash: "23acac89"
translator: agent
reviewed_by: ""
---

In questo capitolo, $X$, $Y$ e $Z$ sono spazi topologici (@def:tsp-topology) e un'applicazione $f \colon X \to Y$ è qualsiasi funzione. Per $V \subseteq Y$ la controimmagine è $f^{-1}(V) = \{ x \in X : f(x) \in V \}$. Le controimmagini conservano unioni, intersezioni e complementari: $f^{-1}(\bigcup_i V_i) = \bigcup_i f^{-1}(V_i)$, $f^{-1}(\bigcap_i V_i) = \bigcap_i f^{-1}(V_i)$ e $f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$.

::: definition def:tmap-continuous (Applicazione continua)
Un'applicazione $f \colon X \to Y$ è **continua** quando $f^{-1}(V)$ è aperto in $X$ per ogni insieme aperto $V$ di $Y$.
:::

::: lean def:tmap-continuous
:::

Quando $X$ e $Y$ sono spazi metrici con le loro topologie metriche, questa è la continuità di N3, per il @thm:mcont-open-preimage, il teorema sulla continuità tramite insiemi aperti. Quindi ogni applicazione che N3 dimostra continua, come un polinomio nelle coordinate su $\mathbb{R}^n$, è continua anche qui.

::: example ex:tmap-sierpinski (Applicazioni sullo spazio di Sierpiński)
Sia $S = \{ 0, 1 \}$ lo [[sierpinski-space|spazio di Sierpiński]], con insiemi aperti $\varnothing$, $\{ 1 \}$ e $S$. Delle quattro applicazioni $S \to S$, l'identità e le due costanti sono continue. L'applicazione che scambia $0$ e $1$ non lo è: la controimmagine dell'insieme aperto $\{ 1 \}$ è $\{ 0 \}$, che non è aperto.
:::

Altri due casi sono immediati. Se $X$ ha la topologia discreta, ogni applicazione $X \to Y$ è continua, poiché ogni insieme di $X$ è aperto. Se $Y$ ha la topologia indiscreta, ogni applicazione $X \to Y$ è continua, poiché le controimmagini di $\varnothing$ e $Y$ sono $\varnothing$ e $X$. L'applicazione identità da $(X, \mathcal{T})$ a $(X, \mathcal{T}')$ è continua esattamente quando ogni insieme aperto in $\mathcal{T}'$ è aperto in $\mathcal{T}$, cioè quando $\mathcal{T}$ è più fine di $\mathcal{T}'$ (@def:tsp-finer).

Anche N3 definisce la continuità in un punto. Con gli intorni al posto delle palle (@def:tsp-neighbourhood), la definizione vale anche qui.

::: definition def:tmap-continuous-at (Continuità in un punto)
Un'applicazione $f \colon X \to Y$ è continua in $x \in X$ quando per ogni intorno $V$ di $f(x)$ esiste un intorno $U$ di $x$ tale che $f(U) \subseteq V$.
:::

::: lean def:tmap-continuous-at
:::

::: theorem thm:tmap-equivalent-forms (Forme di continuità)
Per un'applicazione $f \colon X \to Y$, questi enunciati sono equivalenti.

1. L'applicazione $f$ è continua.
2. La controimmagine di ogni insieme chiuso di $Y$ è chiusa in $X$.
3. L'applicazione $f$ è continua in ogni punto di $X$.
4. Per una base $\mathcal{B}$ della topologia di $Y$ (@def:tsp-basis), ogni insieme $f^{-1}(B)$ con $B \in \mathcal{B}$ è aperto.
:::

::: proof
Le forme (1) e (2) sono equivalenti, poiché $f^{-1}(Y \setminus F) = X \setminus f^{-1}(F)$, e un insieme è chiuso esattamente quando il suo complementare è aperto.

(1) implica (3). Sia $V$ un intorno di $f(x)$. Contiene un aperto $W$ con $f(x) \in W$. Allora $U = f^{-1}(W)$ è aperto e contiene $x$, quindi è un intorno di $x$, e $f(U) \subseteq W \subseteq V$.

(3) implica (1). Sia $V$ aperto in $Y$ e sia $x \in f^{-1}(V)$. Allora $V$ è un intorno di $f(x)$, quindi qualche intorno $U$ di $x$ soddisfa $f(U) \subseteq V$. Scegli un aperto $O_x$ con $x \in O_x \subseteq U$. Allora $O_x \subseteq f^{-1}(V)$, e $f^{-1}(V)$ è l'unione degli aperti $O_x$, quindi è aperto.

(1) implica (4), poiché ogni elemento di una base è aperto. (4) implica (1): ogni aperto $V$ è un'unione $\bigcup_i B_i$ di elementi di $\mathcal{B}$, quindi $f^{-1}(V) = \bigcup_i f^{-1}(B_i)$ è aperto.
:::

::: lean thm:tmap-equivalent-forms
:::

La forma (4) significa che basta controllare alcuni insiemi aperti. Per un'applicazione $f \colon X \to \mathbb{R}$, gli intervalli aperti formano una base, quindi $f$ è continua quando ogni $f^{-1}((a, b))$ è aperto. L'@exr:tmap-closure-image dà un'altra forma: $f$ è continua esattamente quando $f(\overline{A}) \subseteq \overline{f(A)}$ per ogni $A \subseteq X$ (@def:tsp-closure).

::: check chk:tmap-continuity
1. Sia $X = \{ a, b \}$ con insiemi aperti $\varnothing$, $\{ a \}$ e $X$. Quali applicazioni $X \to \mathbb{R}$ sono continue?
2. Dimostra che ogni applicazione iniettiva da $\mathbb{R}$ con la topologia cofinita a se stessa è continua.
3. Dimostra che $f \colon X \to Y$ è continua in $x$ esattamente quando $f^{-1}(V)$ è un intorno di $x$ per ogni intorno $V$ di $f(x)$.
:::
