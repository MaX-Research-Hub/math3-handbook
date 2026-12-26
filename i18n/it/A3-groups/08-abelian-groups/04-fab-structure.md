---
title: Il teorema di struttura
source: content/A3-groups/08-abelian-groups/04-fab-structure.md
source_hash: "9a28c919"
translator: agent
reviewed_by: ""
---

Sia $G$ il gruppo abeliano con due generatori $x$ e $y$ e le due relazioni
$$ 2x + 4y = 0, \qquad 6x + 8y = 0 . $$
Cioè, $G = \mathbb{Z}^2 / L$, dove $L$ è il sottogruppo generato da $(2, 4)$ e $(6, 8)$. Che gruppo è? Modifichiamo le relazioni e i generatori finché la risposta non è evidente. Sottraiamo 3 volte la prima relazione dalla seconda: $-4y = 0$. Poniamo $x' = x + 2y$, così la prima relazione diventa $2x' = 0$. Le relazioni ora sono $2x' = 0$ e $4y = 0$, e $x'$ e $y$ generano ancora $G$. Quindi $G \cong \mathbb{Z}/2 \times \mathbb{Z}/4$. Questi sono i passi della forma di Smith, applicati ai generatori e alle relazioni.

## Matrici delle relazioni

Sia $G$ generato da $g_1, \dots, g_n$ e sia $K \leq \mathbb{Z}^n$ il sottogruppo delle relazioni, come nella @prop:fab-quotient-of-zn. Per il @thm:fab-subgroup-free, $K$ ha una base finita $k_1, \dots, k_m$. La matrice $A$ di tipo $m \times n$ con righe $k_1, \dots, k_m$ è una *matrice delle relazioni* di $G$. Per ogni matrice $A$ di tipo $m \times n$ a coefficienti interi, poniamo
$$ R(A) = \{ aA : a \in \mathbb{Z}^m \} \leq \mathbb{Z}^n $$
il sottogruppo generato dalle righe. Allora $G \cong \mathbb{Z}^n / R(A)$. Una matrice delle relazioni può avere più righe di una base di $K$, purché le sue righe generino $K$.

::: lemma lem:fab-change-presentation (Cambio delle relazioni e dei generatori)
Sia $A$ una matrice $m \times n$ a interi e siano $P$ e $Q$ unimodulari. Allora
$$ \mathbb{Z}^n / R(A) \cong \mathbb{Z}^n / R(PAQ) . $$
:::

::: proof
Le righe di $PA$ sono combinazioni a coefficienti interi delle righe di $A$, quindi $R(PA) \subseteq R(A)$. Poiché $A = P^{-1}(PA)$, si ha anche $R(A) \subseteq R(PA)$, e i due sottogruppi sono uguali. L'applicazione $\psi \colon \mathbb{Z}^n \to \mathbb{Z}^n$, $\psi(v) = vQ$, è un isomorfismo, con inversa $v \mapsto v Q^{-1}$. Manda $R(A)$ su $R(AQ)$, poiché $(aA) Q = a(AQ)$. Quindi $\psi$ induce un isomorfismo $\mathbb{Z}^n / R(A) \to \mathbb{Z}^n / R(AQ) = \mathbb{Z}^n / R(PAQ)$.
:::

Un'operazione per righe su $A$ sostituisce le relazioni con altre che generano lo stesso sottogruppo. Un'operazione per colonne è un cambio di generatori. Nell'esempio, l'operazione per colonne «sottrai 2 volte la colonna 1 dalla colonna 2» corrisponde al nuovo generatore $x' = x + 2y$.

## Il teorema

Sia $D = PAQ$ la forma di Smith di $A$, con elementi diagonali $d_1, \dots, d_r$, dove $r = \min(m, n)$. Le righe di $D$ sono $d_1 e_1, \dots, d_r e_r$ ed eventualmente righe nulle, quindi
$$ R(D) = d_1 \mathbb{Z} \times \dots \times d_r \mathbb{Z} \times \{0\} \times \dots \times \{0\} , $$
con $n - r$ fattori $\{0\}$ quando $n > r$. Il quoziente di un prodotto per un prodotto di sottogruppi è il prodotto dei quozienti. Quindi
$$ \mathbb{Z}^n / R(A) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_r \times \mathbb{Z}^{n - r} . $$ {#eq:fab-quotient}
Un fattore con $d_i = 1$ è banale e si può omettere, e un fattore con $d_i = 0$ è $\mathbb{Z}/0 = \mathbb{Z}$.

::: theorem thm:fab-structure (Gruppi abeliani finitamente generati)
Ogni gruppo abeliano finitamente generato $G$ è isomorfo a
$$ \mathbb{Z}^s \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t $$
per un intero $s \geq 0$ e interi $d_1, \dots, d_t \geq 2$ con $d_1 \mid d_2 \mid \dots \mid d_t$. Il numero $s$ e i numeri $d_1, \dots, d_t$ sono determinati da $G$.
:::

::: proof
Esistenza. Scegliamo dei generatori e una matrice delle relazioni $A$, quindi $G \cong \mathbb{Z}^n / R(A)$. Per il @thm:fab-smith e il @lem:fab-change-presentation, $G \cong \mathbb{Z}^n / R(D)$ dove $D$ è la forma di Smith di $A$. L'@eq:fab-quotient dà il prodotto. Omettiamo i fattori con $d_i = 1$ e raggruppiamo i fattori $\mathbb{Z}$, sia quelli con $d_i = 0$ sia gli ultimi $n - r$. I $d_i \geq 2$ rimanenti si dividono ancora a vicenda in ordine.

Unicità. Nel prodotto, il sottogruppo di torsione è $\{0\} \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$, poiché un elemento ha ordine finito esattamente quando la sua coordinata in $\mathbb{Z}^s$ è $0$. Un isomorfismo manda elementi di torsione in elementi di torsione. Quindi $T(G)$ è determinato da $G$, a meno di isomorfismo, e così pure $G / T(G) \cong \mathbb{Z}^s$. Per il @thm:fab-rank-invariant, $s$ è determinato. Il gruppo finito $T(G) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ determina i $d_i$ per il @thm:fab-uniqueness della sezione successiva.
:::

::: definition def:fab-invariant-factors (Fattori invarianti)
I numeri $d_1, \dots, d_t$ del @thm:fab-structure sono i **fattori invarianti** di $G$, e $s$ è il *rango* di $G$.
:::

Per un gruppo abeliano libero i due significati di rango coincidono. Il teorema di struttura ha tre conseguenze che usiamo spesso.

::: corollary cor:fab-torsion-free (I gruppi privi di torsione sono liberi)
Sia $G$ un gruppo abeliano finitamente generato di rango $s$.

1. Il sottogruppo di torsione $T(G)$ è finito, e $G \cong \mathbb{Z}^s \times T(G)$.
2. Se $G$ è privo di torsione, allora $G$ è libero di rango $s$.
3. Se $G$ è finito, allora $s = 0$ e $|G| = d_1 d_2 \cdots d_t$.
:::

::: proof
Scriviamo $G \cong \mathbb{Z}^s \times H$ con $H = \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$, come nel @thm:fab-structure. La dimostrazione dell'unicità mostra che $T(G) \cong H$, che è finito, e questo dà il punto 1. Se $G$ è privo di torsione, allora $H$ è banale e $G \cong \mathbb{Z}^s$. Se $G$ è finito, allora $\mathbb{Z}^s$ è finito, quindi $s = 0$, e $|G| = |H| = d_1 \cdots d_t$.
:::

Il secondo punto non vale per gruppi non finitamente generati: $\mathbb{Q}$ è privo di torsione ma non è libero (@exr:fab-q-not-free).

## Ricavare il gruppo

::: algorithm alg:fab-structure (Il gruppo di una matrice delle relazioni)
Ingressi: una matrice $A$ di tipo $m \times n$ a interi. Output: il rango $s$ e i fattori invarianti di $\mathbb{Z}^n / R(A)$.

1. Calcola la forma di Smith $D$ di $A$ con l'@alg:fab-smith.
2. Sia $s$ la differenza tra $n$ e il numero di elementi diagonali non nulli di $D$.
3. Restituisci $s$ e gli elementi diagonali di $D$ che sono almeno 2, in ordine.
:::

La funzione `Structure` del pacchetto `smith` segue questi passi.

::: example ex:fab-structure (Gruppi da relazioni)
1. Per le relazioni $(2, 4)$ e $(6, 8)$ all'inizio della sezione, $A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$. La riga 2 meno 3 volte la riga 1, poi la colonna 2 meno 2 volte la colonna 1, poi $-1$ volta la riga 2, danno $D = \operatorname{diag}(2, 4)$. Quindi $G \cong \mathbb{Z}/2 \times \mathbb{Z}/4$, e $|G| = 8 = |\det A|$. L'operazione per colonne ha $Q = \begin{pmatrix} 1 & -2 \\ 0 & 1 \end{pmatrix}$, quindi l'applicazione $(a, b) \mapsto (a, b - 2a)$ seguita dalla riduzione modulo 2 e 4 è un omomorfismo da $\mathbb{Z}^2$ su $\mathbb{Z}/2 \times \mathbb{Z}/4$ con nucleo $L$.
2. Le righe $(2, 4, 4)$ e $(-6, 6, 12)$ in $\mathbb{Z}^3$ hanno forma di Smith con diagonale $2, 6$. Quindi $\mathbb{Z}^3 / R(A) \cong \mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}$, di rango 1.
3. Il gruppo $\mathbb{Z}/6 \times \mathbb{Z}/10 \times \mathbb{Z}/15$ ha matrice delle relazioni $\operatorname{diag}(6, 10, 15)$. Questa matrice è diagonale ma non in forma di Smith. I suoi elementi hanno $\gcd$ $1$, i suoi minori $2 \times 2$ $60$, $90$ e $150$ hanno $\gcd$ $30$, e il suo determinante è $900$. Quindi la forma di Smith è $\operatorname{diag}(1, 30, 30)$, e il gruppo è $\mathbb{Z}/30 \times \mathbb{Z}/30$.
:::

## L'indice di un sottoreticolo

::: proposition prop:fab-index-det (L'indice è il determinante)
Sia $A$ una matrice $n \times n$ a interi. Se $\det A \neq 0$, allora $\mathbb{Z}^n / R(A)$ è finito di ordine $|\det A|$. Se $\det A = 0$, è infinito.
:::

::: proof
Sia $D = PAQ$ la forma di Smith. Allora $\det D = \det P \det A \det Q = \pm \det A$. Se $\det A \neq 0$, tutti i $d_i$ sono positivi, e per l'@eq:fab-quotient il quoziente ha $d_1 \cdots d_n = |\det A|$ elementi. Se $\det A = 0$, allora $d_n = 0$, e il quoziente ha un fattore $\mathbb{Z}$.
:::

La proposizione ha un'interpretazione geometrica. Le righe di $A$ generano un parallelogramma, o un parallelepipedo in dimensioni superiori, il cui volume è $|\det A|$ per il @thm:det-volume. Prendiamo i punti $s_1 a_1 + \dots + s_n a_n$ con $0 \leq s_i < 1$, dove $a_1, \dots, a_n$ sono le righe. Ogni classe laterale di $R(A)$ interseca questa scatola in esattamente un punto: sottrai da $v$ le parti intere delle sue coordinate $s_i$. Quindi la scatola contiene $|\det A|$ punti di $\mathbb{Z}^n$, uno per ogni elemento di $\mathbb{Z}^n / R(A)$. Nella @fig:fab-opening la scatola contiene 5 punti, e nella @fig:fab-torus ne contiene 12.

Prendiamo $L$ generato da $(2, 4)$ e $(4, 2)$, con $\det = 4 - 16 = -12$. Sottraiamo 2 volte la colonna 1 dalla colonna 2, poi 2 volte la riga 1 dalla riga 2:
$$ \begin{pmatrix} 2 & 4 \\ 4 & 2 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 4 & -6 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 0 & -6 \end{pmatrix} . $$
Quindi $\mathbb{Z}^2 / L \cong \mathbb{Z}/2 \times \mathbb{Z}/6$. Con $Q = \begin{pmatrix} 1 & -2 \\ 0 & 1 \end{pmatrix}$, l'applicazione
$$ f(x, y) = (x \bmod 2, \ (y - 2x) \bmod 6) $$
manda $\mathbb{Z}^2$ su $\mathbb{Z}/2 \times \mathbb{Z}/6$ con nucleo $L$. La @fig:fab-torus etichetta i 12 punti nella scatola con le loro immagini. Se incolliamo i lati opposti della scatola, otteniamo un toro, e i 12 punti su di esso formano il gruppo $\mathbb{Z}/2 \times \mathbb{Z}/6$.

::: figure fig:fab-torus {fig=a3-fab-torus width=1.0}
Il quoziente $\mathbb{Z}^2 / L$ con $L$ generato da $(2, 4)$ e $(4, 2)$. (a) I 12 punti di $\mathbb{Z}^2$ nella scatola generata dai due vettori, etichettati con $f(x, y) = (x \bmod 2, (y - 2x) \bmod 6)$. Nessuna etichetta si ripete. (b) Il gruppo $\mathbb{Z}/2 \times \mathbb{Z}/6$. Le frecce tratteggiate sommano $(0, 1)$ e alla fine di una riga ricominciano da capo, e le linee continue sommano $(1, 0)$.
:::

::: check chk:fab-structure
1. Trova il gruppo $\mathbb{Z}^2 / R(A)$ per $A = \begin{pmatrix} 3 & 6 \\ 6 & 3 \end{pmatrix}$.
2. Trova il gruppo con generatori $x, y, z$ e le relazioni $2x = 0$, $3y = 0$ e $x + y + z = 0$.
3. Quanti elementi ha $\mathbb{Z}^3 / R(A)$ quando $A$ è la matrice della @fig:fab-smith-steps?
:::
