---
title: Teoria di Clifford
source: content/A8-representations-of-finite-groups/06-mackey-theory/04-mck-clifford.md
source_hash: "3b99d76a"
translator: agent
reviewed_by: ""
---

Nella Sezione 6.3 abbiamo indotto da un sottogruppo normale. Questa sezione procede nella direzione opposta: restringe una rappresentazione irriducibile di $G$ a un sottogruppo normale $N$. La risposta ha una forma rigida, e riduce i caratteri irriducibili di $G$ a quelli di un sottogruppo compreso tra $N$ e $G$.

In tutta la sezione, $N$ è un sottogruppo normale di $G$. Per la Sezione 6.2, $G$ agisce sui caratteri di $N$ tramite $({}^g\theta)(n) = \theta(g^{-1}ng)$, e permuta $\operatorname{Irr}(N)$.

## Il gruppo d'inerzia

::: definition def:mck-inertia (Gruppo d'inerzia)
Sia $\theta \in \operatorname{Irr}(N)$. Il **gruppo d'inerzia di un carattere** $\theta$ è il suo stabilizzatore
$$ I_G(\theta) = \{g \in G : {}^g\theta = \theta\}. $$
:::

::: lean def:mck-inertia
:::

Il gruppo d'inerzia è un sottogruppo, e contiene $N$, poiché ${}^n\theta = \theta$ per $n \in N$. Per il teorema orbita-stabilizzatore, $\theta$ ha esattamente $[G : I_G(\theta)]$ coniugati distinti.

Per $\chi \in \operatorname{Irr}(G)$ e $\theta \in \operatorname{Irr}(N)$, diciamo che $\chi$ sta sopra $\theta$ quando $\langle \operatorname{Res}_N\chi, \theta \rangle \ne 0$, e scriviamo $\operatorname{Irr}(G \mid \theta)$ per l'insieme di questi $\chi$.

## Teorema di Clifford

::: theorem thm:mck-clifford (Teorema di Clifford) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
Sia $\chi \in \operatorname{Irr}(G)$ e sia $\theta$ una componente irriducibile di $\operatorname{Res}_N\chi$. Siano $\theta_1 = \theta, \theta_2, \dots, \theta_t$ i coniugati distinti di $\theta$ rispetto a $G$. Allora
$$ \operatorname{Res}_N\chi = e\,(\theta_1 + \theta_2 + \dots + \theta_t), $$
dove $e = \langle \operatorname{Res}_N\chi, \theta \rangle$ e $t = [G : I_G(\theta)]$. In particolare, $\chi(1) = et\,\theta(1)$.
:::

Chiamiamo questo il **teorema di Clifford**. Le componenti della restrizione formano un'orbita di $G$, e hanno tutte la stessa molteplicità.

::: proof
Per $g \in G$, la funzione $\operatorname{Res}_N\chi$ soddisfa $\chi(g^{-1}ng) = \chi(n)$, quindi ${}^g(\operatorname{Res}_N\chi) = \operatorname{Res}_N\chi$. La sostituzione $n \mapsto g^{-1}ng$ è una biiezione di $N$, quindi
$$ \langle \operatorname{Res}_N\chi, {}^g\theta \rangle = \frac{1}{|N|}\sum_{n \in N}\chi(n)\overline{\theta(g^{-1}ng)} = \frac{1}{|N|}\sum_{m \in N}\chi(m)\overline{\theta(m)} = e. $$
Quindi ogni coniugato $\theta_i$ compare con molteplicità $e$.

Resta da mostrare che ogni componente irriducibile $\varphi$ di $\operatorname{Res}_N\chi$ è un coniugato di $\theta$. Per il @thm:indr-frobenius-reciprocity, $\chi$ è una componente di $\operatorname{Ind}_N^G\theta$, quindi $\varphi$ è una componente di $\operatorname{Res}_N\operatorname{Ind}_N^G\theta$. Applichiamo il @thm:mck-formula con $H = K = N$. Poiché $N$ è normale, $NsN = sN$, quindi le classi laterali doppie sono le classi laterali di $N$, e $N \cap sNs^{-1} = N$. Dunque
$$ \operatorname{Res}_N\operatorname{Ind}_N^G\theta = \sum_{sN \in G/N}{}^s\theta, $$
e $\varphi = {}^s\theta$ per un certo $s$. Infine, $t = [G : I_G(\theta)]$ per il teorema orbita-stabilizzatore, e i gradi danno $\chi(1) = et\,\theta(1)$.
:::

Ecco un primo esempio. In $A_4$, sia $N = V_4$, con i quattro caratteri lineari $1, \mu_1, \mu_2, \mu_3$. Il coniugio per $(1\ 2\ 3)$ permuta ciclicamente le tre doppie trasposizioni, quindi permuta ciclicamente $\mu_1, \mu_2, \mu_3$. Dunque $I_{A_4}(\mu_1) = V_4$ e $t = 3$. Il carattere $\psi$ di grado $3$ si restringe a $V_4$ come $3, -1, -1, -1$, che è $\mu_1 + \mu_2 + \mu_3$, con $e = 1$.

In $S_4$ con lo stesso $N = V_4$, il gruppo $S_4/V_4 \cong S_3$ permuta $\mu_1, \mu_2, \mu_3$ in tutti i modi (@fig:mck-clifford). Il gruppo d'inerzia di $\mu_1$ ha ordine $8$, quindi $t = 3$. Entrambi i caratteri $\chi_3$ e $\chi_3'$ si restringono a $\mu_1 + \mu_2 + \mu_3$. Il carattere $\chi_2 = 2, 0, 2, -1, 0$ vale $2$ su $V_4$, quindi $\operatorname{Res}\chi_2 = 2 \cdot 1$, con $t = 1$ e $e = 2$. La molteplicità $e$ può essere maggiore di $1$.

::: figure fig:mck-clifford {fig=a8-mck-clifford width=0.85}
I quattro caratteri lineari di $V_4$, con i loro valori sulle tre doppie trasposizioni. Il gruppo $S_3 \cong S_4/V_4$ fissa il carattere banale e permuta gli altri tre in tutti i modi, quindi ci sono due orbite. Il gruppo d'inerzia di $\mu_1$ è $V_4 \rtimes \langle (1\ 2) \rangle$, un gruppo diedro di ordine $8$.
:::

## La corrispondenza di Clifford

Sia $\theta \in \operatorname{Irr}(N)$ e $I = I_G(\theta)$. I caratteri di $G$ sopra $\theta$ provengono da quelli del gruppo più piccolo $I$.

::: proposition prop:mck-clifford-correspondence (La corrispondenza di Clifford) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
L'applicazione $\eta \mapsto \operatorname{Ind}_I^G\eta$ è una biiezione da $\operatorname{Irr}(I \mid \theta)$ su $\operatorname{Irr}(G \mid \theta)$.
:::

::: proof
Sia $t = [G : I]$, e siano $\theta_1, \dots, \theta_t$ i coniugati di $\theta$. Sia $\eta \in \operatorname{Irr}(I \mid \theta)$. Poiché $\theta$ è invariante in $I$, il @thm:mck-clifford per $N \le I$ dà $\operatorname{Res}_N\eta = f\theta$ con $f \ge 1$. Applichiamo il @thm:mck-formula a $\operatorname{Res}_N\operatorname{Ind}_I^G\eta$. Poiché $N \subseteq I$ e $N$ è normale, $NsI = sI$ e $N \cap sIs^{-1} = N$. Dunque
$$ \operatorname{Res}_N\operatorname{Ind}_I^G\eta = \sum_{sI \in G/I}{}^s(f\theta) = f(\theta_1 + \dots + \theta_t), $$
dato che le classi laterali $sI$ danno ogni coniugato di $\theta$ una volta sola.

Sia $\chi$ una componente irriducibile di $\operatorname{Ind}\eta$. Per reciprocità, $\eta$ è una componente di $\operatorname{Res}_I\chi$, quindi $\operatorname{Res}_N\chi$ contiene $f\theta$. Per il @thm:mck-clifford, $\operatorname{Res}_N\chi = e(\theta_1 + \dots + \theta_t)$ con $e \ge f$. Ma $\chi$ è una parte di $\operatorname{Ind}\eta$, quindi $e \le f$. Dunque $\operatorname{Res}_N\chi = \operatorname{Res}_N\operatorname{Ind}\eta$ e $\chi(1) = \operatorname{Ind}\eta(1)$. Perciò $\operatorname{Ind}\eta = \chi$ è irriducibile e sta sopra $\theta$.

Per l'iniettività, scriviamo $\operatorname{Res}_I\chi = \eta + \beta$ con $\beta$ un carattere o $0$. Allora $\operatorname{Res}_N\beta = e(\theta_2 + \dots + \theta_t)$ non contiene $\theta$. Quindi $\eta$ è l'unica componente di $\operatorname{Res}_I\chi$ sopra $\theta$. Se $\operatorname{Ind}\eta' = \chi$ per un certo $\eta' \in \operatorname{Irr}(I \mid \theta)$, allora per reciprocità $\eta'$ è una componente di questo tipo, e $\eta' = \eta$.

Per la suriettività, sia $\chi \in \operatorname{Irr}(G \mid \theta)$. Una certa componente irriducibile $\eta$ di $\operatorname{Res}_I\chi$ ha $\theta$ nella sua restrizione a $N$, quindi $\eta \in \operatorname{Irr}(I \mid \theta)$. Per reciprocità $\chi$ è una componente di $\operatorname{Ind}\eta$, che è irriducibile. Dunque $\chi = \operatorname{Ind}\eta$.
:::

Quindi il problema per $G$ sopra $\theta$ diventa il problema per $I$ sopra $\theta$, dove $\theta$ è invariante. Quando $I = N$, l'insieme $\operatorname{Irr}(N \mid \theta)$ è $\{\theta\}$, e $\operatorname{Ind}\theta$ è irriducibile. Questo è di nuovo la @prop:mck-normal-criterion.

## Sottogruppi di indice due

::: corollary cor:mck-index-two (Restrizione a un sottogruppo di indice 2) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
Sia $N$ di indice $2$ in $G$, sia $\varepsilon$ il carattere lineare di $G$ con nucleo $N$, e sia $\chi \in \operatorname{Irr}(G)$. Allora $\operatorname{Res}_N\chi$ è irriducibile, oppure è la somma di due caratteri irriducibili coniugati distinti di grado $\chi(1)/2$. Il secondo caso vale esattamente quando $\chi = 0$ fuori da $N$, cioè quando $\chi\varepsilon = \chi$.
:::

::: proof
Spezziamo la somma in $\langle \chi, \chi \rangle_G = 1$ tra $N$ e il suo complemento:
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_N = \frac{2}{|G|}\sum_{n \in N}|\chi(n)|^2 = 2 - \frac{2}{|G|}\sum_{g \notin N}|\chi(g)|^2. $$
Per il @thm:mck-clifford il primo membro è $e^2t$. È al più $2$, quindi $e = 1$ e $t \in \{1, 2\}$. Se $t = 1$, la restrizione è irriducibile. Se $t = 2$, essa è $\theta_1 + \theta_2$ con $\theta_1(1) = \theta_2(1)$, e la norma $2$ significa che $\chi = 0$ fuori da $N$. Viceversa, se $\chi = 0$ fuori da $N$, la norma è $2$, quindi $t = 2$. Poiché $\varepsilon = -1$ fuori da $N$, questo equivale a $\chi\varepsilon = \chi$.
:::

Per $S_4$ e $A_4$, il carattere $\chi_2 = 2, 0, 2, -1, 0$ vale $0$ nelle classi dispari di $(1\ 2)$ e $(1\ 2\ 3\ 4)$. Quindi si spezza, in $\lambda + \bar\lambda$. Il carattere $\chi_3$ vale $1$ in $(1\ 2)$, quindi resta irriducibile, come $\psi$. È lo schema del Capitolo 5. Per $S_5$ e $A_5$, sia $V$ la rappresentazione di grado $4$ con carattere $\pi - 1$, e prendiamo il carattere di $\Lambda^2 V$, di grado $6$. Sulle classi di $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3\ 4)$ e $(1\ 2\ 3\ 4\ 5)$, esso ha i valori $6, 0, -2, 0, 0, 0, 1$, e la sua norma è $1$. Vale $0$ nelle tre classi dispari, quindi si spezza nei due caratteri di grado $3$ di $A_5$ (@thm:ctab-a5).

::: check chk:mck-clifford
1. Sia $N$ abeliano e normale, e sia $\chi \in \operatorname{Irr}(G)$. Dimostra che $\chi(1) = et$ nel teorema di Clifford.
2. Trova $I_{D_4}(\lambda_1)$ per $N = C_4 = \langle r \rangle$ in $D_4$.
3. Quali caratteri irriducibili di $S_3$ si spezzano su $A_3$?
:::
