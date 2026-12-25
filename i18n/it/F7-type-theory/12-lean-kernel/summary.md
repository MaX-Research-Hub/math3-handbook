---
title: Riepilogo
source: content/F7-type-theory/12-lean-kernel/summary.md
source_hash: "f0a3de96"
translator: agent
reviewed_by: ""
---

- Il kernel di Lean 4 è circa l'uno per cento del codice di Lean, e ogni dichiarazione deve superarlo (@fig:lkern-opening).
- Le espressioni del kernel hanno dodici costruttori, e una dichiarazione non può contenere né metavariabili né variabili libere (@def:lkern-expression, @fig:lkern-expr). L'ambiente contiene otto specie di costanti, e una definizione ha un suggerimento con la sua altezza (@def:lkern-environment).
- La forma normale debole di testa esegue passi β, ζ, ι, di proiezione e δ e aritmetica sui letterali (@def:lkern-whnf). La verifica dell'uguaglianza definizionale ha undici passi (@def:lkern-defeq, @fig:lkern-defeq), tra cui η per strutture e irrilevanza delle dimostrazioni (@prop:lkern-eta-structure, @prop:lkern-proof-irrelevance), ed espande le definizioni per altezza (@fig:lkern-lazy).
- I letterali di `Nat` e `String` rappresentano termini costruiti con i costruttori, e il kernel calcola su di essi in binario (@prop:lkern-nat-literals).
- I quozienti sono quattro costanti con una regola di calcolo, e `Quot.sound` è un assioma senza regola, corretto nel modello insiemistico (@def:lkern-quot, @fig:lkern-quot, @thm:lkern-quot-sound). L'estensionalità funzionale ne segue (@thm:lkern-funext).
- La scelta, `propext` e l'estensionalità funzionale danno il terzo escluso (@thm:lkern-diaconescu, @fig:lkern-diaconescu), e `Classical.em` è questa dimostrazione (@prop:lkern-em-classical).
- `#print axioms` stampa gli assiomi raggiunti con catene di usi (@def:lkern-axiom-dependency, @prop:lkern-print-axioms), e questi bastano per la dichiarazione (@thm:lkern-axiom-closure, @fig:lkern-axioms). I programmi Go leggono l'esportazione (@alg:lkern-export, @fig:lkern-export), calcolano gli stessi elenchi (@alg:lkern-axioms) e verificano un frammento (@alg:lkern-check).
- Resta da fidarsi di: il codice del kernel, `native_decide` con il suo assioma (@prop:lkern-native-decide), `sorryAx`, le vie che aggirano il kernel, il compilatore e l'hardware (@fig:lkern-trust), e la teoria dei tipi (@thm:lkern-carneiro).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathrm{bvar}\,i$ | la variabile legata con indice di de Bruijn $i$ | @sec:lkern-expressions |
| $\mathrm{Sort}\,u$ | il sort di livello $u$ | @sec:lkern-expressions |
| $\mathrm{proj}\,S\,i\,t$ | il campo numero $i$ di $t$, un termine della struttura $S$ | @sec:lkern-expressions |
| $\mathrm{regular}\,h$ | il suggerimento di una definizione di altezza $h$ | @sec:lkern-expressions |
| $t \equiv s$ | $t$ e $s$ sono uguali per definizione | @sec:lkern-checking |
| $\mathrm{Quot}\,r$ | il quoziente di un tipo rispetto alla relazione $r$ | @sec:lkern-quotients |
| $\mathrm{Quot.mk}\,r\,a$ | la classe di $a$ in $\mathrm{Quot}\,r$ | @sec:lkern-quotients |
| $\mathrm{choose}\,h$ | l'elemento che la scelta fornisce per $h : \exists x,\ P\,x$ | @sec:lkern-axioms |
| $D(d)$ | gli assiomi della dichiarazione $d$ | @sec:lkern-print-axioms |
