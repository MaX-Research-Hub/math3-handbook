---
title: Note
source: content/A7-commutative-algebra/03-noetherian-artinian/notes.md
source_hash: "23eaa591"
translator: agent
reviewed_by: ""
---

## Storia

Il lavoro di Noether del 1921 mise la condizione della catena ascendente alla base della teoria degli ideali [@noether1921]. Artin nel 1927 estese la teoria delle algebre di dimensione finita agli anelli con entrambe le condizioni sulle catene. Akizuki dimostrò nel 1935 che un anello commutativo con $1$ e la condizione della catena discendente ha anche quella ascendente [@akizuki1935]. Hopkins nel 1939 per gli ideali sinistri e Levitzki nel 1940 per gli ideali destri dimostrarono lo stesso risultato per anelli anche non commutativi [@hopkins1939; @levitzki1940]. Cohen mostrò nel 1950 che i primi determinano se un anello è noetheriano [@cohen1950]. Il suo lavoro studia anche gli anelli $A$ nei quali $A/I$ è artiniano per ogni ideale $I \neq 0$. La dimostrazione del @thm:nart-akizuki con la catena dell'@eq:nart-chain segue Atiyah e Macdonald [@atiyahmacdonald1969, Capitoli 6 e 8].

## Dove porta questo capitolo

Il Capitolo 4 scompone gli ideali $(x^2, xy)$ e $(x^2, xy, y^3)$ di questo capitolo in pezzi primari, e un ideale il cui radicale è massimale risulta essere primario. Il Capitolo 7 dimostra il teorema dell'ideale principale di Krull con la lunghezza di un anello locale artiniano. Il Capitolo 9 studia la lunghezza di $A/\mathfrak{q}^n$ come funzione di $n$, che l'@exr:nart-powers calcola per un anello di polinomi. I suoi anelli graduati sono generati su un anello artiniano. Il Capitolo 11 prende in esame lo spazio $\mathfrak{m}/\mathfrak{m}^2$ della @fig:nart-fat-points come spazio cotangente di un anello locale.

In Mathlib [@mathlib2026] gli anelli sono `IsNoetherianRing` e `IsArtinianRing`. Il punto 3 della @prop:nart-stability è `Polynomial.isNoetherianRing` e `MvPolynomial.isNoetherianRing` con i quozienti, e il punto 2 è `IsLocalization.isNoetherianRing`. L'induzione noetheriana è `IsNoetherian.induction`. Il @thm:nart-cohen è `IsNoetherianRing.of_prime`, e la @prop:nart-principal-primes è `IsPrincipalIdealRing.of_prime`. La @prop:nart-primes-maximal è l'istanza `IsArtinianRing.isMaximal_of_isPrime`, e il nilradicale è `IsArtinianRing.isNilpotent_jacobson`. Il @thm:nart-akizuki è `isArtinianRing_iff_isNoetherianRing_krullDimLE_zero`. Per il @thm:nart-structure, `IsArtinianRing.equivPi` tratta gli anelli artiniani ridotti, i prodotti di campi, e `MaximalSpectrum.toPiLocalizationEquiv` dà il prodotto delle localizzazioni in generale. La lunghezza è `Module.length`, e la @prop:nart-finite-algebra parte da `IsArtinianRing.of_finite`. Per il @cor:nart-discrete la libreria ha `PrimeSpectrum.discreteTopology_iff_finite_and_krullDimLE_zero`. La finitezza dei primi minimali è `minimalPrimes.finite_of_isNoetherianRing`.

## Altri libri

[@atiyahmacdonald1969, Capitoli 6-8] tratta le condizioni sulle catene, gli anelli noetheriani e gli anelli artiniani, con il teorema di struttura. [@eisenbud1995, Sezione 2.4] tratta anelli e moduli di lunghezza finita, con il teorema di struttura per gli anelli artiniani. [@matsumura1986] tratta insieme il teorema di Akizuki e il teorema di Cohen.
