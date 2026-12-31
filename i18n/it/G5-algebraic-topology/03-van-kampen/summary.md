---
title: Riepilogo
source: content/G5-algebraic-topology/03-van-kampen/summary.md
source_hash: "74ea6c35"
translator: agent
reviewed_by: ""
---

- Un omomorfismo in un gruppo abeliano non distingue $a b$ da $b a$, quindi per il gruppo della figura a otto serve uno strumento nuovo (@sec:svk-examples).
- Il prodotto libero di gruppi è il gruppo delle parole ridotte, ed è il loro coprodotto (@prop:svk-reduced-words, @thm:svk-free-product-universal, @alg:svk-reduce). Il prodotto amalgamato è il suo quoziente rispetto alle relazioni $i_1(h) = i_2(h)$, con una presentazione derivata da quelle dei fattori (@prop:svk-amalgam-presentation).
- $\mathbb{Z}/2 \ast \mathbb{Z}/2$ è il gruppo diedrale infinito, e $\langle x, y \mid x^2 = y^3 \rangle$ ha omomorfismi suriettivi su $\mathbb{Z}/2 \ast \mathbb{Z}/3$ e su $S_3$ (@ex:svk-infinite-dihedral, @ex:svk-amalgam-23).
- Prendi un ricoprimento per insiemi aperti connessi per archi con intersezioni doppie connesse per archi. I gruppi dei pezzi generano il gruppo dell'unione, e con intersezioni triple connesse per archi le uniche relazioni provengono dalle intersezioni (@thm:svk-van-kampen).
- Il gruppo di un wedge è il prodotto libero dei gruppi, quindi $\pi_1(S^1 \vee S^1) = F_2$ e $a b \neq b a$ (@prop:svk-wedge, @ex:svk-figure-eight).
- Il gruppo di un grafo connesso è libero sui lati fuori da un albero massimale, di rango $E - V + 1$ per un grafo finito (@lem:svk-maximal-tree, @thm:svk-graph-free, @cor:svk-graph-rank).
- Attaccare un disco lungo un laccio ne uccide la classe, celle di dimensione $3$ o superiore non cambiano niente, e ogni gruppo è il gruppo di uno spazio di dimensione $2$ (@thm:svk-attach-cell, @prop:svk-higher-cells, @thm:svk-every-group).
- Un poligono i cui vertici formano una sola classe ha il gruppo con le lettere come generatori e la parola come unica relazione (@lem:svk-polygon). Questo dà i gruppi del toro, di $\mathbb{R}P^2$, della bottiglia di Klein e delle superfici $M_g$ e $N_h$, e il quadrato $a b a b$ richiede attenzione (@prop:svk-surfaces).
- L'abelianizzazione di un gruppo presentato si ottiene dalla forma di Smith della matrice degli esponenti, e distingue le superfici (@lem:svk-abelianize, @alg:svk-abelianize, @cor:svk-abelianization-distinguishes).
- Il complementare di una circonferenza ha gruppo $\mathbb{Z}$, e quello del nodo trifoglio ha gruppo $\langle x, y \mid x^2 = y^3 \rangle$, che non è abeliano, quindi il trifoglio è annodato (@prop:svk-circle-complement, @prop:svk-trefoil).
- Il teorema afferma che $\pi_1$ trasforma questi pushout di spazi in pushout di gruppi; con i gruppoidi copre anche intersezioni non connesse, come mostra l'ultima sezione del capitolo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $F(S)$, $F_n$ | il gruppo libero su un insieme $S$, e su $n$ lettere | @sec:svk-examples |
| $G \ast H$ | il prodotto libero di due gruppi | @sec:svk-free-product |
| $\iota_\alpha$ | l'inclusione di $G_\alpha$ nel prodotto libero | @sec:svk-free-product |
| $D_\infty$ | il gruppo diedrale infinito | @sec:svk-free-product |
| $G_1 \ast_H G_2$ | il prodotto libero amalgamato di due gruppi su $H$ | @sec:svk-free-product |
| $\Phi$ | l'omomorfismo dal prodotto libero dei $\pi_1(U_\alpha)$ a $\pi_1(X)$ | @sec:svk-theorem |
| $\gamma_e$ | il laccio di un grafo attraverso un lato $e$ fuori da un albero massimale | @sec:svk-graphs |
| $\varphi_w$ | il laccio di una parola $w$ in un bouquet | @sec:svk-cells |
| $[a, b]$ | il commutatore $a b a^{-1} b^{-1}$ | @sec:svk-surfaces |
| $M_g$ | la superficie chiusa orientabile di genere $g$, della parola $[a_1, b_1] \cdots [a_g, b_g]$ | @sec:svk-surfaces |
| $N_h$ | la superficie chiusa non orientabile di genere $h$, della parola $a_1^2 \cdots a_h^2$ | @sec:svk-surfaces |
| $e_s(r)$ | la somma degli esponenti della lettera $s$ nella parola $r$ | @sec:svk-surfaces |
