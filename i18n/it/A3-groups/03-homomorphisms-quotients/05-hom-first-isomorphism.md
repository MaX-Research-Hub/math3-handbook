---
title: Il primo teorema di isomorfismo
source: content/A3-groups/03-homomorphisms-quotients/05-hom-first-isomorphism.md
source_hash: "1fa69c44"
translator: agent
reviewed_by: ""
---

Nella @fig:hom-fibres la riduzione $\mathbb{Z}/12 \to \mathbb{Z}/4$ incolla le classi laterali del suo nucleo, e ogni classe laterale va in un elemento di $\mathbb{Z}/4$. Quindi le classi laterali del nucleo sono in biiezione con l'immagine, e la biiezione rispetta le somme. Questo vale per ogni omomorfismo, ed è lo strumento principale del capitolo.

## Applicazioni da un quoziente

::: proposition prop:hom-universal (Applicazioni da un quoziente)
Sia $N$ un sottogruppo normale di $G$, e sia $\varphi : G \to H$ un omomorfismo con $N \subseteq \ker \varphi$. Allora esiste un unico omomorfismo $\bar\varphi : G/N \to H$ tale che $\bar\varphi(aN) = \varphi(a)$ per ogni $a$, cioè tale che $\bar\varphi \circ \pi = \varphi$. La sua immagine è $\operatorname{im} \varphi$, e il suo nucleo è $\{aN : a \in \ker \varphi\}$.
:::

::: proof
Se $aN = bN$, allora $a^{-1}b \in N \subseteq \ker \varphi$, quindi $\varphi(a) = \varphi(b)$ per la @prop:hom-injective-kernel. Per la @prop:well-defined-quotient-map esiste esattamente una funzione $\bar\varphi$ con $\bar\varphi(aN) = \varphi(a)$. È un omomorfismo: $\bar\varphi((aN)(bN)) = \bar\varphi(abN) = \varphi(ab) = \varphi(a)\varphi(b)$. I suoi valori sono quelli di $\varphi$, e $\bar\varphi(aN) = e$ esattamente quando $a \in \ker \varphi$.
:::

## Il teorema

::: theorem thm:hom-first-isomorphism (Primo teorema di isomorfismo)
Sia $\varphi : G \to H$ un omomorfismo. Allora
$$ G/\ker \varphi \cong \operatorname{im} \varphi , $$
tramite l'isomorfismo $\bar\varphi(a \ker \varphi) = \varphi(a)$.
:::

::: proof
Prendiamo $N = \ker \varphi$, che è normale per la @prop:hom-kernel-normal, nella @prop:hom-universal. L'applicazione $\bar\varphi$ è un omomorfismo su $\operatorname{im} \varphi$. Il suo nucleo è $\{aN : a \in N\} = \{N\}$, che contiene solo l'identità di $G/N$, quindi $\bar\varphi$ è iniettiva per la @prop:hom-injective-kernel.
:::

La @fig:hom-first-isomorphism rappresenta il teorema come un triangolo. L'applicazione $\varphi$ è la applicazione quoziente $\pi$, che incolla ogni classe laterale del nucleo in un punto, seguita dall'isomorfismo $\bar\varphi$. Per $G$ finito il teorema contiene l'@eq:hom-count, poiché $|G|/|\ker \varphi| = |\operatorname{im} \varphi|$.

::: figure fig:hom-first-isomorphism {fig=a3-hom-first-isomorphism width=0.9}
Il primo teorema di isomorfismo. A sinistra: un omomorfismo $\varphi$ si scompone nell'applicazione quoziente $\pi : G \to G/\ker \varphi$ seguita dall'isomorfismo $\bar\varphi$. A destra: il caso di $\det$ su $\mathrm{GL}_n(\mathbb{R})$, con nucleo $\mathrm{SL}_n(\mathbb{R})$ e immagine $\mathbb{R}^{\times}$.
:::

Per dimostrare che un quoziente $G/N$ è isomorfo a un gruppo noto $H$, trova un omomorfismo da $G$ su $H$ con nucleo $N$. Allora il teorema completa la dimostrazione, e non serve mai fare calcoli con le classi laterali.

::: example ex:hom-first-isomorphism (Quozienti identificati)
1. L'applicazione $x \mapsto (\cos 2\pi x, \sin 2\pi x)$, scritta come $x \mapsto e^{2\pi i x}$ nei numeri complessi, è un omomorfismo da $(\mathbb{R}, +)$ sul gruppo della circonferenza, cioè i numeri complessi di valore assoluto 1 rispetto alla moltiplicazione. Il suo nucleo è $\mathbb{Z}$. Quindi $\mathbb{R}/\mathbb{Z}$ è isomorfo al gruppo della circonferenza, come suggerisce la @fig:hom-circle-quotient.
2. $\det : \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$ è suriettiva con nucleo $\mathrm{SL}_n(\mathbb{R})$, quindi $\mathrm{GL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{R}) \cong \mathbb{R}^{\times}$. Due matrici stanno nella stessa classe laterale di $\mathrm{SL}_n(\mathbb{R})$ esattamente quando hanno lo stesso determinante. La @fig:hom-det-level-sets disegna queste classi laterali sulle matrici diagonali.
3. Per $n \geq 2$, $\operatorname{sgn} : S_n \to \{1, -1\}$ è suriettiva con nucleo $A_n$, quindi $S_n/A_n$ ha ordine 2.
4. Per un elemento $g$ di ordine $m$, l'applicazione $k \mapsto g^k$ da $\mathbb{Z}$ su $\langle g \rangle$ ha nucleo $m\mathbb{Z}$. Quindi $\langle g \rangle \cong \mathbb{Z}/m$. Se $g$ ha ordine infinito, il nucleo è $\{0\}$ e $\langle g \rangle \cong \mathbb{Z}$. Ogni gruppo ciclico è isomorfo a $\mathbb{Z}$ oppure a un $\mathbb{Z}/m$.
5. La riduzione $\mathbb{Z}/12 \to \mathbb{Z}/4$ è suriettiva con nucleo $\{0, 4, 8\}$, quindi il quoziente dell'@ex:hom-quotients è isomorfo a $\mathbb{Z}/4$.
:::

::: figure fig:hom-det-level-sets {fig=a3-hom-det-level-sets width=0.55}
Le classi laterali di $\mathrm{SL}_2(\mathbb{R})$ intersecate con le matrici diagonali invertibili $\operatorname{diag}(a, b)$. La classe laterale di determinante $c$ le interseca nell'iperbole $ab = c$. La coppia spessa blu è $c = 1$, le matrici diagonali in $\mathrm{SL}_2(\mathbb{R})$. I due punti $\operatorname{diag}(2, 1)$ e $\operatorname{diag}(1, 2)$ stanno nella stessa classe laterale.
:::

## Contare gli omomorfismi

Il teorema limita gli omomorfismi tra gruppi finiti. Se $\varphi : G \to H$ è un omomorfismo, $|\operatorname{im} \varphi|$ divide $|G|$, poiché è uguale a $[G : \ker \varphi]$, e divide $|H|$ per il teorema di Lagrange. Per esempio, un omomorfismo da $S_3$ a $\mathbb{Z}/4$ ha immagine di ordine 1 oppure 2. Un'immagine di ordine 2 richiede un nucleo di ordine 3, che è $A_3$, e allora l'applicazione è determinata: manda $A_3$ in $0$ e le trasposizioni in $2$. Quindi esistono esattamente due omomorfismi da $S_3$ a $\mathbb{Z}/4$.

::: check chk:hom-first-isomorphism
1. Usa il primo teorema di isomorfismo per dimostrare che $\mathbb{C}^{\times}/\{z : |z| = 1\}$ è isomorfo ai reali positivi con la moltiplicazione.
2. Esiste un omomorfismo da $\mathbb{Z}/6$ su $S_3$?
3. Qual è il nucleo dell'applicazione $\mathbb{Z} \times \mathbb{Z} \to \mathbb{Z}$, $(a, b) \mapsto a + b$, e che cosa dà il teorema?
:::
