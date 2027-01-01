---
title: I dati di questo libro
source: content/C5-data-analysis/00-front/03-c5-data.md
source_hash: "245f3d2f"
translator: agent
reviewed_by: ""
---

Nove insiemi di dati pubblici attraversano questo libro. Le copie sono file CSV con una riga di intestazione, virgole e il valore `NA` per un valore mancante, nella cartella `examples/C5/data/`, e ciascuno è più piccolo di 300 KB. Il file `README.md` di quella cartella registra la fonte, il DOI o l'indirizzo, la licenza, la data di scaricamento e la somma SHA-256 di ogni file. I programmi di `examples/C5` e `figs/C5` leggono solo questi file. Un capitolo che incontra un insieme di dati per la prima volta ne ripete la fonte, la dimensione e il significato di una riga.

## Iris

I dati iris di Fisher e Anderson [@fisher1936; @anderson1935] danno quattro misure in centimetri di 150 fiori: la lunghezza e la larghezza del sepalo e del petalo. Una riga è un fiore, con la sua specie, una tra setosa, versicolor e virginica, 50 fiori ciascuna. La fonte è il file `bezdekIris.data` dell'UCI Machine Learning Repository, DOI 10.24432/C56C76, sotto licenza CC BY 4.0. Corregge le righe 35 e 38 del file più vecchio `iris.data`, ed è il file di A1 Capitolo 14. La copia `iris.csv` aggiunge un'intestazione ed elimina il prefisso `Iris-` dalla specie. Lo usano i Capitoli 1, 3 e 7.

## Pinguini di Palmer

I dati sui pinguini di Gorman, Williams e Fraser [@gorman2014] descrivono 344 uccelli di tre specie su tre isole vicino alla stazione Palmer, in Antartide. Una riga è un uccello, con la sua specie, l'isola, la lunghezza del becco, la profondità del becco, la lunghezza della pinna, la massa corporea, il sesso e l'anno. 342 uccelli hanno tutte e quattro le misure corporee, e 333 di essi hanno anche il sesso. La fonte è il file `penguins.csv` del pacchetto R palmerpenguins, DOI 10.5281/zenodo.3960218, sotto licenza CC0. La copia `penguins.csv` è quel file, invariato. Lo usano i Capitoli 1, 3, 5, 7 e 8.

## Old Faithful

I dati geyser di Azzalini e Bowman [@azzalini1990] danno 299 eruzioni del geyser Old Faithful nell'agosto 1985. Una riga è un'eruzione, con il tempo di attesa prima di essa e la sua durata, in minuti. La fonte è l'insieme di dati `geyser` del pacchetto R MASS, sotto licenza GPL-2 o GPL-3, nella copia CSV del progetto Rdatasets. Di notte alcune durate furono registrate solo come corta, media o lunga, e MASS le codifica come 2, 3 e 4 minuti. La copia `geyser.csv` elimina i numeri di riga e aggiunge la colonna `duration_coded`, che vale 1 per le 78 durate codificate: 23 corte, 2 medie e 53 lunghe. Le attese sono complete, e ogni uso delle durate conserva solo le 221 eruzioni con una durata misurata. Lo usano i Capitoli 1 e 8.

## Vini rossi

I dati vini di Cortez e altri [@cortez2009] danno 1599 vini rossi della regione del Vinho Verde in Portogallo. Una riga è un vino, con 11 misure chimiche, come l'acidità e l'alcol, e un punteggio di qualità da 0 a 10. La fonte è il file `winequality-red.csv` dell'archivio UCI, DOI 10.24432/C56S3T, sotto licenza CC BY 4.0. La copia usa virgole al posto dei punti e virgola e trattini bassi al posto degli spazi nei nomi delle colonne. Lo usano i Capitoli 1, 4, 6 e 10.

## Tumori mammari

I dati diagnostici del Wisconsin di Street, Wolberg e Mangasarian [@street1993] descrivono 569 tumori mammari, 212 maligni e 357 benigni. Una riga è un tumore, con un identificativo, la diagnosi `M` o `B`, e 30 misure dei nuclei cellulari in un'immagine. Sono la media, l'errore standard e la media dei tre valori più grandi di 10 quantità. La fonte è il file `wdbc.data` dell'archivio UCI, DOI 10.24432/C5DW2B, sotto licenza CC BY 4.0. La copia `wdbc.csv` aggiunge un'intestazione con i nomi del file `wdbc.names`. Le 30 misure separano le due classi con un iperpiano, quindi gli adattamenti logistici del Capitolo 5 usano le 10 colonne delle medie. Lo usano i Capitoli 5 e 11.

## Cifre scritte a mano

Le cifre di Alpaydin e Kaynak [@alpaydin1998] sono l'insieme di prova di 1797 cifre scritte a mano dell'insieme di dati Optical Recognition of Handwritten Digits dell'archivio UCI. Il suo DOI è 10.24432/C50P49 e la sua licenza è CC BY 4.0. Il libro conserva due forme di ogni cifra.

- `digits8x8.csv`, dal file `optdigits.tes`: una riga è un'immagine di 8 per 8 blocchi, con 64 conteggi da 0 a 16 e la cifra. La colonna `p` seguita da $8i + j$ contiene il blocco nella riga $i$ e colonna $j$, contati da 0. La usano i Capitoli 3, 5, 9, 10 e 12.
- `digits32-part1.csv` e `digits32-part2.csv`, dal file `optdigits-orig.windep`: le stesse cifre nello stesso ordine come bitmap binarie di 32 per 32 pixel, 899 righe e 898 righe. Una riga è una bitmap come 256 cifre esadecimali, e la cifra. Ogni conteggio di `digits8x8.csv` è il numero di pixel impostati a 1 in un blocco di 4 per 4 pixel. Il Capitolo 10 usa le bitmap.

## Automobili

I dati Auto MPG di Quinlan [@quinlan1993] danno 398 automobili. Una riga è un'automobile, con le sue miglia per gallone, cilindri, cilindrata, cavalli, peso, accelerazione, anno del modello, origine e nome. Sei automobili non hanno i cavalli, quindi 392 righe sono complete. La fonte è il file `auto-mpg.data` dell'archivio UCI, DOI 10.24432/C5859H, sotto licenza CC BY 4.0. La copia `auto-mpg.csv` usa le virgole, aggiunge un'intestazione e scrive `NA` per i cavalli mancanti. Lo usano i Capitoli 1, 2, 6, 8 e 11.

## Club di karate di Zachary

Zachary [@zachary1977] registrò i legami tra i 34 membri di un club universitario di karate prima che il club si dividesse in due. La fonte è la funzione `karate_club_graph` del pacchetto Python NetworkX, sotto licenza BSD 3-Clause. In `karate-edges.csv` una riga è uno dei 78 legami, dato dai suoi due membri. In `karate-members.csv` una riga è un membro, con il club a cui il membro si è unito dopo la divisione. I membri sono numerati da 1 a 34, come nell'articolo. NetworkX dà un peso per ogni legame, ma in 7 coppie i due elementi della sua matrice differiscono, quindi la copia omette i pesi. Li usa il Capitolo 9.

## Città del mondo

Il file `cities.csv` dà 20 grandi città su sei continenti dal file `cities15000` del gazetteer GeoNames [@geonames], sotto licenza CC BY 4.0. Una riga è una città, con il suo nome, il codice del paese, l'identificativo GeoNames, la latitudine e la longitudine. Il Capitolo 3 usa le distanze tra le città per lo scaling multidimensionale.

## Dati simulati

Dati simulati compaiono solo quando un teorema richiede una verità nota, come un vettore sparso per il lasso o una matrice di rango noto per il completamento. Il testo, la didascalia e il programma dicono che i dati sono simulati. Il programma fissa il seme, quindi ogni esecuzione dà gli stessi numeri. I dati simulati non sono conservati in `examples/C5/data/`.
