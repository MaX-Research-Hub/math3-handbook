---
title: Gli import e il grafo degli import
source: content/F4-formal-mathematics/05-mathlib-layout/03-mlib-imports.md
source_hash: "ec4453f8"
translator: agent
reviewed_by: ""
---

Un file Lean può usare una dichiarazione solo se il file che la dichiara è importato, direttamente o attraverso altri file. La riga `import Mathlib` dei capitoli precedenti importa il file `Mathlib.lean`, che importa ciascuno degli 8712 file della libreria.

## L'intestazione di un file

Il teorema rango-nullità di A1 per le applicazioni lineari è `LinearMap.finrank_range_add_finrank_ker`, alla riga 173 del file `Mathlib/LinearAlgebra/FiniteDimensional/Lemmas.lean`. Il file inizia con queste righe.

```text
/-
Copyright (c) 2019 Chris Hughes. All rights reserved.
Released under Apache 2.0 license as described in the file LICENSE.
Authors: Chris Hughes
-/
module

public import Mathlib.LinearAlgebra.Dimension.DivisionRing
public import Mathlib.LinearAlgebra.Dimension.FreeAndStrongRankCondition
public import Mathlib.LinearAlgebra.FiniteDimensional.Basic
public import Mathlib.Tactic.IntervalCases

/-!
# Finite-dimensional vector spaces

This file contains some further development of finite-dimensional vector spaces, their dimensions,
and linear maps on such spaces.

Definitions are in `Mathlib/LinearAlgebra/FiniteDimensional/Defs.lean`
and results that require fewer imports are in `Mathlib/LinearAlgebra/FiniteDimensional/Basic.lean`.
-/

@[expose] public section

assert_not_exists Monoid.exponent Module.IsTorsion
```

Ogni file di Mathlib ha questa forma. Un commento dà il copyright, la licenza e gli autori. La parola `module` dice che il file usa il sistema di moduli di Lean: le sue dichiarazioni sono private a meno che non siano segnate come pubbliche, e `public section` segna tutte le dichiarazioni che seguono. L'attributo `@[expose]` permette anche ad altri file di sviluppare le definizioni. Un `public import` trasmette le dichiarazioni importate a ogni file che importa questo, mentre un `import` semplice le trattiene per questo file. Il commento che inizia con `/-!` documenta il modulo, e le pagine di documentazione sul web sono fatte con questi commenti.

L'ultima riga è un test. Il comando `assert_not_exists` fallisce se le dichiarazioni che nomina sono disponibili. Qui dice che il file non deve dipendere dall'esponente di un monoide né dai moduli di torsione. Una modifica altrove che aggiunge un import di questo tipo fa fallire questa riga, e l'autore della modifica vede che il file è diventato più costoso da importare.

## Il grafo degli import

::: definition def:mlib-import-graph (Grafo degli import) {lean="none: a graph made from the headers of the files, not a declaration"}
Il **grafo degli import** di una libreria è il grafo orientato con un vertice per ogni file e un arco $a \to b$ quando il file $a$ importa il file $b$. Lean rifiuta un import che chiude un ciclo, quindi il grafo non ha cicli. La *profondità* di un file è $0$ se non importa alcun file della libreria, e altrimenti è uno in più della profondità massima dei file che importa.
:::

Gli import dall'esterno della libreria, come i file di Lean stesso, non sono vertici. Un file può usare le dichiarazioni dei file che può raggiungere con un cammino nel grafo. Poiché il grafo non ha cicli, la profondità è ben definita e ha un significato diretto.

::: proposition prop:mlib-depth (La profondità è il cammino più lungo) {lean="none: a fact about finite graphs, used here for files"}
In un grafo orientato finito senza cicli, la profondità di un vertice $a$ è la lunghezza massima di un cammino che parte da $a$. Per ogni arco $a \to b$, la profondità di $a$ è maggiore della profondità di $b$.
:::

::: proof
Un cammino in un grafo senza cicli non visita mai due volte lo stesso vertice, quindi un cammino da $a$ ha meno archi dei vertici del grafo, e un cammino più lungo da $a$ esiste. Sia $\ell(a)$ la sua lunghezza. Usa l'induzione su $\ell(a)$. Se $\ell(a) = 0$, allora $a$ non ha archi uscenti e la sua profondità è $0$. Altrimenti, ogni arco $a \to b$ seguito da un cammino più lungo da $b$ è un cammino da $a$, quindi $\ell(b) + 1 \le \ell(a)$. Un cammino più lungo da $a$ inizia con qualche arco $a \to b$ e poi prosegue con un cammino da $b$, quindi $\ell(a) \le \ell(b) + 1$ per questo $b$. Dunque $\ell(a)$ è il valore massimo di $\ell(b) + 1$ sugli archi $a \to b$, e ogni tale $b$ ha $\ell(b) < \ell(a)$. Per induzione, $\ell(b)$ è la profondità di $b$, quindi $\ell(a)$ è la profondità di $a$ per definizione. La seconda affermazione è la disuguaglianza $\ell(b) + 1 \le \ell(a)$.
:::

La profondità conta per una compilazione. Un file può essere compilato solo dopo tutti i file che importa, quindi con abbastanza core i file di profondità $d$ si compilano contemporaneamente, dopo quelli di profondità minore. La profondità massima è la lunghezza della catena più lunga di file che devono compilarsi uno dopo l'altro.

## Contare il grafo

Il programma `examples/F4/mathlibstats` legge un checkout di Mathlib e calcola il grafo degli import. La sua funzione `Imports` legge l'intestazione di ogni file: salta i commenti e le parole `module`, `public` e `meta`, e si ferma alla prima riga che non è un import.

::: algorithm alg:mlib-count (Profondità nel grafo degli import)
1. Dati i file di una libreria, ciascuno con i suoi import
2. Per ogni file $a$ la cui profondità non è ancora nota, visita $a$
3. Per visitare $a$: segna $a$ come occupato e poni $d \leftarrow 0$
4. | per ogni import $b$ di $a$ che è un file della libreria
5. | | se la profondità di $b$ non è nota e $b$ è occupato, fermati: gli import formano un ciclo
6. | | se la profondità di $b$ non è nota, visita $b$
7. | | poni $d \leftarrow \max(d, \operatorname{depth}(b) + 1)$
8. | poni $\operatorname{depth}(a) \leftarrow d$
:::

Ogni file è visitato una volta e ogni import è esaminato una volta, quindi il tempo è proporzionale al numero di file più il numero di import. In Go:

```go file=examples/F4/mathlibstats/mathlibstats.go region=depth
// Depths gives each file its depth in the import graph: 0 for a file that
// imports no file of the library, and otherwise one more than the largest
// depth of the files that it imports. Imports from outside the library,
// such as Lean itself, do not count.
func Depths(files map[string]*File) (map[string]int, error) {
    depth := map[string]int{}
    busy := map[string]bool{}
    var visit func(m string) (int, error)
    visit = func(m string) (int, error) {
        if d, ok := depth[m]; ok {
            return d, nil
        }
        if busy[m] {
            return 0, fmt.Errorf("import cycle through %s", m)
        }
        busy[m] = true
        d := 0
        for _, im := range files[m].Imports {
            if _, ok := files[im]; !ok {
                continue
            }
            e, err := visit(im)
            if err != nil {
                return 0, err
            }
            d = max(d, e+1)
        }
        depth[m] = d
        return d, nil
    }
    for m := range files {
        if _, err := visit(m); err != nil {
            return nil, err
        }
    }
    return depth, nil
}
```

I test del programma lo verificano su una piccola libreria `tiny` di quattro file con un rombo di import: `Logic.Basic` in basso, `Order.Basic` e `Algebra.Group` sopra di esso, e `Algebra.Order` in cima, che importa entrambi. Le profondità sono 0, 1, 1 e 2. Il file in cima ha profondità 2, non 3, poiché i due cammini condividono il file in basso.

Il test `TestMathlib` esegue lo stesso codice sul checkout del pin. Ha trovato questi conteggi, dove un import conta solo se entrambi i file sono nella libreria:

```text
files 8712, lines 2368060, imports 23893
mean depth 77,7, deepest Mathlib.NumberTheory.ModularForms.DimensionFormulas.LevelOne at 178
depth of Mathlib.LinearAlgebra.FiniteDimensional.Lemmas 85, files it needs 1394
```

Un file ha in media meno di tre import dalla libreria, ma le catene sono lunghe. La @fig:mlib-import-depth mostra quanti file hanno ciascuna profondità. Sotto la profondità 6 ci sono 41 file di `Tactic`, `Lean` e `Util`, in gran parte linter. Alla profondità 6 c'è `Mathlib.Init`, che importa i linter, così che ogni file sopra di esso li abbia. I 193 file che importano solo `Mathlib.Init`, di cui 109 tattiche, producono il picco alla profondità 7. Metà della libreria si trova tra la profondità 54 e la profondità 98.

::: figure fig:mlib-import-depth {fig=f4-mlib-import-depth width=0.9}
Il numero di file di Mathlib a ciascuna profondità del grafo degli import, al pin. La linea tratteggiata è la profondità media, 77,7. La barra colorata contiene il file del teorema rango-nullità, alla profondità 85. Il file più profondo ha profondità 178.
:::

La @fig:mlib-imports-slice mostra i primi due livelli sotto il file del teorema rango-nullità. I quattro import portano ad altri dodici file, dalla dimensione di un modulo su un anello a una tattica che distingue i casi su numeri limitati.

::: figure fig:mlib-imports-slice {fig=f4-mlib-imports-slice width=0.85}
Il file `FiniteDimensional.Lemmas`, i suoi quattro import e i dodici file che questi importano. Il prefisso `Mathlib.LinearAlgebra.` è omesso nei nomi. Sotto questi livelli, il file ha bisogno in tutto di 1394 file.
:::

## Quanto costa un import

Importare un file significa caricare la forma compilata del file e di ciascun file sotto di esso. Un file che importa meno parte più in fretta. Questo file importa il singolo file del teorema:

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

#check LinearMap.finrank_range_add_finrank_ker
```

```text
LinearMap.finrank_range_add_finrank_ker.{u, v, v'} {K : Type u} {V : Type v} [Ring K] [HasRankNullity.{v, u} K]
  [StrongRankCondition K] [AddCommGroup V] [Module K V] {V₂ : Type v'} [AddCommGroup V₂] [Module K V₂]
  [Module.Finite K V] (f : V →ₗ[K] V₂) : Module.finrank K ↥f.range + Module.finrank K ↥f.ker = Module.finrank K V
```

L'enunciato è più generale che in A1. Gli scalari formano un anello `K` con due condizioni sui suoi moduli, e un campo le soddisfa entrambe, quindi copre ogni spazio vettoriale di A1. Sul server di questo libro, sotto un carico elevato da altri processi, questo file ha richiesto da 14 a 17 secondi e 2,2 GB di memoria per il controllo. Lo stesso `#check` dopo `import Mathlib` ha richiesto da 29 a 41 secondi e 6,6 GB.

Un import ristretto ha un rischio: il nome deve essere nei file che importi. Il file `Dimension.RankNullity`, il cui nome sembra giusto, è alla profondità 82 e non importa `FiniteDimensional.Lemmas`:

```text
import Mathlib.LinearAlgebra.Dimension.RankNullity

#check LinearMap.finrank_range_add_finrank_ker
#check Real.pi
```

```text
error: Unknown constant `LinearMap.finrank_range_add_finrank_ker`
error: Unknown identifier `Real.pi`
```

Per i tuoi progetti, `import Mathlib` è la scelta semplice, ed è quella che usa questo libro. Mathlib stesso deve importare in modo ristretto, poiché una modifica a un file comporta una nuova compilazione di ogni file sopra di esso nel grafo. Degli 8712 file, 7933 importano `Mathlib.Order.Basic` direttamente o attraverso altri file, e 1673 importano il file del teorema rango-nullità. Una modifica a `Order.Basic` fa ricompilare quasi tutta la libreria. È per questo che Mathlib ha una cache di file compilati, che `lake exe cache get` scarica, ed è per questo che un revisore chiede informazioni su ogni nuovo import in un file basso.

::: check chk:mlib-imports
1. Da' le profondità dei quattro file di `tiny` se il file `Mathlib.Algebra.Group` importa anche `Mathlib.Order.Basic`.
2. Perché la profondità di un file non si può calcolare se due file si importano a vicenda?
3. Il file `Mathlib.Order.Basic` ha 7933 file sopra di esso. Quali file devono ricompilarsi dopo una modifica a un file che nessun altro file importa?
:::
