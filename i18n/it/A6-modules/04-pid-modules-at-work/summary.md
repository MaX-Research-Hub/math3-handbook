---
title: Riepilogo
source: content/A6-modules/04-pid-modules-at-work/summary.md
source_hash: "3595a9d3"
translator: agent
reviewed_by: ""
---

- La forma normale di Smith si ottiene con mosse sulle righe e sulle colonne e si verifica con i minori, su $\mathbb{Z}$ e su $F[x]$, registrando le matrici $P$ e $Q$ (@sec:pidm-by-hand).
- Un elenco di relazioni tra generatori è una matrice, e la sua forma normale di Smith dà il gruppo abeliano. I gruppi di ordine $n$ corrispondono alle partizioni degli esponenti di $n$, quindi ce ne sono sei di ordine $360$ (@prop:pidm-count-360).
- Le mosse per righe bastano per ridurre una matrice a coefficienti interi alla sua forma normale di Hermite, che dipende solo dal sottogruppo generato dalle righe (@def:pidm-hermite-form, @thm:pidm-hermite). La forma normale di Smith risolve $Ax = b$ negli interi e dà una base delle soluzioni di $Ax = 0$ (@thm:pidm-integer-systems).
- Il gruppo critico di un grafo connesso è il conucleo $\mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$ del suo laplaciano ridotto, e il suo ordine è il determinante del laplaciano ridotto (@def:pidm-critical-group, @thm:pidm-critical-order). $K(C_n) \cong \mathbb{Z}/n$ e $K(K_n) \cong (\mathbb{Z}/n)^{n-2}$. Il gioco dei gettoni si stabilizza, e ogni classe contiene una configurazione ricorrente (@prop:pidm-stabilize, @thm:pidm-recurrent-group).
- La forma normale di Smith di $xI - A$ dà la forma razionale e la forma di Jordan di $A$ e stabilisce la similitudine (@sec:pidm-canonical).
- Se $x$ agisce come la traslazione, le soluzioni di una ricorrenza lineare formano un $k[x]$-modulo, e una radice $\lambda$ di molteplicità $m$ dà i termini $n^j\lambda^n$, $j < m$ (@thm:pidm-recurrence). La derivata dà in modo analogo $t^je^{\lambda t}$ (@prop:pidm-exp-jordan).
- Fuori dai domini a ideali principali e dai moduli finitamente generati il teorema non vale: l'ideale $(x, y)$ di $k[x, y]$ è indecomponibile e non libero (@prop:pidm-xy-not-free), e $\mathbb{Q}$ e $\mathbb{Z}^{\mathbb{N}}$ non sono liberi (@thm:pidm-baer-specker).
