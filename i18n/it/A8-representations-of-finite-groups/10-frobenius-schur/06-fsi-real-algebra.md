---
title: L'algebra di gruppo reale e l'indice di Schur
source: content/A8-representations-of-finite-groups/10-frobenius-schur/06-fsi-real-algebra.md
source_hash: "e1463c0d"
translator: agent
reviewed_by: ""
---

## Moduli reali e loro complessificazioni

Per il @thm:msk-maschke, $\mathbb{R}[G]$ è semisemplice. In A6 abbiamo trovato $\mathbb{R}[S_3] \cong \mathbb{R} \times \mathbb{R} \times M_2(\mathbb{R})$ (@prop:artw-cs3) e $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$ (@prop:artw-rq8). I tre tipi spiegano i fattori.

Per una rappresentazione reale $W$ poniamo $W_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} W$. Una base reale di $W$ è una base complessa di $W_{\mathbb{C}}$ con le stesse matrici, quindi i caratteri coincidono. Le applicazioni equivarianti $U \to W$ risolvono le equazioni lineari $f\rho_U(g) = \rho_W(g)f$, che hanno coefficienti reali. Le soluzioni complesse di un sistema lineare reale sono le combinazioni complesse di quelle reali. Quindi
$$ \operatorname{Hom}_{\mathbb{C}G}(U_{\mathbb{C}}, W_{\mathbb{C}}) \cong \mathbb{C} \otimes_{\mathbb{R}} \operatorname{Hom}_{\mathbb{R}G}(U, W) , $$ {#eq:fsi-hom-complex}
e per $U = W$ questo è un isomorfismo di algebre.

::: theorem thm:fsi-real-wedderburn (L'algebra di gruppo reale) {lean="none: Mathlib has the Wedderburn-Artin theorem but not the decomposition of the real group algebra of a finite group, and the proof is left to a later pass"}
Siano $\chi_1, \dots, \chi_a$ i caratteri irriducibili di $G$ di tipo reale e $\psi_1, \dots, \psi_b$ quelli di tipo quaternionico, e siano $\{\theta_1, \overline{\theta_1}\}, \dots, \{\theta_c, \overline{\theta_c}\}$ le coppie di tipo complesso. Allora
$$ \mathbb{R}[G] \cong \prod_{s = 1}^{a} M_{\chi_s(1)}(\mathbb{R}) \times \prod_{t = 1}^{b} M_{\psi_t(1)/2}(\mathbb{H}) \times \prod_{u = 1}^{c} M_{\theta_u(1)}(\mathbb{C}) . $$
:::

::: proof
Per il @thm:artw-artin-wedderburn, $\mathbb{R}[G] \cong \prod_i M_{n_i}(D_i)$, dove $W_i$ varia sui moduli semplici, $n_i$ è il numero di copie di $W_i$ in $\mathbb{R}[G]$, e $D_i$ è l'anello opposto dell'algebra a divisione $E_i = \operatorname{End}_{\mathbb{R}G}(W_i)$. Per il @thm:csa-frobenius, $E_i$ è $\mathbb{R}$, $\mathbb{C}$ o $\mathbb{H}$, e ciascuna di queste è isomorfa al proprio anello opposto, tramite la coniugazione nel caso di $\mathbb{H}$. Per un $W$ semplice con $E = \operatorname{End}(W)$, l'@eq:fsi-hom-complex dà $\operatorname{End}(W_{\mathbb{C}}) \cong \mathbb{C} \otimes E$. Se $W_{\mathbb{C}} \cong \bigoplus_k V_k^{m_k}$ con $V_k$ irriducibili distinti, questa ha dimensione $\sum_k m_k^2$.

Se $E = \mathbb{R}$, allora $\sum m_k^2 = 1$, quindi $W_{\mathbb{C}}$ è irriducibile. Ha matrici reali, quindi è di tipo reale.

Se $E = \mathbb{C}$, allora $\sum m_k^2 = 2$, quindi $W_{\mathbb{C}} = V_1 \oplus V_2$ con $V_1 \not\cong V_2$. L'applicazione $c(z \otimes w) = \overline{z} \otimes w$ è antilineare, commuta con $G$ e fissa esattamente $W$. Quindi $c(V_1)$ è una sottorappresentazione con carattere $\overline{\chi_{V_1}}$. Se $\chi_{V_1}$ fosse reale, allora $c(V_1) = V_1$, e $W \cap V_1$ sarebbe una sottorappresentazione reale di $W$. Contiene $v + c(v)$ e $i(v - c(v))$ per $v \in V_1$, quindi non è $0$, e non è $W$, poiché $W$ genera $W_{\mathbb{C}}$. Questo è impossibile, dato che $W$ è semplice. Quindi $V_1$ è di tipo complesso, e $\chi_{V_2} = \overline{\chi_{V_1}}$.

Se $E = \mathbb{H}$, allora $\operatorname{End}(W_{\mathbb{C}}) \cong \mathbb{C} \otimes \mathbb{H} \cong M_2(\mathbb{C})$ per la @prop:csa-h-tensor-c. Questa algebra non è commutativa, quindi $W_{\mathbb{C}} \cong V \oplus V$, e $V$ ha carattere reale $\frac{1}{2}\chi_W$.

Ogni irriducibile $V$ compare in $\mathbb{C}[G] = \bigoplus_i (W_i)_{\mathbb{C}}^{n_i}$, e per l'@eq:fsi-hom-complex compare in un solo $(W_i)_{\mathbb{C}}$. Se $V$ è di tipo reale, allora $V = U_{\mathbb{C}}$ con $U$ semplice e $\operatorname{End}(U) = \mathbb{R}$. Quindi il $V$ del caso $E = \mathbb{H}$ è di tipo quaternionico, e i tre casi corrispondono ai tre tipi. Per il @thm:msk-regular, $V$ compare $\chi_V(1)$ volte in $\mathbb{C}[G]$. Quindi $n_i = \chi_V(1)$ nei primi due casi e $2n_i = \chi_V(1)$ nel terzo.
:::

Per $Q_8$ questo dà $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$, come in A6, e $\mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C})$ (@fig:fsi-real-algebra). Inoltre $\mathbb{R}[C_3] \cong \mathbb{R} \times \mathbb{C}$, con $\mathbb{C}$ che agisce sul piano della @fig:fsi-rotation. Per $A_4$ si ottiene $\mathbb{R}[A_4] \cong \mathbb{R} \times \mathbb{C} \times M_3(\mathbb{R})$, e $12 = 1 + 2 + 9$.

::: figure fig:fsi-real-algebra {fig=a8-fsi-real-algebra width=0.95}
I blocchi di $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$ (in alto) e $\mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C})$ (in basso). Su $\mathbb{C}$ il blocco $\mathbb{H}$ di $\psi$ diventa $M_2(\mathbb{C})$.
:::

## Le forme reali sono uniche

Una **forma reale** di $V$ è una rappresentazione reale $U$ con $U_{\mathbb{C}} \cong V$. Sia $V$ irriducibile di tipo reale, con due forme reali $\rho, \rho' : G \to \mathrm{GL}_n(\mathbb{R})$, ed estendiamole ad omomorfismi di algebre $f, f' : \mathbb{R}[G] \to M_n(\mathbb{R})$. L'idempotente $e_\chi$ del @thm:chor-central-idempotents è reale, e $f$ e $f'$ lo mandano in $1$. Quindi $f(x) = f(e_\chi x)$, e analogamente per $f'$. L'ideale $A = e_\chi\mathbb{R}[G]$ è il fattore $M_n(\mathbb{R})$ del @thm:fsi-real-wedderburn relativo a $\chi$, poiché $e_\chi$ e l'identità di quel fattore agiscono allo stesso modo su ogni rappresentazione irriducibile. Per il teorema di Skolem-Noether (@thm:csa-skolem-noether) per $f$ e $f'$ su $A$, esiste $u \in \mathrm{GL}_n(\mathbb{R})$ tale che $f'(x) = uf(x)u^{-1}$ su $A$. Con $x = e_\chi g$ si ottiene $\rho'(g) = u\rho(g)u^{-1}$.

## L'indice di Schur

Su un sottocampo $F$ di $\mathbb{C}$, può succedere che una rappresentazione non si possa scrivere con matrici su $F$, anche quando $F$ contiene i valori del suo carattere. Schur misurò questa difficoltà con un intero [@schur1906].

::: definition def:fsi-schur-index (Indice di Schur)
Sia $\chi$ un carattere irriducibile di $G$, e sia $F \subseteq \mathbb{C}$ un campo che contiene tutti i valori di $\chi$. L'**indice di Schur** $m_F(\chi)$ è il più piccolo $m \ge 1$ tale che $m\chi$ sia il carattere di una rappresentazione su $F$.
:::

::: lean def:fsi-schur-index
:::

Un $m$ di questo tipo esiste, e $m_F(\chi) \le \chi(1)$. Infatti $\chi(g^{-1}) = \overline{\chi(g)} \in F$, quindi $e_\chi \in F[G]$. L'ideale sinistro $F[G]e_\chi$ è una rappresentazione su $F$. Su $\mathbb{C}$ diventa $\mathbb{C}[G]e_\chi$, che contiene $\chi(1)$ copie di $V$ per il @thm:chor-central-idempotents e il @thm:msk-regular. Schur dimostrò che $m_F(\chi)$ divide $\chi(1)$ [@schur1906].

Per un $\chi$ a valori reali, $m_{\mathbb{R}}(\chi)$ è $1$ per il tipo reale e $2$ per il tipo quaternionico, dove $W_{\mathbb{C}} \cong V \oplus V$. Per $F \subseteq \mathbb{R}$, $m_F(\chi) \ge m_{\mathbb{R}}(\chi)$.

Prendiamo $\psi$ di $Q_8$ e $F = \mathbb{Q}$. Poiché $\nu(\psi) = -1$, si ha $m_{\mathbb{Q}}(\psi) \ge 2$. I quaternioni razionali $a + bi + cj + dk$ con $a, b, c, d \in \mathbb{Q}$ formano una rappresentazione di $Q_8$ su $\mathbb{Q}$ di dimensione $4$, con $Q_8$ che agisce per moltiplicazione a sinistra. La moltiplicazione a sinistra per $-1$ ha traccia $-4$, e per $\pm i$, $\pm j$, $\pm k$ ha traccia $0$. Quindi il suo carattere è $2\psi$, e $m_{\mathbb{Q}}(\psi) = 2$. Su $\mathbb{Q}(i)$ le matrici $\sigma$ della @sec:fsi-opening danno $m_{\mathbb{Q}(i)}(\psi) = 1$.

## Campi finiti

Sia $k$ un campo finito la cui caratteristica non divide $|G|$. Per il @thm:msk-maschke e il @thm:artw-artin-wedderburn, $k[G] \cong \prod_i M_{n_i}(D_i)$ con anelli a divisione finiti $D_i$. Per il piccolo teorema di Wedderburn (@thm:csa-little-wedderburn), ogni $D_i$ è un campo. Quindi non compare niente di simile ad $\mathbb{H}$, e in questo senso ogni indice di Schur su un campo finito è $1$. Per esempio, prendiamo $Q_8$ dentro $\mathrm{SL}_2(\mathbb{F}_3)$, come nelle pagine iniziali. Le sue matrici $1$, $i$, $j$, $k$ generano $M_2(\mathbb{F}_3)$, e $\mathbb{F}_3[Q_8] \cong \mathbb{F}_3^4 \times M_2(\mathbb{F}_3)$.

::: check chk:fsi-real-algebra
1. Scrivi $\mathbb{R}[C_4]$ come prodotto di campi.
2. Verifica che nel @thm:fsi-real-wedderburn la somma delle dimensioni è $|G|$.
3. Trova $m_{\mathbb{R}}(\chi)$ per ogni carattere irriducibile $\chi$ di $Q_8$.
:::
