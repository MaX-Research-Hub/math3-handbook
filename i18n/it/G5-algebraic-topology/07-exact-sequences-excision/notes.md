---
title: Note
source: content/G5-algebraic-topology/07-exact-sequences-excision/notes.md
source_hash: "56027ed7"
translator: agent
reviewed_by: ""
---

## Storia

Jordan affermò nel 1887 che una curva chiusa semplice nel piano divide il piano in due parti [@jordan1887]. La sua dimostrazione trattava con cura i poligoni e con meno attenzione il caso generale, e Veblen diede la prima dimostrazione accettata come completa nel 1905 [@veblen1905]. Brouwer dimostrò i teoremi della Sezione 7.4 e della Sezione 7.6 nel 1911 e 1912, con il grado di un'applicazione e l'approssimazione simpliciale, e senza gruppi di omologia. Dimostrò che $\mathbb{R}^m$ e $\mathbb{R}^n$ non sono omeomorfi per $m \ne n$ [@brouwer1911b], il teorema di separazione in tutte le dimensioni [@brouwer1911c] e l'invarianza del dominio [@brouwer1912]. Alexander dimostrò di nuovo il teorema di separazione nel 1922 con l'omologia [@alexander1922]. Calcolò l'omologia del complementare di un insieme in una sfera a partire dall'insieme, con il metodo della @prop:exc-complements, e questo divenne la dualità di Alexander.

Mayer trovò nel 1929 la relazione tra i numeri di Betti di due complessi, della loro unione e della loro intersezione [@mayer1929]. Vietoris la enunciò per i gruppi di omologia nel 1930 [@vietoris1930]. Tutti e due scrissero equazioni tra numeri e gruppi, non una successione esatta. La successione esatta lunga di una coppia apparve negli anni Quaranta, e Kelley e Pitcher chiamarono esatte queste successioni nel 1947. Eilenberg e Steenrod presero quindi l'invarianza per omotopia, la successione esatta di una coppia e l'escissione come assiomi nel 1952 [@eilenbergsteenrod1952]. Mostrarono che gli assiomi, insieme all'omologia di un punto, determinano l'omologia di ogni complesso finito (@exr:exc-eilenberg-steenrod). McCord dimostrò nel 1966 che gli spazi finiti hanno l'omologia dei poliedri [@mccord1966].

## Dove porta

Il Capitolo 8 usa le coppie $(X^k, X^{k-1})$ degli scheletri di un complesso CW, come nella dimostrazione del @thm:shom-simplicial-singular, per costruire l'omologia cellulare. Definisce anche il grado di un'applicazione $S^n \to S^n$ con il generatore della Sezione 7.4. Il Capitolo 9 dualizza le successioni esatte lunghe, l'escissione e la successione di Mayer-Vietoris in coomologia. Il Capitolo 11 usa l'omologia locale per definire gli orientamenti delle varietà, e dimostra la dualità di Poincaré con la successione di Mayer-Vietoris, con induzione su insiemi aperti. La Sezione 1.2 di G4 usa il @cor:exc-invariance-dimension, la Sezione 1.7 di G4 usa il @cor:exc-boundary e la Sezione 2.6 di G4 usa il @thm:exc-invariance-domain. Il Capitolo 6 di N3 prometteva l'invarianza della dimensione, che il @cor:exc-invariance-dimension dimostra.

In Mathlib [@mathlib2026], l'omomorfismo di connessione di una successione esatta breve di complessi è `ShortComplex.ShortExact.δ`, e l'esattezza della successione lunga è `HomologicalComplex.HomologySequence` con `homology_exact₁`, `homology_exact₂` e `homology_exact₃`. Il lemma dei cinque è `CategoryTheory.Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono`, e il lemma del serpente è `ShortComplex.SnakeInput.snake_lemma`. Gli assiomi di Eilenberg e Steenrod sono `TopPair.HomologyPretheory` e `IsEilenbergSteenrod`. L'escissione per l'omologia singolare, l'omologia delle sfere, la successione di Mayer-Vietoris, il teorema di Jordan-Brouwer e l'invarianza del dominio non sono in Mathlib.

## Altri libri

Hatcher [@hatcher2002, Sezione 2.1 e Sezione 2.2] dimostra l'escissione con la suddivisione baricentrica nello stesso modo, e disegna molti diagrammi di successioni esatte. La sua Sezione 2.B dimostra il teorema di Jordan-Brouwer e l'invarianza del dominio con la @prop:exc-complements. Massey [@massey1991] sviluppa prima la successione di Mayer-Vietoris e ne deduce molti calcoli. Eilenberg e Steenrod [@eilenbergsteenrod1952] restano la fonte per gli assiomi e per il ruolo delle successioni esatte.
