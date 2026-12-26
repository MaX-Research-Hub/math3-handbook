---
title: Note
source: content/N5-complex-analysis/09-conformal/notes.md
source_hash: "db134629"
translator: agent
reviewed_by: ""
---

## Storia

August Ferdinand Möbius studiò le applicazioni del piano che mandano circonferenze in circonferenze nella sua *Theorie der Kreisverwandtschaft* del 1855 [@mobius1855]. Scoprì che queste applicazioni sono chiuse per composizione e conservano il birapporto di quattro punti. Bernhard Riemann fece delle applicazioni conformi una parte dell'analisi complessa nella sua tesi del 1851 [@riemann1851]. Enunciò che ogni regione semplicemente connessa con più di un punto di bordo è conformemente equivalente al disco, il teorema del Capitolo 10. La sua dimostrazione usò il principio di Dirichlet e in seguito ebbe bisogno di correzioni.

Elwin Bruno Christoffel [@christoffel1867] e Hermann Amandus Schwarz [@schwarz1869] scoprirono le applicazioni di un semipiano sui poligoni più o meno nello stesso periodo. Schwarz dimostrò il lemma del @thm:conf-schwarz-lemma per applicazioni iniettive come passo del suo lavoro sulle applicazioni conformi. Constantin Carathéodory lo enunciò nella forma generale e gli diede il nome [@caratheodory1912]. Georg Pick lo scrisse nella forma invariante del @thm:conf-schwarz-pick [@pick1916].

## Dove porta

Il Capitolo 10 dimostra che ogni regione semplicemente connessa diversa da $\mathbb{C}$ è conformemente equivalente al disco. Il lemma di Schwarz rende l'applicazione unica una volta che $f(a) = 0$ e $f'(a) > 0$, e la dimostrazione dell'esistenza dell'applicazione usa la proprietà estremale del @thm:conf-schwarz-lemma. Il Capitolo 8 dimostra il principio di riflessione, che serve nella traccia della dimostrazione del @thm:conf-schwarz-christoffel, e risolve il problema di Dirichlet sul disco, che il @cor:conf-dirichlet-transfer estende ad altre regioni. Il Capitolo 13 inverte l'integrale dell'@eq:conf-rectangle e ottiene le funzioni ellittiche di Jacobi. G2 tratta il piano iperbolico, con il disco della @def:conf-hyperbolic-distance come uno dei suoi modelli.

## Altri libri

[@ahlfors1979, Capitolo 3] tratta la conformità, le trasformazioni di Möbius, il birapporto, la simmetria e le applicazioni elementari di questo capitolo, e [@ahlfors1979, Capitolo 6] dimostra la formula di Schwarz-Christoffel. [@steinshakarchi2003, Capitolo 8] dimostra il lemma di Schwarz, trova gli automorfismi del disco e del semipiano, e calcola l'applicazione del rettangolo. [@needham2023] mostra con molte figure la geometria delle trasformazioni di Möbius, con i loro tipi e il loro legame con le trasformazioni di Lorentz dell'@exr:conf-lorentz. Il libro di Tobin Driscoll e Lloyd Trefethen [@driscolltrefethen2002] tratta la soluzione numerica del problema dei parametri della @sec:conf-schwarz-christoffel. In Mathlib, la @def:conf-conformal è `ConformalAt`, e il @thm:conf-holomorphic-conformal è `DifferentiableAt.conformalAt`. Il disco è `Complex.UnitDisc` e il semipiano superiore è `UpperHalfPlane`. Il lemma di Schwarz è `Complex.norm_le_norm_of_mapsTo_ball` e `Complex.norm_deriv_le_one_of_mapsTo_ball` [@mathlib2026]. Il birapporto, il @thm:conf-disc-automorphisms, il @thm:conf-schwarz-pick, il @thm:conf-types e il @thm:conf-schwarz-christoffel non sono in Mathlib in queste forme.
