---
title: Gruppi complessi e forme reali
source: content/G12-lie-groups/01-lie-groups-and-algebras/07-gliea-complex.md
source_hash: "80cbf538"
translator: agent
reviewed_by: ""
---

A9 ha trovato due algebre di Lie reali con una stessa complessificazione (@cor:kill-real-forms). Qui introduciamo i gruppi complessi, le due algebre come insiemi di matrici in $\mathfrak{sl}(2, \mathbb{C})$ e un teorema che spiega perché i gruppi compatti non sono complessi.

Un'applicazione liscia tra aperti di $\mathbb{C}^m$ e $\mathbb{C}^n$ è olomorfa se il suo differenziale in ogni punto è lineare rispetto alla struttura complessa.

::: definition def:gliea-complex-lie-group (Gruppo di Lie complesso)
Un **gruppo di Lie complesso** è un gruppo di Lie $G$ dotato di carte a valori in aperti di $\mathbb{C}^n$ che ricoprono $G$, tali che i cambi di carta, il prodotto e l'inversione siano olomorfi.
:::

::: lean def:gliea-complex-lie-group
:::

Allora $\mathfrak{g} = T_eG$ è uno spazio vettoriale complesso. Ogni $C_g$ è olomorfa, quindi $\operatorname{Ad}(g)$ è lineare rispetto alla struttura complessa. Per l'@eq:gliea-ad la parentesi $[X, Y]$ è lineare in $Y$ rispetto alla struttura complessa, e quindi anche in $X$. Quindi $\mathfrak{g}$ è un'algebra di Lie complessa.

I gruppi $GL(n, \mathbb{C})$, $SL(n, \mathbb{C})$, $O(n, \mathbb{C})$ e $Sp(2n, \mathbb{C})$ sono complessi. Più in generale, sia $G$ un sottogruppo chiuso di $GL(n, \mathbb{C})$ la cui algebra di Lie $\mathfrak{g}$ sia un sottospazio vettoriale complesso di $M(n, \mathbb{C})$. Le applicazioni $X \mapsto he^X$, per $h \in G$ e $X$ vicino a $0$ in $\mathfrak{g}$, sono inverse di carte. Un cambio di carta è $X \mapsto \log(h'^{-1}he^X)$. È olomorfo, perché $\exp$ è una serie di potenze e $\log$ è la sua inversa vicino a $I$. Lo stesso ragionamento vale per il prodotto e per l'inversa. Per $U(n)$ l'algebra di Lie non è un sottospazio vettoriale complesso: se $X$ e $iX$ sono tutti e due antihermitiani, allora $X = 0$.

::: definition def:gliea-real-form (Forma reale)
Sia $\mathfrak{h}$ un'algebra di Lie complessa. Una **forma reale** di $\mathfrak{h}$ è un sott'algebra di Lie reale $\mathfrak{g}$ tale che $\mathfrak{h} = \mathfrak{g} \oplus i\mathfrak{g}$ come spazio vettoriale reale.
:::

::: lean def:gliea-real-form
:::

Allora $X + iY \mapsto X + iY$ è un isomorfismo dalla [[complexification|complessificazione]] $\mathfrak{g}_{\mathbb{C}}$ a $\mathfrak{h}$. Per esempio, $\mathfrak{u}(n)$ è una forma reale di $\mathfrak{gl}(n, \mathbb{C})$, perché
$$ X = \tfrac12 (X - X^*) + i \cdot \tfrac{1}{2i} (X + X^*) , $$ {#eq:gliea-skew-hermitian}
e sia $X - X^*$ sia $\frac1i(X + X^*)$ sono antihermitiani. $\mathfrak{gl}(n, \mathbb{R})$ è un'altra forma reale della stessa algebra.

::: proposition prop:gliea-two-real-forms (Due forme reali di $\mathfrak{sl}(2, \mathbb{C})$) {lean="none: this library has the definition of a real form, but not this result"}
$\mathfrak{su}(2)$ e $\mathfrak{sl}(2, \mathbb{R})$ sono forme reali di $\mathfrak{sl}(2, \mathbb{C})$, e non sono isomorfe. Le loro forme di Killing hanno segnatura $(0, 3)$ e $(2, 1)$.
:::

::: proof
Le parti reale e immaginaria di una matrice complessa con traccia $0$ hanno traccia $0$, quindi $\mathfrak{sl}(2, \mathbb{R})$ è una forma reale. Se $\operatorname{tr} X = 0$, allora tutte e due le parti nell'@eq:gliea-skew-hermitian hanno traccia $0$ e la somma è diretta poiché $\mathfrak{su}(2) \cap i\mathfrak{su}(2) = 0$. Quindi $\mathfrak{su}(2)$ è una forma reale.

Una base di una forma reale $\mathfrak{g}$ è una base complessa di $\mathfrak{h}$, e in questa base $\operatorname{ad} X$ ha la stessa matrice in tutte e due le algebre. Quindi la [[killing-form|forma di Killing]] di $\mathfrak{g}$ è la restrizione di quella di $\mathfrak{sl}(2, \mathbb{C})$. Per la @prop:kill-sl-n questa è $\kappa(X, Y) = 4\operatorname{tr}(XY)$. Per $X$ nella prima e nella seconda algebra,
$$ X = \begin{pmatrix} ix & y + iz \\ -y + iz & -ix \end{pmatrix} , \; \kappa(X, X) = -8(x^2 + y^2 + z^2) ; \qquad X = \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix} , \; \kappa(X, X) = 8(x^2 + y^2 - z^2) . $$
Algebre di Lie reali isomorfe hanno forme di Killing con la stessa segnatura (@prop:kill-iso). La @fig:gliea-real-forms mostra le due forme.
:::

::: figure fig:gliea-real-forms {fig=g12-gliea-real-forms width=1.0}
Insiemi di livello della forma di Killing nelle coordinate $x, y, z$ della dimostrazione. (a) $\mathfrak{su}(2)$: $\kappa = -8$ è una sfera, e non esiste alcun insieme di livello con valore positivo. (b) $\mathfrak{sl}(2, \mathbb{R})$: $\kappa = 8$ è un iperboloide a una falda, $\kappa = -8$ è uno a due falde, e $\kappa = 0$ è il cono tra i due.
:::

L'@exr:gliea-sl2-real-forms mostra che non ce ne sono altre a meno di isomorfismo. I gruppi differiscono nello stesso modo: $SU(2)$ è compatto e $SL(2, \mathbb{R})$ non lo è. Una forma reale compatta sarà lo strumento principale del Capitolo 10.

::: proposition prop:gliea-compact-complex (I gruppi complessi compatti sono abeliani) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
Un gruppo di Lie complesso compatto e connesso è abeliano.
:::

::: proof
Sia $G$ un gruppo di questo tipo, sia $X \in \mathfrak{g}$ e poni $D = \operatorname{ad} X$. Per $z \in \mathbb{C}$, $\operatorname{ad}(zX) = zD$. Quindi il @thm:gliea-ad dà
$$ f(z) = \operatorname{Ad}(\exp zX) = e^{zD} = \sum_{k=0}^\infty \frac{z^k}{k!} D^k . $$
I valori $f(z)$ appartengono all'insieme compatto $\operatorname{Ad}(G)$. Quindi esiste una costante $M$ che limita i valori assoluti di tutti gli elementi della matrice $f(z)$, per ogni $z$. Sulla circonferenza $z = re^{i\theta}$ la serie converge uniformemente, e possiamo integrarla termine per termine:
$$ \frac{1}{2\pi} \int_0^{2\pi} f(re^{i\theta}) \, e^{-i\theta} \, d\theta = rD . $$
Quindi gli elementi di $rD$ sono in valore assoluto al più $M$ per ogni $r > 0$, e $D = 0$. Quindi $\mathfrak{g}$ è abeliana, e $G$ è abeliano per il @cor:gliea-center.
:::

Per $n \ge 2$, $U(n)$ è compatto, connesso e non abeliano. Quindi nessuna scelta di carte lo rende un gruppo di Lie complesso. La circonferenza ha dimensione dispari, $1$. Il toro $\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$ è un gruppo di Lie complesso compatto.

::: check chk:gliea-complex
1. È $\{ X \in \mathfrak{sl}(2, \mathbb{C}) : X \text{ è triangolare superiore} \}$ una forma reale di $\mathfrak{sl}(2, \mathbb{C})$?
2. Quale forma reale di $\mathfrak{gl}(1, \mathbb{C}) = \mathbb{C}$ è l'algebra di Lie di $U(1)$? Quante forme reali ha $\mathbb{C}$ come sottoinsiemi, e quante a meno di isomorfismo?
3. Dove la dimostrazione della @prop:gliea-compact-complex non funziona per $SL(2, \mathbb{C})$?
:::
