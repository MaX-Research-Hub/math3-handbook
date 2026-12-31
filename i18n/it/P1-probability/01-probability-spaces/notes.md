---
title: Note
source: content/P1-probability/01-probability-spaces/notes.md
source_hash: "8719acd8"
translator: agent
reviewed_by: ""
---

## Storia

La probabilità nacque con i giochi d'azzardo e per due secoli visse di spazi campionari finiti e di geometria delle aree. L'ago di Buffon, del 1777, è uno dei primi problemi di probabilità geometrica, in cui la probabilità di un evento è un rapporto tra aree [@buffon1777]. Il classico testo di William Feller (1968) racconta gran parte di questa storia antica con esempi discreti [@feller1968].

Attorno al 1900, problemi con infiniti esiti mostrarono che «equiprobabile» non era una guida sicura. Henri Lebesgue costruì nel 1902 una lunghezza per molti più insiemi degli intervalli, con l'additività numerabile [@lebesgue1902]. Tre anni dopo, Giuseppe Vitali dimostrò che nessuna lunghezza di questo tipo può misurare tutti i sottoinsiemi della retta, con l'insieme della @sec:ps-vitali [@vitali1905].

Andrej Kolmogorov unì i due filoni nel 1933 [@kolmogorov1933]. Il suo breve libro definisce uno spazio di probabilità come uno spazio di misura di massa totale 1, come nella @def:probability-space, e costruisce su questa base la teoria delle variabili aleatorie e delle successioni infinite di prove. Patrick Billingsley (1995) presenta insieme la probabilità e la teoria della misura che le sta sotto [@billingsley1995].

## Altri libri

Charles Grinstead e Laurie Snell (1997) partono dalla simulazione e da modelli finiti, con molti programmi [@grinstead1997]. Joseph Blitzstein e Jessica Hwang (2019) offrono molti problemi svolti e molte storie al livello di questo capitolo [@blitzstein2019]. Geoffrey Grimmett e David Stirzaker (2020) enunciano gli assiomi come qui e li usano in un'ampia gamma di esempi [@grimmett2020]. Per la costruzione della probabilità uniforme su un intervallo, aspetta il corso N6 oppure leggi i primi capitoli di Billingsley (1995) [@billingsley1995].

## Lean

Mathlib segue lo schema di Kolmogorov. Uno spazio di probabilità è un tipo `Ω` con un'istanza `MeasurableSpace Ω`, che è la σ-algebra, e una misura `P : Measure Ω` con `IsProbabilityMeasure P`, che dice che `P univ = 1`. Le regole della @sec:ps-rules sono teoremi come `MeasureTheory.measure_union`, `MeasureTheory.measure_mono` e `MeasureTheory.measure_iUnion_le`, e l'@exr:ps-lean-union-bound usa quest'ultimo. C'è una differenza importante: una misura in Mathlib assegna un valore in $[0, \infty]$ a ogni sottoinsieme, con la sua misura esterna, e l'additività numerabile vale per gli insiemi misurabili.
