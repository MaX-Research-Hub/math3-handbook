---
title: Gruppi nilpotenti
source: content/A3-groups/10-solvable-nilpotent/04-solv-nilpotent.md
source_hash: "a49db5ac"
translator: agent
reviewed_by: ""
---

Nel gruppo dei quaternioni $Q_8$ il centro è $Z = \{1, -1\}$, e ogni commutatore appartiene a $Z$ (@sec:hom-abelianization). Quindi la catena
$$ Q_8 \supseteq \{1, -1\} \supseteq \{1\} $$
ha fattori abeliani, come per un gruppo risolubile, ma ha qualcosa in più. Ogni strato è centrale: un elemento di uno strato commuta con tutto, a meno di un elemento dello strato successivo. Moltiplicare $x$ per $i$ a sinistra o a destra dà lo stesso risultato a meno di un segno, e il segno appartiene a $Z$. I gruppi che hanno una catena simile sono vicini agli abeliani, e la @fig:solv-central-q8 mostra la catena per $Q_8$.

::: figure fig:solv-central-q8 {fig=a3-solv-central-q8 width=0.85}
La serie centrale di $Q_8$. Il disco interno è il centro $Z = \{1, -1\}$, che è anche il sottogruppo dei commutatori. L'anello esterno contiene i sei elementi $\pm i, \pm j, \pm k$. Il quoziente $Q_8/Z$ è il gruppo di Klein, ed entrambi gli strati sono centrali.
:::

## Serie centrale

Per sottogruppi $H$ e $K$ di $G$, sia $[H, K]$ il sottogruppo generato dai commutatori $[h, k]$ con $h \in H$ e $k \in K$. Poiché $[h, k]^{-1} = [k, h]$, si ha $[H, K] = [K, H]$, e $[G, G] = G'$.

::: definition def:solv-central-series (Serie centrale)
Una serie centrale di un gruppo $G$ è una catena di sottogruppi normali di $G$
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
con $[G, G_i] \subseteq G_{i+1}$ per ogni $i$.
:::

La condizione dice che $G_i/G_{i+1}$ sta nel centro di $G/G_{i+1}$. Infatti, per $x \in G$ e $y \in G_i$, le classi laterali $xG_{i+1}$ e $yG_{i+1}$ commutano esattamente quando $[x, y] \in G_{i+1}$. In particolare ogni fattore $G_i/G_{i+1}$ è abeliano.

::: definition def:solv-nilpotent (Gruppo nilpotente)
Un gruppo $G$ è **nilpotente** quando possiede una serie centrale.
:::

Un gruppo abeliano $G$ è nilpotente, con la serie centrale $G \supseteq \{e\}$. La catena qui sopra mostra che $Q_8$ è nilpotente. Lo stesso vale per $D_4$: il suo centro e il suo sottogruppo dei commutatori sono entrambi $\{e, r^2\}$, e $D_4 \supseteq \{e, r^2\} \supseteq \{e\}$ è una serie centrale.

::: proposition prop:solv-nilpotent-solvable (I gruppi nilpotenti sono risolubili)
Ogni gruppo nilpotente è risolubile.
:::

::: proof
Una serie centrale è formata da sottogruppi normali di $G$, quindi ogni $G_{i+1}$ è normale in $G_i$, ed è una serie subnormale. I suoi fattori sono abeliani, come abbiamo visto sopra.
:::

Il viceversa non vale. Il centro di $S_3$ è $\{e\}$, quindi nessuno strato di una serie centrale di $S_3$ può iniziare da $\{e\}$: l'ultimo termine non banale $G_{n-1}$ soddisferebbe $[G, G_{n-1}] = \{e\}$, e quindi starebbe nel centro. Perciò $S_3$ è risolubile ma non nilpotente.

## La serie centrale inferiore e quella superiore

Come per i gruppi risolubili, due serie fanno il lavoro per tutte. Una scende da $G$, l'altra sale da $\{e\}$.

::: definition def:solv-lower-central (Serie centrale inferiore)
Sia $G$ un gruppo. Poniamo $\gamma_1(G) = G$ e $\gamma_{i+1}(G) = [G, \gamma_i(G)]$. La catena $\gamma_1(G) \supseteq \gamma_2(G) \supseteq \dots$ è la **serie centrale inferiore** di $G$.
:::

Scriviamo $\gamma_i$ per $\gamma_i(G)$. Quindi $\gamma_2 = G'$. Ogni $\gamma_i$ è normale in $G$, con la stessa dimostrazione del @lem:solv-derived-normal: un automorfismo manda $[x, y]$ con $y \in \gamma_i$ in $[\varphi(x), \varphi(y)]$ con $\varphi(y) \in \gamma_i$. La catena scende, poiché per $x \in G$ e $y \in \gamma_i$ il commutatore $[x, y] = (xyx^{-1})y^{-1}$ appartiene a $\gamma_i$.

::: definition def:solv-upper-central (Serie centrale superiore)
Sia $G$ un gruppo. Poniamo $Z_0 = \{e\}$ e definiamo
$$ Z_{i+1} = \{ x \in G : [x, y] \in Z_i \text{ per ogni } y \in G \}. $$
La catena $Z_0 \subseteq Z_1 \subseteq Z_2 \subseteq \dots$ è la **serie centrale superiore** di $G$.
:::

Quindi $Z_1 = Z(G)$, il centro. In generale $Z_{i+1}/Z_i$ è il centro di $G/Z_i$, poiché $xZ_i$ commuta con ogni $yZ_i$ esattamente quando $[x, y] \in Z_i$ per ogni $y$. Per il teorema di corrispondenza (@thm:hom-correspondence), $Z_{i+1}$ è un sottogruppo normale di $G$. La serie inferiore è il modo più rapido di scendere, e la serie superiore è il modo più rapido di salire.

::: proposition prop:solv-lower-upper (Le due serie e una serie centrale qualsiasi)
Sia $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\}$ una serie centrale. Allora $\gamma_{i+1} \subseteq G_i$ e $G_{n-i} \subseteq Z_i$ per $0 \leq i \leq n$. Inoltre, per ogni $c \geq 0$ si ha $\gamma_{c+1} = \{e\}$ esattamente quando $Z_c = G$.
:::

::: proof
Per prima cosa, $\gamma_1 = G = G_0$. Se $\gamma_{i+1} \subseteq G_i$, allora $\gamma_{i+2} = [G, \gamma_{i+1}] \subseteq [G, G_i] \subseteq G_{i+1}$. Questo dimostra la prima inclusione per induzione.

Poi, $G_n = \{e\} = Z_0$. Supponiamo che $G_{n-i} \subseteq Z_i$, e sia $x \in G_{n-i-1}$. Per ogni $y \in G$, $[x, y] \in [G_{n-i-1}, G] \subseteq G_{n-i} \subseteq Z_i$. Quindi $x \in Z_{i+1}$, e $G_{n-i-1} \subseteq Z_{i+1}$.

Sia $\gamma_{c+1} = \{e\}$. La catena $\gamma_1 \supseteq \dots \supseteq \gamma_{c+1}$ è una serie centrale con $n = c$, poiché $[G, \gamma_i] = \gamma_{i+1}$. La seconda inclusione con $i = c$ dà $G = \gamma_1 \subseteq Z_c$. Viceversa, sia $Z_c = G$. La catena $G = Z_c \supseteq Z_{c-1} \supseteq \dots \supseteq Z_0 = \{e\}$ è una serie centrale, poiché $[G, Z_{i+1}] \subseteq Z_i$ per definizione di $Z_{i+1}$. La prima inclusione con $i = c$ dà $\gamma_{c+1} \subseteq Z_0 = \{e\}$.
:::

Quindi un gruppo è nilpotente esattamente quando la sua serie centrale inferiore raggiunge $\{e\}$, ed esattamente quando la sua serie centrale superiore raggiunge $G$. Entrambe compiono lo stesso numero di passi.

::: definition def:solv-class (Classe di nilpotenza)
La **classe di nilpotenza** di un gruppo nilpotente $G$ è il più piccolo $c \geq 0$ tale che $\gamma_{c+1} = \{e\}$, oppure equivalentemente tale che $Z_c = G$.
:::

Il gruppo banale ha classe 0, e un gruppo abeliano non banale ha classe 1. I gruppi $Q_8$ e $D_4$ hanno classe 2. Le due serie possono avere la stessa lunghezza e comunque differire termine per termine. La @fig:solv-upper-lower le confronta per due gruppi di ordine 16. In $D_8$, il gruppo delle simmetrie dell'ottagono regolare, usano gli stessi sottogruppi. In $\mathbb{Z}/2 \times D_4$ il centro $Z_1 = \mathbb{Z}/2 \times \{e, r^2\}$ ha ordine 4, mentre $\gamma_2 = \{0\} \times \{e, r^2\}$ ha ordine 2.

::: figure fig:solv-upper-lower {fig=a3-solv-upper-lower width=0.9}
Gli ordini dei termini della serie centrale inferiore $\gamma_i$ e della serie centrale superiore $Z_i$, per due gruppi di ordine 16. A sinistra, $D_8$: entrambe le serie passano dagli ordini 16, 4, 2, 1 negli stessi sottogruppi. A destra, $\mathbb{Z}/2 \times D_4$: entrambe hanno lunghezza 2, ma $\gamma_2$ ha ordine 2 e $Z_1$ ha ordine 4.
:::

## Il gruppo di Heisenberg

Sia $p$ un primo. Il gruppo di Heisenberg modulo $p$ è il gruppo $H_p$ delle matrici
$$ \begin{pmatrix} 1 & a & b \\ 0 & 1 & c \\ 0 & 0 & 1 \end{pmatrix}, \qquad a, b, c \in \mathbb{Z}/p, $$
con la moltiplicazione tra matrici. Scriviamo $(a, b, c)$ per questa matrice. Moltiplicando due di esse si ottiene
$$ (a, b, c)(a', b', c') = (a + a', \; b + b' + ac', \; c + c'). $$ {#eq:solv-heisenberg}
Quindi $H_p$ ha $p^3$ elementi. I due prodotti $xy$ e $yx$ di $x = (a, b, c)$ e $y = (a', b', c')$ differiscono solo nell'elemento in alto a destra, di $ac' - a'c$. Gli elementi $(0, b, 0)$ commutano con tutto, e moltiplicare per essi aggiunge qualcosa a quell'elemento. Perciò
$$ [x, y] = (0, \; ac' - a'c, \; 0). $$
Il centro è $Z = \{(0, b, 0)\}$: un elemento $(a, b, c)$ con $a \neq 0$ non commuta con $(0, 0, 1)$, e uno con $c \neq 0$ non commuta con $(1, 0, 0)$. Ogni commutatore appartiene a $Z$, e $[(1, 0, 0), (0, 0, 1)] = (0, 1, 0)$ genera $Z$. Quindi $\gamma_2 = Z$, e $\gamma_3 = [H_p, Z] = \{e\}$. Il gruppo di Heisenberg ha classe 2 per ogni primo $p$. La @fig:solv-heisenberg rappresenta $H_3$ a strati sopra il suo centro.

::: figure fig:solv-heisenberg {fig=a3-solv-heisenberg width=0.85}
Il gruppo di Heisenberg $H_3$ di ordine 27. La casella $(a, c)$ della griglia $3 \times 3$ contiene i tre elementi $(a, b, c)$ con $b = 0, 1, 2$, che formano una classe laterale del centro. La casella in ombra è il centro $Z = H_3'$, e la griglia stessa è il quoziente $H_3/Z \cong (\mathbb{Z}/3)^2$.
:::

## Gruppi diedrali e $p$-gruppi

In $D_n$, con $srs^{-1} = r^{-1}$, due calcoli danno i commutatori con una rotazione:
$$ [r^j, s] = r^j \, s r^{-j} s^{-1} = r^{2j}, \qquad [r^j s, r^t] = r^j s r^t s^{-1} r^{-j} r^{-t} = r^{-2t}, $$
e le rotazioni commutano tra loro. Due riflessioni danno $[r^j s, r^t s] = (r^{j-t})^2 = r^{2(j-t)}$, poiché $r^j s \, r^t s = r^{j-t}$ e ogni riflessione è la propria inversa. Quindi $\gamma_2 = \langle r^2 \rangle$, e per induzione $\gamma_{i+1} = \langle r^{2^i} \rangle$ per $i \geq 1$: i commutatori degli elementi di $G$ con le potenze di $r^{2^{i-1}}$ sono le potenze di $r^{2^i}$.

::: example ex:solv-dihedral (Gruppi diedrali nilpotenti)
Sia $n = 2^k$. Allora $\gamma_{k+1} = \langle r^{2^k} \rangle = \{e\}$ e $\gamma_k = \langle r^{2^{k-1}} \rangle \neq \{e\}$, quindi $D_{2^k}$ è nilpotente di classe $k$. Per $D_8$ ciò dà gli ordini $16, 4, 2, 1$ della @fig:solv-upper-lower.

Ora sia $n = 2^a m$ con $m > 1$ dispari. Nel gruppo ciclico $\langle r \rangle$ di ordine $n$, il sottogruppo $\langle r^{2^i} \rangle$ ha ordine $n / \gcd(n, 2^i)$, che è almeno $m$. Quindi $\gamma_i \neq \{e\}$ per ogni $i$, e $D_n$ non è nilpotente. La serie centrale inferiore di $D_6$ è $D_6 \supseteq \langle r^2 \rangle$ di ordini $12, 3$, e poi resta di ordine 3. Quindi $D_n$ è nilpotente esattamente quando $n$ è una potenza di 2.
:::

I gruppi $D_{2^k}$ sono 2-gruppi. Ogni gruppo il cui ordine è una potenza di un primo è nilpotente, per un breve ragionamento basato sul centro.

::: proposition prop:solv-p-group-nilpotent (I $p$-gruppi sono nilpotenti)
Ogni $p$-gruppo finito è nilpotente.
:::

::: proof
Sia $G$ un gruppo di ordine $p^n$. Supponiamo che $Z_i \neq G$. Allora $G/Z_i$ è un $p$-gruppo con più di un elemento, quindi il suo centro $Z_{i+1}/Z_i$ non è banale (@prop:act-p-group-center), e $Z_{i+1} \supsetneq Z_i$. La serie centrale superiore cresce strettamente finché non raggiunge $G$, e $G$ è finito, quindi $Z_c = G$ per un certo $c$.
:::

Il ragionamento dà anche un limite per la classe. Sia $|G| = p^n$ con $n \geq 2$, e sia $G$ di classe $c \geq 2$. Il quoziente $G/Z_{c-1}$ è il quoziente di $G/Z_{c-2}$ per il suo centro. Se fosse ciclico, allora $G/Z_{c-2}$ sarebbe abeliano (@exr:hom-center-cyclic-quotient), e $Z_{c-1}$ sarebbe tutto $G$. Quindi $G/Z_{c-1}$ ha ordine almeno $p^2$, e ciascuno dei $c - 1$ passi sotto di esso ha indice almeno $p$. Perciò $c \leq n - 1$.

::: check chk:solv-nilpotent
1. Trova la serie centrale inferiore e la serie centrale superiore di $D_4$.
2. Trova $\gamma_2$ e $\gamma_3$ per $S_4$. $S_4$ è nilpotente?
3. Qual è la classe di $D_{16}$, il gruppo delle simmetrie del poligono regolare di 16 lati?
:::
