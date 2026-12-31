---
title: Sottovarietà immerse
source: content/G4-manifolds/03-submersions-immersions/07-sie-immersed.md
source_hash: "32eb231a"
translator: agent
reviewed_by: ""
---

La figura a otto e la retta densa non sono sottovarietà regolari, ma sono immagini di immersioni iniettive, e possiamo dare loro la struttura del dominio. Questa sezione introduce questi sottoinsiemi e mostra che cosa può andare storto quando la topologia non è quella di sottospazio.

## Definizione ed esempi

::: definition def:sie-immersed-submanifold (Sottovarietà immersa)
Una **sottovarietà immersa** di $M$ è un sottoinsieme $S \subseteq M$ con una topologia, non necessariamente quella di sottospazio, e una struttura liscia per cui l'inclusione $\iota \colon S \to M$ è un'immersione liscia.
:::

::: lean def:sie-immersed-submanifold
:::

Ogni sottovarietà regolare è una sottovarietà immersa. Se $F \colon P \to M$ è un'immersione iniettiva, la sua immagine $F(P)$ è una sottovarietà immersa: si dà a $F(P)$ la topologia e la struttura liscia che rendono la biiezione $F \colon P \to F(P)$ un diffeomorfismo. Allora l'inclusione di $F(P)$ è $F \circ F^{-1}$, un'immersione. Viceversa, ogni sottovarietà immersa è l'immagine dell'immersione iniettiva $\iota$. Quindi le sottovarietà immerse sono le immagini delle immersioni iniettive, con la struttura trasportata.

La struttura non è determinata dal sottoinsieme. Sia $E$ la figura a otto, immagine di $\beta(t) = (\sin 2t, \sin t)$ su $(-\pi, \pi)$. L'applicazione $\tilde\beta(t) = \beta(t + \pi) = (\sin 2t, -\sin t)$ su $(-\pi, \pi)$ è anch'essa un'immersione iniettiva con immagine $E$. Passa per l'origine in $t = 0$, come $\beta$, ma lungo l'altro ramo:
$$ \beta'(0) = (2, 1) , \qquad \tilde\beta'(0) = (2, -1) . $$
Quindi $E$ ha due strutture $E_\beta$ ed $E_{\tilde\beta}$ come sottovarietà immersa, con rette tangenti diverse $T_{(0,0)}E$. In $E_\beta$ un piccolo arco intorno all'origine è l'arco di pendenza $1/2$. In $E_{\tilde\beta}$ è l'arco di pendenza $-1/2$. Nessuna delle due è la topologia di sottospazio, poiché per la @prop:sie-figure-eight nessuna delle due applicazioni è un omeomorfismo su $E$ con quella topologia.

La retta densa $\gamma(\mathbb{R}) \subseteq T^2$ della @prop:sie-dense-line è una sottovarietà immersa di dimensione $1$. La sua topologia è quella di $\mathbb{R}$, ed è ben lontana dalla topologia di sottospazio: ogni piccolo disco aperto di $T^2$ incontra $\gamma(\mathbb{R})$ in infiniti intervalli disgiunti della retta.

## Applicazioni nelle sottovarietà

Sia $S \subseteq M$ una sottovarietà e $G \colon P \to M$ un'applicazione liscia a valori in $S$. $G$ è liscia come applicazione in $S$? Per le sottovarietà regolari la risposta è sempre sì. Per le sottovarietà immerse, la continuità è l'unica condizione necessaria.

::: theorem thm:sie-immersed-smooth (Applicazioni nelle sottovarietà) {lean="none: the proof needs the slice chart theorem, which this library has not stated yet"}
Sia $S \subseteq M$ una sottovarietà immersa e $G \colon P \to M$ un'applicazione liscia con $G(P) \subseteq S$.

1. Se $G$ è continua come applicazione in $S$, è liscia come applicazione in $S$.
2. Se $S$ è regolare, $G$ è continua come applicazione in $S$, quindi è liscia in $S$.
:::

::: proof
*Parte 1.* Sia $p \in P$ e $q = G(p)$. Per il @cor:sie-local-forms relativo all'immersione $\iota$, esistono una carta $(U_0, \varphi_0)$ di $S$ in $q$ e una carta $(V, \psi)$ di $M$ in $q$, con $U_0 \subseteq V$, in cui $\psi \circ \iota \circ \varphi_0^{-1}(\mathbf{x}) = (\mathbf{x}, \mathbf{0})$. Sia $\pi$ la proiezione sulle prime $k = \dim S$ coordinate. Poiché $G$ è continua in $S$, l'insieme $W = G^{-1}(U_0)$ è un intorno aperto di $p$. Per $p' \in W$ il punto $G(p')$ appartiene a $U_0$, e $\psi(G(p')) = \big( \varphi_0(G(p')), \mathbf{0} \big)$. Quindi su $W$,
$$ \varphi_0 \circ G = \pi \circ \psi \circ G , $$
e il secondo membro è liscio, perché $G$ è liscia in $M$. Quindi $G$ è liscia in $S$ vicino a $p$.

*Parte 2.* Se $S$ ha la topologia di sottospazio, un'applicazione in $S$ è continua esattamente quando è continua in $M$, e $G$ lo è.
:::

La continuità nella parte 1 può fallire. Prendi $S = E_\beta$ e l'applicazione liscia $\tilde\beta \colon (-\pi, \pi) \to \mathbb{R}^2$, a valori in $E$. Come applicazione in $E_\beta$ è $\beta \circ \tau$, dove $\tau = \beta^{-1} \circ \tilde\beta$ è
$$ \tau(t) = t + \pi \text{ per } -\pi < t < 0 , \qquad \tau(0) = 0 , \qquad \tau(t) = t - \pi \text{ per } 0 < t < \pi . $$
Questa ha un salto in $t = 0$, quindi $\tilde\beta$ non è continua in $E_\beta$ e non è liscia in $E_\beta$, benché sia liscia in $\mathbb{R}^2$.

La parte 2 completa il quadro della @sec:sie-submanifolds. Una sottovarietà regolare $S \subseteq M$ ha una struttura unica, e le applicazioni lisce in $S$ sono le applicazioni lisce in $M$ a valori in $S$. Per esempio, l'applicazione $\mathbb{R} \to SO(3)$ che manda $t$ nella rotazione di angolo $t$ attorno all'asse $z$ è liscia in $SO(3)$, perché i suoi nove elementi sono funzioni lisce di $t$. La restrizione di un'applicazione liscia $F \colon M \to M'$ a una sottovarietà regolare $S$, con valori in una sottovarietà regolare $S'$, è liscia come applicazione $S \to S'$, poiché $F \circ \iota$ è liscia.

::: check chk:sie-immersed
1. In quali punti di $E$ le strutture $E_\beta$ ed $E_{\tilde\beta}$ hanno rette tangenti diverse?
2. Ogni sottoinsieme aperto di una sottovarietà immersa è una sottovarietà immersa?
3. Sia $S = E_\beta$. L'applicazione $t \mapsto \beta(t/2)$ da $(-\pi, \pi)$ è liscia in $S$?
:::
