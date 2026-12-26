---
title: Più variabili
source: content/A4-rings/05-polynomial-rings/03-pring-several.md
source_hash: "6d3cfb3d"
translator: agent
reviewed_by: ""
---

La circonferenza $x^2 + y^2 = 1$, la curva $y^2 = x^3$ e il piano $x + y + z = 0$ sono dati da polinomi in due o tre variabili. Questa sezione costruisce gli anelli di questi polinomi a partire dall'anello dei polinomi in una variabile e mostra la prima grande differenza rispetto a $F[x]$: un ideale che richiede due generatori.

## Polinomi in due variabili

Sia $R$ un anello commutativo. L'anello $R[x]$ è a sua volta un anello commutativo, quindi possiede un proprio anello dei polinomi. L'**anello dei polinomi in più variabili** si costruisce così:
$$ R[x, y] = (R[x])[y] , \qquad R[x_1, \dots, x_n] = (R[x_1, \dots, x_{n-1}])[x_n] . $$
Un elemento di $R[x, y]$ è un polinomio in $y$ i cui coefficienti sono polinomi in $x$. Sviluppando, si ottiene una somma finita
$$ f = \sum_{i, j} a_{ij} x^i y^j , \qquad a_{ij} \in R , $$
con coefficienti $a_{ij}$ unici. I prodotti $x^i y^j$ sono i monomi. Il grado totale di $x^i y^j$ è $i + j$ e il grado totale di $f \neq 0$ è il massimo grado totale di un monomio con $a_{ij} \neq 0$. Per esempio, $x^3 y + 2xy^2 - 5$ ha grado totale $4$. La @fig:pring-monomials rappresenta i monomi come punti del piano.

Si potrebbe anche costruire $(R[y])[x]$, con polinomi in $x$ i cui coefficienti sono polinomi in $y$. I due anelli sono lo stesso insieme di somme finite $\sum a_{ij} x^i y^j$ con le stesse operazioni, quindi l'ordine delle variabili non conta. Nel linguaggio della @prop:pring-universal, l'omomorfismo $(R[x])[y] \to (R[y])[x]$ che è l'identità su $R$ e manda $x$ in $x$ e $y$ in $y$ ha un inverso dello stesso tipo.

::: figure fig:pring-monomials {fig=a4-pring-monomials width=0.6}
I monomi $x^i y^j$ in due variabili come punti $(i, j)$ del piano. I monomi di grado totale al più $4$ riempiono un triangolo di $15$ punti. I punti su ciascuna retta obliqua hanno lo stesso grado totale, da $0$ nel vertice fino a $4$ sul lato lungo.
:::

La @fig:pring-monomials mostra i monomi come punti del piano. Ci sono $d + 1$ monomi di grado totale esattamente $d$ in due variabili e $\binom{d + 2}{2}$ di grado totale al più $d$. In $n$ variabili i monomi sono i punti di $\{0, 1, 2, \dots\}^n$.

La proprietà universale si estende a più variabili, una alla volta. Un omomorfismo $\varphi : R \to S$ in un anello commutativo ed elementi $s_1, \dots, s_n$ di $S$ danno esattamente un omomorfismo $R[x_1, \dots, x_n] \to S$ che estende $\varphi$ e manda $x_i$ in $s_i$. La valutazione in un punto $(c_1, \dots, c_n)$ di $R^n$ è il caso $S = R$.

## Domini ed elementi invertibili

::: proposition prop:pring-several-domain (Più variabili su un dominio)
Sia $R$ un dominio. Allora $R[x_1, \dots, x_n]$ è un dominio e i suoi elementi invertibili sono gli elementi invertibili di $R$.
:::

::: proof
Per induzione su $n$. Il caso $n = 1$ è la @prop:pring-degree e la @prop:pring-units. L'anello $R[x_1, \dots, x_n]$ è l'anello dei polinomi in $x_n$ sopra $R[x_1, \dots, x_{n-1}]$, che per induzione è un dominio con gli elementi invertibili di $R$. Il caso $n = 1$ applicato a questo anello dà la tesi.
:::

::: lean prop:pring-several-domain
:::

Su un dominio il grado totale di un prodotto è la somma dei gradi totali. Scriviamo $f = f_d + (\text{termini di grado totale inferiore})$, dove $f_d$ è la somma dei termini di grado totale $d = \deg f$, e analogamente per $g$ con $g_e$. I termini di grado totale $d + e$ in $fg$ sono $f_d g_e$, e $f_d g_e \neq 0$ poiché $R[x, y]$ è un dominio.

## Un ideale che non è principale

In $F[x]$ ogni ideale è principale (@cor:ufd-polynomial-field). Basta una variabile in più per perdere questa proprietà.

::: proposition prop:pring-not-principal (L'ideale (x, y) non è principale)
Sia $F$ un campo. L'ideale $(x, y)$ di $F[x, y]$ è l'insieme dei polinomi con termine noto $0$. È massimale e non è principale.
:::

::: proof
Ogni elemento $xg + yh$ di $(x, y)$ ha termine noto $0$. Viceversa, in un polinomio con termine noto $0$ ogni monomio ha $x$ o $y$ come fattore. Quindi appartiene a $(x, y)$. Questo insieme è il nucleo della valutazione in $(0, 0)$, che è suriettiva su $F$. Quindi $F[x, y]/(x, y) \cong F$ è un campo e $(x, y)$ è massimale per il @thm:rquo-prime-maximal.

Supponiamo che $(x, y) = (h)$. Allora $h$ divide $x$, diciamo $x = hk$. I gradi totali danno $\deg h + \deg k = 1$. Se $\deg h = 0$, allora $h$ è una costante non nulla, quindi è un elemento invertibile e $(h) = F[x, y]$. Ma $1$ ha termine noto $1$, quindi $1 \notin (x, y)$. Se $\deg h = 1$, allora $k$ è una costante non nulla e $h = k^{-1}x$. Allora $h$ divide $y$, diciamo $y = k^{-1}x \, l$. Ponendo $x = 0$ si ottiene $y = 0$ in $F[y]$, il che è falso. Quindi un $h$ così non esiste.
:::

::: lean prop:pring-not-principal
:::

La @fig:pring-not-principal mostra l'ideale $(x, y)$ nella figura dei monomi. Ogni punto tranne il vertice $(0, 0)$ è un monomio dell'ideale. I multipli di $x$ riempiono le colonne a destra dell'asse $i = 0$, i multipli di $y$ riempiono le righe sopra l'asse $j = 0$, e i due insieme coprono il resto. L'ideale principale $(x)$ contiene solo i monomi di una copia traslata del quadrante, e allo stesso modo per $(y)$. Nessuna delle due copie copre entrambi gli assi.

::: figure fig:pring-not-principal {fig=a4-pring-not-principal width=0.85}
A sinistra: i monomi dell'ideale $(x, y)$ in $F[x, y]$, tutti i punti tranne il vertice. I multipli di $x$ hanno $i \geq 1$, i multipli di $y$ hanno $j \geq 1$, e le due regioni ombreggiate si sovrappongono nel quadrante $i, j \geq 1$. A destra: i monomi dell'ideale principale $(x)$, un quadrante traslato, che non contiene i punti $(0, j)$.
:::

La stessa dimostrazione mostra che $(2, x)$ non è principale in $\mathbb{Z}[x]$ (@exr:pring-two-x). Qui il primo $2$ svolge il ruolo della seconda variabile. Sia $F[x, y]$ sia $\mathbb{Z}[x]$ sono domini dello stesso tipo: non sono domini a ideali principali, ma la @sec:pring-ufd mostra che sono domini a fattorizzazione unica.

::: example ex:pring-several (Ideali e quozienti in due variabili)
1. L'ideale $(y - x^2)$ di $\mathbb{R}[x, y]$ è il nucleo dell'applicazione $\mathbb{R}[x, y] \to \mathbb{R}[x]$ che è l'identità su $\mathbb{R}[x]$ e manda $y$ in $x^2$. Per vederlo, dividi per $y - x^2$ come polinomio monico in $y$ sopra $\mathbb{R}[x]$ (@thm:pring-division). Il resto è un polinomio in $x$, ed è $0$ quando $f(x, x^2) = 0$. Quindi $\mathbb{R}[x, y]/(y - x^2) \cong \mathbb{R}[x]$. Geometricamente, le funzioni polinomiali sulla parabola $y = x^2$ sono i polinomi in $x$.
2. L'ideale $(x - a, y - b)$ è il nucleo della valutazione in $(a, b)$, come si vede applicando due volte la stessa divisione. Quindi è massimale. Questi sono i punti del piano letti come ideali.
:::

::: check chk:pring-several
1. Scrivi $(x + y)^3 - (x - y)^3$ come somma di monomi e determinane il grado totale.
2. Quanti monomi di grado totale esattamente $3$ ci sono in tre variabili?
3. $x^2 + xy$ appartiene all'ideale $(x, y)$? E $1 + xy$?
:::
