---
title: "Collegamento: le valutazioni nella teoria elementare dei numeri"
source: content/A7-commutative-algebra/10-valuations-dedekind/08-dede-link-t1.md
source_hash: "2c3e8b18"
translator: agent
reviewed_by: ""
---

T1 lavora con l'esponente di un primo in un numero intero. Chi conosce T1 può rileggerne alcune parti nel linguaggio di questo capitolo. I capitoli successivi non dipendono da questa sezione.

## Esponenti, sollevamento e somma di due quadrati {#sec:dede-link-t1-dictionary link=T1}

Il numero $v_p(n)$ della @def:cheb-valuation è il valore di $n$ rispetto alla valutazione del DVR $\mathbb{Z}_{(p)}$. T1 lo definisce per gli interi non nulli, e $v_p(a/b) = v_p(a) - v_p(b)$ lo estende a $\mathbb{Q}^\times$. La formula $n = \pm\prod_p p^{v_p(n)}$ è il @thm:dede-factorization per $\mathbb{Z}$. L'enunciato che $m \mid n$ esattamente quando $v_p(m) \le v_p(n)$ per ogni $p$ è il confronto dopo l'@eq:dede-exponents.

Una radice di un polinomio modulo $p$ può sollevarsi a radici modulo $p^2$ in più modi oppure in nessuno. Se la radice è semplice, il @thm:zn-hensel la solleva a ogni potenza di $p$ in un solo modo. Il limite dei sollevamenti sta nell'anello $\mathbb{Z}_p$ degli interi $p$-adici, che è a sua volta un DVR con uniformizzante $p$. Questo anello è il posto naturale per il sollevamento di T1.

Per il @thm:sqs-two-squares, un intero $n \ge 1$ è somma di due quadrati esattamente quando ogni primo $q \equiv 3 \pmod 4$ lo divide a una potenza pari. L'anello $\mathbb{Z}[i]$ è un dominio a ideali principali, quindi $n = a^2 + b^2$ per certi interi $a$ e $b$ esattamente quando $\mathbb{Z}[i]$ ha un ideale di norma $n$. Per la @prop:intx-gaussian-fibres, i primi di $\mathbb{Z}[i]$ hanno norma $2$, oppure $p$ per $p \equiv 1 \pmod 4$, oppure $q^2$ per $q \equiv 3 \pmod 4$. Per il @thm:dede-factorization e il @lem:dede-norm, le norme degli ideali sono i prodotti di questi numeri. In un prodotto di questo tipo l'esponente di ogni $q$ è pari, mentre gli esponenti degli altri primi possono essere qualsiasi. Questo è il teorema di T1.

Per $\mathbb{Z}[\sqrt{-5}]$ lo stesso ragionamento conta le norme degli ideali, non i numeri della forma $a^2 + 5b^2$. L'ideale $P$ ha norma $2$, ma $2$ non è di questa forma. Il gruppo delle classi è l'ostacolo.
