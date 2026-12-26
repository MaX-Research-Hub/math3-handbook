---
title: Note
source: content/N9-partial-differential-equations/11-fourier-fundamental/notes.md
source_hash: "cb3594ea"
translator: agent
reviewed_by: ""
---

## Storia

Le formule di Poisson e di Kirchhoff sono più antiche di ogni teoria delle soluzioni fondamentali. La teoria delle distribuzioni di Schwartz diede a questa nozione la forma esatta [@schwartz1950]. Ehrenpreis [@ehrenpreis1954] e Malgrange [@malgrange1956] dimostrarono che ogni operatore a coefficienti costanti ne ha una (@exr:pfs-malgrange1956). Wagner pubblicò la breve dimostrazione del @thm:pfs-malgrange nel 2009 [@wagner2009].

Poco dopo il teorema, Lewy sorprese gli esperti. La sua equazione di ordine $1$ ha coefficienti di grado $1$ e un termine noto regolare, ma non ha soluzioni su nessun aperto [@lewy1957] (@exr:pfs-lewy1957).

Sommerfeld studiò le funzioni di Green dell'equazione di Helmholtz nel 1912 e trovò la condizione all'infinito [@sommerfeld1912]. Klein [@klein1926] e Gordon [@gordon1926] scrissero l'equazione della @prop:pfs-klein-gordon nel 1926, come equazione delle onde per l'elettrone compatibile con la relatività.

## Dove porta

Se i coefficienti sono variabili, si fissano al valore che hanno in un punto, si prende lì la soluzione fondamentale e si corregge l'errore. La parametrice dell'@eq:pfs-parametrix è il primo passo di questo metodo. La dispersione è l'inizio della teoria delle onde non lineari, dove la dispersione di un pacchetto può bilanciare il profilo che diventa sempre più ripido.

## Altri libri

[@evans2010, Sezione 4.3] tratta i metodi integrali, con le equazioni di questo capitolo. [@folland1995, Capitoli 4 e 5] ricava i nuclei del calore e delle onde con le distribuzioni. [@hormander1983, Capitolo VII] espone la teoria generale.

Mathlib contiene la trasformata delle distribuzioni temperate, con `TemperedDistribution.fourier_delta_zero` per $\hat\delta = 1$ e `TemperedDistribution.laplacian_eq_fourierMultiplierCLM` per il simbolo del laplaciano [@mathlib2026]. Il teorema di Malgrange-Ehrenpreis non è in Mathlib.
