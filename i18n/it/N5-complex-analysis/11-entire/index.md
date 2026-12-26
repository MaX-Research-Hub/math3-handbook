---
title: Funzioni intere e prodotti di Weierstrass
source: content/N5-complex-analysis/11-entire/index.md
source_hash: "428d4ea5"
translator: agent
reviewed_by: ""
---

Un polinomio è determinato dai suoi zeri a meno di un fattore costante: $p(z) = c \prod_k (z - a_k)$. Eulero chiese se lo stesso vale per il seno. I suoi zeri sono gli interi, e quindi scrisse
$$ \sin \pi z = \pi z \Big( 1 - \frac{z^2}{1^2} \Big) \Big( 1 - \frac{z^2}{2^2} \Big) \Big( 1 - \frac{z^2}{3^2} \Big) \cdots , $$
un polinomio di grado infinito. La @fig:ent-opening mostra i primi prodotti parziali sulla retta reale. Ciascuno ha gli zeri giusti, e i prodotti si avvicinano a $\sin \pi x$ man mano che entrano più fattori.

::: figure fig:ent-opening {fig=n5-ent-opening width=0.58}
I prodotti parziali $P_N(x) = \pi x \prod_{n=1}^{N} (1 - x^2/n^2)$ per $N = 1$, $3$ e $10$ (linee sottili), e $\sin \pi x$ (linea spessa), per $-3 \le x \le 3$. Il prodotto $P_N$ ha gli zeri $0, \pm 1, \dots, \pm N$. Per $x = 1/2$ i valori sono $1.178$, $1.074$ e $1.024$, e il limite è $1$.
:::

Questo capitolo rende esatta l'idea di Eulero per ciascuna [[entire-function|funzione intera]]. Le prime due sezioni stabiliscono quando un prodotto infinito converge e dimostrano la formula di Eulero, con il prodotto di Wallis e $\sum 1/n^2 = \pi^2/6$ come conseguenze.

I fattori $1 - z/a$ non sempre bastano: se gli zeri $a_n$ crescono lentamente, il prodotto $\prod (1 - z/a_n)$ diverge. Weierstrass aggiunse fattori esponenziali e costruì una funzione intera con qualsiasi insieme di zeri privo di punto di accumulazione. Il teorema di Mittag-Leffler fa lo stesso per i poli e le parti principali.

La seconda metà del capitolo mette in relazione gli zeri di una funzione con la sua crescita, attraverso la formula di Jensen, l'ordine e il teorema di Hadamard. L'ultima sezione passa al disco, dove i prodotti di Blaschke finiti svolgono il ruolo dei polinomi.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire quando un prodotto infinito converge e quando un prodotto di funzioni olomorfe è olomorfo;
- dimostrare la formula del prodotto per il seno e usarla per le somme e per il prodotto di Wallis;
- costruire una funzione intera con zeri prefissati e una funzione meromorfa con poli e parti principali prefissati;
- usare la formula di Jensen per contare gli zeri;
- determinare l'ordine di una funzione intera e usare il teorema di Hadamard per scriverla come prodotto;
- descrivere le applicazioni olomorfe del disco in sé che sono continue fino alla circonferenza;
- calcolare i prodotti parziali del seno con il relativo errore e verificare la formula di Jensen con il metodo dei trapezi.

## Prerequisiti

Da N1 servono la [[absolute-convergence|convergenza assoluta]] delle serie e il prodotto di Wallis (@thm:wallis-product). Dal Capitolo 2 servono il logaritmo principale (@def:cps-principal-log) e il criterio di Weierstrass (@prop:cps-m-test). Dal Capitolo 3 servono i logaritmi su regioni semplicemente connesse (@cor:cint-log-simply-connected). Dal Capitolo 4 servono l'[[order-of-zero|ordine di uno zero]] (@def:cif-order-of-zero), il [[liouville-theorem|teorema di Liouville]] e la [[locally-uniform-convergence|convergenza localmente uniforme]] con il @thm:cif-weierstrass. Dal Capitolo 5 serve la [[principal-part|parte principale]] di un polo e la [[meromorphic-function|funzione meromorfa]]. Dal Capitolo 6 servono le somme della @sec:res-sums. Dal Capitolo 8 servono la [[mean-value-property|proprietà del valor medio]] e la formula di Schwarz (@prop:harm-schwarz-formula). Dal Capitolo 9 serve l'[[disc-automorphism|automorfismo del disco]] (@thm:conf-disc-automorphisms).
