---
title: Quali applicazioni vengono dall'algebra?
source: content/G12-lie-groups/04-lie-correspondence/01-lcor-opening.md
source_hash: "8d226468"
translator: agent
reviewed_by: ""
---

Sia $\rho \colon SU(2) \to SO(3)$ il rivestimento del @thm:lgp-su2-so3. Scrivi gli elementi di $SU(2)$ come quaternioni unitari $q$. Allora $\rho(q)$ è la rotazione $v \mapsto qv\bar q$ dello spazio dei quaternioni immaginari. Il differenziale $d\rho_1 \colon \mathfrak{su}(2) \to \mathfrak{so}(3)$ è un isomorfismo. Quindi l'inversa
$$ \varphi = (d\rho_1)^{-1} \colon \mathfrak{so}(3) \to \mathfrak{su}(2) $$
è ancora un omomorfismo di algebre di Lie. L'applicazione $d\rho_1$ viene da un omomorfismo di gruppi. E l'applicazione $\varphi$?

::: example ex:lcor-no-inverse (Un isomorfismo che nessun omomorfismo induce)
Supponi che $F \colon SO(3) \to SU(2)$ sia un omomorfismo di gruppi di Lie con $dF_I = \varphi$. Allora $F \circ \rho$ è un omomorfismo da $SU(2)$ in se stesso, e il suo differenziale in $1$ è $\varphi \circ d\rho_1$, l'identità. L'identità di $SU(2)$ ha lo stesso differenziale. Poiché $SU(2)$ è connesso, il @thm:lgp-homomorphism dà $F \circ \rho = \mathrm{id}$. Ma $\rho(-1) = I = \rho(1)$, quindi $F(\rho(-1)) = F(\rho(1))$. Questo significa che $-1 = 1$, e questo è falso. Quindi non esiste un $F$ di questo tipo.
:::

Per vedere che cosa non va, prova a costruire $F$. Un omomorfismo con differenziale $\varphi$ deve mandare $\exp X$ in $\exp \varphi(X)$. La rotazione di angolo $\theta$ attorno all'asse $\mathbf{n}$ va quindi nel quaternione $\cos(\theta/2) + \sin(\theta/2)\mathbf{n}$. Per angoli piccoli questa è una buona regola. Seguila lungo il cammino delle rotazioni attorno a un asse da $0$ a $2\pi$. Il cammino delle rotazioni torna a $I$, mentre il cammino dei quaternioni termina in $-1$. Quindi la regola assegna due valori a $I$.

Il problema è un laccio. Se il laccio delle rotazioni si potesse contrarre a un punto in $SO(3)$, allora il punto finale in $SU(2)$ si muoverebbe con continuità durante la contrazione. Rimarrebbe nell'insieme $\rho^{-1}(I) = \{1, -1\}$, quindi non si muoverebbe affatto, e per il laccio costante è $1$. Poiché è $-1$, il laccio non si può contrarre.

Dimostriamo che i lacci sono l'unico problema. La tabella riassume i risultati principali di questo capitolo. In tabella, $\mathfrak{g}$ e $\mathfrak{h}$ sono le algebre di Lie di $G$ e $H$.

| Algebra | Gruppo | Dove |
| --- | --- | --- |
| una sottoalgebra di $\mathfrak{g}$ | esattamente un sottogruppo di Lie connesso di $G$ | @thm:lcor-subgroup |
| un omomorfismo $\mathfrak{g} \to \mathfrak{h}$ | esattamente un omomorfismo $G \to H$, se $G$ è semplicemente connesso | @thm:lcor-integrate |
| un'algebra di Lie reale di dimensione finita | esattamente un gruppo di Lie semplicemente connesso, a meno di isomorfismo | @thm:lcor-lie-third |
| la stessa algebra | i quozienti di questo gruppo per i suoi sottogruppi centrali discreti | @cor:lcor-equivalence |

Questi risultati insieme formano la **corrispondenza di Lie**. Uno spazio topologico è [[simply-connected-space|semplicemente connesso]] quando è connesso per archi e ogni laccio al suo interno si può contrarre a un punto (@def:fgrp-simply-connected). Quindi un gruppo semplicemente connesso è sempre connesso.

Usiamo più volte due fatti. Un omomorfismo $F$ di gruppi di Lie soddisfa $F(\exp X) = \exp dF_e(X)$. Due omomorfismi da un gruppo connesso con lo stesso differenziale in $e$ sono uguali. Tutti e due sono parti del @thm:lgp-homomorphism.

::: check chk:lcor-opening
1. Sia $\gamma(\theta)$ la rotazione di angolo $\theta$ attorno all'asse $\mathbf{n}$, per $0 \le \theta \le 6\pi$. Dove finisce il cammino dei quaternioni che gli sta sopra, se parte da $1$?
2. Quale omomorfismo $SU(2) \to SO(3)$ ha differenziale $0$?
3. Per $c \in \mathbb{R}$, l'applicazione $x \mapsto cx$ è un omomorfismo dell'algebra di Lie $\mathbb{R}$. Per quali valori di $c$ è il differenziale di un omomorfismo dalla circonferenza $U(1)$ in se stesso, se scriviamo l'algebra di $U(1)$ come $i\mathbb{R}$?
:::
