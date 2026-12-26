---
title: Omomorfismi
source: content/A4-rings/08-modules/03-modh-homomorphisms.md
source_hash: "cdcc330f"
translator: agent
reviewed_by: ""
---

## Il modulo degli omomorfismi

Siano $M$ e $N$ moduli su $R$. Scriviamo $\operatorname{Hom}_R(M, N)$ per l'insieme degli omomorfismi $M \to N$. Per le applicazioni lineari tra spazi vettoriali, A1 somma due applicazioni e moltiplica un'applicazione per uno scalare, ottenendo uno spazio vettoriale. Lo stesso vale su un anello commutativo.

::: proposition prop:modh-hom-module (Gli omomorfismi formano un modulo)
Per $\varphi, \psi \in \operatorname{Hom}_R(M, N)$ e $r \in R$, poniamo $(\varphi + \psi)(m) = \varphi(m) + \psi(m)$ e $(r\varphi)(m) = r\varphi(m)$. Con queste operazioni $\operatorname{Hom}_R(M, N)$ è un modulo su $R$.
:::

::: proof
La somma $\varphi + \psi$ è un omomorfismo, come si verifica facilmente. Per $r\varphi$ la verifica usa che $R$ è commutativo:
$$ (r\varphi)(sm) = r\varphi(sm) = r(s\varphi(m)) = (rs)\varphi(m) = (sr)\varphi(m) = s\big((r\varphi)(m)\big) . $$
Gli assiomi di un modulo valgono in $\operatorname{Hom}_R(M, N)$, poiché valgono in $N$ in ogni punto $m$.
:::

::: lean prop:modh-hom-module
:::

::: pitfall pit:modh-noncommutative (Gli scalari devono commutare)
Su un anello non commutativo, $m \mapsto r\varphi(m)$ non è necessariamente un omomorfismo. Per l'anello delle matrici $R = M_2(\mathbb{R})$ che agisce su $M = \mathbb{R}^2$, l'applicazione identità è un omomorfismo, ma $m \mapsto rm$ non lo è a meno che $r$ commuti con ogni matrice. Quindi su un anello di questo tipo $\operatorname{Hom}_R(M, N)$ è soltanto un gruppo abeliano. In questo libro $R$ resta commutativo.
:::

Un omomorfismo uscente da $R$ è determinato da un solo valore. Se $\varphi: R \to M$ è un omomorfismo, allora $\varphi(r) = \varphi(r \cdot 1) = r\varphi(1)$. Viceversa, per ogni $m \in M$ l'applicazione $r \mapsto rm$ è un omomorfismo. Questo dimostra la proposizione seguente.

::: proposition prop:modh-hom-from-r (Applicazioni uscenti dall'anello)
L'applicazione $\operatorname{Hom}_R(R, M) \to M$, $\varphi \mapsto \varphi(1)$, è un isomorfismo di moduli su $R$.
:::

::: lean prop:modh-hom-from-r
:::

## Nuclei, immagini e conuclei

Il nucleo e l'immagine di un omomorfismo $\varphi: M \to N$ sono sottomoduli (@prop:modh-kernel-image). Il nucleo misura quanto $\varphi$ è lontano dall'essere iniettiva. Il *conucleo* $\operatorname{coker}\varphi = N / \operatorname{im}\varphi$ misura quanto è lontano dall'essere suriettiva: $\varphi$ è suriettiva esattamente quando $\operatorname{coker}\varphi = 0$.

::: example ex:modh-kernels (Nuclei e conuclei sugli interi)
1. La moltiplicazione per $n \geq 1$ su $\mathbb{Z}$ ha nucleo $0$, immagine $n\mathbb{Z}$ e conucleo $\mathbb{Z}/n$. È iniettiva, ma non suriettiva quando $n \geq 2$.
2. La moltiplicazione per $4$ su $\mathbb{Z}/12$ ha nucleo $\{0, 3, 6, 9\}$ e immagine $\{0, 4, 8\}$. Il conucleo è $(\mathbb{Z}/12)/\{0, 4, 8\} \cong \mathbb{Z}/4$. Il primo teorema di isomorfismo conferma gli ordini: $12 / 4 = 3$.
3. L'applicazione $\varphi: \mathbb{Z}^2 \to \mathbb{Z}^2$ data dalla matrice $\begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$ è iniettiva, poiché il determinante $6$ non è zero. La sua immagine è il sottomodulo $N$ della @fig:modh-z-module, e il suo conucleo è $\mathbb{Z}^2/N \cong \mathbb{Z}/6$ (@ex:modh-quotient).
:::

## Omomorfismi tra gruppi ciclici

Su $\mathbb{Z}$ il modulo $\operatorname{Hom}_{\mathbb{Z}}(M, N)$ può essere molto più piccolo che in algebra lineare. Per esempio, non esiste nessun omomorfismo non nullo $\mathbb{Z}/n \to \mathbb{Z}$: un elemento $a$ con $na = 0$ in $\mathbb{Z}$ è $0$.

::: proposition prop:modh-hom-cyclic (Applicazioni tra gruppi ciclici)
Siano $m, n \geq 1$ e $d = \gcd(m, n)$. Allora $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n) \cong \mathbb{Z}/d$. I $d$ omomorfismi sono $\varphi_k(x) = k \tfrac{n}{d} x$ per $k = 0, 1, \dots, d - 1$.
:::

::: proof
Un omomorfismo $\varphi: \mathbb{Z}/m \to \mathbb{Z}/n$ è determinato da $a = \varphi(1)$, poiché $\varphi(x) = x\varphi(1)$. Il valore $a$ deve soddisfare $ma = \varphi(m \cdot 1) = \varphi(0) = 0$ in $\mathbb{Z}/n$. Viceversa, se $ma = 0$ in $\mathbb{Z}/n$, allora $x \mapsto xa$ è ben definita su $\mathbb{Z}/m$: se $x \equiv x'$ modulo $m$, allora $x - x'$ è un multiplo di $m$, quindi $xa = x'a$. Quindi $\varphi \mapsto \varphi(1)$ è un isomorfismo da $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n)$ al sottomodulo $\{a \in \mathbb{Z}/n : ma = 0\}$.

Scriviamo $m = dm'$ e $n = dn'$ con $\gcd(m', n') = 1$. Allora $n \mid ma$ esattamente quando $n' \mid m'a$, cioè quando $n' \mid a$, per il lemma di Euclide. Quindi il sottomodulo è $\{0, n', 2n', \dots, (d - 1)n'\}$, il sottogruppo ciclico generato da $n'$. Ha $d$ elementi, quindi è isomorfo a $\mathbb{Z}/d$.
:::

::: example ex:modh-hom-z4-z6 (Dagli interi modulo 4 agli interi modulo 6)
Qui $d = \gcd(4, 6) = 2$ e $n' = 3$. Esistono due omomorfismi $\mathbb{Z}/4 \to \mathbb{Z}/6$: l'applicazione nulla, e $\varphi(x) = 3x$, che manda $0, 1, 2, 3$ in $0, 3, 0, 3$. L'applicazione $x \mapsto x$ non è un omomorfismo: manderebbe $4 = 0$ in $4 \neq 0$. La @fig:modh-hom-zm-zn disegna le due applicazioni.
:::

::: figure fig:modh-hom-zm-zn {fig=a4-modh-hom-zm-zn width=0.8}
I due omomorfismi da $\mathbb{Z}/4$ a $\mathbb{Z}/6$, con gli elementi di ciascun gruppo su una circonferenza. A sinistra: l'applicazione nulla manda ogni elemento in $0$. A destra: l'applicazione $x \mapsto 3x$ manda $0$ e $2$ in $0$, e $1$ e $3$ in $3$.
:::

La dimostrazione dà un risultato un po' più generale. Per un ideale $I$ di $R$ e un $R$-modulo $M$, un omomorfismo $R/I \to M$ è determinato dall'immagine $a$ di $1 + I$, e $a$ può essere qualsiasi elemento tale che $ra = 0$ per ogni $r \in I$. L'@exr:modh-hom-zm-zn calcola alcuni di questi moduli.

::: check chk:modh-homomorphisms
1. Quanti omomorfismi ci sono da $\mathbb{Z}/12$ a $\mathbb{Z}/18$? Elenca i loro valori in $1$.
2. Trova il nucleo, l'immagine e il conucleo della moltiplicazione per $6$ su $\mathbb{Z}/9$.
3. L'applicazione $\mathbb{Z}/3 \to \mathbb{Z}/6$, $x \mapsto 2x$, è un omomorfismo? E $x \mapsto x$?
:::
