---
title: Note
source: content/N9-partial-differential-equations/04-green-poisson/notes.md
source_hash: "583c6f8b"
translator: agent
reviewed_by: ""
---

## Storia

George Green era un mugnaio di Nottingham con poca istruzione. Nel 1828 pubblicò a proprie spese un saggio sull'elettricità e il magnetismo [@green1828]. Introduce il termine «funzione di potenziale», dimostra la seconda identità e usa la funzione che oggi porta il suo nome. Pochi lo lessero. William Thomson trovò una copia nel 1845 e la fece ristampare su una rivista matematica.

Poisson dimostrò che il potenziale $V$ di una massa con densità $\rho$ soddisfa $\Delta V = -4\pi\rho$ all'interno della massa, dove Laplace aveva scritto $0$. Il suo nome è associato anche all'integrale nel disco, che usò negli anni '20 dell'Ottocento per sommare serie trigonometriche. La sua memoria [@poisson1823] sugli integrali determinati rientra in quel lavoro. Schwarz diede la prima dimostrazione completa che l'integrale nel disco assume i valori al bordo e nel 1870 risolse il problema per unioni di regioni con il suo metodo alternato [@schwarz1870].

Thomson, in seguito Lord Kelvin, inventò il metodo delle immagini per una sfera e una carica puntiforme. Spiegò l'inversione rispetto a una sfera in lettere a Liouville, pubblicate nel 1847 [@thomson1847].

Zaremba e Lebesgue trovarono regioni per cui il problema non ha soluzione [@zaremba1911; @lebesgue1912]. Questo cambiò la questione: bisognava separare la costruzione di una funzione armonica dallo studio dei suoi valori al bordo. L'articolo di Perron del 1923 fa proprio questo [@perron1923]. Wiener diede una soluzione per ogni regione limitata e il criterio esatto per i punti del bordo [@wiener1924].

## Dove porta

Il Capitolo 5 trova il nucleo dell'equazione del calore, che svolge il ruolo di $\Phi$. Il Capitolo 6 risolve l'equazione delle onde, di nuovo con integrali su sfere. Il Capitolo 7 trova le autofunzioni di $-\Delta$ su ogni aperto limitato, senza bisogno di nessuna regolarità del bordo. Il Capitolo 8 torna a $-\Delta u = f$ e trova $u$ come la funzione di energia minima. Il Capitolo 11 trova una soluzione fondamentale per ogni operatore a coefficienti costanti. N11, *Equazioni ellittiche*, dimostra che $u$ è di classe $C^2$ fino a un bordo liscio, ipotesi che abbiamo usato nell'@eq:pgn-green-solution.

## Altri libri

[@evans2010, Sezione 2.2.4] ricava le funzioni di Green del semispazio e della palla nello stesso modo. [@john1982, Capitolo 4] tratta la formula di Poisson e il metodo di Perron in poche pagine. [@gilbargtrudinger2001, Sezioni 2.4-2.9] tratta le funzioni di Green, la formula di Poisson, il metodo di Perron e il criterio di Wiener. [@morters2010, Capitolo 3] risolve il problema di Dirichlet con il moto browniano.

Mathlib contiene la formula di Poisson nel disco, come `HarmonicOnNhd.circleAverage_poissonKernel_smul` e `HarmonicContOnCl.circleAverage_poissonKernel_smul`. Contiene il teorema della divergenza su un parallelepipedo, come `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable` [@mathlib2026]. Il potenziale newtoniano, la formula di Poisson per una palla in $\mathbb{R}^n$ e il metodo di Perron non sono in Mathlib.
