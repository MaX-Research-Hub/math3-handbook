---
title: Anelli locali artiniani
source: content/A7-commutative-algebra/03-noetherian-artinian/07-nart-local.md
source_hash: "5e014760"
translator: agent
reviewed_by: ""
---

Il teorema di struttura riduce lo studio degli anelli artiniani al caso locale. A6 ha definito gli anelli locali (@def:flen-local-ring), e diamo un nome al caso in esame.

::: definition def:nart-artinian-local (Anello locale artiniano)
Un **anello locale artiniano** è un anello artiniano e locale. Lo scriviamo $(A, \mathfrak{m}, k)$, con ideale massimale $\mathfrak{m}$ e campo residuo $k = A/\mathfrak{m}$.
:::

::: lean def:nart-artinian-local
:::

In un anello locale artiniano, $\mathfrak{m}$ è il solo ideale primo, per la @prop:nart-primes-maximal. Quindi $\mathfrak{m}$ è il nilradicale, ogni elemento di $\mathfrak{m}$ è nilpotente, e ogni elemento fuori da $\mathfrak{m}$ è invertibile.

::: proposition prop:nart-local-length (La lunghezza di un anello locale artiniano)
Sia $(A, \mathfrak{m}, k)$ un anello locale artiniano. Allora $\mathfrak{m}^n = 0$ per un certo $n$, ogni $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ è uno spazio vettoriale su $k$ di dimensione finita, e
$$ \ell(A) = \sum_{i = 0}^{n - 1} \dim_k \mathfrak{m}^i/\mathfrak{m}^{i + 1} . $$ {#eq:nart-local-length}
:::

::: proof
Il @cor:nart-artinian-radical con $r = 1$ dà $\mathfrak{m}^n = 0$. Applichiamo la dimostrazione del @lem:nart-chain-length a $\mathfrak{m}_1 = \dots = \mathfrak{m}_n = \mathfrak{m}$. I fattori della catena $A \supseteq \mathfrak{m} \supseteq \dots \supseteq \mathfrak{m}^n = 0$ sono gli spazi $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$, di dimensione finita poiché $A$ è artiniano. Uno spazio vettoriale su $k$ di dimensione $d$ ha lunghezza $d$ come $A$-modulo, poiché i suoi $A$-sottomoduli sono i suoi sottospazi. La lunghezza si somma lungo la catena (@thm:flen-length-additive).
:::

::: lean prop:nart-local-length
:::

::: example ex:nart-local-small (Anelli locali artiniani piccoli)
1. $k[x]/(x^n)$ ha $\mathfrak{m} = (x)$, ogni $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ di dimensione $1$ per $i < n$, e lunghezza $n$. I suoi ideali formano una catena (@exr:nart-chain).
2. $\mathbb{Z}/p^n$ ha $\mathfrak{m} = (p)$, campo residuo $\mathbb{F}_p$ e lunghezza $n$.
3. $k[x, y]/(x, y)^2$ ha $\mathfrak{m} = (x, y)$ con $\mathfrak{m}^2 = 0$, e lunghezza $1 + 2 = 3$. Poiché $\mathfrak{m}^2 = 0$, ogni sottospazio di $\mathfrak{m}$ è un ideale. Quindi le rette $(ax + by)$ danno infiniti ideali quando $k$ è infinito (@exr:nart-square-zero).
4. $k[x, y]/(x^2, y) \cong k[x]/(x^2)$ ha lunghezza $2$.
:::

Gli anelli 3 e 4 sono punti spessi nel piano: hanno un solo punto, l'origine, con un po' di spazio attorno. Il duale di $\mathfrak{m}/\mathfrak{m}^2$ è lo spazio delle direzioni in cui il punto è spesso. L'anello 3 è spesso in ogni direzione, e l'anello 4 solo lungo l'asse $x$ (@fig:nart-fat-points).

::: figure fig:nart-fat-points {fig=a7-nart-fat-points width=0.95}
Due punti spessi nell'origine. Per $k[x, y]/(x, y)^2$ lo spazio $\mathfrak{m}/\mathfrak{m}^2$ ha base $x, y$, e il punto è spesso in ogni direzione. Per $k[x, y]/(x^2, y)$ ha base $x$, e il punto è spesso solo lungo l'asse $x$.
:::

::: example ex:nart-length-four (Un anello di lunghezza $4$)
Sia $A = k[x, y]/(x^2, xy, y^3)$, l'anello della @fig:nart-staircase. Il suo unico ideale primo è $\mathfrak{m} = (x, y)$, poiché $x$ e $y$ sono nilpotenti. Qui $\mathfrak{m}/\mathfrak{m}^2$ ha base $x, y$. Lo spazio $\mathfrak{m}^2/\mathfrak{m}^3$ ha base $y^2$, poiché $x^2 = xy = 0$, e $\mathfrak{m}^3 = 0$. Quindi $\ell(A) = 1 + 2 + 1 = 4$. È anche il numero di monomi fuori dall'ideale, che formano una base di $A$ (@prop:noeth-standard-basis).
:::

::: algorithm alg:nart-length (La lunghezza di $k[x_1, \dots, x_n]/I$ per un ideale monomiale)
Ingressi: i vettori degli esponenti dei monomi che generano un ideale proprio $I$ di $k[x_1, \dots, x_n]$. Uscita: $\ell(k[x_1, \dots, x_n]/I)$, oppure l'indicazione che è infinita.

1. Per ogni $i$, trova il più piccolo $b_i$ tale che $x_i^{b_i}$ sia tra i generatori. Se per qualche $x_i$ non c'è, la lunghezza è infinita.
2. Conta i monomi $x^a$ con $a_i < b_i$ per ogni $i$ non divisibili per nessun generatore.
:::

```go file=examples/A7/artinian/artinian.go region=length
bound := make([]int, n) // x_i^bound[i] is the least power of x_i in I
for _, g := range gens {
    for i := 0; i < n; i++ {
        pure := g[i] > 0
        for j := 0; j < n; j++ {
            pure = pure && (j == i || g[j] == 0)
        }
        if pure && (bound[i] == 0 || g[i] < bound[i]) {
            bound[i] = g[i]
        }
    }
}
total := 1
for _, b := range bound {
    if b == 0 {
        return 0, false // no power of this variable lies in I
    }
    total *= b
}
count := 0
m := make([]int, n)
for c := 0; c < total; c++ { // every monomial with m[i] < bound[i]
    for i, r := 0, c; i < n; i++ {
        m[i], r = r%bound[i], r/bound[i]
    }
    standard := true
    for _, g := range gens {
        divides := true
        for i := 0; i < n; i++ {
            divides = divides && g[i] <= m[i]
        }
        standard = standard && !divides
    }
    if standard {
        count++
    }
}
```

Il conteggio è una lunghezza perché l'anello è locale con campo residuo $k$. Quando ogni $x_i$ ha una potenza in $I$, l'unico ideale primo è $(x_1, \dots, x_n)$, e la @prop:nart-finite-algebra qui sotto dà $\ell = \dim_k$. I test trovano $4$ per $(x^2, xy, y^3)$, $3$ per $(x, y)^2$ e $12$ per $(x^3, y^4)$. Per $(x^2, xy)$ segnalano una lunghezza infinita, come per la retta con un punto immerso.

## Algebre finite su un campo

::: proposition prop:nart-finite-algebra (Algebre finite su un campo)
Sia $A$ un'algebra di dimensione finita su un campo $k$. Allora $A$ è un anello artiniano, e se i suoi ideali massimali sono $\mathfrak{m}_1, \dots, \mathfrak{m}_r$,
$$ \dim_k A = \sum_{i = 1}^{r} \ell(A_{\mathfrak{m}_i}) \, [A/\mathfrak{m}_i : k] . $$ {#eq:nart-finite-algebra}
In particolare $r \le \dim_k A$.
:::

::: lean prop:nart-finite-algebra
:::

La prima affermazione è la @prop:noeth-artinian-examples. Per la formula, il @thm:nart-structure scompone $A$ negli anelli locali $A_{\mathfrak{m}_i}$, con campi residui $A/\mathfrak{m}_i$. Una serie di composizione di $A_{\mathfrak{m}_i}$ ha $\ell(A_{\mathfrak{m}_i})$ fattori, ognuno una copia di $A/\mathfrak{m}_i$. I dettagli sono nell'@exr:nart-finite-algebra.

Per $\mathbb{Q}[x]/(x^4 - 1)$ la formula dà $4 = 1 \cdot 1 + 1 \cdot 1 + 1 \cdot 2$. Per l'anello dell'@ex:nart-spec-eight dà $8 = 3 \cdot 1 + 1 \cdot 1 + 2 \cdot 2$. Queste sono le lunghezze della @fig:nart-spec-artinian.

L'ultimo risultato mette a confronto le condizioni del capitolo (@fig:nart-map).

::: corollary cor:nart-discrete (Anelli artiniani e i loro spettri)
Per un anello noetheriano $A$ le seguenti condizioni sono equivalenti.

1. $A$ è artiniano.
2. $A$ ha un numero finito di ideali primi, e tutti sono massimali.
3. $\operatorname{Spec} A$ è finito e discreto.
:::

::: proof
Il punto 1 dà il punto 2 per la @prop:nart-primes-maximal e la @prop:nart-finite-maximal. Il punto 2 dà il punto 3 con il ragionamento dopo il @cor:nart-artinian-radical. Se vale il punto 3, ogni punto $\mathfrak{p}$ è chiuso, quindi $V(\mathfrak{p}) = \{\mathfrak{p}\}$ per l'@eq:prsp-closure-point. Nessun ideale primo contiene strettamente $\mathfrak{p}$, quindi $\mathfrak{p}$ è massimale. Allora il @thm:nart-akizuki dà il punto 1.
:::

::: lean cor:nart-discrete
:::

::: figure fig:nart-map {fig=a7-nart-map width=0.95}
Le condizioni del capitolo. Un anello artiniano è la stessa cosa di un anello noetheriano di dimensione $0$, per il teorema di Akizuki. Per il @lem:nart-chain-length è un anello di lunghezza finita, e per il teorema di struttura è un prodotto finito di anelli locali artiniani.
:::

Senza la condizione noetheriana, il punto 3 non dà il punto 1: $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ ha uno spettro di un solo punto. Lo spettro non vede nemmeno i nilpotenti, che sono misurati dalle lunghezze degli anelli locali.

::: check chk:nart-local
1. Calcola $\ell(A)$ e le dimensioni di $\mathfrak{m}^i/\mathfrak{m}^{i + 1}$ per $A = k[x, y]/(x^2, y^2)$.
2. Quanti ideali ha $\mathbb{F}_2[x, y]/(x, y)^2$?
3. Un'algebra su $\mathbb{Q}$ di dimensione $3$ ha un ideale massimale con campo residuo $\mathbb{Q}(\sqrt[3]{2})$. Quali anelli possono essere?
:::
