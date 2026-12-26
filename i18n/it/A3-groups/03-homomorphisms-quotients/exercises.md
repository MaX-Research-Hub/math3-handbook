---
title: Esercizi
source: content/A3-groups/03-homomorphisms-quotients/exercises.md
source_hash: "ad7263da"
translator: agent
reviewed_by: ""
---

::: exercise exr:hom-test-maps {level=1}
Quali di queste applicazioni sono omomorfismi? Giustifica ogni risposta.

1. $\mathbb{Z} \to \mathbb{Z}$, $x \mapsto 3x$.
2. $\mathbb{R}^{\times} \to \mathbb{R}^{\times}$, $x \mapsto \lvert x \rvert$.
3. $(\mathbb{R}, +) \to (\mathbb{R}, +)$, $x \mapsto x^2$.
4. $\mathrm{GL}_2(\mathbb{R}) \to \mathrm{GL}_2(\mathbb{R})$, $A \mapsto A^{-1}$.
5. $\mathbb{Z}/6 \to \mathbb{Z}/3$, $a \mapsto a \bmod 3$.
6. $S_3 \to S_3$, $\sigma \mapsto (1\ 2)\sigma$.
:::

::: exercise exr:hom-kernels-images {level=1}
Trova il nucleo e l'immagine di ciascun omomorfismo.

1. $\mathbb{Z} \to \mathbb{Z}/6$, $x \mapsto 4x \bmod 6$.
2. $\mathbb{C}^{\times} \to \mathbb{R}^{\times}$, $z \mapsto \lvert z \rvert$.
3. $D_4 \to \{1, -1\}$, che manda le rotazioni in $1$ e le riflessioni in $-1$.
4. $\mathbb{Z}/12 \to \mathbb{Z}/12$, $x \mapsto 3x$.
:::

::: exercise exr:hom-normal-d4 {level=1}
La @fig:cos-opening mostra i dieci sottogruppi di $D_4$. Stabilisci quali di essi sono normali e verifica che ce ne siano sei.
:::

::: exercise exr:hom-aut-z8 {level=2}
Elenca gli automorfismi di $\mathbb{Z}/8$ come applicazioni $\mu_k$. Scrivi la tabella di $\operatorname{Aut}(\mathbb{Z}/8)$ e dimostra che è isomorfo al gruppo di Klein, non a $\mathbb{Z}/4$.
:::

::: exercise exr:hom-center-dn {level=2}
Sia $n \geq 3$. Dimostra che $Z(D_n) = \{e\}$ per $n$ dispari, e che $Z(D_n) = \{e, r^{n/2}\}$ per $n$ pari.
:::

::: exercise exr:hom-z2-mod-diagonal {level=2}
Dimostra che $(\mathbb{Z} \times \mathbb{Z})/\langle (1, 1) \rangle \cong \mathbb{Z}$. Che cos'è $(\mathbb{Z} \times \mathbb{Z})/\langle (2, 0) \rangle$?
:::

::: exercise exr:hom-center-cyclic-quotient {level=2}
Sia $G$ un gruppo tale che $G/Z(G)$ sia ciclico. Dimostra che $G$ è abeliano. Concludi che non esiste un gruppo $G$ di ordine 8 con $|Z(G)| = 4$.
:::

::: exercise exr:hom-commutator-dn {level=2}
Sia $n \geq 3$. Dimostra che $D_n' = \langle r^2 \rangle$. Trova l'ordine di $D_n/D_n'$ per $n$ dispari e per $n$ pari.
:::

::: exercise exr:hom-homs-z6-z4 {level=2}
1. Trova tutti gli omomorfismi da $\mathbb{Z}/6$ a $\mathbb{Z}/4$.
2. Dimostra che il numero di omomorfismi da $\mathbb{Z}/m$ a $\mathbb{Z}/n$ è $\gcd(m, n)$.
:::

::: exercise exr:hom-quotient-table {level=2 compute=true}
Usa il pacchetto dell'@alg:hom-quotient-table.

1. Costruisci la tabella di $S_4$ a partire dai generatori $(1\ 2\ 3\ 4)$ e $(1\ 2)$, e dal sottogruppo $V$ generato da $(1\ 2)(3\ 4)$ e $(1\ 3)(2\ 4)$. Stampa la tabella di $S_4/V$ e verifica che non è abeliano.
2. Trova gli ordini delle sei classi laterali e spiega perché $S_4/V \cong S_3$.
3. Fai lo stesso per $D_4$ e il suo sottogruppo delle rotazioni $\langle r \rangle$.
:::

::: exercise exr:hom-correspondence-proof {level=3}
Dimostra il @thm:hom-correspondence. Mostra che $\pi(H)$ è un sottogruppo e che $\pi^{-1}(\bar H)$ è un sottogruppo che contiene $N$, che le due applicazioni sono inverse l'una dell'altra, e che conservano l'inclusione, l'indice e la normalità.
:::

::: exercise exr:hom-second-proof {level=3}
Dimostra il @thm:hom-second-isomorphism.
:::

::: exercise exr:hom-inner-center {level=3}
Dimostra che $\operatorname{Inn}(G) \cong G/Z(G)$. Trova $\operatorname{Inn}(D_4)$ e $\operatorname{Inn}(S_3)$.
:::

::: exercise exr:hom-aut-cyclic-proof {level=3}
Dimostra la @prop:hom-aut-cyclic.
:::

::: exercise exr:hom-no-onto-q8-z4 {level=3}
Dimostra che non esiste alcun omomorfismo suriettivo da $Q_8$ a $\mathbb{Z}/4$, benché $Q_8$ abbia elementi di ordine 4.
:::

::: exercise exr:hom-squares {level=3}
Sia $G^2$ il sottogruppo di $G$ generato dai quadrati $x^2$ di tutti gli elementi. Dimostra che $G^2$ è normale, che ogni elemento di $G/G^2$ è il proprio inverso, e che $G' \subseteq G^2$.
:::

::: exercise exr:hom-noether-operators {level=4 source=noether1927}
Noether enunciò i teoremi di isomorfismo per i moduli, che sono gruppi abeliani con operatori. Sia $M$ un gruppo abeliano, scritto con $+$, e sia $\Omega$ un insieme. Supponiamo che ogni $\omega$ in $\Omega$ agisca su $M$ tramite un omomorfismo $x \mapsto \omega x$. Un $\Omega$-sottogruppo è un sottogruppo $N$ tale che $\omega N \subseteq N$ per ogni $\omega$, e un $\Omega$-omomorfismo è un omomorfismo $\varphi$ tale che $\varphi(\omega x) = \omega\varphi(x)$.

1. Dimostra che $\omega(x + N) = \omega x + N$ è ben definito su $M/N$ per un $\Omega$-sottogruppo $N$.
2. Dimostra che il nucleo e l'immagine di un $\Omega$-omomorfismo sono $\Omega$-sottogruppi, e che l'isomorfismo del @thm:hom-first-isomorphism è un $\Omega$-omomorfismo.
3. Enuncia e dimostra il secondo e il terzo teorema di isomorfismo per gli $\Omega$-sottogruppi.
4. Quali sono gli $\Omega$-sottogruppi quando $\Omega$ è vuoto, quando $\Omega$ è un campo $F$ che agisce su uno spazio vettoriale, e quando $\Omega = \{T\}$ per un operatore lineare $T$ su uno spazio vettoriale?
:::
