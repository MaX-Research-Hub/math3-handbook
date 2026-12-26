---
title: Componenti isotipiche
source: content/A8-representations-of-finite-groups/02-maschke/05-msk-isotypic.md
source_hash: "f676c08d"
translator: agent
reviewed_by: ""
---

Per il teorema di Maschke una rappresentazione $V$ su $\mathbb{C}$ è una somma diretta di rappresentazioni irriducibili. Gli addendi non sono unici, ma lo è il modo in cui si raggruppano. Lo ricordiamo da A6.

Per un'irriducibile $W$, la componente isotipica $V_W$ è la somma di tutte le sottorappresentazioni di $V$ equivalenti a $W$ (@def:ssm-isotypic). Se $V = \bigoplus_i W_i$ con $W_i$ irriducibili, allora $V_W$ è la somma delle $W_i$ equivalenti a $W$, e $V$ è la somma diretta delle sue componenti isotipiche (@prop:ssm-isotypic). Il numero $m_W(V)$ delle $W_i$ equivalenti a $W$ non dipende dalla decomposizione (@prop:ssm-multiplicity). È la molteplicità di $W$ in $V$.

::: proposition prop:msk-multiplicity-hom (Molteplicità tramite applicazioni equivarianti) {lean="none: the proof needs the decomposition of a representation into isotypic components, which is long and left to a later pass"}
Sia $V$ una rappresentazione di $G$ su $\mathbb{C}$ e $W$ un'irriducibile. Allora
$$ m_W(V) = \dim \operatorname{Hom}_G(W, V) = \dim \operatorname{Hom}_G(V, W) . $$
:::

::: proof
Scriviamo $V = W_1 \oplus \dots \oplus W_s$ con $W_i$ irriducibili. Allora $\operatorname{Hom}_G(W, V) = \bigoplus_i \operatorname{Hom}_G(W, W_i)$ e $\operatorname{Hom}_G(V, W) = \bigoplus_i \operatorname{Hom}_G(W_i, W)$. Per il lemma di Schur (@thm:ssm-schur) un addendo è $0$ quando $W_i \not\cong W$. Quando $W_i \cong W$, è una copia di $\operatorname{End}_G(W) = \mathbb{C}$, per la @prop:ssm-schur-closed. Quindi entrambe le dimensioni contano gli $i$ con $W_i \cong W$.
:::

Con l'@eq:msk-hom-dim, la molteplicità è una media di tracce. Se $W_1, \dots, W_r$ sono gli addendi irriducibili distinti di $V$ con molteplicità $m_1, \dots, m_r$, allora il @thm:ssm-end-isotypic dà
$$ \operatorname{End}_G(V) \cong M_{m_1}(\mathbb{C}) \times \dots \times M_{m_r}(\mathbb{C}), \qquad \dim \operatorname{End}_G(V) = m_1^2 + \dots + m_r^2 . $$
Quindi $V$ è irriducibile esattamente quando $\dim \operatorname{End}_G(V) = 1$.

Per una rappresentazione di permutazione $\mathbb{C}^X$, la traccia di $g$ su $\operatorname{End}(\mathbb{C}^X)$ è $|X^g|^2$, il numero di punti di $X \times X$ fissati da $g$. Quindi per l'@eq:msk-hom-dim e il lemma di Burnside, $\dim \operatorname{End}_G(\mathbb{C}^X)$ è il numero di orbite di $G$ su $X \times X$.

::: example ex:msk-edges (Gli spigoli del tetraedro)
Il gruppo $S_4$ agisce sull'insieme $E$ dei $6$ spigoli di un tetraedro. Le coppie di spigoli si suddividono in $3$ orbite: spigoli uguali, spigoli con un vertice in comune e spigoli opposti. Quindi $\dim \operatorname{End}_G(\mathbb{C}^E) = 3$, e l'unico modo di scrivere $3$ come somma di quadrati è $1 + 1 + 1$. Così $\mathbb{C}^E$ è una somma di tre rappresentazioni irriducibili non equivalenti, ciascuna una volta. L'applicazione $\varphi(e_{ij}) = e_i + e_j$ verso $\mathbb{C}^4$ è un'applicazione equivariante suriettiva, quindi $\mathbb{C}^4 = \mathbb{C} \oplus V_0$ dà due degli addendi. La terza è $\ker\varphi$, di dimensione $2$, generata da $e_{12} + e_{34} - e_{13} - e_{24}$ e dalle sue immagini. Le doppie trasposizioni vi agiscono come l'identità, quindi è la rappresentazione di $S_4$ sollevata dal piano di $S_3$ (@exr:rgal-lift-s4).
:::

La proiezione di $V$ su $V_W$ lungo le altre componenti isotipiche è un'applicazione equivariante e non dipende da alcuna scelta. La Sezione 3.6 la dà tramite una formula nelle tracce, della stessa forma di $\rho(e)$.

L'esempio più grande è la rappresentazione regolare di $S_4$ nella @fig:msk-isotypic, con un blocco per ogni irriducibile $W$, contenente $\dim W$ copie di $W$. La @sec:msk-group-algebra dimostra questo schema per ogni gruppo.

::: figure fig:msk-isotypic {fig=a8-msk-isotypic width=0.95}
La rappresentazione regolare di $S_4$ come matrice a blocchi diagonali $24 \times 24$. Le componenti isotipiche hanno dimensioni $1, 1, 4, 9, 9$: la rappresentazione banale e la rappresentazione segno una volta, la rappresentazione $W$ di grado $2$ due volte, e $V_0$ e $V_0 \otimes \operatorname{sgn}$ tre volte ciascuna.
:::

::: check chk:msk-isotypic
1. Sia $V$ irriducibile. Quanto vale $\dim \operatorname{End}_G(V \oplus V)$?
2. $S_3$ ha $2$ orbite su $\{1, 2, 3\}^2$. Cosa ci dice questo su $\mathbb{C}^3$?
3. Se $\dim \operatorname{End}_G(V) = 2$, come si decompone $V$?
:::
