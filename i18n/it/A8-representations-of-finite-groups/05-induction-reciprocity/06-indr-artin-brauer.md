---
title: I teoremi di Artin e Brauer
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/06-indr-artin-brauer.md
source_hash: "cd1d17f6"
translator: agent
reviewed_by: ""
---

I sottogruppi ciclici sono i sottogruppi più semplici, poiché i loro caratteri sono noti. Ogni carattere di $G$ si può scrivere con caratteri indotti da sottogruppi ciclici? Prendiamo $G = V_4$. I suoi sottogruppi ciclici sono $1$ e tre sottogruppi $\langle a \rangle$ di ordine $2$, e ogni carattere indotto da essi ha grado pari. Quindi il carattere banale non è una combinazione intera di essi. Con coefficienti razionali lo è:
$$ 1 = \tfrac{1}{2}\Bigl(\sum_{a \ne 1}\operatorname{Ind}_{\langle a \rangle}^{V_4}1 - \operatorname{Ind}_1^{V_4}1\Bigr), $$
poiché la somma vale $6$ in $1$ e $2$ altrove, e $\operatorname{Ind}_1 1$ vale $4$ in $1$ e $0$ altrove.

## Teorema di Artin

::: theorem thm:indr-artin (Teorema di induzione di Artin) {lean="none: Artin's induction theorem is not in Mathlib, and its proof is long and left to a later pass"}
Sia $\chi$ un carattere di $G$. Allora $|G|\chi$ è una combinazione intera di caratteri $\operatorname{Ind}_A^G\lambda$, dove $A$ è un sottogruppo ciclico di $G$ e $\lambda$ è un carattere lineare di $A$. Quindi $\chi$ è una combinazione razionale di tali caratteri.
:::

Chiamiamo questo risultato **teorema di induzione di Artin**. La dimostrazione costruisce prima il carattere banale, e poi moltiplica per $\chi$.

::: proof
Per un gruppo ciclico $A$, sia $\theta_A(x) = |A|$ se $x$ genera $A$, e $\theta_A(x) = 0$ altrimenti. Per $B \le A$ e $x \in A$, la formula delle classi dà $\operatorname{Ind}_B^A\theta_B(x) = [A : B]\theta_B(x)$ quando $x \in B$, e $0$ altrimenti, poiché $A$ è abeliano. Questo vale $|A|$ esattamente quando $x$ genera $B$. Ogni $x$ genera esattamente un sottogruppo di $A$, quindi
$$ |A| \cdot 1_A = \sum_{B \le A}\operatorname{Ind}_B^A\theta_B. $$
Mostriamo che $\theta_A \in R(A)$ per induzione su $|A|$. Per $A = 1$, $\theta_A = 1$. In generale, $\theta_A = |A| \cdot 1_A - \sum_{B < A}\operatorname{Ind}_B^A\theta_B$, e ogni termine sta in $R(A)$, poiché $\operatorname{Ind}$ manda caratteri in caratteri.

Ora sia $g \in G$. Per definizione, $\operatorname{Ind}_A^G\theta_A(g)$ è il numero di $x \in G$ tali che $x^{-1}gx$ generi $A$. Per ogni $x$, l'elemento $x^{-1}gx$ genera esattamente un sottogruppo ciclico. Quindi
$$ |G| \cdot 1_G = \sum_{A}\operatorname{Ind}_A^G\theta_A, $$
con la somma sui sottogruppi ciclici di $G$. Moltiplichiamo per $\chi$ e usiamo la @prop:indr-push-pull:
$$ |G|\chi = \sum_A \operatorname{Ind}_A^G(\theta_A \cdot \operatorname{Res}\chi). $$
Ogni $\theta_A \cdot \operatorname{Res}\chi$ appartiene a $R(A)$, poiché un prodotto di caratteri è un carattere. Ogni elemento di $R(A)$ è una combinazione intera di caratteri lineari di $A$, per il @thm:rgal-abelian-degree-one. Poiché $\operatorname{Ind}$ è lineare, la tesi segue.
:::

La @fig:indr-artin segue la dimostrazione per $\operatorname{sgn}$ su $S_3$. Sui sottogruppi di ordine $2$, $\theta_{C_2} \cdot \operatorname{Res}\operatorname{sgn} = 0, -2$ è $\varepsilon - 1$. Su $C_3$, $\theta_{C_3} = 0, 3, 3$ è $2 - \lambda - \bar\lambda$, e lì $\operatorname{sgn} = 1$. I cinque caratteri indotti hanno somma $6\operatorname{sgn}$.

::: figure fig:indr-artin {fig=a8-indr-artin width=0.95}
La dimostrazione del teorema di Artin per $\chi = \operatorname{sgn}$ di $S_3$, sulle classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$. Ogni istogramma è un termine $\operatorname{Ind}_A(\theta_A \cdot \operatorname{Res}\operatorname{sgn})$: $6, 0, 0$ da $A = 1$, tre volte $0, -2, 0$ dai sottogruppi di ordine $2$, e $0, 0, 6$ da $C_3$. La loro somma è $6, -6, 6 = 6\operatorname{sgn}$.
:::

## Teorema di Brauer

I denominatori nel teorema di Artin non si possono evitare con i sottogruppi ciclici, come mostra $V_4$. Brauer dimostrò che una famiglia leggermente più ampia di sottogruppi dà coefficienti interi. Un gruppo $E$ è **elementare** se $E = C \times P$, dove $P$ è un $p$-gruppo per un primo $p$ e $C$ è ciclico di ordine primo rispetto a $p$.

::: theorem thm:indr-brauer (Teorema di induzione di Brauer) {lean="none: Brauer's induction theorem is not in Mathlib, and its proof is long and left to a later pass"}
Ogni carattere di $G$ è una combinazione intera di caratteri $\operatorname{Ind}_E^G\lambda$, dove $E$ è un sottogruppo elementare di $G$ e $\lambda$ è un carattere lineare di $E$.
:::

Chiamiamo questo risultato **teorema di induzione di Brauer**, e non lo dimostriamo qui. Una dimostrazione si trova in [@serre1977, Capitolo 10]. L'@exr:indr-brauer-reduction compie il primo passo: riduce il teorema al carattere banale, e a un primo alla volta.

I coefficienti possono essere negativi, quindi il teorema scrive $\chi$ come carattere virtuale, non come somma. Per $V_4$, il gruppo stesso è elementare, e $1 = \operatorname{Ind}_{V_4}^{V_4}1$. Per $S_3$, i sottogruppi $C_2$ e $C_3$ sono elementari, e
$$ \operatorname{sgn} = \operatorname{Ind}_{C_2}^{S_3}\varepsilon - \operatorname{Ind}_{C_3}^{S_3}\lambda = (3, -1, 0) - (2, 0, -1). $$

Sia $m$ l'esponente di $G$. I caratteri lineari dei sottogruppi assumono valori in $\mathbb{Q}(\zeta_m)$. Il teorema di Brauer implica che ogni rappresentazione di $G$ è equivalente a una con tutti gli elementi delle matrici in $\mathbb{Q}(\zeta_m)$ [@serre1977, Sezione 12.3].

::: check chk:indr-artin-brauer
1. Dimostra che $S_3$ non è elementare.
2. Sia $C_4 = \langle g \rangle$, e sia $\lambda_2(g) = -1$. Dimostra che $\theta_{C_4} = 2 \cdot 1 - 2\lambda_2$.
3. Nella dimostrazione del teorema di Artin, perché $\operatorname{Ind}_B^A\theta_B$ appartiene a $R(A)$ quando $\theta_B \in R(B)$?
:::
