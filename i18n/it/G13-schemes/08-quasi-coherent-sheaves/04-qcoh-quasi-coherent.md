---
title: Fasci quasicoerenti
source: content/G13-schemes/08-quasi-coherent-sheaves/04-qcoh-quasi-coherent.md
source_hash: "2fd21511"
translator: agent
reviewed_by: ""
---

## Generatori e relazioni vicino a ogni punto

Ogni $A$-modulo ha generatori e relazioni. In altre parole, è il conucleo di un'applicazione $A^{(J)} \to A^{(I)}$ di moduli liberi. Noi prendiamo questa come definizione di un buon fascio di moduli, vicino a ogni punto.

::: definition def:qcoh-quasi-coherent (Fascio quasicoerente)
Sia $X$ uno schema. Un **fascio quasicoerente** su $X$ è un $\mathcal{O}_X$-modulo $\mathcal{F}$ con la seguente proprietà. Ogni punto ha un intorno aperto $U$ con una successione esatta
$$ \mathcal{O}_U^{(J)} \longrightarrow \mathcal{O}_U^{(I)} \longrightarrow \mathcal{F}|_U \longrightarrow 0 $$ {#eq:qcoh-presentation}
per opportuni insiemi $I$ e $J$, finiti o infiniti.
:::

::: lean def:qcoh-quasi-coherent
:::

Un fascio localmente libero è quasicoerente, con $J = \varnothing$. Su $\operatorname{Spec} A$ il fascio $\widetilde{M}$ è quasicoerente: applica la @prop:qcoh-tilde-rules ai generatori e alle relazioni di $M$.

Ce ne sono altri su uno schema affine? Prima un caso in cui la presentazione è data sull'intero spazio.

::: lemma lem:qcoh-presented (Una presentazione globale) {lean="none: the proof is long and is left to a later pass"}
Sia $X = \operatorname{Spec} A$ e sia $\mathcal{O}_X^{(J)} \to \mathcal{O}_X^{(I)} \to \mathcal{F} \to 0$ esatta. Allora $\mathcal{F} \cong \widetilde{M}$ per un $A$-modulo $M$.
:::

::: proof
Il fascio $\mathcal{O}_X^{(I)}$ è associato al modulo $A^{(I)}$. Quindi per la @prop:qcoh-tilde-functor la prima applicazione proviene da un'applicazione lineare $u : A^{(J)} \to A^{(I)}$. Sia $M$ il conucleo di $u$. Per la parte 1 della @prop:qcoh-tilde-rules il fascio $\widetilde{M}$ è il conucleo della prima applicazione.
:::

La definizione dà una presentazione di questo tipo solo vicino a ogni punto. Il lemma successivo estende il risultato all'intero spazio.

::: lemma lem:qcoh-affine-extension (Sezioni su un aperto principale) {lean="none: the proof is long and is left to a later pass"}
Sia $X = \operatorname{Spec} A$, sia $\mathcal{F}$ un fascio quasicoerente su $X$ e sia $f \in A$.

1. Sia $s \in \Gamma(X, \mathcal{F})$ con $s|_{D(f)} = 0$. Allora $f^n s = 0$ per qualche $n \ge 0$.
2. Sia $t \in \Gamma(D(f), \mathcal{F})$. Allora per qualche $n \ge 0$ la sezione $f^n t$ è la restrizione di una sezione di $\mathcal{F}$ su $X$.
:::

::: proof
Ogni punto ha un intorno $D(g)$ contenuto in un insieme $U$ come nell'@eq:qcoh-presentation. Poiché $X$ è quasicompatto, un numero finito di essi, $D(g_1), \dots, D(g_r)$, ricopre $X$. Per il @lem:qcoh-presented per l'anello $A_{g_i}$ esiste un $A_{g_i}$-modulo $M_i$ tale che $\mathcal{F}|_{D(g_i)}$ è il fascio di $M_i$. Quindi $\Gamma(D(g_i), \mathcal{F}) = M_i$ e $\Gamma(D(fg_i), \mathcal{F}) = (M_i)_f$.

1. La restrizione $s_i \in M_i$ di $s$ diventa $0$ in $(M_i)_f$. Quindi $f^{n_i} s_i = 0$ per qualche $n_i$. Sia $n$ il massimo degli $r$ numeri $n_i$. Allora $f^n s$ è $0$ su tutti i $D(g_i)$, quindi è $0$.
2. La restrizione di $t$ a $D(fg_i)$ è una frazione in $(M_i)_f$. Quindi per un $n$ comune esistono $m_i \in M_i$ con $m_i|_{D(fg_i)} = f^n t|_{D(fg_i)}$. Le sezioni $m_i$ e $m_j$ possono differire su $D(g_i g_j)$, ma la loro differenza è $0$ su $D(f g_i g_j)$. La parte 1 per lo schema affine $D(g_ig_j)$ dà un numero $r_{ij}$ con $f^{r_{ij}}(m_i - m_j) = 0$ su $D(g_ig_j)$. Sia $r$ il massimo degli $r_{ij}$. Allora le sezioni $f^r m_i$ si incollano in una sezione su $X$. La sua restrizione a $D(f)$ è $f^{n + r} t$.
:::

::: theorem thm:qcoh-affine (Fasci quasicoerenti sugli schemi affini)
1. Sia $X = \operatorname{Spec} A$ e sia $\mathcal{F}$ quasicoerente su $X$. Con $M = \Gamma(X, \mathcal{F})$ il morfismo canonico $\widetilde{M} \to \mathcal{F}$ è un isomorfismo.
2. Il funtore $M \mapsto \widetilde{M}$ è una [[equivalence-of-categories|equivalenza]] tra gli $A$-moduli e i fasci quasicoerenti su $\operatorname{Spec} A$. Il funtore $\mathcal{F} \mapsto \Gamma(X, \mathcal{F})$ è il suo inverso.
3. Un $\mathcal{O}_X$-modulo $\mathcal{F}$ su uno schema $X$ è quasicoerente esattamente quando per ogni aperto affine $U$ e ogni $f \in \mathcal{O}_X(U)$ l'applicazione canonica $\Gamma(U, \mathcal{F})_f \to \Gamma(U_f, \mathcal{F})$ è biiettiva.
:::

::: proof
1. Il morfismo canonico appartiene all'identità di $M$ nell'@eq:qcoh-tilde-hom. Su $D(f)$ è l'applicazione $M_f \to \Gamma(D(f), \mathcal{F})$, $m/f^n \mapsto f^{-n}m|_{D(f)}$. Per il @lem:qcoh-affine-extension è iniettiva e suriettiva. Gli insiemi $D(f)$ formano una base, quindi il morfismo è un isomorfismo.
2. Il funtore è pienamente fedele per la @prop:qcoh-tilde-functor. Per la parte 1 ogni fascio quasicoerente è isomorfo a un fascio $\widetilde{M}$ con $M = \Gamma(X, \mathcal{F})$.
3. Se $\mathcal{F}$ è quasicoerente, allora anche $\mathcal{F}|_U$ lo è, e la parte 1 dà la condizione. Viceversa, la condizione dice che $\widetilde{M} \to \mathcal{F}|_U$ con $M = \Gamma(U, \mathcal{F})$ è biiettiva su tutti i $D(f)$. Quindi $\mathcal{F}|_U \cong \widetilde{M}$ è quasicoerente per ogni $U$ affine.
:::

::: lean thm:qcoh-affine
:::

Quindi una proprietà che conosciamo per i moduli diventa una proprietà dei fasci quasicoerenti sugli schemi affini. La prima conseguenza è che lì il passaggio alle sezioni globali è esatto.

::: corollary cor:qcoh-sections-exact (Sezioni su un aperto affine) {lean="none: the proof is long and is left to a later pass"}
Sia $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$ una successione esatta di fasci quasicoerenti su uno schema $X$ e sia $U$ un aperto affine. Allora
$$ 0 \to \Gamma(U, \mathcal{F}') \to \Gamma(U, \mathcal{F}) \to \Gamma(U, \mathcal{F}'') \to 0 $$ {#eq:qcoh-sections-exact}
è esatta.
:::

::: proof
Su $U$ la successione è associata alla successione dei moduli di sezioni. Per la parte 1 della @prop:qcoh-tilde-rules o sono esatte tutte e due, o non lo è nessuna.
:::

Su un aperto che non è affine l'ultima applicazione può non essere suriettiva. Lo vediamo su $\mathbb{P}^1$ nelle domande della @sec:qcoh-proj.

## Un fascio che non è quasicoerente

::: example ex:qcoh-dvr (Moduli su due punti)
Sia $A$ un anello di valutazione discreta con campo delle frazioni $K$ e uniformizzante $\pi$. Allora $X = \operatorname{Spec} A$ ha gli aperti $\varnothing$, $\{\eta\} = D(\pi)$ e $X$. Quindi un $\mathcal{O}_X$-modulo è un $A$-modulo $M = \mathcal{F}(X)$, uno spazio vettoriale $V = \mathcal{F}(\{\eta\})$ su $K$, e un'applicazione $A$-lineare $\rho : M \to V$. Ogni terna di questo tipo è un fascio, poiché un ricoprimento di $X$ contiene $X$ stesso. Per la parte 3 del @thm:qcoh-affine è quasicoerente esattamente quando $\rho$ induce un isomorfismo $M_\pi = M \otimes_A K \to V$.

Quindi $(A, K)$ con l'inclusione è il fascio strutturale, e $(K, K)$ è $\widetilde{K}$. La terna $(A, 0)$ non è quasicoerente, e nemmeno $(0, K)$. Questi sono i due modi in cui può fallire il @lem:qcoh-affine-extension. In $(A, 0)$ la sezione $1$ si annulla su $D(\pi)$, ma nessun $\pi^n \cdot 1$ è $0$. In $(0, K)$ nessun $\pi^n \cdot 1$ si estende da $D(\pi)$ a $X$.
:::

::: check chk:qcoh-quasi-coherent
1. Per un anello di valutazione discreta $A$ descrivi il nucleo e il conucleo del morfismo $(0, K) \to (A, K)$ dell'@ex:qcoh-dvr come terne. Quali dei fasci sono quasicoerenti?
2. Sia $X$ l'unione disgiunta di $\operatorname{Spec} A$ e $\operatorname{Spec} B$. Che cos'è un fascio quasicoerente su $X$? Confronta con i moduli su $A \times B$.
3. Il fascio costante $\underline{\mathbb{Z}}$ su $\operatorname{Spec}\mathbb{Z}$ è un $\mathcal{O}$-modulo? $\underline{\mathbb{Q}}$ è un fascio quasicoerente?
4. Dove si usa, nella dimostrazione del @lem:qcoh-affine-extension, che un numero finito di insiemi $D(g_i)$ ricopre $X$?
:::
