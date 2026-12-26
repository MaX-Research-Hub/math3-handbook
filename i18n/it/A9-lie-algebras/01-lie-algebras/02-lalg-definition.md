---
title: La definizione
source: content/A9-lie-algebras/01-lie-algebras/02-lalg-definition.md
source_hash: "5f0f39d0"
translator: agent
reviewed_by: ""
---

## Algebra di Lie

In questo volume $k$ è un campo. Dal Capitolo 4 in poi è $\mathbb{C}$, salvo indicazioni contrarie in una sezione.

::: definition def:lalg-lie-algebra (Algebra di Lie)
Un'**algebra di Lie su un campo** $k$ è uno spazio vettoriale $L$ su $k$ dotato di un'applicazione bilineare $L \times L \to L$, $(x, y) \mapsto [x, y]$, detta parentesi di Lie, tale che per ogni $x, y, z \in L$:

1. $[x, x] = 0$;
2. $[x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0$.
:::

::: lean def:lalg-lie-algebra
:::

La regola 2 è l'identità di Jacobi. Diciamo semplicemente algebra di Lie, e la sua dimensione è finita salvo indicazioni contrarie. La regola 1 dà l'anticommutatività: sviluppando $[x + y, x + y] = 0$ si ottiene $[y, x] = -[x, y]$. Se la caratteristica di $k$ non è $2$, vale anche il viceversa, poiché $[x, x] = -[x, x]$ dà $[x, x] = 0$. Con l'anticommutatività, l'identità di Jacobi assume la forma
$$ [x, [y, z]] = [[x, y], z] + [y, [x, z]] . $$ {#eq:lalg-jacobi-leibniz}
Quindi l'applicazione $z \mapsto [x, z]$ soddisfa una regola di derivazione. La Sezione 1.6 chiama queste applicazioni [[lie-derivation>|derivazioni]].

::: pitfall
In caratteristica $2$, l'anticommutatività è più debole della regola 1. Il prodotto $[x, y] = xy$ sul campo $\mathbb{F}_2$ soddisfa $[y, x] = -[x, y]$, poiché $-1 = 1$. Ma $[1, 1] = 1 \ne 0$, quindi non è un'algebra di Lie. La regola 1 è l'assioma in ogni caratteristica.
:::

$\mathbb{R}^3$ con il prodotto vettoriale è un'algebra di Lie reale, per la @prop:cross-rules e l'@eq:lalg-cross-jacobi. Le matrici $n \times n$ con $[X, Y] = XY - YX$ formano un'algebra di Lie su ogni campo.

::: definition def:lalg-abelian (Algebra di Lie abeliana)
Un'algebra di Lie $L$ è un'**algebra di Lie abeliana** se $[x, y] = 0$ per ogni $x, y \in L$.
:::

::: lean def:lalg-abelian
:::

Ogni algebra di Lie di dimensione $1$ è abeliana, poiché $[ax, bx] = ab[x, x] = 0$.

## Costanti di struttura

::: definition def:lalg-structure-constants (Costanti di struttura)
Siano $x_1, \dots, x_n$ una base di un'algebra di Lie $L$. Le **costanti di struttura** di $L$ in questa base sono gli scalari $c_{ij}^{k}$ con $[x_i, x_j] = \sum_{k=1}^{n} c_{ij}^{k} x_k$ per $1 \le i, j \le n$.
:::

::: lean def:lalg-structure-constants
:::

Per bilinearità le costanti determinano la parentesi di Lie. La regola 1 dà $c_{ii}^{k} = 0$ e $c_{ji}^{k} = -c_{ij}^{k}$, e la regola 2 è un sistema di equazioni di grado $2$ nelle costanti. Il prodotto vettoriale ha $c_{12}^{3} = c_{23}^{1} = c_{31}^{2} = 1$, glgli opposti per le coppie invertite, e $0$ per le restanti.

::: proposition prop:lalg-jacobi-basis (L'identità di Jacobi su una base) {lean="none: a check on structure constants in a chosen basis; Mathlib has no structure constants for Lie algebras"}
Sia $L$ uno spazio vettoriale con base $x_1, \dots, x_n$, dotato di un'applicazione bilineare $[\,\cdot\,, \cdot\,]$ tale che $[x, x] = 0$ per ogni $x \in L$. Se l'identità di Jacobi vale per $x_i$, $x_j$, $x_k$ ogni volta che $i < j < k$, allora vale per ogni $x, y, z \in L$, e $L$ è un'algebra di Lie. In particolare, se $n \le 2$, allora $L$ è un'algebra di Lie.
:::

::: proof
Poniamo $J(x, y, z) = [x, [y, z]] + [y, [z, x]] + [z, [x, y]]$. È trilineare, e $J(x, y, z) = J(y, z, x)$. In $J(x, x, z) = [x, [x, z]] + [x, [z, x]] + [z, [x, x]]$ i primi due termini si cancellano e il terzo è $0$. Per ciclicità, $J$ si annulla ogni volta che due argomenti sono uguali, quindi cambia segno quando si scambiano due argomenti. Scriviamo $x = \sum a_i x_i$, $y = \sum b_j x_j$ e $z = \sum c_k x_k$. Allora $J(x, y, z) = \sum_{i, j, k} a_i b_j c_k J(x_i, x_j, x_k)$. Ogni termine è $0$ o $\pm J(x_p, x_q, x_r)$ con $p < q < r$, che è $0$ per ipotesi. Se $n \le 2$, non esistono terne di questo tipo.
:::

Quindi la dimensione $3$ richiede un solo test, e le matrici $3 \times 3$ di traccia $0$, di dimensione $8$, richiedono $\binom{8}{3} = 56$ test. La Sezione 1.3 chiama questa algebra $\mathfrak{sl}_3$.

::: algorithm alg:lalg-structure-constants (Le costanti di struttura di un'algebra di Lie di matrici)
Ingressi: matrici $n \times n$ linearmente indipendenti $B_1, \dots, B_m$ a coefficienti razionali. Uscita: le costanti di struttura $c_{ij}^{k}$ del sottospazio generato $L$, oppure l'indicazione che $L$ non è chiuso rispetto alla parentesi di Lie.

1. Scrivi ogni $B_k$ come colonna di $n^2$ elementi, e sia $M$ la matrice $n^2 \times m$ formata da queste colonne.
2. Per ogni coppia $i, j$, calcola $[B_i, B_j] = B_i B_j - B_j B_i$ e scrivila come colonna $b$ di $n^2$ elementi.
3. Risolvi $M c = b$ per riduzione per righe su $\mathbb{Q}$. Se non esiste soluzione, segnala che $L$ non è chiuso, e fermati.
4. Registra la soluzione come $c_{ij}^{1}, \dots, c_{ij}^{m}$.
:::

Per il sottospazio generato da $E_{12}$ e $E_{21}$ l'algoritmo si ferma al passo 3, poiché $E_{11} - E_{22}$ non vi appartiene.

::: algorithm alg:lalg-jacobi (L'identità di Jacobi su tutte le terne di vettori di base)
Ingressi: costanti di struttura $c_{ij}^{k}$ per $1 \le i, j, k \le n$. Uscita: il numero di terne ordinate di vettori di base testate, e il numero di quelle per cui l'identità di Jacobi non vale.

1. Per ogni terna $(i, j, k)$, calcola $[x_i, [x_j, x_k]]$, $[x_j, [x_k, x_i]]$ e $[x_k, [x_i, x_j]]$ mediante la regola $[u, v] = \sum_{a, b, l} u_a v_b c_{ab}^{l} x_l$.
2. Somma i tre vettori, e conta la terna come fallita se qualche coordinata della somma non è $0$.
:::

Prendi la base di $\mathfrak{sl}_3$ formata dai sei elementi $E_{ij}$ con $i \ne j$ e dalle due differenze $E_{11} - E_{22}$ e $E_{22} - E_{33}$. La sua tabella supera tutte le $512$ terne. Ora cambia una costante: poni $[E_{12}, E_{21}] = 2(E_{11} - E_{22})$ al posto di $E_{11} - E_{22}$, e modifica $[E_{21}, E_{12}]$ di conseguenza. La nuova tabella è ancora anticommutativa, ma l'identità di Jacobi non vale per $36$ delle $512$ terne.

```go file=examples/A9/brackets/brackets.go region=jacobi
n := len(t)
for i := range n {
    for j := range n {
        for k := range n {
            x, y, z := unitVec(n, i), unitVec(n, j), unitVec(n, k)
            a := bracketVec(t, x, bracketVec(t, y, z)) // [x, [y, z]]
            b := bracketVec(t, y, bracketVec(t, z, x)) // [y, [z, x]]
            c := bracketVec(t, z, bracketVec(t, x, y)) // [z, [x, y]]
            checked++
            for l := range n {
                s := new(big.Rat).Add(a[l], b[l])
                if s.Add(s, c[l]).Sign() != 0 {
                    failed++
                    break
                }
            }
        }
    }
}
return checked, failed
```

## Due origini di algebre di Lie

Ricorda da A6 che un'algebra $A$ su $k$ è un anello dotato di una struttura di spazio vettoriale compatibile (@def:tnsm-algebra).

::: proposition prop:lalg-associative (Le algebre associative sono algebre di Lie)
Sia $A$ un'algebra associativa su $k$. Allora $A$ con la parentesi di Lie $[a, b] = ab - ba$ è un'algebra di Lie su $k$. È abeliana esattamente quando $A$ è commutativa.
:::

::: proof
La parentesi di Lie è bilineare, e $[a, a] = 0$. L'identità di Jacobi è lo sviluppo della Sezione 1.1, che usa solo la bilinearità e l'associatività. Infine, $[a, b] = 0$ significa $ab = ba$.
:::

::: lean prop:lalg-associative
:::

L'algebra di Weyl $A_1(k)$ della @def:lmod-weyl-algebra ne fornisce una di dimensione infinita, con $[\partial, X] = 1$ per l'@eq:lmod-weyl. Un sottospazio chiuso rispetto a $ab - ba$ è un'algebra di Lie anche quando non è chiuso rispetto al prodotto $ab$, come mostrano le matrici di traccia $0$.

## Dimensione due

::: proposition prop:lalg-dim-two (Le algebre di Lie di dimensione 2) {lean="none: a classification up to isomorphism; Mathlib has no classification of Lie algebras of small dimension"}
Sia $L$ un'algebra di Lie di dimensione $2$ su $k$. O $L$ è abeliana, oppure $L$ ha una base $x, y$ con $[x, y] = y$. Due algebre di Lie del secondo tipo sono [[lie-algebra-homomorphism>|isomorfe]], e nessuna delle due è isomorfa a quella abeliana.
:::

::: proof
Siano $u, v$ una base di $L$, e scriviamo $[u, v] = \alpha u + \beta v$. Ogni parentesi di Lie in $L$ è un multiplo di $[u, v]$, quindi $L$ è abeliana se $\alpha = \beta = 0$.

Supponiamo $\beta \ne 0$. Poniamo $x = \beta^{-1} u$ e $y = \alpha u + \beta v = [u, v]$. La matrice delle coordinate di $x$, $y$ ha determinante $1$, quindi $x, y$ è una base, e $[x, y] = \beta^{-1}[u, \alpha u + \beta v] = \beta^{-1} \beta [u, v] = y$.

Supponiamo $\beta = 0$ e $\alpha \ne 0$. Poniamo $x = -\alpha^{-1} v$ e $y = u$. Questi formano una base, e $[x, y] = -\alpha^{-1}[v, u] = \alpha^{-1}[u, v] = \alpha^{-1} \alpha u = y$.

Se $[x, y] = y$ e $[x', y'] = y'$, l'applicazione lineare che manda $x \mapsto x'$ e $y \mapsto y'$ conserva le parentesi di Lie. Una biiezione lineare che conserva le parentesi di Lie conserva anche quelle nulle, quindi l'algebra abeliana non è isomorfa all'altra.
:::

L'algebra con $[x, y] = y$ esiste su ogni campo, per la @prop:lalg-jacobi-basis, e si realizza tra le matrici come $x = E_{11}$, $y = E_{12}$. L'applicazione $z \mapsto [x, z]$ è la proiezione sulla retta $ky$ lungo la retta $kx$ (@fig:lalg-dim-two).

::: figure fig:lalg-dim-two {fig=a9-lalg-dim-two width=0.85}
L'applicazione $z \mapsto [x, z]$ sul piano con base $x$, $y$. Nell'algebra abeliana (a sinistra) essa manda ogni vettore in $0$. Nell'algebra con $[x, y] = y$ (a destra) essa manda $ax + by$ in $by$.
:::

::: check chk:lalg-definition
1. Su un campo di caratteristica diversa da $2$, dimostra che una parentesi di Lie anticommutativa soddisfa $[x, x] = 0$.
2. Quante terne devi testare per verificare l'identità di Jacobi in un'algebra di Lie di dimensione $4$?
3. Nell'algebra con $[x, y] = y$, calcola $[2x + y, x - y]$.
:::
