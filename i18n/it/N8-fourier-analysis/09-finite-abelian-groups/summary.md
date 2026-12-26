---
title: Riepilogo
source: content/N8-fourier-analysis/09-finite-abelian-groups/summary.md
source_hash: "9312aeb5"
translator: agent
reviewed_by: ""
---

- Un carattere di un gruppo abeliano finito $G$ è una funzione di modulo $1$ tale che $\chi(x + y) = \chi(x)\chi(y)$ (@def:fagr-character). Su $\mathbb{Z}/N\mathbb{Z}$ i caratteri sono $\chi_k(j) = e^{2\pi i jk/N}$ (@prop:fagr-cyclic-characters), e su un prodotto sono prodotti (@prop:fagr-product).
- I caratteri sono ortonormali (@thm:fagr-orthogonality) e ce ne sono $|G|$ (@thm:fagr-dual-size).
- La trasformata $\hat f(\chi)$ è la media di $f \overline{\chi}$ (@def:fagr-fourier). Ha una formula di inversione (@thm:fagr-inversion), conserva i prodotti scalari (@thm:fagr-plancherel) e trasforma la convoluzione in un prodotto (@prop:fagr-convolution). Il duale del duale è $G$ (@thm:fagr-double-dual).
- I caratteri di Dirichlet vengono dalle classi invertibili modulo $q$ (@def:fagr-dirichlet-character), e una loro combinazione lineare isola una classe di resto (@prop:fagr-progression).
- I caratteri diagonalizzano le applicazioni che commutano con le traslazioni (@prop:fagr-circulant). La passeggiata aleatoria su $\mathbb{Z}/N\mathbb{Z}$ ha autovalori $\cos^2 \frac{\pi k}{N}$ e richiede circa $N^2$ passi per mescolarsi.
- La trasformata di Walsh-Hadamard usa solo segni e richiede $n 2^n$ addizioni e sottrazioni (@prop:fagr-walsh).
- La trasformata in base 2 richiede $\frac N2 \log_2 N$ moltiplicazioni invece di $N^2$ (@thm:fagr-fft). Tre trasformate moltiplicano due polinomi (@cor:fagr-multiplication).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\chi(x)$ | il valore di un carattere di un gruppo abeliano finito, oppure di un carattere di Dirichlet | @sec:fagr-characters |
| $\chi_k$ | il carattere $e^{2\pi i jk/N}$ di $\mathbb{Z}/N\mathbb{Z}$; il carattere banale è quello di indice 0 | @sec:fagr-characters |
| $\hat G$ | il gruppo duale di $G$, i caratteri con la moltiplicazione | @sec:fagr-fourier |
| $\hat f(\chi)$ | la trasformata di Fourier di $f$ su $G$, la media di $f$ per il coniugato del carattere | @sec:fagr-fourier |
| $f * g$ | la convoluzione su $G$, la media di $f(x - y) g(y)$ rispetto a $y$ | @sec:fagr-fourier |
| $W_n$ | la matrice di Walsh-Hadamard di ordine $2^n$ | @sec:fagr-uses |
| $\omega_N$ | la radice dell'unità $e^{2\pi i/N}$ | @sec:fagr-fft |
