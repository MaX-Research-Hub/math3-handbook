---
title: Riepilogo
source: content/N9-partial-differential-equations/11-fourier-fundamental/summary.md
source_hash: "401bb9f2"
translator: agent
reviewed_by: ""
---

- La trasformata cambia $P(\partial)u = f$ in una divisione per il simbolo $P(2\pi i\xi)$. Gli zeri reali del simbolo e le soluzioni crescenti sono gli ostacoli (@sec:pfs-opening).
- Il nucleo del calore per $t > 0$, e $0$ per $t \le 0$, è una soluzione fondamentale in avanti di $\partial_t - \Delta$ (@prop:pfs-heat). È l'unica soluzione fondamentale in avanti temperata, ma non l'unica in avanti.
- Per $n = 1, 2, 3$ i nuclei delle onde sono una densità costante, una densità con un bordo infinito e una sfera. Hanno una sola trasformata (@thm:pfs-wave). $W$ è l'unica soluzione fondamentale in avanti di $\Box$ (@prop:pfs-forward).
- Per $n \ge 3$ l'integrale del nucleo del calore su tutti i tempi è $\Phi$, con $-\Delta\Phi = \delta$ (@prop:pfs-laplace).
- $\frac{e^{ik|x|}}{4\pi|x|}$ è una soluzione fondamentale di $-\Delta - k^2$ su $\mathbb{R}^3$. La condizione di Sommerfeld sceglie la soluzione uscente (@prop:pfs-helmholtz).
- Ogni $P(\partial)$ con $P \ne 0$ ha una soluzione fondamentale, con una formula esplicita (@thm:pfs-malgrange).
- $P(\partial)$ è ipoellittico se e solo se ha una soluzione fondamentale liscia lontano da $0$ (@thm:pfs-hypoelliptic). Il laplaciano e l'operatore del calore sono ipoellittici, e l'operatore delle onde non lo è.
- Le creste si muovono con $\frac{\omega}{|k|}$ e i pacchetti con $\nabla\omega$ (@def:pfs-dispersion). Per Klein-Gordon la prima velocità è maggiore di $1$ e la seconda è minore di $1$ (@prop:pfs-klein-gordon).
- Il risolutore periodico è esatto nel tempo, e per dati sulla retta reale l'errore viene dal periodo (@alg:pfs-spectral).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $P(\partial)$ | l'operatore differenziale con i coefficienti costanti del polinomio $P$ | @sec:pfs-opening |
| $\Box$ | l'operatore delle onde con velocità 1, la derivata seconda in $t$ meno il laplaciano in $x$ | @sec:pfs-wave |
| $S_t(\xi)$ | $\sin(2\pi t \lvert \xi \rvert)/(2\pi \lvert \xi \rvert)$, la trasformata del nucleo delle onde | @sec:pfs-wave |
| $W_t$ | il nucleo delle onde al tempo $t$, una misura positiva su $\mathbb{R}^n$ | @sec:pfs-wave |
| $W$ | la soluzione fondamentale in avanti dell'operatore delle onde | @sec:pfs-wave |
| $E_k$ | la soluzione uscente $e^{ik \lvert x \rvert}/(4\pi \lvert x \rvert)$ dell'equazione di Helmholtz con una sorgente puntiforme | @sec:pfs-helmholtz |
| $P_m$ | la parte di grado $m$ di un polinomio $P$ di grado $m$ | @sec:pfs-malgrange |
| $\omega(k)$ | la frequenza di un'onda piana con vettore d'onda $k$ | @sec:pfs-dispersion |
