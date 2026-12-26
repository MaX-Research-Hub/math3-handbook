---
title: Oltre 15
source: content/A3-groups/12-small-groups/07-cls-beyond.md
source_hash: "303a1fad"
translator: agent
reviewed_by: ""
---

L'ordine 16 ha quattordici gruppi, e la @fig:cls-counts mostra come il numero di gruppi di ordine $n$ fa un salto alle potenze di 2. Questa sezione espone ciò che si sa sugli ordini $p^3$ e 16, e sugli ordini maggiori. Mostra anche dove il profilo degli ordini non basta più.

::: figure fig:cls-counts {fig=a3-cls-counts width=0.95}
Il numero di gruppi di ordine $n$ per $n = 1, \dots, 32$. La parte inferiore blu di ogni barra conta i gruppi abeliani, dalla @prop:fab-count-p-power, mentre la parte superiore arancione conta gli altri. Le barre più alte si trovano in corrispondenza di $n = 16$ (14 gruppi), $n = 24$ (15 gruppi) e $n = 32$ (51 gruppi).
:::

## Ordine p al cubo

Per $p = 2$, il @thm:cls-order-eight ha trovato cinque gruppi di ordine $p^3$: tre abeliani, $D_4$ e $Q_8$. Il conteggio è lo stesso per ogni primo.

::: proposition prop:cls-p-cubed (Gruppi di ordine $p$ al cubo)
Sia $p$ un primo. Esistono esattamente cinque gruppi di ordine $p^3$ a meno di isomorfismo. Tre sono abeliani: $\mathbb{Z}/p^3$, $\mathbb{Z}/p^2 \times \mathbb{Z}/p$ e $(\mathbb{Z}/p)^3$. Per $p = 2$ gli altri due sono $D_4$ e $Q_8$. Per $p$ dispari, uno è il gruppo $U_3(\mathbb{F}_p)$ delle matrici $3 \times 3$ unitriangolari, in cui ogni elemento tranne $e$ ha ordine $p$. L'altro è il prodotto semidiretto $\mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$ con $\varphi_1(x) = (1 + p) x$, che ha elementi di ordine $p^2$.
:::

Non dimostriamo questo risultato qui. La parte abeliana è la @prop:fab-count-p-power con $p(3) = 3$. Il gruppo delle matrici è il gruppo dell'@exr:act-heisenberg e della @def:syl-unitriangular. Hölder determinò i gruppi di ordine $p^3$ nel 1893, insieme agli ordini $p^4$, $p q^2$ e $p q r$ [@holder1893]. L'@exr:cls-p-cubed abbozza la dimostrazione per $p$ dispari.

## Ordine 16

I quattordici gruppi di ordine 16 comprendono i cinque gruppi abeliani $\mathbb{Z}/16$, $\mathbb{Z}/8 \times \mathbb{Z}/2$, $\mathbb{Z}/4 \times \mathbb{Z}/4$, $\mathbb{Z}/4 \times (\mathbb{Z}/2)^2$ e $(\mathbb{Z}/2)^4$, uno per ogni partizione di 4. Tra gli altri ci sono $D_4 \times \mathbb{Z}/2$, $Q_8 \times \mathbb{Z}/2$ e i tre prodotti semidiretti $\mathbb{Z}/8 \rtimes \mathbb{Z}/2$ del Capitolo 7 che non sono abeliani, uno dei quali è $D_8$. Un altro esempio mostra che il profilo degli ordini non basta a questo ordine.

::: example ex:cls-sixteen (Due gruppi con lo stesso profilo)
Sia $G = \mathbb{Z}/4 \rtimes_\varphi \mathbb{Z}/4$ con $\varphi_1(x) = -x$. Scriviamo $x = (1, 0)$ e $y = (0, 1)$, così che $y x y^{-1} = x^{-1}$ e ogni elemento sia $x^i y^j$.

1. Se $j$ è dispari, allora $(x^i y^j)^2 = x^i x^{-i} y^{2j} = y^2$, quindi gli 8 elementi $x^i y^j$ con $j$ dispari hanno ordine 4.
2. L'elemento $y^2$ agisce come identità, quindi gli 8 elementi $x^i y^j$ con $j$ pari formano un sottogruppo isomorfo a $\mathbb{Z}/4 \times \mathbb{Z}/2$. Ha tre elementi di ordine 2 e quattro di ordine 4.

Quindi $G$ ha il profilo $1{:}1 \ 2{:}3 \ 4{:}12$. Il gruppo abeliano $\mathbb{Z}/4 \times \mathbb{Z}/4$ ha lo stesso profilo: un elemento ha ordine al più 2 esattamente quando entrambe le componenti appartengono a $\{0, 2\}$. Ma $\mathbb{Z}/4 \times \mathbb{Z}/4$ è abeliano e $G$ non lo è, quindi non sono isomorfi. Il centro di $G$ è $\{e, x^2, y^2, x^2 y^2\}$, e il centro di $\mathbb{Z}/4 \times \mathbb{Z}/4$ contiene tutti i 16 elementi.
:::

Quindi la @prop:cls-profiles-differ non vale all'ordine 16, il primo ordine dopo l'intervallo della tabella. I test del pacchetto `smallgroups` verificano l'esempio: trovano lo stesso profilo e centri diversi. Per distinguere i gruppi a ordini maggiori si aggiungono altri invarianti, come il centro, il numero di sottogruppi o i profili dei quozienti. Il test dell'@alg:cls-isomorphic risolve ogni singolo caso.

## Ordini maggiori

I conteggi crescono rapidamente alle potenze di 2. Ci sono 51 gruppi di ordine 32, 267 di ordine 64, 2328 di ordine 128, 56092 di ordine 256 e 10494213 di ordine 512. Per l'ordine 1024 il conteggio è circa $4{,}9 \cdot 10^{10}$. Questi valori corrispondono alla sequenza A000001 dell'On-Line Encyclopedia of Integer Sequences.

Besche, Eick e O'Brien hanno costruito i gruppi di ogni ordine fino a 2000 al calcolatore [@besche2002]. I loro risultati costituiscono la libreria di gruppi piccoli dei sistemi di algebra computazionale GAP e Magma, che elenca i gruppi di ogni ordine fino a 2000 tranne 1024. In questi sistemi si possono chiedere i gruppi di ordine 24 e ottenerli tutti e 15.

::: check chk:cls-beyond
1. Quanti gruppi abeliani di ordine 32 esistono? Di ordine 24?
2. In $\mathbb{Z}/4 \rtimes \mathbb{Z}/4$ come nell'@ex:cls-sixteen, dimostra che $x$ e $y$ non commutano.
3. Dimostra che $1 + p$ ha ordine $p$ in $U(p^2)$, sviluppando $(1 + p)^k$ con il teorema binomiale.
:::
