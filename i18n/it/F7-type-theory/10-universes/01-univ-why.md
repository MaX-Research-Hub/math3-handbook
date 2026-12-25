---
title: "Perché un tipo di tipi è troppo"
source: content/F7-type-theory/10-universes/01-univ-why.md
source_hash: "1438aaea"
translator: agent
reviewed_by: ""
---

Una teoria dei tipi ha bisogno di tipi di tipi. Il tipo dell'identità su ogni tipo, $\Pi A{:}*.\,A \to A$, quantifica sui tipi, quindi ha bisogno di un nome $*$ per la collezione dei tipi. `List` prende un tipo e dà un tipo, quindi è un termine di un tipo $* \to *$. Questa sezione chiede dove vive $*$ stessa e perché la prima risposta non funziona.

## Un tipo per ogni tipo

Nel λ-cubo del Capitolo 7 la risposta è un secondo sort: $* : \square$, e $\square$ non ha tipo (@def:dept-pts). Il calcolo delle costruzioni può formare $* \to *$, di sort $\square$, ma non può quantificare sui generi, poiché $\Pi K{:}\square.\,K$ richiede un assioma per $\square$. Il modo più breve per rimuovere questo limite è un solo sort con l'assioma $* : *$. Allora ogni tipo, ogni genere e il sort stesso sono termini di un unico universo, e ogni quantificatore è consentito.

La prima teoria dei tipi di Martin-Löf, del 1971, prese questa strada, con un universo $V$ e la regola $V \in V$ [@martinlof1971]. La regola è naturale: l'universo contiene ogni tipo, quindi dovrebbe contenere sé stesso. È anche il passo della teoria ingenua degli insiemi quando formava l'insieme di tutti gli insiemi.

## La lezione dei paradossi

Russell pensò all'insieme di tutti gli insiemi che non sono elementi di sé stessi. Se è un elemento di sé stesso, non lo è, e se non lo è, lo è. La sua soluzione fu una gerarchia: gli individui hanno tipo 0, le classi di individui hanno tipo 1, le classi di queste hanno tipo 2, e una classe può contenere solo cose di tipo inferiore [@russell1908]. La domanda «$x$ è un elemento di $x$?» allora non ha senso, poiché i due membri di $\in$ devono differire di tipo.

Girard dimostrò nel 1972 che $* : *$ è incoerente nello stesso modo, con una versione, nella teoria dei tipi, del paradosso di Burali-Forti sull'ordine di tutti gli ordinali [@girard1972]. Esiste un termine chiuso del tipo $\Pi q{:}*.\,q$, quindi ogni tipo ha un termine e ogni proposizione ha una dimostrazione. La @sec:univ-girard-paradox dà la dimostrazione nella forma breve di Hurkens.

## Il piano di Lean

Lean segue Russell. Ha una torre di universi, `Sort 0`, `Sort 1`, `Sort 2` e così via, con `Sort u : Sort (u + 1)` (@def:typ-universe). `Sort 0` è `Prop` e `Sort (u + 1)` è `Type u`. Nessun universo è un termine di sé stesso, quindi il paradosso non ha un punto di partenza. Un tipo che quantifica su `Type u` vive in `Type (u + 1)`, e la stessa regola fa salire ogni quantificatore di un livello.

La torre solleva quattro domande. Un tipo in `Type` appartiene anche a `Type 1` (@sec:univ-hierarchy)? Come fa una definizione a valere per tutti i livelli insieme (@sec:univ-levels)? Un quantificatore su `Prop` deve salire di livello (@sec:univ-prop)? Quali dimostrazioni si possono smontare per ricavarne dati (@sec:univ-irrelevance)?

::: check chk:univ-why
1. Nel calcolo delle costruzioni, quali tra $* \to *$, $\square \to *$ e $\Pi A{:}*.\,A$ hanno un tipo?
2. In quale universo di Lean sta `Type → Type`?
:::
