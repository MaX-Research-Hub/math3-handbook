---
title: Note
source: content/A8-representations-of-finite-groups/01-representations-modules/notes.md
source_hash: "39addfc9"
translator: agent
reviewed_by: ""
---

## Storia

Le rappresentazioni ebbero origine da un determinante. Dedekind prese la matrice della rappresentazione regolare, con una variabile $x_g$ per ogni elemento, e studiò come si scompone il suo determinante. Ne parlò a Frobenius in lettere del 1896 [@hawkins1971]. Guidato da questo determinante, Frobenius definì nello stesso anno i caratteri di un gruppo finito, a partire dalle costanti dei prodotti delle sue classi, e dimostrò la loro ortogonalità [@frobenius1896b]. Un secondo articolo del 1896 legò i caratteri ai fattori del determinante. Solo nell'anno successivo descrisse i caratteri come tracce di rappresentazioni matriciali. Il libro di Burnside del 1897 [@burnside1897] presentava la teoria dei gruppi finiti prima dei caratteri. La sua seconda edizione del 1911 [@burnside1911] aggiunse rappresentazioni e caratteri, e li usò per dimostrare risultati sui gruppi stessi. Schur ricostruì la teoria nel 1905 a partire dal suo lemma [@schur1905], come nell'@exr:rgal-schur1905. Noether trasformò le rappresentazioni in moduli sull'algebra di gruppo nel 1929 [@noether1929], il che è il @thm:rgal-modules.

## Dove porta questo capitolo

Il Capitolo 2 dimostra il teorema di Maschke: su $\mathbb{C}$, e su ogni campo la cui caratteristica non divide $|G|$, ogni sottorappresentazione ha un complemento invariante, quindi ogni rappresentazione è somma di rappresentazioni irriducibili. L'esempio dello scorrimento della @sec:rgal-small mostra perché la condizione sulla caratteristica è necessaria. Il Capitolo 3 trasforma le tracce della @sec:rgal-opening in caratteri e dimostra che esse decidono l'equivalenza su $\mathbb{C}$. Il suo primo strumento è la media di Schur dell'@exr:rgal-schur1905.

In Mathlib [@mathlib2026], una rappresentazione è `Representation k G V`, un omomorfismo di monoidi `G →* (V →ₗ[k] V)`. Le applicazioni equivarianti sono `Representation.IntertwiningMap`. Il dizionario del @thm:rgal-modules è `Representation.asModule` con `Representation.ofModule`, e l'irriducibilità è `Representation.IsIrreducible`, con `Representation.irreducible_iff_isSimpleModule_asModule`. Il @thm:rgal-abelian-degree-one è `Representation.IsIrreducible.finrank_eq_one_of_isMulCommutative`. La rappresentazione di permutazione è `Representation.ofMulAction`, la duale è `Representation.dual`, il prodotto tensoriale è `Representation.tprod` e gli invarianti sono `Representation.invariants`. Per il @thm:rgal-hom-invariants Mathlib ha `Representation.linHom` e `Representation.invariantsEquivIntertwiningMap`. La @prop:rgal-linear-abelianization non è ancora in Mathlib in questa forma.

## Altri libri

[@serre1977, Capitolo 1] tratta rappresentazioni, sottorappresentazioni, rappresentazioni irriducibili e prodotti tensoriali in poche pagine, e la Sezione 6.1 dello stesso libro tratta le rappresentazioni come moduli. [@fultonharris1991, Lezione 1] inizia dalle stesse definizioni e trova le rappresentazioni dei gruppi abeliani e di $S_3$, come nella @sec:rgal-small. [@jamesliebeck2001, Capitoli 3-9] procede lentamente dalle rappresentazioni di gruppo ai moduli $FG$, alle algebre di gruppo, agli omomorfismi, al teorema di Maschke e al lemma di Schur, con molti esempi svolti.
