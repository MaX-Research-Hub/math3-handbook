---
title: Estensione e restrizione degli scalari
source: content/A6-modules/06-hom-adjunction/05-hadj-scalars.md
source_hash: "b157117d"
translator: agent
reviewed_by: ""
---

## Due modi di cambiare l'anello

Sia $\varphi: R \to S$ un omomorfismo di anelli. Ogni $S$-modulo sinistro $N$ è un $R$-modulo sinistro tramite $r \cdot n = \varphi(r)n$. Questa è la [[restriction-of-scalars|restrizione degli scalari]], come per i campi in A2. L'anello $S$ è un $(S, R)$-bimodulo, con $s \cdot s' \cdot r = ss'\varphi(r)$. Quindi per un $R$-modulo sinistro $M$, il gruppo $S \otimes_R M$ è un $S$-modulo sinistro (@prop:tnsm-bimodule). Per anelli commutativi questa è l'estensione degli scalari (@def:tnsm-extension-of-scalars). L'applicazione $\iota: M \to S \otimes_R M$, $m \mapsto 1 \otimes m$, è $R$-lineare.

::: theorem thm:hadj-scalars (Estensione e restrizione degli scalari)
Sia $\varphi: R \to S$ un omomorfismo di anelli, $M$ un $R$-modulo sinistro e $N$ un $S$-modulo sinistro. L'applicazione
$$ \operatorname{Hom}_S(S \otimes_R M, N) \to \operatorname{Hom}_R(M, N), \qquad f \mapsto f\iota , $$
è un isomorfismo di gruppi abeliani. La sua inversa manda $g$ nell'applicazione con $s \otimes m \mapsto s\, g(m)$. Quindi ogni applicazione $R$-lineare $M \to N$ si estende in modo unico a un'applicazione $S$-lineare $S \otimes_R M \to N$.
:::

::: proof
Applichiamo il @thm:hadj-adjunction al $(S, R)$-bimodulo $S$:
$$ \operatorname{Hom}_S(S \otimes_R M, N) \cong \operatorname{Hom}_R(M, \operatorname{Hom}_S(S, N)) . $$
L'applicazione $\operatorname{Hom}_S(S, N) \to N$, $h \mapsto h(1)$, è un isomorfismo di gruppi (@prop:modh-hom-from-r). È $R$-lineare rispetto alla struttura di modulo del punto 1 del @thm:hadj-adjunction, poiché $(rh)(1) = h(\varphi(r)) = \varphi(r)h(1)$. La composizione manda $f$ in $m \mapsto \Phi(f)(m)(1) = f(1 \otimes m)$, cioè in $f\iota$. L'inversa manda $g$ nell'applicazione con $s \otimes m \mapsto h_m(s)$, dove $h_m(1) = g(m)$, quindi $h_m(s) = s\,g(m)$.
:::

::: lean thm:hadj-scalars
:::

::: example ex:hadj-scalars (Cambi di anello)
Sia $A$ un gruppo abeliano.

1. Lungo $\mathbb{Z} \to \mathbb{Q}$: per uno spazio vettoriale $V$ su $\mathbb{Q}$, $\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q} \otimes A, V) \cong \operatorname{Hom}_{\mathbb{Z}}(A, V)$. Per $A$ finito entrambi i membri sono $0$: $\mathbb{Q} \otimes A = 0$ (@prop:tnsm-q-torsion), e $V$ non ha elementi di ordine finito tranne $0$.
2. Lungo $\mathbb{Z} \to \mathbb{F}_p$: $\mathbb{F}_p \otimes A \cong A/pA$ (@thm:tnsm-quotient). Quindi per uno spazio vettoriale $V$ su $\mathbb{F}_p$, $\operatorname{Hom}_{\mathbb{F}_p}(A/pA, V) \cong \operatorname{Hom}_{\mathbb{Z}}(A, V)$. Ogni applicazione additiva $A \to V$ è $0$ su $pA$.
3. Lungo $\mathbb{R} \to \mathbb{C}$: le applicazioni lineari complesse $\mathbb{C}^n \to \mathbb{C}^m$ sono le applicazioni lineari reali $\mathbb{R}^n \to \mathbb{C}^m$. Entrambe hanno dimensione reale $2mn$.
:::

## Moduli indotti

Sia $G$ un gruppo finito, $H$ un sottogruppo e $k$ un campo. Allora $k[H]$ è un sottoanello di $k[G]$ (@def:lmod-group-algebra). Un $k[G]$-modulo è uno spazio vettoriale con un'azione di $G$ (@prop:lmod-group-action). Per un $k[G]$-modulo $W$, lo stesso spazio considerato come $k[H]$-modulo si scrive $\operatorname{Res} W$.

::: definition def:hadj-induced-module (Modulo indotto)
Sia $H$ un sottogruppo di un gruppo finito $G$, $k$ un campo e $V$ un $k[H]$-modulo. Il **modulo indotto** è il $k[G]$-modulo
$$ \operatorname{Ind}_H^G V = k[G] \otimes_{k[H]} V , \qquad g(x \otimes v) = gx \otimes v . $$
:::

::: lean def:hadj-induced-module
:::

Scegliamo dei rappresentanti $g_1, \dots, g_t$ delle classi laterali sinistre, $G = g_1 H \cup \dots \cup g_t H$ con $t = [G : H]$. Come $k[H]$-modulo destro, $k[G] = \bigoplus_i g_i k[H]$, e $x \mapsto g_i x$ è un isomorfismo $k[H] \to g_i k[H]$. Per la @prop:tnsm-direct-sums e la @prop:tnsm-unit,
$$ \operatorname{Ind}_H^G V = \bigoplus_{i=1}^t g_i \otimes V , \qquad \dim \operatorname{Ind}_H^G V = [G : H] \dim V . $$
Per $g \in G$, scriviamo $gg_i = g_j h$ con $h \in H$. Allora $g(g_i \otimes v) = g_j \otimes hv$. Quindi $g$ permuta le $t$ copie di $V$ come permuta le classi laterali, e agisce tramite un elemento di $H$ al loro interno.

::: example ex:hadj-induced-s3 (Da due elementi a $S_3$)
Sia $G = S_3$, $H = \{e, (1\,2)\}$ e $V = k$, dove ogni $h \in H$ agisce come l'identità. Due elementi $g$ e $g'$ stanno nella stessa classe laterale di $H$ esattamente quando $g(3) = g'(3)$, quindi $e$, $(1\,3)$ e $(2\,3)$ sono rappresentanti. Poniamo $x_i = g \otimes 1$ per il rappresentante $g$ con $g(3) = i$. Poiché ogni $h$ fissa $V$, $g x_i = x_{g(i)}$. Quindi $\operatorname{Ind}_H^G k$ è $k^3$ con $S_3$ che permuta le coordinate. La @fig:hadj-induced mostra le tre copie di $V$.
:::

::: figure fig:hadj-induced {fig=a6-hadj-induced width=0.85}
Il modulo indotto $\operatorname{Ind}_H^G V$ per $G = S_3$ e $H = \{e, (1\,2)\}$. Le tre classi laterali $H$, $(1\,3)H$ e $(2\,3)H$ portano ciascuna una copia di $V$. Le frecce mostrano l'azione di $(1\,3)$: scambia le copie sopra $H$ e $(1\,3)H$, e fissa la copia sopra $(2\,3)H$, dove agisce come $(1\,2) \in H$, poiché $(1\,3)(2\,3) = (2\,3)(1\,2)$.
:::

::: proposition prop:hadj-frobenius-reciprocity (Reciprocità di Frobenius)
Sia $H$ un sottogruppo di un gruppo finito $G$, $V$ un $k[H]$-modulo e $W$ un $k[G]$-modulo. Allora
$$ \operatorname{Hom}_{k[G]}(\operatorname{Ind}_H^G V, W) \cong \operatorname{Hom}_{k[H]}(V, \operatorname{Res} W), \qquad f \mapsto \bigl(v \mapsto f(1 \otimes v)\bigr) . $$
:::

::: proof
Questo è il @thm:hadj-scalars per l'inclusione $k[H] \to k[G]$.
:::

::: lean prop:hadj-frobenius-reciprocity
:::

Nell'@ex:hadj-induced-s3, prendiamo $W = k$, dove ogni $g$ agisce come l'identità. Il membro destro è $\operatorname{Hom}_{k[H]}(k, k) = k$, di dimensione $1$. A sinistra, un'applicazione $S_3$-lineare $f: k^3 \to k$ soddisfa $f(x_i) = f(x_{g(i)})$ per ogni $g$, quindi è un multiplo di $x_i \mapsto 1$. Prendiamo invece $W = k$, dove $g$ agisce con il suo segno, e supponiamo che $k$ abbia caratteristica diversa da $2$. Il membro destro è $0$, poiché $(1\,2)$ agisce come $1$ su $V$ e come $-1$ su $W$. A sinistra, $f(x_3) = f((1\,2)x_3) = -f(x_3)$, quindi $f(x_3) = 0$, e $x_1 = (1\,3)x_3$ e $x_2 = (2\,3)x_3$ danno $f = 0$. A8 usa le dimensioni in questa regola per calcolare i caratteri.

::: check chk:hadj-scalars
1. Trova la dimensione di $\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/3), \mathbb{Q})$.
2. Sia $G = \{e, g, g^2, g^3\}$ ciclico di ordine $4$ e $H = \{e, g^2\}$. Fai agire $H$ su $k$ come l'identità. Descrivi $\operatorname{Ind}_H^G k$ con una base e l'azione di $g$.
3. Usa la @prop:hadj-frobenius-reciprocity per trovare $\dim \operatorname{Hom}_{k[S_3]}(k^3, k^3)$ per il modulo $k^3$ dell'@ex:hadj-induced-s3.
:::
