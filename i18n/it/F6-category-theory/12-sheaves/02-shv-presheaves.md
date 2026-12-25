---
title: Prefasci su uno spazio
source: content/F6-category-theory/12-sheaves/02-shv-presheaves.md
source_hash: "0a349f9e"
translator: agent
reviewed_by: ""
---

Questa sezione definisce i prefasci su uno spazio topologico come prefasci sulla sua categoria degli aperti. Presenta i prefasci di funzioni, di costanti, di sezioni e di aperti, e memorizza in un programma i prefasci su spazi finiti.

## La categoria degli aperti

Gli aperti di uno spazio sono ordinati per inclusione, e un ordine è una categoria (@ex:cat-preorder-category).

::: definition def:shv-open-sets (Categoria degli aperti)
Sia $X$ uno [[topological-space|spazio topologico]]. La **categoria degli aperti** $\mathsf{Open}(X)$ ha come oggetti gli aperti di $X$ ed esattamente un morfismo $U \to V$ quando $U \subseteq V$, e nessuno altrimenti.
:::

::: lean def:shv-open-sets
:::

La composizione è la transitività dell'inclusione, e l'identità di $U$ è $U \subseteq U$. L'insieme vuoto è un oggetto iniziale e $X$ è un oggetto terminale. Due aperti $U$ e $V$ hanno come prodotto $U \cap V$ e come coprodotto $U \cup V$, poiché un aperto sta dentro entrambi esattamente quando sta dentro $U \cap V$, e contiene entrambi esattamente quando contiene $U \cup V$.

::: example ex:shv-open-sets (Tre categorie degli aperti)
1. *La retta.* In $\mathsf{Open}(\mathbb{R})$ ci sono i morfismi $(0, 1) \to (0, 2) \to \mathbb{R}$ e nessuno da $(0, 2)$ a $(0, 1)$. Ogni famiglia di aperti ha un coprodotto, la sua unione. Gli intervalli $(-1/n, 1/n)$ hanno intersezione $\{0\}$, che non è aperta, e il loro prodotto in $\mathsf{Open}(\mathbb{R})$ è $\varnothing$, il più grande aperto contenuto in tutti loro.
2. *Uno spazio discreto.* Nello spazio discreto $\{p, q\}$ ogni sottoinsieme è aperto, quindi $\mathsf{Open}(\{p, q\})$ è la categoria dell'insieme delle parti. Ha $4$ oggetti e $9$ morfismi, uno per ogni coppia $U \subseteq V$.
3. *Lo spazio di Sierpiński.* Lo spazio $S = \{0, 1\}$ con aperti $\varnothing$, $\{1\}$ e $S$ (@ex:tmap-sierpinski) ha la categoria $\varnothing \to \{1\} \to S$, con $3$ oggetti e $6$ morfismi.
:::

In uno spazio finito ogni punto $x$ sta in un aperto minimo $U_x$, l'intersezione degli aperti che contengono $x$, che sono in numero finito. Gli aperti sono allora le unioni degli insiemi $U_x$. Lo *spazio span* è l'insieme $X = \{a, b, c\}$ con aperti $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$ e $X$, quindi $U_a = \{a\}$, $U_b = \{b\}$ e $U_c = X$. La @fig:shv-open-sets lo disegna insieme alla sua categoria degli aperti. Lo spazio prende il nome dalla @prop:shv-finite, per la quale i suoi fasci risultano essere span di insiemi.

::: figure fig:shv-open-sets {fig=f6-shv-open-sets width=0.95}
Lo spazio span e la sua categoria degli aperti. A sinistra: l'insieme $X = \{a, b, c\}$ con aperti $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$ e $X$. L'aperto minimo che contiene $c$ è $X$. A destra: la categoria $\mathsf{Open}(X)$, con una freccia $U \to V$ per ogni inclusione $U \subseteq V$. La figura disegna le $5$ frecce che non sono composti. Con le $5$ identità e i $4$ composti, ci sono $14$ morfismi.
:::

## Prefasci

::: definition def:shv-presheaf (Prefascio su uno spazio)
Un prefascio su uno spazio $X$ è un [[presheaf|prefascio]] su $\mathsf{Open}(X)$ (@def:yon-presheaf), un funtore $F \colon \mathsf{Open}(X)^{\mathrm{op}} \to \mathsf{Set}$. Un elemento $s \in F(U)$ è una **sezione del prefascio** $F$ su $U$, e un elemento di $F(X)$ è una sezione globale. Per aperti $V \subseteq U$, l'applicazione $F(U) \to F(V)$ è l'**applicazione di restrizione**, scritta $s \mapsto s|_V$. Un morfismo $\varphi \colon F \to G$ di prefasci è una trasformazione naturale. I prefasci su $X$ formano la categoria $\mathsf{PSh}(X)$.
:::

::: lean def:shv-presheaf
:::

Poiché $\mathsf{Open}(X)$ ha al massimo un morfismo tra due oggetti, gli assiomi del funtore dicono soltanto che
$$ s|_U = s , \qquad (s|_V)|_W = s|_W \quad \text{per } W \subseteq V \subseteq U . $$ {#eq:shv-restriction}
Un morfismo $\varphi$ ha un'applicazione $\varphi_U \colon F(U) \to G(U)$ per ogni aperto $U$, e la naturalità dice che $\varphi_U(s)|_V = \varphi_V(s|_V)$. Per il @thm:fnt-componentwise-iso, $\varphi$ è un isomorfismo esattamente quando ogni $\varphi_U$ è una biiezione. Un prefascio di gruppi abeliani ha gruppi abeliani $F(U)$ e omomorfismi di gruppi come applicazioni di restrizione. I prefasci di anelli o di spazi vettoriali sono definiti nello stesso modo.

::: example ex:shv-presheaves (Prefasci di funzioni, costanti e sezioni)
1. *Applicazioni continue.* Per uno spazio $Y$, sia $C(U, Y)$ l'insieme delle applicazioni continue $U \to Y$ (@def:tmap-continuous), con la restrizione delle applicazioni. Gli assiomi del funtore valgono, poiché restringere due volte è come restringere una volta. Per $Y = \mathbb{R}$ questo è il prefascio $C$ della @sec:shv-opening, un prefascio di anelli. Le funzioni derivabili formano un prefascio $D$ su $\mathbb{R}$ nello stesso modo.
2. *Costanti.* Per un insieme $A$, il prefascio costante $P_A$ ha $P_A(U) = A$ per ogni aperto non vuoto $U$ e un insieme a un punto $P_A(\varnothing)$. Le sue applicazioni di restrizione sono le applicazioni identità tra aperti non vuoti e le uniche applicazioni verso $P_A(\varnothing)$.
3. *Sezioni di un'applicazione.* Per un'applicazione continua $p \colon E \to X$, sia $\Gamma(U, p)$ l'insieme delle applicazioni continue $s \colon U \to E$ con $p(s(x)) = x$ per ogni $x \in U$. Queste sono le sezioni di $p$ su $U$, e danno il nome alle sezioni. Per la proiezione $p \colon X \times Y \to X$, una sezione su $U$ è $x \mapsto (x, g(x))$ per un'unica applicazione continua $g \colon U \to Y$, quindi $\Gamma(-, p) \cong C(-, Y)$.
:::

Il prefascio dell'esempio che segue ha insiemi finiti su spazi finiti, quindi un programma può memorizzarlo. Sia $O(U)$ l'insieme degli aperti $W \subseteq U$, con restrizione $W \mapsto W \cap V$. Gli assiomi del funtore valgono, poiché $W \cap U = W$ e $(W \cap V) \cap W' = W \cap W'$ per $W' \subseteq V$. Per la @prop:yon-sierpinski, un'applicazione continua $\chi \colon U \to S$ nello spazio di Sierpiński corrisponde all'aperto $\chi^{-1}(1)$. La restrizione $\chi|_V$ corrisponde a $\chi^{-1}(1) \cap V$, quindi queste biiezioni formano un isomorfismo $C(-, S) \cong O$. La @fig:shv-presheaf disegna $O$ sullo spazio span.

::: figure fig:shv-presheaf {fig=f6-shv-presheaf width=0.95}
Il prefascio degli aperti sullo spazio span. A sinistra: il prefascio $F$ con $F(U)$ l'insieme degli aperti $W \subseteq U$, e restrizione $W \mapsto W \cap V$ per $V \subseteq U$. Le frecce puntano da $F(U)$ a $F(V)$, in direzione opposta alle inclusioni, e gli insiemi hanno $1$, $2$, $2$, $4$ e $5$ elementi. A destra: la restrizione $F(X) \to F(\{a, b\})$ manda i $5$ aperti $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$, $X$ in $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$, $\{a, b\}$.
:::

I morfismi di prefasci provengono da applicazioni che agiscono aperto per aperto e commutano con la restrizione.

::: example ex:shv-morphisms (Morfismi di prefasci)
1. Un'applicazione continua $g \colon Y \to Y'$ dà il morfismo $C(-, Y) \to C(-, Y')$ con componenti $h \mapsto g \circ h$. È naturale, poiché $(g \circ h)|_V = g \circ (h|_V)$.
2. Su $\mathbb{R}$, ogni funzione derivabile è continua, quindi le inclusioni $D(U) \subseteq C(U)$ formano un morfismo $D \to C$. La derivata non è un morfismo $D \to C$: la derivata di una funzione derivabile non è necessariamente continua.
3. Per un insieme $A$ con la topologia discreta, le applicazioni $P_A(U) \to C(U, A)$ che mandano $a$ nell'applicazione costante di valore $a$ formano un morfismo $P_A \to C(-, A)$. Le sue componenti sono iniettive sugli aperti non vuoti. Su $U = (0, 1) \cup (2, 3)$ non sono suriettive, poiché un'applicazione continua $U \to A$ può assumere un valore diverso su ogni intervallo.
:::

## Prefasci su uno spazio finito

Il pacchetto `sheaf` memorizza uno spazio finito mediante gli insiemi $U_x$, come maschere di bit, come il pacchetto `finitetop` di G1 (@alg:tsp-count). La funzione `Opens` elenca gli aperti, la funzione `New` costruisce un prefascio e la funzione `Check` verifica l'@eq:shv-restriction.

::: algorithm alg:shv-presheaf (Memorizzare un prefascio su uno spazio finito)
1. elenca gli aperti di $X$, i sottoinsiemi $U$ con $U_x \subseteq U$ per ogni $x \in U$
2. per ogni aperto $U$, sia $F(U)$ l'insieme $\{0, \dots, n_U - 1\}$
3. per ogni coppia di aperti $V \subseteq U$
4. | memorizza l'applicazione di restrizione $F(U) \to F(V)$ come l'elenco dei suoi $n_U$ valori
5. verifica che ogni applicazione da $U$ a $U$ sia l'identità, e che restringere da $U$ a $V$ e poi a $W$ sia come restringere da $U$ a $W$
:::

::: lean alg:shv-presheaf
:::

```go file=examples/F6/sheaf/sheaf.go region=presheaf
for i, u := range p.Opens {
    p.Res[i] = make([][]int, n)
    for j, v := range p.Opens {
        if v&^u != 0 {
            continue // v is not a subset of u
        }
        p.Res[i][j] = make([]int, p.Size[i])
        for x := range p.Res[i][j] {
            p.Res[i][j][x] = res(u, v, x)
        }
    }
}
```

La maschera `v&^u` è l'insieme dei punti di $V$ fuori da $U$, quindi è zero esattamente quando $V \subseteq U$. Per $m$ aperti con al massimo $n$ elementi in ogni $F(U)$, la riga 5 richiede $O(m^3 n)$ passi. La funzione `OpenSubsets` costruisce il prefascio $O$ e sullo spazio span dà gli insiemi di $1$, $2$, $2$, $4$ e $5$ elementi della @fig:shv-presheaf. La funzione `Constant` costruisce $P_A$ con $A = \{0, \dots, k - 1\}$.

::: check chk:shv-presheaves
1. Quanti morfismi ha $\mathsf{Open}(X)$ per lo spazio discreto $X$ su $3$ punti?
2. L'assegnazione $U \mapsto \{0, 1\}$ per ogni aperto $U$, compreso $\varnothing$, con le identità come applicazioni di restrizione, è un prefascio?
3. Per il prefascio $O$ sullo spazio span, quali aperti $W \subseteq X$ si restringono a $\{a\}$ su $\{a, b\}$?
:::
