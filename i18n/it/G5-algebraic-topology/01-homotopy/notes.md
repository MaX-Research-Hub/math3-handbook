---
title: Note
source: content/G5-algebraic-topology/01-homotopy/notes.md
source_hash: "91ed6643"
translator: agent
reviewed_by: ""
---

## Storia

L'*Analysis situs* di Poincaré del 1895 [@poincare1895] diede avvio alla topologia algebrica, con i numeri di Betti e il gruppo fondamentale del Capitolo 2, che vengono dalle deformazioni di curve chiuse. L'articolo di Brouwer del 1911 sulle applicazioni tra varietà [@brouwer1911] usò in modo sistematico famiglie continue di applicazioni. Definì il grado di un'applicazione, mostrò che non cambia in una famiglia di questo tipo e dimostrò il teorema del punto fisso per la palla con questo metodo.

Hurewicz definì i gruppi di omotopia in tutte le dimensioni nel 1935 [@hurewicz1935]. Il libro di Hatcher [@hatcher2002, Capitolo 0] dà la forma del @thm:htpy-collapse e della @prop:htpy-hep-retract che questo capitolo utilizza.

Stong mostrò nel 1966 che uno spazio $T_0$ finito è un ordine parziale e che la rimozione di quelli che ora si chiamano punti di battuta determina il tipo omotopico [@stong1966]. Il suo articolo dimostra il @thm:htpy-stong. Nello stesso anno McCord dimostrò che ogni complesso simpliciale finito ha un modello finito, lo spazio delle sue facce, con un'equivalenza debole di omotopia dal complesso a esso [@mccord1966]. Così gli spazi finiti, per quanto piccoli, portano l'omologia di tutti i poliedri finiti. Il libro di Barmak [@barmak2011] tratta tutti e due i risultati e la teoria successiva, che studia anche quando uno spazio finito è equivalente a uno più piccolo con una forma più debole di rimozione.

## Dove porta

Il Capitolo 2 costruisce il gruppo fondamentale, il primo invariante del tipo omotopico, e mostra che la circonferenza non è contraibile. Questo risolve due affermazioni aperte di questo capitolo: che $S^1$ non è un retratto di $D^2$ e che le lettere del tipo della circonferenza non sono contraibili. Il Capitolo 3 ritorna ai grafi: la @prop:htpy-graph-wedge diventa il calcolo dei loro gruppi fondamentali, e si mostra che la figura a otto non ha il tipo omotopico della circonferenza. Il Capitolo 5 costruisce i complessi CW e dimostra che le coppie CW hanno la proprietà di estensione dell'omotopia. La Sezione 7.5 calcola l'omologia della circonferenza a quattro punti, e il teorema di McCord dell'@exr:htpy-mccord collega gli spazi finiti della @sec:htpy-finite ai complessi simpliciali del Capitolo 6.

In Mathlib [@mathlib2026], un'omotopia tra applicazioni è `ContinuousMap.Homotopy`, e applicazioni omotope sono `ContinuousMap.Homotopic`. Un'omotopia relativa a un insieme è `ContinuousMap.HomotopyRel`, e `ContinuousMap.HomotopicRel.equivalence` è la forma relativa del @thm:htpy-equivalence-relation. Un'equivalenza omotopica è `ContinuousMap.HomotopyEquiv`. Un'applicazione nullomotopa è `ContinuousMap.Nullhomotopic`, e uno spazio contraibile è `ContractibleSpace`, con `contractible_iff_id_nullhomotopic` come l'@exr:htpy-contractible-id. L'omotopia rettilinea della @prop:htpy-convex è `ContinuousMap.Homotopy.affine`, e `Convex.contractibleSpace` e `StarConvex.contractibleSpace` dicono che gli insiemi convessi e stellati sono contraibili. Mathlib non ha retrazioni per deformazione né cilindri di applicazione per gli spazi. Gli spazi finiti sono `AlexandrovDiscrete`, con il loro ordine in `Specialization`, ma i punti di battuta e i nuclei non sono in Mathlib.

## Altri libri

Hatcher [@hatcher2002, Capitolo 0] tratta gli stessi argomenti delle Sezioni 1.2-1.6, con i complessi di celle fin dall'inizio e le dimostrazioni complete della @prop:htpy-hep-retract e della @prop:htpy-retract-converse. Munkres [@munkres2000, Capitolo 9] definisce l'omotopia e l'omotopia rettilinea e prosegue con il gruppo fondamentale. Barmak [@barmak2011, Capitolo 1] è il libro giusto per approfondire gli spazi finiti, i punti di battuta e i nuclei.
