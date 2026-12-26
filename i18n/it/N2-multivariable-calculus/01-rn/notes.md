---
title: Note
source: content/N2-multivariable-calculus/01-rn/notes.md
source_hash: "8dd2e774"
translator: agent
reviewed_by: ""
---

## Cenni storici

I punti con tre coordinate risalgono a Cartesio e Fermat, ma gli spazi di dimensione superiore arrivarono tardi. Hermann Grassmann costruì nel 1844 una teoria delle quantità di un numero qualsiasi di dimensioni a partire da somme e multipli [@grassmann1844]. Pochi lettori lo capirono all'epoca. Nella seconda metà del XIX secolo, la meccanica con molte particelle e la teoria delle forme quadratiche fecero degli elenchi di $n$ numeri un oggetto comune, e con esse comparve la lunghezza $\sqrt{x_1^2 + \dots + x_n^2}$.

La disuguaglianza della @prop:rn-cauchy-schwarz-sums ha tre nomi. Augustin-Louis Cauchy la dimostrò per le somme nel suo corso del 1821 [@cauchy1821]. Viktor Bunyakovsky dimostrò la versione per gli integrali nel 1859, e Hermann Amandus Schwarz la ritrovò nel 1888 per gli integrali doppi. La storia e molte dimostrazioni si trovano in [@steele2004, Capitolo 1].

Norme diverse da quella euclidea derivano dalla geometria dei numeri. Hermann Minkowski osservò nel 1896 che ogni corpo convesso con un centro definisce una grandezza dei vettori, con la propria palla unitaria, e che la disuguaglianza triangolare equivale alla convessità di quella palla [@minkowski1896]. Maurice Fréchet definì nel 1906 una distanza su un insieme astratto per mezzo delle sue proprietà, le regole della @prop:rn-distance-rules [@frechet1906]. Ciò diede avvio alla teoria degli spazi metrici. Stefan Banach e Norbert Wiener dettero gli assiomi di uno spazio normato attorno al 1920, e la norma operatore di un'applicazione lineare divenne uno strumento standard nel decennio successivo.

## Dove porta

Il Capitolo 2 definisce le palle aperte con la norma e, con esse, gli insiemi aperti e chiusi, i limiti e la continuità. Il @thm:norms-equivalent dimostra che ogni norma determina gli stessi insiemi aperti, gli stessi limiti e le stesse funzioni continue. Il Capitolo 4 definisce la derivata di un'applicazione $f$ come un'applicazione lineare $Df(\mathbf{a})$ tale che $\lVert f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) - Df(\mathbf{a})\mathbf{h} \rVert$ sia piccolo rispetto a $\lVert \mathbf{h} \rVert$. La norma operatore misura quanto $Df(\mathbf{a})$ può allungare un vettore, e fornisce la disuguaglianza del valor medio e la dimostrazione del teorema della funzione inversa nel Capitolo 8. Gli iperpiani riappaiono come piani tangenti a grafici e insiemi di livello. Nei volumi successivi di analisi, le norme sugli spazi di funzioni dell'@rem:rn-infinite-dimension sono l'oggetto stesso di studio.

## Altri libri

[@spivak1965, Capitolo 1] tratta $\mathbb{R}^n$, la sua norma e la disuguaglianza di Cauchy-Schwarz in poche pagine, con buoni esercizi. [@rudin1976, Capitoli 1 e 9] definisce gli spazi euclidei alla fine del Capitolo 1 e la norma di un'applicazione lineare all'inizio del Capitolo 9. [@lebl2023, Capitolo 8] è gratuito e copre gli stessi argomenti di questo capitolo, con la norma operatore e l'equivalenza delle norme. Mathlib chiama lo spazio euclideo `EuclideanSpace ℝ (Fin n)` ed enuncia i risultati di questo capitolo per ogni spazio normato [@mathlib2026].
