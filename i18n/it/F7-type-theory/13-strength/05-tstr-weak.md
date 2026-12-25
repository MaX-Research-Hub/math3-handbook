---
title: "Teorie dei tipi più deboli"
source: content/F7-type-theory/13-strength/05-tstr-weak.md
source_hash: "7f42b58a"
translator: agent
reviewed_by: ""
---

Sotto Lean nella scala della @fig:tstr-opening si trovano teorie dei tipi con meno universi, senza `Prop` impredicativo, o senza universo. Questa sezione ne colloca alcune ed espone l'interpretazione di Aczel di una teoria degli insiemi in una teoria dei tipi.

## Teoria dei tipi senza universi

La teoria dei tipi di Martin-Löf ha tipi Π, tipi Σ, somme, tipi identità, i numeri naturali, il tipo unità e il tipo vuoto [@martinlof1984]. L'aritmetica di Heyting, la forma intuizionistica dell'aritmetica di Peano, vi si interpreta leggendo le proposizioni come tipi, tranne il quarto assioma di Peano. La lettura prende $\forall$ come Π, $\exists$ come Σ, $\vee$ come una somma e $=$ come un tipo identità. Un assioma di induzione diventa il ricursore di `Nat` con una famiglia di tipi come motivo. Smith dimostrò che la teoria senza universi non dimostra il quarto assioma $\neg(0 = n + 1)$ [@smith1988]. Con un universo $U$, la ricorsione su $n$ definisce una famiglia di tipi in $U$ che è il tipo unità in $0$ e $\bot$ in $n + 1$. Una dimostrazione di $0 = n + 1$ porta allora l'elemento del tipo unità in $\bot$. Quindi l'interpretazione richiede un universo, oppure il quarto assioma come nuova regola.

Un universo aggiunge altra forza. I tipi W su $U$ danno alberi ben fondati con rami indicizzati da un tipo piccolo qualsiasi. Con $U$ e i tipi W, la teoria dimostra la coerenza di un sottosistema classico forte dell'aritmetica del secondo ordine, quello con la comprensione $\Delta^1_2$ e la *bar induction* [@griffor1994]. Tutte queste teorie sono predicative: nessun tipo quantifica su un universo che lo contiene. F13 le misura con gli ordinali. Lean ha `Prop` impredicativo, e il Sistema F mostrava già quanto questo sia forte (@thm:girsn-unprovable).

## Gli insiemi di Aczel

Aczel interpretò una teoria costruttiva degli insiemi nella teoria dei tipi di Martin-Löf con un universo $U$ e tipi W [@aczel1978]. Un insieme è un albero ben fondato: un tipo $A$ in $U$ dei rami, e per ogni ramo un insieme sotto di lui. Il tipo degli insiemi è il tipo W della @def:indt-w-type
$$ V = \mathrm{W}_{A : U}\,A , \qquad \mathrm{sup}\,A\,f : V \quad \text{per } A : U \text{ e } f : A \to V . $$ {#eq:tstr-aczel-v}
L'uguaglianza degli insiemi si definisce per ricorsione su entrambi gli alberi. Due insiemi $\mathrm{sup}\,A\,f$ e $\mathrm{sup}\,B\,g$ sono uguali quando ogni $f\,a$ è uguale a qualche $g\,b$, e ogni $g\,b$ a qualche $f\,a$. L'appartenenza è $x \in \mathrm{sup}\,B\,g$ quando $x$ è uguale a qualche $g\,b$. La @fig:tstr-aczel mostra tre insiemi.

::: figure fig:tstr-aczel {fig=f7-tstr-aczel width=1.0}
Insiemi come alberi ben fondati nell'interpretazione di Aczel. L'insieme vuoto è $\mathrm{sup}\,\bot\,f$, una radice senza rami. L'insieme $\{\emptyset\}$ ha un ramo, indicizzato dal tipo unità, verso l'insieme vuoto. L'insieme $\{\emptyset, \{\emptyset\}\}$ ha due rami, indicizzati da `Bool`. L'ordine dei rami non conta, e un ramo ripetuto dà un insieme uguale.
:::

::: theorem thm:tstr-aczel (L'interpretazione di Aczel) {lean="none: the constructive set theory CZF and its interpretation in type theory are not defined in Lean"}
Con queste definizioni di uguaglianza e appartenenza, ogni assioma della teoria costruttiva degli insiemi CZF vale in $V$. Quindi CZF è coerente rispetto alla teoria dei tipi di Martin-Löf con un universo e tipi W.
:::

Enunciamo il teorema senza dimostrarlo. CZF è una teoria degli insiemi su logica intuizionistica. Non ha l'assioma dell'insieme delle parti, e il suo assioma di separazione vale solo per formule i cui quantificatori sono limitati da insiemi. La codifica di Werner nel @thm:tstr-werner è lo stesso albero con `Type` al posto di $U$. `Prop` impredicativo dà allora l'insieme delle parti, e il terzo escluso con TTDA e TTCA dà il resto di ZFC.

::: check chk:tstr-weak
1. Nell'@eq:tstr-aczel-v, perché $A$ deve stare in $U$ e non essere un tipo qualsiasi?
2. Perché $\mathrm{sup}\,\bot\,f$ è uguale a $\mathrm{sup}\,\bot\,g$ per due funzioni qualsiasi $f, g : \bot \to V$?
:::
