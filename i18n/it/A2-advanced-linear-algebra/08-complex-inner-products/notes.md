---
title: Note
source: content/A2-advanced-linear-algebra/08-complex-inner-products/notes.md
source_hash: "a48a5d1a"
translator: agent
reviewed_by: ""
---

## Storia

Charles Hermite incontrò le matrici hermitiane nel 1855, in una breve nota su un teorema di Cauchy sulle matrici simmetriche [@hermite1855]. Egli dimostrò che i loro autovalori sono reali e il suo nome rimase legato a esse. Nel 1907 Frigyes Riesz [@riesz1907] e Maurice Fréchet [@frechet1907] pubblicarono due note nello stesso numero dei Comptes rendus. Essi dimostrarono il @thm:cip-riesz per lo spazio delle funzioni il cui quadrato ha integrale finito.

Otto Toeplitz [@toeplitz1918] definì l'immagine numerica nel 1918 e dimostrò che il suo bordo è convesso, e Felix Hausdorff [@hausdorff1919] completò la dimostrazione della convessità un anno dopo. John von Neumann diede gli assiomi di uno spazio con prodotto scalare complesso nel suo libro del 1932 sulla meccanica quantistica [@vonneumann1932], con l'argomento lineare al primo posto. Paul Dirac scrisse il prodotto scalare come una parentesi $\langle u | v \rangle$ di un «bra» e un «ket» [@dirac1939], con il coniugato a sinistra, e la fisica mantenne questo ordine. Mathlib segue la fisica.

Joseph Fourier sviluppò la temperatura di una sbarra in serie di seni e coseni nel 1822 [@fourier1822]. Carl Friedrich Gauss trovò il metodo veloce per la trasformata discreta intorno al 1805, per calcolare le orbite degli asteroidi, ma non lo pubblicò. James Cooley e John Tukey lo riscoprirono nel 1965 [@cooley1965], e Heideman, Johnson e Burrus rintracciarono la storia fino a Gauss [@heideman1984].

## Dove porta questo capitolo

Il Capitolo 9 dimostra il teorema spettrale: un operatore ammette una base ortonormale di autovettori se e solo se è normale, $T^*T = TT^*$. Esso costruisce poi la decomposizione polare e la decomposizione ai valori singolari. Il Capitolo 10 elimina la positività della regola 3 e studia le forme bilineari e quadratiche che rimangono.

In N2 il gradiente di una funzione è il vettore di Riesz della sua derivata, come dice la @sec:cip-riesz. In P3 la funzione caratteristica di una distribuzione è una trasformata di Fourier. In C1 la trasformata rapida di Fourier dell'@exr:cip-fft diventa uno strumento per il prodotto di polinomi e di numeri interi grandi.

## Altri libri

Axler [@axler2024] tratta gli stessi temi nello stesso ordine, ma con l'argomento lineare al primo posto (vedi il @pit:cip-order). Halmos [@halmos1958] dà la visione indipendente dalle coordinate dell'aggiunta e dello spazio duale. Roman [@roman2008] tratta la rappresentazione di Riesz e i casi reale e complesso fianco a fianco, e Horn e Johnson [@hornjohnson2013] sono il riferimento per i fatti sulle matrici.
