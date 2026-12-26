---
title: Campi ciclotomici
source: content/A8-representations-of-finite-groups/07-burnside-paqb/08-bpq-link-a5.md
source_hash: "e0522586"
translator: agent
reviewed_by: ""
---

## Campi ciclotomici {#sec:bpq-a5-link link=A5}

Questa sezione collega il capitolo ad A5, e il resto del libro non ne dipende.

La Sezione 7.4 ha evitato la teoria di Galois appositamente. Con essa, le compagne diventano più chiare. Sia $\zeta = e^{2\pi i/n}$. Per il @thm:cycl-galois-group, il gruppo di Galois di $\mathbb{Q}(\zeta)$ su $\mathbb{Q}$ è formato dagli automorfismi $\sigma_j$ con $\sigma_j(\zeta) = \zeta^j$, per i $j$ primi con $n$. La dimostrazione si basa sul @thm:cycl-irreducible: il polinomio ciclotomico $\Phi_n$ è irriducibile su $\mathbb{Q}$.

Per $\alpha = c(\zeta)$ con $c \in \mathbb{Q}[x]$, la compagna $c(\zeta^j)$ è $\sigma_j(\alpha)$. Dunque dipende solo da $\alpha$, non dalla scelta di $c$. Allora il @lem:bpq-galois-average afferma che un numero fissato da ogni $\sigma_j$ appartiene a $\mathbb{Q}$. È il teorema fondamentale della teoria di Galois per l'intero gruppo. Le somme della @prop:bpq-primitive-sums sono le somme di potenze delle radici di $\Phi_n$. Sono interi poiché $\Phi_n$ ha coefficienti interi per il @thm:cycl-integer-coeffs.

La teoria di Galois accorcia anche la dimostrazione del @lem:bpq-average. Se $\alpha$ è una radice di un polinomio monico $f \in \mathbb{Z}[x]$, allora anche ogni $\sigma_j(\alpha)$ lo è, poiché $\sigma_j$ fissa i coefficienti di $f$. Dunque, se una compagna è un intero algebrico, lo sono tutte. La dimostrazione del @thm:bpq-class-lemma richiede allora solo $\alpha = \chi(g)/\chi(1)$, non la classe di $g^j$. Il polinomio $P(x) = \prod_j(x - \sigma_j(\alpha))$ è il polinomio caratteristico della moltiplicazione per $\alpha$ su $\mathbb{Q}(\zeta)$. Il suo termine noto è $\pm N(\alpha)$, la norma di $\alpha$. La dimostrazione afferma che un intero algebrico non nullo di norma assoluta minore o uguale a $1$ ha norma $\pm 1$.

Il polinomio $P(x)$ è anche una potenza del polinomio minimo di $\alpha$. Se $\alpha$ è un intero algebrico, il suo polinomio minimo ha coefficienti interi per la @prop:bpq-rational, e lo stesso vale per $P(x)$. Dunque il controllo dell'@alg:bpq-central-character fallisce esattamente quando il valore non è un intero algebrico. Senza la teoria di Galois, sappiamo solo che un controllo superato dimostra che il valore è intero.

La tabella di $A_5$ mostra questi fatti in azione. Qui $n = 5$, e $\sigma_2$ manda $\sqrt{5} = 2\zeta + 2\zeta^4 + 1$ in $2\zeta^2 + 2\zeta^3 + 1 = -\sqrt{5}$. Dunque $\sigma_2$ scambia $\varphi$ e $1 - \varphi$, e scambia le righe $\chi_3$ e $\chi_3'$. Il carattere centrale $\omega_{\chi_3}$ assume i valori $4\varphi = 2 + 2\sqrt{5}$ e $4(1 - \varphi) = 2 - 2\sqrt{5}$ sulle due classi di $5$-cicli. Questi sono le due radici di $x^2 - 4x - 16$, e $P(x) = (x^2 - 4x - 16)^2$ ha grado $4 = [\mathbb{Q}(\zeta) : \mathbb{Q}]$. La media $\chi_3(g)/3 = \varphi/3$ ha polinomio minimo $x^2 - \frac{1}{3}x - \frac{1}{9}$, poiché $\varphi(1 - \varphi) = -1$. Dunque $\varphi/3$ non è un intero algebrico. Ciò non contraddice il @thm:bpq-class-lemma: la classe ha $12$ elementi, e $\gcd(12, 3) = 3$.
