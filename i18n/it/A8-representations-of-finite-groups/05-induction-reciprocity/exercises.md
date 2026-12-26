---
title: Esercizi
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/exercises.md
source_hash: "ce4b0f23"
translator: agent
reviewed_by: ""
---

::: exercise exr:indr-c3-trivial {level=1}
Calcola $\operatorname{Ind}_{C_3}^{S_3}1$ con la formula delle classi, scomponilo e confronta con la @fig:indr-reciprocity.
:::

::: exercise exr:indr-regular {level=1}
Dimostra che $\operatorname{Ind}_1^G 1$ è il carattere regolare, e usa la reciprocità per dimostrare che ogni $\chi \in \operatorname{Irr}(G)$ vi compare $\chi(1)$ volte.
:::

::: exercise exr:indr-s4-d4 {level=1}
Sia $D_4 = \langle r, s \rangle \le S_4$ con $r = (1\ 2\ 3\ 4)$ e $s = (1\ 3)$. Sulle sue classi $1$, $r^2$, $\{r, r^3\}$, $\{(1\ 3), (2\ 4)\}$, $\{(1\ 2)(3\ 4), (1\ 4)(2\ 3)\}$, esso ha i caratteri $\lambda_1 = 1, 1, 1, -1, -1$, $\lambda_2 = 1, 1, -1, 1, -1$, $\lambda_3 = 1, 1, -1, -1, 1$ e $\rho = 2, -2, 0, 0, 0$, oltre a $1$. Restringi i cinque caratteri irriducibili di $S_4$ a $D_4$ e trova i caratteri indotti dei cinque caratteri di $D_4$.
:::

::: exercise exr:indr-gl2-lines {level=1}
Sia $q = 2$. Dimostra che $\mathrm{GL}_2(\mathbb{F}_2)$ agisce fedelmente sulle $3$ rette di $\mathbb{F}_2^2$, e che quindi è $S_3$, e che $\pi - 1$ è il carattere del piano.
:::

::: exercise exr:indr-transitivity-modules {level=2}
Siano $K \le H \le G$ e sia $W$ un $\mathbb{C}[K]$-modulo. Costruisci un isomorfismo $\mathbb{C}[G] \otimes_{\mathbb{C}[H]}(\mathbb{C}[H] \otimes_{\mathbb{C}[K]} W) \cong \mathbb{C}[G] \otimes_{\mathbb{C}[K]} W$ di $\mathbb{C}[G]$-moduli.
:::

::: exercise exr:indr-push-pull-modules {level=2}
Sia $W$ una rappresentazione di $H$ e $V$ una di $G$. Dimostra che $g \otimes (w \otimes v) \mapsto (g \otimes w) \otimes gv$ induce un isomorfismo $\operatorname{Ind}(W \otimes \operatorname{Res}V) \cong \operatorname{Ind}W \otimes V$.
:::

::: exercise exr:indr-rank-reciprocity {level=2}
Supponiamo che $G$ agisca transitivamente su $X$ e su $Y$, con caratteri di permutazione $\pi_X$ e $\pi_Y$, e sia $H$ lo stabilizzatore di un punto di $X$. Dimostra che $\langle \pi_X, \pi_Y \rangle$ è il numero di orbite di $G$ su $X \times Y$, e anche il numero di orbite di $H$ su $Y$. Calcolalo per $S_4$ sui vertici e sugli spigoli.
:::

::: exercise exr:indr-dihedral {level=2}
Sia $n$ pari. Trova i quattro caratteri lineari di $D_n$, e dimostra che gli $\operatorname{Ind}\lambda_k$ per $k = 1, \dots, n/2 - 1$ sono distinti e irriducibili. Dimostra che questi sono tutti i caratteri irriducibili di $D_n$.
:::

::: exercise exr:indr-affine-p {level=2}
Sia $p$ un primo, e sia $F$ il gruppo delle applicazioni $x \mapsto ax + b$ su $\mathbb{Z}/p$ con $a \ne 0$. Trova le sue classi, e dimostra che i suoi caratteri irriducibili sono $p - 1$ caratteri lineari e un carattere di grado $p - 1$, indotto dalle traslazioni.
:::

::: exercise exr:indr-q8 {level=2}
Costruisci la tabella dei caratteri di $Q_8$. Trova quattro caratteri lineari da $Q_8/\{\pm 1\}$, e induci un carattere lineare fedele di $\langle i \rangle$.
:::

::: exercise exr:indr-compute {level=2 compute=true}
Costruisci $S_5$ come permutazioni di $\{1, \dots, 5\}$ e la sua azione sulle $10$ coppie $\{i, j\}$. Usa `induce.PermRank` per trovare il carattere di permutazione e il rango. Scomponilo in $1$, il carattere $\chi_4 = \pi - 1$ dei vertici, e un ulteriore carattere irriducibile $\chi_5$, e verifica che $\chi_5$ abbia norma $1$. Fai lo stesso per $A_5$ che agisce per coniugio sui suoi $6$ sottogruppi di ordine $5$, e verifica che il rango sia $2$.
:::

::: exercise exr:indr-lean-char-tensor {level=2 lean=true}
Mathlib scrive il prodotto tensoriale delle rappresentazioni $\rho$ e $\sigma$ come `ρ.tprod σ`. Dimostra che il suo carattere è il prodotto dei caratteri, come usato nella @prop:indr-push-pull, con `Representation.char_tensor`.

```lean
import Mathlib.RepresentationTheory.Character

example {k G V W : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [AddCommGroup W] [Module k W] [FiniteDimensional k V] [FiniteDimensional k W]
    (ρ : Representation k G V) (σ : Representation k G W) (g : G) :
    (ρ.tprod σ).character g = ρ.character g * σ.character g := by
  sorry
```
:::

::: lean exr:indr-lean-char-tensor
:::

::: exercise exr:indr-doubly-transitive-commutant {level=3}
Supponiamo che $G$ agisca transitivamente su $X$ con rango $r$. Dimostra che le matrici $T$ su $\mathbb{C}X$ che commutano con $G$ sono quelle con $T_{gx, gy} = T_{x, y}$, e che esse formano uno spazio di dimensione $r$. Deduci la @prop:indr-rank dalla @prop:chor-hom-dim.
:::

::: exercise exr:indr-artin-span {level=3}
Dimostra senza il teorema di Artin che i caratteri $\operatorname{Ind}_A^G\lambda$, per $A$ ciclico e $\lambda$ lineare, generano le funzioni di classe di $G$ su $\mathbb{C}$. Usa la reciprocità su una funzione di classe ortogonale a tutti essi.
:::

::: exercise exr:indr-function-character {level=3}
Calcola direttamente il carattere del modello funzionale $F$ della @prop:indr-function-model. Usa i sottospazi $F_i$ delle funzioni a supporto contenuto in $Hg_i^{-1}$, e trova la traccia di $g$ su $F_i$ quando $g$ manda $F_i$ in sé stesso.
:::

::: exercise exr:indr-normal-restriction {level=3}
Sia $H$ normale in $G$ e $\psi \in \operatorname{Irr}(H)$. Per $g \in G$ poni $\psi^g(h) = \psi(g^{-1}hg)$. Dimostra che $\operatorname{Res}\operatorname{Ind}\psi = \sum_i \psi^{g_i}$ con la somma sui rappresentanti delle classi laterali, e che $\operatorname{Ind}\psi$ è irriducibile esattamente quando $\psi^g \ne \psi$ per ogni $g \notin H$. Verifica ciò con $D_n$ e $F_{20}$.
:::

::: exercise exr:indr-brauer-reduction {level=4 source=brauer1947}
Sia $V$ l'insieme delle combinazioni intere dei caratteri virtuali $\operatorname{Ind}_E^G\varphi$, con $E$ elementare e $\varphi \in R(E)$.

1. Dimostra che $V$ è un ideale dell'anello $R(G)$.
2. Dimostra che $|G| \cdot 1 \in V$.
3. Supponi che per ogni primo $p$ che divide $|G|$ esista un intero $m_p$ primo con $p$ tale che $m_p \cdot 1 \in V$. Dimostra che $V = R(G)$.
4. Ogni carattere irriducibile di un gruppo elementare è indotto da un carattere lineare di un sottogruppo [@serre1977, Sezione 8.5]. Deduci il @thm:indr-brauer dal punto 3.
:::

::: exercise exr:indr-frobenius-1898 {level=4 source=frobenius1898}
Frobenius definì $\operatorname{Ind}\psi$ mediante la formula della @def:indr-induced-character, senza moduli.

1. Dimostra dalla reciprocità che $\operatorname{Ind}\psi$ è un carattere quando $\psi$ è un carattere.
2. Dimostra che $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = [G : H]$ per $\chi \in \operatorname{Irr}(G)$ esattamente quando $\chi$ è $0$ fuori da $H$.
3. Trova un $\chi$ di questo tipo per $A_4 \le S_4$.
:::
