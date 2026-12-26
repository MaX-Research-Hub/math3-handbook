---
title: Note
source: content/N3-real-analysis/02-open-closed/notes.md
source_hash: "5fcf6d91"
translator: agent
reviewed_by: ""
---

## Storia

I punti di accumulazione sono venuti prima degli insiemi aperti. Nel 1872 Georg Cantor studiò i punti in cui una serie trigonometrica può non convergere senza perdere l'unicità [@cantor1872]. A questo scopo chiamò un punto «punto limite» di un insieme di numeri quando ogni intorno che lo contiene contiene infiniti punti dell'insieme, come nella @prop:mtop-limit-point-sequence. Formò inoltre l'insieme derivato $A'$ dei punti di accumulazione, e gli insiemi derivati $A''$, $A'''$ e così via, come nell'@exr:mtop-derived-sets. Il suo teorema di unicità ammetteva insiemi eccezionali con un derivato vuoto.

Cantor tornò a questi insiemi in una serie di articoli sugli insiemi di punti. Nella parte del 1883 diede il nome di insiemi perfetti agli insiemi uguali al loro derivato [@cantor1883]. Affermò inoltre che un derivato si scompone in un insieme perfetto e un insieme numerabile. Ivar Bendixson, in una lettera pubblicata nello stesso anno, dimostrò che ogni insieme chiuso non numerabile è un insieme perfetto unito a un insieme numerabile [@bendixson1883]. Questo è il teorema dell'@exr:mtop-cantor-bendixson. Nel 1884 Cantor definì un insieme chiuso come un insieme che contiene tutti i suoi punti di accumulazione [@cantor1884b], e dimostrò che un insieme perfetto non vuoto ha tanti punti quanti ne ha la retta [@cantor1884], il che è l'@exr:mtop-perfect-uncountable.

Gli insiemi aperti vennero dopo. Henri Lebesgue li usò nella sua tesi del 1902 [@lebesgue1902], per la misura degli insiemi sulla retta e nello spazio. Maurice Fréchet, nella sua tesi del 1906 sugli spazi astratti con una distanza, definì in essi i punti di accumulazione e gli insiemi chiusi [@frechet1906]. Chiamò anche uno spazio separabile quando possiede un insieme numerabile i cui punti di accumulazione riempiono lo spazio, una nozione vicina alla @def:mtop-separable. Felix Hausdorff nel 1914 costruì i suoi spazi a partire dagli intorni [@hausdorff1914]. Definì gli insiemi aperti in questi spazi e dimostrò che un'unione di insiemi aperti e un'intersezione finita di insiemi aperti sono aperti, come nel @thm:mtop-open-set-algebra. Autori successivi presero queste regole come assiomi di una topologia. Gregory Moore ricostruisce come gli insiemi aperti siano diventati la base della topologia [@moore2008].

## Dove porta

Il Capitolo 3 si chiede quando una successione i cui termini si avvicinano tra loro ha un limite, e costruisce il completamento di uno spazio metrico. Il Capitolo 4 studia gli insiemi in cui ogni successione ha una sottosuccessione convergente, e mostra che gli insiemi chiusi e limitati di $\ell^\infty$ e $C[0, 1]$ possono non avere questa proprietà. Il Capitolo 5 definisce le applicazioni continue tramite gli insiemi aperti e tramite le successioni, e il Capitolo 6 usa gli insiemi che sono aperti e chiusi in un sottospazio per definire la connessione. Gli insiemi densi tornano nel Capitolo 9, dove il teorema di Baire afferma che uno spazio metrico completo non è un'unione numerabile di insiemi chiusi con interno vuoto. Il Capitolo 13 misura gli insiemi aperti della retta come unioni numerabili di intervalli, come nell'@exr:mtop-open-sets-of-r. G1 prende le regole del @thm:mtop-open-set-algebra come assiomi di una topologia. Gli spazi metrici completi separabili, gli spazi polacchi, costituiscono l'ambiente della teoria degli insiemi descrittiva [@kechris1995].

## Altri libri

[@rudin1976, Capitolo 2] definisce punti di accumulazione, insiemi chiusi e insiemi densi in poche pagine, con l'insieme derivato come strumento principale. [@pugh2015, Capitolo 2] dà molte figure di insiemi aperti e chiusi, e dimostra i risultati di questo capitolo con le successioni. [@tao2016b, Capitolo 1] dimostra ogni passaggio con cura e tratta gli insiemi relativamente aperti in modo completo. [@searcoid2006] dedica interi capitoli agli insiemi aperti, alle chiusure e agli spazi separabili. [@kechris1995, Capitolo 1] dimostra il teorema di Cantor e Bendixson e studia gli spazi polacchi. Mathlib enuncia questi risultati per un tipo con la classe `MetricSpace`, con `IsOpen`, `IsClosed`, `closure`, `interior`, `frontier`, `Dense` e `TopologicalSpace.SeparableSpace` [@mathlib2026].
