---
title: Precondizionamento
source: content/C1-numerical-analysis/08-iterative-methods/07-itm-preconditioning.md
source_hash: "94ea929d"
translator: agent
reviewed_by: ""
---

Il gradiente coniugato richiede circa $\sqrt{\kappa}$ passi, e nel problema modello si ha $\kappa \approx 0.4/h^{2}$. Se $M \approx A$ e applicare $M^{-1}$ costa poco, allora $M^{-1} A x = M^{-1} b$ ha la stessa soluzione e una matrice vicina all'identità. La scelta $M = A$ richiede un solo passo, ma quel passo è una risoluzione con $A$; la scelta $M = I$ non cambia niente. I buoni precondizionatori stanno a metà strada, e nelle grandi simulazioni contano più della scelta del metodo di Krylov.

## Gradiente coniugato precondizionato

::: definition def:itm-preconditioner (Precondizionatore)
Sia $A$ simmetrica definita positiva. Un **precondizionatore** per $A$ è una matrice simmetrica definita positiva $M$ tale che i sistemi $Mz = r$ siano facili da risolvere e gli autovalori di $M^{-1} A$ siano raggruppati, oppure abbiano un rapporto piccolo $\kappa(M^{-1} A) = \lambda_{\max}(M^{-1} A) / \lambda_{\min}(M^{-1} A)$.
:::

::: lean def:itm-preconditioner
:::

Esempio: per una matrice i cui elementi diagonali variano di diversi ordini di grandezza, la diagonale $M = D$ è un buon precondizionatore. È il [precondizionatore di Jacobi]{.idx}. Un caso contrario: il triangolo inferiore $M = D - L$ di Gauss-Seidel è facile da invertire e vicino ad $A$, ma non è simmetrico, quindi non è un precondizionatore nel senso della definizione. La versione simmetrica, una passata in avanti seguita da una all'indietro (SSOR), fornisce una $M$ simmetrica definita positiva per $0 < \omega < 2$.

La matrice $M^{-1} A$ non è simmetrica, quindi non possiamo applicare direttamente il gradiente coniugato. Fattorizziamo $M = C C^{\mathsf T}$, per esempio con la fattorizzazione di Cholesky, e usiamo invece la matrice simmetrica $\hat{A} = C^{-1} A C^{-\mathsf T}$. È simile a $M^{-1} A = C^{-\mathsf T} \bigl( C^{-1} A C^{-\mathsf T} \bigr) C^{\mathsf T}$, quindi ha gli stessi autovalori. Il sistema $\hat{A} y = C^{-1} b$ ha soluzione $y = C^{\mathsf T} x^{*}$. Il fatto utile è che $C$ non serve mai esplicitamente.

::: proposition prop:itm-pcg (Gradiente coniugato precondizionato) {lean="none: the proof is long: an induction on the steps that compares the two runs of the method"}
Siano $A$ e $M$ simmetriche definite positive. Partendo da $x_0 = 0$, $r_0 = b$, $z_0 = M^{-1} r_0$, $p_0 = z_0$, calcola per $k = 0, 1, \dots$
$$ \begin{gathered} \alpha_k = \frac{r_k^{\mathsf T} z_k}{p_k^{\mathsf T} A p_k} , \quad x_{k + 1} = x_k + \alpha_k p_k , \quad r_{k + 1} = r_k - \alpha_k A p_k , \\[4pt] z_{k + 1} = M^{-1} r_{k + 1} , \quad \beta_k = \frac{r_{k + 1}^{\mathsf T} z_{k + 1}}{r_k^{\mathsf T} z_k} , \quad p_{k + 1} = z_{k + 1} + \beta_k p_k . \end{gathered} $$ {#eq:itm-pcg}
Per ogni fattorizzazione $M = C C^{\mathsf T}$, i vettori $C^{\mathsf T} x_k$ sono gli iterati del gradiente coniugato per $\hat{A} y = C^{-1} b$. Quindi, posto $\hat{\kappa} = \kappa(M^{-1} A)$,
$$ \lVert x^{*} - x_k \rVert_A \le 2 \left( \frac{\sqrt{\hat{\kappa}} - 1}{\sqrt{\hat{\kappa}} + 1} \right)^{k} \lVert x^{*} \rVert_A . $$
:::

::: proof
Poni $\hat{x}_k = C^{\mathsf T} x_k$, $\hat{r}_k = C^{-1} r_k$ e $\hat{p}_k = C^{\mathsf T} p_k$. Allora $z_k = M^{-1} r_k = C^{-\mathsf T} \hat{r}_k$, quindi
$$ \hat{r}_k^{\mathsf T} \hat{r}_k = r_k^{\mathsf T} C^{-\mathsf T} C^{-1} r_k = r_k^{\mathsf T} z_k , \qquad \hat{p}_k^{\mathsf T} \hat{A} \hat{p}_k = p_k^{\mathsf T} C C^{-1} A C^{-\mathsf T} C^{\mathsf T} p_k = p_k^{\mathsf T} A p_k . $$
Quindi $\alpha_k$ e $\beta_k$ sono i numeri dell'@eq:nla-cg per $\hat{A}$. Moltiplica gli aggiornamenti dell'@eq:itm-pcg per $C^{\mathsf T}$ o $C^{-1}$: $\hat{x}_{k + 1} = \hat{x}_k + \alpha_k \hat{p}_k$, $\hat{r}_{k + 1} = \hat{r}_k - \alpha_k \hat{A} \hat{p}_k$, e $\hat{p}_{k + 1} = C^{\mathsf T} z_{k + 1} + \beta_k \hat{p}_k = \hat{r}_{k + 1} + \beta_k \hat{p}_k$. All'inizio, $\hat{x}_0 = 0$ e $\hat{p}_0 = C^{\mathsf T} C^{-\mathsf T} C^{-1} b = \hat{r}_0 = C^{-1} b$. Quindi i vettori con il cappuccio seguono l'@eq:nla-cg per $\hat{A} y = C^{-1} b$. L'errore è $y - \hat{x}_k = C^{\mathsf T}(x^{*} - x_k)$, e $\lVert C^{\mathsf T} v \rVert_{\hat{A}}^{2} = v^{\mathsf T} C \, C^{-1} A C^{-\mathsf T} C^{\mathsf T} v = \lVert v \rVert_A^{2}$. Applica ora il @thm:itm-cg-chebyshev a $\hat{A}$, il cui numero di condizionamento è $\hat{\kappa}$.
:::

Il codice Go differisce dal gradiente coniugato in due righe: la risoluzione con $M$, e $r^{\mathsf T} z$ al posto di $r^{\mathsf T} r$. Il precondizionatore viene passato come operatore che manda $r$ in $z = M^{-1} r$:

```go file=examples/C1/iterative/iterative.go region=pcg
for k := 1; k <= maxSteps && res[k-1] > tol; k++ {
    A(p, ap)
    alpha := rz / dot(p, ap)
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    Minv(r, z) // the preconditioned residual z = M^{-1} r
    rzNew := dot(r, z)
    beta := rzNew / rz
    for i := range p {
        p[i] = z[i] + beta*p[i]
    }
    rz = rzNew
    res = append(res, norm(r)/nb)
}
```

Il costo di un passo è il costo di un passo del gradiente coniugato più una risoluzione con $M$. Tutto il resto del capitolo resta valido: il @cor:itm-cg-distinct e il ragionamento sui grappoli riguardano ora gli autovalori di $M^{-1} A$.

::: pitfall pit:itm-jacobi-constant
Il precondizionatore di Jacobi non fa nulla per il problema modello. La sua diagonale è $(4/h^{2}) I$, un multiplo dell'identità, e il gradiente coniugato fornisce gli stessi iterati per $A$ e per $cA$. Il codice Go conferma che entrambi richiedono 28 passi per $m = 16$. Il riscalamento diagonale aiuta solo quando la diagonale varia, per esempio quando i coefficienti dell'equazione differenziale hanno un salto tra materiali diversi.
:::

## Cholesky incompleta

Cholesky fornisce esattamente $A = L L^{\mathsf T}$, ma il fattore riempie la banda (Capitolo 7). La [fattorizzazione di Cholesky incompleta]{.idx} conserva solo gli elementi di $L$ in posizioni fissate e scarta le altre. La scelta più semplice, chiamata IC(0), usa le posizioni del triangolo inferiore di $A$ stessa: $L$ ha elementi non nulli solo dove li ha $A$, e $L L^{\mathsf T}$ coincide con $A$ in quelle posizioni. Allora $M = L L^{\mathsf T}$ non richiede più memoria di $A$, e una risoluzione con $M$ è una sostituzione in avanti e una all'indietro con circa $5n$ flop ciascuna.

Per il problema modello, riscalato di $h^{2}$, il fattore ha la diagonale $d_k$ e gli elementi $-1/d_{k - 1}$ e $-1/d_{k - m}$ per i vicini sinistro e inferiore. L'elemento $(k, k)$ di $L L^{\mathsf T}$ deve essere 4, il che dà la ricorrenza
$$ d_k^{2} = 4 - \frac{1}{d_{k - 1}^{2}} - \frac{1}{d_{k - m}^{2}} , $$
dove un termine viene omesso quando il vicino si trova sul bordo. I valori partono da $d = 2$ e decrescono verso $\sqrt{2 + \sqrt{2}} \approx 1.848$, la radice positiva di $d^{2} = 4 - 2/d^{2}$, quindi tutti i pivot restano positivi. Meijerink e van der Vorst dimostrarono nel 1977 che IC(0) esiste, con $d_k^{2}$ positivi, per ogni M-matrice, una classe che include i laplaciani discreti [@meijerink1977]. Per matrici simmetriche definite positive generali, un pivot può diventare negativo e il metodo può fallire.

La @fig:itm-preconditioning mostra i passi del gradiente coniugato con e senza IC(0) sul problema modello. I passi sono 17, 29, 52 e 100 contro 28, 59, 119 e 239 per $m = 16, 32, 64, 128$. Entrambi crescono come $h^{-1}$: IC(0) non cambia l'ordine di $\kappa(M^{-1} A)$, che resta circa $h^{-2}$, ma riduce la costante.

::: figure fig:itm-preconditioning {fig=c1-itm-preconditioning width=0.75}
Passi del gradiente coniugato per ridurre il residuo di un fattore $10^{8}$ sul problema modello al variare di $h$, in scala logaritmica sui due assi, senza precondizionatore (in nero) e con IC(0) (in colore). Entrambe le linee hanno pendenza circa $-1$. Il precondizionatore risparmia un fattore tra 1.6 e 2.4 in numero di passi.
:::

Un passo IC(0) costa circa $26n$ flop contro $16n$, quindi il risparmio di lavoro è circa $1.5$ per $m = 128$. Precondizionatori migliori conservano più riempimento o modificano la diagonale, come fa la fattorizzazione di Cholesky incompleta modificata, il che rende $\hat{\kappa}$ dell'ordine di $h^{-1}$ [@saad2003]. I precondizionatori [multigrid]{.idx} lo rendono indipendente da $h$.

La @fig:itm-work mette insieme il capitolo. Mostra il lavoro $W$, in flop, per ridurre il residuo di un fattore $10^{8}$ sul problema modello al variare di $n = m^{2}$. Jacobi, Gauss-Seidel e Cholesky a banda crescono come $n^{2}$. SOR ottimale, gradiente coniugato e IC(0) crescono come $n^{3/2}$. Per $n = 16{,}384$ i metodi iterativi veloci sono circa quattro volte più economici di Cholesky, e il divario cresce con $n$.

::: figure fig:itm-work {fig=c1-itm-work width=0.85}
Il lavoro $W$ in flop per ridurre il residuo del problema modello di un fattore $10^{8}$, al variare di $n = m^{2}$ per $m = 16, 32, 64, 128$, in scala logaritmica sui due assi. I passi di SOR, gradiente coniugato e IC(0) sono misurati; quelli di Jacobi e Gauss-Seidel sono previsti dal raggio spettrale. Un passo costa $6n$ (Jacobi, Gauss-Seidel), $8n$ (SOR), $16n$ (gradiente coniugato) o $26n$ flop (IC(0)). Cholesky a banda costa circa $n m^{2} + 4nm$ flop.
:::

## Sistemi non simmetrici

Il gradiente coniugato richiede una matrice simmetrica definita positiva, e così anche la dimostrazione della @prop:itm-pcg. I termini convettivi in un'equazione differenziale rendono la matrice non simmetrica. Per questi sistemi il metodo più usato è GMRES.

::: definition def:itm-gmres (GMRES)
Sia $A$ invertibile. Il metodo del residuo minimo generalizzato, **GMRES**, prende come $x_k$ il vettore dello spazio di Krylov $\mathcal{K}_k(A, b)$ con il residuo minimo $\lVert b - A x_k \rVert_2$.
:::

::: lean def:itm-gmres
:::

GMRES costruisce una base ortonormale di $\mathcal{K}_k(A, b)$ mediante il processo di Arnoldi del Volume A2 (@prop:nla-arnoldi), e poi risolve un piccolo problema ai minimi quadrati [@saad1986]. Come il gradiente coniugato, termina in al massimo $n$ passi in aritmetica esatta, e il suo residuo è $\min \lVert p(A) b \rVert_2$ su $p \in \mathcal{P}_k$. A differenza del gradiente coniugato, non ha una ricorrenza breve: il passo $k$ richiede tutti i $k$ vettori della base, quindi il lavoro e la memoria crescono con $k$. In pratica lo si riavvia dopo un numero fisso di passi, e il metodo riavviato può stagnare.

Esempio: per una matrice normale $A$, il residuo GMRES soddisfa $\lVert r_k \rVert_2 \le \min_{p \in \mathcal{P}_k} \max_i \lvert p(\lambda_i) \rvert \, \lVert b \rVert_2$. Un caso contrario: per una matrice lontana dalla normalità questa limitazione in generale non vale, e gli autovalori non determinano la velocità di GMRES [@greenbaum1997].

::: check chk:itm-preconditioning
1. Perché $M = A$ fa terminare il gradiente coniugato precondizionato in un passo, e perché è inutile?
2. Quanto vale $\hat{\kappa}$ per il precondizionatore di Jacobi applicato a $\operatorname{diag}(1, 10, 100, 1000)$?
3. Quanta memoria richiede GMRES dopo 50 passi per $n = 10^{6}$?
:::
