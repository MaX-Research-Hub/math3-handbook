---
title: "Tipi induttivi e ricursori"
source: content/F7-type-theory/08-inductive-types/index.md
source_hash: "72c14bdd"
translator: agent
reviewed_by: ""
---

In F4 hai incontrato i tipi induttivi di Lean leggendo le loro dichiarazioni: un tipo è dato dai suoi costruttori, e una funzione che parte da esso è data dal suo ricursore. Questo capitolo trasforma quella lettura in regole di formazione, introduzione, eliminazione e calcolo. Il tipo del ricursore si legge dai costruttori, un caso per ogni costruttore e un'ipotesi induttiva per ogni argomento ricorsivo (@fig:indt-opening).

::: figure fig:indt-opening {fig=f7-indt-opening width=1.0}
La dichiarazione degli alberi binari e il tipo del suo ricursore. Ogni costruttore dà un caso del ricursore, e ogni argomento di tipo `Tree α` aggiunge la sua ipotesi induttiva. Il motivo può dipendere dall'albero, quindi lo stesso ricursore definisce funzioni e dimostra teoremi.
:::

Il capitolo parte dal sistema T di Gödel, il cui ricursore è il caso di ℕ. Poi dimostra che il tipo del ricursore generale è corretto e mostra perché un costruttore non può prendere un argomento del nuovo tipo a sinistra di una freccia. Costruisce gli altri tipi a partire dai tipi W di Martin-Löf. Le famiglie con indici danno `Vec α n` e la parità, e le strutture sono tipi induttivi con un solo costruttore. L'ultima sezione segue Lean mentre traduce il pattern matching nel ricursore.

Il pacchetto Go `examples/F7/indt` verifica la positività stretta, scrive il ricursore e le sue regole ι a partire da una dichiarazione, e valuta il sistema T contando i passi. Lean 4.36.0 verifica ogni dichiarazione del capitolo, e i suoi ricursori si confrontano con quelli del programma.

## Obiettivi

Dopo questo capitolo sei in grado di:

- scrivere termini del sistema T, contarne i passi, e dimostrare che sono fortemente normalizzanti;
- leggere una dichiarazione induttiva come regole, e scriverne il ricursore e le sue regole ι;
- usare il ricursore in `Prop` come induzione;
- verificare la positività stretta, e dire perché un costruttore negativo rompe la normalizzazione;
- scrivere ℕ, liste e alberi come tipi W, e dire dove serve l'estensionalità funzionale;
- distinguere indici da parametri, e leggere le strutture come tipi induttivi con un solo costruttore;
- leggere i termini che Lean ottiene dal pattern matching, con `brecOn` o `WellFounded.fix`.

## Prerequisiti

Da F4 servono i tipi induttivi e i loro ricursori in Lean (@sec:typ-inductive, @def:typ-recursor, @thm:typ-nat-rec) e i [[structure-type|tipi struttura]]. Dal Capitolo 2 servono il metodo di Tait (@sec:stlc-tait) e il passo al sistema T (@sec:stlc-expressive). Dal Capitolo 7 servono il tipo di funzione dipendente $(x : A) \to B$ (@def:dept-pi) e il tipo Σ (@def:dept-sigma), da F1 la ricorsione su ℕ, e da F3 le relazioni ben fondate.
