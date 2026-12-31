---
title: Fasci invertibili
source: content/G13-schemes/09-line-bundles-and-divisors/02-lbd-picard.md
source_hash: "65812459"
translator: agent
reviewed_by: ""
---

## Fasci con un inverso

::: definition def:lbd-invertible (Fascio invertibile) {lean="none: the definition is left to a later pass, with the results that use it"}
Un **fascio invertibile** su uno schema $X$ è un $\mathcal{O}_X$-modulo localmente libero di rango $1$ (@def:qcoh-locally-free). Lo chiamiamo anche [[algebraic-line-bundle|fibrato in rette]].
:::

Il nome ha una ragione. Per un $\mathcal{O}_X$-modulo $\mathcal{L}$ scrivi $\mathcal{L}^\vee = \mathcal{H}om(\mathcal{L}, \mathcal{O}_X)$ per il suo [[sheaf-hom|duale]].

::: proposition prop:lbd-inverse (Invertibile significa localmente libero di rango uno) {lean="none: the statement uses invertible sheaves, which this library has not stated yet"}
Sia $X$ uno schema.

1. Se $\mathcal{L}$ è localmente libero di rango $1$, allora anche $\mathcal{L}^\vee$ lo è, e $\mathcal{L}^\vee \otimes \mathcal{L} \to \mathcal{O}_X$, $\lambda \otimes s \mapsto \lambda(s)$, è un isomorfismo.
2. Se $\mathcal{F}$ e $\mathcal{G}$ sono $\mathcal{O}_X$-moduli con $\mathcal{F} \otimes \mathcal{G} \cong \mathcal{O}_X$, allora $\mathcal{F}$ è localmente libero di rango $1$.
:::

::: proof
1. L'affermazione è locale, quindi sia $\mathcal{L} = \mathcal{O}_X e$. Allora $\mathcal{L}^\vee = \mathcal{O}_X\lambda$ con $\lambda(e) = 1$, e $\lambda \otimes e \mapsto 1$.
2. Sia $\varphi : \mathcal{F} \otimes \mathcal{G} \to \mathcal{O}_X$ l'isomorfismo, e $x \in X$. Su un intorno aperto affine $U$ di $x$ abbiamo $1 = \varphi(\sum_{i = 1}^r f_i \otimes g_i)$ con sezioni $f_i$ di $\mathcal{F}$ e $g_i$ di $\mathcal{G}$. Considera $\alpha : \mathcal{F}|_U \to \mathcal{O}_U^r$, $f \mapsto (\varphi(f \otimes g_i))_i$, e $\beta : \mathcal{O}_U^r \to \mathcal{F}|_U$, $(a_i) \mapsto \sum a_if_i$. La composizione $\beta\alpha$ manda $f$ in $\sum_i \varphi(f \otimes g_i)f_i$. È la composizione dell'isomorfismo
$$ \mathcal{F} \to \mathcal{F} \otimes \mathcal{G} \otimes \mathcal{F}, \qquad f \mapsto \textstyle\sum_i f \otimes g_i \otimes f_i , $$
con l'isomorfismo $\varphi \otimes 1$. La prima applicazione è un isomorfismo, perché $1 \mapsto \sum g_i \otimes f_i$ è l'inverso di $\mathcal{G} \otimes \mathcal{F} \to \mathcal{O}_X$, $g \otimes f \mapsto \varphi(f \otimes g)$. Quindi $\beta\alpha$ è un automorfismo di $\mathcal{F}|_U$, e $\mathcal{F}|_U$ è isomorfo a un addendo diretto di $\mathcal{O}_U^r$. Quindi è quasicoerente e proviene da un modulo proiettivo di tipo finito su $\mathcal{O}_X(U)$. Questo modulo ha una presentazione finita, e la sua localizzazione in ogni primo è libera (@thm:flt-local-free). Quindi $\mathcal{F}|_U$ è localmente libero per la @prop:qcoh-free-modules. Lo stesso vale per $\mathcal{G}$. Il prodotto dei ranghi è $1$, quindi il rango di $\mathcal{F}$ è $1$.
:::

Il prodotto tensoriale di due fasci invertibili è invertibile. È associativo e commutativo a meno di isomorfismo, e $\mathcal{O}_X$ è neutro. Ottieni così un gruppo.

::: definition def:lbd-picard (Gruppo di Picard) {lean="none: Mathlib has no the Picard group of a scheme"}
Il **gruppo di Picard di uno schema** $X$ è il gruppo $\operatorname{Pic}(X)$ delle classi di isomorfismo dei fasci invertibili su $X$, con il prodotto tensoriale. L'inverso della classe di $\mathcal{L}$ è la classe di $\mathcal{L}^\vee$.
:::

Scrivi $\mathcal{L}^{-n} = (\mathcal{L}^\vee)^n$ per $n \geq 1$, e $\mathcal{L}^0 = \mathcal{O}_X$. Il pullback lungo un morfismo $f : X \to Y$ conserva i prodotti tensoriali e la libertà locale (@prop:qcoh-pullback-rules). Quindi induce un omomorfismo $f^\ast : \operatorname{Pic}(Y) \to \operatorname{Pic}(X)$. Per una curva proiettiva liscia questo è il gruppo di Picard di G7.

## Unità sulle intersezioni

Sia $\mathcal{L}$ invertibile su $X$ e $X = \bigcup_i U_i$ un ricoprimento aperto con basi $e_i$ di $\mathcal{L}|_{U_i}$. Su $U_i \cap U_j$ c'è esattamente una unità $g_{ij}$ tale che $e_j = g_{ij}e_i$. Queste sono le *funzioni di transizione*. Una sezione $s = s_ie_i$ soddisfa $s_i = g_{ij}s_j$, e
$$ g_{ij}g_{jl} = g_{il} \quad \text{su } U_i \cap U_j \cap U_l . $$ {#eq:lbd-cocycle}

::: proposition prop:lbd-transition (Fibrati in rette dalle unità) {lean="none: the statement uses invertible sheaves, which this library has not stated yet"}
Sia $X = \bigcup_i U_i$ un ricoprimento aperto.

1. Ogni famiglia di unità $g_{ij} \in \mathcal{O}_X(U_i \cap U_j)^\times$ che soddisfa l'@eq:lbd-cocycle è la famiglia di funzioni di transizione di un fascio invertibile che è libero su ogni $U_i$.
2. Due famiglie $(g_{ij})$ e $(g_{ij}')$ danno fasci isomorfi esattamente quando esistono $u_i \in \mathcal{O}_X(U_i)^\times$ con $g_{ij}' = g_{ij}u_j/u_i$.
3. I prodotti $g_{ij}g_{ij}'$ sono le funzioni di transizione del prodotto tensoriale, e le $g_{ij}^{-1}$ quelle del duale.
:::

::: proof
1. Incolla i fasci $\mathcal{O}_{U_i}e_i$ con $e_j \mapsto g_{ij}e_i$ (@thm:lrs-glue-sheaves). La condizione è l'@eq:lbd-cocycle. Queste applicazioni sono lineari, quindi il fascio incollato è un $\mathcal{O}_X$-modulo.
2. Un isomorfismo manda la base $e_i'$ in una base $u_ie_i$ del primo fascio, e allora $u_je_j = g_{ij}'u_ie_i$. Viceversa, $u_i$ di questo tipo definiscono un isomorfismo su ogni $U_i$, e questi isomorfismi coincidono sulle intersezioni.
3. Abbiamo $e_j \otimes e_j' = g_{ij}g_{ij}'\,e_i \otimes e_i'$. Per le basi duali $e_j^\vee = g_{ij}^{-1}e_i^\vee$.
:::

::: example ex:lbd-p1 (La retta proiettiva su un campo)
Sia $k$ un campo e $\mathcal{L}$ invertibile su $\mathbb{P}^1_k = U_0 \cup U_1$. Un modulo localmente libero di rango $1$ sul dominio a ideali principali $k[x_1/x_0]$ è libero, per la @prop:lbd-dedekind qui sotto. Quindi $\mathcal{L}$ è libero su $U_0$ e su $U_1$, ed è determinato da una unità $g_{01}$ di $k[t, t^{-1}]$ con $t = x_1/x_0$. Le unità sono $ct^d$ con $c \in k^\times$ e $d \in \mathbb{Z}$. Le unità su $U_0$ e su $U_1$ sono le costanti. Quindi $\operatorname{Pic}(\mathbb{P}^1_k) \cong \mathbb{Z}$, e $d$ corrisponde a $\mathcal{O}(d)$, le cui basi sono $x_0^d$ e $x_1^d$.
:::

Se le due rette vengono incollate con $u = t$ e non con $u = t^{-1}$, lo stesso calcolo dà $\mathbb{Z}$ per la retta con due origini (@exr:lbd-two-origins).

## Classi di ideali

::: proposition prop:lbd-dedekind (Ideali frazionari e gruppo di Picard)
Sia $A$ un dominio con campo delle frazioni $K$. La regola $I \mapsto \widetilde{I}$ induce un isomorfismo dal gruppo degli ideali frazionari invertibili modulo quelli principali su $\operatorname{Pic}(\operatorname{Spec} A)$. Per un dominio di Dedekind $A$ è un isomorfismo
$$ \operatorname{Cl}(A) \cong \operatorname{Pic}(\operatorname{Spec} A) $$ {#eq:lbd-dedekind}
dal gruppo delle classi della @def:dede-class-group.
:::

::: proof
*Il fascio è invertibile.* Sia $I$ un ideale frazionario invertibile. È un modulo proiettivo di tipo finito per il @lem:dede-invertible. Quindi è di presentazione finita, e $I_{\mathfrak{p}}$ è libero per ogni primo $\mathfrak{p}$ (@thm:flt-local-free). Il suo rango è $1$, poiché $I \otimes_A K = K$. Per la @prop:qcoh-free-modules il fascio $\widetilde{I}$ è invertibile.

*È un omomorfismo.* L'applicazione $I \otimes_A J \to IJ$ è suriettiva. In un primo $\mathfrak{p}$ abbiamo $I_{\mathfrak{p}} = aA_{\mathfrak{p}}$ con $a \neq 0$, e l'applicazione diventa $a \otimes b \mapsto ab$, che è iniettiva. Quindi è un isomorfismo, e $\widetilde{I} \otimes \widetilde{J} \cong \widetilde{IJ}$.

*Il nucleo.* Il fascio $\widetilde{I}$ è libero esattamente quando esiste un isomorfismo di moduli $A \to I$. Questo significa $I = \alpha A$, dove $\alpha$ è l'immagine di $1$.

*È suriettiva.* Sia $\mathcal{L}$ invertibile, $\mathcal{L} = \widetilde{M}$. Il modulo $M$ è di tipo finito (@prop:qcoh-finite-type). Il nucleo di un'applicazione suriettiva $A^n \to M$ è localmente un addendo diretto di $A^n$, quindi è di tipo finito per lo stesso motivo. Quindi $M$ è di presentazione finita e localmente libero, quindi proiettivo (@prop:flt-projective). Non ha torsione, poiché questo vale in ogni primo. Quindi $M$ è un sottomodulo di $M \otimes_A K \cong K$, ed è un ideale frazionario non nullo di tipo finito. Un ideale frazionario proiettivo è invertibile, come abbiamo visto in A7 dopo il @lem:dede-invertible.

Se $A$ è un dominio di Dedekind, ogni ideale frazionario non nullo è invertibile (@thm:dede-invertible).
:::

::: lean prop:lbd-dedekind
:::

Per un dominio a ideali principali i due gruppi sono $0$. Per $A = \mathbb{Z}[\sqrt{-5}]$ il gruppo delle classi ha due elementi (@prop:dede-class-z-sqrt-5). Quindi a meno di isomorfismo ci sono due fibrati in rette su $\operatorname{Spec}\mathbb{Z}[\sqrt{-5}]$: il fascio strutturale e $\widetilde{P}$.

Sullo spettro di un anello locale ogni fascio invertibile è libero, perché l'unico aperto che contiene il punto chiuso è l'intero spazio. Quindi $\operatorname{Pic}$ vede solo il modo in cui i pezzi locali si uniscono, e nient'altro.

::: check chk:lbd-picard
1. Sia $\mathcal{L}$ invertibile su $X$ e $s \in \Gamma(X, \mathcal{L})$ una sezione che genera ogni spiga. Dimostra che $\mathcal{L} \cong \mathcal{O}_X$.
2. Il fascio $\mathcal{L}$ ha funzione di transizione $g_{01} = -t^2$ su $\mathbb{P}^1_{\mathbb{Q}}$. Quale $\mathcal{O}(d)$ è? Trova le sue sezioni.
3. Calcola $\operatorname{Pic}$ di $\operatorname{Spec}\mathbb{Z}/12$ e di $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$.
4. Sia $f : \mathbb{P}^1_k \to \mathbb{P}^1_k$ l'applicazione $(x_0 : x_1) \mapsto (x_0^3 : x_1^3)$. Descrivi $f^\ast$ su $\operatorname{Pic}(\mathbb{P}^1_k) = \mathbb{Z}$.
:::
