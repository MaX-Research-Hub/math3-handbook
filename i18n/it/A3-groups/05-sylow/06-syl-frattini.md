---
title: L'argomento di Frattini
source: content/A3-groups/05-sylow/06-syl-frattini.md
source_hash: "adbbe6c3"
translator: agent
reviewed_by: ""
---

Il secondo teorema ha una breve conseguenza che serve spesso. Sia $H$ un sottogruppo normale di $G$ e $P$ un sottogruppo di Sylow di $H$. Il coniugio per un elemento di $G$ porta $P$ in un altro sottogruppo di Sylow di $H$, e un elemento di $H$ può riportarlo indietro. Quindi ogni elemento di $G$ è il prodotto di un elemento di $H$ per un elemento che normalizza $P$.

::: proposition prop:syl-frattini (L'argomento di Frattini)
Sia $G$ un gruppo finito, $H$ un sottogruppo normale di $G$ e $P$ un $p$-sottogruppo di Sylow di $H$. Allora
$$ G = H \, N_G(P) = \{ hx : h \in H, \ x \in N_G(P) \} . $$ {#eq:syl-frattini}
:::

::: proof
Sia $g \in G$. Poiché $H$ è normale, $gPg^{-1} \subseteq gHg^{-1} = H$. Ha lo stesso ordine di $P$, quindi è un $p$-sottogruppo di Sylow di $H$. Per il @thm:syl-second, applicato al gruppo $H$, esiste $h \in H$ tale che $gPg^{-1} = hPh^{-1}$. Allora $(h^{-1}g) P (h^{-1}g)^{-1} = P$, quindi $x = h^{-1}g$ appartiene a $N_G(P)$, e $g = hx$.
:::

::: example ex:syl-frattini-s4 (L'argomento di Frattini in S4)
Sia $G = S_4$ e $H = A_4$, che è normale di indice 2. Prendi $P = \langle (1\ 2\ 3) \rangle$, un 3-sottogruppo di Sylow di $A_4$. Il suo normalizzatore in $S_4$ è la copia di $S_3$ delle permutazioni che fissano 4, poiché una permutazione che normalizza $P$ deve lasciare invariato l'insieme $\{1, 2, 3\}$ dei punti che $P$ sposta. L'intersezione $A_4 \cap S_3$ è $P$ stesso, di ordine 3. Per la formula del prodotto (@prop:cos-product-formula),
$$ |A_4 \, S_3| = \frac{12 \cdot 6}{3} = 24 = |S_4| , $$
quindi $S_4 = A_4 \, N_{S_4}(P)$, come afferma l'argomento di Frattini (@fig:syl-frattini).
:::

::: figure fig:syl-frattini {fig=a3-syl-frattini width=0.55}
I sottogruppi nell'argomento di Frattini. Il sottogruppo normale $H$ e il normalizzatore $N_G(P)$ danno insieme tutto $G$. La loro intersezione è $N_H(P)$, e $P$ appartiene a entrambi. Per $G = S_4$, $H = A_4$ e $P = \langle (1\ 2\ 3) \rangle$, il normalizzatore è una copia di $S_3$, e $|A_4 S_3| = 12 \cdot 6 / 3 = 24$.
:::

## Normalizzatori dei sottogruppi di Sylow

::: proposition prop:syl-normalizer-self (Il normalizzatore di un normalizzatore)
Sia $P$ un $p$-sottogruppo di Sylow di un gruppo finito $G$, e sia $N = N_G(P)$. Allora $N_G(N) = N$.
:::

::: proof
Sia $M = N_G(N)$. Allora $N$ è normale in $M$, e $P$ è un $p$-sottogruppo di Sylow di $N$, poiché $P \subseteq N$ e $|N|$ divide $|G|$. Per la @prop:syl-frattini, applicata al gruppo $M$ e al suo sottogruppo normale $N$, si ottiene $M = N \, N_M(P)$. Ma $N_M(P) \subseteq N_G(P) = N$. Quindi $M = N N \subseteq N$, e poiché $N \subseteq M$ vale sempre, $M = N$.
:::

Quindi il normalizzatore di un sottogruppo di Sylow coincide con il proprio normalizzatore. In $S_4$ il normalizzatore di un 2-sottogruppo di Sylow è il sottogruppo stesso, una copia di $D_4$, e il normalizzatore di $\langle (1\ 2\ 3) \rangle$ è $S_3$, il cui normalizzatore è di nuovo $S_3$. L'@exr:syl-normalizer-overgroup estende l'enunciato a ogni sottogruppo che contiene $N_G(P)$.

L'argomento prende il nome da [Giovanni Frattini]{.idx}, che lo utilizzò in un articolo del 1885. È un passo standard nello studio dei gruppi finiti ogni volta che compare un sottogruppo di Sylow di un sottogruppo normale.

::: check chk:syl-frattini
1. Nell'@ex:syl-frattini-s4, scrivi la trasposizione $(1\ 4)$ come $hx$ con $h \in A_4$ e $x \in S_3$.
2. Sia $H$ un sottogruppo normale di $G$ con un $p$-sottogruppo di Sylow normale $P$. Dimostra che $P$ è normale in $G$.
3. Che cosa afferma la @prop:syl-frattini quando $H = G$?
:::
