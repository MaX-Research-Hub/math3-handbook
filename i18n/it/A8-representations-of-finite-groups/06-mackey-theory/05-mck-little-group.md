---
title: Il metodo del piccolo gruppo
source: content/A8-representations-of-finite-groups/06-mackey-theory/05-mck-little-group.md
source_hash: "e5b63d86"
translator: agent
reviewed_by: ""
---

Molti gruppi di questo libro sono prodotti semidiretti $G = A \rtimes H$ con $A$ abeliano: i gruppi diedrali, $A_4$, $S_4$, $F_{20}$ e i gruppi affini. Per essi la corrispondenza di Clifford diventa una ricetta completa. I caratteri di $A$ sono lineari, e $H$ li permuta. Ogni orbita, insieme ai caratteri irriducibili del suo stabilizzatore, dà caratteri irriducibili di $G$.

## Il metodo

Sia $A$ un sottogruppo normale abeliano di $G$, e $H$ un sottogruppo con $A \cap H = 1$ e $AH = G$. Per il @thm:sdp-internal-semidirect, $G \cong A \rtimes H$, e ogni $g \in G$ è $ah$ per esattamente una coppia $a \in A$, $h \in H$. Sia $\hat A = \operatorname{Irr}(A)$, un insieme di $|A|$ caratteri lineari (@thm:rgal-abelian-degree-one, @thm:chor-basis). Il gruppo $H$ agisce su $\hat A$ tramite ${}^h\lambda(a) = \lambda(h^{-1}ah)$, e ogni elemento di $A$ fissa ogni $\lambda$, poiché $A$ è abeliano. Quindi $I_G(\lambda) = AH_\lambda$, dove $H_\lambda$ è lo stabilizzatore di $\lambda$ in $H$.

::: theorem thm:mck-little-group (Il metodo del piccolo gruppo) {lean="none: Mathlib has no Clifford theory, and the proof is left to a later pass"}
Sia $G = A \rtimes H$ con $A$ abeliano. Siano $\lambda_1, \dots, \lambda_r$ rappresentanti delle orbite di $H$ su $\hat A$. Sia $H_i$ lo stabilizzatore di $\lambda_i$ in $H$, e sia $G_i = AH_i$.

1. La funzione $\tilde\lambda_i(ah) = \lambda_i(a)$, per $a \in A$ e $h \in H_i$, è un carattere lineare di $G_i$.
2. Per $\rho \in \operatorname{Irr}(H_i)$, sia $\tilde\rho(ah) = \rho(h)$ su $G_i$. Allora $\theta_{i, \rho} = \operatorname{Ind}_{G_i}^G(\tilde\lambda_i\tilde\rho)$ è irriducibile, di grado $[H : H_i]\rho(1)$.
3. Ogni carattere irriducibile di $G$ è $\theta_{i, \rho}$ per esattamente una coppia $(i, \rho)$.
:::

I sottogruppi $H_i$ sono i piccoli gruppi, e il teorema è il **metodo del piccolo gruppo**. Risale a Wigner e a Mackey [@serre1977, Sezione 8.2].

::: proof
Per il punto 1, siano $a, a' \in A$ e $h, h' \in H_i$. Allora $(ah)(a'h') = a(ha'h^{-1}) \cdot hh'$, e $\lambda_i(ha'h^{-1}) = {}^{h^{-1}}\lambda_i(a') = \lambda_i(a')$, poiché $h^{-1} \in H_i$. Quindi $\tilde\lambda_i$ è moltiplicativa. La funzione $\tilde\rho$ è il sollevamento di $\rho$ lungo $G_i \to G_i/A \cong H_i$, quindi è irriducibile per la @prop:ctab-lift.

Per la Sezione 6.4, $I_G(\lambda_i) = G_i$. Per la @prop:mck-clifford-correspondence, basta mostrare che $\rho \mapsto \tilde\lambda_i\tilde\rho$ è una biiezione da $\operatorname{Irr}(H_i)$ su $\operatorname{Irr}(G_i \mid \lambda_i)$. Poiché $|\tilde\lambda_i(g)| = 1$, la norma di $\tilde\lambda_i\tilde\rho$ è la norma $1$ di $\tilde\rho$. Quindi $\tilde\lambda_i\tilde\rho$ è irriducibile, e la sua restrizione ad $A$ è $\rho(1)\lambda_i$. L'applicazione è iniettiva, poiché $\tilde\lambda_i$ non ha zeri. Sia $\eta \in \operatorname{Irr}(G_i \mid \lambda_i)$. Il carattere $\lambda_i$ è invariante in $G_i$, quindi $\operatorname{Res}_A\eta = e\lambda_i$ per il @thm:mck-clifford. Allora $\eta' = \eta\overline{\tilde\lambda_i}$ è irriducibile, e $\eta'(a) = e = \eta'(1)$ per $a \in A$. Quindi $A \subseteq \ker\eta'$ (@def:ctab-kernel), e $\eta' = \tilde\rho$ per un certo $\rho \in \operatorname{Irr}(H_i)$ per la @prop:ctab-lift. Dunque $\eta = \tilde\lambda_i\tilde\rho$.

Per il punto 3, sia $\chi \in \operatorname{Irr}(G)$. Un certo $\lambda \in \hat A$ è una componente di $\operatorname{Res}_A\chi$. Per il @thm:mck-clifford le componenti formano un'orbita, quindi $\chi$ sta sopra esattamente un $\lambda_i$. Allora $\chi = \theta_{i, \rho}$ per esattamente un $\rho$, per la biiezione qui sopra.
:::

Il conteggio dei gradi torna. L'orbita di $\lambda_i$ ha $[H : H_i]$ elementi, quindi
$$ \sum_{i, \rho}\theta_{i, \rho}(1)^2 = \sum_i [H : H_i]^2\sum_{\rho}\rho(1)^2 = \sum_i [H : H_i]^2|H_i| = |H|\sum_i [H : H_i] = |H|\,|A|, $$
che è $|G|$, come richiede il @cor:chor-sum-squares.

## Quattro esempi

Gruppi diedrali. Qui $D_n = C_n \rtimes \langle s \rangle$, e $s$ manda $\lambda_k$ in $\lambda_{-k}$ (Sezione 6.3). Per $n$ dispari, le orbite sono $\{\lambda_0\}$ e $(n - 1)/2$ coppie. Il carattere fisso $\lambda_0$ ha piccolo gruppo $C_2$, che dà $2$ caratteri lineari, e ogni coppia dà un carattere di grado $2$. Per $n$ pari, anche $\lambda_{n/2}$ è fisso. Questo dà $4$ caratteri lineari e $(n - 2)/2$ di grado $2$. Per $n = 6$, $4 + 2 \cdot 4 = 12$.

Il gruppo $A_4 = V_4 \rtimes \langle (1\ 2\ 3) \rangle$. Le orbite su $\hat V_4$ sono $\{1\}$ e $\{\mu_1, \mu_2, \mu_3\}$ (Sezione 6.4). La prima ha piccolo gruppo $C_3$, con $3$ caratteri lineari, e questi danno $1, \lambda, \bar\lambda$. La seconda ha piccolo gruppo $1$, e dà $\operatorname{Ind}_{V_4}^{A_4}\mu_1 = \psi$ di grado $3$.

Il gruppo $S_4 = V_4 \rtimes S_3$, con $S_3$ stabilizzatore del punto $4$. L'orbita $\{1\}$ ha piccolo gruppo $S_3$, i cui caratteri $1, \operatorname{sgn}$ e il carattere di grado $2$ si sollevano in $1$, $\operatorname{sgn}$ e $\chi_2$. L'orbita $\{\mu_1, \mu_2, \mu_3\}$ ha un piccolo gruppo di ordine $2$, e i suoi due caratteri danno due caratteri di grado $3 \cdot 1 = 3$, che sono $\chi_3$ e $\chi_3'$. I gradi sono $1, 1, 2, 3, 3$, la tabella del Capitolo 4.

Il gruppo $F_{20} = T \rtimes C_4$, con $C_4 = \{x \mapsto ax\}$. Come nella Sezione 6.3, $x \mapsto ax$ manda il carattere $\theta_c(x \mapsto x + b) = \zeta^{cb}$ in $\theta_{c/a}$. Per $a = 2$ questo è $c \mapsto 3c$, il ciclo $1 \to 3 \to 4 \to 2 \to 1$ (@fig:mck-little-group). L'orbita $\{\theta_0\}$ dà i $4$ caratteri lineari di $C_4$, e l'orbita degli altri quattro caratteri ha piccolo gruppo $1$. Dà un carattere di grado $4$.

::: figure fig:mck-little-group {fig=a8-mck-little-group width=0.8}
I cinque caratteri $\theta_c$ di $T \cong C_5$, collocati nei valori $\theta_c(x \mapsto x + 1) = \zeta^c$ sulla circonferenza goniometrica. L'elemento $x \mapsto 2x$ di $F_{20}$ manda $\theta_c$ in $\theta_{3c}$, e le frecce mostrano questo $4$-ciclo. Quindi $C_4$ ha due orbite: $\{\theta_0\}$, con piccolo gruppo $C_4$, e gli altri quattro caratteri, con piccolo gruppo $1$.
:::

## Il gruppo affine di un campo finito

Sia $F$ un campo finito con $q$ elementi. Il **gruppo affine** $\operatorname{Aff}(F)$ è il gruppo delle applicazioni $x \mapsto ax + b$ di $F$, con $a \ne 0$, di ordine $q(q - 1)$. Le traslazioni formano un sottogruppo normale abeliano $A \cong (F, +)$, e le applicazioni $x \mapsto ax$ formano un complemento $H \cong F^{\times}$.

::: proposition prop:mck-affine-group (Il gruppo affine) {lean="none: the statement lists the irreducible characters of the affine group of a finite field, which needs the little group method and is left to a later pass"}
Sia $q \ge 3$. Il gruppo $\operatorname{Aff}(F)$ ha $q - 1$ caratteri lineari, che valgono $1$ sulle traslazioni, e un ulteriore carattere irriducibile $\psi_{q-1}$, di grado $q - 1$. Il suo valore è $q - 1$ in $1$, $-1$ in ogni traslazione $x \mapsto x + b$ con $b \ne 0$, e $0$ in ogni applicazione con $a \ne 1$.
:::

::: proof
Sia $\tau$ un carattere lineare di $(F, +)$ diverso da $1$. Esiste poiché $|\hat A| = q \ge 2$. Per $c \in F$ poniamo $\tau_c(b) = \tau(cb)$. Se $\tau_c = \tau_{c'}$ con $c \ne c'$, allora $\tau((c - c')b) = 1$ per ogni $b$, e $(c - c')b$ percorre $F$, quindi $\tau = 1$. Questo è falso. Dunque i $q$ caratteri $\tau_c$ sono distinti, e $\hat A = \{\tau_c : c \in F\}$.

Sia $h$ l'applicazione $x \mapsto ax$, e $t_b$ l'applicazione $x \mapsto x + b$. Allora $h^{-1}t_bh = t_{a^{-1}b}$, quindi ${}^h\tau_c = \tau_{c/a}$. Le orbite di $H$ sono $\{\tau_0\}$, con piccolo gruppo $H$, e l'insieme dei $q - 1$ caratteri $\tau_c$ con $c \ne 0$, con piccolo gruppo $1$. Per il @thm:mck-little-group, la prima orbita dà i $q - 1$ caratteri lineari del gruppo abeliano $H$, sollevati a $G$. La seconda dà $\psi_{q-1} = \operatorname{Ind}_A^G\tau_1$, di grado $q - 1$.

Per i valori, $A$ è normale, quindi $\psi_{q-1} = 0$ fuori da $A$ per il @thm:indr-induced-character. Le applicazioni $x \mapsto ax$ rappresentano le classi laterali di $A$, quindi per la forma sulle classi laterali $(\ast)$ della Sezione 6.2,
$$ \psi_{q-1}(t_b) = \sum_{a \ne 0}\tau(a^{-1}b) = \sum_{c \ne 0}\tau(c) = -1 \qquad (b \ne 0), $$
poiché $\sum_{c \in F}\tau(c) = |F|\langle \tau, 1 \rangle = 0$.
:::

Per $q = 5$ questa è di nuovo la tabella di $F_{20}$. Per $q = 7$, $\operatorname{Aff}(\mathbb{Z}/7)$ ha ordine $42$, con $6$ caratteri lineari e uno di grado $6$, e $6 \cdot 1 + 36 = 42$. Il gruppo agisce sui $7$ punti di $\mathbb{Z}/7$ (@fig:mck-affine). Lo stabilizzatore di $0$ è $H$, ed esso agisce sugli altri $6$ punti come $F^{\times}$ agisce su sé stesso, senza punti fissi. Quindi l'azione è doppiamente transitiva, e $\psi_6 = \pi - 1$ per il @thm:indr-doubly-transitive.

::: figure fig:mck-affine {fig=a8-mck-affine width=0.95}
Il gruppo affine di $\mathbb{Z}/7$ che agisce sui $7$ punti. A sinistra: la traslazione $x \mapsto x + 1$ sposta ogni punto, in un $7$-ciclo. A destra: l'applicazione $x \mapsto 3x$ fissa $0$ e sposta gli altri sei punti nel ciclo $1 \to 3 \to 2 \to 6 \to 4 \to 5 \to 1$, poiché $3$ genera $(\mathbb{Z}/7)^{\times}$.
:::

::: check chk:mck-little-group
1. Usa il metodo del piccolo gruppo per trovare i gradi dei caratteri irriducibili di $D_4$.
2. Sia $G = A \times H$ un prodotto diretto con $A$ abeliano. Quali sono le orbite e i piccoli gruppi?
3. Quanti caratteri irriducibili ha $\operatorname{Aff}(F)$? Confronta con il suo numero di classi.
:::
