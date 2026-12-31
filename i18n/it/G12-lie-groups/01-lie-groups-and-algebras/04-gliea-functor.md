---
title: L'algebre di Lie come funtore
source: content/G12-lie-groups/01-lie-groups-and-algebras/04-gliea-functor.md
source_hash: "4f4b0dae"
translator: agent
reviewed_by: ""
---

G4 ha mostrato che un [[lie-group-homomorphism|omomorfismo]] $F$ di gruppi di Lie induce un omomorfismo $dF_e$ di algebre di Lie (@thm:lgp-homomorphism). Qui è nuovo che un'applicazione di questo tipo ha rango costante, quindi il suo nucleo è un gruppo di Lie, e che un omomorfismo biiettivo è un isomorfismo.

Prendi $\det \colon U(n) \to U(1)$. Il suo differenziale in $I$ è $\operatorname{tr} \colon \mathfrak{u}(n) \to i\mathbb{R}$. Il nucleo di $\det$ è $SU(n)$ e il nucleo di $\operatorname{tr}$ è $\mathfrak{su}(n)$. Non è un caso. Un omomorfismo ha vicino a ogni punto lo stesso aspetto che ha vicino a $e$.

::: proposition prop:gliea-constant-rank (Gli omomorfismi hanno rango costante) {lean="none: the proof needs the constant rank theorem for manifolds, which Mathlib does not have"}
Sia $F \colon G \to H$ un omomorfismo di gruppi di Lie, con $\varphi = dF_e \colon \mathfrak{g} \to \mathfrak{h}$.

1. $F$ ha rango uguale a quello di $\varphi$ in ogni punto di $G$.
2. Il nucleo di $F$ è una sottovarietà regolare chiusa di $G$ e è un gruppo di Lie. La sua algebre di Lie è $\ker \varphi$ e la sua dimensione è $\dim G - \operatorname{rank} \varphi$.
3. Se $F$ è iniettivo, allora $\varphi$ è iniettiva e $F$ è un'immersione.
:::

::: proof
1. Da $F(gh) = F(g)F(h)$ segue $F \circ L_g = L_{F(g)} \circ F$. I differenziali in $e$ soddisfano
$$ dF_g \circ d(L_g)_e = d(L_{F(g)})_e \circ \varphi . $$ {#eq:gliea-equivariant}
Le traslazioni sono diffeomorfismi, quindi $dF_g$ e $\varphi$ hanno lo stesso rango $r$.
2. $K = \ker F$ è chiuso, essendo controimmagine di un punto. Sia $k \in K$. Per il @thm:sie-rank-theorem esistono carte in $k$ e in $e \in H$ nelle quali $F$ è $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$. In questa carta $K$ è l'insieme dei punti dove $x^1, \dots, x^r$ hanno gli stessi valori che in $k$. Quindi $K$ è una sottovarietà regolare di dimensione $m - r$. Il prodotto e l'inverso di $G$ si restringono ad applicazioni lisce di $K$ per il @thm:sie-immersed-smooth. Poiché $F$ è costante su $K$, si ha $T_eK \subseteq \ker \varphi$, e tutti e due hanno dimensione $m - r$. L'inclusione $K \to G$ è un omomorfismo, quindi la parentesi di $T_eK$ è quello di $\mathfrak{g}$.
3. Se $K = \{e\}$, allora $m - r = 0$. Quindi $\varphi$ è iniettiva e, per la parte 1, anche ogni $dF_g$ lo è.
:::

Il caso $\det \colon GL(n, \mathbb{R}) \to \mathbb{R}^\times$ dà di nuovo $SL(n, \mathbb{R})$, ma questa volta senza calcoli in punti diversi da $I$.

::: corollary cor:gliea-bijective (Omomorfismi biiettivi) {lean="none: the proof needs the constant rank theorem for manifolds, which Mathlib does not have"}
Sia $F \colon G \to H$ un omomorfismo biiettivo di gruppi di Lie, dove la topologia di $G$ ha una base numerabile. Allora $F$ è un isomorfismo di gruppi di Lie.
:::

::: proof
Per la parte 3 della @prop:gliea-constant-rank, $F$ è un'immersione, quindi $\dim G \le \dim H$. Supponi che $\dim G < \dim H$. Poiché $G$ ha una base numerabile, si applica la @prop:pou-mini-sard e $F(G)$ ha misura nulla in $H$. Ma $F(G) = H$, e un insieme aperto non vuoto non ha misura nulla. Quindi le dimensioni sono uguali e ogni $dF_g$ è invertibile. Per il teorema della funzione inversa (@thm:tgt-inverse-function), l'applicazione inversa è liscia vicino a ogni punto.
:::

In G4 ogni varietà ha una base numerabile per definizione, e anche questo libro mantiene la regola. Il corollario nomina l'ipotesi, perché serve davvero. Sia $\mathbb{R}_d$ il gruppo $\mathbb{R}$ con la topologia discreta. Se lo ammettessimo come gruppo di Lie di dimensione $0$, l'identità $\mathbb{R}_d \to \mathbb{R}$ sarebbe un omomorfismo liscio biiettivo senza inversa continua. Molti libri lo ammettono e allora l'ipotesi è necessaria.

::: pitfall pit:gliea-same-algebra
Se $dF_e$ è un isomorfismo, $F$ non è necessariamente un isomorfismo. Per $\rho \colon SU(2) \to SO(3)$ il differenziale è un isomorfismo e il nucleo è $\{I, -I\}$. Per l'inclusione $SO(3) \to O(3)$ è l'identità di $\mathfrak{so}(3)$, ma l'applicazione non è suriettiva. Il nucleo di $dF_e$ è l'algebre di Lie di $\ker F$, quindi $\ker dF_e = 0$ dice soltanto che $\ker F$ è discreto.
:::

## Composizione e prodotti

Per gli omomorfismi $F \colon G \to H$ e $F' \colon H \to K$, la regola della catena dà $d(F' \circ F)_e = dF'_e \circ dF_e$, e l'identità di $G$ va in quella di $\mathfrak{g}$. Nel linguaggio delle categorie, $G \mapsto \mathfrak{g}$, $F \mapsto dF_e$ è un funtore dai gruppi di Lie alle algebre di Lie reali. Il resto del libro chiede fino a che punto si può tornare indietro. Quali sottoalgebre vengono da sottogruppi (Capitolo 3) e quali omomorfismi di algebre vengono da omomorfismi di gruppi (Capitolo 4)?

Il prodotto $G \times H$ di due gruppi di Lie è un gruppo di Lie con la varietà prodotto. La sua algebre di Lie è $\mathfrak{g} \oplus \mathfrak{h}$ con
$$ [(X, A), (Y, B)] = ([X, Y], [A, B]) . $$ {#eq:gliea-product}
Infatti le proiezioni su $G$ e $H$ sono omomorfismi, quindi rispettano le parentesi, e un vettore di $T_eG \oplus T_eH$ è determinato dalle sue due proiezioni.

::: example ex:gliea-u2 (I gruppi $SU(2) \times U(1)$ e $U(2)$)
L'applicazione $F(A, z) = zA$ da $SU(2) \times U(1)$ a $U(2)$ è un omomorfismo, perché gli scalari commutano con le matrici. Il suo differenziale $(X, is) \mapsto X + isI$ è un isomorfismo, poiché ogni $Y \in \mathfrak{u}(2)$ è $\big( Y - \frac{\operatorname{tr} Y}{2} I \big) + \frac{\operatorname{tr} Y}{2} I$. Il nucleo ha due elementi, $(I, 1)$ e $(-I, -1)$. Quindi i due gruppi hanno algebre di Lie isomorfe. I gruppi non sono isomorfi, perché i loro centri non lo sono: il centro del primo è $\{I, -I\} \times U(1)$, con due componenti, mentre quello del secondo è una circonferenza. L'@exr:gliea-un-quotient tratta il caso di $U(n)$.
:::

::: check chk:gliea-functor
1. Trova il nucleo e il rango dell'omomorfismo $\mathbb{R} \to U(1)$, $t \mapsto e^{it}$, e verifica la parte 2 della @prop:gliea-constant-rank.
2. Esiste un omomorfismo iniettivo da $SU(2)$ a un gruppo di Lie di dimensione 2?
3. Il gruppo $U(1) \times U(1)$ ha algebre di Lie $\mathbb{R}^2$. Nomina altri due gruppi di Lie connessi con questa algebre di Lie.
:::
