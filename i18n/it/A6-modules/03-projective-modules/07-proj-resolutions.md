---
title: Risoluzioni
source: content/A6-modules/03-projective-modules/07-proj-resolutions.md
source_hash: "66bf385c"
translator: agent
reviewed_by: ""
---

## Risolvere un modulo

Una presentazione @eq:proj-presentation descrive un modulo per generatori e relazioni. Anche le relazioni hanno a loro volta delle relazioni, e così via. Continuando si ottiene una risoluzione.

::: definition def:proj-resolution (Risoluzione proiettiva)
Una **risoluzione proiettiva** di un $R$-modulo sinistro $M$ è una successione esatta
$$ \cdots \to P_2 \xrightarrow{d_2} P_1 \xrightarrow{d_1} P_0 \xrightarrow{\varepsilon} M \to 0 $$
in cui ogni $P_i$ è proiettivo. È una risoluzione libera quando ogni $P_i$ è libero. Ha lunghezza $t$ quando $P_t \neq 0$ e $P_i = 0$ per $i > t$.
:::

::: lean def:proj-resolution
:::

Omettiamo $M$. Allora $P$ è un complesso di catene nel senso della @def:exsq-chain-complex, e l'esattezza dice che $H_k(P) = 0$ per $k \geq 1$ e $H_0(P) = P_0 / \operatorname{im} d_1 \cong M$. Quindi una risoluzione sostituisce $M$ con un complesso di moduli proiettivi con la stessa omologia. A10 fa calcoli con questi complessi.

Ogni modulo ha una risoluzione libera. Scegliamo una suriezione $\varepsilon: F_0 \to M$ da un modulo libero (@prop:modh-quotient-of-free). Scegliamo una suriezione da un modulo libero $F_1$ su $\ker \varepsilon$, e sia $d_1$ la sua composizione con l'inclusione $\ker \varepsilon \to F_0$. Allora $\operatorname{im} d_1 = \ker \varepsilon$. Continuiamo con $\ker d_1$, e così via. Se $R$ è commutativo e noetheriano e $M$ è finitamente generato, ogni nucleo è finitamente generato, quindi ogni $F_i$ può essere $R^{n_i}$.

::: example ex:proj-resolution-zn (Sugli interi)
Per $n \geq 1$ la successione $0 \to \mathbb{Z} \xrightarrow{\ n\ } \mathbb{Z} \to \mathbb{Z}/n \to 0$ è una risoluzione libera di $\mathbb{Z}/n$ di lunghezza $1$. Più in generale, sia $R$ un dominio a ideali principali e $M = R^p / AR^q$. L'immagine $AR^q$ è un sottomodulo di $R^p$, quindi è libero (@thm:snf-submodule-free), diciamo di rango $r$. Una sua base dà un'applicazione iniettiva $d_1: R^r \to R^p$ con immagine $AR^q$, e
$$ 0 \to R^r \xrightarrow{d_1} R^p \to M \to 0 $$
è una risoluzione libera di lunghezza al più $1$. Quindi su un dominio a ideali principali ogni modulo finitamente generato ha una risoluzione libera di lunghezza al più $1$.
:::

La forma normale di Smith determina $d_1$. Se $D = PAQ$ con $P$ e $Q$ invertibili e $D$ diagonale di rango $r$, allora $AQ = P^{-1}D$. Le sue colonne dopo le prime $r$ sono $0$, e le sue prime $r$ colonne sono $P^{-1}$ applicato a $d_je_j$ con $d_j \neq 0$, quindi sono linearmente indipendenti. Poiché $Q$ è invertibile, $AQ$ e $A$ hanno la stessa immagine.

::: algorithm alg:proj-resolution (Una risoluzione libera su un dominio euclideo) {lean="none: this library has not stated the steps of the algorithm yet"}
Ingressi: una matrice $A$ di tipo $n \times m$ su $\mathbb{Z}$ o $\mathbb{Q}[x]$. Uscita: una matrice $d_1$ di tipo $n \times r$ con colonne linearmente indipendenti e la stessa immagine di $A$, tale che $0 \to R^r \xrightarrow{d_1} R^n \to R^n/AR^m \to 0$ sia una risoluzione libera.

1. Calcola la forma normale di Smith $D = PAQ$ e il suo rango $r$.
2. Calcola $AQ$, e verifica che le sue colonne dopo le prime $r$ siano $0$.
3. Restituisci le prime $r$ colonne di $AQ$.
:::

I passi in `examples/A6/projective`, con la forma normale di Smith di `examples/A4/smith`:

```go file=examples/A6/projective/projective.go region=resolution
s := smith.Smith(R, a)
aq := smith.MatMul(R, a, s.Q)
d1 := make([][]T, len(a))
for i := range a {
    for j := range aq[i] {
        if j >= s.Rank && !R.IsZero(aq[i][j]) {
            return nil, errors.New("projective: a Q has a nonzero column after the rank")
        }
    }
    d1[i] = aq[i][:s.Rank]
}
```

I test risolvono $\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$ per la matrice $A$ dell'@ex:proj-presentations, dove $d_1$ è quadrata con $|\det d_1| = 8$, l'ordine del modulo. Risolvono anche $\mathbb{Z}/2$, presentato dalla riga $(2\ 4)$, e il modulo nullo, presentato da $(2\ 3)$, dove $d_1 = (\pm 1)$. Su $\mathbb{Q}[x]$, la riga $(x^2\ x^3)$ presenta $\mathbb{Q}[x]/(x^2)$, e il test trova $d_1 = (x^2)$ a meno di un elemento invertibile.

## Due variabili

Su $R = k[x, y]$ il modulo $k = R/(x, y)$, su cui $x$ e $y$ agiscono come $0$, richiede una risoluzione più lunga.

::: theorem thm:proj-koszul (La risoluzione di Koszul) {lean="none: exactness of the Koszul complex needs the complex and a long homotopy argument, which are not in Lean yet"}
Sia $R = k[x, y]$ con $k$ un campo, e sia $\varepsilon: R \to k$ l'omomorfismo che manda un polinomio nel suo termine costante. La successione
$$ 0 \to R \xrightarrow{d_2} R^2 \xrightarrow{d_1} R \xrightarrow{\varepsilon} k \to 0, \qquad d_2(r) = \begin{pmatrix} -yr \\ xr \end{pmatrix}, \quad d_1\begin{pmatrix} a \\ b \end{pmatrix} = xa + yb , $$ {#eq:proj-koszul}
è esatta. Quindi è una risoluzione libera di $k$ di lunghezza $2$.
:::

::: proof
L'applicazione $\varepsilon$ è suriettiva, e il suo nucleo è l'insieme dei polinomi con termine costante $0$, che è l'ideale $(x, y) = \operatorname{im} d_1$. L'applicazione $d_2$ è iniettiva, poiché $xr = 0$ implica $r = 0$ nel dominio $R$. Inoltre $d_1d_2(r) = -xyr + yxr = 0$, quindi $\operatorname{im} d_2 \subseteq \ker d_1$. Viceversa, sia $xa + yb = 0$. L'anello $R$ è un dominio a fattorizzazione unica (@thm:pring-ufd), e $y$ è un elemento primo che non divide $x$. Poiché $y$ divide $xa = -yb$, divide $a$: $a = yc$. Allora $xyc = -yb$ dà $b = -xc$, e $(a, b) = (yc, -xc) = d_2(-c)$.
:::

La @fig:proj-koszul mostra la risoluzione sui monomi. L'ideale $\ker \varepsilon = (x, y)$ non è principale, poiché un generatore dovrebbe dividere sia $x$ sia $y$ e quindi sarebbe una costante non nulla. Quindi $P_1$ richiede rango $2$; l'intersezione tra $xR$ e $yR$ è ciò che $d_2$ registra.

::: figure fig:proj-koszul {fig=a6-proj-koszul width=0.95}
Il complesso di Koszul $0 \to R \to R^2 \to R \to k \to 0$ su $R = k[x, y]$, con le applicazioni $(-y, x)^{\mathsf{T}}$ e $(x\ y)$. Le immagini $xR$ e $yR$ contengono ogni monomio tranne $1$, che dà il conucleo $k$. Si intersecano in $xyR$, che è isomorfo a $\ker (x\ y) = R(-y, x)$, e quella è l'immagine della prima applicazione.
:::

La risoluzione @eq:proj-koszul è il caso $n = 2$ di una costruzione generale. Per elementi $x_1, \dots, x_n$ di un anello commutativo $R$, il **complesso di Koszul** ha la potenza esterna $\Lambda^p R^n$ in grado $p$, definita come in A2 per gli spazi vettoriali. La dimostrazione del @thm:wedge-basis dà la base $e_S$ di $\Lambda^p R^n$ alla lettera. Il differenziale del complesso è
$$ d(e_{i_1} \wedge \cdots \wedge e_{i_p}) = \sum_{j = 1}^{p} (-1)^{j + 1} x_{i_j} \, e_{i_1} \wedge \cdots \wedge \widehat{e_{i_j}} \wedge \cdots \wedge e_{i_p} , $$
dove il cappello contrassegna il fattore che viene omesso. Per $n = 2$ manda $e_1 \wedge e_2$ in $x_1e_2 - x_2e_1$ e $e_i$ in $x_i$, cioè dà l'@eq:proj-koszul. Per $R = k[x_1, \dots, x_n]$ il complesso di Koszul di $x_1, \dots, x_n$ è una risoluzione libera di $k$ di lunghezza $n$. Hilbert dimostrò che nessun modulo richiede di più [@hilbert1890].

::: theorem thm:proj-syzygy (Teorema di Hilbert sulle sizigie) {lean="none: the Hilbert syzygy theorem is not in Mathlib"}
Sia $k$ un campo. Ogni modulo finitamente generato su $k[x_1, \dots, x_n]$ ha una risoluzione libera di lunghezza al più $n$ con moduli liberi finitamente generati.
:::

Enunciamo il risultato senza dimostrazione; A10 lo dimostra.

## Una risoluzione che non finisce mai

::: proposition prop:proj-periodic (Una risoluzione periodica) {lean="none: the periodic resolution needs an infinite complex and a proof that it is exact, which are not in Lean yet"}
Sia $k$ un campo, $R = k[x]/(x^2)$, e $\varepsilon: R \to k$, $a + bx \mapsto a$.

1. La successione $\cdots \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{\varepsilon} k \to 0$, con ogni applicazione dopo $\varepsilon$ data dalla moltiplicazione per $x$, è una risoluzione libera di $k$.
2. $k$ non ha alcuna risoluzione libera di lunghezza finita con $R$-moduli liberi finitamente generati.
:::

::: proof
1. La moltiplicazione per $x$ manda $a + bx$ in $ax$. Quindi il suo nucleo e la sua immagine sono entrambi la retta $kx$, e $kx$ è anche il nucleo di $\varepsilon$. Quindi la successione è esatta in ogni posizione.

2. Supponiamo che $0 \to R^{n_t} \to \cdots \to R^{n_0} \to k \to 0$ sia esatta. Ogni termine è uno spazio vettoriale su $k$ di dimensione finita, e $\dim_k R^{n_i} = 2n_i$. La somma alternata delle dimensioni in una successione esatta è $0$ (@exr:exsq-alternating), quindi $1 = \dim_k k = 2n_0 - 2n_1 + 2n_2 - \cdots \pm 2n_t$. Il membro di destra è pari, il che è impossibile.
:::

La @fig:proj-periodic disegna la risoluzione. L'anello $k[x]/(x^2)$ non è un anello polinomiale, e il teorema di Hilbert non vale per esso. L'anello $R$ è locale (@exr:proj-kaplansky, punto 4), quindi ogni $R$-modulo proiettivo finitamente generato è libero per l'@exr:proj-kaplansky, e il punto 2 esclude anche le risoluzioni proiettive finite con moduli finitamente generati. A10 misura questo con la dimensione proiettiva: $k$ ha dimensione proiettiva $1$ su $k[x]$, $2$ su $k[x, y]$, e dimensione proiettiva infinita su $k[x]/(x^2)$.

::: figure fig:proj-periodic {fig=a6-proj-periodic width=0.95}
Su $R = k[x]/(x^2)$, la moltiplicazione per $x$ manda $1 \mapsto x$ e $x \mapsto 0$. Il suo nucleo e la sua immagine sono entrambi la retta $kx$, che è anche il nucleo dell'aumentazione $\varepsilon: R \to k$. Quindi $\cdots \to R \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{\varepsilon} k \to 0$ è una risoluzione libera di $k$ che non finisce mai.
:::

::: check chk:proj-resolutions
1. Scrivi una risoluzione libera di $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ su $\mathbb{Z}$.
2. Nell'@eq:proj-koszul, trova $d_1$ dell'elemento $(y, -x)$ e un elemento $r$ tale che $d_2(r) = (y, -x)$.
3. Su $R = k[x]/(x^2)$, la successione $0 \to kx \to R \to k \to 0$ è una risoluzione libera di $k$?
:::
