---
title: Una corda vibrante
source: content/N7-functional-analysis/10-compact-spectral-theorem/01-cst-examples.md
source_hash: "8611e023"
translator: agent
reviewed_by: ""
---

Una corda di lunghezza $1$ è fissata ai due estremi. Un modo è un movimento che mantiene la forma $u(x)$ e cambia solo in ampiezza, come $u(x) \cos(\omega t)$. Per l'equazione delle onde la forma soddisfa
$$ -u'' = \lambda u , \qquad u(0) = u(1) = 0 , $$
con $\lambda = \omega^2$ in unità opportune. Le soluzioni diverse da $0$ sono i multipli di $\sin(n \pi x)$, con $\lambda = n^2 \pi^2$ per $n = 1, 2, \ldots$. Sono i modi della @fig:cst-opening.

## La corda come equazione integrale

L'operatore $K$ del Capitolo 3 è l'operatore integrale su $L^2[0, 1]$ con nucleo $\min(x, y) - x y$. Per una funzione continua $f$, la funzione $K f$ è la soluzione di $-u'' = f$ con $u(0) = u(1) = 0$ (@sec:bop-examples). Quindi $K$ inverte l'operatore differenziale, e il problema agli autovalori della corda diventa un problema agli autovalori per $K$.

::: proposition prop:cst-string (La corda e l'operatore $K$)
Sia $\lambda \in \mathbb{C}$ e sia $u$ una funzione continua su $[0, 1]$. Allora $u$ è derivabile due volte con continuità con $-u'' = \lambda u$ e $u(0) = u(1) = 0$ esattamente quando $u = \lambda K u$.
:::

::: proof
Supponi che $u$ risolva il problema. La funzione $f = \lambda u$ è continua, e sia $u$ sia $K f$ soddisfano $-w'' = f$ con $w(0) = w(1) = 0$. La loro differenza $d$ ha $d'' = 0$, quindi è lineare, e si annulla in $0$ e $1$. Dunque $u = K f = \lambda K u$. Viceversa, sia $u = \lambda K u$. Allora $u = K(\lambda u)$ con $\lambda u$ continua, quindi $u$ è derivabile due volte con continuità, $-u'' = \lambda u$, e $u(0) = u(1) = 0$.
:::

::: lean prop:cst-string
:::

Per $\lambda \ne 0$, $u = \lambda K u$ significa che $K u = \mu u$ con $\mu = 1/\lambda$. La Sezione 9.6 ha trovato così tutti gli autovalori di $K$: $\mu_n = 1/(n^2 \pi^2)$, e l'autospazio di $\mu_n$ è generato da $\sin(n \pi x)$. La @fig:cst-eigenvalues li mostra sulla retta reale. Sono positivi, decrescono e tendono a $0$, che appartiene a $\sigma(K)$ ma non è un autovalore.

::: figure fig:cst-eigenvalues {fig=n7-cst-eigenvalues width=0.8}
Gli autovalori $\mu_n = 1/(n^2 \pi^2)$ di $K$ per $n = 1, \dots, 12$, come punti sulla retta reale, con i primi tre etichettati.
:::

## Matrici e il piano

Per una matrice reale simmetrica $n \times n$ esiste una base ortonormale $v_1, \dots, v_n$ di autovettori, con autovalori reali $\alpha_1, \dots, \alpha_n$. Questo è il [[spectral-decomposition|teorema spettrale per matrici simmetriche]] di A1 (@thm:spectral-real). Nella base la matrice è diagonale:
$$ A x = \sum_{k=1}^{n} \alpha_k \langle v_k, x \rangle \, v_k . $$
A2 estende il teorema agli operatori normali (@thm:spec-complex). Le dimostrazioni usano la dimensione: il polinomio caratteristico ha una radice, oppure $\langle x, A x \rangle$ raggiunge un massimo sulla sfera unitaria compatta.

Per $K$ la stessa formula diventerebbe
$$ K f = \sum_{n=1}^{\infty} \frac{1}{n^2 \pi^2} \, \langle e_n, f \rangle \, e_n , \qquad e_n(x) = \sqrt2 \sin(n \pi x) . $$ {#eq:cst-string-expansion}
Per $f = 1$ i coefficienti $\langle e_n, 1 \rangle = \sqrt2 \big( 1 - (-1)^n \big) / (n \pi)$ si annullano per $n$ pari, e $K 1 = \frac12 x (1 - x)$ soddisfa $-u'' = 1$. Quindi la formula afferma
$$ \frac{x (1 - x)}{2} = \frac{4}{\pi^3} \Big( \sin \pi x + \frac{\sin 3 \pi x}{27} + \frac{\sin 5 \pi x}{125} + \cdots \Big) . $$
Per $x = \frac12$ questa è la somma corretta $1 - \frac{1}{27} + \frac{1}{125} - \cdots = \frac{\pi^3}{32}$. La Sezione 10.2 dimostra @eq:cst-string-expansion per ogni $f$, e per ogni operatore compatto autoaggiunto.

La dimensione infinita porta due difficoltà. La sfera unitaria non è compatta, quindi $\langle x, T x \rangle$ potrebbe non raggiungere il suo estremo superiore, e al suo posto serve la compattezza dell'operatore. Un operatore potrebbe anche non avere autovalori, come mostrano $V$ e $M$ (Sezione 8.1). Le Sezioni da 10.2 a 10.4 dimostrano il teorema e le sue conseguenze, e le Sezioni da 10.5 a 10.8 le applicano agli operatori integrali e a N4.

::: check chk:cst-examples
1. Trova tutti i $\lambda$ per cui $-u'' = \lambda u$ ha una soluzione $u \ne 0$ con $u(0) = 0$ e $u'(1) = 0$, e dai le soluzioni.
2. È $u(x) = \sin(\pi x) + \sin(2 \pi x)$ un autovettore di $K$? Usa la @prop:cst-string.
3. Il primo termine della serie per $K 1$ in $x = \frac12$ è $4/\pi^3$. Quanto si discosta da $\frac18$, e perché è maggiore?
:::
