---
title: Riepilogo
source: content/A8-representations-of-finite-groups/04-character-tables/summary.md
source_hash: "fcbe3a3d"
translator: agent
reviewed_by: ""
---

- La tabella dei caratteri è la matrice quadrata dei valori $\chi_i(g_j)$, con i caratteri irriducibili come righe e le classi come colonne (@def:ctab-table).
- Anche le colonne sono ortogonali: $\sum_\chi \chi(g)\overline{\chi(h)}$ vale $|C_G(g)|$ quando $g$ e $h$ sono coniugati e $0$ altrimenti. Quindi la tabella dà le dimensioni delle classi, e una riga mancante si ricava dalle altre (@thm:ctab-column-orthogonality).
- Il nucleo $\ker\chi = \{g : \chi(g) = \chi(1)\}$ si legge dalla riga, e i sottogruppi normali sono le intersezioni dei nuclei. La tabella mostra se $G$ è semplice (@prop:ctab-kernel, @thm:ctab-normal-subgroups, @cor:ctab-simple).
- Il centro è formato dagli elementi per cui $|\chi(g)| = \chi(1)$ per ogni $\chi$, e $G'$ è l'intersezione dei nuclei dei caratteri lineari (@prop:ctab-centre, @prop:ctab-derived).
- I caratteri di $G$ che hanno $N$ nel nucleo sono i sollevamenti dei caratteri di $G/N$ (@prop:ctab-lift).
- Le tabelle di $G \times H$ sono i prodotti delle tabelle, e $D_4$ e $Q_8$ hanno la stessa tabella (@prop:ctab-direct-product, @prop:ctab-d4-q8).
- La tabella di $A_5$ contiene gli elementi $\varphi = (1 + \sqrt{5})/2$ e $1 - \varphi$, e mostra di nuovo che $A_5$ è semplice (@thm:ctab-a5).
- Le costanti di classe $a_{ijk}$ contano le soluzioni di $xy = g_k$ in due classi, e la tabella le fornisce. Le coppie che commutano sono $k|G|$ (@thm:ctab-class-constants, @prop:ctab-commuting-pairs).
- Le matrici di classe commutano, e i loro autovettori comuni danno le righe. Il metodo di Dixon funziona modulo un primo $p \equiv 1 \pmod e$ e ricostruisce i valori esatti (@alg:ctab-dixon, @alg:ctab-check).
- La tabella non dà gli ordini degli elementi né le applicazioni delle potenze, e $D_4$ e $Q_8$ lo dimostrano (@sec:ctab-limits).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $U_{\chi C}$ | la tabella pesata, $\chi(g_C)$ per la radice quadrata della dimensione di $C$ diviso l'ordine di $G$, una matrice unitaria | @sec:ctab-columns |
| $\ker\chi$ | il nucleo di un carattere $\chi$, gli elementi $g$ con $\chi(g) = \chi(1)$ | @sec:ctab-kernels |
| $\tilde{\chi}$ | il sollevamento $\psi$ composto con $G \to G/N$ di un carattere $\psi$ di $G/N$ | @sec:ctab-kernels |
| $\varphi$ | il numero aureo $(1 + \sqrt{5})/2$ | @sec:ctab-small |
| $a_{ijk}$ | la costante di classe, il coefficiente di $z_k$ in $z_i z_j$ | @sec:ctab-class-algebra |
