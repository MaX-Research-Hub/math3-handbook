---
title: Reciprocità di Frobenius
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/03-indr-reciprocity.md
source_hash: "07cee6e9"
translator: agent
reviewed_by: ""
---

Il carattere indotto $\operatorname{Ind}_{C_2}^{S_3}\varepsilon = \operatorname{sgn} + \chi$ della Sezione 5.2 è riducibile, mentre $\operatorname{Ind}_{C_3}^{S_3}\lambda = \chi$ è irriducibile. Una sola identità spiega entrambi i casi: i prodotti scalari di un carattere indotto con i caratteri di $G$ sono prodotti scalari su $H$.

## La formula di reciprocità

::: theorem thm:indr-frobenius-reciprocity (Reciprocità di Frobenius)
Sia $\psi$ una funzione di classe su $H$ e $\varphi$ una funzione di classe su $G$. Allora
$$ \langle \operatorname{Ind}_H^G\psi, \varphi \rangle_G = \langle \psi, \operatorname{Res}^G_H\varphi \rangle_H. $$
:::

::: lean thm:indr-frobenius-reciprocity
:::

Chiamiamo questa identità **reciprocità di Frobenius**. Afferma che $\operatorname{Ind}$ e $\operatorname{Res}$ sono aggiunte rispetto ai prodotti scalari delle funzioni di classe.

::: proof
Per definizione di $\operatorname{Ind}$,
$$ \langle \operatorname{Ind}\psi, \varphi \rangle_G = \frac{1}{|G|\,|H|}\sum_{x \in G}\sum_{g \in G}\psi^{\circ}(x^{-1}gx)\overline{\varphi(g)}. $$
Poniamo $y = x^{-1}gx$. Poiché $\varphi$ è una funzione di classe, $\varphi(g) = \varphi(y)$. Per ogni $x$ fissato, l'applicazione $g \mapsto y$ è una biiezione di $G$. Dunque la somma interna è $\sum_{y \in G}\psi^{\circ}(y)\overline{\varphi(y)}$ per ciascuno dei $|G|$ valori di $x$, e
$$ \langle \operatorname{Ind}\psi, \varphi \rangle_G = \frac{1}{|H|}\sum_{y \in G}\psi^{\circ}(y)\overline{\varphi(y)} = \frac{1}{|H|}\sum_{h \in H}\psi(h)\overline{\varphi(h)} = \langle \psi, \operatorname{Res}\varphi \rangle_H. $$
Il passaggio intermedio usa il fatto che $\psi^{\circ}$ vale $0$ fuori da $H$.
:::

Una seconda dimostrazione nasce dai moduli. Sia $\psi$ il carattere di una rappresentazione $W$ di $H$ e $\chi$ il carattere di una rappresentazione $V$ di $G$. Per la @prop:chor-hom-dim e la @prop:hadj-frobenius-reciprocity,
$$ \langle \operatorname{Ind}\psi, \chi \rangle_G = \dim \operatorname{Hom}_G(\operatorname{Ind}W, V) = \dim \operatorname{Hom}_H(W, \operatorname{Res}V) = \langle \psi, \operatorname{Res}\chi \rangle_H. $$
Entrambi i membri del teorema sono lineari in $\psi$ e semilineari in $\varphi$. I caratteri generano le funzioni di classe di $H$ e di $G$ (@thm:chor-basis), quindi il caso dei caratteri dà il teorema. La prima dimostrazione usa solo la formula, mentre la seconda mostra da dove essa nasce: da un isomorfismo tra spazi di applicazioni.

## Leggere la formula come una tabella

Sia $\chi \in \operatorname{Irr}(G)$ e $\psi \in \operatorname{Irr}(H)$, e poniamo $m(\chi, \psi) = \langle \operatorname{Ind}\psi, \chi \rangle_G$. Per il @cor:chor-multiplicity, $m(\chi, \psi)$ è la molteplicità di $\chi$ in $\operatorname{Ind}\psi$. Per il teorema, è anche la molteplicità di $\psi$ in $\operatorname{Res}\chi$. Dunque un'unica tabella di interi fornisce entrambe le scomposizioni:
$$ \operatorname{Res}\chi = \sum_{\psi \in \operatorname{Irr}(H)} m(\chi, \psi)\,\psi, \qquad \operatorname{Ind}\psi = \sum_{\chi \in \operatorname{Irr}(G)} m(\chi, \psi)\,\chi. $$

Per $C_3$ in $S_3$, le restrizioni sono $\operatorname{Res}1 = 1$, $\operatorname{Res}\operatorname{sgn} = 1$ e $\operatorname{Res}\chi = \lambda + \bar\lambda$ (Sezione 5.1). La @fig:indr-reciprocity rappresenta i numeri $m(\chi, \psi)$ come archi tra $\operatorname{Irr}(S_3)$ e $\operatorname{Irr}(C_3)$. Leggendo dall'alto, gli archi danno le restrizioni. Leggendo dal basso, danno i caratteri indotti senza ulteriori calcoli:
$$ \operatorname{Ind}1 = 1 + \operatorname{sgn}, \qquad \operatorname{Ind}\lambda = \chi, \qquad \operatorname{Ind}\bar\lambda = \chi. $$
I gradi coincidono: $\operatorname{Ind}\psi(1) = 2\psi(1)$ è $2$ in ogni caso.

::: figure fig:indr-reciprocity {fig=a8-indr-reciprocity width=0.9}
I caratteri irriducibili di $S_3$ (in alto) e di $C_3$ (in basso). Un arco unisce $\chi$ e $\psi$ quando $m(\chi, \psi) = \langle \operatorname{Res}\chi, \psi \rangle = \langle \chi, \operatorname{Ind}\psi \rangle$ non è $0$, e qui ciascuno di questi numeri vale $1$. Gli archi sotto un carattere di $S_3$ danno la sua restrizione. Gli archi sopra un carattere di $C_3$ danno il suo carattere indotto.
:::

::: corollary cor:indr-constituent (Componenti dei caratteri indotti) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
Sia $\chi \in \operatorname{Irr}(G)$.

1. Esiste $\psi \in \operatorname{Irr}(H)$ con $m(\chi, \psi) \ne 0$. Ogni $\psi$ di questo tipo è una componente di $\operatorname{Res}\chi$, e allora $\chi$ è una componente di $\operatorname{Ind}\psi$.
2. Se $\chi$ è una componente di $\operatorname{Ind}\psi$, allora $\chi(1) \le [G : H]\psi(1)$.
3. Per ogni $\psi \in \operatorname{Irr}(H)$, $\sum_{\chi} m(\chi, \psi)\chi(1) = [G : H]\psi(1)$.
:::

::: proof
Il carattere $\operatorname{Res}\chi$ ha grado $\chi(1) \ge 1$, quindi ha una componente irriducibile $\psi$, e $m(\chi, \psi) \ne 0$. Per il teorema, allora $\chi$ è una componente di $\operatorname{Ind}\psi$. Questo è il punto 1. Per il punto 2, $\chi(1) \le \operatorname{Ind}\psi(1) = [G : H]\psi(1)$. Il punto 3 è il grado di $\operatorname{Ind}\psi = \sum_\chi m(\chi, \psi)\chi$.
:::

Dunque ogni carattere irriducibile di $G$ compare in un carattere indotto da un carattere irriducibile di $H$. La Sezione 5.5 usa questo fatto per costruire le tabelle.

## Indurre un prodotto

::: proposition prop:indr-push-pull (Indurre un prodotto)
Sia $\psi$ una funzione di classe su $H$ e $\varphi$ una funzione di classe su $G$. Allora
$$ \operatorname{Ind}_H^G(\psi \cdot \operatorname{Res}^G_H\varphi) = (\operatorname{Ind}_H^G\psi) \cdot \varphi. $$
In particolare, $\operatorname{Ind}\operatorname{Res}\varphi = \varphi \cdot \operatorname{Ind}_H^G 1$.
:::

::: proof
Per $x, g \in G$, se $x^{-1}gx \in H$, allora $\varphi(x^{-1}gx) = \varphi(g)$. Quindi $(\psi \cdot \operatorname{Res}\varphi)^{\circ}(x^{-1}gx) = \psi^{\circ}(x^{-1}gx)\varphi(g)$ per ogni $x$, e ciò vale anche quando $x^{-1}gx \notin H$, poiché in tal caso entrambi i membri sono $0$. Sommiamo su $x$ e dividiamo per $|H|$. La seconda affermazione è il caso $\psi = 1$.
:::

::: lean prop:indr-push-pull
:::

Nella formulazione con i moduli si ha $\operatorname{Ind}(W \otimes \operatorname{Res}V) \cong \operatorname{Ind}W \otimes V$ (@exr:indr-push-pull-modules). Per esempio, sia $H = C_2 = \{1, (1\ 2)\}$ in $S_3$, così che $\operatorname{Ind}1 = 3, 1, 0$. Allora
$$ \operatorname{Ind}\operatorname{Res}\chi = \chi \cdot \operatorname{Ind}1 = (2, 0, -1) \cdot (3, 1, 0) = 6, 0, 0, $$
cioè il carattere regolare $1 + \operatorname{sgn} + 2\chi$. Possiamo verificarlo con la tabella di $S_3$ e $C_2$. Da $\operatorname{Res}\chi = 1 + \varepsilon$, la reciprocità dà $\operatorname{Ind}1 = 1 + \chi$ e $\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$, e la somma è $1 + \operatorname{sgn} + 2\chi$.

La reciprocità fornisce anche la norma di un carattere indotto, $\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \psi, \operatorname{Res}\operatorname{Ind}\psi \rangle_H$. Per usarla occorre conoscere $\operatorname{Res}\operatorname{Ind}\psi$. Il Capitolo 6 la calcola tramite le classi laterali doppie $HxH$. Nella sezione seguente, $\psi = 1$, e le classi laterali doppie diventano le orbite di $H$.

::: check chk:indr-reciprocity
1. Usa la @fig:indr-reciprocity per determinare $\operatorname{Ind}_{C_3}^{S_3}\bar\lambda$, dove $\bar\lambda(r) = \omega^2$. Verifica il risultato con la formula delle classi.
2. Dimostra che se $\operatorname{Ind}\psi$ è irriducibile, allora $\psi$ è irriducibile.
3. Sia $G$ abeliano e sia $\lambda$ un carattere lineare di $H$. Dimostra che esattamente $[G : H]$ caratteri lineari di $G$ si restringono a $\lambda$.
:::
