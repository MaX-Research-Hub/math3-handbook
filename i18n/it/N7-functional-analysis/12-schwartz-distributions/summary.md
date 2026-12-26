---
title: Riepilogo
source: content/N7-functional-analysis/12-schwartz-distributions/summary.md
source_hash: "234c9989"
translator: agent
reviewed_by: ""
---

- Una seminorma è come una norma, ma può annullarsi su vettori non nulli (@def:lcvx-seminorm). Una famiglia separante di seminorme dà uno spazio localmente convesso (@def:lcvx-locally-convex). Un'applicazione lineare è continua esattamente quando ogni seminorma sul codominio è maggiorata da un numero finito di seminorme sul dominio (@prop:lcvx-continuity), e il teorema di Hahn-Banach vale (@thm:lcvx-hahn-banach). Nessuna norma su $\mathbb{R}^{\mathbb{N}}$ è continua (@cor:lcvx-no-norm).
- Una famiglia numerabile dà la metrica @eq:lcvx-metric (@thm:lcvx-frechet-metric). Uno spazio completo di questo tipo è uno spazio di Fréchet (@def:lcvx-frechet), e qui valgono il teorema dell'applicazione aperta e il teorema di Banach-Steinhaus (@thm:lcvx-frechet-baire).
- La funzione a campana è liscia con supporto compatto (@prop:lcvx-bump). Le funzioni test $\mathcal{D}(\Omega)$ convergono quando i supporti sono contenuti in uno stesso compatto e tutte le derivate convergono uniformemente (@def:lcvx-test-function). I mollificatori rendono lisce le funzioni e mostrano che $C_c^\infty(\Omega)$ è densa in $L^p(\Omega)$ (@thm:lcvx-mollifier-density).
- Una distribuzione è un funzionale lineare su $C_c^\infty(\Omega)$ con la maggiorazione @eq:lcvx-distribution-bound (@def:lcvx-distribution). Le funzioni localmente integrabili, le misure, $\delta_a$ e $\operatorname{pv} \frac{1}{x}$ sono distribuzioni (@prop:lcvx-function-determined, @prop:lcvx-principal-value). L'ordine può essere infinito (@prop:lcvx-order), e una distribuzione con supporto in un punto è una somma finita di derivate di $\delta$ (@prop:lcvx-point-support).
- Ogni distribuzione ha tutte le derivate, con $\langle \partial^\alpha u, \varphi \rangle = (-1)^{|\alpha|} \langle u, \partial^\alpha \varphi \rangle$ (@def:lcvx-derivative). Quindi $H' = \delta$ e $(\log |x|)' = \operatorname{pv} \frac{1}{x}$ (@prop:lcvx-heaviside). Nel senso delle distribuzioni $\sin(n x) \to 0$ e $n \mathbf{1}_{[0, 1/n]} \to \delta$ (@prop:lcvx-limits).
- Una soluzione fondamentale soddisfa $L E = \delta$ (@def:lcvx-fundamental). Per il laplaciano nel piano e nello spazio queste sono $\frac{1}{2\pi} \log |x|$ e $-\frac{1}{4 \pi |x|}$ (@thm:lcvx-fundamental-laplace). Allora $u = E * f$ risolve $L u = f$ (@prop:lcvx-solve), e ogni operatore a coefficienti costanti ha una soluzione fondamentale (@thm:lcvx-malgrange-ehrenpreis).
- Le funzioni olomorfe $H(U)$ su un aperto non vuoto $U$ formano uno spazio di Fréchet in cui gli insiemi chiusi e limitati sono compatti, quindi nessuna norma ne induce la topologia (@prop:lcvx-holomorphic-frechet).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $X'$ | i funzionali lineari continui su uno spazio localmente convesso $X$ | @sec:lcvx-seminorms |
| $C_c^\infty(\Omega)$ | le funzioni lisce con supporto compatto in $\Omega$ | @sec:lcvx-test-functions |
| $\mathcal{D}_K$ | le funzioni test con supporto in un compatto $K$, con le norme $p_m$ | @sec:lcvx-test-functions |
| $\mathcal{D}(\Omega)$ | lo spazio delle funzioni test su un aperto $\Omega$ | @sec:lcvx-test-functions |
| $\rho_\varepsilon$ | il mollificatore $\varepsilon^{-n} \rho(x / \varepsilon)$ | @sec:lcvx-test-functions |
| $\mathcal{D}'(\Omega)$ | lo spazio delle distribuzioni su un aperto $\Omega$ | @sec:lcvx-distributions |
| $\langle u, \varphi \rangle$ | il valore di una distribuzione $u$ in una funzione test $\varphi$ | @sec:lcvx-distributions |
| $\delta_a$ | la $\delta$ di Dirac in $a$, con $\langle \delta_a, \varphi \rangle = \varphi(a)$ | @sec:lcvx-distributions |
| $\operatorname{pv} \frac{1}{x}$ | il valore principale di $1/x$, una distribuzione su $\mathbb{R}$ | @sec:lcvx-distributions |
| $\operatorname{supp} u$ | il supporto di una distribuzione $u$ | @sec:lcvx-distributions |
| $\partial^\alpha u$ | la derivata di una distribuzione $u$ | @sec:lcvx-derivatives |
| $H$ | la funzione di Heaviside, l'indicatrice di $(0, \infty)$ | @sec:lcvx-derivatives |
| $u * f$ | la convoluzione di una distribuzione e una funzione test | @sec:lcvx-fundamental |
| $H(U)$ | lo spazio delle funzioni olomorfe su un aperto non vuoto $U$ | @sec:lcvx-link-n5 |
