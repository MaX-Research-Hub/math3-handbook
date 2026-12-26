---
title: Note
source: content/G1-topology/04-connected-spaces/notes.md
source_hash: "7e71039e"
translator: agent
reviewed_by: ""
---

## Storia

N3 racconta come è apparsa l'attuale definizione di insieme connesso. N. J. Lennes la diede nel 1911, per gli insiemi del piano, con gli insiemi separati [@lennes1911], e l'@exr:tcon-lennes confronta la sua forma con la nostra. Felix Hausdorff inserì la connessione nel primo libro di topologia generale nel 1914 [@hausdorff1914]. Lì definì le componenti di un insieme come i suoi sottoinsiemi connessi massimali, e definì anche le quasi-componenti, con gli insiemi clopen al posto degli insiemi connessi. Quindi la coppia della @prop:tcon-quasi è vecchia quanto la disciplina.

Bronisław Knaster e Kazimierz Kuratowski studiarono le componenti e i punti di taglio in un lungo articolo del 1921 [@knasterkuratowski1921]. I loro esempi, tra cui insiemi connessi che si sbriciolano in singoli punti quando ne togli uno, mostrarono quanto uno spazio connesso possa essere lontano da un intervallo. Lo spazio pettine e la curva sinusoidale del topologo sono esempi facili dello stesso tipo. Il fatto che le componenti e le quasi-componenti coincidano in uno spazio compatto di Hausdorff è dovuto a Šura-Bura, e [@engelking1989, Teorema 6.1.23] lo dà nella forma dell'@exr:tcon-sura-bura.

## Dove porta questo capitolo

Il Capitolo 5 aggiunge la compattezza, e con questa il caso dell'@exr:tcon-compact-quasi. Il Capitolo 12 chiede quando uno spazio di applicazioni è connesso per archi, cioè se due applicazioni si possono unire con un cammino di applicazioni. Quella domanda è l'inizio della teoria dell'omotopia: G5 definisce il gruppo fondamentale con i lacci e le loro deformazioni, e distingue $\mathbb{R}^2$ da $\mathbb{R}^3$, cosa che la connessione non può fare. In analisi complessa, N5 lavora sui domini, gli insiemi aperti e connessi del piano, dove il @thm:tcon-open-path-connected garantisce cammini per gli integrali.

## Altri libri

[@munkres2000, Capitolo 3] tratta gli spazi connessi e connessi per archi, le componenti, le componenti per archi e la connessione locale, con lo spazio pettine e la curva sinusoidale del topologo nei suoi esercizi. [@engelking1989, Capitolo 6] tratta la connessione in profondità, con le quasi-componenti, gli spazi ereditariamente disconnessi e i continui. Mathlib chiama uno spazio connesso quando vale `ConnectedSpace`, e un insieme connesso quando vale `IsConnected`. Le immagini e i prodotti sono `IsConnected.image` e `isConnected_univ_pi`. La componente di un punto è `connectedComponent`, e `connectedComponent_subset_iInter_isClopen` dice che è contenuta nella quasi-componente. Gli spazi connessi per archi sono `PathConnectedSpace`, le componenti per archi sono `pathComponent`, e le proprietà locali sono `LocallyConnectedSpace` e `LocallyPathConnectedSpace` [@mathlib2026].
