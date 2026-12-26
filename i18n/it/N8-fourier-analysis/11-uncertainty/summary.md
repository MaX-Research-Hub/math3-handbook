---
title: Riepilogo
source: content/N8-fourier-analysis/11-uncertainty/summary.md
source_hash: "55ab3e23"
translator: agent
reviewed_by: ""
---

- Una funzione in $L^1(\mathbb{R})$ a supporto compatto ha una trasformata intera, quindi $f$ e $\hat f$ non possono avere entrambe supporto compatto a meno che $f = 0$ (@prop:uncp-compact-support).
- La disuguaglianza di Heisenberg $\lVert f \rVert^2 \le 4\pi \lVert xf \rVert \lVert \xi \hat f \rVert$ vale su $L^2(\mathbb{R})$, e $\Delta(f) \Delta(\hat f) \ge \frac{1}{4\pi}$ (@thm:uncp-heisenberg). Solo le gaussiane danno l'uguaglianza (@prop:uncp-equality).
- Le funzioni di Hermite sono le autofunzioni dell'oscillatore armonico, con autovalori $2\pi(2n + 1)$. Il più basso dà la disuguaglianza di Heisenberg (@prop:uncp-oscillator).
- Due maggiorazioni gaussiane con $ab = 1$ lasciano solo $c \, e^{-\pi a x^2}$, e con $ab > 1$ solo $0$ (@thm:uncp-hardy). La dimostrazione usa un principio di massimo in un settore (@prop:uncp-phragmen-lindelof).
- Una funzione in $L^2(\mathbb{R})$ è a banda limitata in $[-M, M]$ esattamente quando si estende a una funzione intera di tipo esponenziale $2\pi M$ (@thm:uncp-paley-wiener).
- Su $\mathbb{Z}/N\mathbb{Z}$ i supporti di $f$ e $\hat f$ hanno un numero di punti il cui prodotto è almeno $N$ (@thm:uncp-donoho-stark), e i sottogruppi danno l'uguaglianza (@prop:uncp-subgroups).
- La trasformata di Fourier a finestra conserva l'energia e determina $f$ (@prop:uncp-stft-inversion). Ogni atomo occupa un rettangolo di area almeno $\frac1\pi$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mu(f)$ | la media della densità di una funzione in $L^2$ | @sec:uncp-heisenberg |
| $\Delta(f)$ | la dispersione di una funzione in $L^2$ | @sec:uncp-heisenberg |
| $C$ | l'operatore di creazione $x - \frac{1}{2\pi} \frac{d}{dx}$ | @sec:uncp-oscillator |
| $D$ | l'operatore di annichilazione $x + \frac{1}{2\pi} \frac{d}{dx}$ | @sec:uncp-oscillator |
| $\operatorname{supp} f$ | i punti dove $f$ non è 0 | @sec:uncp-finite |
| $V_g f$ | la trasformata di Fourier a finestra di finestra $g$ | @sec:uncp-gabor |
