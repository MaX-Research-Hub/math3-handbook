---
title: Omomorfismi
source: content/A3-groups/03-homomorphisms-quotients/01-hom-homomorphisms.md
source_hash: "a2c48101"
translator: agent
reviewed_by: ""
---

Riduci i numeri $0, 1, \dots, 11$ modulo 4. La somma di due numeri modulo 12, ridotta modulo 4, è la somma dei numeri ridotti modulo 4, poiché 4 divide 12. Quindi la riduzione trasporta l'addizione di $\mathbb{Z}/12$ nell'addizione di $\mathbb{Z}/4$. Non è iniettiva: tre numeri vanno in ogni classe, e la @fig:hom-fibres mostra le quattro terne. Un'applicazione tra gruppi che trasporta i prodotti in prodotti è un omomorfismo, e gli elementi che manda nell'elemento neutro ci dicono quanto dimentica.

::: figure fig:hom-fibres {fig=a3-hom-fibres width=0.75}
La riduzione $\mathbb{Z}/12 \to \mathbb{Z}/4$, $a \mapsto a \bmod 4$. I dodici elementi cadono in quattro colonne di tre, una colonna sopra ogni elemento di $\mathbb{Z}/4$. La colonna sopra $0$ è il nucleo $\{0, 4, 8\}$, e le altre colonne sono le sue classi laterali.
:::

## Applicazioni che rispettano i prodotti

::: definition def:hom-homomorphism (Omomorfismo)
Siano $G$ e $H$ gruppi. Un **omomorfismo** da $G$ a $H$ è un'applicazione $\varphi : G \to H$ tale che
$$ \varphi(ab) = \varphi(a)\,\varphi(b) \quad \text{per ogni } a, b \in G . $$
Il prodotto $ab$ a sinistra è il prodotto di $G$, e il prodotto a destra è il prodotto di $H$.
:::

Un [[group-isomorphism|isomorfismo di gruppi]] (@def:grp-isomorphism) è un omomorfismo che è una biiezione. Un omomorfismo può non essere iniettivo e può non essere suriettivo. In un gruppo scritto con $+$, la regola si legge $\varphi(a + b) = \varphi(a) + \varphi(b)$, e si possono mescolare le due notazioni, come in $\varphi(a + b) = \varphi(a)\varphi(b)$.

::: example ex:hom-examples (Omomorfismi)
1. Il [[determinant|determinante]] $\det : \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$ è un omomorfismo sui reali non nulli con la moltiplicazione, poiché $\det(AB) = \det A \det B$ (@thm:det-product).
2. Il segno $\operatorname{sgn} : S_n \to \{1, -1\}$ è un omomorfismo. Nella @sec:grp-permutations abbiamo visto che le matrici di permutazione soddisfano $M_\sigma M_\tau = M_{\sigma\tau}$, e A1 ha trovato $\det M_\sigma = \operatorname{sgn} \sigma$ (@thm:det-formula). Quindi $\operatorname{sgn}(\sigma\tau) = \det(M_\sigma M_\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau$.
3. L'esponenziale $x \mapsto e^x$ è un omomorfismo da $(\mathbb{R}, +)$ ai reali positivi con la moltiplicazione, poiché $e^{x + y} = e^x e^y$.
4. La riduzione $a \mapsto a \bmod n$ è un omomorfismo da $\mathbb{Z}$ a $\mathbb{Z}/n$. Se $m$ divide $n$, la riduzione modulo $m$ è un omomorfismo da $\mathbb{Z}/n$ a $\mathbb{Z}/m$, come per $\mathbb{Z}/12 \to \mathbb{Z}/4$ sopra.
5. Per un elemento $g$ di un gruppo $G$, l'applicazione $k \mapsto g^k$ è un omomorfismo da $(\mathbb{Z}, +)$ a $G$, poiché $g^{k + l} = g^k g^l$ (@prop:grp-exponent-laws).
6. L'applicazione che manda ogni elemento di $G$ nell'elemento neutro di $H$ è l'omomorfismo banale. Se $K$ è un sottogruppo di $G$, l'inclusione $K \to G$ è un omomorfismo.
:::

La maggior parte delle applicazioni non è un omomorfismo. L'applicazione $x \mapsto x + 1$ su $\mathbb{Z}$ non lo è, poiché $(a + b) + 1 \neq (a + 1) + (b + 1)$. L'applicazione $x \mapsto x^2$ su $S_3$ non lo è: con $a = (1\ 2)$ e $b = (1\ 3)$ si ottiene $(ab)^2 = (1\ 3\ 2)^2 = (1\ 2\ 3)$, ma $a^2 b^2 = e$.

::: proposition prop:hom-basic (Prime proprietà)
Sia $\varphi : G \to H$ un omomorfismo. Allora:

1. $\varphi(e) = e$;
2. $\varphi(g^{-1}) = \varphi(g)^{-1}$, e $\varphi(g^k) = \varphi(g)^k$ per ogni intero $k$;
3. se $g$ ha ordine finito $m$, allora l'ordine di $\varphi(g)$ divide $m$;
4. se $\psi : H \to K$ è un altro omomorfismo, allora $\psi \circ \varphi$ è un omomorfismo.
:::

::: proof
1. $\varphi(e) = \varphi(ee) = \varphi(e)\varphi(e)$, e cancellando $\varphi(e)$ si ottiene $e = \varphi(e)$.
2. $\varphi(g)\varphi(g^{-1}) = \varphi(gg^{-1}) = \varphi(e) = e$, quindi $\varphi(g^{-1})$ è l'inverso di $\varphi(g)$. Per $k \geq 0$ la regola $\varphi(g^k) = \varphi(g)^k$ segue per induzione su $k$, e per $k < 0$ segue dal caso $-k$ e dalla regola degli inversi.
3. $\varphi(g)^m = \varphi(g^m) = \varphi(e) = e$, quindi l'ordine di $\varphi(g)$ divide $m$ (@prop:grp-order-divides).
4. $\psi(\varphi(ab)) = \psi(\varphi(a)\varphi(b)) = \psi(\varphi(a))\,\psi(\varphi(b))$.
:::

Il punto 3 esclude molte applicazioni in una volta sola. Un omomorfismo da $\mathbb{Z}/3$ a $\mathbb{Z}/4$ manda $1$ in un elemento il cui ordine divide sia 3 sia 4. Quindi manda $1$ in $0$, ed è banale.

## Il nucleo e l'immagine

::: definition def:hom-kernel (Nucleo e immagine)
Sia $\varphi : G \to H$ un omomorfismo. Il **nucleo** di $\varphi$ è l'insieme
$$ \ker \varphi = \{ g \in G : \varphi(g) = e \} , $$
e l'[immagine]{.idx} di $\varphi$ è l'insieme $\operatorname{im} \varphi = \{ \varphi(g) : g \in G \}$.
:::

Questi sono il [[kernel|nucleo]] e l'[[image|immagine]] di un'applicazione lineare di A1, con l'elemento neutro $e$ di $H$ al posto del vettore nullo.

::: proposition prop:hom-kernel-image (Il nucleo e l'immagine sono sottogruppi)
Il nucleo di un omomorfismo $\varphi : G \to H$ è un sottogruppo di $G$, e la sua immagine è un sottogruppo di $H$.
:::

::: proof
Usiamo il criterio della @prop:cos-subgroup-test. Entrambi gli insiemi contengono $e$, per la @prop:hom-basic. Se $a$ e $b$ stanno nel nucleo, allora $\varphi(ab^{-1}) = \varphi(a)\varphi(b)^{-1} = e$, quindi $ab^{-1}$ sta nel nucleo. Se $\varphi(a)$ e $\varphi(b)$ stanno nell'immagine, allora $\varphi(a)\varphi(b)^{-1} = \varphi(ab^{-1})$ sta nell'immagine.
:::

::: proposition prop:hom-injective-kernel (Iniettiva esattamente quando il nucleo è banale)
Sia $\varphi : G \to H$ un omomorfismo e siano $a, b \in G$. Allora $\varphi(a) = \varphi(b)$ esattamente quando $a^{-1}b \in \ker \varphi$. Quindi la fibra di $\varphi$ sopra $\varphi(a)$ è la classe laterale sinistra $a \ker \varphi$, e $\varphi$ è iniettiva esattamente quando $\ker \varphi = \{e\}$.
:::

::: proof
$\varphi(a) = \varphi(b)$ vale esattamente quando $e = \varphi(a)^{-1}\varphi(b) = \varphi(a^{-1}b)$. Per la @prop:cos-cosets-partition gli elementi $b$ tali che $a^{-1}b$ sta in $K = \ker \varphi$ sono gli elementi di $aK$. Se $K = \{e\}$, ogni fibra $aK = \{a\}$ ha un solo elemento, quindi $\varphi$ è iniettiva. Se $\varphi$ è iniettiva, solo $e$ va in $e$, quindi $K = \{e\}$.
:::

Quindi un omomorfismo incolla insieme gli elementi di ogni classe laterale del suo nucleo, e di nessun'altra. Per un gruppo finito $G$ ogni fibra ha $|\ker \varphi|$ elementi (@prop:cos-coset-size), e c'è una fibra per ogni elemento dell'immagine. Quindi
$$ |G| = |\ker \varphi| \cdot |\operatorname{im} \varphi| . $$ {#eq:hom-count}
Nella @fig:hom-fibres, $12 = 3 \cdot 4$.

::: example ex:hom-kernels (Nuclei)
1. Il nucleo di $\det$ su $\mathrm{GL}_n(\mathbb{R})$ è $\mathrm{SL}_n(\mathbb{R})$, le matrici di determinante 1. L'immagine è tutto $\mathbb{R}^{\times}$, poiché $\det \operatorname{diag}(c, 1, \dots, 1) = c$.
2. Il nucleo di $\operatorname{sgn}$ è l'insieme delle permutazioni pari, indicato con $A_n$. Il Capitolo 6 lo studia. Per $n \geq 2$ l'immagine è $\{1, -1\}$, quindi per l'@eq:hom-count $|A_n| = n!/2$.
3. Il nucleo di $\exp$ è $\{0\}$, quindi $\exp$ è iniettiva; è un isomorfismo sui reali positivi.
4. Il nucleo della riduzione $\mathbb{Z} \to \mathbb{Z}/n$ è $n\mathbb{Z}$.
5. Il nucleo di $k \mapsto g^k$ è $m\mathbb{Z}$ se $g$ ha ordine $m$, e $\{0\}$ se $g$ ha ordine infinito. La sua immagine è $\langle g \rangle$.
:::

::: check chk:hom-homomorphisms
1. L'applicazione $x \mapsto 2x$ è un omomorfismo da $\mathbb{Z}$ a $\mathbb{Z}$? Quali sono il suo nucleo e la sua immagine?
2. L'applicazione $A \mapsto A^{\mathsf T}$ è un omomorfismo da $\mathrm{GL}_2(\mathbb{R})$ a sé stesso?
3. Trova il nucleo della riduzione $\mathbb{Z}/18 \to \mathbb{Z}/6$, e verifica l'@eq:hom-count.
4. Perché non esiste un omomorfismo suriettivo da $\mathbb{Z}/6$ a $\mathbb{Z}/4$?
:::
