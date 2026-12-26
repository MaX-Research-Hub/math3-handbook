---
title: I caratteri delle costruzioni
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/02-chor-constructions.md
source_hash: "8a7dc6d0"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 costruisce nuove rappresentazioni a partire da quelle esistenti mediante somme, duali, prodotti tensoriali e spazi di applicazioni lineari. I loro caratteri si deducono dalle tracce delle matrici a blocchi.

::: proposition prop:chor-constructions (Caratteri delle costruzioni)
Siano $V$ e $W$ rappresentazioni di $G$ con caratteri $\chi_V$ e $\chi_W$. Allora per ogni $g \in G$:

1. $\chi_{V \oplus W}(g) = \chi_V(g) + \chi_W(g)$;
2. $\chi_{V^{*}}(g) = \overline{\chi_V(g)}$;
3. $\chi_{V \otimes W}(g) = \chi_V(g)\chi_W(g)$;
4. $\chi_{\operatorname{Hom}(V, W)}(g) = \overline{\chi_V(g)}\,\chi_W(g)$.
:::

::: proof
1. In una base di $V$ seguita da una base di $W$, la matrice di $g$ su $V \oplus W$ è diagonale a blocchi con blocchi $\rho(g)$ e $\sigma(g)$. La sua traccia è la somma delle loro tracce.
2. Per la @def:rgal-dual, la matrice di $\rho^{*}(g)$ nella base duale è $\rho(g^{-1})^{\mathsf{T}}$. La trasposta ha la stessa traccia, quindi $\chi_{V^{*}}(g) = \chi_V(g^{-1})$, e questo è $\overline{\chi_V(g)}$ per la @prop:chor-basic.
3. Per la @def:rgal-tensor, la matrice di $g$ è il prodotto di Kronecker $A \otimes B$ con $A = \rho(g)$ e $B = \sigma(g)$. I suoi blocchi diagonali sono $a_{ii}B$, quindi la sua traccia è $\sum_i a_{ii}\operatorname{tr}B = \operatorname{tr}A \cdot \operatorname{tr}B$.
4. $\operatorname{Hom}(V, W)$ è isomorfo a $V^{*} \otimes W$ per la @prop:rgal-dual-tensor-hom, e rappresentazioni isomorfe hanno lo stesso carattere. Ora applichiamo i punti 2 e 3.
:::

::: lean prop:chor-constructions
:::

Quindi i caratteri delle rappresentazioni di $G$ sono chiusi rispetto a somme e prodotti. Per esempio, il carattere del prodotto tensoriale della rappresentazione segno di $S_3$ con il piano è $\operatorname{sgn} \cdot \chi$, che è di nuovo $2, 0, -1$. Il prodotto tensoriale del piano di $S_3$ con sé stesso ha carattere $\chi^2 = 4, 0, 1$.

## Quadrati simmetrico ed esterno

Il quadrato tensoriale $V \otimes V$ ha lo scambio $\tau(u \otimes v) = v \otimes u$. Per la @prop:wedge-tensor-square dà $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$, dove $\mathrm{Sym}$ e $\mathrm{Alt}$ sono i tensori tali che $\tau t = t$ e $\tau t = -t$. Inoltre $\mathrm{Sym} \cong S^2 V$ e $\mathrm{Alt} \cong \Lambda^2 V$. Lo scambio commuta con ogni $\rho(g) \otimes \rho(g)$, quindi entrambe le parti sono sottorappresentazioni. Le chiamiamo quadrato simmetrico $S^2 V$ e quadrato esterno $\Lambda^2 V$ della rappresentazione.

::: proposition prop:chor-sym-alt (Quadrati simmetrico ed esterno) {lean="none: Mathlib has no symmetric or exterior square of a representation"}
Sia $\chi$ il carattere di $V$. Allora per ogni $g \in G$,
$$ \chi_{S^2 V}(g) = \frac{\chi(g)^2 + \chi(g^2)}{2}, \qquad \chi_{\Lambda^2 V}(g) = \frac{\chi(g)^2 - \chi(g^2)}{2}. $$
:::

::: proof
Fissiamo $g$. Per la @prop:chor-basic esiste una base $e_1, \dots, e_n$ di $V$ tale che $\rho(g)e_i = \lambda_i e_i$. I tensori $e_i \otimes e_j + e_j \otimes e_i$ con $i \le j$ formano una base di $\mathrm{Sym}$, e $e_i \otimes e_j - e_j \otimes e_i$ con $i < j$ formano una base di $\mathrm{Alt}$. L'elemento $g$ moltiplica ciascuno di essi per $\lambda_i\lambda_j$. Quindi
$$ \chi_{S^2 V}(g) = \sum_{i \le j}\lambda_i\lambda_j, \qquad \chi_{\Lambda^2 V}(g) = \sum_{i < j}\lambda_i\lambda_j. $$
Ora $\chi(g)^2 = (\sum_i \lambda_i)^2 = \sum_i \lambda_i^2 + 2\sum_{i<j}\lambda_i\lambda_j$, e $\chi(g^2) = \sum_i \lambda_i^2$, poiché $\rho(g^2)$ ha autovalori $\lambda_i^2$. Risolvendo si trovano le due somme.
:::

La somma dei due valori è $\chi(g)^2$, come deve essere, poiché $S^2 V \oplus \Lambda^2 V = V \otimes V$. Per $g = 1$ danno i gradi $n(n+1)/2$ e $n(n-1)/2$.

Per il piano $V$ di $S_3$, i quadrati di $1$, $(1\ 2)$ e $(1\ 2\ 3)$ cadono nelle classi di $1$, $1$ e $(1\ 2\ 3)$. Quindi $\chi(g^2) = 2, 2, -1$, e $\chi(g)^2 = 4, 0, 1$. Il quadrato simmetrico ha carattere $3, 1, 0$, e il quadrato esterno ha carattere $1, -1, 1$, che è $\operatorname{sgn}$.

Per la rappresentazione standard di $S_4$, con $\chi = 3, 1, -1, 0, -1$, i quadrati delle cinque classi cadono nelle classi di $1$, $1$, $1$, $(1\ 2\ 3)$ e $(1\ 2)(3\ 4)$. Quindi $\chi(g^2) = 3, 3, 3, 0, -1$, e la @fig:chor-sym-alt mostra il risultato: $S^2 V$ ha carattere $6, 2, 2, 0, 0$, e $\Lambda^2 V$ ha carattere $3, -1, -1, 0, 1$. La Sezione 3.4 le scompone entrambe.

::: figure fig:chor-sym-alt {fig=a8-chor-sym-alt width=0.95}
I caratteri di $V \otimes V$, $S^2 V$ e $\Lambda^2 V$ per la rappresentazione standard $V$ di $S_4$, come barre sulle cinque classi. In ogni colonna la somma delle barre di $S^2 V$ e $\Lambda^2 V$ è la barra di $V \otimes V$: $9 = 6 + 3$, $1 = 2 - 1$, $1 = 2 - 1$, $0 = 0 + 0$ e $1 = 0 + 1$.
:::

## Funzioni di classe

I caratteri sono costanti sulle classi di coniugio, quindi appartengono a uno spazio di funzioni con questa proprietà.

::: definition def:chor-class-function (Funzione di classe)
Una **funzione di classe** su $G$ è una funzione $\varphi: G \to \mathbb{C}$ tale che $\varphi(hgh^{-1}) = \varphi(g)$ per ogni $g, h \in G$. Le funzioni di classe formano uno spazio vettoriale complesso $\mathcal{C}(G)$.
:::

::: lean def:chor-class-function
:::

Una funzione di classe è determinata dai suoi valori sulle classi $C_1, \dots, C_r$ di $G$, e tali valori sono liberi. Quindi le funzioni indicatrici delle classi formano una base di $\mathcal{C}(G)$, e $\dim \mathcal{C}(G) = r$, il numero delle classi. Per $S_3$ è $3$, e per $S_4$ è $5$. Ogni carattere è una funzione di classe per la @prop:chor-basic, e lo è anche ogni somma e differenza di caratteri. La Sezione 3.5 mostra che i caratteri irriducibili formano una base di $\mathcal{C}(G)$.

::: check chk:chor-constructions
1. Trova il carattere di $V \otimes V^{*}$ per il piano $V$ di $S_3$.
2. Qual è il carattere di $\operatorname{sgn} \otimes \operatorname{sgn}$ per $S_n$?
3. Per quali gradi $n$ si ha $\Lambda^2 V = 0$?
:::
