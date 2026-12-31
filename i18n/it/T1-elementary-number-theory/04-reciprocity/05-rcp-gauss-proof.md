---
title: La dimostrazione con le somme di Gauss
source: content/T1-elementary-number-theory/04-reciprocity/05-rcp-gauss-proof.md
source_hash: "1047228c"
translator: agent
reviewed_by: ""
---

Siano $p$ e $q$ primi dispari distinti. La somma di Gauss $g$ è una radice quadrata di $p^* = \left(\frac{-1}{p}\right) p$. Eleviamola alla potenza $q$ in due modi. Da un lato, $g^q = g \cdot (p^*)^{(q-1)/2}$, e $(p^*)^{(q-1)/2} \equiv \left(\frac{p^*}{q}\right)$ per il criterio di Eulero. Dall'altro lato, la potenza $q$-esima di una somma è la somma delle potenze $q$-esime modulo $q$, il che trasforma $g$ in $\left(\frac{q}{p}\right) g$. Dal confronto si ottiene la legge. Per mantenere ogni passaggio tra gli interi, lavoriamo con il polinomio $G(x)$ invece del numero complesso $g$.

## Potenze modulo q

Due polinomi a coefficienti interi sono congruenti modulo $q$ quando lo sono i loro coefficienti. Prodotti e somme conservano queste congruenze.

::: proposition prop:rcp-frobenius-sum (La potenza $q$-esima di una somma)
Sia $q$ un primo e $A(x)$ un polinomio a coefficienti interi. Allora $A(x)^q \equiv A(x^q) \pmod q$. In particolare $G(x)^q \equiv G(x^q) \pmod q$ per $q$ dispari.
:::

::: proof
Per due polinomi, $(B + C)^q = \sum_{k} \binom{q}{k} B^k C^{q-k}$, e $q \mid \binom{q}{k}$ per $0 < k < q$. Quindi $(B + C)^q \equiv B^q + C^q \pmod q$, e per induzione la potenza $q$-esima di una somma di termini è la somma delle loro potenze $q$-esime. Un termine $c x^a$ soddisfa $(c x^a)^q = c^q x^{aq}$, e $c^q \equiv c$ per il piccolo teorema di Fermat. Quindi $A(x)^q \equiv \sum c_a x^{aq} = A(x^q)$.
:::

## Congruenze modulo q e il polinomio ciclotomico

Ci serve una congruenza che permetta tutte e due le regole insieme: coefficienti modulo $q$ e $\Phi_p(x) = 0$. Scrivi $A \equiv B \pmod{q, \Phi_p}$ quando $A - B = qU + \Phi_p V$ per polinomi $U$, $V$ a coefficienti interi. Questa relazione conserva anche somme e prodotti. Poiché $\Phi_p$ divide $x^p - 1$, una congruenza modulo $x^p - 1$ vale anche modulo $(q, \Phi_p)$, e così pure una congruenza modulo $q$.

::: lemma lem:rcp-constant
Sia $c$ un intero con $c \equiv 0 \pmod{q, \Phi_p}$. Allora $q \mid c$.
:::

::: proof
Scrivi $c = qU + \Phi_p V$ e riduci tutti i coefficienti modulo $q$. Allora $\bar c = \bar\Phi_p \bar V$ come polinomi a coefficienti modulo $q$. Se $\bar V \neq 0$, il suo coefficiente direttore moltiplicato per il coefficiente direttore $1$ di $\Phi_p$ non è $0$ modulo $q$, quindi il secondo membro ha grado almeno $p - 1 \geq 2$. Il primo membro è una costante. Quindi $\bar V = 0$, e allora $\bar c = 0$, cioè $q \mid c$.
:::

## La seconda dimostrazione

::: proof (Seconda dimostrazione della reciprocità quadratica)
Sia $p^* = \left(\frac{-1}{p}\right) p$. Tutte le congruenze qui sotto sono modulo $(q, \Phi_p)$. Per il @thm:rcp-gauss-sum-square, $G(x)^2 \equiv p^*$. Quindi
$$
G(x)^q = G(x) \bigl(G(x)^2\bigr)^{(q-1)/2} \equiv (p^*)^{(q-1)/2} G(x).
$$
Per la @prop:rcp-frobenius-sum e la @prop:rcp-shift con $b = q$,
$$
G(x)^q \equiv G(x^q) \equiv \left(\frac{q}{p}\right) G(x).
$$
Quindi $\bigl((p^*)^{(q-1)/2} - \left(\frac{q}{p}\right)\bigr) G(x) \equiv 0$. Moltiplica per $G(x)$ e usa ancora una volta $G(x)^2 \equiv p^*$:
$$
\Bigl((p^*)^{(q-1)/2} - \left(\frac{q}{p}\right)\Bigr) p^* \equiv 0.
$$
Il primo membro è un intero, quindi $q$ lo divide, per il @lem:rcp-constant. Poiché $q \nmid p^*$, si ha $(p^*)^{(q-1)/2} \equiv \left(\frac{q}{p}\right) \pmod q$. Per il criterio di Eulero il primo membro è $\equiv \left(\frac{p^*}{q}\right)$. Due numeri $\pm 1$ congruenti modulo $q \geq 3$ sono uguali, quindi $\left(\frac{q}{p}\right) = \left(\frac{p^*}{q}\right)$. Questa è la forma breve della legge nella @sec:rcp-statement, con i ruoli di $p$ e $q$ scambiati.
:::

La @fig:rcp-proof-map confronta le due dimostrazioni. La prima è elementare, ma nasconde il motivo della legge. La seconda mostra da dove nasce la legge: $\sqrt{p^*}$ appartiene al campo generato dalle radici dell'unità di ordine $p$. L'elevamento alla potenza $q$ agisce su quel campo in due modi, e i due devono coincidere. Questa idea si estende alle leggi di reciprocità cubica e superiore, ed è l'inizio della teoria algebrica dei numeri.

::: figure fig:rcp-proof-map {fig=t1-rcp-proof-map width=0.95}
Le due dimostrazioni della reciprocità quadratica. In alto: il lemma di Gauss, il lemma di Eisenstein e il conteggio dei punti a coordinate intere in un rettangolo. In basso: la somma di Gauss, il suo quadrato $p^*$, la potenza $q$-esima calcolata in due modi e il confronto con il criterio di Eulero.
:::

::: check chk:rcp-gauss-proof
1. Verifica la @prop:rcp-frobenius-sum per $A(x) = 1 + x$ e $q = 3$.
2. Nella dimostrazione con $p = 3$ e $q = 5$, quanto valgono $p^*$ e $(p^*)^{(q-1)/2}$ modulo 5? Quale simbolo dà la dimostrazione?
:::
