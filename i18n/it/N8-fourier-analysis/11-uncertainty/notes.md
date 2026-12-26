---
title: Note
source: content/N8-fourier-analysis/11-uncertainty/notes.md
source_hash: "313d2943"
translator: agent
reviewed_by: ""
---

## Storia

Heisenberg pubblicò la relazione di indeterminazione nel 1927, con un ragionamento basato su esperimenti mentali [@heisenberg1927]. Nello stesso anno Kennard dimostrò la disuguaglianza per le deviazioni standard [@kennard1927]. La dimostrazione con integrazione per parti e la disuguaglianza di Cauchy-Schwarz si trova nel libro di Weyl del 1928 sulla teoria dei gruppi e la meccanica quantistica [@weyl1928]. Lì Weyl ringrazia Pauli per la disuguaglianza.

L'articolo di Hardy del 1933 inizia con un'osservazione di Wiener, secondo cui due funzioni che sono una la trasformata dell'altra non possono essere entrambe troppo piccole [@hardy1933]. Paley e Wiener scrissero il loro teorema nel libro del 1934, pubblicato dopo la morte di Paley [@paleywiener1934]. L'articolo di Gabor del 1946 portò la disuguaglianza nella teoria delle comunicazioni [@gabor1946]. Donoho e Stark dimostrarono la disuguaglianza per gruppi finiti nel 1989 e la applicarono alla ricostruzione di segnali [@donohostark1989].

## Dove porta

Il Capitolo 12 chiude il volume. C6, *Elaborazione dei segnali*, tratta le finestre, i filtri e la trasformata a finestra campionata. Risultati come la @prop:uncp-phragmen-lindelof limitano la funzione zeta in una striscia nella teoria analitica dei numeri, argomento di T3, *Teoria analitica dei numeri*.

## Altri libri

[@steinshakarchi2003a, Capitolo 5] dimostra la disuguaglianza di Heisenberg per le funzioni di Schwartz, e [@steinshakarchi2003, Capitolo 4] dimostra un teorema di Paley-Wiener per funzioni a decadimento moderato. [@hormander1983, Capitolo VII] dimostra il teorema di Paley-Wiener-Schwartz.

Mathlib contiene la trasformata della gaussiana complessa come `fourier_gaussian_pi` [@mathlib2026].
