---
title: Il programma
source: content/F4-formal-mathematics/09-formalizing-linear-maps/01-fla-plan.md
source_hash: "ebfd44e2"
translator: agent
reviewed_by: ""
---

Una formalizzazione comincia prima della prima riga di Lean. Dobbiamo scegliere la matematica, ordinare i suoi enunciati e decidere che cosa costruire e che cosa prendere dalla libreria. Questa sezione fa queste scelte per il Capitolo 6 di A1.

## Che cos'è una formalizzazione

::: definition def:fla-formalization (Formalizzazione ed enunciato formale) {lean="none: a notion about Lean files, not a Lean object"}
Una **formalizzazione** di un pezzo di matematica è un testo in un linguaggio formale che contiene le sue definizioni, gli enunciati dei suoi risultati e le loro dimostrazioni, e che un verificatore di dimostrazioni accetta. Un **enunciato formale** è l'enunciato di un risultato in quel linguaggio: un termine di tipo `Prop`, che il verificatore può leggere e controllare nei tipi prima che qualcuno lo dimostri.
:::

In questo libro il linguaggio formale è Lean con Mathlib. Una formalizzazione può sbagliare in tre punti. Una definizione può differire dalla definizione del libro. Un enunciato può dire altro rispetto a ciò che dice il libro. Una dimostrazione può fallire. Il verificatore trova il terzo difetto, mai i primi due: controlla che la dimostrazione dimostri l'enunciato, non che l'enunciato sia quello che intendevamo. Perciò una formalizzazione ha bisogno di un lettore umano per le sue definizioni e i suoi enunciati, e del verificatore per le sue dimostrazioni. Per questo motivo il capitolo mostra ogni enunciato formale accanto all'enunciato di A1 che formalizza, con l'etichetta di A1.

## Gli enunciati e il loro ordine

Il Capitolo 6 di A1 ha sette sezioni. Il capitolo formalizza la parte centrale delle prime quattro e della sesta: gli enunciati della tabella qui sotto. La Sezione 6.5 sul cambio di base e la Sezione 6.6 per intero sono esercizi (l'@exr:fla-change-of-basis e l'@exr:fla-section-six). La Sezione 6.7 sulla grafica al computer è esclusa.

| Enunciato di A1 | Che cosa dice | Qui |
| --- | --- | --- |
| La @def:linear-map | un'applicazione che conserva somme e multipli scalari | Sezione 9.2 |
| La @prop:linear-map-rules | $T\mathbf{0} = \mathbf{0}$, $T(-\mathbf{v}) = -T\mathbf{v}$, combinazioni | Sezione 9.2, l'@exr:fla-linear-map-rules |
| La @prop:composition-linear | una composizione di applicazioni lineari è lineare | Sezione 9.2 |
| La @def:kernel, la @def:image | i vettori mandati a zero, i valori | Sezione 9.3 |
| La @prop:kernel-image-subspaces | nucleo e immagine sono sottospazi | Sezione 9.3 |
| La @prop:kernel-injective | iniettiva esattamente quando il nucleo è nullo | Sezione 9.3 |
| Il @thm:matrix-of-map | ogni applicazione lineare da $K^n$ a $K^m$ è una matrice | Sezione 9.4 |
| Il @thm:composition-matrix | la matrice di una composizione è il prodotto | Sezione 9.4 |
| La @def:rank-of-map, la @def:nullity | le dimensioni dell'immagine e del nucleo | Sezione 9.5 |
| Il @thm:rank-nullity-maps | $\dim V = \dim \ker T + \dim \operatorname{im} T$ | Sezione 9.6 |
| Il @cor:dimension-bounds | limiti sulle dimensioni | l'@exr:fla-dimension-bounds |
| Il @cor:injective-iff-surjective | iniettiva vuol dire suriettiva | Sezione 9.7 |
| Il @thm:isomorphic-iff-dimension | isomorfe esattamente quando hanno la stessa dimensione | Sezione 9.7 |

L'ordine deriva dalle dimostrazioni. Un enunciato si può dimostrare solo dopo gli enunciati che la sua dimostrazione usa, quindi tracciamo una freccia da ogni enunciato a quelli usati nella sua dimostrazione. Le frecce formano un grafo orientato senza cicli, e la @fig:fla-opening lo mostra. Ogni ordine che segue le frecce può essere l'ordine del file. Il capitolo prende l'ordine di A1, con una modifica: i corollari della Sezione 6.3 vengono dopo le matrici della Sezione 6.4, perché hanno bisogno del teorema rango-nullità e di nient'altro.

## Che cosa costruiamo e che cosa prendiamo

Il capitolo costruisce la matematica del Capitolo 6 di A1. Sono le definizioni di applicazione lineare, di nucleo e di immagine, la matrice di un'applicazione, e le dimostrazioni di tutti i teoremi della tabella. Prende da Mathlib tutto ciò che A1, Capitoli 4 e 5 danno per scontato: campi, spazi vettoriali, sottospazi, basi e dimensione. Una formalizzazione del Capitolo 5 di A1 è un capitolo a sé, e la Sezione 9.5 dice di più sul perché. Una buona regola è: costruisci ciò che vuoi capire e prendi ciò che vuoi usare.

Perciò il file comincia con le ipotesi di Mathlib per gli spazi vettoriali. Uno spazio vettoriale su un campo `K` è un tipo `V` con la classe `AddCommGroup V` per l'addizione e la classe `Module K V` per la moltiplicazione scalare. Il Capitolo 4 ha spiegato questo modo di enunciare le ipotesi con le classi.

```lean
variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]
```

## Prima gli enunciati

Un buon modo di cominciare è scrivere per primi tutti gli enunciati formali del file, ciascuno con la dimostrazione `sorry`. Lean controlla allora che ogni enunciato sia un termine corretto di tipo `Prop`, con nomi noti e tipi coerenti, e avverte per ogni `sorry`. Ecco il teorema rango-nullità in questa forma, con i nomi di Mathlib per il nucleo, l'immagine e la dimensione.

```text
open Module

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  sorry
```

```text
warning: declaration uses `sorry`
```

Un avvertimento su `sorry` a questo punto è una buona notizia: l'enunciato ha senso. Quando tutti gli enunciati del file producono solo questo avvertimento, il programma è completo, e le dimostrazioni possono arrivare in qualsiasi ordine che segua le frecce.

::: pitfall pit:fla-missing-hypothesis (Un'ipotesi che il libro enuncia una volta sola)
A1 dice all'inizio della Sezione 6.3 che $V$ ha dimensione finita, poi non lo ripete. Un enunciato formale deve portarla con sé. Senza `[FiniteDimensional K V]` l'enunciato qui sopra è falso, e nessuna dimostrazione può esistere. In Mathlib `Module.finrank K V` è $0$ quando `V` ha dimensione infinita, per il lemma `Module.finrank_of_not_finite`. Prendi per `V` il prodotto `K × (ℕ → K)` e per `T` la proiezione sul secondo fattore. Il suo nucleo `K × {0}` ha `finrank` $1$, la sua immagine `ℕ → K` ha `finrank` $0$, e `V` ha `finrank` $0$. L'enunciato direbbe $0 = 1 + 0$.
:::

La fase del `sorry` trova un difetto del genere solo se leggiamo ogni enunciato confrontandolo con il libro. Il verificatore accetta l'enunciato falso con `sorry` così come quello vero.

## La struttura del file

La libreria math3-lean, descritta dal Capitolo 11, ha un file Lean per ogni capitolo del libro. Il file del Capitolo 6 di A1 è `Math3/A1/Ch06LinearMaps.lean`. Il nostro file ne segue la struttura: un commento d'intestazione che elenca le definizioni principali, un namespace per tutti i nomi e un'intestazione per ogni sezione del capitolo.

```lean
/-!
# Linear maps

The definitions and theorems of A1, Chapter 6, built on the vector spaces of Mathlib.
-/

open Module

namespace F4

/-! ### Linear maps (Section 9.2) -/

/-! ### Kernel and image (Section 9.3) -/

/-! ### Matrices (Section 9.4) -/

/-! ### The rank-nullity theorem (Section 9.6) -/

/-! ### Corollaries (Section 9.7) -/

end F4
```

I commenti `/-! ... -/` sono documentazione del modulo, e gli strumenti di documentazione di Lean li mostrano come intestazioni. Ogni definizione e ogni teorema ha il proprio commento `/-- ... -/` che riporta in parole l'enunciato di A1. In math3-lean ciascuno porta anche l'etichetta del libro, come spiega il Capitolo 11. Ogni sezione di questo capitolo mostra la sua parte del file. Ogni parte compila anche da sé, con `import Mathlib` in cima, e per questo ripete la riga `variable`.

::: check chk:fla-plan
1. Quali difetti di una formalizzazione il verificatore può trovare, e quali no?
2. A1 dimostra il @cor:injective-iff-surjective a partire dal @thm:rank-nullity-maps e la @prop:kernel-injective. Quali frecce ne derivano nella @fig:fla-opening?
3. Perché l'enunciato del teorema rango-nullità ha bisogno di `[FiniteDimensional K V]`, ma non di `[FiniteDimensional K W]`?
:::
