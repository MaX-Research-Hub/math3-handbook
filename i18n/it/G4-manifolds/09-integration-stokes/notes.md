---
title: Note
source: content/G4-manifolds/09-integration-stokes/notes.md
source_hash: "19b76607"
translator: agent
reviewed_by: ""
---

## Storia

I teoremi della @sec:stk-classical nacquero dalla fisica. Gauss dimostrò casi del teorema della divergenza nel 1813, per calcolare l'attrazione di un ellissoide [@gauss1813]. Green dimostrò le sue identità per il potenziale nel 1828 [@green1828], e Ostrogradsky dimostrò il teorema della divergenza per un solido generale. Lo presentò a Parigi nel 1826 e 1827, lesse una memoria sul flusso di calore con il teorema a San Pietroburgo nel 1828, e la pubblicò nel 1831 [@ostrogradsky1831]. Nel 1827 Gauss definì anche la curvatura di una superficie con l'area della sua immagine sulla sfera [@gauss1827], il primo passo verso la @sec:stk-link-g3.

Il teorema su una superficie e il suo bordo apparve per la prima volta in una lettera di Thomson a Stokes del 2 luglio 1850. Stokes lo propose come domanda 8 dell'esame per lo Smith's Prize a Cambridge nel febbraio 1854 [@stokes1905], e il nome di Stokes gli rimase legato (@exr:stk-katz1979). Katz racconta questa storia in dettaglio [@katz1979].

Volterra nel 1889 [@volterra1889] e Poincaré nel 1899 [@poincare1899] scrissero integrali di ordine superiore su varietà in $n$ dimensioni. Affermarono che l'integrale di un'espressione derivata su un dominio è l'integrale sul suo bordo. Cartan diede alla formula la forma attuale, $\int_M d\omega = \int_{\partial M} \omega$, con la sua derivata esterna [@cartan1945]. Il breve libro di Spivak del 1965 fece di questo enunciato l'obiettivo di un primo corso di analisi in più variabili [@spivak1965], e Munkres lo seguì con un trattamento più esteso [@munkres1991].

Jordan enunciò e dimostrò il teorema di separazione per curve piane nel 1887 [@jordan1887], e Brouwer lo dimostrò per le sfere topologiche in $\mathbb{R}^n$ nel 1911 [@brouwer1911c]. La nota di Samelson del 1969 dimostrò che ogni ipersuperficie che è un sottoinsieme chiuso di $\mathbb{R}^n$ è orientabile [@samelson1969]; il capitolo dimostra il caso compatto con la sua idea (@exr:stk-samelson1969).

## Dove porta

Il Capitolo 10 costruisce la coomologia di de Rham, le forme chiuse modulo le forme esatte. Il teorema di Stokes ne fornisce i primi invarianti: l'integrale $\int_{S^1} d\theta = 2\pi$ mostra che $H^1(S^1) \ne 0$, e l'area $4\pi$ mostra che $H^2(S^2) \ne 0$. L'integrale su una varietà compatta connessa orientata dà l'isomorfismo $H^n(M) \cong \mathbb{R}$, e il grado di un'applicazione tra varietà di questo tipo diventa un intero. Il Capitolo 12 costruisce le forme di volume che le traslazioni a sinistra di un gruppo di Lie lasciano invariate, come nell'@exr:stk-lie-orientable. G8, geometria riemanniana, usa il teorema della divergenza della @sec:stk-riemannian con l'operatore di Laplace-Beltrami, e dimostra il teorema di Gauss-Bonnet per superfici compatte con la forma di connessione della @sec:stk-link-g3.

## Altri libri

[@lee2013, Capitoli 15 e 16] è la fonte più vicina. Il Capitolo 15 tratta gli orientamenti, il rivestimento doppio degli orientamenti e l'orientamento del bordo, e il Capitolo 16 integra forme e dimostra il teorema di Stokes, anche su varietà con angoli. [@spivak1965, Capitolo 4] dimostra il teorema di Stokes per catene singolari, e il Capitolo 5 lo dimostra per varietà con bordo in $\mathbb{R}^n$. [@guillemin1974, Capitolo 4] integra forme su varietà in $\mathbb{R}^n$, e il suo Capitolo 2 dimostra il teorema di Jordan-Brouwer con il grado modulo $2$.

Mathlib ha gli orientamenti di un modulo come `Orientation`, e il teorema fondamentale del calcolo integrale `intervalIntegral.integral_eq_sub_of_hasDerivAt` (@exr:stk-lean) [@mathlib2026]. Il teorema della divergenza su una scatola di $\mathbb{R}^{n+1}$ è `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable`. Mathlib non ha ancora gli orientamenti delle varietà, l'integrale di una forma su una varietà né il teorema di Stokes per varietà.
