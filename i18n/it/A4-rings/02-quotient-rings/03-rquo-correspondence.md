---
title: La corrispondenza degli ideali
source: content/A4-rings/02-quotient-rings/03-rquo-correspondence.md
source_hash: "30b1dbd3"
translator: agent
reviewed_by: ""
---

Gli ideali di un quoziente $R/I$ provengono dagli ideali di $R$ che contengono $I$. Le dimostrazioni di questa sezione ripetono quelle per i gruppi in A3, con una riga in più sui prodotti.

## Immagini e controimmagini di ideali

::: proposition prop:rquo-image-preimage (Immagini e controimmagini)
Sia $\varphi : R \to S$ un omomorfismo di anelli.

1. Se $J$ è un ideale di $S$, allora $\varphi^{-1}(J)$ è un ideale di $R$ e contiene $\ker\varphi$.
2. Se $\varphi$ è suriettivo e $I$ è un ideale di $R$, allora $\varphi(I)$ è un ideale di $S$.
:::

::: proof
1. La controimmagine di un sottogruppo è un sottogruppo. Se $a \in \varphi^{-1}(J)$ e $r \in R$, allora $\varphi(ra) = \varphi(r)\varphi(a) \in J$, poiché $J$ assorbe i prodotti, e allo stesso modo $\varphi(ar) \in J$. Quindi $\varphi^{-1}(J)$ è un ideale. Contiene $\ker\varphi = \varphi^{-1}(\{0\})$, poiché $0 \in J$.
2. L'immagine di un sottogruppo è un sottogruppo. Sia $s \in S$ e $b \in \varphi(I)$, diciamo $b = \varphi(a)$ con $a \in I$. Poiché $\varphi$ è suriettivo, $s = \varphi(r)$ per un certo $r$, e $sb = \varphi(ra) \in \varphi(I)$. Allo stesso modo $bs \in \varphi(I)$.
:::

::: lean prop:rquo-image-preimage
:::

Il punto 2 richiede che $\varphi$ sia suriettivo. L'inclusione $\mathbb{Z} \to \mathbb{Q}$ manda l'ideale $2\mathbb{Z}$ in $2\mathbb{Z}$, che non è un ideale di $\mathbb{Q}$, poiché non contiene $\tfrac12 \cdot 2 = 1$.

## Teorema di corrispondenza

::: theorem thm:rquo-correspondence (Teorema di corrispondenza per gli anelli)
Sia $I$ un ideale di $R$ e sia $\pi : R \to R/I$ l'applicazione quoziente. La regola $J \mapsto J/I = \pi(J)$ è una biiezione dagli ideali $J$ di $R$ con $I \subseteq J$ agli ideali di $R/I$. La sua inversa è $K \mapsto \pi^{-1}(K)$, ed entrambe le applicazioni conservano l'inclusione: $J_1 \subseteq J_2$ esattamente quando $J_1/I \subseteq J_2/I$.
:::

::: proof
Per il @thm:hom-correspondence applicato ai gruppi additivi, $J \mapsto \pi(J)$ è una biiezione dai sottogruppi di $(R, +)$ che contengono $I$ ai sottogruppi di $(R/I, +)$, con inversa $K \mapsto \pi^{-1}(K)$, ed entrambe le applicazioni conservano l'inclusione. Per la @prop:rquo-image-preimage, $\pi$ manda ideali in ideali, poiché è suriettiva, e $\pi^{-1}$ manda ideali in ideali. Quindi la biiezione si restringe a una biiezione tra gli ideali.
:::

::: lean thm:rquo-correspondence
:::

::: example ex:rquo-z12 (Gli ideali di $\mathbb{Z}/12$)
Per il @thm:rng-ideals-of-z gli ideali di $\mathbb{Z}$ sono gli insiemi $d\mathbb{Z}$ con $d \geq 0$. L'ideale $d\mathbb{Z}$ contiene $12\mathbb{Z}$ esattamente quando $d$ divide 12. Quindi $\mathbb{Z}/12$ ha sei ideali, uno per ciascuno dei valori $d = 1, 2, 3, 4, 6, 12$. L'ideale corrispondente a $d$ è l'insieme $(\bar d)$ dei multipli di $\bar d$, e ha $12/d$ elementi. Per esempio, $(\bar 8) = \{\bar 0, \bar 4, \bar 8\} = (\bar 4)$, poiché $\gcd(8, 12) = 4$. La @fig:rquo-correspondence disegna i due reticoli degli ideali.
:::

::: figure fig:rquo-correspondence {fig=a4-rquo-correspondence width=0.95}
A sinistra: gli ideali $d\mathbb{Z}$ di $\mathbb{Z}$ che contengono $12\mathbb{Z}$, con un segmento da ogni ideale verso gli ideali che lo contengono. A destra: gli ideali $(\bar d)$ di $\mathbb{Z}/12$, ciascuno con il proprio numero di elementi. I due diagrammi hanno la stessa forma.
:::

## Quozienti di quozienti

::: proposition prop:rquo-third-isomorphism (Terzo teorema di isomorfismo per gli anelli)
Siano $I \subseteq J$ ideali di $R$. Allora $J/I$ è un ideale di $R/I$, e
$$ (R/I)/(J/I) \cong R/J, \qquad (a + I) + J/I \mapsto a + J . $$
:::

::: lean prop:rquo-third-isomorphism
:::

La dimostrazione è l'@exr:rquo-third-proof. Applica la @prop:rquo-universal all'applicazione quoziente $R \to R/J$, e poi il @thm:rquo-first-isomorphism. Per esempio, $(\mathbb{Z}/12)/(\bar 4) \cong \mathbb{Z}/4$: ridurre modulo 12 e poi modulo 4 equivale a ridurre modulo 4.

Il teorema ci permette di prendere un quoziente in due passi, in qualsiasi ordine. Ecco un caso che usa la @sec:rquo-adjoin.

::: example ex:rquo-two-steps (Gli interi gaussiani modulo 3, ancora)
Sia $J = (3, x^2 + 1)$ in $\mathbb{Z}[x]$. Prendiamo il quoziente $\mathbb{Z}[x]/J$ in due ordini diversi.

Prima eliminiamo $x^2 + 1$. Per l'@ex:rquo-integer-adjoin, $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$ con $x \mapsto i$. Con questa applicazione $J$ va nell'ideale generato da $3$ e $i^2 + 1 = 0$, cioè in $(3)$. Quindi $\mathbb{Z}[x]/J \cong \mathbb{Z}[i]/(3)$ per la @prop:rquo-third-isomorphism.

Ora eliminiamo prima $3$. La riduzione dei coefficienti modulo 3 manda $\mathbb{Z}[x]$ su $\mathbb{F}_3[x]$, e il suo nucleo è $(3)$, cioè i polinomi i cui coefficienti sono tutti multipli di 3. Con questa applicazione $J$ va nell'ideale $(x^2 + 1)$ di $\mathbb{F}_3[x]$. Quindi $\mathbb{Z}[x]/J \cong \mathbb{F}_3[x]/(x^2 + 1)$.

Insieme, $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$. Le nove classi della @fig:rquo-gaussian-classes sono le nove classi $a + b\alpha$ con $a$, $b$ in $\mathbb{F}_3$ e $\alpha^2 = -1$.
:::

## Un sottoanello e un ideale

::: proposition prop:rquo-second-isomorphism (Secondo teorema di isomorfismo per gli anelli)
Sia $S$ un sottoanello di $R$ e $I$ un ideale di $R$. Allora $S + I = \{s + a : s \in S, a \in I\}$ è un sottoanello di $R$, l'insieme $S \cap I$ è un ideale di $S$, e
$$ S/(S \cap I) \cong (S + I)/I, \qquad s + S \cap I \mapsto s + I . $$
:::

::: proof
L'insieme $S + I$ contiene 1 ed è chiuso rispetto alle differenze. È chiuso rispetto ai prodotti, poiché
$$ (s + a)(s' + a') = ss' + (sa' + as' + aa') $$
con $ss' \in S$ e la parentesi in $I$. Sia $\psi : S \to R/I$ l'applicazione $\psi(s) = s + I$, l'applicazione quoziente ristretta a $S$. È un omomorfismo di anelli con nucleo $S \cap I$, che è quindi un ideale di $S$. La sua immagine è l'insieme delle classi $s + I$, e ogni classe $(s + a) + I$ con $a \in I$ è una di queste. Quindi l'immagine è $(S + I)/I$, e il @thm:rquo-first-isomorphism dà l'isomorfismo.
:::

::: lean prop:rquo-second-isomorphism
:::

::: example ex:rquo-second-z5 (Una seconda occhiata a $\mathbb{Z}[i]/(2 + i)$)
Sia $R = \mathbb{Z}[i]$, $S = \mathbb{Z}$ e $I = (2 + i)$. Ogni $a + bi$ è uguale a $b(2 + i) + (a - 2b)$, quindi $S + I = R$.

Ora troviamo $S \cap I$. Contiene $5 = (2 + i)(2 - i)$. Viceversa, sia $n$ un intero in $I$, diciamo $n = (2 + i)(c + di)$. Prendiamo il quadrato del valore assoluto: $n^2 = 5(c^2 + d^2)$. Quindi 5 divide $n^2$ e, poiché 5 è primo, divide $n$. Quindi $S \cap I = 5\mathbb{Z}$ e $\mathbb{Z}/5 \cong \mathbb{Z}[i]/(2 + i)$. Nella @fig:rquo-opening ogni classe incontra l'asse reale in una classe di $\mathbb{Z}$ modulo 5.
:::

::: check chk:rquo-correspondence
1. Elenca gli ideali di $\mathbb{Z}/18$ e il loro numero di elementi.
2. Quale ideale di $\mathbb{Z}$ corrisponde all'ideale $(\bar 6)$ di $\mathbb{Z}/20$?
3. Usa la @prop:rquo-third-isomorphism per identificare $(\mathbb{Z}/30)/(\bar 6)$.
4. Sia $S = \mathbb{Z}$ e $I = (3)$ in $\mathbb{Z}[i]$. Trova $S \cap I$ e $S + I$.
:::
