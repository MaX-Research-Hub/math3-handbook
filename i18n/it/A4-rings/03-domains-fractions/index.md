---
title: Domini d'integrità e campi delle frazioni
source: content/A4-rings/03-domains-fractions/index.md
source_hash: "f11f9f55"
translator: agent
reviewed_by: ""
---

Negli interi, $6 = 2 \cdot 3$, e questo è l'unico modo di scrivere $6$ come prodotto di due interi che non siano $\pm 1$, a meno dell'ordine e dei segni. Ora aggiungi una radice quadrata di $-5$ agli interi. L'anello $\mathbb{Z}[\sqrt{-5}]$ dei numeri $a + b\sqrt{-5}$ con $a$ e $b$ interi ha una seconda scomposizione:
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
Rappresenta $a + b\sqrt{-5}$ come il punto $(a, b\sqrt 5)$ del piano, come nella @fig:idom-opening. Il quadrato della distanza da $0$ è $a^2 + 5b^2$, e si moltiplica: i quattro fattori stanno sulle circonferenze di quadrato del raggio $4$, $9$, $6$ e $6$, e $4 \cdot 9 = 6 \cdot 6 = 36$. Nessun punto sta sulle circonferenze di quadrato del raggio $2$ o $3$. Quindi nessuno dei quattro fattori si spezza ulteriormente, e $6$ ha due scomposizioni diverse.

::: figure fig:idom-opening {fig=a4-idom-opening width=0.8}
I numeri $a + b\sqrt{-5}$ come punti $(a, b\sqrt 5)$, con le circonferenze centrate in $0$ di quadrato del raggio $N = 1, 4, 5, 6, 9$. I punti segnati $2$, $3$, $1 + \sqrt{-5}$ e $1 - \sqrt{-5}$ stanno sulle circonferenze $N = 4$, $9$, $6$ e $6$. Nessun punto ha quadrato della distanza $2$, $3$, $7$ o $8$.
:::

L'anello $\mathbb{Z}[\sqrt{-5}]$ non ha divisori dello zero, come $\mathbb{Z}$. Gli anelli di questo tipo sono i domini d'integrità, e sono l'oggetto di questo capitolo. Sono gli anelli dove vale la cancellazione, dove la scomposizione ha senso, e che sono contenuti in un campo. Il quadrato della distanza qui sopra è la norma di un anello di interi quadratici, il principale strumento per la scomposizione in questi anelli.

Il capitolo definisce i domini e dà i primi esempi, tra cui gli anelli di interi quadratici $\mathbb{Z}[\sqrt d]$. Poi studia la caratteristica di un dominio, che è $0$ o un primo, e l'applicazione di Frobenius $x \mapsto x^p$ in caratteristica $p$. La seconda metà costruisce il campo delle frazioni di un dominio, così come i razionali si costruiscono dagli interi. Una proprietà universale rende questo campo il più piccolo campo che contiene il dominio. L'ultima sezione inverte solo alcuni elementi, e dà gli anelli di frazioni come $\mathbb{Z}_{(p)}$.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un anello è un dominio d'integrità, e usare la cancellazione in un dominio;
- dimostrare che $\mathbb{Z}/n$ è un dominio esattamente quando $n$ è primo, e che un dominio finito è un campo;
- calcolare in $\mathbb{Z}[\sqrt d]$ con la norma, trovare i suoi elementi invertibili, ed elencare le scomposizioni di un elemento di $\mathbb{Z}[\sqrt d]$ per $d < 0$;
- trovare la caratteristica di un anello, e dimostrare che la caratteristica di un dominio è $0$ o un primo;
- usare la regola $(a + b)^p = a^p + b^p$ in caratteristica $p$, e usare l'applicazione di Frobenius di un campo finito;
- costruire il campo delle frazioni di un dominio, e calcolare in $\mathbb{Q}(i)$ e in $F(x)$;
- estendere un omomorfismo iniettivo da un dominio a un campo mediante la proprietà universale;
- formare l'anello di frazioni $S^{-1}R$ per un insieme moltiplicativo $S$, e trovare gli elementi invertibili e gli ideali di $\mathbb{Z}_{(p)}$.

## Prerequisiti

Dal Capitolo 1 servono gli [[commutative-ring|anelli commutativi]], i [[zero-divisor|divisori dello zero]] e gli [[ring-unit|elementi invertibili]], i [[subring|sottoanelli]], gli [[ring-homomorphism|omomorfismi di anelli]] e gli [[ideal|ideali]]. Dal Capitolo 2 servono gli [[quotient-ring|anelli quoziente]], gli [[prime-ideal|ideali primi]] e gli [[maximal-ideal|ideali massimali]], e il campo $\mathbb{F}_9$ costruito con una [[adjoined-root|radice aggiunta]]. Da A2, Capitolo 1 servono la [[characteristic|caratteristica]] e il [[prime-field|campo primo]] di un campo. Da F1 servono le [[equivalence-relation|relazioni di equivalenza]] e le [[equivalence-class|classi di equivalenza]] (Capitolo 6), i [[binomial-coefficient|coefficienti binomiali]] (Capitolo 7), il [[fermat-little-theorem|piccolo teorema di Fermat]] (Capitolo 9), e i razionali come classi di coppie di interi (Capitolo 11).
