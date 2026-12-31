---
title: Riepilogo
source: content/G12-lie-groups/08-maximal-tori/summary.md
source_hash: "cf37e41c"
translator: agent
reviewed_by: ""
---

- Ogni rotazione è coniugata in $SO(m)$ a una matrice $R(\theta_1, \dots, \theta_n)$ (@prop:mtor-angles).
- Le potenze di $t$ sono dense nel toro esattamente se $1, x_1, \dots, x_r$ sono indipendenti su $\mathbb{Q}$ (@thm:mtor-kronecker).
- I tori massimali appartengono ad algebre di Lie abeliane massimali (@prop:mtor-maximal). $W = N(T)/T$ è finito (@prop:mtor-weyl-finite).
- Sia $G$ compatto e connesso. L'applicazione $q(gT, t) = gtg^{-1}$ ha grado $|W|$. Quindi ogni elemento appartiene a un toro massimale, tutti i tori massimali sono coniugati (@thm:mtor-conjugacy) ed $\exp$ è suriettiva.
- Il centralizzatore di un toro è connesso (@thm:mtor-centralizer). Gli elementi coniugati di $T$ sono coniugati con $W$ (@prop:mtor-conjugate-in-t) e $T/W$ è lo spazio delle classi.
- Ogni radice $\alpha$ determina un omomorfismo $\varphi_\alpha \colon SU(2) \to G$, una corradice $\alpha^\vee$ e una riflessione $s_\alpha \in W$ (@thm:mtor-su2-root).
- $W$ è generata dalle riflessioni e $|W|$ è il numero delle camere (@thm:mtor-weyl-roots). La @prop:mtor-classical contiene la tabella dei gruppi classici.
- Gli elementi singolari formano un insieme di codimensione almeno $3$ (@prop:mtor-singular-codimension).
- Il nucleo di $\operatorname{ad} X$ per un $X$ generico è un'algebra di Lie abeliana massimale (@prop:mtor-random).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R(\theta_1, \dots, \theta_n)$ | la rotazione con gli angoli $\theta_j$ nei piani coordinati | @sec:mtor-opening |
| $T$, $\mathfrak{t}$ | un toro massimale e la sua algebra di Lie | @sec:mtor-tori |
| $X_*(T)$, $X^*(T)$ | i reticoli dei cocaratteri e dei pesi interi | @sec:mtor-tori |
| $e^\lambda$ | l'omomorfismo $T \to U(1)$ di peso $\lambda$ | @sec:mtor-tori |
| $N(T)$, $W$ | il normalizzatore di $T$ e il gruppo di Weyl $N(T)/T$ | @sec:mtor-weyl-group |
| $q$ | l'applicazione $(gT, t) \mapsto gtg^{-1}$ | @sec:mtor-conjugacy |
| $Z_G(S)$ | il centralizzatore di $S$ in $G$ | @sec:mtor-centralizers |
| $\Phi$, $\mathfrak{g}_\alpha$ | le radici e lo spazio radice di $\alpha$ | @sec:mtor-roots |
| $\alpha^\vee$, $s_\alpha$ | la corradice e la riflessione di $\alpha$ | @sec:mtor-roots |
| $\varphi_\alpha$, $n_\alpha$ | l'omomorfismo $SU(2) \to G$ di $\alpha$ e l'immagine di $J$ | @sec:mtor-roots |
| $U_\alpha$, $K_\alpha$ | il nucleo di $e^\alpha$ in $T$ e il centralizzatore della sua componente dell'identità | @sec:mtor-classical |
