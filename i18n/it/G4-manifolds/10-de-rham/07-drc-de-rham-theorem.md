---
title: Il teorema di de Rham
source: content/G4-manifolds/10-de-rham/07-drc-de-rham-theorem.md
source_hash: "ae23203d"
translator: agent
reviewed_by: ""
---

Sul toro, una $1$-forma chiusa $\omega$ ha una classe determinata dai due numeri $\int_a \omega$ e $\int_b \omega$ (@prop:drc-torus). I lacci $a$ e $b$ non dipendono da alcuna forma. Sono i due cicli indipendenti del toro, le curve chiuse che non sono il bordo di nulla. Il teorema di de Rham dice che questo vale su ogni varietà. I gruppi di de Rham sono duali ai gruppi costruiti dai cicli, che dipendono solo dalla topologia.

## Integrazione lungo catene

In N2 abbiamo integrato le forme sui cubi singolari e sulle catene di cubi (@def:singular-cube), e abbiamo dimostrato per queste catene il teorema di Stokes (@thm:stokes-cube). Le stesse definizioni funzionano su una varietà $M$. Un $k$-cubo singolare liscio in $M$ è un'applicazione liscia $c \colon [0, 1]^k \to M$, e una $k$-catena è una somma formale di questi cubi con coefficienti reali. L'integrale di una $k$-forma su un cubo è $\int_c \omega = \int_{[0,1]^k} c^*\omega$, e il bordo $\partial c$ è la somma alternata delle facce. Poiché $c^*$ commuta con $d$, il teorema di Stokes per i cubi dà
$$ \int_c d\eta = \int_{\partial c} \eta $$ {#eq:drc-chain-stokes}
per ogni catena $c$ in $M$. Una catena $z$ è un ciclo se $\partial z = 0$ ed è un bordo se $z = \partial c$. Nella teoria cubica si fa il quoziente anche rispetto ai cubi degeneri, cioè quelli che non dipendono da una delle loro variabili. I loro integrali sono $0$.

Sia $\omega$ chiusa e $z$ un ciclo. Per l'@eq:drc-chain-stokes, $\int_z (\omega + d\eta) = \int_z \omega + \int_{\partial z} \eta = \int_z \omega$, e $\int_{z + \partial c} \omega = \int_z \omega + \int_c d\omega = \int_z \omega$. Quindi l'integrale dipende solo dalla classe $[\omega]$ e dalla classe di $z$ nell'omologia singolare liscia $H_k(M; \mathbb{R})$, i cicli modulo i bordi. Gli integrali $\int_z \omega$ lungo i cicli sono i periodi di $\omega$ (@fig:drc-chains).

::: figure fig:drc-chains {fig=g4-drc-chains width=1.0}
Periodi sul toro. (a) Il toro con i due cicli $a$ e $b$ e un terzo laccio $a + b$ che si avvolge una volta in ogni direzione, ognuno disegnato in una posizione omologa. (b) Il quadrato $[0, 2\pi]^2$ degli angoli, dove i lacci sono segmenti. Per la forma chiusa $\omega = (2 + \cos\theta) \, d\theta - d\varphi$ i periodi sono $4\pi$ su $a$, $-2\pi$ su $b$, e la loro somma $2\pi$ su $a + b$.
:::

## L'applicazione di de Rham

L'accoppiamento dà l'applicazione di de Rham
$$ I \colon H^k(M) \to \operatorname{Hom}\big( H_k(M; \mathbb{R}), \mathbb{R} \big), \qquad I[\omega](z) = \int_z \omega . $$ {#eq:drc-de-rham-map}
Su $S^1$ l'omologia $H_1$ è generata dalla circonferenza, e $I$ è l'isomorfismo dell'@eq:drc-circle. Su $T^2$ è generata da $a$ e $b$, e $I$ è l'isomorfismo della @prop:drc-torus. La dimostrazione del caso generale usa ricoprimenti in cui tutti i pezzi e tutte le loro intersezioni sono semplici come una palla.

::: definition def:drc-good-cover (Ricoprimento buono)
Un **ricoprimento buono** di una varietà $M$ di dimensione $n$ è un ricoprimento aperto $\{U_\alpha\}$ di $M$ in cui ogni intersezione finita non vuota $U_{\alpha_1} \cap \dots \cap U_{\alpha_r}$ è diffeomorfa a $\mathbb{R}^n$.
:::

::: lean def:drc-good-cover
:::

Ogni varietà ha un ricoprimento buono. Scegli una metrica riemanniana e ricopri $M$ con palle geodeticamente convesse. L'intersezione di queste palle è ancora geodeticamente convessa, e un insieme aperto geodeticamente convesso è diffeomorfo a $\mathbb{R}^n$ [@bott1982, Teorema 5.1]. Una varietà compatta ha un ricoprimento buono finito. La circonferenza ha un ricoprimento buono formato da tre archi, ma non da due, poiché due archi si incontrano in due pezzi.

::: theorem thm:drc-de-rham (Teorema di de Rham) {lean="none: Mathlib has no de Rham cohomology"}
Per ogni varietà $M$ e ogni $k$, l'applicazione di de Rham dell'@eq:drc-de-rham-map è un isomorfismo. Manda il prodotto esterno dell'@eq:drc-wedge nel prodotto cup della coomologia singolare.
:::

Questo è il **teorema di de Rham**. Non lo dimostriamo [@lee2013, Capitolo 18]. L'idea è un'induzione sul numero degli insiemi aperti di un ricoprimento buono. I due membri hanno una successione di Mayer-Vietoris, e $I$ commuta con le due successioni a meno di segno. Per $\mathbb{R}^n$ i due membri sono $\mathbb{R}$ in grado $0$ e $0$ in gradi superiori, per il @thm:drc-poincare-lemma a sinistra e per una costruzione a cono a destra. Il lemma dei cinque dell'algebra omologica trasporta l'isomorfismo da $U$, $V$ e $U \cap V$ a $U \cup V$.

La stessa induzione con Mayer-Vietoris dimostra una parte del teorema. Se $M$ ha un ricoprimento buono finito, allora ogni $H^k(M)$ ha dimensione finita, poiché l'@eq:drc-mayer-vietoris dà $\dim H^k(U \cup V) \le \dim H^k(U) + \dim H^k(V) + \dim H^{k-1}(U \cap V)$. Quindi una varietà compatta ha numeri di Betti finiti. L'omologia singolare è definita con applicazioni continue ed è la stessa per spazi omeomorfi. Quindi per il @thm:drc-de-rham, i numeri di Betti delle varietà compatte sono invarianti topologici: varietà omeomorfe hanno gli stessi numeri di Betti, anche con strutture lisce diverse.

## Dualità di Poincaré

I numeri di Betti nella @fig:drc-betti-table sono simmetrici per le varietà orientabili: $1, 0, 1$ per $S^2$, $1, 2, 1$ per $T^2$, e $1, 0, 0, 1$ per $SO(3)$. Lo spiega il prodotto esterno.

::: proposition prop:drc-poincare-duality (Dualità di Poincaré) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
Sia $M$ una varietà compatta, connessa, orientabile di dimensione $n$ senza bordo. Allora l'accoppiamento
$$ H^k(M) \times H^{n-k}(M) \to \mathbb{R}, \qquad \big( [\omega], [\eta] \big) \mapsto \int_M \omega \wedge \eta $$ {#eq:drc-poincare-pairing}
è ben definito e non degenere. Quindi $b_k(M) = b_{n-k}(M)$ per ogni $k$.
:::

L'accoppiamento è ben definito per l'@eq:drc-wedge e la @prop:stk-exact-zero. Che sia non degenere è la **dualità di Poincaré**, che non dimostriamo [@bott1982, Sezione 5]. La dimostrazione usa Mayer-Vietoris su un ricoprimento buono, come per il @thm:drc-de-rham, con forme a supporto compatto sugli aperti. Su $S^2$, accoppia la costante $1$ con la forma d'area. Su $T^2$, $\int_{T^2} d\theta \wedge d\varphi = 4\pi^2$, mentre $d\theta \wedge d\theta = 0$, quindi $[d\theta]$ si accoppia con $[d\varphi]$. Per $\mathbb{R}P^2$ la dualità non vale, poiché $b_0 = 1$ e $b_2 = 0$. L'orientamento è necessario.

Se $n$ è dispari, i termini $(-1)^k b_k$ e $(-1)^{n-k} b_{n-k}$ dell'@eq:drc-euler-characteristic si cancellano, quindi $\chi(M) = 0$ per ogni varietà compatta orientabile di dimensione dispari. Per $\mathbb{R}P^3$ e $T^3$ questo si accorda con i valori trovati sopra.

## Numeri di Betti al calcolatore

Il teorema di de Rham dà anche un metodo finito per calcolare i numeri di Betti. Sia $M$ triangolata, come le superfici di G3. Le catene simpliciali hanno i simplessi come base, e le applicazioni bordo sono matrici a coefficienti interi. La loro omologia su $\mathbb{R}$ è l'omologia singolare [@hatcher2002, Teorema 2.27]. Quindi $b_k(M)$ è la dimensione dei cicli modulo i bordi in grado $k$, e si calcola con il teorema del rango.

::: algorithm alg:drc-betti (Numeri di Betti dalle matrici bordo)
In ingresso: i simplessi di dimensione massima di un complesso simpliciale finito di dimensione $d$; un campo, i razionali o gli interi modulo $2$.

1. Elenca tutte le facce dei simplessi, e ordina i $k$-simplessi per ogni $k$. Sia $n_k$ il loro numero.
2. Per $1 \le k \le d$, costruisci la matrice bordo $\partial_k$, con l'elemento $(-1)^i$ nella riga della faccia priva del vertice $v_i$.
3. Calcola $r_k = \operatorname{rank} \partial_k$ sul campo con l'eliminazione di Gauss, con $r_0 = r_{d+1} = 0$.

In uscita: $b_k = n_k - r_k - r_{k+1}$ per $0 \le k \le d$.
:::

```go file=examples/G4/cohomology/cohomology.go region=betti
// Boundary is the matrix of the boundary map from the k-chains to the (k-1)-chains, for k >= 1. The column of the
// k-simplex [v0, ..., vk] has the entry (-1)^i in the row of the face without vi, and 0 elsewhere.
func (c Complex) Boundary(k int) [][]int {
    row := map[string]int{}
    for i, f := range c.Faces[k-1] {
        row[key(f)] = i
    }
    m := make([][]int, len(c.Faces[k-1]))
    for i := range m {
        m[i] = make([]int, len(c.Faces[k]))
    }
    for j, s := range c.Faces[k] {
        for i := range s {
            face := append(append(Simplex(nil), s[:i]...), s[i+1:]...)
            m[row[key(face)]][j] = 1 - 2*(i%2)
        }
    }
    return m
}

// Betti returns b_0, ..., b_d over the field of the rank function: b_k = n_k - r_k - r_(k+1), where n_k is the
// number of k-simplices, r_k is the rank of the boundary matrix of degree k, and r_0 = r_(d+1) = 0.
func (c Complex) Betti(rank func([][]int) int) []int {
    d := len(c.Faces) - 1
    r := make([]int, d+2)
    for k := 1; k <= d; k++ {
        r[k] = rank(c.Boundary(k))
    }
    b := make([]int, d+1)
    for k := 0; k <= d; k++ {
        b[k] = len(c.Faces[k]) - r[k] - r[k+1]
    }
    return b
}
```

La formula finale è il teorema del rango: i cicli hanno dimensione $n_k - r_k$, e i bordi hanno dimensione $r_{k+1}$. Su $\mathbb{Q}$ i test danno $1, 0, 1$ per il tetraedro, $1, 2, 1$ per un toro con $9$ vertici, $1, 1, 0$ per una bottiglia di Klein con $16$ vertici, e $1, 0, 0$ per $\mathbb{R}P^2$ con $6$ vertici. Questi sono i numeri di Betti di de Rham. Sugli interi modulo $2$ gli ultimi due diventano $1, 2, 1$ e $1, 1, 1$. Le matrici bordo delle superfici non orientabili hanno elementi che si cancellano modulo $2$, e il rango cala. La coomologia di de Rham lavora su $\mathbb{R}$, quindi non vede questa differenza.

::: check chk:drc-de-rham-theorem
1. Calcola i periodi di $\omega = (2 + \cos\theta) \, d\theta - d\varphi$ della @fig:drc-chains su $a$, $b$ e $a + b$.
2. Perché il ricoprimento di $S^2$ formato dai due insiemi $S^2 \setminus \{N\}$ e $S^2 \setminus \{S\}$ non è un ricoprimento buono?
3. Una varietà compatta, connessa e orientabile di dimensione $4$ ha $b_1 = 0$ e $b_2 = 5$. Calcola $b_3$, $b_4$ e $\chi$.
:::
