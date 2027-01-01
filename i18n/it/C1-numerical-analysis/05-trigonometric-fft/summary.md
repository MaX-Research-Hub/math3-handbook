---
title: Riepilogo
source: content/C1-numerical-analysis/05-trigonometric-fft/summary.md
source_hash: "bc124ab5"
translator: agent
reviewed_by: ""
---

- L'interpolante trigonometrico di $N$ campioni equispaziati ha coefficienti $\tilde{c}_k = F_k/N$, dove $F$ è la trasformata discreta di Fourier non normalizzata dei campioni (@def:tgi-interpolant). Per $N$ pari l'ultimo termine è $\tilde{c}_{N/2} \cos(Nx/2)$. L'interpolante esiste, è unico nel suo spazio di dimensione $N$ ed è reale per dati reali (@thm:tgi-interpolant).
- L'onda $e^{i(k + N)x}$ ha gli stessi campioni di $e^{ikx}$. Quindi $\tilde{c}_k$ è la somma dei coefficienti esatti $c_{k + mN}$ (@thm:tgi-aliasing) e l'errore di interpolazione è al più il doppio della coda $\sum_{\lvert k \rvert \ge N/2} \lvert c_k \rvert$.
- Per una funzione periodica analitica nella striscia $\lvert \operatorname{Im} z \rvert < a$ i coefficienti decrescono come $e^{-a \lvert k \rvert}$ e l'errore di interpolazione come $e^{-aN/2}$ (@thm:tgi-geometric). La regola dei trapezi per una funzione di questo tipo ha un errore dell'ordine di $e^{-aN}$ (@prop:tgi-trapezoid-periodic).
- La FFT in base 2 spezza una trasformata di lunghezza $N$ in due di lunghezza $N/2$ e le combina con $N/2$ farfalle (@def:tgi-butterfly). Costa $\frac{N}{2} \log_2 N$ moltiplicazioni tra numeri complessi (@thm:tgi-fft-count). La forma iterativa applica prima la permutazione di inversione dei bit (@def:tgi-bit-reversal) e l'inversa è una trasformata diretta con coniugazioni (@prop:tgi-inverse).
- La trasformata cambia la convoluzione circolare in un prodotto elemento per elemento (@thm:tgi-convolution). Con riempimento con zeri fino alla lunghezza $L + M - 1$ la convoluzione circolare dà quella lineare (@prop:tgi-zero-padding), così i polinomi e gli interi lunghi si possono moltiplicare con $O(n \log n)$ operazioni.
- La derivazione spettrale moltiplica $\tilde{c}_k$ per $ik$ (@prop:tgi-spectral-derivative). Per funzioni periodiche analitiche converge geometricamente, contro $O(h^2)$ per le differenze centrali, ma amplifica il rumore di un fattore dell'ordine di $N$.
- I coefficienti di Chebyshev dell'interpolante in $n + 1$ punti di Chebyshev si ottengono da un'unica FFT di lunghezza $2n$ di una successione pari, cioè una trasformata discreta dei coseni (@def:tgi-dct, @prop:tgi-chebyshev-dct).
- L'errore di arrotondamento della FFT cresce come $u \log_2 N$ nella norma 2, mentre la stima per la somma diretta cresce come una potenza di $N$; gli errori misurati crescono come $\log N$ e come $\sqrt{N}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\omega_{N}$ | la radice dell'unità $e^{2\pi i/N}$ | @sec:tgi-interpolation |
| $F_{k}$ | la trasformata discreta di Fourier non normalizzata $\sum_j f_j \omega^{-jk}$ dei campioni | @sec:tgi-interpolation |
| $\tilde{c}_{k}$ | il coefficiente di Fourier discreto $F_k/N$ dei campioni su $N$ punti | @sec:tgi-interpolation |
| $a \circledast b$ | la convoluzione circolare di due vettori di lunghezza $N$ | @sec:tgi-convolution |
