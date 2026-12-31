---
title: Note
source: content/P1-probability/06-continuous-distributions/notes.md
source_hash: "c10cdaaf"
translator: agent
reviewed_by: ""
---

## Storia

La curva normale apparve prima come approssimazione. Nel 1733 Abraham de Moivre dimostrò che le probabilità binomiali per molti lanci di una moneta equilibrata sono vicine a una curva della forma $e^{-x^2/2}$. Pubblicò il risultato nelle edizioni successive del suo libro sulle probabilità [@demoivre1756]. Il Capitolo 11 dimostra il suo risultato come caso del teorema del limite centrale. Nel 1809 Carl Friedrich Gauss prese la stessa curva come legge degli errori di misura e ne derivò il metodo dei minimi quadrati per le orbite dei pianeti [@gauss1809]. Stephen Stigler (1986) racconta questa storia in dettaglio [@stigler1986].

Nel 1860 James Clerk Maxwell applicò la legge alle molecole di un gas [@maxwell1860]. L'@exr:cl-maxwell segue il suo ragionamento.

Karl Pearson trovò la legge chi-quadrato nel 1900, come legge della sua misura di adattamento tra valori osservati e attesi [@pearson1900]. Nel 1908 William Gosset, che scriveva con il nome di Student, trovò la legge della statistica t per campioni piccoli [@student1908]. La legge di Cauchy è più antica del suo nome. Stephen Stigler (1974) mostra che Siméon Denis Poisson la incontrò nel 1824 [@stigler1974]. Augustin Cauchy la studiò nel 1853, come mostra lo stesso articolo [@stigler1974].

Per la simulazione, George Box e Mervin Muller (1958) diedero la trasformazione che converte due numeri uniformi in due numeri normali [@box1958]. Luc Devroye (1986) scrisse l'opera di riferimento sui metodi per campionare da leggi date [@devroye1986].

## Dove porta

Il Capitolo 7 dimostra che le somme di variabili esponenziali indipendenti sono gamma, che le somme di variabili normali indipendenti sono normali, e l'@eq:cl-beta-gamma. Il Capitolo 11 dimostra il teorema del limite centrale, che spiega perché la legge normale è ovunque. Il Capitolo 13 dimostra i metodi della @sec:cl-sampling.

## Altri libri

William Feller (1968) tratta l'approssimazione normale e le maggiorazioni della coda normale nel Capitolo VII del suo primo volume [@feller1968]. Geoffrey Grimmett e David Stirzaker (2020) trattano tutte le leggi di questo capitolo, con molti problemi [@grimmett2020]. Joseph Blitzstein e Jessica Hwang (2019) raccontano una storia per ogni legge [@blitzstein2019]. Charles Grinstead e Laurie Snell (1997) simulano le leggi [@grinstead1997].

## Lean

Mathlib definisce ogni legge di questo capitolo come una misura su $\mathbb{R}$. La legge normale è `ProbabilityTheory.gaussianReal μ v`, con densità `gaussianPDFReal μ v`, dove `v` è la varianza (@pit:cl-variance-or-sd). Il teorema `integral_gaussianPDFReal_eq_one` è il @thm:normal-density-integrates (@exr:cl-lean-normal-integrates). Le altre leggi sono `expMeasure r`, `gammaMeasure a r` (tutte e due con il tasso `r`), `betaMeasure α β` e `cauchyMeasure x₀ γ`.
