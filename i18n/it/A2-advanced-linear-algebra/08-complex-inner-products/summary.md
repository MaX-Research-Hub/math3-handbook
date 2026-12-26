---
title: Riepilogo
source: content/A2-advanced-linear-algebra/08-complex-inner-products/summary.md
source_hash: "a88b26e3"
translator: agent
reviewed_by: ""
---

- Un prodotto scalare hermitiano è lineare nel secondo argomento, ha la simmetria hermitiana ed è positivo. Su $\mathbb{C}^n$ è $\langle z, w \rangle = z^*w$.
- La trasposta coniugata $A^*$ sposta una matrice da un argomento all'altro del prodotto scalare: $\langle Az, w \rangle = \langle z, A^*w \rangle$, e $(AB)^* = B^*A^*$.
- $\lVert u + v \rVert^2 = \lVert u \rVert^2 + 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2$. Vale la disuguaglianza di Cauchy-Schwarz, e la polarizzazione determina il prodotto scalare a partire da quattro lunghezze.
- In una base ortonormale le coordinate di $v$ sono $\langle e_k, v \rangle$, con il vettore di base nel primo argomento. Il processo di Gram-Schmidt su $\mathbb{C}$ richiede il coefficiente $\langle q_k, a_j \rangle$ in questo ordine.
- Riesz: su uno spazio di dimensione finita ogni funzionale lineare è della forma $\varphi(v) = \langle u, v \rangle$ per un unico vettore $u$, e l'applicazione $\varphi \mapsto u$ è semilineare.
- L'aggiunta $T^* : W \to V$ di $T : V \to W$ soddisfa $\langle T^*w, v \rangle = \langle w, Tv \rangle$. In basi ortonormali la sua matrice è la trasposta coniugata, e $\ker T^* = (\operatorname{range} T)^{\perp}$.
- Un operatore è unitario quando conserva i prodotti scalari, cioè quando $U^*U = I$. I suoi autovalori stanno sulla circonferenza goniometrica.
- Un operatore autoaggiunto $T = T^*$ ha valori reali $\langle v, Tv \rangle$, autovalori reali e autovettori ortogonali. Ogni operatore si decompone come $T = A + iB$ con $A$ e $B$ autoaggiunti.
- I coefficienti di Fourier $c_k = \langle e_k, f \rangle$ danno la somma di Fourier $S_Nf$, una proiezione ortogonale, e $\sum |c_k|^2 \le \lVert f \rVert^2$.
- I vettori di Fourier $f_k(j) = \omega^{jk}/\sqrt N$ formano una base ortonormale di $\mathbb{C}^N$, e la trasformata discreta di Fourier $X = U^*x$ ne fornisce le coordinate. È unitaria.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\langle u, v \rangle$ | il prodotto scalare hermitiano, lineare nel secondo argomento | @sec:cip-hermitian |
| $\lVert v \rVert$ | la lunghezza di un vettore, $\sqrt{\langle v, v \rangle}$ | @sec:cip-hermitian |
| $A^{*}$ | la trasposta coniugata di una matrice | @sec:cip-hermitian |
| $T^{*}$ | l'aggiunta di un'applicazione lineare | @sec:cip-adjoint |
| $\omega$ | la radice dell'unità $e^{2\pi i/N}$ della base di Fourier | @sec:cip-fourier |
