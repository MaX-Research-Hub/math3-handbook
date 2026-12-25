---
title: Le cartelle
source: content/F4-formal-mathematics/05-mathlib-layout/02-mlib-folders.md
source_hash: "af400ae4"
translator: agent
reviewed_by: ""
---

Ogni file di Mathlib è un modulo, e il nome del modulo è il percorso del file con i punti: il file `Mathlib/LinearAlgebra/Matrix/ToLin.lean` è il modulo `Mathlib.LinearAlgebra.Matrix.ToLin`. I file si trovano in 33 cartelle principali. Questa sezione visita quelle più grandi. Una di quelle piccole si chiama `Basic`, con 52 file. Secondo il suo README, contiene oggetti usati da tutte le aree e che richiedono pochi import. Esempi sono i tipi non vuoti, finiti e numerabili, la logica elementare, e i numeri reali e complessi con la loro algebra e il loro ordine.

## Le cartelle principali

La tabella dà le dodici cartelle principali più grandi per numero di file, con le loro righe. Il programma della Sezione 5.3 le ha contate.

| Cartella | File | Righe | Che cosa contiene |
| ------------------ | -----: | -------: | ------------------------------------------------------------ |
| `Algebra` | 1400 | 337 163 | gruppi, anelli, campi, moduli, algebra ordinata, somme e prodotti |
| `CategoryTheory` | 1140 | 278 033 | categorie, funtori, limiti, categorie abeliane |
| `Analysis` | 817 | 256 242 | spazi normati, derivate, funzioni speciali, spazi con prodotto scalare |
| `RingTheory` | 735 | 193 835 | ideali, polinomi su anelli, localizzazione, anelli noetheriani |
| `Topology` | 707 | 201 318 | spazi topologici, spazi metrici, compattezza, continuità |
| `Data` | 663 | 143 584 | numeri, liste, insiemi finiti, matrici, polinomi |
| `Tactic` | 420 | 84 922 | le tattiche di Mathlib, come `ring`, `linarith` e `positivity` |
| `LinearAlgebra` | 391 | 115 088 | sottospazi generati, basi, dimensione, matrici come applicazioni, autovalori |
| `MeasureTheory` | 342 | 124 287 | misure, l'integrale, spazi $L^p$ |
| `Order` | 335 | 101 344 | ordini parziali, reticoli, filtri |
| `NumberTheory` | 254 | 79 557 | primi, congruenze, funzioni aritmetiche, numeri $p$-adici |
| `Combinatorics` | 192 | 60 298 | grafi, insiemi finiti di insiemi, combinatoria additiva |

`Data` contiene i tipi di base: `Data/Nat` per i numeri naturali, `Data/List` per le liste, `Data/Matrix` per le matrici come array di elementi. La teoria di una struttura vive nella cartella del suo argomento. La definizione di una matrice è in `Data/Matrix`, mentre il suo determinante è in `LinearAlgebra/Matrix/Determinant`. `Tactic` contiene programmi, non teoremi: ogni tattica del Capitolo 7 ha un file lì.

Il contenuto di F1 è distribuito su alcune cartelle. La logica elementare è in `Basic/Logic` e `Logic`, gli insiemi in `Data/Set`, e i sistemi numerici in `Data/Nat`, `Data/Int`, `Data/Rat` e `Basic/Real`. Le biiezioni sono in `Logic/Equiv`, le relazioni e gli ordini in `Order`, i cardinali in `SetTheory/Cardinal`, e le congruenze in `Data/ZMod` e `NumberTheory`. Il contenuto di A1 è principalmente in due posti, come mostra la @fig:mlib-a1-map. L'algebra è in `LinearAlgebra`, e i capitoli con lunghezze e angoli sono in `Analysis/InnerProductSpace`, poiché Mathlib tratta un prodotto scalare come parte dell'analisi. Le matrici come array sono in `Data/Matrix`, e le equazioni differenziali lineari sono in `Analysis/ODE`.

::: figure fig:mlib-a1-map {fig=f4-mlib-a1-map width=0.8}
I capitoli di A1 a sinistra, collegati alle cartelle di Mathlib che contengono il loro contenuto. Sei capitoli usano file di `LinearAlgebra/Matrix`. Il capitolo sui vettori e i capitoli dall'ortogonalità alla SVD rimandano a `Analysis/InnerProductSpace` (righe colorate). Mathlib non ha una cartella per l'analisi delle componenti principali.
:::

## Il modulo di un nome

In Lean, l'ambiente conosce il modulo di ogni dichiarazione. Questa funzione lo richiede:

```lean
open Lean in
/-- The module that declares the constant `n`. -/
def F4.moduleOf (n : Name) : CoreM Name := do
  let env ← getEnv
  let some i := env.getModuleIdxFor? n | throwError "{n} is not imported"
  return env.header.moduleNames[i.toNat]!

#eval F4.moduleOf ``Nat.Prime
#eval F4.moduleOf ``Module.finrank
#eval F4.moduleOf ``LinearMap.ker
#eval F4.moduleOf ``LinearMap.finrank_range_add_finrank_ker
#eval F4.moduleOf ``Real
#eval F4.moduleOf ``Real.pi
#eval F4.moduleOf ``Nat.succ_le_iff
#eval F4.moduleOf ``Function.Injective
```

```text
`Mathlib.Data.Nat.Prime.Defs
`Mathlib.LinearAlgebra.Dimension.Finrank
`Mathlib.Algebra.Module.Submodule.Ker
`Mathlib.LinearAlgebra.FiniteDimensional.Lemmas
`Mathlib.Basic.Real.Basic
`Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic
`Init.Data.Nat.Basic
`Init.Data.Function
```

Il doppio apice inverso in ``` ``Nat.Prime ``` forma un nome e verifica che esista una dichiarazione con quel nome. La risposta mostra tre cose. Primo, il teorema rango-nullità nella forma di A1 è in `FiniteDimensional/Lemmas`, un file di risultati ulteriori, non in un file che si chiami «rango-nullità». Secondo, il tipo `Real` è in `Basic/Real`, ma il numero $\pi$ è definito nella cartella delle funzioni speciali, poiché Mathlib lo definisce a partire dal coseno. Terzo, alcuni nomi provengono da Lean stesso, in moduli che iniziano con `Init`: Lean ha la sua piccola libreria di numeri naturali e funzioni, e Mathlib si basa su di essa.

I nomi dei moduli terminano spesso con `Defs`, `Basic` o `Lemmas`. Un file `Defs` contiene le definizioni con poche lemmi e poche importazioni. Un file `Basic` contiene i primi fatti. Gli altri file della cartella contengono la teoria. Questa suddivisione fa sì che importare le definizioni costi poco, come spiega la Sezione 5.3.

::: check chk:mlib-folders
1. In quale cartella principale ti aspetti la definizione di una funzione continua? della derivata? dei numeri primi?
2. Che cosa fa ```#eval F4.moduleOf ``nat.prime```, con il nome in minuscolo, e a quando fallisce?
3. Perché il determinante di una matrice non è nella cartella `Data/Matrix`?
:::
