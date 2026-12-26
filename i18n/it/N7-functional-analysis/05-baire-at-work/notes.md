---
title: Note
source: content/N7-functional-analysis/05-baire-at-work/notes.md
source_hash: "06c79fdc"
translator: agent
reviewed_by: ""
---

## Storia

Baire dimostrò il suo teorema nella tesi del 1899, per la classificazione dei limiti di funzioni continue [@baire1899]. Banach e Steinhaus dimostrarono il principio di limitatezza uniforme nel 1927 [@banachsteinhaus1927]. Il titolo del loro articolo parlava di condensazione delle singolarità, cioè del risultato dell'@exr:omap-condensation-1927, e il loro esempio principale era la divergenza delle serie di Fourier. Hellinger e Toeplitz avevano trovato il teorema della Sezione 5.5 nel 1910 per matrici infinite, molto prima che Banach usasse il teorema di Baire nell'analisi funzionale [@hellingertoeplitz1910].

Banach dimostrò il teorema dell'inverso limitato nel 1929, nella seconda parte del suo articolo sui funzionali lineari [@banach1929b]. Schauder dimostrò il teorema dell'applicazione aperta nel 1930, con le approssimazioni successive del passo 2 [@schauder1930c]. Il libro di Banach del 1932 raccolse questi risultati insieme al teorema del grafico chiuso, e fece del teorema di Baire uno strumento di uso comune [@banach1932].

Pólya dimostrò il criterio della @prop:omap-quadrature nel 1933, e mostrò che le formule di Newton-Cotes non convergono per alcune funzioni continue [@polya1933]. Phillips dimostrò nel 1940 che $c_0$ non è complementato in $\ell^\infty$ [@phillips1940].

## Dove porta

La Sezione 7.2 usa la @prop:omap-weakly-bounded per mostrare che le successioni debolmente convergenti sono limitate. La Sezione 8.3 divide lo spettro di un operatore in tre parti, e il teorema dell'inverso limitato mostra che le tre parti lo esauriscono. La Sezione 12.3 enuncia il teorema dell'applicazione aperta e il principio di limitatezza uniforme per gli spazi di Fréchet, con lo stesso uso di Baire.

N12 studia gli operatori chiusi con dominio denso, come la derivata e l'operatore posizione della Sezione 5.5, e dimostra per questi operatori il teorema spettrale. La dimostrazione del teorema di Baire in G1, Capitolo 11, vale in ogni spazio metrico completo, e N3, Capitolo 9 la applica alle funzioni reali. C1, *Analisi numerica*, studia le formule di Gauss e dimostra che i loro pesi sono positivi.

## Altri libri

[@brezis2011, Capitolo 2] dimostra il principio di limitatezza uniforme, i teoremi dell'applicazione aperta e del grafico chiuso, e tratta i sottospazi complementati e gli operatori non limitati. [@folland1999, Sezione 5.3] dimostra i tre teoremi basati sul teorema di Baire per gli spazi di Banach. [@albiackalton2016, Capitolo 2] dimostra che $c_0$ non è complementato in $\ell^\infty$, e che ogni spazio di Banach separabile è un quoziente di $\ell^1$.

Mathlib contiene il teorema di Banach-Steinhaus come `banach_steinhaus`, con la limitatezza delle norme come `banach_steinhaus_iSup_nnNorm`, e il teorema dell'applicazione aperta come `ContinuousLinearMap.isOpenMap` [@mathlib2026]. Il teorema dell'inverso limitato è `ContinuousLinearEquiv.ofBijective`, e il teorema del grafico chiuso è `LinearMap.continuous_of_isClosed_graph`. Gli operatori chiusi con dominio sono `LinearPMap.IsClosed`, il teorema di Hellinger-Toeplitz è `LinearMap.IsSymmetric.continuous`, e un sottospazio complementato è `Submodule.ClosedComplemented`. Il lemma `ContinuousLinearMap.closed_complemented_range_of_isCompl_of_ker_eq_bot` usa il teorema dell'inverso limitato. Dice che l'immagine di un operatore iniettivo è chiusa se ha un complemento algebrico chiuso.
