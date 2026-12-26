---
title: Costruire applicazioni continue
source: content/G1-topology/02-maps-and-homeomorphisms/02-tmap-building.md
source_hash: "01e26d91"
translator: agent
reviewed_by: ""
---

Quasi tutte le applicazioni si costruiscono a partire da applicazioni più semplici. Questa sezione dà le regole, che sono le stesse di N3 e hanno dimostrazioni più brevi.

::: proposition prop:tmap-composition (Costanti, identità e composte)
Ogni applicazione costante $X \to Y$ e l'identità di $X$ sono continue. Se $f \colon X \to Y$ e $g \colon Y \to Z$ sono continue, allora anche $g \circ f$ è continua.
:::

::: proof
Un'applicazione costante di valore $c$ ha come controimmagine di $V$ tutto $X$ oppure $\varnothing$, a seconda che $c$ stia in $V$ oppure no. Per l'identità la controimmagine di $V$ è $V$. Se $W$ è aperto in $Z$, allora $(g \circ f)^{-1}(W) = f^{-1}(g^{-1}(W))$, e $g^{-1}(W)$ è aperto, quindi la sua controimmagine tramite $f$ è aperta.
:::

::: lean prop:tmap-composition
:::

Per un sottoinsieme $A$ di $X$, gli insiemi $U \cap A$ con $U$ aperto in $X$ formano una topologia su $A$. Il Capitolo 3 studia questa topologia, la topologia di sottospazio, e qui la usiamo per le restrizioni. Gli insiemi chiusi di $A$ sono gli insiemi $F \cap A$ con $F$ chiuso in $X$, poiché $A \setminus (U \cap A) = (X \setminus U) \cap A$.

Se $f \colon X \to Y$ è continua e $A \subseteq X$, la restrizione $f|_A$ è continua, poiché $(f|_A)^{-1}(V) = f^{-1}(V) \cap A$. Se $f(X) \subseteq B \subseteq Y$, l'applicazione $f$ con codominio $B$ è continua, poiché la controimmagine di $V \cap B$ è $f^{-1}(V)$. Possiamo quindi restringere il dominio e il codominio di un'applicazione continua, o ingrandire il codominio, e la continuità resta.

Il teorema successivo incolla applicazioni date su pezzi di $X$, come nella @fig:tmap-pasting.

::: theorem thm:tmap-pasting (Lemma di incollamento)
Sia $X = A \cup B$ con $A$ e $B$ chiusi in $X$, e siano $f \colon A \to Y$ e $g \colon B \to Y$ applicazioni continue con $f = g$ su $A \cap B$. Allora l'applicazione $h \colon X \to Y$ con $h = f$ su $A$ e $h = g$ su $B$ è continua. Lo stesso vale per un ricoprimento finito di $X$ con insiemi chiusi, e per un ricoprimento qualsiasi di $X$ con insiemi aperti.
:::

::: proof
Dimostriamo il caso di due insiemi chiusi; l'@exr:tmap-pasting-proof tratta gli altri casi. Sia $F$ chiuso in $Y$. Allora $h^{-1}(F) = f^{-1}(F) \cup g^{-1}(F)$. L'insieme $f^{-1}(F)$ è chiuso in $A$, quindi è della forma $C \cap A$ per un insieme chiuso $C$ di $X$, ed è chiuso in $X$ come intersezione di due insiemi chiusi. Allo stesso modo $g^{-1}(F)$ è chiuso in $X$. Quindi $h^{-1}(F)$ è unione di due insiemi chiusi, ed è chiuso.
:::

::: figure fig:tmap-pasting {fig=g1-tmap-pasting width=0.95}
(a) L'applicazione $x$ sul pezzo chiuso $A = [0, 1]$ e $2 - x$ sul pezzo chiuso $B = [1, 2]$ coincidono in $1$, e l'applicazione incollata è continua. (b) L'applicazione $0$ su $A = [0, 1)$ e $1$ su $B = [1, 2]$: ogni pezzo è continuo, ma $A$ non è chiuso, e l'applicazione incollata ha un salto in $1$.
:::

Il lemma di incollamento non vale per ricoprimenti chiusi infiniti: gli insiemi $\{ x \}$ sono chiusi in $\mathbb{R}$ e lo ricoprono, e ogni applicazione è continua su ognuno di questi. Il pannello (b) della @fig:tmap-pasting mostra che non vale nemmeno quando un pezzo non è chiuso.

Una sottobase (@def:tsp-subbasis) dà un test ancora più semplice di una base.

::: proposition prop:tmap-subbasis-test (Test con la sottobase)
Sia $\mathcal{S}$ una sottobase della topologia di $Y$. Un'applicazione $f \colon X \to Y$ è continua esattamente quando $f^{-1}(S)$ è aperto per ogni $S \in \mathcal{S}$.
:::

::: proof
La condizione è necessaria, poiché ogni $S \in \mathcal{S}$ è aperto. Viceversa, per la @prop:tsp-subbasis-generates ogni insieme aperto di $Y$ è unione di intersezioni finite di elementi di $\mathcal{S}$. Le controimmagini conservano unioni e intersezioni, quindi la controimmagine di un insieme aperto è unione di intersezioni finite di insiemi aperti, ed è aperta.
:::

::: lean prop:tmap-subbasis-test
:::

Le semirette aperte $(a, \infty)$ e $(-\infty, b)$ formano una sottobase di $\mathbb{R}$. Quindi $f \colon X \to \mathbb{R}$ è continua esattamente quando gli insiemi $\{ f > a \}$ e $\{ f < b \}$ sono aperti per ogni $a$ e ogni $b$. L'@exr:tmap-subbasis-order usa questo test.

::: check chk:tmap-building
1. Sia $f(x) = x$ per $x \le 0$ e $f(x) = x^2$ per $x \ge 0$. Dimostra che $f \colon \mathbb{R} \to \mathbb{R}$ è continua.
2. Sia $R$ l'insieme $\mathbb{R}$ con gli insiemi aperti $\varnothing$, $\mathbb{R}$ e $(a, \infty)$ per $a \in \mathbb{R}$. Dimostra che l'identità da $\mathbb{R}$ con la sua topologia usuale a $R$ è continua, e che $x \mapsto -x$ da $R$ a $R$ non lo è.
3. Ricopri $\mathbb{R}$ con due insiemi disgiunti che non sono né aperti né chiusi, e trova su questi due applicazioni continue che, incollate, danno un'applicazione non continua.
:::
