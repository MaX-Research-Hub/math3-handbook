---
title: Note
source: content/S16-euclidean-geometry/01-what-is-a-proof/notes.md
source_hash: "0f776c3f"
translator: agent
reviewed_by: ""
---

## Storia

Euclide scrisse gli *Elementi* ad Alessandria intorno al 300 a.C. Il Libro I inizia con 23 definizioni, 5 postulati e 5 nozioni comuni, e poi dimostra 48 proposizioni, ciascuna a partire dalle precedenti [@heath1908]. Per più di duemila anni fu il modello di una dimostrazione. Le sue prime definizioni, come «un punto è ciò che non ha parti», non servono in alcuna dimostrazione, e le dimostrazioni non le usano mai. In questo libro punto e retta sono termini primitivi, e tutto il lavoro lo fanno gli assiomi.

Gli *Elementi* hanno anche delle lacune. La loro prima proposizione disegna due circonferenze e usa il punto in cui si intersecano, ma nessun postulato dice che si intersecano. Nessun postulato parla dell'ordine dei punti su una retta, quindi fatti come quello dell'@exr:prf-pasch vengono usati senza dimostrazione. Moritz Pasch lo vide nel 1882 e scrisse degli assiomi per «compreso tra» [@oconnor2006pa], e i nostri Assiomi 2 e 3 colmano la stessa lacuna.

David Hilbert diede un elenco completo di assiomi per la geometria di Euclide nel 1899, in cinque gruppi: incidenza, ordine, parallele, congruenza e continuità [@hilbert1902]. Edizioni successive posero la congruenza prima delle parallele. I suoi termini primitivi sono punto, retta, piano, «sta su», «compreso tra» e «congruente», e i suoi assiomi dicono solo come si comportano. Nel 1891, tornando a casa da una lezione a Halle, disse che si deve poter dire «tavoli, sedie e boccali di birra» ogni volta al posto di «punti, rette e piani» [@reid1970; @toepell1999]. Il mondo a quattro punti dell'@exr:prf-four-point-model è in questo spirito: al posto di punti e rette ci sono altre cose, e alcuni assiomi valgono comunque.

George Birkhoff seguì una strada più breve nel 1932 [@birkhoff1932]. Mise i numeri reali nella geometria fin dall'inizio, con un righello per le distanze e un goniometro per gli angoli, e gli bastarono quattro postulati. I fatti sull'ordine che Hilbert dimostrò con molti assiomi derivano dai numeri sul righello, come nella @prop:prf-between-numbers. Molti corsi scolastici dopo il 1955 si basarono sul righello e sul goniometro di Birkhoff e aggiunsero un assioma sulle due parti di una retta [@venema2012]. I nostri Assiomi da 1 a 4 sono di questo tipo.

Quindi i tre sistemi differiscono in ciò che danno per noto. Euclide ricava molto dalla figura senza dirlo. Hilbert dice tutto e dimostra l'ordine e la misura dei segmenti dai suoi assiomi, con molto lavoro. Birkhoff dà per noti i numeri reali, così le sue dimostrazioni sono brevi, e questo libro lo segue.

::: note {for=teachers}
La dimostrazione del @thm:prf-vertical-angles è la Proposizione 15 del Libro I degli *Elementi*, e il motivo di Euclide è lo stesso del nostro: i due angoli su una retta formano insieme due angoli retti [@heath1908]. Chiedi alla classe di leggere una proposizione del Libro I e di trovare i punti in cui Euclide usa un fatto dalla figura.
:::

## Dove porta questo capitolo

Il Capitolo 2 aggiunge il quinto assioma, LAL, e dimostra i primi fatti sui triangoli congruenti su due colonne. Il Capitolo 3 aggiunge l'assioma delle parallele. Racconta come i matematici tentarono per duemila anni di ricavare quell'assioma dagli altri, e perché alla fine trovarono geometrie in cui è falso. I metodi di dimostrazione di questo capitolo tornano nel corso sulle dimostrazioni, F1, con più logica: dimostrazione diretta, dimostrazione per assurdo, contronominale e enunciato inverso.

## Altri libri

Kiselev [@kiselev2006] inizia la geometria piana con brevi dimostrazioni di ogni fatto a partire dai precedenti, alla maniera di Euclide. Jacobs [@jacobs2003] ha un capitolo accessibile sul ragionamento, con molti enunciati del tipo «se, allora» e i loro inversi dalla vita quotidiana. Hadamard [@hadamard2008] costruisce la geometria della scuola dall'inizio con grande cura, e ha molti problemi più difficili.
