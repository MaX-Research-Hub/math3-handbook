---
title: Note
source: content/G12-lie-groups/02-exponential-map/notes.md
source_hash: "393355af"
translator: agent
reviewed_by: ""
---

## Storia

La storia della formula è raccontata in [@achillesbonfiglioli2012]. Nel 1890 Schur aveva una serie convergente per il prodotto, con termini trovati per ricorsione. Campbell [@campbell1897], Baker [@baker1905] e Hausdorff (1906) dimostrarono, in modo sempre più completo, che $\log(e^x e^y)$ è una somma di parentesi. La serie esplicita @eq:gexp-dynkin è di Dynkin, del 1947 [@dynkin1947b]. Goldberg trovò il coefficiente di ogni parola [@goldberg1956]. Il suo risultato è l'@exr:gexp-goldberg.

Il quinto problema di Hilbert viene dalla sua conferenza del 1900 [@hilbert1902b]. Von Neumann dimostrò nel 1929 che un gruppo chiuso di matrici è un gruppo di Lie [@vonneumann1929], e nel 1933 risolse il problema per i gruppi compatti [@vonneumann1933]. Nel 1952 Gleason [@gleason1952] e Montgomery e Zippin [@montgomeryzippin1952] lo risolsero per tutti i gruppi localmente euclidei. L'articolo di Gleason riguarda i gruppi senza sottogruppi piccoli. Yamabe completò il teorema per i gruppi localmente compatti nel 1953 [@yamabe1953].

Il ragionamento con i commutatori dell'@exr:gexp-zassenhaus risale a un articolo di Zassenhaus sui gruppi discreti di matrici [@zassenhaus1938].

## Dove porta

Il Capitolo 3 usa le coordinate di questo capitolo per dimostrare che un sottogruppo chiuso è un gruppo di Lie. Il Capitolo 4 trasforma un omomorfismo di algebre di Lie in un omomorfismo di gruppi, e lì il @cor:gexp-local-group è la parte locale. Il Capitolo 6 usa il @thm:gexp-continuous-smooth per le rappresentazioni. Il Capitolo 11 usa la @prop:gexp-nilpotent per i gruppi la cui applicazione esponenziale è un diffeomorfismo.

## Altri libri

[@hall2015, Capitolo 5] dimostra la formula per i gruppi di matrici, prima nella forma integrale. [@duistermaatkolk2000, Capitolo 1] tratta la derivata di $\exp$ e il prodotto in coordinate logaritmiche per tutti i gruppi di Lie. [@knapp2023, Appendice B] la usa per arrivare al terzo teorema di Lie. [@tao2014, Capitoli 2-6] è la fonte per la Sezione 2.7, con una dimostrazione completa del teorema di Gleason e Yamabe. In Mathlib [@mathlib2026] l'esponenziale di un'algebra normata è `NormedSpace.exp`, e `NormedSpace.exp_add_of_commute` è il @lem:gexp-commuting per queste algebre.
