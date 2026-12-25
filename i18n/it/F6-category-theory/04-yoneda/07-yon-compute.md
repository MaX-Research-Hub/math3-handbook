---
title: Calcolo con prefasci
source: content/F6-category-theory/04-yoneda/07-yon-compute.md
source_hash: "63e15884"
translator: agent
reviewed_by: ""
---

Su una categoria finita, i risultati di questo capitolo sono enunciati finiti e un programma può verificarli. Il pacchetto `yoneda` memorizza un prefascio $F$ su una categoria finita $\mathcal{C}$ mediante tabelle. L'insieme $F(x)$ è $\{0, \dots, n_x - 1\}$ e, per ogni morfismo $f \colon x \to y$, la tabella di $F(f)$ elenca l'immagine in $F(x)$ di ciascun elemento di $F(y)$. Le categorie provengono dal pacchetto `fincat` del Capitolo 1.

## Prefasci e trasformazioni naturali

La funzione `Check` verifica le leggi della @def:yon-presheaf sulle tabelle. Il composto è invertito: $F(g \circ f)$ deve essere uguale a $F(f) \circ F(g)$.

::: algorithm alg:yon-presheaves (Verificare un prefascio)
1. per ogni morfismo $f \colon x \to y$
2. | verifica che $F(f)$ abbia una voce per ogni elemento di $F(y)$, con valori in $F(x)$
3. per ogni oggetto $x$, verifica che $F(1_x)$ sia l'identità
4. per ogni coppia componibile $f$, $g$, verifica che $F(g \circ f)(i) = F(f)(F(g)(i))$ per ogni $i$
:::

::: lean alg:yon-presheaves
:::

```go file=examples/F6/yoneda/yoneda.go region=presheaf
for f := range C.Src { // F(f) goes from F(y) to F(x) for f: x → y
    x, y := C.Src[f], C.Tgt[f]
    if len(F.Map[f]) != F.Size[y] {
        return fmt.Errorf("yoneda: F(%s) does not start at F(%d)", C.Name(f), y)
    }
    for _, v := range F.Map[f] {
        if v < 0 || v >= F.Size[x] {
            return fmt.Errorf("yoneda: F(%s) does not land in F(%d)", C.Name(f), x)
        }
    }
}
for x := 0; x < C.Objects; x++ { // F(1_x) is the identity of F(x)
    for i, v := range F.Map[C.Id[x]] {
        if v != i {
            return fmt.Errorf("yoneda: F sends the identity of %d to a map that is not the identity", x)
        }
    }
}
for g := range C.Src { // F(g ∘ f) = F(f) ∘ F(g), in the reversed order
    for f := range C.Src {
        gf := C.Comp[g][f]
        if gf == fincat.None {
            continue
        }
        for i := range F.Map[g] {
            if F.Map[gf][i] != F.Map[f][F.Map[g][i]] {
                return fmt.Errorf("yoneda: F(%s ∘ %s) is not F(%s) ∘ F(%s)", C.Name(g), C.Name(f), C.Name(f), C.Name(g))
            }
        }
    }
}
```

La funzione `Representable` costruisce $\operatorname{Hom}(-, x)$. I suoi elementi in $y$ sono i morfismi $y \to x$, e $\operatorname{Hom}(f, x)$ manda $h$ in $h \circ f$. La funzione `Nats` elenca le trasformazioni naturali da $F$ a $G$ mediante una ricerca: prova ogni famiglia di applicazioni $F(x) \to G(x)$ e conserva le famiglie i cui quadrati commutano. La ricerca è lenta, ma non usa il lemma di Yoneda, quindi può servire a verificarlo.

## Il lemma di Yoneda

La funzione `Yoneda` costruisce la trasformazione $\alpha^e$ del @thm:yon-lemma a partire da un elemento $e \in F(x)$, e `Evaluate` rilegge $\alpha_x(1_x)$.

::: algorithm alg:yon-nat (La trasformazione di un elemento)
1. per ogni oggetto $y$
2. | per ogni morfismo $h \colon y \to x$
3. | | manda $h$ in $F(h)(e)$
:::

::: lean alg:yon-nat
:::

```go file=examples/F6/yoneda/yoneda.go region=yoneda
for y := 0; y < C.Objects; y++ {
    alpha[y] = []int{}
    for _, h := range C.Hom(y, x) {
        alpha[y] = append(alpha[y], F.Map[h][e]) // h ↦ F(h)(e)
    }
}
```

Il test `TestYonedaRandom` prende $200$ grafi casuali, come prefasci sulla coppia parallela. Per $x = 0$ e per $x = 1$ elenca tutte le trasformazioni $\operatorname{Hom}(-, x) \Rightarrow F$ con `Nats`, e verifica due cose: ce ne sono $|F(x)|$ e ciascuna è $\alpha^e$ per il proprio valore $e = \alpha_x(1_x)$. Questa è la biiezione del lemma, trovata da una ricerca che non la conosce. Il test `TestCountsOnTwo` verifica il conteggio per un prefascio su $\mathsf{2}$, e `TestGraph` per il grafo con due vertici e gli archi $0 \to 1$, $1 \to 0$ e $1 \to 1$.

## La categoria degli elementi

La funzione `Elements` costruisce la categoria della @def:yon-elements. Ogni morfismo $f \colon y \to x$ di $\mathcal{C}$ e ogni elemento $i \in F(x)$ danno un morfismo $(y, F(f)(i)) \to (x, i)$. Due morfismi di questo tipo si compongono come i loro morfismi in $\mathcal{C}$.

::: algorithm alg:yon-elements (Categoria degli elementi)
1. numera le coppie $(x, i)$ con $i \in F(x)$; queste sono gli oggetti
2. per ogni oggetto $(x, i)$ e ogni morfismo $f \colon y \to x$ di $\mathcal{C}$
3. | aggiungi un morfismo $(y, F(f)(i)) \to (x, i)$ sopra $f$
4. il composto dei morfismi sopra $g$ e $f$ è il morfismo sopra $g \circ f$ con la destinazione di $g$
:::

::: lean alg:yon-elements
:::

```go file=examples/F6/yoneda/yoneda.go region=elements
var objs [][2]int
at := map[[2]int]int{} // the object (x, i) of the category of elements
for x := 0; x < C.Objects; x++ {
    for i := 0; i < F.Size[x]; i++ {
        at[[2]int{x, i}] = len(objs)
        objs = append(objs, [2]int{x, i})
    }
}
E := &fincat.Cat{Objects: len(objs), Id: make([]int, len(objs))}
mor := map[[2]int]int{} // the morphism over f with the target t
var over []int          // the morphism of C under each morphism of E
for t, o := range objs {
    for f := range C.Src {
        if C.Tgt[f] == o[0] { // f: y → x gives (y, F(f)(i)) → (x, i)
            mor[[2]int{f, t}] = len(E.Src)
            E.Src = append(E.Src, at[[2]int{C.Src[f], F.Map[f][o[1]]}])
            E.Tgt = append(E.Tgt, t)
            E.Names = append(E.Names, C.Name(f))
            over = append(over, f)
        }
    }
    E.Id[t] = mor[[2]int{C.Id[o[0]], t}]
}
m := len(E.Src)
E.Comp = make([][]int, m)
for g := 0; g < m; g++ {
    E.Comp[g] = make([]int, m)
    for f := 0; f < m; f++ {
        E.Comp[g][f] = fincat.None
        if E.Tgt[f] == E.Src[g] {
            E.Comp[g][f] = mor[[2]int{C.Comp[over[g]][over[f]], E.Tgt[g]}]
        }
    }
}
```

Il risultato è un `fincat.Cat`, quindi le sue leggi sono verificate dal `Check` del Capitolo 1. La funzione `Terminal` elenca i suoi oggetti terminali, e `Universal` elenca gli elementi universali di $F$, cioè gli $e$ per i quali $\alpha^e$ è una biiezione in ogni oggetto. Il test `TestElements` verifica il @thm:yon-elements su $200$ grafi casuali e sui due grafi rappresentabili: le due liste coincidono per ciascuno di essi. Il test `TestActionGroupoid` costruisce la @fig:yon-elements. Trova $18$ morfismi, ciascuno con un inverso, e nessun oggetto terminale per $S_3$ che agisce su tre punti, e $36$ morfismi con sei oggetti terminali per $S_3$ che agisce su sé stesso.

::: check chk:yon-compute
1. Quanti morfismi costruisce `Elements` per $\operatorname{Hom}(-, 1)$ sulla coppia parallela?
2. Per un prefascio $F$ sulla coppia parallela con $|F(0)| = m$ e $|F(1)| = n$, quante famiglie di applicazioni prova `Nats(F, F)`?
:::
