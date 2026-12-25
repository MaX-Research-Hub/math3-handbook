---
title: Categorie e diagrammi commutativi
source: content/F6-category-theory/01-categories/02-cat-definition.md
source_hash: "2ca9f590"
translator: agent
reviewed_by: ""
---

Nella @sec:cat-opening abbiamo trovato tre fatti che le frecce di quattro libri condividono: si compongono, la composizione è associativa e ogni oggetto ha un'identità. Questa sezione trasforma i tre fatti in una definizione e verifica la definizione nelle categorie dei libri precedenti.

## La definizione

::: definition def:cat-category (Categoria)
Una **categoria** $\mathcal{C}$ consiste nei seguenti dati.

1. Una classe $\operatorname{ob} \mathcal{C}$, i cui elementi sono gli *oggetti* di $\mathcal{C}$.
2. Per ogni coppia di oggetti $X$ e $Y$, un insieme $\mathcal{C}(X, Y)$, i cui elementi sono i **morfismi** da $X$ a $Y$. Scriviamo $f \colon X \to Y$ per $f \in \mathcal{C}(X, Y)$ e chiamiamo $X$ la *sorgente* e $Y$ la *destinazione* di $f$.
3. Per ogni terna di oggetti $X$, $Y$ e $Z$, una *composizione* che manda $f \colon X \to Y$ e $g \colon Y \to Z$ in un morfismo $g \circ f \colon X \to Z$.
4. Per ogni oggetto $X$, un morfismo $1_X \colon X \to X$, il **morfismo identità** di $X$.

Questi dati soddisfano due assiomi.

1. Associatività: $h \circ (g \circ f) = (h \circ g) \circ f$ per tutti $f \colon W \to X$, $g \colon X \to Y$ e $h \colon Y \to Z$.
2. Identità: $1_Y \circ f = f$ e $f \circ 1_X = f$ per ogni $f \colon X \to Y$.

Richiediamo inoltre che gli insiemi $\mathcal{C}(X, Y)$ siano disgiunti per coppie distinte $(X, Y)$, così che ogni morfismo abbia una sola sorgente e una sola destinazione.
:::

::: lean def:cat-category
:::

L'insieme $\mathcal{C}(X, Y)$ è l'**insieme Hom** da $X$ a $Y$. Molti libri lo scrivono $\operatorname{Hom}(X, Y)$, con il nome della categoria come pedice quando non è chiaro. I morfismi sono chiamati anche *frecce*, e per la maggior parte delle categorie di questo capitolo sono applicazioni di qualche tipo. La classe degli oggetti può essere troppo grande per essere un insieme, come la classe di tutti gli insiemi. La @sec:cat-size torna su questo punto.

La composizione $g \circ f$ è definita solo quando la destinazione di $f$ è la sorgente di $g$. Si legge «$g$ dopo $f$», come per le funzioni: prima $f$, poi $g$. Scriviamo anche $gf$ per $g \circ f$. Mathlib usa l'ordine opposto: il suo `f ≫ g` è il nostro $g \circ f$.

## Diagrammi commutativi

Gli assiomi sono equazioni tra morfismi, e i disegni le mostrano meglio. Un diagramma è un disegno di oggetti come punti e di morfismi come frecce tra loro.

::: definition def:cat-commutative-diagram (Diagramma commutativo)
Un diagramma in una categoria è un insieme di oggetti e di morfismi tra loro, disegnato come punti e frecce. Un **diagramma commutativo** è un diagramma in cui due qualsiasi cammini di frecce con la stessa origine e la stessa destinazione hanno la stessa composizione.
:::

::: lean def:cat-commutative-diagram
:::

Diciamo che un diagramma *commuta* quando è un diagramma commutativo. Un triangolo con $f \colon X \to Y$, $g \colon Y \to Z$ e $h \colon X \to Z$ commuta quando $h = g \circ f$. Un quadrato con $f \colon A \to B$, $g \colon B \to D$, $u \colon A \to C$ e $v \colon C \to D$ commuta quando $g \circ f = v \circ u$. Un cammino di lunghezza zero in un oggetto è la sua identità, quindi un cappio $e \colon X \to X$ in un diagramma commutativo deve essere $1_X$, a meno che non diciamo esplicitamente che il cappio è escluso.

La @fig:cat-axioms disegna i due assiomi come diagrammi commutativi. Nel pannello sinistro i cammini da $W$ a $Z$ attraverso le due composizioni sono i due lati della legge associativa. L'assioma dice che l'intero diagramma commuta. Nel pannello destro ogni triangolo ha un'identità su un lato.

::: figure fig:cat-axioms {fig=f6-cat-axioms width=0.95}
Gli assiomi di una categoria come diagrammi commutativi. A sinistra: associatività, $h \circ (g \circ f) = (h \circ g) \circ f$; le frecce piegate sono $g \circ f$ e $h \circ g$, e la freccia lunga è il valore comune. A destra: le leggi di identità $1_Y \circ f = f$ e $f \circ 1_X = f$. Il programma verifica entrambe le leggi per tutte le funzioni tra insiemi di due e tre elementi.
:::

L'associatività ha un effetto utile: una composizione di $n$ morfismi non ha bisogno di parentesi. La dimostrazione è la stessa induzione fatta per il prodotto di $n$ elementi di un gruppo (A3), poiché usa solo la legge associativa. Quindi scriviamo $h \circ g \circ f$ e $f_n \circ \dots \circ f_1$.

## Le categorie dei libri precedenti

Ciascuna delle seguenti è una categoria. In ciascuna, la composizione è la composizione di funzioni e l'identità è la funzione identità. I due assiomi valgono allora perché valgono per le funzioni (F1). L'unica cosa da dimostrare è che una composizione di due morfismi è ancora un morfismo, e che la funzione identità è un morfismo.

::: example ex:cat-concrete (Categorie di insiemi con struttura)
1. $\mathsf{Set}$: gli oggetti sono tutti gli insiemi, e i morfismi da $X$ a $Y$ sono le funzioni $X \to Y$.
2. $\mathsf{Grp}$: gruppi e omomorfismi di gruppi. Una composizione di omomorfismi è un omomorfismo, poiché $g(f(ab)) = g(f(a) f(b)) = g(f(a)) g(f(b))$.
3. $\mathsf{Ab}$: gruppi abeliani e omomorfismi di gruppi.
4. $\mathsf{Ring}$: anelli con $1$ e omomorfismi di anelli, che mandano $1$ in $1$ (A4). $\mathsf{CRing}$: anelli commutativi e omomorfismi di anelli.
5. $\mathsf{Vect}_K$: spazi vettoriali su un campo $K$ e applicazioni $K$-lineari (A1). Più in generale $\mathsf{Mod}_R$: moduli su un anello $R$ e omomorfismi di moduli (A4).
6. $\mathsf{Top}$: spazi topologici e applicazioni continue. Una composizione di applicazioni continue è continua, poiché $(g \circ f)^{-1}(U) = f^{-1}(g^{-1}(U))$ (G1).
7. $\mathsf{Pos}$: insiemi parzialmente ordinati e applicazioni monotone, le applicazioni $f$ tali che $f(x) \le f(y)$ ogni volta che $x \le y$.
8. $\mathsf{Mon}$: monoidi e omomorfismi di monoidi, che rispettano il prodotto e mandano $1$ in $1$.
:::

La condizione di disgiunzione della @def:cat-category nasconde un piccolo dettaglio. In $\mathsf{Set}$ la funzione $x \mapsto x^2$ da $\mathbb{Z}$ a $\mathbb{Z}$ e la funzione $x \mapsto x^2$ da $\mathbb{Z}$ a $\mathbb{N}$ hanno gli stessi valori. Sono morfismi diversi, poiché le loro destinazioni differiscono. Quindi un morfismo di $\mathsf{Set}$ è una funzione insieme alla sua destinazione. F1 aveva già fatto della destinazione parte di una funzione, quindi in pratica non cambia nulla.

::: pitfall pit:cat-same-underlying (La stessa applicazione può essere due morfismi)
Un morfismo porta con sé la sua sorgente e la sua destinazione, e in una categoria di insiemi con struttura porta anche la struttura. La funzione identità di $\mathbb{R}$ è un morfismo di $\mathsf{Top}$ da $\mathbb{R}$ con la topologia usuale a $\mathbb{R}$ con la topologia indiscreta. È un morfismo diverso dal morfismo identità $1_{\mathbb{R}}$, e non ha inverso in $\mathsf{Top}$, poiché la funzione identità inversa non è continua.
:::

L'identità di un oggetto è fissata dagli assiomi, quindi il dato del punto 4 non è una vera scelta.

::: proposition prop:cat-identity-unique (Le identità sono uniche)
Sia $X$ un oggetto di una categoria. Se $e \colon X \to X$ e $e' \colon X \to X$ soddisfano entrambi le leggi di identità, allora $e = e'$.
:::

::: proof
Componi le due: $e' \circ e = e$, poiché $e'$ è un'identità, e $e' \circ e = e'$, poiché $e$ è un'identità. Quindi $e = e'$.
:::

::: lean prop:cat-identity-unique
:::

Questa è la dimostrazione che un gruppo ha una sola unità, e usa solo frecce. È la prima dimostrazione in questo libro che vale in ogni categoria contemporaneamente.

## Verificare gli assiomi con un programma

Una categoria finita si può dare tramite una tabella. Numera gli oggetti $0, \dots, n - 1$ e i morfismi $0, \dots, m - 1$. Memorizza la sorgente, la destinazione e le identità come liste, e la composizione come una tabella $m \times m$ con una voce vuota dove gli estremi non corrispondono. Il pacchetto `fincat` memorizza una categoria in questo modo e verifica gli assiomi provando ogni caso.

::: algorithm alg:cat-check (Verificare gli assiomi di una categoria finita)
1. verifica che ogni sorgente e ogni destinazione sia un oggetto, e che l'identità di $x$ vada da $x$ a $x$
2. per ogni coppia $(g, f)$ di morfismi
3. | verifica che $g \circ f$ sia definito esattamente quando la destinazione di $f$ è la sorgente di $g$
4. | se è definito, verifica che $g \circ f$ vada dalla sorgente di $f$ alla destinazione di $g$
5. per ogni morfismo $f \colon x \to y$, verifica $1_y \circ f = f$ e $f \circ 1_x = f$
6. per ogni terna componibile $(h, g, f)$, verifica $h \circ (g \circ f) = (h \circ g) \circ f$
:::

::: lean alg:cat-check
:::

```go file=examples/F6/fincat/fincat.go region=check
for _, f := range append(append([]int{}, c.Src...), c.Tgt...) {
    if f < 0 || f >= c.Objects {
        return errors.New("fincat: a morphism has no object as its source or target")
    }
}
for x, i := range c.Id { // the identity of x goes from x to x
    if c.Src[i] != x || c.Tgt[i] != x {
        return fmt.Errorf("fincat: the identity of %d does not go from %d to %d", x, x, x)
    }
}
for g := 0; g < m; g++ { // composites exist exactly for matching ends
    for f := 0; f < m; f++ {
        h := c.Comp[g][f]
        if c.Tgt[f] != c.Src[g] {
            if h != None {
                return fmt.Errorf("fincat: %s ∘ %s is defined, but the ends do not match", c.Name(g), c.Name(f))
            }
            continue
        }
        if h < 0 || h >= m || c.Src[h] != c.Src[f] || c.Tgt[h] != c.Tgt[g] {
            return fmt.Errorf("fincat: %s ∘ %s has the wrong source or target", c.Name(g), c.Name(f))
        }
    }
}
for f := 0; f < m; f++ { // identity laws
    if c.Comp[c.Id[c.Tgt[f]]][f] != f || c.Comp[f][c.Id[c.Src[f]]] != f {
        return fmt.Errorf("fincat: an identity law fails at %s", c.Name(f))
    }
}
for h := 0; h < m; h++ { // associativity: h ∘ (g ∘ f) = (h ∘ g) ∘ f
    for g := 0; g < m; g++ {
        if c.Tgt[g] != c.Src[h] {
            continue
        }
        for f := 0; f < m; f++ {
            if c.Tgt[f] != c.Src[g] {
                continue
            }
            if c.Comp[h][c.Comp[g][f]] != c.Comp[c.Comp[h][g]][f] {
                return fmt.Errorf("fincat: associativity fails at %s, %s, %s", c.Name(h), c.Name(g), c.Name(f))
            }
        }
    }
}
```

Con $m$ morfismi, l'ultimo passo esegue al massimo $m^3$ test, il che è veloce per le categorie piccole della sezione successiva. Il programma segnala il primo fallimento. Il test `TestNotACategory` gli dà due tabelle difettose. Nella prima, alla relazione $0 \le 1 \le 2$ manca $0 \le 2$, quindi una composizione è assente. Nella seconda $1_1 \circ u$ è posto uguale a $v$, e la verifica segnala che una legge di identità fallisce in $u$.

::: check chk:cat-definition
1. In $\mathsf{Grp}$, qual è il morfismo identità di $\mathbb{Z}/3$, e perché è un omomorfismo?
2. Un triangolo ha $f \colon X \to Y$, $g \colon Y \to X$ e $1_X$ sul suo terzo lato. Quando commuta?
3. L'applicazione costante da $\mathbb{R}$ a $\{0\}$ e l'applicazione costante da $\mathbb{R}$ a $\{0, 1\}$ con valore $0$: sono lo stesso morfismo di $\mathsf{Set}$?
:::
