---
title: Calcolare le decomposizioni
source: content/A7-commutative-algebra/04-primary-decomposition/07-pdec-computing.md
source_hash: "26d91b5e"
translator: agent
reviewed_by: ""
---

Per gli ideali monomiali di $k[x_1, \dots, x_n]$ una decomposizione si può trovare a mano, oppure con un breve programma. Una sola identità fa tutto il lavoro.

## Scomposizione di un generatore

::: proposition prop:pdec-monomial (Scomposizione di un monomio)
Sia $I$ un ideale monomiale di $k[x_1, \dots, x_n]$, e siano $u$, $v$ monomi senza variabili in comune. Indichiamo con $(I, u)$ l'ideale $I + (u)$. Allora
$$ (I, uv) = (I, u) \cap (I, v) . $$ {#eq:pdec-split}
:::

::: proof
Il prodotto $uv$ appartiene ai due ideali a destra, e questo dà un'inclusione. Tutti e tre gli ideali sono ideali monomiali. Per il @lem:noeth-monomial-membership, un polinomio appartiene a un ideale monomiale esattamente quando ogni suo termine vi appartiene, quindi basta verificare un monomio $w$ che appartiene ai due ideali a destra. Se $w \in I$, abbiamo finito. Altrimenti, per il punto 1 dello stesso lemma, $u$ divide $w$ e $v$ divide $w$. Poiché $u$ e $v$ non hanno variabili in comune, $uv$ divide $w$, e $w \in (I, uv)$.
:::

::: lean prop:pdec-monomial
:::

L'@exr:pdec-monomial chiede i dettagli. Per usare l'identità, scrivi un generatore minimale $m$ di $I$ che ha due o più variabili come $m = uv$, con $u = x_i^{a}$ tutta la potenza di una variabile di $m$. Allora $I = (I, u) \cap (I, v)$, ed entrambi i nuovi ideali sono più grandi di $I$, poiché $u$ e $v$ sono divisori propri di $m$. Ripeti su ciascun nuovo ideale. Ogni generatore che compare divide il minimo comune multiplo $L$ dei generatori di $I$, e ogni passaggio aggiunge almeno un altro divisore di $L$ all'ideale. Quindi un ramo ha al più tanti passaggi quanti sono i divisori di $L$. Ogni passaggio produce due ideali, così tutto il procedimento termina, e finisce con ideali generati da potenze di variabili.

::: lemma lem:pdec-monomial-pieces (Ideali generati da potenze di variabili)
In $A = k[x_1, \dots, x_n]$, sia $\mathfrak{q} = (x_{i_1}^{a_1}, \dots, x_{i_s}^{a_s})$ con variabili distinte e tutti gli $a_j \ge 1$.

1. L'ideale $\mathfrak{q}$ è primario, con radicale $\mathfrak{p} = (x_{i_1}, \dots, x_{i_s})$.
2. Se $J_1, \dots, J_t$ sono ideali monomiali e nessun $J_l$ sta in $\mathfrak{q}$, allora $J_1 \cap \dots \cap J_t$ non sta in $\mathfrak{q}$.
:::

::: proof
Un monomio sta in $\mathfrak{q}$ esattamente quando l'esponente di una certa $x_{i_j}$ è almeno $a_j$. Per il punto 2, scegliamo monomi $w_l \in J_l$ fuori da $\mathfrak{q}$. Il loro minimo comune multiplo sta in ogni $J_l$. L'esponente di $x_{i_j}$ in tale monomio è il massimo degli esponenti di $x_{i_j}$ tra i $w_l$, che è minore di $a_j$. Quindi sta fuori da $\mathfrak{q}$.

Per il punto 1, il radicale contiene ogni $x_{i_j}$, e $\mathfrak{p}$ è primo, quindi $\operatorname{rad}(\mathfrak{q}) = \mathfrak{p}$. Sia $B$ l'anello dei polinomi nelle altre variabili. Ogni $f$ è $f_0 + f_1$ con $f_0 \in B$ e $f_1 \in \mathfrak{p}$. La classe di $f_1$ è nilpotente modulo $\mathfrak{q}$, poiché $\mathfrak{p}^N \subseteq \mathfrak{q}$ per $N$ sufficientemente grande. I monomi fuori da $\mathfrak{q}$ nelle variabili di $\mathfrak{p}$ formano una base di $A/\mathfrak{q}$ come $B$-modulo. Quindi $A/\mathfrak{q}$ è libero sul dominio $B$, e se $f_0 \neq 0$, allora $f_0 g \in \mathfrak{q}$ implica $g \in \mathfrak{q}$. Ora sia $f \notin \mathfrak{p}$, quindi $f_0 \neq 0$, e sia $fg \in \mathfrak{q}$. Allora $f_0 g \equiv -f_1 g$, quindi $f_0^N g \equiv (-f_1)^N g \equiv 0$ modulo $\mathfrak{q}$, e $g \in \mathfrak{q}$. Quindi ogni divisore dello zero modulo $\mathfrak{q}$ sta in $\mathfrak{p}$ ed è nilpotente.
:::

::: lean lem:pdec-monomial-pieces
:::

I pezzi delle foglie possono non essere minimali. Una foglia può contenere un'altra foglia, e diverse foglie possono condividere un radicale. Quindi facciamo pulizia, come nella @sec:pdec-first-uniqueness.

::: algorithm alg:pdec-monomial (Una decomposizione minimale per scomposizione)
Ingressi: i vettori degli esponenti dei generatori di un ideale monomiale $I$ con $I \neq 0$ e $I \neq A$, di $A = k[x_1, \dots, x_n]$. Uscita: una decomposizione primaria minimale di $I$, con il radicale di ogni componente.

1. Metti i generatori minimali di $I$ in un elenco di ideali da scomporre.
2. Prendi un ideale $J$ dall'elenco. Se ogni generatore minimale di $J$ è una potenza di una variabile, conserva $J$ come foglia.
3. Altrimenti, sia $m$ un generatore minimale con due o più variabili, $x_i$ la sua prima variabile, $u = x_i^{a}$ tutta la potenza di $x_i$ in $m$, e $v = m/u$. Metti nell'elenco i generatori minimali di $(J, u)$ e di $(J, v)$. Torna al passo 2 finché l'elenco non è vuoto.
4. Elimina ogni foglia che contiene un'altra foglia, conservando una copia delle foglie uguali.
5. Raggruppa le foglie per le variabili che vi compaiono, e interseca ogni gruppo. Ogni intersezione è una componente, con il radicale generato da quelle variabili.
:::

```go file=examples/A7/primdec/primdec.go region=monomial
todo := [][]Mono{Minimalize(I)}
var pieces [][]Mono
for len(todo) > 0 {
    J := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    k := slices.IndexFunc(J, func(g Mono) bool { return len(support([]Mono{g})) >= 2 })
    if k < 0 {
        pieces = append(pieces, J) // only powers of variables: J is a leaf
        continue
    }
    m := J[k]
    i := support([]Mono{m})[0] // the first variable of m
    u := make(Mono, len(m))    // u = x_i^{m_i}
    u[i] = m[i]
    v := slices.Clone(m) // v = m / u, prime to u
    v[i] = 0
    todo = append(todo, with(J, u), with(J, v)) // J = (J, u) ∩ (J, v)
}
```

L'uscita è una decomposizione primaria minimale. Le foglie si intersecano in $I$ per l'@eq:pdec-split, e il passo 4 non cambia l'intersezione. Le foglie sono primarie per il punto 1 del @lem:pdec-monomial-pieces, quindi ogni gruppo si interseca in un ideale primario per il @lem:pdec-intersection, e i radicali sono distinti. Supponiamo che una componente contenga l'intersezione delle altre. Allora ogni foglia $\mathfrak{q}$ del suo gruppo contiene un'intersezione di foglie di altri gruppi. Per il punto 2 del @lem:pdec-monomial-pieces, $\mathfrak{q}$ contiene una di quelle foglie, ma il passo 4 lo esclude.

::: algorithm alg:pdec-associated (Primi associati dalla decomposizione)
Ingressi: un ideale monomiale $I$ con $I \neq 0$ e $I \neq A$. Uscita: i primi associati di $A/I$, ciascuno segnato come isolato o immerso.

1. Esegui l'@alg:pdec-monomial ed elenca i radicali delle componenti.
2. Segna un radicale come immerso quando contiene strettamente un altro radicale dell'elenco, e come isolato altrimenti.
:::

```go file=examples/A7/primdec/primdec.go region=associated
comps := Decompose(I)
ass := make([]Prime, len(comps))
for j, c := range comps {
    ass[j].Vars = c.Prime // the radical of a component: these depend only on I
    for _, d := range comps {
        if len(d.Prime) < len(c.Prime) && subset(d.Prime, c.Prime) {
            ass[j].Embedded = true // it strictly contains another associated prime
        }
    }
}
return ass
```

Per la @prop:pdec-ass-decomposition l'elenco è $\operatorname{Ass}(A/I)$, e per la @prop:pdec-isolated-minimal quelli isolati sono i primi minimali di $I$, l'uscita dell'@alg:prsp-components.

## Tre esempi

::: example ex:pdec-three-examples (Tre ideali monomiali)
1. $I = (x^2, xy)$. Il generatore $xy$ si scompone come $u = x$, $v = y$, in $(x^2, xy, x) = (x)$ e $(x^2, xy, y) = (x^2, y)$. Entrambi sono foglie, con radicali $(x)$ e $(x, y)$. Questa è l'@eq:pdec-opening, e $\operatorname{Ass}(A/I) = \{(x), (x, y)\}$ con $(x, y)$ immerso.
2. $I = (x^2, xy, y^3)$. La stessa scomposizione dà le foglie $(x, y^3)$ e $(x^2, y)$. Condividono il radicale $(x, y)$, quindi il passo 5 le interseca, e il risultato è $I$ stesso. Quindi $I$ è primario, come prevede la @prop:pdec-maximal-radical. Le due foglie sono irriducibili, quindi $I$ è un'intersezione di due ideali irriducibili ma ha una sola componente primaria.
3. $I = (xy, xz, yz)$ in $k[x, y, z]$. La scomposizione di $xy$ dà $(x, yz)$ e $(y, xz)$. Questi si scompongono a loro volta in $(x, y)$, $(x, z)$, $(x, y)$ e $(y, z)$ (@fig:pdec-tree). Il passo 4 elimina la seconda copia di $(x, y)$, e
$$ (xy, xz, yz) = (x, y) \cap (x, z) \cap (y, z) . $$ {#eq:pdec-three-lines}
Tutti e tre i primi sono isolati. L'insieme degli zeri è l'unione dei tre assi (@fig:pdec-three-lines).
:::

::: figure fig:pdec-tree {fig=a7-pdec-tree width=0.85}
L'albero di scomposizione di $(xy, xz, yz)$. Un nodo $J$ con un generatore $uv$ si divide nei figli $(J, u)$ e $(J, v)$, ciascuno con i generatori ridondanti eliminati. Le quattro foglie sono generate da variabili, e la foglia $(x, y)$ compare due volte.
:::

::: figure fig:pdec-three-lines {fig=a7-pdec-three-lines width=0.55}
L'insieme degli zeri di $(xy, xz, yz)$ in $\mathbb{R}^3$: i tre assi. Ogni asse è l'insieme degli zeri di una componente dell'@eq:pdec-three-lines, per esempio l'asse $z$ di $(x, y)$.
:::

La @fig:pdec-staircase mostra la scomposizione di $(x^2, xy)$ con le scalinate, con l'altra scelta $(x, y)^2$ nell'origine.

::: figure fig:pdec-staircase {fig=a7-pdec-staircase width=0.95}
Scalinate in $k[x, y]$, con il monomio $x^a y^b$ in $(a, b)$ e i monomi di ogni ideale ombreggiati. Da sinistra a destra: $(x)$, $(x^2, y)$, $(x, y)^2$, e $(x^2, xy)$. L'ultima regione è la sovrapposizione della prima con la seconda, e anche della prima con la terza.
:::

## Oltre i monomi

Per un ideale che non è monomiale, l'@eq:pdec-split può non valere. Per $I = (x + y)$, $u = x$ e $v = y$, il membro sinistro è $(x + y, x^2)$ e quello destro è $(x, y)$. Quindi una decomposizione richiede strumenti aggiuntivi. Il Capitolo 13 calcola intersezioni ed eliminazioni di ideali di $k[x_1, \dots, x_n]$ con le basi di Gröbner. Da qui si ottengono anche gli ideali quoziente, poiché $(I : f) = \{g : fg \in I \cap (f)\}$ è, per $f \neq 0$, l'ideale $I \cap (f)$ diviso per $f$. Gli algoritmi per la decomposizione completa si basano su questi passaggi, e vanno oltre questo libro.

::: check chk:pdec-computing
1. Decomponi $(x^2 y, y^2)$ con l'@alg:pdec-monomial.
2. Trova $\operatorname{Ass}(k[x, y]/(x^2 y, y^2))$ e indica i primi immersi.
3. Perché l'@eq:pdec-split non vale per $u = x$ e $v = x$?
:::
