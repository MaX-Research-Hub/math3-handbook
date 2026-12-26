---
title: Gruppi di Frobenius
source: content/A8-representations-of-finite-groups/07-burnside-paqb/06-bpq-frobenius.md
source_hash: "756cd938"
translator: agent
reviewed_by: ""
---

I caratteri dimostrano anche un secondo teorema sulla struttura dei gruppi. In $F_{20}$, le applicazioni $x \mapsto ax$ formano un sottogruppo $H$ di ordine $4$, e i coniugati di $H$, insieme alle traslazioni $x \mapsto x + b$, riempiono $F_{20}$. Le traslazioni formano un sottogruppo normale. Frobenius dimostrò nel 1901 che ciò accade sempre quando i coniugati di un sottogruppo si intersecano solo in $1$ [@frobenius1901].

## La definizione

::: definition def:bpq-frobenius-group (Gruppo di Frobenius)
Un **gruppo di Frobenius** è un gruppo finito $G$ con un sottogruppo $H$, dove $1 \ne H \ne G$ e $H \cap gHg^{-1} = 1$ per ogni $g \in G$ con $g \notin H$. Il sottogruppo $H$ è un **complemento di Frobenius**. L'insieme
$$ N = \Bigl(G \setminus \bigcup_{g \in G} gHg^{-1}\Bigr) \cup \{1\} $$
è il **nucleo di Frobenius**.
:::

::: lean def:bpq-frobenius-group
:::

I gruppi di Frobenius nascono da azioni. Supponiamo che $G$ agisca transitivamente su un insieme $X$ con $|X| > 1$, in modo che nessun elemento diverso da $1$ fissi due punti, e almeno un elemento diverso da $1$ fissi un punto. Sia $H$ lo stabilizzatore di $x \in X$. Per $g \notin H$, il gruppo $gHg^{-1}$ è lo stabilizzatore di $gx \ne x$. Quindi $H \cap gHg^{-1}$ fissa due punti ed è $1$. Allora $G$ è un gruppo di Frobenius, e $N$ è formato da $1$ e dagli elementi che non fissano alcun punto.

1. $S_3$ su tre punti, con $H = \langle (1\ 2) \rangle$. Il nucleo è $A_3$.
2. $A_4$ su quattro punti, con $H = \langle (1\ 2\ 3) \rangle$. Un $3$-ciclo fissa un punto, e $(1\ 2)(3\ 4)$ non ne fissa nessuno. Il nucleo è $V_4$.
3. Le applicazioni $x \mapsto ax + b$ di un campo finito $\mathbb{F}_q$, con $a$ in un sottogruppo $A \ne 1$ di $\mathbb{F}_q^\times$. Un'applicazione con $a \ne 1$ fissa l'unico punto $b/(1 - a)$, e una traslazione con $b \ne 0$ non ne fissa nessuno. Quindi $H = \{x \mapsto ax\}$, e il nucleo è il gruppo delle traslazioni. Per $q = 5$ e $A = \mathbb{F}_5^\times$ questo è $F_{20}$.

La @fig:bpq-frobenius mostra $F_{20}$. La @fig:bpq-a4 mostra $A_4$ come rotazioni di un tetraedro. Lì $H$ ruota attorno all'asse per un vertice, e il nucleo è formato da $1$ e dai mezzi giri attorno ai tre assi per i punti medi di spigoli opposti.

::: figure fig:bpq-frobenius {fig=a8-bpq-frobenius width=0.95}
Il gruppo $F_{20}$ che agisce su $\mathbb{Z}/5$. A sinistra: il pentagono dei cinque punti, con frecce per l'applicazione $x \mapsto 2x$ di $H$, che fissa $0$. Ogni coniugato di $H$ fissa un punto, e le traslazioni non ne fissano nessuno. A destra: i $20$ elementi, ripartiti in $1$, i $3$ elementi diversi da $1$ di ciascuno dei cinque coniugati di $H$, e le $4$ traslazioni diverse da $1$. Con $1$, le traslazioni formano il nucleo $N$ di ordine $5$.
:::

::: figure fig:bpq-a4 {fig=a8-bpq-a4 width=0.7}
Il gruppo $A_4$ come rotazioni di un tetraedro regolare. Il complemento $H$ di ordine $3$ ruota attorno all'asse per il vertice superiore e il centro della faccia opposta. Il nucleo $V_4$ è formato da $1$ e dai tre mezzi giri attorno agli assi per i punti medi di spigoli opposti.
:::

## Contare il nucleo

Sia $G$ un gruppo di Frobenius con il complemento $H$ e il nucleo $N$, e sia $n = [G : H]$. Se $g \notin H$, allora $gHg^{-1} \cap H = 1 \ne H$, quindi $g$ non normalizza $H$. Quindi $N_G(H) = H$, e $H$ ha $n$ coniugati. Due di essi, $xHx^{-1} \ne yHy^{-1}$, si intersecano in $1$, poiché $y^{-1}x \notin H$. Quindi i coniugati contengono $n(|H| - 1)$ elementi diversi da $1$, e
$$ |N| = |G| - n(|H| - 1) = n . $$
Quindi $|N||H| = |G|$, e $N \cap H = 1$. Ma non è chiaro che $N$ sia chiuso per prodotto.

::: theorem thm:bpq-frobenius-kernel (Teorema di Frobenius) {lean="none: Frobenius's theorem on the kernel is not in Mathlib, and its proof by characters is long and left to a later pass"}
Il nucleo $N$ di un gruppo di Frobenius $G$ con complemento $H$ è un sottogruppo normale, con $G = NH$ e $N \cap H = 1$.
:::

::: proof
Sia dapprima $\beta$ una funzione di classe su $H$, e calcoliamo $\operatorname{Ind}_H^G\beta$ mediante la @def:indr-induced-character. Sia $h \in H$ con $h \ne 1$. Se $x^{-1}hx \in H$, allora $x^{-1}hx \in H \cap x^{-1}Hx$ non è $1$, quindi $x \in H$. Quindi la somma è estesa a $x \in H$, ciascuno con il termine $\beta(h)$, e $\operatorname{Ind}_H^G\beta(h) = \beta(h)$. Un elemento $g \ne 1$ di $N$ non ha coniugati in $H$, quindi $\operatorname{Ind}_H^G\beta(g) = 0$.

Sia $\psi \in \operatorname{Irr}(H)$, e poniamo
$$ \theta = \operatorname{Ind}_H^G\bigl(\psi - \psi(1)1_H\bigr) + \psi(1)1_G . $$
Questa è una differenza di caratteri per il @thm:indr-induced-character. In $1$ assume il valore $n \cdot 0 + \psi(1) = \psi(1)$. In $h \in H$ con $h \ne 1$, assume il valore $\psi(h) - \psi(1) + \psi(1) = \psi(h)$. Su $N$ assume il valore $\psi(1)$. Ciascun elemento diverso da $1$ appartiene a $N$ o a un coniugato di $H$. Su $N$ la somma di $|\theta|^2$ è $n\psi(1)^2$. Su ciascun coniugato di $H$, senza $1$, è $|H| - \psi(1)^2$, poiché $\langle \psi, \psi \rangle = 1$. Quindi
$$ \sum_{g \in G} |\theta(g)|^2 = n\psi(1)^2 + n\bigl(|H| - \psi(1)^2\bigr) = |G| , $$
e $\langle \theta, \theta \rangle = 1$. Poiché $\theta(1) > 0$, $\theta$ è irriducibile per la @prop:chor-virtual-irreducible. Chiamiamolo $\theta_\psi$.

Sia $K$ l'intersezione dei nuclei dei $\theta_\psi$, un sottogruppo normale per la @prop:ctab-kernel. Ciascun $\theta_\psi$ vale $\theta_\psi(1)$ su $N$, quindi $N \subseteq K$. Sia $g \notin N$, quindi $g$ è coniugato a un certo $h \in H$ con $h \ne 1$. Se $\psi(h) = \psi(1)$ per ogni $\psi \in \operatorname{Irr}(H)$, allora le colonne di $h$ e $1$ nella tabella dei caratteri di $H$ danno $\sum_\psi \psi(1)\psi(h) = |H| \ne 0$, in contraddizione con il @thm:ctab-column-orthogonality. Quindi $\theta_\psi(h) \ne \theta_\psi(1)$ per un certo $\psi$, e $g \notin K$. Quindi $N = K$. Infine $|NH| = |N||H| = |G|$ poiché $N \cap H = 1$, quindi $G = NH$.
:::

Il **nucleo di Frobenius** è dunque un sottogruppo normale con $H$ come complemento. Per $F_{20}$, sia $\psi$ il carattere di $H \cong C_4$ con $\psi(x \mapsto 2x) = i$. Sulle classi di $1$, $x + 1$, $4x$, $2x$ e $3x$, con le dimensioni $1, 4, 5, 5, 5$, il carattere $\theta_\psi$ assume i valori $1, 1, -1, i, -i$. La sua norma è $(1 + 4 + 5 + 5 + 5)/20 = 1$. È il carattere lineare $\chi_1$ del Capitolo 5, e il suo nucleo è il gruppo delle traslazioni.

I caratteri $\theta_\psi$ valgono $\psi(1)$ su $N$, quindi provengono da $G/N \cong H$. Gli altri caratteri di $G$ richiedono più lavoro. Prendiamo le applicazioni $x \mapsto ax + b$ di $\mathbb{F}_7$ con $a \in \{1, 2, 4\}$, un gruppo di Frobenius di ordine $21$ con $|H| = 3$. I $7$ coniugati di $H$ contengono $7 \cdot 2 = 14$ elementi diversi da $1$, e il nucleo contiene gli altri $21 - 14 = 7$. Il gruppo ha $5$ classi: $\{1\}$, due classi di $3$ traslazioni, e le $7$ applicazioni con $a = 2$ e le $7$ applicazioni con $a = 4$. I tre $\theta_\psi$ sono lineari. Gli altri due caratteri hanno gradi con somma dei quadrati $21 - 3 = 18$, e ciascun grado divide $21$ per il @thm:bpq-degree-divides. Quindi entrambi hanno grado $3$.

La dimostrazione non mostra mai direttamente che un prodotto di due elementi di $N$ appartenga a $N$. Trova $N$ come intersezione di nuclei di caratteri. La condizione sui coniugati di $H$ entra attraverso la norma di $\theta_\psi$. Non si conosce una dimostrazione del teorema di Frobenius senza caratteri. Le dimostrazioni che usano solo la teoria dei gruppi coprono casi speciali, come un complemento risolubile o un complemento di ordine pari.

::: check chk:bpq-frobenius
1. Dimostra che $D_5$ è un gruppo di Frobenius, con una riflessione che genera $H$. Qual è il suo nucleo?
2. $S_4$, che agisce su quattro punti, è un gruppo di Frobenius con $H = S_3$?
3. Per $A_4$ con $H = \langle (1\ 2\ 3) \rangle$, calcola $\theta_\psi$ per $\psi((1\ 2\ 3)) = \omega$.
:::
