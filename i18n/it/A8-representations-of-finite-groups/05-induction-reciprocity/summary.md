---
title: Riepilogo
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/summary.md
source_hash: "901af860"
translator: agent
reviewed_by: ""
---

- La restrizione conserva lo spazio e dimentica gli elementi esterni a $H$, e $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H \le [G : H]$ per $\chi$ irriducibile (@def:indr-restriction, Sezione 5.1).
- La rappresentazione indotta ha matrici monomiali a blocchi, e il suo carattere è $\operatorname{Ind}\psi(g) = \frac{1}{|H|}\sum_x \psi^{\circ}(x^{-1}gx)$, oppure $\frac{|G|}{|H||C|}\sum_{h \in C \cap H}\psi(h)$ su una classe $C$ (@thm:indr-induced-character).
- Reciprocità di Frobenius: $\langle \operatorname{Ind}\psi, \varphi \rangle_G = \langle \psi, \operatorname{Res}\varphi \rangle_H$ (@thm:indr-frobenius-reciprocity). Quindi $\operatorname{Ind}(\psi \cdot \operatorname{Res}\varphi) = \operatorname{Ind}\psi \cdot \varphi$, e ogni $\chi$ irriducibile compare in un certo $\operatorname{Ind}\psi$ (@prop:indr-push-pull, @cor:indr-constituent).
- Un carattere di permutazione è $\operatorname{Ind}_H^G 1$, la sua norma è il rango, e $\pi - 1$ è irriducibile esattamente per le azioni doppiamente transitive (@prop:indr-rank, @thm:indr-doubly-transitive).
- L'induzione da sottogruppi abeliani limita i gradi con l'indice e fornisce le tabelle di $A_4$, $S_4$, $D_n$ e $F_{20}$ (@prop:indr-abelian-subgroup).
- Ogni carattere è una combinazione razionale di caratteri indotti da sottogruppi ciclici (@thm:indr-artin), e una combinazione intera di caratteri indotti da sottogruppi elementari (@thm:indr-brauer).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Res}^G_H$ | restrizione da $G$ a un sottogruppo $H$, di una rappresentazione o di una funzione di classe | @sec:indr-opening |
| $\operatorname{Ind}_H^G$ | induzione da un sottogruppo $H$ a $G$, di una rappresentazione o di una funzione di classe | @sec:indr-induced |
| $\psi^{\circ}$ | la funzione $\psi$ su $H$ estesa a $G$ con valore 0 fuori da $H$ | @sec:indr-induced |
| $\pi$ | il carattere di permutazione di un'azione di $G$ su un insieme finito, $\pi(g)$ è il numero di punti fissati da $g$ | @sec:indr-permutation |
