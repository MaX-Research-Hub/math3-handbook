---
title: Criterio di irriducibilità di Mackey
source: content/A8-representations-of-finite-groups/06-mackey-theory/03-mck-criterion.md
source_hash: "e7f6eae6"
translator: agent
reviewed_by: ""
---

Un carattere indotto è irriducibile quando la sua norma è $1$. Con $K = H$, il @cor:mck-intertwining scrive la norma come somma di termini sulle classi laterali doppie $HsH$, e ogni termine è un intero almeno $0$. Quindi la norma è $1$ esattamente quando un termine è $1$ e gli altri si annullano.

## Il criterio

Per $s \in G$ poniamo $H_s = H \cap sHs^{-1}$. Due funzioni di classe su un gruppo sono **disgiunte** quando il loro prodotto scalare è $0$. Per i caratteri, questo significa che non hanno componenti irriducibili in comune.

::: theorem thm:mck-criterion (Criterio di irriducibilità di Mackey) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
Sia $\psi$ un carattere di $H$. Allora $\operatorname{Ind}_H^G\psi$ è irriducibile esattamente quando valgono entrambe le condizioni seguenti:

1. $\psi$ è irriducibile;
2. per ogni $s \in G$ con $s \notin H$, i caratteri $\operatorname{Res}_{H_s}{}^s\psi$ e $\operatorname{Res}_{H_s}\psi$ sono disgiunti.
:::

Chiamiamo questo il **criterio di irriducibilità di Mackey**.

::: proof
Sia $s \notin H$. Allora $HsH \ne H$, quindi possiamo scegliere un insieme $S$ di rappresentanti di $H \backslash G/H$ con $1 \in S$ e $s \in S$. Per il @cor:mck-intertwining con $K = H$ e $\varphi = \psi$,
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \psi, \psi \rangle_H + \sum_{t \in S,\ t \ne 1}\langle \operatorname{Res}_{H_t}{}^t\psi, \operatorname{Res}_{H_t}\psi \rangle_{H_t}. $$
Ogni termine è un prodotto scalare di due caratteri, quindi è un intero almeno $0$ per il @cor:chor-multiplicity. Il primo termine è almeno $1$, poiché $\psi \ne 0$.

Supponiamo che $\operatorname{Ind}\psi$ sia irriducibile. Allora la somma è $1$ (per il @thm:chor-irreducibility), quindi $\langle \psi, \psi \rangle = 1$ e ogni altro termine è $0$, incluso il termine per $t = s$. Questo dà i punti 1 e 2.

Viceversa, supponiamo che valgano i punti 1 e 2. Fissiamo un insieme $S$ con $1 \in S$. Ogni $t \in S$ con $t \ne 1$ sta fuori da $H$, quindi il suo termine è $0$ per il punto 2. Il primo termine è $1$ per il punto 1. Quindi la norma è $1$ e $\operatorname{Ind}\psi$ è irriducibile.
:::

In pratica verifichiamo la condizione 2 per un solo $s$ in ogni classe laterale doppia diversa da $H$. La dimostrazione mostra che questo basta.

Nel primo esempio $H$ non è normale. Sia $H = \{1, (1\ 2)\}$ in $S_3$, e sia $\varepsilon$ il suo segno. Per $s = (1\ 3)$, $sHs^{-1} = \{1, (2\ 3)\}$, quindi $H_s = 1$. Sul gruppo banale, entrambe le restrizioni sono il carattere banale, e non sono disgiunte. Quindi $\operatorname{Ind}\varepsilon$ è riducibile, come si è trovato nel Capitolo 5: $\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$. Lo stesso accade per ogni $\psi$ con $H_s = 1$ per un certo $s \notin H$: il carattere indotto è riducibile.

## Sottogruppi normali

Quando $H$ è normale, $H_s = H$ per ogni $s$, e il criterio diventa una verifica sui coniugati ${}^s\psi$, che sono caratteri di $H$ (Sezione 6.2).

::: proposition prop:mck-normal-criterion (Il criterio per un sottogruppo normale) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
Sia $H$ un sottogruppo normale di $G$, e sia $\psi$ un carattere di $H$. Allora $\operatorname{Ind}_H^G\psi$ è irriducibile esattamente quando $\psi$ è irriducibile e ${}^s\psi \ne \psi$ per ogni $s \in G$ con $s \notin H$.
:::

::: proof
Poiché $H$ è normale, $sHs^{-1} = H$, e $H_s = H$. Se $\psi$ è irriducibile, lo è anche ${}^s\psi$, e due caratteri irriducibili sono disgiunti esattamente quando sono diversi (per il @thm:chor-orthogonality). Quindi la condizione 2 del @thm:mck-criterion dice ${}^s\psi \ne \psi$ per $s \notin H$.
:::

L'insieme degli $s$ con ${}^s\psi = \psi$ è un sottogruppo che contiene $H$, il gruppo di inerzia della Sezione 6.4. La proposizione dice che, per un $\psi$ irriducibile, $\operatorname{Ind}\psi$ è irriducibile esattamente quando questo sottogruppo è $H$. Questa è l'affermazione dell'@exr:indr-normal-restriction.

## Tre esempi

Gruppi diedrali. Supponiamo che $D_n = \langle r, s \rangle$ agisca sul poligono di $n$ lati, con i caratteri lineari $\lambda_k(r^j) = \zeta^{jk}$ di $C_n = \langle r \rangle$, dove $\zeta = e^{2\pi i/n}$. Poiché $s^{-1}rs = r^{-1}$,
$$ {}^s\lambda_k(r^j) = \lambda_k(r^{-j}) = \lambda_{-k}(r^j), $$
quindi ${}^s\lambda_k = \lambda_{-k}$. Questo differisce da $\lambda_k$ esattamente quando $2k \not\equiv 0 \pmod n$. Quindi $\operatorname{Ind}\lambda_k$ è irriducibile per questi $k$, come si è trovato nel Capitolo 5 calcolandone la norma. Per $n = 5$, la riflessione accoppia $\lambda_1$ con $\lambda_4$ e $\lambda_2$ con $\lambda_3$, e fissa solo $\lambda_0$ (@fig:mck-criterion).

::: figure fig:mck-criterion {fig=a8-mck-criterion width=0.8}
I cinque caratteri lineari $\lambda_k$ di $C_5$, rappresentati dai valori $\lambda_k(r) = \zeta^k$ sulla circonferenza goniometrica. Una riflessione $s$ di $D_5$ manda $\lambda_k$ in $\lambda_{-k}$, l'immagine speculare rispetto all'asse reale. Le coppie $\{\lambda_1, \lambda_4\}$ e $\{\lambda_2, \lambda_3\}$ danno i due caratteri irriducibili di grado $2$, e il punto fisso $\lambda_0$ non ne dà nessuno.
:::

Il gruppo dei quaternioni. Sia $Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$, e sia $H = \langle i \rangle$, un sottogruppo normale di ordine $4$. Sia $\lambda$ il carattere fedele di $H$ con $\lambda(i) = i$. Poiché $j^{-1}ij = -i$,
$$ {}^j\lambda(i) = \lambda(-i) = -i \ne \lambda(i). $$
Quindi $\operatorname{Ind}_H^{Q_8}\lambda$ è irriducibile di grado $2$. È il carattere di grado $2$ di $Q_8$ nella @prop:ctab-d4-q8.

Il gruppo di ordine $20$. In $F_{20}$, il gruppo delle applicazioni $x \mapsto ax + b$ su $\mathbb{Z}/5$, sia $T$ il gruppo delle traslazioni, con $\theta(x \mapsto x + b) = \zeta^b$ e $\zeta = e^{2\pi i/5}$. Sia $s$ l'applicazione $x \mapsto 2x$. Allora $s^{-1}(x \mapsto x + 1)s$ è $x \mapsto x + 3$, poiché $3 \cdot 2 = 6 \equiv 1$. Quindi ${}^s\theta(x \mapsto x + 1) = \zeta^3 \ne \zeta$. Un'applicazione $x \mapsto ax + b$ con $a \ne 1$ manda $\theta$ nel carattere di valore $\zeta^{a^{-1}}$ in $x \mapsto x + 1$, che differisce da $\theta$. Quindi $\operatorname{Ind}_T^{F_{20}}\theta$ è irriducibile di grado $4$, l'ultima riga della tabella nel Capitolo 5.

::: check chk:mck-criterion
1. Sia $H$ un sottogruppo di indice $2$ in $G$. Dimostra che $\operatorname{Ind}_H^G\psi$ è irriducibile esattamente quando $\psi$ è irriducibile e ${}^s\psi \ne \psi$ per un $s \notin H$.
2. In $D_6$, per quali $k$ il carattere $\operatorname{Ind}_{C_6}^{D_6}\lambda_k$ è irriducibile?
3. Sia $H \ne G$ e $\psi = 1$. Dimostra che $\operatorname{Ind}_H^G 1$ non è mai irriducibile.
:::
