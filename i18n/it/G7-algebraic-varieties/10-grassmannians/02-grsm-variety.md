---
title: La grassmanniana
source: content/G7-algebraic-varieties/10-grassmannians/02-grsm-variety.md
source_hash: "c86bbb2c"
translator: agent
reviewed_by: ""
---

## Da un sottospazio a un punto

Sia $0 < r < n$ e sia $e_0, \dots, e_{n - 1}$ la base standard di $k^n$. Numeriamo da $0$, così i punti $[x_0 : \dots : x_{n - 1}]$ di $\mathbb{P}^{n - 1}$ sono i sottospazi unidimensionali di $k^n$. Come in A2, $\mathrm{Gr}(r, n)$ è l'insieme dei sottospazi di dimensione $r$ di $k^n$. Un sottospazio così è la stessa cosa di un sottospazio lineare di dimensione $r - 1$ di $\mathbb{P}^{n - 1}$. Quindi $\mathrm{Gr}(1, n) = \mathbb{P}^{n - 1}$ e $\mathrm{Gr}(2, 4)$ è l'insieme delle rette di $\mathbb{P}^3$. Per $r = 0$ e per $r = n$ l'insieme ha un solo elemento, ed escludiamo questi casi.

Descriviamo un sottospazio $W$ con una matrice $M$ di tipo $r \times n$ le cui righe formano una base di $W$. Un'altra base dà la matrice $gM$ con $g \in \mathrm{GL}_r(k)$. Per un insieme $I$ di $r$ numeri di colonna, sia $p_I(M)$ il minore di $M$ formato dalle colonne in $I$, in ordine crescente. Allora $p_I(gM) = \det(g) \, p_I(M)$. Queste sono le [[plucker-coordinates|coordinate di Plücker]] di $W$ (@def:wedge-decomposable; lì i vettori di base sono colonne). Per due righe $u$ e $v$ scriviamo $p_{ij} = u_iv_j - u_jv_i$. Questa definizione ha senso per tutti gli $i$ e $j$, con $p_{ji} = -p_{ij}$.

::: example ex:grsm-line (Coordinate di una retta)
Sia $L$ la retta di $\mathbb{P}^3$ per $[1 : 0 : 2 : 3]$ e $[0 : 1 : 4 : 5]$. La matrice è
$$ M = \begin{pmatrix} 1 & 0 & 2 & 3 \\ 0 & 1 & 4 & 5 \end{pmatrix} , \qquad (p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (1, 4, 5, -2, -3, -2) . $$
I sei numeri non sono indipendenti: $p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12} = -2 + 12 - 10 = 0$. Altri due punti $[1 : 1 : 6 : 8]$ e $[1 : -1 : -2 : -2]$ di $L$ danno $-2$ volte questi numeri, perché il cambio di base ha determinante $-2$.
:::

Per la @prop:wedge-subspace il punto $[p_I(W)]$ determina $W$. Per $r = 2$, il @thm:wedge-decomposable descrive i punti che si ottengono con equazioni quadratiche. La prossima dimostrazione trova, per ogni $r$, equazioni di grado più alto.

::: theorem thm:grsm-embedding (I sottospazi formano una varietà proiettiva)
Sia $0 < r < n$ e $N = \binom{n}{r} - 1$. L'applicazione
$$ \mathrm{Gr}(r, n) \to \mathbb{P}^N , \qquad W \mapsto [p_I(W)]_I , $$ {#eq:grsm-embedding}
è iniettiva e la sua immagine è chiusa in $\mathbb{P}^N$. Per $r = 2$ l'immagine è l'insieme degli zeri delle forme $p_{ab}p_{cd} - p_{ac}p_{bd} + p_{ad}p_{bc}$ con $a < b < c < d$.
:::

::: proof
Sia $V = k^n$. I numeri $p_I$ sono le coordinate del vettore $w_1 \wedge \dots \wedge w_r$ di $\Lambda^r V$ nella base dei prodotti esterni $e_I$, dove $w_1, \dots, w_r$ è una base di $W$ (@eq:wedge-coords). L'applicazione è iniettiva per la @prop:wedge-subspace. L'immagine è formata dai punti $[\omega]$ con $\omega \ne 0$ [[decomposable-k-vector|decomponibile]]. L'ultima affermazione è il @thm:wedge-decomposable. Per $r = 2$ e $n = 3$ non ci sono forme di questo tipo, e ogni punto di $\mathbb{P}^2$ appartiene all'immagine.

Per mostrare che l'immagine è chiusa, determiniamo quando $\omega$ è decomponibile. Sia $\omega \in \Lambda^r V$ con $\omega \ne 0$ e considera l'applicazione lineare
$$ \mu_\omega : V \to \Lambda^{r + 1}V , \qquad v \mapsto v \wedge \omega . $$
Scegli una base $v_1, \dots, v_n$ di $V$ i cui primi $m$ vettori sono una base di $\ker \mu_\omega$. Scrivi $\omega = \sum_J c_J v_J$ con prodotti esterni $v_J$ di vettori di base. Sia $i \le m$. I prodotti $v_i \wedge v_J$ con $i \notin J$ sono vettori di base distinti di $\Lambda^{r + 1}V$, a meno del segno. Quindi $v_i \wedge \omega = 0$ dà $c_J = 0$ per ogni $J$ che non contiene $i$. Quindi in $\omega$ compaiono solo insiemi $J$ tali che $\{ 1, \dots, m \} \subseteq J$. Poiché $\omega \ne 0$, si ha $m \le r$. Se $m = r$, allora $\omega = c \, v_1 \wedge \dots \wedge v_r$, quindi $\omega$ è decomponibile. Viceversa, se $\omega = w_1 \wedge \dots \wedge w_r \ne 0$, allora gli $r$ vettori indipendenti $w_i$ appartengono al nucleo, quindi $m = r$.

Quindi $\omega$ è decomponibile se e solo se $\dim \ker \mu_\omega \ge r$, cioè se e solo se il rango di $\mu_\omega$ è al più $n - r$. Gli elementi della matrice di $\mu_\omega$ sono $0$ o le coordinate di $\omega$ a meno del segno. La condizione sul rango afferma che tutti i minori di ordine $n - r + 1$ di questa matrice sono $0$. Questi minori sono forme nelle coordinate di $\omega$, quindi l'immagine è una varietà proiettiva.
:::

::: lean thm:grsm-embedding
:::

::: definition def:grsm-variety (Grassmanniana)
Sia $0 < r < n$. L'immagine dell'applicazione dell'@eq:grsm-embedding è la **grassmanniana** $\mathrm{Gr}(r, n)$, una varietà proiettiva in $\mathbb{P}^N$. L'applicazione stessa è l'**embedding di Plücker**.
:::

::: lean def:grsm-variety
:::

D'ora in poi non distinguiamo un sottospazio $W$ dal suo punto $[p_I(W)]$. Un'altra base di $k^n$ cambia le coordinate $p_I$ con un'applicazione lineare invertibile di $\Lambda^r k^n$. Quindi cambia la varietà solo con un'applicazione proiettiva di $\mathbb{P}^N$, e ogni matrice $g \in \mathrm{GL}_n(k)$ induce un automorfismo $W \mapsto g(W)$ della varietà $\mathrm{Gr}(r, n)$. Spesso usiamo questo per portare un sottospazio in una posizione comoda.

## Carte

Vicino a un punto di $\mathbb{P}^{n - 1}$ dividiamo per una coordinata diversa da $0$. Per $\mathrm{Gr}(r, n)$ moltiplichiamo per l'inversa di un blocco $r \times r$ invertibile.

::: example ex:grsm-chart (Le rette con $p_{01} \ne 0$)
Sia $W \in \mathrm{Gr}(2, 4)$ con $p_{01}(W) \ne 0$. Le prime due colonne di una matrice $M$ di $W$ formano una matrice invertibile $g$, e $g^{-1}M$ è l'unica matrice di $W$ della forma
$$ \begin{pmatrix} 1 & 0 & a & b \\ 0 & 1 & c & d \end{pmatrix} , \qquad (p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (1, c, d, -a, -b, ad - bc) . $$ {#eq:grsm-chart}
Quindi $a, b, c, d$ sono coordinate sull'insieme $p_{01} \ne 0$, e ogni punto di $\mathbb{A}^4$ si ottiene. I quattro numeri sono di nuovo coordinate di Plücker, a meno del segno, e l'ultima coordinata $p_{23} = ad - bc$ segue dalle altre. La @fig:grsm-chart mostra questa carta e un'altra.
:::

::: figure fig:grsm-chart {fig=g7-grsm-chart width=0.9}
Le carte $p_{01} \ne 0$ e $p_{13} \ne 0$ di $\mathrm{Gr}(2, 4)$. Le colonne ombreggiate contengono la matrice unità, e gli altri quattro elementi sono liberi. Una retta i cui due minori $p_{01}$ e $p_{13}$ non sono $0$ ha una matrice di ogni forma.
:::

::: proposition prop:grsm-charts (Carte della grassmanniana) {lean="none: Mathlib has no Grassmannian as a projective variety with its charts, so the isomorphism of G_I with affine space has no statement there"}
Sia $0 < r < n$. Per un insieme $I \subset \{ 0, \dots, n - 1 \}$ con $r$ elementi sia $G_I$ l'insieme di tutti i $W \in \mathrm{Gr}(r, n)$ con $p_I(W) \ne 0$.

1. Gli insiemi $G_I$ sono aperti e ricoprono $\mathrm{Gr}(r, n)$, e ogni $G_I$ è isomorfo a $\mathbb{A}^{r(n - r)}$.
2. $\mathrm{Gr}(r, n)$ è una varietà liscia irriducibile di dimensione $r(n - r)$. È una varietà razionale.
:::

::: proof
1. L'insieme $G_I$ è la parte di $\mathrm{Gr}(r, n)$ in un pezzo affine standard di $\mathbb{P}^N$, quindi è aperto. Un minore di $W$ è diverso da $0$, quindi gli insiemi ricoprono.

   Siano $i_1 < \dots < i_r$ gli elementi di $I$. Come nell'esempio, ogni $W \in G_I$ ha esattamente una matrice $X$ le cui colonne in $I$ formano la matrice unità. Viceversa, ogni matrice così ha rango $r$ e dà un punto di $G_I$. Gli altri elementi $x_{lj}$, con $1 \le l \le r$ e $j \notin I$, sono arbitrari. Questa è una biiezione tra $G_I$ e $\mathbb{A}^{r(n - r)}$. Mostriamo che è un morfismo in tutte e due le direzioni, con la @prop:mrat-to-affine.

   Da $X$ a $W$: si ha $p_I = 1$, e le altre coordinate $p_J/p_I$ sono minori di $X$, quindi sono polinomi negli $x_{lj}$. Da $W$ a $X$: sia $J$ l'insieme $I$ con $i_l$ sostituito da $j \notin I$. Prendi la matrice unità nelle colonne $I$ e metti la colonna $j$ al posto $l$. La nuova matrice ha determinante $x_{lj}$. Ha le colonne di $J$, forse in un altro ordine, quindi $x_{lj} = \pm p_J/p_I$. Questa è una funzione regolare su $G_I$.

2. *Due carte qualsiasi si intersecano.* Sia $I \ne J$ e scegli una biiezione $\sigma : I \setminus J \to J \setminus I$. Sia $W$ generato dai vettori $e_i$ con $i \in I \cap J$ e $e_i + e_{\sigma(i)}$ con $i \in I \setminus J$. Nelle colonne $I$, e anche nelle colonne $J$, questi vettori formano una matrice unità, a meno dell'ordine delle colonne. Quindi $p_I(W) \ne 0$ e $p_J(W) \ne 0$.

   *Irriducibilità.* Siano $O$ e $O'$ sottoinsiemi aperti non vuoti di $\mathrm{Gr}(r, n)$. Allora $O$ incontra qualche $G_I$, e $O'$ incontra qualche $G_J$. L'insieme $G_I \cap G_J$ è aperto e non vuoto. La carta $G_I$ è irriducibile, quindi $O$ incontra $G_I \cap G_J$. Allo stesso modo $O'$ incontra $G_I \cap G_J$. Questo insieme è aperto in $G_I$, quindi è irriducibile, e i suoi due sottoinsiemi aperti non vuoti si incontrano. Quindi $O \cap O' \ne \emptyset$.

*Il resto.* Un sottoinsieme aperto non vuoto di una varietà irriducibile ha la stessa dimensione (@thm:vdim-trdeg), quindi la dimensione è $r(n - r)$. Ogni punto ha un intorno isomorfo a uno spazio affine, quindi è un punto liscio (@def:tspc-smooth). Anche la carta $G_I$ è isomorfa a un sottoinsieme aperto di $\mathbb{P}^{r(n - r)}$. Quindi $\mathrm{Gr}(r, n)$ è birazionale a questo spazio proiettivo.
:::

Per $r = 1$ le carte sono i pezzi affini standard di $\mathbb{P}^{n - 1}$. Le rette di $\mathbb{P}^3$ hanno dimensione $2 \cdot 2 = 4$, come avevamo ipotizzato nella @sec:grsm-opening.

::: pitfall pit:grsm-charts (Una carta non mostra tutte le rette)
Una retta che sta nel piano $x_0 = 0$, o nel piano $x_1 = 0$, o che incontra la retta $x_0 = x_1 = 0$, non compare nella carta dell'@eq:grsm-chart. Tutte queste rette hanno $p_{01} = 0$. Stanno all'infinito rispetto alla carta. Un conto di dimensioni in una carta è affidabile, poiché la carta è densa. Un elenco di rette speciali no.
:::

## Tra rette e coordinate

La dimostrazione della @prop:grsm-charts dà anche un metodo per trovare il sottospazio.

::: algorithm alg:grsm-plucker (Dalle coordinate di Plücker alla retta)
*Input:* sei elementi $p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}$ di un campo, non tutti $0$. *Output:* due punti che generano la retta con queste coordinate di Plücker, oppure la risposta che questa retta non esiste.

1. Se $p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12} \ne 0$, rispondi «nessuna retta» e fermati.
2. Scegli $a < b$ con $p_{ab} \ne 0$. Poni $p_{ii} = 0$ e $p_{ji} = -p_{ij}$.
3. Restituisci i punti $[p_{a0} : p_{a1} : p_{a2} : p_{a3}]$ e $[p_{b0} : p_{b1} : p_{b2} : p_{b3}]$.
:::

Le due righe hanno la matrice unità nelle colonne $a$ e $b$, a meno del fattore $p_{ab}$ e dell'ordine e del segno delle righe. Quindi questa è la matrice della carta $p_{ab} \ne 0$. Per i numeri dell'@ex:grsm-line e con $a = 0$, $b = 1$ otteniamo $(0, 1, 4, 5)$ e $(-1, 0, -2, -3)$. Queste righe generano la retta dell'esempio. La funzione `Line` in `examples/G7/grassmannian` fa questo su $\mathbb{F}_p$.

```go file=examples/G7/grassmannian/grassmannian.go region=line
if Q(q, p) != 0 {
    return u, v, false
}
for n, ab := range pairs {
    if q[n] == 0 {
        continue
    }
    for i := range 4 {
        u[i] = mod(at(q, ab[0], i), p)
        v[i] = mod(at(q, ab[1], i), p)
    }
    return u, v, true
}
return u, v, false // all six numbers are 0
```

::: check chk:grsm-variety
1. Trova una retta in $\mathbb{P}^3$ per cui esattamente una delle sei coordinate $p_{ij}$ è diversa da $0$. Quante sono queste rette?
2. Quale retta ha le coordinate $(p_{01}, p_{02}, p_{03}, p_{12}, p_{13}, p_{23}) = (0, 1, 1, 1, 1, 0)$?
:::
