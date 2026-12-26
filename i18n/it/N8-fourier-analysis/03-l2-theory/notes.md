---
title: Note
source: content/N8-fourier-analysis/03-l2-theory/notes.md
source_hash: "bd13a4fc"
translator: agent
reviewed_by: ""
---

## Storia

Parseval lesse la sua memoria all'Accademia di Parigi il 5 aprile 1799, e fu pubblicata nel 1806 [@parseval1806]. Vi enuncia, senza dimostrazione, un'identità per il prodotto di due serie, della quale l'@eq:ltwo-polarized è la forma per le serie di Fourier. Fischer e F. Riesz pubblicarono il teorema della Sezione 3.3 in una nota del 1907 sui *Comptes rendus* [@riesz1907a; @fischer1907]. Fischer introdusse la convergenza in media e dimostrò che $L^2$ è completo. Riesz dimostrò che ogni successione a quadrato sommabile è la successione dei coefficienti di una funzione, per ogni sistema ortonormale.

Bernstein dimostrò il @thm:ltwo-bernstein in una nota del 1914 [@bernstein1914]. Il lavoro di Herglotz del 1911 rappresenta le serie di potenze con parte reale positiva nel disco con integrali di Stieltjes, nella forma dell'@exr:ltwo-herglotz-harmonic [@herglotz1911]. Wiener dimostrò il suo lemma nel suo lungo lavoro sui teoremi tauberiani [@wiener1932]. Gelfand diede la dimostrazione con gli ideali massimali di un'algebra di Banach nel 1941 [@gelfand1941].

## Dove porta

Il Capitolo 4 dimostra la disuguaglianza di Wirtinger e la disuguaglianza isoperimetrica con l'identità di Parseval. Il Capitolo 6 dimostra l'analogo della Sezione 3.3 su $\mathbb{R}^n$, il teorema di Plancherel. Il Capitolo 8 definisce $H^s(\mathbb{R}^n)$ con gli stessi pesi $(1 + |\xi|^2)^s$, e dimostra la sua immersione per $s > \frac{n}{2}$. Il Capitolo 10 estende il @thm:ltwo-herglotz ai gruppi abeliani localmente compatti come teorema di Bochner, e P3, *Teoria della probabilità*, lo enuncia per le funzioni caratteristiche.

## Altri libri

[@steinshakarchi2003a, Capitolo 3] dimostra la convergenza in media quadratica e l'identità di Parseval al livello delle Sezioni da 3.1 a 3.3. [@katznelson2004, Capitolo I] tratta le serie assolutamente convergenti con il teorema di Bernstein, e i coefficienti di Fourier-Stieltjes con il teorema di Herglotz. Il suo Capitolo VIII dimostra il lemma di Wiener con le algebre di Banach.

Mathlib ha il sistema ortonormale $(e_n)$ in $L^2$ di `AddCircle T` come `orthonormal_fourier`, la sua densità come `span_fourierLp_closure_eq_top`, e la base di Hilbert come `fourierBasis`, con coefficienti `fourierBasis_repr` [@mathlib2026]. L'identità di Parseval è `tsum_sq_fourierCoeff` e `hasSum_sq_fourierCoeff`, e la convergenza in $L^2$ è `hasSum_fourier_series_L2`. La misura lì è `haarAddCircle`, di massa totale $1$. Mathlib ha il nucleo dell'@exr:ltwo-herglotz-harmonic come `herglotzRieszKernel`, e gli spazi di Sobolev su spazi vettoriali con distribuzioni temperate. Non ha né $H^s(\mathbb{T})$ né i teoremi di Bernstein e Herglotz.
