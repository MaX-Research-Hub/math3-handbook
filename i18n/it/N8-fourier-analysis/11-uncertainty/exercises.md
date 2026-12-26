---
title: Esercizi
source: content/N8-fourier-analysis/11-uncertainty/exercises.md
source_hash: "d87bb349"
translator: agent
reviewed_by: ""
---

::: exercise exr:uncp-moved {level=1}
Sia $f(x) = e^{10\pi i x} e^{-\pi (x - 3)^2}$. Trova le medie e le dispersioni di $f$ e $\hat f$. Confronta entrambi i membri dell'@eq:uncp-heisenberg e dell'@eq:uncp-heisenberg-spread.
:::

::: exercise exr:uncp-box {level=1}
Calcola la trasformata di $\mathbf{1}_{[-1, 1]}$. Dimostra che si estende a una funzione intera e trova il suo tipo esponenziale e i suoi zeri.
:::

::: exercise exr:uncp-evens {level=1}
Trova i supporti delle indicatrici di $\{0, 2, 4, 6\}$ e di $\{0, 1\}$ in $\mathbb{Z}/8\mathbb{Z}$ e delle loro trasformate. Confronta i prodotti con $8$.
:::

::: exercise exr:uncp-triangle {level=2}
Sia $f(x) = \max(0, 1 - |x|)$. Dimostra che $\Delta(f) \Delta(\hat f) = \sqrt{\frac65} \cdot \frac{1}{4\pi}$.
:::

::: exercise exr:uncp-hermite-spread {level=2}
Dimostra che $\Delta(h_n) \, \Delta(\hat h_n) = \frac{2n + 1}{4\pi}$. Scrivi $x h_n$ e $h_n'$ con $C h_n$ e $D h_n$.
:::

::: exercise exr:uncp-type {level=2}
1. Siano $F$ e $G$ di tipo esponenziale $\sigma$ e $\tau$ rispettivamente. Dimostra che $FG$ ha tipo $\sigma + \tau$ e che $F'$ ha tipo $\sigma$.
2. Sia $n \ge 1$. Trova il più piccolo $M$ per cui la trasformata di $\big( \frac{\sin \pi x}{\pi x} \big)^n$ è $0$ fuori da $[-M, M]$.
:::

::: exercise exr:uncp-dimension {level=2}
Sia $f \in \mathcal{S}(\mathbb{R}^n)$. Dimostra che $n \lVert f \rVert_2^2 \le 4\pi \, \lVert |x| f \rVert_2 \, \lVert |\xi| \hat f \rVert_2$ e che $e^{-\pi |x|^2}$ dà l'uguaglianza.
:::

::: exercise exr:uncp-recovery {level=2}
Un segnale $f$ su $\mathbb{Z}/12\mathbb{Z}$ ha al più $2$ valori non nulli.

1. Dimostra che $f$ è determinato da $\hat f$ anche se si perdono due qualsiasi valori di $\hat f$.
2. Trova due segnali di questo tipo le cui trasformate differiscono solo per $k = 0, 4, 8$.
:::

::: exercise exr:uncp-window {level=2}
Sia $f(t) = e^{i\pi c t^2}$ con $c > 0$ e sia $g(t) = (2a)^{1/4} e^{-\pi a t^2}$. Trova $|V_g f|^2$. Per quali valori di $a$ la banda intorno alla retta $\xi = cx$ è più stretta?
:::

::: exercise exr:uncp-heisenberg-hermite {level=3}
Questo esercizio dimostra una forma più forte del @thm:uncp-heisenberg. Sia $m \ge 0$ e sia $f \in \mathcal{S}(\mathbb{R})$ ortogonale a $h_0, \dots, h_{m-1}$. Dimostra che $\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \ge \frac{2m + 1}{2\pi} \lVert f \rVert^2$. Quando vale l'uguaglianza?
:::

::: exercise exr:uncp-donoho-equality {level=3}
Dimostra il viceversa della @prop:uncp-subgroups: se vale l'uguaglianza nel @thm:uncp-donoho-stark, allora $f$ è un multiplo di una delle funzioni della proposizione.
:::

::: exercise exr:uncp-benedicks {level=3}
Benedicks ha rafforzato la @prop:uncp-compact-support [@benedicks1985]. Sia $f \in L^1(\mathbb{R})$, e supponi che $\{f \ne 0\}$ e $\{\hat f \ne 0\}$ abbiano misura finita. Dimostra che $f = 0$ quasi ovunque.

1. Riduci al caso in cui $\{f \ne 0\}$ ha misura minore di $1$.
2. Per quasi ogni $\xi$, dimostra che $x \mapsto \sum_{k} f(x + k) e^{-2\pi i (x + k) \xi}$ è un polinomio trigonometrico che vale $0$ su un insieme di misura positiva.
:::

::: exercise exr:uncp-bernstein {level=3}
Dimostra una versione del @thm:uncp-paley-wiener senza analisi complessa. Sia $f \in L^2(\mathbb{R})$ e $M > 0$. Dimostra che $\hat f = 0$ quasi ovunque fuori da $[-M, M]$ se e solo se $\xi^k \hat f \in L^2(\mathbb{R})$ e $\lVert \xi^k \hat f \rVert \le M^k \lVert f \rVert$ per ogni $k \ge 1$. Che cosa dice la condizione sulle derivate di $f$?
:::

::: exercise exr:uncp-half-plane {level=3}
Sia $F$ di tipo esponenziale $\tau$, con $|F(x)| \le 1$ per $x \in \mathbb{R}$. Dimostra che $|F(x + iy)| \le e^{\tau |y|}$ per ogni $x, y$ reali.
:::

::: exercise exr:uncp-hardy-polynomial {level=4 source=hardy1933}
Il lavoro di Hardy ammette fattori polinomiali. Sia $m \ge 0$ un intero e siano $|f(x)| \le K (1 + |x|)^m e^{-\pi x^2}$ e $|\hat f(\xi)| \le K (1 + |\xi|)^m e^{-\pi \xi^2}$. Dimostra che $f$ è quasi ovunque un polinomio di grado al più $m$ moltiplicato per $e^{-\pi x^2}$.
:::

::: exercise exr:uncp-half-line {level=4 source=paleywiener1934}
Il libro di Paley e Wiener tratta una semiretta. Sia $f \in L^2(\mathbb{R})$. Dimostra che $\hat f = 0$ quasi ovunque su $(-\infty, 0)$ se e solo se esiste una funzione olomorfa $F$ sul semipiano superiore con $\sup_{y > 0} \int |F(x + iy)|^2 \, dx < \infty$ e $F(\cdot + iy) \to f$ in $L^2(\mathbb{R})$ per $y \to 0$.
:::

::: exercise exr:uncp-compute {level=2 compute=true}
Calcola $\Delta(f) \Delta(\hat f)$ con l'@alg:uncp-spreads per la gaussiana, per $e^{-|x|}$, per il triangolo dell'@exr:uncp-triangle e $h_1$. Confronta ciascuno con $\frac{1}{4\pi} = 0.0795775$.
:::

::: exercise exr:uncp-lean {level=2 lean=true}
Enuncia in Lean che per $\operatorname{Re} b > 0$ la trasformata di $e^{-\pi b x^2}$ è $b^{-1/2} e^{-\pi \xi^2 / b}$. Dimostralo con Mathlib.
:::

## Approfondimento

- Spiega a un compagno perché un tamburo non ha un'intonazione definita mentre un flauto sì. Usa l'@eq:uncp-tone.
- Parlane con i compagni: quale principio di questo capitolo riguarda le medie, quale riguarda l'infinito e quale i supporti?
- Spiega con parole tue l'idea principale della Sezione 11.3: perché un autovalore minimo dà una disuguaglianza per un prodotto?
- Progetto: registra una melodia, calcola lo spettrogramma con una finestra breve e con una lunga, e scrivi che cosa mostra meglio ciascuno dei due.
