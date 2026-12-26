---
title: Metodi della trasformata di Fourier e soluzioni fondamentali
source: content/N9-partial-differential-equations/11-fourier-fundamental/index.md
source_hash: "38b81411"
translator: agent
reviewed_by: ""
---

Per risolvere $u - u'' = f$ sulla retta, prendi la trasformata e dividi per $1 + 4\pi^2\xi^2$. In N8 hai fatto così, e il divisore non è mai $0$. Per $-u'' = f$ il divisore si annulla in $\xi = 0$, e per $-u'' - u = f$ nei due punti $\xi = \pm\frac{1}{2\pi}$ (@fig:pfs-opening). Il metodo si blocca.

::: figure fig:pfs-opening {fig=n9-pfs-opening width=0.95}
(a) I simboli $4\pi^2\xi^2 + q$ degli operatori $-\frac{d^2}{dx^2} + q$ per $q = 1$, $0$ e $-1$. (b) I loro reciproci. Per $q = 1$ il reciproco è limitato. Per $q = 0$ non è integrabile intorno a $0$, e per $q = -1$ non è integrabile intorno a $\pm\frac{1}{2\pi} = \pm 0.159$.
:::

Eppure tutte e tre le equazioni hanno soluzioni. Vale anche di più: per ogni polinomio $P \ne 0$ e ogni funzione $f$ liscia che è $0$ fuori da una palla, l'equazione $P(\partial)u = f$ ne ha una. Una distribuzione $E$ con $P(\partial)E = \delta$ le dà tutte con $u = E * f$. In questo capitolo calcoliamo $E$ per il calore, le onde, gli stati stazionari e le vibrazioni di una sola frequenza, e poi dimostriamo che $E$ esiste per ogni $P \ne 0$.

La forma di $E$ dice che cosa fa l'equazione. Dove $E$ non è liscia, le soluzioni possono avere salti. Dove è $0$ la sorgente non si sente.

## Obiettivi

Dopo questo capitolo potrai:

- trovare le soluzioni fondamentali dell'equazione del calore e dell'equazione delle onde nelle dimensioni $1$, $2$ e $3$ con la trasformata, e dimostrare che l'equazione delle onde ha una sola soluzione senza passato;
- risolvere l'equazione di Helmholtz in $\mathbb{R}^3$ e scegliere l'onda uscente con una condizione all'infinito;
- dimostrare che ogni $P(\partial) \ne 0$ ha una soluzione fondamentale, con una formula esplicita;
- decidere da una soluzione fondamentale se tutte le soluzioni sono lisce;
- calcolare la velocità di creste e di pacchetti dalla relazione tra frequenza e numero d'onda, e risolvere problemi periodici con la trasformata rapida di Fourier.

## Prerequisiti

Da N7 servono le distribuzioni con le loro derivate e i loro supporti, le soluzioni fondamentali (@def:lcvx-fundamental) e la convoluzione $E * f$ (@prop:lcvx-solve). Da N8 servono le distribuzioni temperate con le loro trasformate (@prop:tdis-rules, @thm:tdis-isomorphism), la trasformata di una gaussiana (@thm:ftr-gaussian) e i fattori dell'equazione delle onde (@eq:fpde-wave-factors). Dai Capitoli 4, 5 e 6 servono la funzione $\Phi$ (@def:pgn-phi), il nucleo del calore (@prop:pht-kernel) e le formule di Kirchhoff e di Poisson (@thm:pwv-kirchhoff, @thm:pwv-poisson).

Scriviamo $\langle u, \varphi \rangle$ per il valore della distribuzione $u$ nella funzione test $\varphi \in C_c^\infty(\mathbb{R}^n)$. È lineare in entrambi i posti, anche per funzioni complesse. N8 scrive $u(\varphi)$. La trasformata è $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$, senza fattore davanti. Per le equazioni con un tempo i punti di $\mathbb{R}^n \times \mathbb{R}$ sono $(x, t)$, e $\Delta$ agisce solo in $x$.
