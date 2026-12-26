---
title: Note
source: content/N8-fourier-analysis/12-applications-to-differential-equations/notes.md
source_hash: "96961723"
translator: agent
reviewed_by: ""
---

## Storia

D'Alembert trovò la soluzione della corda come due onde nel 1747 [@dalembert1747]. Il libro di Fourier risolse l'equazione del calore su un anello con serie e su una retta con integrali [@fourier1822]. L'@exr:fpde-fourier-line è una delle sue formule. Poisson lavorò sugli stessi integrali e sulla formula di somma [@poisson1823]. Kirchhoff dimostrò la sua formula in una teoria della luce, dove il fronte netto è il principio di Huygens [@kirchhoff1883]. Poisson aveva risolto il problema nello spazio con valori iniziali assegnati molto prima.

Tychonoff dimostrò l'unicità con la maggiorazione $C e^{a x^2}$ e diede un esempio senza unicità nel 1935 [@tychonoff1935b]. Schrödinger scrisse l'equazione con il tempo nella quarta parte del suo lavoro del 1926 [@schrodinger1926].

## Dove porta

Questo è l'ultimo capitolo del volume. Segue N9, *Equazioni alle derivate parziali*, che dimostra quello che qui è solo enunciato: l'esempio di Tychonoff, la formula di Kirchhoff e la velocità finita in ogni dimensione. N9 tratta anche i domini con un bordo, dove la trasformata su $\mathbb{R}^n$ non si può usare direttamente. N11, *Equazioni ellittiche*, studia equazioni ellittiche a coefficienti variabili. N12, *Teoria spettrale*, tratta $\Delta$ e $i\Delta$ come operatori non limitati. N13, *Analisi armonica*, si chiede quali moltiplicatori agiscano su $L^p$ per $p \ne 2$. N23, *Funzioni speciali, asintotica e approssimazione*, tratta funzioni speciali come le funzioni di Bessel, e N24, *Equazioni integrali*, studia equazioni integrali come l'@ex:fpde-integral-equation. La funzione theta del Capitolo 7 e la trasformata su gruppi finiti portano alla teoria dei numeri in T3, *Teoria analitica dei numeri*, e C6, *Elaborazione dei segnali*, usa gli stessi moltiplicatori come filtri di segnali.

## Altri libri

[@evans2010, Capitolo 2] tratta le equazioni del calore e delle onde con i loro nuclei, e la Sezione 4.3 con la trasformata. [@folland1999, Capitolo 8] applica la trasformata alle stesse equazioni. [@steinshakarchi2003a, Capitoli 5 e 6] lo fa per funzioni a decadimento moderato, con onde in tre dimensioni. [@hormander1983] tratta la trasformata delle distribuzioni temperate e il suo uso per le equazioni differenziali.

Mathlib contiene gli operatori della @def:fpde-multiplier come `SchwartzMap.fourierMultiplierCLM` e `TemperedDistribution.fourierMultiplierCLM` [@mathlib2026]. La prima parte della @prop:fpde-laplacian-multiplier è `TemperedDistribution.laplacian_eq_fourierMultiplierCLM`. Il predicato `TemperedDistribution.MemSobolev` e l'operatore `TemperedDistribution.besselPotential` danno gli spazi del @thm:fpde-elliptic. Non vi abbiamo trovato nessun teorema sull'equazione del calore, delle onde o di Schrödinger.
