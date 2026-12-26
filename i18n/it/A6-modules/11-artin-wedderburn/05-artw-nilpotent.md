---
title: Anelli artiniani senza ideali nilpotenti
source: content/A6-modules/11-artin-wedderburn/05-artw-nilpotent.md
source_hash: "625cdffd"
translator: agent
reviewed_by: ""
---

## Il lemma di Brauer

Wedderburn non enunciò il suo teorema per gli anelli semisemplici nel senso del Capitolo 10. La sua condizione era che l'algebra non avesse ideali nilpotenti diversi da $0$. Questa sezione mostra che le due condizioni coincidono per gli anelli artiniani a sinistra.

Un ideale sinistro $I$ è *nilpotente* quando $I^m = 0$ per un certo $m$, dove $I^m$ è l'insieme delle somme di prodotti $x_1 \cdots x_m$ con tutti gli $x_i \in I$. Nell'anello $T_2(k)$ delle matrici triangolari superiori, $I = k E_{12}$ è un ideale sinistro nilpotente, poiché $E_{12}^2 = 0$. Un anello semisemplice non ha ideali sinistri nilpotenti diversi da $0$. Ogni ideale sinistro $I$ ha un complemento $J$, e $1 = e + f$ con $e \in I$, $f \in J$. Per $x \in I$, l'elemento $x - xe = xf$ appartiene a $I \cap J = 0$, quindi $x = xe$. Con $x = e$ si ottiene $e^2 = e$, e $I = Re$. Dunque $e = e^m \in I^m$ per ogni $m$, e $I^m \neq 0$ quando $I \neq 0$.

Il viceversa richiede un idempotente all'interno di ogni ideale sinistro minimale.

::: lemma lem:artw-brauer (Il lemma di Brauer) {lean="none: Brauer's lemma needs an annihilator and a minimality argument in several steps, a long argument that is not in Lean yet"}
Sia $L$ un ideale sinistro minimale di un anello $R$ con $L^2 \neq 0$. Allora $L = Re$ per un idempotente $e \in L$.
:::

::: proof
Poiché $L^2 \neq 0$, esiste $a \in L$ con $La \neq 0$. L'insieme $La$ è un ideale sinistro contenuto in $L$, quindi $La = L$ per minimalità. In particolare $ea = a$ per un certo $e \in L$. Sia $N = \{ x \in L : xa = 0 \}$. È un ideale sinistro contenuto in $L$, e $N \neq L$ poiché $La \neq 0$. Dunque $N = 0$. Ora $e^2 - e \in L$ e $(e^2 - e)a = e(ea) - ea = 0$, quindi $e^2 - e \in N$ e $e^2 = e$. Poiché $ea = a \neq 0$, si ha $e \neq 0$. Dunque $Re$ è un ideale sinistro non nullo contenuto in $L$, e $Re = L$.
:::

La @fig:artw-brauer illustra la dimostrazione in $R = M_2(\mathbb{Q})$. Sia $L$ l'ideale sinistro delle matrici la cui seconda colonna è $0$, rappresentato come il piano delle prime colonne $(u, v)$. Per $a$ con prima colonna $(2, 1)$, un breve calcolo dà $xa = 2x$ per ogni $x \in L$. Quindi $La = L$, $N = 0$, e $e = \tfrac{1}{2} a$, con prima colonna $(1, \tfrac{1}{2})$. Allora $e^2 = e$, e $xe = x$ per $x \in L$, quindi $Re = L$.

::: figure fig:artw-brauer {fig=a6-artw-brauer width=0.6}
Il lemma di Brauer in $M_2(\mathbb{Q})$. Una matrice di $L$ è rappresentata dalla sua prima colonna $(u, v)$. La moltiplicazione a destra per $a$, con prima colonna $(2, 1)$, raddoppia ogni punto: manda $e = (1, \tfrac{1}{2})$ in $a$ e $x = (\tfrac{3}{2}, -1)$ in $(3, -2)$. L'elemento $e$ con $ea = a$ è l'idempotente del lemma.
:::

La condizione $L^2 \neq 0$ è necessaria. In $T_2(k)$ l'ideale sinistro $L = kE_{12}$ è minimo, e $L^2 = 0$. Se $L = Re$ con $e^2 = e$, allora $e \in L^2 = 0$, quindi $L = 0$, il che è falso.

## Il criterio

::: theorem thm:artw-no-nilpotent (Anelli semisemplici e ideali nilpotenti)
Un anello artiniano a sinistra senza ideali sinistri nilpotenti diversi da $0$ è semisemplice. Dunque un anello artiniano a sinistra è semisemplice esattamente quando non ha ideali sinistri nilpotenti non nulli.
:::

::: proof
Sia $R$ artiniano a sinistra senza ideali sinistri nilpotenti non nulli. Ogni ideale sinistro minimale $L$ soddisfa $L^2 \neq 0$, altrimenti $L$ sarebbe nilpotente. Sia $\mathcal{J}$ l'insieme degli ideali sinistri $J$ per cui
$$ R = L_1 \oplus \dots \oplus L_m \oplus J $$
per alcuni ideali sinistri minimali $L_1, \dots, L_m$, con $m \geq 0$. Contiene $R$, quindi ha un elemento minimale $J$ (@def:flen-artinian-module).

Supponiamo $J \neq 0$. Allora $J$ contiene un ideale sinistro minimale $L$, un elemento minimale tra gli ideali sinistri non nulli contenuti in $J$. Per il @lem:artw-brauer, $L = Re$ con $e^2 = e$. Sia $J' = J \cap R(1 - e)$. Ogni $x \in J$ si scrive come $x = xe + x(1 - e)$. Qui $xe \in L \subseteq J$, quindi $x(1 - e) \in J'$. Se $y = re = s(1 - e)$ appartiene a $L \cap J'$, allora $y = ye = s(1 - e)e = 0$. Dunque $J = L \oplus J'$ e
$$ R = L_1 \oplus \dots \oplus L_m \oplus L \oplus J' . $$
Così $J' \in \mathcal{J}$, e $J' \subsetneq J$ poiché $L \neq 0$. Questo contraddice la scelta di $J$. Quindi $J = 0$, e $R$ è una somma diretta di ideali sinistri minimali, che sono moduli sinistri semplici. Dunque $R$ è semisemplice. Il secondo enunciato aggiunge il viceversa, dimostrato sopra.
:::

::: lean thm:artw-no-nilpotent
:::

In ogni anello le versioni sinistra e bilatera coincidono. Se $L$ è un ideale sinistro nilpotente con $L^m = 0$, allora $LR$ è un ideale bilatero e $(LR)^m \subseteq L^m R = 0$, poiché $RL \subseteq L$. Quindi per un'algebra di dimensione finita, il @thm:artw-no-nilpotent è la condizione di Wedderburn. Senza la condizione artiniana il teorema non vale: $\mathbb{Z}$ non ha ideali nilpotenti diversi da $0$ e non è semisemplice. Il Capitolo 12 studia il più grande ideale nilpotente di un anello artiniano, il radicale di Jacobson.

Il teorema fornisce anche il viceversa del teorema di Maschke. Sia $G$ un gruppo finito, $k$ un campo con $\operatorname{char} k$ che divide $|G|$, e $s = \sum_{g \in G} g \in k[G]$. Allora $hs = sh = s$ per ogni $h \in G$, quindi $ks$ è un ideale bilatero. Inoltre $s^2 = \sum_{h} hs = |G| \, s = 0$. Dunque $ks$ è un ideale nilpotente non nullo e $k[G]$ non è semisemplice. Per esempio $\mathbb{F}_2[S_3]$ e $\mathbb{F}_3[S_3]$ non sono semisemplici, mentre $\mathbb{F}_5[S_3]$ è semisemplice per il teorema di Maschke. Per $G = C_2$ e $k = \mathbb{F}_2$, l'ideale $ks$ è la retta $L = \{0, 1 + g\}$ della @prop:ssm-f2-c2.

::: check chk:artw-nilpotent
1. Trova un ideale nilpotente non nullo di $\mathbb{Z}/12$. $\mathbb{Z}/30$ è semisemplice?
2. In $M_2(\mathbb{Q})$, sia $L$ l'insieme delle matrici la cui prima colonna è $0$, e $a = E_{12} + 3E_{22}$. È vero che $La = L$? Trova $e \in L$ con $ea = a$.
3. $\mathbb{Q}[x]$ è semisemplice? Ha un ideale nilpotente non nullo?
:::
