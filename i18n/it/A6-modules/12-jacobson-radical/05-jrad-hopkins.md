---
title: Il teorema di Hopkins-Levitzki
source: content/A6-modules/12-jacobson-radical/05-jrad-hopkins.md
source_hash: "d261f58b"
translator: agent
reviewed_by: ""
---

## Strati semisemplici

Il Capitolo 9 ha annunciato che un anello artiniano a sinistra è noetheriano a sinistra. La dimostrazione divide l'anello in strati con le potenze di $J$. Ogni strato è semisemplice, e per i moduli semisemplici le due condizioni sulle catene coincidono.

::: lemma lem:jrad-semisimple-chains (Catene in un modulo semisemplice)
Sia $M = \bigoplus_{a \in A} S_a$ una somma diretta di moduli semplici. Allora $M$ è artiniano esattamente quando $A$ è finito, e anche noetheriano esattamente quando $A$ è finito. Per $A$ finito, $M$ ha lunghezza $|A|$.
:::

::: proof
Se $A$ è finito, le somme $S_{a_1} \oplus \dots \oplus S_{a_i}$ formano una serie di composizione di lunghezza $|A|$, quindi $M$ ha lunghezza finita e valgono entrambe le condizioni sulle catene (@thm:flen-finite-length). Se $A$ è infinito, scegliamo elementi distinti $a_1, a_2, \ldots \in A$. Le somme $\bigoplus_{i \leq n} S_{a_i}$ crescono all'infinito, e le somme $\bigoplus_{a \neq a_1, \dots, a_n} S_a$ decrescono all'infinito.
:::

::: lean lem:jrad-semisimple-chains
:::

## Il teorema

::: theorem thm:jrad-hopkins-levitzki (Il teorema di Hopkins-Levitzki)
Sia $R$ un anello artiniano a sinistra e $M$ un $R$-modulo sinistro. Allora $M$ è artiniano esattamente quando $M$ è noetheriano, e in tal caso $M$ ha lunghezza finita. In particolare $R$ è noetheriano a sinistra.
:::

::: proof
Sia $J = J(R)$, con $J^k = 0$ (@thm:jrad-artinian-nilpotent), e consideriamo
$$ M \supseteq JM \supseteq J^2 M \supseteq \dots \supseteq J^k M = 0 . $$
Ogni strato $V_i = J^i M / J^{i+1} M$ è annullato da $J$, quindi è un modulo su $R/J$, e i suoi $R$-sottomoduli sono i suoi $R/J$-sottomoduli. Poiché $R/J$ è semisemplice (@thm:jrad-semisimple-quotient), $V_i$ è un modulo semisemplice (@thm:ssm-ring-modules).

Supponiamo che $M$ sia artiniano. Allora ogni $V_i$ è artiniano, come quoziente di un sottomodulo (@prop:flen-extension). Per il @lem:jrad-semisimple-chains ogni $V_i$ ha lunghezza finita. Per induzione discendente su $i$, da $J^kM = 0$ e per il @thm:flen-length-additive, ogni $J^iM$ ha lunghezza finita, e così anche $M$. Dunque $M$ è noetheriano. Se $M$ è noetheriano, lo stesso ragionamento con noetheriano al posto di artiniano dà lunghezza finita, quindi $M$ è artiniano. Per $M = R$ si ottiene l'ultima affermazione.
:::

::: lean thm:jrad-hopkins-levitzki
:::

La dimostrazione dà la lunghezza: $\ell(M) = \sum_i \ell(J^i M / J^{i+1} M)$. Per $R = T_3(k)$, consideriamo il modulo sinistro $R$. La moltiplicazione a sinistra per $E_{jj}$ conserva la riga $j$ e azzera le altre. Quindi $R/J \cong S_1 \oplus S_2 \oplus S_3$, mentre $J/J^2$, generato dalle immagini di $E_{12}$ e $E_{23}$, è $S_1 \oplus S_2$, e $J^2 = kE_{13}$ è $S_1$ (@fig:jrad-filtration). Quindi $\ell(R) = 3 + 2 + 1 = 6 = \dim_k R$. Il fattore $S_1$ compare tre volte, $S_2$ due volte e $S_3$ una volta.

::: figure fig:jrad-filtration {fig=a6-jrad-filtration width=0.9}
La filtrazione $R \supset J \supset J^2 \supset 0$ di $R = T_3(k)$ come modulo sinistro. Ogni strato è semisemplice: $R/J \cong S_1 \oplus S_2 \oplus S_3$, $J/J^2 \cong S_1 \oplus S_2$ e $J^2 \cong S_1$. L'elemento $E_{jl}$ genera una copia di $S_j$, poiché $E_{jj}$ è la matrice elementare diagonale che lo fissa.
:::

Per $R = \mathbb{F}_2[C_4] \cong \mathbb{F}_2[u]/(u^4)$, con $u = g - 1$, i quattro strati sono copie di $\mathbb{F}_2$, quindi $\ell(R) = 4$ (@fig:jrad-loewy). Ogni $f \neq 0$ in $R$ è della forma $u^i v$ con $i < 4$ e $v$ elemento invertibile. Quindi gli ideali sono $0$, $(u^3)$, $(u^2)$, $(u)$ e $R$, e formano una sola catena.

::: figure fig:jrad-loewy {fig=a6-jrad-loewy width=0.6}
Gli strati di $R = \mathbb{F}_2[C_4]$, con $u = g - 1$. Ogni casella è una copia del modulo banale $\mathbb{F}_2$, generata dall'immagine di $u^i$ in $J^i/J^{i+1}$. La moltiplicazione per $u$ porta ogni casella in quella sottostante, e la casella in basso è $J^3 = \mathbb{F}_2 u^3$.
:::

## La versione per i moduli non vale

Su un anello che non è artiniano, un modulo artiniano non è necessariamente noetheriano. Il gruppo di Prüfer $\mathbb{Z}(p^\infty)$ è un $\mathbb{Z}$-modulo artiniano che non è noetheriano (@prop:flen-prufer). Questo non contraddice il teorema, poiché $\mathbb{Z}$ non è artiniano. L'anello $\mathbb{Z}$ è noetheriano, quindi non vale nemmeno l'altra direzione: su un anello noetheriano ci sono moduli noetheriani, come $\mathbb{Z}$ stesso, che non sono artiniani.

::: check chk:jrad-hopkins
1. Calcola la lunghezza di $\mathbb{Z}/72$ a partire dai suoi strati $R/J$, $J/J^2$ e $J^2$.
2. Calcola la lunghezza di $\mathbb{F}_3[C_6]$ come modulo su se stesso.
3. $\mathbb{Z}(p^\infty)$ è un modulo di lunghezza finita su $\mathbb{Z}$?
:::
