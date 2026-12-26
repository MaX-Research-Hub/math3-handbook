---
title: Note
source: content/N10-dynamical-systems/11-ergodic-basics/notes.md
source_hash: "862c081e"
translator: agent
reviewed_by: ""
---

## Storia

La memoria di Poincaré sul problema dei tre corpi [@poincare1890] dimostrò che quasi ogni stato di un sistema che conserva il volume ritorna vicino a se stesso: è il primo teorema di ricorrenza. Bohl [@bohl1909], Sierpiński [@sierpinski1910] e Weyl dimostrarono, intorno al 1910 e ognuno per conto suo, che $n\alpha$ è equidistribuita modulo $1$. L'articolo di Weyl [@weyl1916] definì l'equidistribuzione, dimostrò il criterio con somme esponenziali e trattò i polinomi. Il libro di Birkhoff [@birkhoff1927] tratta gli insiemi minimali e i moti ricorrenti, che Birkhoff aveva introdotto nel 1912, e il teorema di ricorrenza della @sec:erg-recurrence.

Von Neumann dimostrò il teorema ergodico in media [@vonneumann1932a] con la teoria spettrale degli operatori unitari. Birkhoff dimostrò il teorema puntuale [@birkhoff1931] poche settimane dopo, ma il suo articolo uscì per primo. Krylov e Bogolyubov [@krylov1937] costruirono misure invarianti di un'applicazione continua come limiti di medie temporali. La rassegna di Oxtoby [@oxtoby1952] studiò le applicazioni unicamente ergodiche e dimostrò l'equivalenza con la convergenza uniforme del @thm:erg-unique-uniform. Benford [@benford1938] contò le prime cifre in venti tabelle, dalle superfici dei bacini dei fiumi ai numeri civici. Kac [@kac1947] dimostrò il suo lemma sui tempi medi di ritorno.

## Dove porta

Il Capitolo 12 studia le applicazioni che conservano l'area, per le quali l'integrale dell'area è invariante e vale la ricorrenza di Poincaré. I teoremi ergodici con le relative dimostrazioni, il mescolamento e l'entropia delle misure sono l'argomento di P3 e N16. L'applicazione di Gauss porta alla teoria metrica delle frazioni continue in T1.

## Altri libri

[@walters1982] è il primo libro di riferimento; il suo Capitolo 6 tratta le misure invarianti delle applicazioni continue, l'unica ergodicità e la minimalità. [@einsiedler2011] dimostra i teoremi ergodici e studia l'applicazione di Gauss e l'equidistribuzione con attenzione alla teoria dei numeri. [@kuipers1974] è il riferimento sull'equidistribuzione e sulla discrepanza. [@katok1995, Capitoli 4 e 11] tratta la ricorrenza, l'equidistribuzione e gli omeomorfismi della circonferenza.

In Mathlib [@mathlib2026], `birkhoffSum` e `birkhoffAverage` sono la @def:erg-birkhoff-average, e `tendsto_birkhoffAverage_apply_sub_birkhoffAverage` è la stima dell'@eq:erg-shift alla base del @thm:erg-unique-uniform. `AddAction.IsMinimal` è la @def:erg-minimal-set per l'azione di $\mathbb{Z}$. Per la sezione di collegamento ci sono `MeasureTheory.MeasurePreserving`, `Ergodic`, `AddCircle.ergodic_add_left` per le rotazioni, e la ricorrenza di Poincaré come `MeasureTheory.MeasurePreserving.exists_mem_iterate_mem` e `MeasureTheory.Conservative.ae_mem_imp_frequently_image_mem`. Il @thm:erg-weyl e il @thm:erg-krylov-bogolyubov non sono ancora in Mathlib.
