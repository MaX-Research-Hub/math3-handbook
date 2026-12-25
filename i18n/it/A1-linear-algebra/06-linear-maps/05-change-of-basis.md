---
title: Cambio di base
source: content/A1-linear-algebra/06-linear-maps/05-change-of-basis.md
source_hash: "15c424ef"
translator: agent
reviewed_by: ""
---

Un'applicazione ha molte matrici, una per ogni scelta di basi. Alcune sono molto più semplici di altre. L'applicazione di $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ mescola le due coordinate della base canonica. Nella base $(1, 1)$, $(1, -1)$ si limita a dilatare ogni vettore di base, e la sua matrice è diagonale, come mostra la @fig:two-bases-one-map. Questa sezione determina come cambia la matrice quando cambia la base. Il Capitolo 8 cerca poi la base che rende la matrice più semplice.

::: figure fig:two-bases-one-map {fig=a1-two-bases-one-map width=0.95}
La stessa applicazione in due basi. (a) Nella base canonica, $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ manda il quadrato unitario in un parallelogramma obliquo. (b) Nella base $\mathbf{v}_1 = (1, 1)$, $\mathbf{v}_2 = (1, -1)$, la stessa applicazione dilata $\mathbf{v}_1$ del fattore 3 e lascia $\mathbf{v}_2$, quindi il parallelogramma su $\mathbf{v}_1$, $\mathbf{v}_2$ va in quello su $3\mathbf{v}_1$, $\mathbf{v}_2$. La sua matrice in questa base è $\begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix}$.
:::

## La matrice di cambio di base

Siano $\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$ e $\mathcal{B}' = (\mathbf{v}'_1, \dots, \mathbf{v}'_n)$ due basi di $V$. Chiamiamo $\mathcal{B}$ la base vecchia e $\mathcal{B}'$ la base nuova.

::: definition def:change-of-basis-matrix (Matrice di cambio di base)
La **matrice di cambio di base** da $\mathcal{B}$ a $\mathcal{B}'$ è la matrice $P$ di dimensioni $n \times n$ la cui colonna $j$ è $[\mathbf{v}'_j]_{\mathcal{B}}$, le coordinate del nuovo vettore di base $\mathbf{v}'_j$ nella base vecchia.
:::

Le colonne di $P$ descrivono la base nuova in quella vecchia. Se la confrontiamo con la @def:matrix-of-map, $P$ è la matrice dell'applicazione identità $I \colon V \to V$ con $\mathcal{B}'$ nel dominio e $\mathcal{B}$ nel codominio: $P = [I]_{\mathcal{B}\mathcal{B}'}$. Questa lettura ne dà subito le proprietà.

::: proposition prop:change-of-coordinates (Cambio di coordinate)
Sia $P$ la matrice di cambio di base da $\mathcal{B}$ a $\mathcal{B}'$. Per ogni $\mathbf{v}$ in $V$,
$$ [\mathbf{v}]_{\mathcal{B}} = P\,[\mathbf{v}]_{\mathcal{B}'} . $$ {#eq:change-of-coordinates}
La matrice $P$ è invertibile, e $P^{-1}$ è la matrice di cambio di base da $\mathcal{B}'$ a $\mathcal{B}$. Quindi $[\mathbf{v}]_{\mathcal{B}'} = P^{-1}[\mathbf{v}]_{\mathcal{B}}$.
:::

::: proof
L'@eq:matrix-coordinates per l'applicazione identità dà $[\mathbf{v}]_{\mathcal{B}} = [I]_{\mathcal{B}\mathcal{B}'}[\mathbf{v}]_{\mathcal{B}'}$, che è l'@eq:change-of-coordinates. Sia $Q = [I]_{\mathcal{B}'\mathcal{B}}$ la matrice di cambio di base inversa. Per il @thm:composition-matrix, $PQ = [I \circ I]_{\mathcal{B}\mathcal{B}} = [I]_{\mathcal{B}}$. La sua colonna $j$ è $[\mathbf{v}_j]_{\mathcal{B}} = \mathbf{e}_j$, quindi $PQ$ è la matrice identità. Per il @thm:one-sided-inverse, $P$ è invertibile con $P^{-1} = Q$.
:::

Il verso della formula è facile da sbagliare. La matrice $P$ è costruita con i vettori nuovi scritti nella base vecchia, e trasforma le coordinate nuove in quelle vecchie. Per passare dalle coordinate vecchie a quelle nuove serve $P^{-1}$.

In $\mathbb{R}^n$ con la base canonica come base vecchia, le coordinate di un vettore sono le sue componenti, quindi $P$ ha come colonne i vettori della base nuova. Allora l'@eq:change-of-coordinates è $\mathbf{x} = P[\mathbf{x}]_{\mathcal{B}'}$, cioè l'@eq:coordinates-inverse del Capitolo 5.

## La nuova matrice di un operatore

Ora sia $T \colon V \to V$ un operatore. Ha la matrice $A = [T]_{\mathcal{B}}$ nella base vecchia e la matrice $A' = [T]_{\mathcal{B}'}$ in quella nuova.

::: theorem thm:change-of-basis (Cambio di base)
Sia $P$ la matrice di cambio di base da $\mathcal{B}$ a $\mathcal{B}'$, e sia $T$ un operatore su $V$. Allora
$$ [T]_{\mathcal{B}'} = P^{-1}\,[T]_{\mathcal{B}}\,P . $$ {#eq:change-of-basis}
:::

::: proof
Scriviamo $T = I \circ T \circ I$ e prendiamo le basi $\mathcal{B}'$, $\mathcal{B}$, $\mathcal{B}$, $\mathcal{B}'$ lungo il cammino. Per il @thm:composition-matrix,
$$ [T]_{\mathcal{B}'\mathcal{B}'} = [I]_{\mathcal{B}'\mathcal{B}}\,[T]_{\mathcal{B}\mathcal{B}}\,[I]_{\mathcal{B}\mathcal{B}'} = P^{-1}\,[T]_{\mathcal{B}}\,P , $$
poiché $[I]_{\mathcal{B}\mathcal{B}'} = P$ e $[I]_{\mathcal{B}'\mathcal{B}} = P^{-1}$ per la @prop:change-of-coordinates.
:::

Leggi l'@eq:change-of-basis da destra a sinistra, come i passi che compie su un vettore di coordinate $[\mathbf{v}]_{\mathcal{B}'}$. Prima $P$ trasforma le coordinate nuove in quelle vecchie. Poi $A$ applica $T$ nelle coordinate vecchie. Infine $P^{-1}$ riporta il risultato alle coordinate nuove. La @fig:similarity-diagram disegna questi passi come due cammini attorno a un quadrato. Entrambi i cammini danno $[T\mathbf{v}]_{\mathcal{B}'}$.

::: figure fig:similarity-diagram {fig=a1-similarity-diagram width=0.7}
Due cammini da $[\mathbf{v}]_{\mathcal{B}'}$ a $[T\mathbf{v}]_{\mathcal{B}'}$. Lungo quello inferiore agisce subito la nuova matrice $A' = [T]_{\mathcal{B}'}$. L'altro cammino sale con $P$ alle coordinate vecchie, attraversa con $A = [T]_{\mathcal{B}}$ e scende con $P^{-1}$. Entrambi i cammini danno lo stesso risultato, quindi $A' = P^{-1}AP$.
:::

::: example ex:diagonal-basis (Una matrice diagonale)
Prendiamo $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ su $\mathbb{R}^2$ e la base nuova $\mathbf{v}_1 = (1, 1)$, $\mathbf{v}_2 = (1, -1)$. Allora
$$ P = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad P^{-1} = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad P^{-1}AP = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}\begin{bmatrix} 3 & 1 \\ 3 & -1 \end{bmatrix} = \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix} . $$
Il prodotto centrale $AP$ ha per colonne $A\mathbf{v}_1 = 3\mathbf{v}_1$ e $A\mathbf{v}_2 = \mathbf{v}_2$. Questa è la @fig:two-bases-one-map in numeri.
:::

Il teorema viene spesso usato al contrario: un'applicazione è facile da descrivere in una base adatta, e l'@eq:change-of-basis dà la sua matrice standard come $A = PA'P^{-1}$.

::: example ex:reflection-matrix (Una riflessione)
Troviamo la matrice standard della riflessione $T$ del piano rispetto alla retta $y = 2x$. Nella base $\mathbf{u}_1 = (1, 2)$ lungo la retta e $\mathbf{u}_2 = (-2, 1)$ perpendicolare alla retta, si ha $T\mathbf{u}_1 = \mathbf{u}_1$ e $T\mathbf{u}_2 = -\mathbf{u}_2$. Quindi $[T]_{\mathcal{B}'}$ è la matrice diagonale con elementi $1$ e $-1$. Con $P = \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$ e $P^{-1} = \frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix}$,
$$ A = P\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}P^{-1} = \begin{bmatrix} 1 & 2 \\ 2 & -1 \end{bmatrix}\cdot\frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix} = \frac15\begin{bmatrix} -3 & 4 \\ 4 & 3 \end{bmatrix} . $$
Come verifica, $A(1, 2) = \frac15(5, 10) = (1, 2)$, e $A^2 = I$, come deve accadere per una riflessione applicata due volte.
:::

Per un'applicazione $T \colon V \to W$ tra due spazi, ogni spazio ha il proprio cambio di base. Se $P$ cambia la base di $V$ e $Q$ cambia la base di $W$, la stessa dimostrazione dà $[T]_{\mathcal{C}'\mathcal{B}'} = Q^{-1}\,[T]_{\mathcal{C}\mathcal{B}}\,P$. Con due scelte libere, ogni applicazione lineare di rango $r$ ha una matrice con $r$ uni sulla diagonale e zeri altrove, come mostra l'@exr:rank-normal-form. Gli operatori sono più difficili, perché una sola base deve servire da entrambe le parti.

## Matrici simili

Le matrici di un operatore in basi diverse sono legate dall'@eq:change-of-basis. Questa relazione ha un nome.

::: definition def:similar (Matrici simili)
Due matrici $n \times n$ $A$ e $B$ sono **simili** se esiste una matrice invertibile $n \times n$ $P$ tale che $B = P^{-1}AP$.
:::

Quindi le matrici di un operatore in due basi sono simili. Vale anche il viceversa: se $B = P^{-1}AP$, allora le colonne di $P$ formano una base $\mathcal{B}'$ di $\mathbb{R}^n$ per il @thm:invertible-matrix, e $B$ è la matrice dell'applicazione di $A$ in quella base. Le matrici simili sono le matrici di un unico operatore, viste in basi diverse.

::: proposition prop:similar-equivalence (La similitudine è una relazione di equivalenza)
Ogni matrice quadrata è simile a sé stessa. Se $A$ è simile a $B$, allora $B$ è simile ad $A$. Se $A$ è simile a $B$ e $B$ è simile a $C$, allora $A$ è simile a $C$.
:::

::: proof
Primo, $A = I^{-1}AI$. Secondo, se $B = P^{-1}AP$, allora $A = PBP^{-1} = (P^{-1})^{-1}B\,P^{-1}$, con la matrice invertibile $P^{-1}$. Terzo, se $B = P^{-1}AP$ e $C = Q^{-1}BQ$, allora $C = Q^{-1}P^{-1}APQ = (PQ)^{-1}A(PQ)$, e $PQ$ è invertibile.
:::

Poiché una proprietà dell'operatore non dipende dalla base, essa deve essere comune a tutte le sue matrici. La prossima proposizione individua due numeri di questo tipo. Il Capitolo 7 aggiunge il determinante, per la sua regola del prodotto, e il Capitolo 8 aggiunge gli autovalori.

::: proposition prop:similar-trace (Invarianti della similitudine)
Matrici simili hanno la stessa traccia e lo stesso rango.
:::

::: proof
Sia $B = P^{-1}AP$. Per l'@exr:trace-ab del Capitolo 3, $\operatorname{tr}(XY) = \operatorname{tr}(YX)$ per matrici quadrate $X$ e $Y$. Con $X = P^{-1}A$ e $Y = P$ questo dà $\operatorname{tr} B = \operatorname{tr}(PP^{-1}A) = \operatorname{tr} A$. Per il rango, l'applicazione di $P$ è suriettiva, quindi i vettori $AP\mathbf{x}$ sono tutti i vettori $A\mathbf{y}$, e $\operatorname{im}(AP) = \operatorname{im} A$. L'applicazione di $P^{-1}$ è iniettiva. Ristretta al sottospazio $\operatorname{im} A$ essa ha nucleo $\{\mathbf{0}\}$, quindi per il @thm:rank-nullity-maps la sua immagine $\operatorname{im} B$ ha la stessa dimensione di $\operatorname{im} A$.
:::

Quindi la traccia di un operatore su uno spazio di dimensione finita ha senso: si prende la traccia della sua matrice in una base qualsiasi. Lo stesso vale per il rango, che è $\dim \operatorname{im} T$ in ogni caso.

::: pitfall pit:similar-invariants
Avere la stessa traccia e lo stesso rango non rende due matrici simili. L'identità $I$ e $N = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ hanno entrambe traccia 2 e rango 2. Ma l'unica matrice simile a $I$ è $P^{-1}IP = I$ stessa, e $N \neq I$. Quindi $N$ non è simile a $I$.
:::

::: pitfall pit:direction-of-p
I libri non concordano sul verso di $P$. In questo libro le colonne di $P$ sono i vettori della base nuova nelle coordinate vecchie, e $[T]_{\mathcal{B}'} = P^{-1}[T]_{\mathcal{B}}P$. Se prendi $P$ con i vettori vecchi nelle coordinate nuove, ottieni $P[T]_{\mathcal{B}}P^{-1}$. Controlla una colonna prima di usare una formula tratta da un'altra fonte.
:::

La libreria Lean di questo libro definisce la matrice di cambio di base per colonne e dimostra che essa coincide con `Basis.toMatrix` di Mathlib. Il teorema sul cambio di base segue quindi da `basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix` di Mathlib. La libreria dimostra anche la @prop:similar-equivalence e la @prop:similar-trace direttamente dalla definizione di matrici simili.

::: lean thm:change-of-basis
:::

::: check chk:change-of-basis
1. Trova la matrice di cambio di base dalla base canonica di $\mathbb{R}^2$ alla base $(2, 1)$, $(1, 1)$, e trova le nuove coordinate di $(3, 4)$.
2. L'operatore $T$ ha la matrice $\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$ nella base canonica. Trova la sua matrice nella base $(1, 0)$, $(1, 1)$.
3. Le matrici $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$ e $\begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$ possono essere simili?
:::
