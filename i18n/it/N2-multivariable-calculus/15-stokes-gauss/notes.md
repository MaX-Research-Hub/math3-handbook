---
title: Note
source: content/N2-multivariable-calculus/15-stokes-gauss/notes.md
source_hash: "1e003ee6"
translator: agent
reviewed_by: ""
---

## Storia

Gauss usò casi particolari del teorema della divergenza nel 1813, nel suo lavoro sull'attrazione di un ellissoide pieno [@gauss1813]. Trasformò integrali sul solido in integrali sulla sua superficie di bordo, una coordinata alla volta, come nella dimostrazione del @thm:gauss-elementary. Ostrogradskij presentò il teorema per un solido generale all'Accademia di Parigi nel 1826 e nel 1827. Ne lesse una dimostrazione all'Accademia di San Pietroburgo nel 1828, in una nota sulla teoria del calore [@ostrogradsky1831]. Nei libri russi il teorema porta ancora il suo nome. Nello stesso anno Green dimostrò le identità dell'@exr:sg-green-identities per la sua teoria dei potenziali elettrici [@green1828].

Il teorema di Stokes ha una storia diversa. William Thomson lo enunciò in una lettera a Stokes del 2 luglio 1850. Stokes lo propose come domanda 8 dell'esame per lo Smith's Prize a Cambridge nel febbraio 1854, senza una dimostrazione [@stokes1905]. La prima dimostrazione pubblicata si trova in un saggio di Hankel del 1861 sul moto dei fluidi, che vinse un premio, per una superficie che è il grafico di una funzione [@hankel1861]: è la via dell'@exr:sg-stokes-graph. Maxwell enunciò il teorema nel suo trattato del 1873 con un riferimento all'esame, e il nome di Stokes rimase associato al teorema [@maxwell1873]. Katz racconta questa storia in dettaglio [@katz1979].

Maxwell diede anche al rotore il suo nome; per la divergenza usò la convergenza, il suo opposto [@maxwell1873]. La notazione con $\nabla$, il punto e il prodotto vettoriale arrivò dopo, dall'analisi vettoriale di Gibbs e Heaviside, che Crowe descrive [@crowe1967].

## Dove porta

Il Capitolo 16 scrive i teoremi di Green, Stokes e Gauss, e il teorema del gradiente, come un'unica formula $\int_{\partial M} \omega = \int_M d\omega$ per forme differenziali. Le identità $\operatorname{curl} \nabla f = \mathbf{0}$ e $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ diventano un'unica identità, $d(d\omega) = 0$. Il volume G4, *Varietà*, dimostra la formula generale, e la sua coomologia di de Rham misura i buchi che impediscono ai campi a rotore nullo di essere gradienti. In fisica le quattro equazioni di Maxwell mettono in relazione il rotore e la divergenza dei campi elettrico e magnetico, e la legge di Gauss è una di queste. L'equazione del calore e l'equazione di Laplace sono il punto di partenza della teoria delle equazioni alle derivate parziali.

## Altri libri

[@spivak1965, Capitolo 5] dimostra il teorema di Stokes per varietà con bordo e ne deduce il teorema della divergenza e il teorema classico di Stokes alla fine del capitolo. [@hubbard2015, Capitolo 6] dimostra un teorema di Stokes generale per pezzi con bordo di varietà e lo traduce nel linguaggio del calcolo vettoriale. In Mathlib il teorema della divergenza su una scatola è `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable` [@mathlib2026]. Il teorema ammette un insieme numerabile di punti in cui il campo non ha derivata, più di quanto consente il @thm:gauss-box. Non abbiamo trovato in Mathlib il teorema di Stokes per le superfici.
