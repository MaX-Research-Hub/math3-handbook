---
title: Note
source: content/F1-proofs/09-primes-congruences/notes.md
source_hash: "04367310"
translator: agent
reviewed_by: ""
---

## Storia

Il crivello porta il nome di Eratostene di Cirene, che visse nel III secolo a.C. e misurò anche la grandezza della Terra. Gli *Elementi* di Euclide, scritti poco prima, contengono i due teoremi più antichi di questo capitolo. La Proposizione 30 del Libro VII è il lemma di Euclide: se un primo misura il prodotto di due numeri, allora misura uno di essi [@joyce1996d]. La Proposizione 20 del Libro IX dice che «i numeri primi sono più di qualsiasi quantità assegnata di numeri primi», che è il @thm:infinitely-many-primes con la dimostrazione della @sec:infinitely-many-primes [@joyce1996b]. Euclide non enuncia l'unicità della scomposizione. Gauss ne diede la prima dimostrazione completa nel 1801.

Pierre de Fermat enunciò il suo piccolo teorema in una lettera del 1640, senza una dimostrazione. Leonhard Eulero pubblicò le prime dimostrazioni negli anni Trenta e Quaranta del Settecento, e poi dimostrò la forma generale con la funzione $\varphi$. Carl Friedrich Gauss introdusse il simbolo $\equiv$ e la parola «congruo» nelle sue *Disquisitiones Arithmeticae* del 1801, e con esse rese l'aritmetica modulo $n$ una disciplina a sé [@stillwell2010]. Il problema di Sunzi nell'@ex:pc-sunzi è il caso più antico noto del teorema cinese del resto. Knuth ne racconta la storia, insieme al metodo generale che Qin Jiushao pubblicò nel 1247 [@knuth1997, Sezione 4.3.2].

Per duemila anni la teoria dei numeri non ebbe applicazioni al di fuori della matematica. Ciò cambiò nel 1977, quando Rivest, Shamir e Adleman trovarono lo schema della @sec:rsa. Nel loro articolo del 1978 compaiono anche per la prima volta i nomi Alice e Bob [@rivest1978]. La dimostrazione dell'@exr:pc-zagier che ogni primo $p \equiv 1 \pmod{4}$ è somma di due quadrati, un teorema enunciato da Fermat e dimostrato da Eulero, fu pubblicata da Don Zagier in un articolo di una sola frase [@zagier1990].

## Dove porta questo capitolo

Le classi di resto modulo $n$ con la loro somma e il loro prodotto formano l'anello $\mathbb{Z}_n$, e per un primo $p$ ogni classe non nulla ha un inverso, quindi $\mathbb{Z}_p$ è un campo. I volumi di algebra partono da questi esempi. Lì, i teoremi di Fermat e di Eulero diventano casi particolari del teorema di Lagrange sull'ordine di un sottogruppo, e il teorema cinese del resto diventa l'enunciato che $\mathbb{Z}_{mn}$ e $\mathbb{Z}_m \times \mathbb{Z}_n$ sono lo stesso anello quando $\gcd(m, n) = 1$. Il conteggio dei primi fino a $x$, circa $x / \ln x$, è il teorema dei numeri primi, che richiede analisi. Il Capitolo 12 ritorna alle dimostrazioni in Lean di questo capitolo, e D1, *Matematica discreta*, usa l'aritmetica modulo $n$ per l'hashing e per i codici.

## Altri libri

Hardy e Wright trattano ogni risultato di questo capitolo, e molto altro [@hardy2008]. La storia di Stillwell li colloca nel loro contesto [@stillwell2010]. Il libro di Ribenboim sui record dei numeri primi racconta la storia della ricerca di primi grandi, dei numeri come 341 e 561 che ingannano il criterio di Fermat, e dei test che funzionano [@ribenboim1996]. Il secondo volume di Knuth spiega come i calcolatori eseguono l'aritmetica modulo $n$ con numeri grandi, e come verificano la primalità e scompongono [@knuth1997]. Hammack tratta le congruenze al livello di questo capitolo [@hammack2018]. In Mathlib i primi sono `Nat.Prime`, il lemma di Euclide è `Nat.Prime.dvd_mul`, il teorema di Euclide è `Nat.exists_infinite_primes`, e la scomposizione è `Nat.primeFactorsList`. La congruenza è `Int.ModEq`, le classi di resto formano `ZMod n`, il teorema di Fermat è `ZMod.pow_card_sub_one_eq_one`, $\varphi$ è `Nat.totient` con il teorema di Eulero `Nat.ModEq.pow_totient`, e il teorema cinese del resto è `Nat.chineseRemainder` [@mathlib2026].
