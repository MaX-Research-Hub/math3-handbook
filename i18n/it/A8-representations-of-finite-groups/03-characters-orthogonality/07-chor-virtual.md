---
title: Caratteri virtuali
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/07-chor-virtual.md
source_hash: "2787b45d"
translator: agent
reviewed_by: ""
---

Somme e prodotti di caratteri sono caratteri, ma le differenze non lo sono. In $S_3$, $\operatorname{sgn} - 1$ ha valore $-2$ in una riflessione e $0$ in $1$. Una rappresentazione con questo carattere avrebbe grado $0$, quindi sarebbe $0$ e avrebbe carattere $0$. Le differenze sono comunque utili, perché ci permettono di sottrarre le parti di un carattere che conosciamo.

::: definition def:chor-virtual (Carattere virtuale)
Un **carattere virtuale** di $G$ è una differenza $\chi - \psi$ di due caratteri di $G$. I caratteri virtuali formano l'insieme $R(G) \subset \mathcal{C}(G)$.
:::

::: lean def:chor-virtual
:::

Ogni carattere è una somma di caratteri irriducibili, quindi i caratteri virtuali sono le combinazioni a coefficienti interi $\sum_{\chi}a_\chi\chi$ dei caratteri irriducibili, con $a_\chi \in \mathbb{Z}$. Questi coefficienti sono unici per il @thm:chor-basis. Quindi $R(G)$ è un gruppo abeliano libero con base $\operatorname{Irr}(G)$. Per la @prop:chor-constructions è chiuso rispetto ai prodotti, quindi è un anello, l'anello dei caratteri virtuali. Un carattere virtuale è un carattere esattamente quando tutti i suoi coefficienti sono maggiori o uguali a $0$.

::: proposition prop:chor-virtual-irreducible (Irriducibilità dei caratteri virtuali) {lean="none: the proof needs that the irreducible characters are an orthonormal basis of the virtual characters, which is left to a later pass"}
Sia $\theta \in R(G)$ con $\langle \theta, \theta \rangle = 1$ e $\theta(1) > 0$. Allora $\theta$ è un carattere irriducibile.
:::

::: proof
Scriviamo $\theta = \sum_\chi a_\chi\chi$ con interi $a_\chi$. Per il @thm:chor-orthogonality, $\langle \theta, \theta \rangle = \sum_\chi a_\chi^2$. Una somma di quadrati di interi è $1$ solo quando un $a_\chi$ è $\pm 1$ e gli altri sono $0$. Quindi $\theta = \pm\chi$ per un $\chi \in \operatorname{Irr}(G)$. Poiché $\theta(1) > 0$ e $\chi(1) > 0$, il segno è $+$.
:::

Entrambe le condizioni sono necessarie. Il carattere virtuale $-\chi$ ha norma $1$ e non è un carattere, e $\theta(1) > 0$ lo esclude. Una funzione di classe con norma $1$ che non appartiene a $R(G)$, come $\frac{1}{\sqrt{2}}(1 + \operatorname{sgn})$, non è sempre un carattere.

La proposizione trova caratteri irriducibili senza la tabella. In $S_4$, prendiamo il carattere degli spigoli $\varepsilon = 6, 2, 2, 0, 0$ della Sezione 3.4 e il carattere dei punti $\pi = 4, 2, 0, 1, 0$. Allora $\varepsilon - \pi = 2, 0, 2, -1, 0$, con norma $\frac{1}{24}(4 + 0 + 3 \cdot 4 + 8 \cdot 1 + 0) = 1$ e valore $2$ in $1$. Quindi $\varepsilon - \pi$ è un carattere irriducibile, ed è proprio $\chi_2$. In $S_3$, il quadrato simmetrico $3, 1, 0$ del piano meno il carattere banale è $2, 0, -1$, di nuovo il piano. Il Capitolo 4 usa questo metodo per completare la tabella di $A_5$, e il Capitolo 5 costruisce caratteri virtuali a partire da caratteri indotti.

Il cubo dà un secondo esempio. Sia $\varphi = 3, 1, 3, 0, 1$ il carattere di $S_4$ sulle tre coppie di facce opposte, che è $1 + \chi_2$ per la Sezione 3.4. Allora $\varepsilon - \varphi = 3, 1, -1, 0, -1$, con norma $\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$ e valore $3$ in $1$. Quindi è irriducibile. È $\chi_3$, trovato qui senza i punti.

La norma misura anche quanto un carattere virtuale è lontano dall'essere irriducibile. Se $\langle \theta, \theta \rangle = 2$, allora $\theta = \pm\chi \pm \psi$ per due caratteri irriducibili distinti $\chi$ e $\psi$, poiché $1 + 1$ è l'unico modo di scrivere $2$ come somma di quadrati di interi. Per $S_4$, il carattere virtuale $\theta = \pi - 1 - \operatorname{sgn} = 2, 2, -2, -1, 0$ ha norma $\frac{1}{24}(4 + 24 + 12 + 8 + 0) = 2$. Poiché $\langle \theta, \chi_3 \rangle = 1$, si ha $\theta = \chi_3 - \operatorname{sgn}$, e non è un carattere.

::: check chk:chor-virtual
1. La differenza tra $2, 0, -1$ e $1, 1, 1$ è un carattere di $S_3$?
2. Dimostra che $\langle \theta, \psi \rangle$ è un intero per ogni $\theta, \psi \in R(G)$.
3. Scrivi $\chi_3 \cdot \chi_3$ per $S_4$ come combinazione a coefficienti interi di $\operatorname{Irr}(S_4)$.
:::
