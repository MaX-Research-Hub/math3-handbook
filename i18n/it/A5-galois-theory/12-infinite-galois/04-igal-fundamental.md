---
title: Il teorema fondamentale per le estensioni infinite
source: content/A5-galois-theory/12-infinite-galois/04-igal-fundamental.md
source_hash: "769feaec"
translator: agent
reviewed_by: ""
---

Per un'estensione di Galois finita, il @thm:ftgt-fundamental mette in corrispondenza tutti i sottogruppi con tutti i campi intermedi. Per un'estensione infinita i sottogruppi sono troppi. Il sottogruppo $\langle\operatorname{Fr}\rangle$ di $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$ fissa solo $\mathbb{F}_p$, come tutto il gruppo. Il teorema di Krull afferma che i sottogruppi giusti da considerare sono quelli chiusi.

## Il teorema

::: theorem thm:igal-fundamental (Teorema fondamentale della teoria di Galois infinita)
Sia $L/K$ un'estensione di Galois con $L$ numerabile, e sia $G = \operatorname{Gal}(L/K)$ munito della topologia di Krull.

1. Per ogni sottogruppo $H$ di $G$, $\operatorname{Gal}(L/L^H) = \overline{H}$.
2. Le applicazioni $F \mapsto \operatorname{Gal}(L/F)$ e $H \mapsto L^H$ sono biiezioni inverse tra i campi intermedi di $L/K$ e i sottogruppi chiusi di $G$, e invertono l'inclusione.
3. $F/K$ è finita esattamente quando $\operatorname{Gal}(L/F)$ è aperto, e allora $[G : \operatorname{Gal}(L/F)] = [F : K]$.
4. $F/K$ è di Galois esattamente quando $\operatorname{Gal}(L/F)$ è normale in $G$, e allora la restrizione induce $G/\operatorname{Gal}(L/F) \cong \operatorname{Gal}(F/K)$.
:::

::: proof
Passo A: $L^{\operatorname{Gal}(L/F)} = F$ per ogni campo intermedio $F$. Ogni elemento di $F$ è fissato. Sia $\alpha \in L$ con $\alpha \notin F$. L'estensione $L/F$ è di Galois, poiché il polinomio minimo di un elemento su $F$ divide il suo polinomio minimo su $K$. Per la @prop:igal-finite-pieces su $F$, $\alpha$ appartiene a un'estensione di Galois finita $M$ di $F$ contenuta in $L$. Per il @thm:ftgt-fundamental il campo fisso di $\operatorname{Gal}(M/F)$ è $F$, quindi qualche $\tau \in \operatorname{Gal}(M/F)$ sposta $\alpha$. Per la @prop:igal-extend, $\tau$ si estende a qualche $\sigma \in G$. Allora $\sigma$ fissa $F$ e sposta $\alpha$.

Punto 1. Il gruppo $\operatorname{Gal}(L/L^H)$ contiene $H$ ed è chiuso per la @prop:igal-closed-open, quindi contiene $\overline{H}$. Viceversa, sia $\sigma$ un elemento che fissa $L^H$, e sia $E \in \mathcal{E}$. Il campo fisso di $H|_E$ in $E$ è $E \cap L^H$, che $\sigma$ fissa. Per il @thm:ftgt-fundamental applicato a $E/K$, $\sigma|_E \in H|_E$. Ciò vale per ogni $E$, quindi $\sigma \in \overline{H}$.

Punto 2. Per la @prop:igal-closed-open, $\operatorname{Gal}(L/F)$ è chiuso, e il Passo A dà $L^{\operatorname{Gal}(L/F)} = F$. Per un $H$ chiuso, il punto 1 dà $\operatorname{Gal}(L/L^H) = H$. Entrambe le applicazioni invertono l'inclusione.

Punto 3. Sia $F/K$ finita, diciamo $F = K(\alpha_1, \dots, \alpha_r)$. Per la @prop:igal-finite-pieces qualche $E \in \mathcal{E}$ contiene $F$. Allora $N_E \subseteq \operatorname{Gal}(L/F)$, che è quindi aperto. La restrizione a $E$ è suriettiva su $\operatorname{Gal}(E/K)$ per la @prop:igal-extend, e manda $\operatorname{Gal}(L/F)$ su $\operatorname{Gal}(E/F)$ per lo stesso risultato applicato su $F$. Il kernel $N_E$ è contenuto in $\operatorname{Gal}(L/F)$. Quindi l'indice è $[\operatorname{Gal}(E/K) : \operatorname{Gal}(E/F)] = [F : K]$ per il @thm:ftgt-fundamental. Viceversa, se $\operatorname{Gal}(L/F) \supseteq N_E$, il Passo A dà $F \subseteq L^{N_E} = E$, quindi $F/K$ è finita.

Punto 4. Se $F/K$ è normale, ogni $\sigma \in G$ manda ogni $\alpha \in F$ in una radice di $m_\alpha$, che appartiene a $F$. Quindi $\sigma(F) \subseteq F$, e analogamente $\sigma^{-1}(F) \subseteq F$, dunque $\sigma(F) = F$. Allora $\sigma\operatorname{Gal}(L/F)\sigma^{-1} = \operatorname{Gal}(L/\sigma(F)) = \operatorname{Gal}(L/F)$. Viceversa, se il sottogruppo è normale, allora $\operatorname{Gal}(L/\sigma(F)) = \operatorname{Gal}(L/F)$, e $\sigma(F) = F$ per il Passo A. Sia $\alpha \in F$ e sia $\beta \in L$ una radice di $m_\alpha$. Per il @thm:splf-extension esiste un omomorfismo $K(\alpha) \to L$ con $\alpha \mapsto \beta$. Questo omomorfismo si estende a qualche $\sigma \in G$, quindi $\beta = \sigma(\alpha) \in F$. Dunque $F/K$ è normale, e separabile poiché $L/K$ lo è. La restrizione $G \to \operatorname{Gal}(F/K)$ ha kernel $\operatorname{Gal}(L/F)$ ed è suriettiva per la @prop:igal-extend.
:::

::: lean thm:igal-fundamental
:::

Per un'estensione finita ogni sottogruppo è chiuso, poiché ogni sottoinsieme di un $G$ finito è aperto: basta prendere $E = L$. Quindi, per $L$ numerabile, il teorema contiene il @thm:ftgt-fundamental. Mathlib dimostra il teorema per ogni estensione di Galois, numerabile o no, come `InfiniteGalois.IntermediateFieldEquivClosedSubgroup`.

## I sottocampi della chiusura algebrica di un campo finito

Prendiamo $L = \overline{\mathbb{F}}_p$ e $G = \widehat{\mathbb{Z}}$. I sottogruppi aperti sono gli $n\widehat{\mathbb{Z}}$, e il punto 3 mette in corrispondenza $n\widehat{\mathbb{Z}}$ con $\mathbb{F}_{p^n}$ (@fig:igal-lattices). Ogni sottogruppo è normale, quindi ogni sottocampo è di Galois su $\mathbb{F}_p$, con gruppo $\widehat{\mathbb{Z}}/n\widehat{\mathbb{Z}} \cong \mathbb{Z}/n$.

::: figure fig:igal-lattices {fig=a5-igal-lattices width=0.95}
Una parte della corrispondenza per $\overline{\mathbb{F}}_p/\mathbb{F}_p$. A sinistra: i sottogruppi aperti $n\widehat{\mathbb{Z}}$ di $\widehat{\mathbb{Z}}$ per $n \mid 12$, con $\{0\}$ in cima, e il sottogruppo denso $\mathbb{Z} = \langle\operatorname{Fr}\rangle$ accanto a $\widehat{\mathbb{Z}}$. A destra: i campi $\mathbb{F}_{p^n}$ nelle stesse posizioni, con $\overline{\mathbb{F}}_p$ in cima. I sottogruppi $\mathbb{Z}$ e $\widehat{\mathbb{Z}}$ hanno lo stesso campo fisso $\mathbb{F}_p$, e solo $\widehat{\mathbb{Z}}$ è chiuso.
:::

I sottocampi infiniti provengono da sottogruppi chiusi di indice infinito. Sia $\sigma_e$ l'automorfismo dell'@ex:igal-not-power. $\sigma_e$ fissa $x \in \mathbb{F}_{p^n}$ esattamente quando $x^{p^{e_n}} = x$, cioè quando $x \in \mathbb{F}_{p^d}$ con $d = \gcd(e_n, n)$. Per $n = 2^j m$ con $m$ dispari, $e_n$ è divisibile per $2^j$ e primo rispetto a $m$, quindi $d = 2^j$. Dunque il campo fisso di $\langle\sigma_e\rangle$ è
$$ \mathbb{F}_{p^{2^\infty}} = \bigcup_{j \geq 0} \mathbb{F}_{p^{2^j}} . $$
Per il punto 1 il suo gruppo è la chiusura di $\langle\sigma_e\rangle$. Nel prodotto della @prop:igal-zhat-product questa chiusura è $\{0\} \times \prod_{\ell \text{ dispari}} \mathbb{Z}_\ell$. Il suo quoziente $\operatorname{Gal}(\mathbb{F}_{p^{2^\infty}}/\mathbb{F}_p)$ è $\mathbb{Z}_2$.

Ogni sottocampo $F$ è l'unione dei campi $\mathbb{F}_{p^n}$ che contiene. L'insieme di questi $n$ è chiuso rispetto ai divisori e al minimo comune multiplo. Per determinarlo basta indicare, per ogni primo $\ell$, la massima potenza $\ell^k$ che contiene, ammettendo anche $k = \infty$. Steinitz descrisse così i sottocampi di $\overline{\mathbb{F}}_p$ nel 1910 (@exr:igal-steinitz). Ce ne sono una quantità non numerabile, uno per ogni scelta degli esponenti.

::: check chk:igal-fundamental
1. Quale sottogruppo chiuso di $\widehat{\mathbb{Z}}$ fissa $\mathbb{F}_{p^6}$? Qual è il suo indice?
2. $\mathbb{F}_{p^{2^\infty}}$ è di Galois su $\mathbb{F}_p$? È di Galois su $\mathbb{F}_{p^2}$?
3. I sottogruppi $\langle\operatorname{Fr}\rangle$ e $\widehat{\mathbb{Z}}$ hanno lo stesso campo fisso. Quale parte del teorema lo spiega?
:::
