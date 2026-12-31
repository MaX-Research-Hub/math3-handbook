---
title: "Link: punti periodici e funzioni zeta"
source: content/G5-algebraic-topology/12-lefschetz/07-lef-link-n10.md
source_hash: "5589a30b"
translator: agent
reviewed_by: ""
---

N10 studia l'applicazione del gatto come sistema dinamico e conta i suoi punti periodici con un determinante. Questa sezione legge quel conteggio come un numero di Lefschetz e trasforma i conteggi in una funzione zeta. Il resto di G5 non la usa.

## Punti periodici dell'applicazione del gatto {#sec:lef-link-periodic link=N10}

N10 chiama $f_A$ un automorfismo iperbolico del toro quando $\det A = \pm 1$ e nessun autovalore di $A$ ha modulo $1$, e l'applicazione del gatto è il caso dell'@eq:sst-cat-matrix (@def:sst-cat-map). Un punto è periodico con un periodo che divide $n$ quando è fisso per $f_A^n = f_{A^n}$. Per il @thm:lef-torus il loro numero è $|L(f_A^n)|$, con
$$ L(f_A^n) = \det(I - A^n) = 1 - \operatorname{tr} A^n + \det A^n = 2 - (\lambda^n + \lambda^{-n}) , $$
dove $\lambda = \frac{3 + \sqrt{5}}{2}$ e $\lambda^{-1}$ sono gli autovalori di $A$. Poiché $\lambda^n + \lambda^{-n} > 2$ per $n \ge 1$, il numero di punti fissi di $f_A^n$ è
$$ N_n = \lambda^n + \lambda^{-n} - 2 , $$
che è l'@eq:sst-cat-count della @prop:sst-cat-periodic. N10 lo dimostra con il conteggio dei punti del reticolo del @lem:sst-lattice-count, cioè la parte 2 del @thm:lef-torus per matrici $2 \times 2$. Qui il numero di Lefschetz dà anche un segno: $L(f_A^n) = -N_n$, quindi ogni punto periodico ha indice $-1$.

I numeri $\lambda^n + \lambda^{-n}$ sono interi: sono le tracce di $A^n$. Con il rapporto aureo $\phi = \frac{1 + \sqrt{5}}{2}$ ottieni $\lambda = \phi^2$. Quindi $\operatorname{tr} A^n = \phi^{2n} + \phi^{-2n}$ è il numero di Lucas $\ell_{2n}$, dove $\ell_0 = 2$, $\ell_1 = 1$ e $\ell_{m+1} = \ell_m + \ell_{m-1}$. I valori $\ell_2, \ell_4, \ldots, \ell_{10}$ sono $3, 7, 18, 47, 123$, e $N_n = \ell_{2n} - 2$ dà $1, 5, 16, 45, 121$. I conteggi crescono come $\lambda^n$, quindi $\frac{1}{n} \log N_n \to \log \lambda = 2 \log \phi$ (@fig:lef-counts).

::: figure fig:lef-counts {fig=g5-lef-counts width=0.8}
I conteggi $N_n = |\det(I - A^n)|$ dell'applicazione del gatto per $n = 1, \ldots, 20$, su scala logaritmica. I punti sono vicini alla retta di $\lambda^n$, di pendenza $\log \lambda$ con $\lambda = \phi^2$, e $N_{20} = \ell_{40} - 2 = 228826125$.
:::

## La funzione zeta {#sec:lef-link-zeta link=N10}

Artin e Mazur raccolsero i conteggi di un'applicazione in un'unica funzione [@artin1965], la funzione zeta $\zeta_f(t) = \exp \big( \sum_{n \ge 1} N_n t^n / n \big)$ della @def:symb-zeta. Per l'applicazione del gatto, $\sum_n \lambda^n t^n / n = - \log(1 - \lambda t)$, quindi
$$ \zeta_{f_A}(t) = \frac{(1 - t)^2}{(1 - \lambda t)(1 - \lambda^{-1} t)} = \frac{(1 - t)^2}{1 - 3 t + t^2} . $$
È una funzione razionale, come la funzione zeta di uno shift di tipo finito nel @thm:symb-zeta.

I numeri di Lefschetz spiegano la razionalità. Per un'applicazione qualsiasi $f$ di un complesso CW finito, poni $\zeta^L_f(t) = \exp \big( \sum_n L(f^n) t^n / n \big)$. Sia $f_{*k}$ l'applicazione su $H_k(X; \mathbb{Q})$. Allora $L(f^n) = \sum_k (-1)^k \operatorname{tr} f_{*k}^n$, e $\sum_n \operatorname{tr}(B^n) t^n / n = - \log \det(I - t B)$ per una matrice quadrata $B$. Quindi
$$ \zeta^L_f(t) = \prod_k \det(I - t f_{*k})^{(-1)^{k+1}} , $$
che è sempre razionale. Per l'applicazione del gatto $L(f^n) = - N_n$, e $\zeta^L_{f_A} = 1 / \zeta_{f_A}$, che è $\det(I - t A) / (1 - t)^2$. Smale chiese se la funzione zeta di ogni diffeomorfismo del suo Assioma A sia razionale [@smale1967], e Manning dimostrò che lo è [@manning1971]. Lì i punti periodici possono avere tutti e due i segni, e la dimostrazione richiede più dei numeri di Lefschetz.
