---
title: Riepilogo
source: content/A4-rings/07-chinese-remainder-rings/summary.md
source_hash: "68c231ea"
translator: agent
reviewed_by: ""
---

- Due ideali $I$ e $J$ di un anello commutativo sono coprimi quando $I + J = R$, cioè quando $a + b = 1$ per certi $a \in I$ e $b \in J$ (@def:rcrt-coprime). In $\mathbb{Z}$ questo equivale a $\gcd(m, n) = 1$, e in $F[x]$ significa che i due polinomi non hanno fattori comuni. In $\mathbb{Z}[x]$ gli elementi $2$ e $x$ hanno massimo comune divisore $1$, ma $(2)$ e $(x)$ non sono coprimi.
- Ideali massimali distinti sono coprimi, e un ideale coprimo con ciascuno di $J_1, \dots, J_k$ è coprimo con il loro prodotto (@lem:rcrt-coprime-product). Per ideali a due a due coprimi il prodotto coincide con l'intersezione (@prop:rcrt-product-inter).
- Il teorema cinese dei resti: per ideali a due a due coprimi, $R/(I_1 \cdots I_k) \cong R/I_1 \times \dots \times R/I_k$ (@thm:rcrt-crt). La dimostrazione costruisce elementi $e_i$ che sono $1$ modulo $I_i$ e $0$ modulo gli altri ideali. Le loro classi sono idempotenti con $e_i e_j = 0$ e somma $1$. Senza ideali coprimi il teorema non vale: $\mathbb{Z}/4 \not\cong \mathbb{Z}/2 \times \mathbb{Z}/2$.
- Per $R = \mathbb{Z}$ il teorema è il teorema cinese dei resti di F1, come isomorfismo di anelli (@cor:rcrt-f1). Gli elementi $e_i = u_i M/m_i$ risolvono ogni sistema con gli stessi moduli (@alg:rcrt-integers). Per i moduli $3$, $5$, $7$ valgono $70$, $21$ e $15$.
- In un prodotto di anelli, elementi invertibili, ideali e idempotenti sono dati dagli elementi invertibili, ideali e idempotenti dei fattori (@def:rcrt-product-ring, @prop:rcrt-units-product). Un idempotente $e \neq 0, 1$ spezza un anello come $R \cong R/(1 - e) \times R/(e)$ (@prop:rcrt-idempotent-split). Un dominio d'integrità non ha un idempotente di questo tipo.
- Per $F[x]$ e gli ideali $(x - a_i)$ il teorema è l'interpolazione di Lagrange, e gli $e_i$ sono i polinomi della base di Lagrange (@thm:rcrt-interpolation, @alg:rcrt-polynomials). Gli ideali $(x - a_i)^{m_i}$ danno l'interpolazione di Hermite, con valori assegnati delle derivate (@cor:rcrt-hermite).
- Un calcolo in $\mathbb{Z}$ si può eseguire modulo diversi primi e ricostruire alla fine, quando il risultato sta tra $0$ e $M$, oppure tra $-M/2$ e $M/2$. La ricostruzione richiede un multiplo di $k^2$ operazioni a parola per $k$ primi, e il metodo di Garner ricostruisce il numero cifra per cifra.
- Con $n = p_1^{k_1} \cdots p_r^{k_r}$, $(\mathbb{Z}/n)^\times$ è il prodotto dei gruppi $(\mathbb{Z}/p_i^{k_i})^\times$, da cui deriva la formula per $\varphi(n)$. $\mathbb{Z}/n$ ha $2^r$ idempotenti (@prop:rcrt-idempotents-zn). Per $n$ dispari ha $2^r$ radici quadrate di $1$, e le potenze di $2$ aggiungono un fattore $1$, $2$ o $4$ (@prop:rcrt-square-roots).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $I + J = R$ | gli ideali $I$ e $J$ sono coprimi | @sec:rcrt-coprime |
| $R_1 \times \dots \times R_k$ | il prodotto degli anelli $R_1, \dots, R_k$, con le operazioni in ogni componente | @sec:rcrt-products |
| $e_i$ | l'elemento che è $1$ modulo $I_i$ e $0$ modulo gli altri ideali | @sec:rcrt-theorem |
| $R^\times$ | il gruppo degli elementi invertibili di un anello $R$ | @sec:rcrt-products |
| $l_i$ | il polinomio della base di Lagrange relativo al nodo $a_i$ | @sec:rcrt-interpolation |
