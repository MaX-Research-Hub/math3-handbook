---
title: Ordini p e p al quadrato
source: content/A3-groups/12-small-groups/02-cls-prime-squares.md
source_hash: "4893927b"
translator: agent
reviewed_by: ""
---

C'è un solo gruppo di ordine 1, il gruppo banale $\{e\}$. Per l'ordine 2 c'è un'unica tabella possibile: l'elemento $a \neq e$ deve soddisfare $a^2 = e$, poiché $a^2 = a$ darebbe $a = e$. Per l'ordine 4 ci sono due tabelle. Se qualche elemento ha ordine 4, il gruppo è ciclico. In caso contrario, ogni elemento $g$ soddisfa $g^2 = e$, e un gruppo così è abeliano (@exr:grp-exponent-two). La sua tabella è quella di $\mathbb{Z}/2 \times \mathbb{Z}/2$, i mezzi giri di una scatola attorno ai suoi tre assi. Questa sezione fa lo stesso per ogni primo $p$ e ogni quadrato $p^2$.

## Ordini primi

::: proposition prop:cls-prime (Gruppi di ordine primo)
Sia $p$ un primo. Ogni gruppo di ordine $p$ è isomorfo a $\mathbb{Z}/p$. Il suo profilo degli ordini è $1{:}1 \ p{:}(p-1)$.
:::

::: proof
Sia $|G| = p$. Per il @cor:cos-prime-order, $G$ è ciclico. Sia $g$ un generatore di $G$. L'applicazione $\mathbb{Z}/p \to G$, $k \mapsto g^k$, è ben definita poiché $g^p = e$, è un omomorfismo per le proprietà delle potenze, ed è suriettiva. Entrambi gli insiemi hanno $p$ elementi, quindi è una biiezione. Ogni elemento diverso da $e$ ha ordine $p$, per il teorema di Lagrange.
:::

Quindi gli ordini 2, 3, 5, 7, 11 e 13 danno ciascuno un solo gruppo. Un gruppo di ordine primo non ha sottogruppi tranne $\{e\}$ e sé stesso, poiché l'ordine di un sottogruppo divide $p$.

## Ordini p al quadrato

::: proposition prop:cls-p-squared (Gruppi di ordine $p$ al quadrato)
Sia $p$ un primo. Ogni gruppo di ordine $p^2$ è isomorfo esattamente a uno tra $\mathbb{Z}/p^2$ e $\mathbb{Z}/p \times \mathbb{Z}/p$. I loro profili degli ordini sono
$$ \mathbb{Z}/p^2 : \ 1{:}1 \ \ p{:}(p - 1) \ \ p^2{:}(p^2 - p), \qquad \mathbb{Z}/p \times \mathbb{Z}/p : \ 1{:}1 \ \ p{:}(p^2 - 1). $$ {#eq:cls-p-squared-profiles}
:::

::: proof
Sia $|G| = p^2$. Per il @cor:act-order-p-squared, $G$ è abeliano. Per la @prop:fab-count-p-power ci sono $p(2) = 2$ gruppi abeliani di ordine $p^2$, uno per ciascuna delle partizioni $2$ e $1 + 1$, ovvero $\mathbb{Z}/p^2$ e $\mathbb{Z}/p \times \mathbb{Z}/p$. Il profilo di $\mathbb{Z}/p^2$ deriva dalla @prop:cos-phi-sum: ci sono $\varphi(p) = p - 1$ elementi di ordine $p$ e $\varphi(p^2) = p^2 - p$ di ordine $p^2$. In $\mathbb{Z}/p \times \mathbb{Z}/p$ ogni elemento $x$ soddisfa $px = 0$, quindi ogni elemento diverso da $0$ ha ordine $p$. I due profili sono diversi, poiché solo il primo ha elementi di ordine $p^2$.
:::

Per $p = 2$ i due gruppi di ordine 4 sono $\mathbb{Z}/4$, con profilo $1{:}1 \ 2{:}1 \ 4{:}2$, e $\mathbb{Z}/2 \times \mathbb{Z}/2$, con profilo $1{:}1 \ 2{:}3$. Il secondo è spesso chiamato il gruppo di Klein $V_4$. Si incontra in molte forme:

- le simmetrie di un rettangolo che non è un quadrato: l'identità, il mezzo giro e le due riflessioni rispetto agli assi;
- le rotazioni di una scatola con tre spigoli di lunghezza diversa: l'identità e i mezzi giri attorno ai suoi tre assi;
- il gruppo $U(8) = \{1, 3, 5, 7\}$, in cui $3^2 = 5^2 = 7^2 = 1$;
- il sottogruppo $\{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ di $A_4$.

Il gruppo $U(5) = \{1, 2, 3, 4\}$ è l'altro: $2^2 = 4$, quindi $2$ ha ordine 4, e $U(5) \cong \mathbb{Z}/4$.

Per $p = 3$ i due gruppi di ordine 9 sono $\mathbb{Z}/9$, con profilo $1{:}1 \ 3{:}2 \ 9{:}6$, e $\mathbb{Z}/3 \times \mathbb{Z}/3$, con profilo $1{:}1 \ 3{:}8$. Il secondo è il gruppo delle traslazioni di una griglia $3 \times 3$ in cui si esce da un bordo e si rientra dal bordo opposto.

La dimostrazione ha usato l'equazione delle classi, tramite il @cor:act-order-p-squared, per mostrare che $G$ è abeliano. Per $p = 2$ il ragionamento all'inizio di questa sezione dà il risultato senza usarla. Anche per $p = 3$ c'è un secondo ragionamento, sugli elementi. Un gruppo di ordine 9 senza elementi di ordine 9 ha otto elementi di ordine 3, in quattro sottogruppi di ordine 3, e l'@exr:cls-order-nine mostra che è abeliano.

::: check chk:cls-prime-squares
1. Trova il profilo degli ordini di $\mathbb{Z}/25$ e di $\mathbb{Z}/5 \times \mathbb{Z}/5$.
2. $U(10)$ è isomorfo a $\mathbb{Z}/4$ o a $\mathbb{Z}/2 \times \mathbb{Z}/2$? E $U(12)$?
3. Quanti sottogruppi di ordine $p$ ha $\mathbb{Z}/p \times \mathbb{Z}/p$?
:::
