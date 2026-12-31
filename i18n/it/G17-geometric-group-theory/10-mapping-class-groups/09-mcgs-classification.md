---
title: Tre tipi di classi di applicazioni
source: content/G17-geometric-group-theory/10-mapping-class-groups/09-mcgs-classification.md
source_hash: "b3ecba2a"
translator: agent
reviewed_by: ""
---

Che cosa succede se applichiamo una classe di applicazioni tante volte di seguito? Sul toro la traccia dà la risposta (@fig:mcgs-classes).

::: proposition prop:mcgs-torus-classes (Classi del toro) {lean="none: not in Mathlib"}
Sia $M \in \mathrm{SL}(2, \mathbb{Z})$ con traccia $t$, e sia $M \neq \pm 1$.

1. Se $|t| < 2$, allora $M$ ha ordine $3$, $4$ o $6$ per $t = -1, 0, 1$.
2. Se $|t| = 2$, allora $\pm M$ è coniugata a $T_a^k$ con $k \neq 0$. Quindi $M$ ha ordine infinito e conserva una pendenza.
3. Se $|t| > 2$, allora $M$ ha autovalori $\pm\lambda, \pm\frac1\lambda$ con il segno di $t$, dove $\lambda = \frac12(|t| + \sqrt{t^2 - 4}) > 1$ è irrazionale. Nessuna potenza $M^k$, $k \neq 0$, conserva una pendenza.
:::

::: proof
Per il teorema di Cayley-Hamilton $M^2 = tM - 1$.

1. Per $t = 0$ ottieni $M^2 = -1$. Per $t = \mp 1$ ottieni $M^2 \pm M + 1 = 0$, quindi $M^3 = \pm 1$.
2. Una delle matrici $\pm M$ ha autovalore $1$, con un autovettore $v \in \mathbb{Z}^2$ le cui componenti non hanno divisore comune. Una matrice $N \in \mathrm{SL}(2, \mathbb{Z})$ manda $v$ in $\binom10$, e $N(\pm M)N^{-1}$ è una matrice di determinante $1$ che fissa $\binom10$.
3. La formula risolve $x^2 - |t|x + 1 = 0$. Poiché $(|t| - 1)^2 < t^2 - 4 < t^2$, la radice è irrazionale. Se $M^k$ conservasse una pendenza, avrebbe un autovettore in $\mathbb{Z}^2$ con autovalore $\pm1$. Ma i suoi autovalori sono $\pm\lambda^k$ e $\pm\lambda^{-k}$.
:::

::: figure fig:mcgs-classes {fig=g17-mcgs-classes width=1.0}
Il quadrato unitario e la sua immagine con tre matrici. (a) $T_aT_b$ con traccia $1$ e ordine $6$. (b) $T_a$ con traccia $2$, che conserva la pendenza $\frac10$. (c) $T_aT_b^{-1}$ con traccia $3$. Dilata una direzione tratteggiata del fattore $2.618$ e riduce l'altra dello stesso fattore.
:::

Nel terzo caso l'applicazione è $(x, y) \mapsto \pm(\lambda x, \lambda^{-1}y)$ in coordinate lungo gli autovettori. Su altre superfici dobbiamo ammettere alcuni punti eccezionali.

::: definition def:mcgs-pseudo-anosov (Classe di applicazioni pseudo-Anosov)
Sia $S$ compatta. Una *struttura piatta* su $S$ è formata da un insieme finito $Q \subset S$ e da carte da $S \setminus Q$ a $\mathbb{R}^2$ le cui transizioni hanno la forma $v \mapsto \pm v + w$. Attorno a un punto di $Q$ l'angolo è $k\pi$ con $k \geq 3$, e nei punti marcati è permesso anche $k = 1$ o $k = 2$. Una **classe di applicazioni pseudo-Anosov** contiene un omeomorfismo che conserva $Q$ e ha nelle carte di una struttura piatta la forma $(x, y) \mapsto \pm(\lambda x, \lambda^{-1}y) + w$ con $\lambda > 1$. Il numero $\lambda$ è il suo *fattore di dilatazione*.
:::

Quindi le matrici con $|t| > 2$ sono classi pseudo-Anosov del toro, con il $\lambda$ della proposizione come fattore di dilatazione.

::: example ex:mcgs-four-points (La sfera con quattro punti marcati)
L'applicazione $x \mapsto -x$ di $\mathbb{T}$ fissa i quattro punti con $2x = 0$. Il quoziente è una sfera con quattro punti marcati e $\mathbb{T}$ la riveste due volte fuori da questi punti. Siano $\bar a$ e $\bar b$ le immagini delle rette $v = \frac14$ e $u = \frac14$. Si incontrano due volte e $i(\bar a, \bar b) = 2$. La controimmagine di $\bar a$ è formata dalle rette $v = \frac14$ e $v = \frac34$. Quindi il twist $T_{\bar a}$ si solleva in due twist lungo curve parallele. Questo sollevamento ha la forma $(u, v) \mapsto (u + \varphi(v), v)$, dove $\varphi$ è dispari e $\varphi(v + 1) = \varphi(v) + 2$. Deforma $\varphi(v)$ lungo un segmento fino a $2v$. Tutte le applicazioni lungo il percorso commutano con $x \mapsto -x$ e fissano i quattro punti, perché $\varphi(0) = 0$ e $\varphi(\frac12) = 1$. Quindi $T_{\bar a}$ è indotta da $T_a^2$ e nello stesso modo $T_{\bar b}$ da $T_b^2$. Quindi $T_{\bar a}T_{\bar b}^{-1}$ è indotta da $T_a^2T_b^{-2} = \begin{pmatrix} 5 & 2 \\ 2 & 1 \end{pmatrix}$. Le carte del toro danno una struttura piatta sulla sfera, con l'angolo $\pi$ in ognuno dei quattro punti. Quindi questo prodotto è pseudo-Anosov e il suo fattore di dilatazione è $3 + 2\sqrt2 = 5.828$.
:::

Una classe di applicazioni $f$ è *periodica* se $f^k = 1$ per qualche $k \geq 1$. È *riducibile* se esiste un insieme finito non vuoto di curve essenziali, a due a due non isotope e disgiunte, che $f$ permuta a meno di isotopia.

::: theorem thm:mcgs-nielsen-thurston (Nielsen, Thurston; enunciato) {lean="none: not in Mathlib"}
Sia $S$ compatta e sia $\chi(S \setminus P) < 0$. Ogni classe in $\operatorname{Mod}(S)$ è periodica, riducibile o pseudo-Anosov. Una classe pseudo-Anosov non è né periodica né riducibile.
:::

Thurston annunciò questo teorema con una dimostrazione geometrica [@thurston1988]. Le dimostrazioni usano strumenti che non abbiamo, come lo spazio delle strutture iperboliche su $S$ [@farbmargalit2012].

::: check chk:mcgs-classification
1. Di che tipo è la classe $\begin{pmatrix} 3 & 2 \\ 4 & 3 \end{pmatrix}$? Calcola il suo fattore di dilatazione.
2. Siano $a, b$ curve essenziali e disgiunte su $S_2$. Di che tipo è $T_aT_b$?
:::
