---
title: Anelli di endomorfismi
source: content/A6-modules/01-modules-over-rings/05-lmod-endomorphisms.md
source_hash: "0a426ee5"
translator: agent
reviewed_by: ""
---

Gli omomorfismi da un modulo a se stesso si possono sommare e comporre, quindi formano un anello. Questo anello è lo strumento più utile del capitolo. Trasforma un anello in un anello di matrici, trova gli addendi diretti di un modulo e misura quanta simmetria un modulo possiede.

## L'anello degli endomorfismi

::: definition def:lmod-endomorphism-ring (Anello degli endomorfismi)
Sia $M$ un $R$-modulo sinistro. L'**anello degli endomorfismi** $\operatorname{End}_R(M)$ è l'insieme $\operatorname{Hom}_R(M, M)$ con la somma $(\varphi + \psi)(m) = \varphi(m) + \psi(m)$ e il prodotto $\varphi\psi = \varphi \circ \psi$.
:::

::: lean def:lmod-endomorphism-ring
:::

La composizione di due omomorfismi è un omomorfismo, e la composizione è associativa e distributiva rispetto alla somma, quindi $\operatorname{End}_R(M)$ è un anello con identità $\mathrm{id}_M$. Il modulo $M$ è un modulo sinistro su $\operatorname{End}_R(M)$ tramite $\varphi \cdot m = \varphi(m)$, e la condizione $\varphi(rm) = r\varphi(m)$ dice che le due azioni commutano.

Per $R = k$ e $M = k^n$, l'anello $\operatorname{End}_k(k^n)$ è $M_n(k)$. Per $R = k[x]$ e $M$ il modulo di una matrice $A$, un endomorfismo è una matrice $X$ con $XA = AX$, quindi $\operatorname{End}_{k[x]}(M)$ è il commutante di $A$. Nella @sec:lmod-concrete abbiamo calcolato la sua dimensione per matrici $A$ piccole; l'@alg:lmod-commutant trova una base del commutante di una qualsiasi elenco di matrici.

::: algorithm alg:lmod-commutant (Commutante di un elenco di matrici) {lean="none: this library has the linear system, but not the row reduction and the basis"}
Ingressi: matrici $A_1, \dots, A_s$ di tipo $n \times n$ su un campo $k$. Uscita: una base di $\{X : XA_i = A_iX \text{ per ogni } i\}$.

1. Scrivi $X$ con $n^2$ incognite. Ogni equazione $XA_i - A_iX = 0$ dà $n^2$ equazioni lineari nelle incognite.
2. Metti tutte le $sn^2$ equazioni in un'unica matrice e riducila a forma a scala ridotta.
3. Restituisci un vettore di base del nucleo per ogni incognita libera, scritto come matrice $n \times n$.
:::

```go file=examples/A6/modules/modules.go region=commutant
var eqs [][]E
for _, a := range mats {
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            // (XA - AX)_{ij} = sum_k X_{ik} A_{kj} - A_{ik} X_{kj}
            row := make([]E, n*n)
            for t := range row {
                row[t] = f.Zero()
            }
            for k := 0; k < n; k++ {
                row[i*n+k] = f.Add(row[i*n+k], a[k][j])
                row[k*n+j] = f.Add(row[k*n+j], f.Neg(a[i][k]))
            }
            eqs = append(eqs, row)
        }
    }
}
vecs := NullSpace(f, eqs, n*n)
```

Il costo è un'eliminazione di Gauss su $sn^2$ righe e $n^2$ colonne. I test del pacchetto verificano le dimensioni trovate nella @sec:lmod-concrete. Sono $4$ per l'identità di ordine $2$, $2$ per una nilpotente $N \neq 0$ di ordine $2$, $5$ per $\operatorname{diag}(1, 1, 2)$ e $1$ per la coppia $E_{12}$, $E_{21}$.

## Gli endomorfismi dell'anello stesso

Che cos'è $\operatorname{End}_R(R)$ per il modulo sinistro ${}_R R$? Un omomorfismo $\varphi$ è determinato da $a = \varphi(1)$, poiché $\varphi(r) = \varphi(r \cdot 1) = r\varphi(1) = ra$. Quindi ogni endomorfismo è una moltiplicazione a destra $\rho_a : r \mapsto ra$, e ogni $\rho_a$ è un omomorfismo, poiché $\rho_a(sr) = sra = s\rho_a(r)$. Ora componi: $\rho_a\rho_b(r) = rba = \rho_{ba}(r)$. L'ordine si inverte. La @fig:lmod-endomorphism disegna il caso $R = \mathbb{Z}/6$.

::: theorem thm:lmod-end-of-r (Gli endomorfismi dell'anello)
L'applicazione $R^{\mathrm{op}} \to \operatorname{End}_R({}_R R)$, $a \mapsto \rho_a$ con $\rho_a(r) = ra$, è un isomorfismo di anelli.
:::

::: proof
Il paragrafo precedente mostra che l'applicazione è suriettiva, ed è iniettiva poiché $\rho_a(1) = a$. È additiva, e $\rho_{a * b} = \rho_{ba} = \rho_a\rho_b$, quindi è un omomorfismo di anelli da $R^{\mathrm{op}}$.
:::

::: lean thm:lmod-end-of-r
:::

::: figure fig:lmod-endomorphism {fig=a6-lmod-endomorphism width=0.9}
Gli endomorfismi di ${}_R R$ per $R = \mathbb{Z}/6$ disegnati sull'orologio con 6 punti. A sinistra: l'azione a sinistra di $r = 5$, che scambia $1$ con $5$ e $2$ con $4$. A destra: un endomorfismo è determinato dall'immagine $a$ di $1$, ed è la moltiplicazione a destra per $a$; le frecce mostrano $\rho_2$. Applicare $\rho_a$ e poi $\rho_b$ equivale alla moltiplicazione a destra per $ab$, letta da destra, che è il prodotto $b * a$ dell'anello opposto.
:::

Per un anello commutativo $R^{\mathrm{op}} = R$, e il teorema dice $\operatorname{End}_R(R) = R$, come A4 ha usato nella forma della @prop:modh-hom-from-r. Lo stesso ragionamento applicato a un modulo libero dà le matrici.

::: theorem thm:lmod-end-free (Endomorfismi di un modulo libero)
Per $n \geq 1$, $\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$.
:::

::: proof
Siano $e_1, \dots, e_n$ la base standard, e scriviamo gli elementi di $R^n$ come righe $(r_1, \dots, r_n) = \sum r_i e_i$. Un endomorfismo $\varphi$ è determinato dalle righe $\varphi(e_i) = \sum_j a_{ij} e_j$, poiché $\varphi(\sum r_i e_i) = \sum_i r_i\varphi(e_i)$. Quindi $\varphi$ è $r \mapsto rA$, la riga $r$ per la matrice $A = (a_{ij})$, e ogni $A \in M_n(R)$ dà un endomorfismo in questo modo. Se $\varphi$ è $r \mapsto rA$ e $\psi$ è $r \mapsto rB$, allora $\varphi\psi$ è $r \mapsto rBA$. Quindi $\operatorname{End}_R(R^n)$ è $M_n(R)$ con il prodotto invertito, cioè $M_n(R)^{\mathrm{op}}$. Infine, la trasposizione è un isomorfismo $M_n(R)^{\mathrm{op}} \to M_n(R^{\mathrm{op}})$: l'elemento $(i, j)$ di $(BA)^{\mathsf{T}}$ è $\sum_k b_{jk}a_{ki} = \sum_k a_{ki} * b_{jk}$, che è l'elemento $(i, j)$ del prodotto di $A^{\mathsf{T}}$ e $B^{\mathsf{T}}$ in $M_n(R^{\mathrm{op}})$.
:::

::: lean thm:lmod-end-free
:::

Per $n = 1$ questo è il @thm:lmod-end-of-r. Per $R = k$ un campo, è il noto $\operatorname{End}_k(k^n) \cong M_n(k)$.

## Idempotenti e addendi diretti

Un elemento $e$ di un anello è idempotente se $e^2 = e$ (@def:rng-idempotent). In $\operatorname{End}_R(M)$ gli idempotenti sono le proiezioni, che trovano gli addendi diretti (@fig:lmod-idempotent-summand).

::: theorem thm:lmod-summands-idempotents (Addendi diretti e idempotenti)
Sia $M$ un $R$-modulo sinistro.

1. Se $e \in \operatorname{End}_R(M)$ è idempotente, allora $M = eM \oplus (1 - e)M$, e $(1 - e)M = \ker e$.
2. Se $M = N \oplus K$, allora la proiezione $e$ su $N$ lungo $K$ è un idempotente di $\operatorname{End}_R(M)$ con $eM = N$ e $\ker e = K$.
3. Queste due costruzioni sono inverse l'una dell'altra. Quindi le scomposizioni $M = N \oplus K$ corrispondono biunivocamente agli idempotenti di $\operatorname{End}_R(M)$.
:::

::: proof
1. Gli insiemi $eM$ e $(1 - e)M$ sono le immagini degli omomorfismi $e$ e $1 - e$, quindi sono sottomoduli. Ogni $m$ è $em + (1 - e)m$, quindi $M = eM + (1 - e)M$. Se $m = ex = (1 - e)y$, allora $m = ex = e^2 x = e(1 - e)y = (e - e^2)y = 0$. Quindi la somma è diretta. Infine $e(1 - e) = 0$ dà $(1 - e)M \subseteq \ker e$, e $m \in \ker e$ dà $m = (1 - e)m$.
2. La proiezione $e(n + k) = n$ è un omomorfismo, e $e^2 = e$ poiché $e(n) = n$ per $n \in N$. La sua immagine è $N$ e il suo nucleo è $K$.
3. Partendo da $e$, il punto 1 dà la coppia $(eM, \ker e)$, e la proiezione su $eM$ lungo $\ker e$ è di nuovo $e$. Partendo da $(N, K)$, il punto 2 dà $e$ con $eM = N$ e $\ker e = K$.
:::

::: lean thm:lmod-summands-idempotents
:::

::: figure fig:lmod-idempotent-summand {fig=a6-lmod-idempotent-summand width=0.85}
L'idempotente $e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ che agisce su $\mathbb{R}^2$. La sua immagine è la retta $\mathbb{R}e_1$, il suo nucleo è la retta generata da $(1, -1)$, e ogni vettore $m$ è la somma di $em$ sulla prima retta e $(1 - e)m$ sulla seconda.
:::

Su $R = k$, ogni sottospazio è un addendo diretto, e ci sono molti idempotenti. Per altri moduli gli idempotenti possono essere pochi, e allora il modulo ha pochi addendi diretti.

::: example ex:lmod-few-idempotents (Moduli senza addendi diretti)
1. Un'applicazione $\mathbb{Z}$-lineare di $\mathbb{Z}/4$ è anche $\mathbb{Z}/4$-lineare, poiché l'azione di $\mathbb{Z}/4$ deriva da quella di $\mathbb{Z}$. Quindi $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/4) = \operatorname{End}_{\mathbb{Z}/4}(\mathbb{Z}/4) \cong \mathbb{Z}/4$ per il @thm:lmod-end-of-r, e i suoi unici idempotenti sono $0$ e $1$. Quindi $\mathbb{Z}/4$ non è la somma diretta di due sottomoduli non nulli. Allo stesso modo $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/6) \cong \mathbb{Z}/6$, che ha gli idempotenti $0, 1, 3, 4$, e $\mathbb{Z}/6 = 3\mathbb{Z}/6 \oplus 4\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$.
2. Il modulo $k[x]$ della matrice nilpotente $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ha come commutante $\{aI + bN\}$. I suoi idempotenti soddisfano $(aI + bN)^2 = a^2I + 2abN = aI + bN$, quindi $a \in \{0, 1\}$ e $b = 0$. Il modulo non ha addendi diretti diversi da $0$ e se stesso, come la @sec:lmod-concrete ha trovato dai suoi tre sottomoduli.
:::

Un modulo non nullo che non ha addendi diretti diversi da $0$ e se stesso è detto indecomponibile. Il Capitolo 9 mostra che ogni modulo di lunghezza finita è una somma diretta di moduli indecomponibili, e che gli addendi diretti sono unici a meno di isomorfismo e ordine (teorema di Krull-Schmidt). La sua dimostrazione si basa sul @thm:lmod-summands-idempotents.

## Il commutante

L'anello degli endomorfismi dà un secondo anello che agisce su $M$, e le due azioni commutano. Per un insieme $S$ di matrici $n \times n$ su $k$, il commutante $S' = \{X : XA = AX \text{ per ogni } A \in S\}$ è il [[centralizer|centralizzatore]] di $S$ in $M_n(k)$. È l'anello degli endomorfismi di $k^n$ come modulo sull'algebra generata da $S$. Applicando la costruzione due volte si ottiene il doppio commutante $S''$, che contiene $S$. Il Capitolo 13 mostra che $S'' = S$ quando $S$ è una sottoalgebra semplice di $M_n(k)$ che contiene l'identità, e l'@exr:lmod-double-commutant calcola un caso in cui $S$ non è semplice.

::: check chk:lmod-endomorphisms
1. Trova $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/12)$ e i suoi idempotenti.
2. Che cos'è $\operatorname{End}_{M_2(k)}(M_2(k))$, come anello?
3. Trova gli idempotenti del commutante di $\operatorname{diag}(1, 1, 2)$.
:::
