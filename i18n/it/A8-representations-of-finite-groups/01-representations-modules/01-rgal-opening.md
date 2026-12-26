---
title: Il triangolo
source: content/A8-representations-of-finite-groups/01-representations-modules/01-rgal-opening.md
source_hash: "2d6b1a11"
translator: agent
reviewed_by: ""
---

Metti nel piano un triangolo equilatero con il centro nell'origine, il vertice $1$ in $(0, 1)$ e i vertici $2$ e $3$ negli angoli $210^\circ$ e $330^\circ$. Sia $r$ la rotazione di $120^\circ$, che manda il vertice $1$ in $2$, $2$ in $3$ e $3$ in $1$. Sia $s_1$ la riflessione rispetto all'asse verticale, che lascia fisso il vertice $1$ e scambia $2$ e $3$. Le loro matrici nella base standard sono
$$ r = \begin{pmatrix} -\tfrac{1}{2} & -\tfrac{\sqrt{3}}{2} \\ \tfrac{\sqrt{3}}{2} & -\tfrac{1}{2} \end{pmatrix}, \qquad s_1 = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}. $$
Le altre simmetrie sono prodotti di queste due: $r^2$, $s_2 = s_1 r$ e $s_3 = r s_1$, dove $s_i$ lascia fisso il vertice $i$. Queste sei simmetrie formano il gruppo $S_3$, e la @fig:rgal-opening mostra tutte e sei le matrici.

Il punto è che il prodotto delle simmetrie corrisponde al prodotto delle matrici. Per applicare $gh$ applichiamo prima $h$ e poi $g$, e la matrice di una composizione di applicazioni lineari è il prodotto delle loro matrici. Quindi $g \mapsto$ (la matrice di $g$) è un omomorfismo da $S_3$ a $\mathrm{GL}_2(\mathbb{R})$.

Lo stesso gruppo permuta i tre vertici. Sia $P(g)$ la matrice $3 \times 3$ tale che $P(g)e_i = e_{g(i)}$. Allora $P(gh)e_i = e_{g(h(i))} = P(g)P(h)e_i$, quindi $g \mapsto P(g)$ è un secondo omomorfismo, da $S_3$ a $\mathrm{GL}_3(\mathbb{R})$. Questi sono due modi in cui un gruppo agisce per matrici. La domanda iniziale di questo libro è quanti modi di questo tipo esistano.

## Rappresentazioni

::: definition def:rgal-representation (Rappresentazione)
Sia $G$ un gruppo e $k$ un campo. Una **rappresentazione** di $G$ su $k$ è uno spazio vettoriale $V$ su $k$ insieme a un omomorfismo $\rho: G \to \mathrm{GL}(V)$ nel gruppo delle applicazioni lineari invertibili di $V$. Il **grado della rappresentazione** è $\dim V$.
:::

::: lean def:rgal-representation
:::

Diciamo che $V$ è una rappresentazione quando $\rho$ è chiaro, e scriviamo $gv$ per $\rho(g)v$. Un omomorfismo dà $\rho(1) = I$ e $\rho(g^{-1}) = \rho(g)^{-1}$ (@exr:rgal-lean-inverse). In questo libro $G$ è finito e $V$ ha dimensione finita, salvo diversa indicazione. Una base $e_1, \dots, e_n$ di $V$ trasforma ogni $\rho(g)$ in una matrice e così dà un omomorfismo $G \to \mathrm{GL}_n(k)$, una rappresentazione matriciale di grado $n$. Il triangolo dà una rappresentazione di $S_3$ di grado $2$, e i vertici ne danno una di grado $3$.

## Un cambio di base

Un'altra base dà altre matrici per le stesse applicazioni lineari. Se $P$ è la matrice che cambia le coordinate, allora le nuove matrici sono $P\rho(g)P^{-1}$. Per il triangolo, prendi la base $v_1, v_2$ del piano, dove $v_i$ è il vettore dal centro al vertice $i$. Allora $v_3 = -v_1 - v_2$, e ogni simmetria permuta $v_1, v_2, v_3$. Quindi
$$ r = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}, \quad r^2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}, \quad s_1 = \begin{pmatrix} 1 & -1 \\ 0 & -1 \end{pmatrix}, \quad s_2 = \begin{pmatrix} -1 & 0 \\ -1 & 1 \end{pmatrix}, \quad s_3 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
Per esempio, $r v_1 = v_2$ e $r v_2 = v_3 = -v_1 - v_2$, che sono le due colonne di $r$. Queste matrici hanno elementi interi, quindi definiscono anche una rappresentazione di $S_3$ su $\mathbb{Q}$ e su ogni campo. La @fig:rgal-matrices le mostra accanto alle matrici di permutazione $P(g)$.

::: figure fig:rgal-matrices {fig=a8-rgal-matrices width=0.95}
I sei elementi di $S_3$, due volte. La riga superiore mostra le matrici di permutazione $3 \times 3$ dei vertici, con un quadrato pieno per ogni elemento $1$. La riga inferiore mostra le matrici $2 \times 2$ nella base $v_1, v_2$. Sotto ogni matrice c'è la sua traccia: $3, 0, 0, 1, 1, 1$ sopra e $2, -1, -1, 0, 0, 0$ sotto.
:::

La traccia non cambia con la base, poiché $\operatorname{tr}(PAP^{-1}) = \operatorname{tr}(A)$. La figura dà anche le tracce delle due rappresentazioni, e differiscono di $1$ per ogni elemento. La @prop:rgal-sign-standard lo spiega: la rappresentazione di grado $3$ è la somma del piano e di una retta su cui $S_3$ non fa nulla. Nel Capitolo 3 la funzione $g \mapsto \operatorname{tr}\rho(g)$ diventa il carattere di $\rho$, lo strumento principale del libro.

## La domanda del libro

Due rappresentazioni matriciali che differiscono per un cambio di base descrivono la stessa azione, e la @sec:rgal-intertwiners le chiama equivalenti. La domanda di questo libro è trovare tutte le rappresentazioni di un gruppo finito a meno di equivalenza, e imparare qualcosa sul gruppo da esse. Il Capitolo 2 riduce la domanda alle rappresentazioni irriducibili, e il Capitolo 3 mostra che le tracce decidono tutto su $\mathbb{C}$.

## Gruppi e rappresentazioni al calcolatore

Un gruppo finito di permutazioni è dato da pochi generatori. Per verificare una rappresentazione al calcolatore, elenchiamo il gruppo con la sua tabella di moltiplicazione.

::: algorithm alg:rgal-perm-group (Chiusura dei generatori)
Ingressi: permutazioni $g_1, \dots, g_s$ di $\{0, \dots, n - 1\}$. Output: l'elenco degli elementi del gruppo $G$ che generano, e la sua tabella di moltiplicazione.

1. Inizia l'elenco con l'identità.
2. Per ogni elemento $x$ dell'elenco, in ordine, e ogni generatore $g_k$, calcola $g_k x$. Se è nuovo, aggiungilo all'elenco e registra $x$ come suo genitore e $k$ come suo passo.
3. Quando si arriva alla fine dell'elenco, calcola l'indice di $xy$ per ogni coppia $x, y$.
:::

L'elenco contiene $1$ ed è chiuso rispetto a $x \mapsto g_k x$, quindi contiene ogni prodotto di generatori. Ogni $g_k^{-1}$ è una potenza di $g_k$, quindi questi prodotti formano tutto il gruppo $G$. La funzione `Closure` tiene una mappa `index` da ogni permutazione alla sua posizione:

```go file=examples/A8/fingroup/fingroup.go region=perm-group
e := groups.Identity(len(gens[0]))
G.Elems, G.Parent, G.Via = []groups.Perm{e}, []int{-1}, []int{-1}
index[key(e)] = 0
for i := 0; i < len(G.Elems); i++ {
    for k, g := range gens {
        y := groups.Mul(g, G.Elems[i])
        if _, ok := index[key(y)]; !ok {
            index[key(y)] = len(G.Elems)
            G.Elems = append(G.Elems, y)
            G.Parent, G.Via = append(G.Parent, i), append(G.Via, k)
        }
    }
}
G.Table = make([][]int, len(G.Elems))
for i, x := range G.Elems {
    G.Table[i] = make([]int, len(G.Elems))
    for j, y := range G.Elems {
        G.Table[i][j] = index[key(groups.Mul(x, y))]
    }
}
```

::: algorithm alg:rgal-check-rep (Verificare una rappresentazione)
Ingressi: generatori $g_1, \dots, g_s$ di $G$, matrici $A_1, \dots, A_s$ su $\mathbb{F}_p$, oppure su $\mathbb{Z}$ con $p = 0$. Output: se esiste una rappresentazione $\rho$ con $\rho(g_k) = A_k$ per ogni $k$.

1. Costruisci $G$ con l'@alg:rgal-perm-group. Poni $M(1) = I$, e $M(x) = A_k M(y)$ quando $y$ è il genitore e $k$ il passo di $x$.
2. Verifica che $M(g_k) = A_k$ per ogni $k$.
3. Verifica che $M(xy) = M(x)M(y)$ per ogni $x, y$, usando la tabella.
:::

Se esiste una rappresentazione $\rho$ con $\rho(g_k) = A_k$, allora $\rho(x) = A_k\rho(y)$, quindi $\rho = M$ ed entrambe le verifiche passano. Viceversa, se entrambe le verifiche passano, allora $M$ è un omomorfismo, e $M(x)M(x^{-1}) = M(1) = I$ mostra che ogni $M(x)$ è invertibile. Il Passo 2 è importante, poiché un generatore può essere raggiunto anche con un'altra parola. La funzione `CheckRep` restituisce le matrici $M(x)$ insieme alla risposta:

```go file=examples/A8/fingroup/fingroup.go region=check-rep
M := make([]Mat, len(G.Elems))
M[0] = Identity(n)
for i := 1; i < len(G.Elems); i++ {
    M[i] = MulMod(mats[G.Via[i]], M[G.Parent[i]], p)
}
for k, g := range G.Gens {
    if !Equal(M[G.Index(g)], mats[k], p) {
        return M, false
    }
}
for i := range G.Elems {
    for j := range G.Elems {
        if !Equal(M[G.Table[i][j]], MulMod(M[i], M[j], p), p) {
            return M, false
        }
    }
}
```

I test del pacchetto costruiscono $S_4$ da $(0\ 1)$ e $(0\ 1\ 2\ 3)$ e trovano $24$ elementi, e costruiscono $\mathrm{GL}_2(\mathbb{F}_3)$ da tre matrici e trovano $48$.

::: check chk:rgal-opening
1. Calcola $s_1 r$ con le matrici nella base standard, e verifica che lasci fisso il vertice $2$.
2. Trova la traccia di ogni matrice $3 \times 3$ $P(g)$, e di' cosa conta.
3. L'applicazione $g \mapsto \det P(g)$ è un omomorfismo $S_3 \to \mathbb{R}^{\times}$? Quali valori assume?
:::
