---
title: Note
source: content/N8-fourier-analysis/06-plancherel/notes.md
source_hash: "0a234a2d"
translator: agent
reviewed_by: ""
---

## Storia

Plancherel dimostrò il suo teorema nel 1910 [@plancherel1910]. Definì la trasformata di una funzione a quadrato integrabile come derivata di un integrale, nella forma dell'@exr:plch-plancherel-1910, e dimostrò che gli integrali troncati convergono in media. Wiener costruì la trasformata su $L^2(\mathbb{R})$ a partire dalle funzioni di Hermite nel suo libro del 1933, come nell'@exr:plch-wiener [@wiener1933]. Il libro di Titchmarsh del 1937 raccoglie la teoria degli integrali di Fourier sulla retta, con la trasformata su $L^p$ e la trasformata di Hilbert [@titchmarsh1937].

Il nucleo $\frac{1}{\pi x}$ e la sua versione sulla circonferenza compaiono nel lavoro di Hilbert sulle equazioni integrali, e la trasformata porta il suo nome. M. Riesz dimostrò nel 1928 che la funzione coniugata è limitata su $L^p$ per $1 < p < \infty$ [@riesz1928]. W. H. Young trattò i coefficienti di Fourier e i valori pari di $p'$, nella forma di un risultato sulla sommabilità [@young1912]. Hausdorff dimostrò la disuguaglianza della Sezione 6.7 per i coefficienti di Fourier e per ogni $p'$ [@hausdorff1923].

## Dove porta

Il Capitolo 7 applica la trasformata della gaussiana alle funzioni theta. Il Capitolo 8 estende la trasformata alle distribuzioni temperate, che includono $L^p$ per $p > 2$, e calcola la trasformata del valore principale di $\frac1x$, che dà il moltiplicatore della trasformata di Hilbert. Il Capitolo 10 dimostra il teorema di Plancherel per i gruppi abeliani localmente compatti, e il Capitolo 11 dimostra il principio di indeterminazione e i suoi analoghi. N13, *Analisi armonica*, dimostra la disuguaglianza di Hausdorff-Young per interpolazione, e il teorema di Riesz con gli integrali singolari di Calderón e Zygmund.

## Altri libri

[@steinshakarchi2003a, Capitolo 5] dimostra il teorema di Plancherel su $\mathcal{S}(\mathbb{R})$, e il Capitolo 6 tratta $\mathbb{R}^d$. [@folland1999, Capitolo 8] lo dimostra anche lui per densità, e definisce la trasformata su $L^p$, $1 < p < 2$, attraverso $L^1 + L^2$. [@katznelson2004, Capitolo VI] tratta la trasformata sulla retta, e il suo Capitolo III dimostra il teorema di Riesz per la funzione coniugata.

Mathlib ha la trasformata su $L^2$ come equivalenza isometrica lineare `MeasureTheory.Lp.fourierTransformₗᵢ`, con `MeasureTheory.Lp.norm_fourier_eq` e `MeasureTheory.Lp.inner_fourier_eq` per la parte 1 del @thm:plch-plancherel [@mathlib2026]. Sulle funzioni di Schwartz, `SchwartzMap.integral_norm_sq_fourier` è il @thm:plch-schwartz, e `SchwartzMap.toLp_fourier_eq` dice che le due trasformate coincidono. I polinomi di Hermite sono `Polynomial.hermite`, nella scala $e^{-x^2/2}$, con `Polynomial.deriv_gaussian_eq_hermite_mul_gaussian` come formula di Rodrigues. Mathlib non ha né le funzioni di Hermite, né la trasformata di Hilbert, né la disuguaglianza di Hausdorff-Young.
