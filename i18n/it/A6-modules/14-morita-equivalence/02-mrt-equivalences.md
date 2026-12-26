---
title: Equivalenze di categorie di moduli
source: content/A6-modules/14-morita-equivalence/02-mrt-equivalences.md
source_hash: "c6393040"
translator: agent
reviewed_by: ""
---

Il @thm:mrt-matrix dà due passaggi, $M \mapsto M^n$ e $N \mapsto E_{11}N$, che sono inversi a meno di isomorfismi naturali.

## Equivalenza di Morita

Scriviamo $R\text{-Mod}$ per la categoria dei moduli sinistri su $R$. Un funtore $F \colon R\text{-Mod} \to S\text{-Mod}$ è additivo quando $F(f + g) = F(f) + F(g)$ per ogni $f, g \colon M \to M'$.

::: definition def:mrt-equivalence (Equivalenza di Morita)
Gli anelli $R$ e $S$ sono **equivalenti secondo Morita** quando esistono funtori additivi $F \colon R\text{-Mod} \to S\text{-Mod}$ e $G \colon S\text{-Mod} \to R\text{-Mod}$ e isomorfismi naturali $\eta \colon 1 \to GF$ e $\varepsilon \colon FG \to 1$. Allora $F$ e $G$ sono equivalenze. Per le algebre su un anello commutativo $k$, gli anelli sono equivalenti secondo Morita su $k$ quando $F$ e $G$ possono essere scelti $k$-lineari su ogni insieme di morfismi. Scriviamo $R \sim S$.
:::

::: lean def:mrt-equivalence
:::

Anelli isomorfi sono equivalenti secondo Morita, e lo è $R$ con $M_n(R)$ per il @thm:mrt-matrix. La relazione è riflessiva, simmetrica e transitiva, poiché gli isomorfismi naturali si compongono.

Fissiamo un'equivalenza $F$, $G$, $\eta$, $\varepsilon$. Per $f \colon M \to M'$ la naturalità di $\eta$ dà $GF(f) = \eta_{M'} f \eta_M^{-1}$. Quindi $F(f) = 0$ implica $f = 0$, e $F$ è iniettivo su ogni insieme di morfismi. Per $h \colon FM \to FM'$, poniamo $f = \eta_{M'}^{-1}G(h)\eta_M$. Allora $GF(f) = G(h)$, e $G$ è iniettivo sui morfismi per lo stesso motivo usando $\varepsilon$, quindi $F(f) = h$. Così $F$ è pieno e fedele: dà biiezioni $\operatorname{Hom}_R(M, M') \to \operatorname{Hom}_S(FM, FM')$, che sono additive. Ogni $S$-modulo $N$ è isomorfo a $F(GN)$ tramite $\varepsilon_N$.

## Cosa conserva un'equivalenza

Una proprietà dei moduli è invariante di Morita quando ogni equivalenza $F$ manda i moduli con la proprietà in moduli con la proprietà.

::: theorem thm:mrt-keeps (Le equivalenze conservano la teoria dei moduli) {lean="none: this library has stated only part 1, on injective and surjective maps"}
Sia $F \colon R\text{-Mod} \to S\text{-Mod}$ un'equivalenza con $G$, $\eta$, $\varepsilon$ come sopra, e sia $f \colon M \to M'$ un morfismo $R$-lineare.

1. $f$ è iniettivo esattamente quando $F(f)$ è iniettivo, e $f$ è suriettivo esattamente quando $F(f)$ è suriettivo.
2. $F$ dà una biiezione, che conserva le inclusioni, dai sottomoduli di $M$ ai sottomoduli di $FM$.
3. $M$ è semplice, semisemplice, noetheriano o artiniano esattamente quando lo è $FM$, e $M$ e $FM$ hanno la stessa lunghezza.
4. $M$ è finitamente generato, proiettivo o iniettivo esattamente quando lo è $FM$.
5. $F(M_1 \oplus M_2) \cong FM_1 \oplus FM_2$, e $M$ è indecomponibile esattamente quando lo è $FM$.
:::

::: proof
Basta dimostrare, per ogni equivalenza, che le proprietà passano da $M$ a $FM$. Lo stesso ragionamento applicato a $G$, con $M \cong GFM$, dà l'altro verso.

1. Un morfismo $f$ è iniettivo esattamente quando $fa = 0$ implica $a = 0$ per ogni morfismo $a \colon U \to M$; per il «se» prendiamo $U = \ker f$. Ogni $b \colon V \to FM$ è della forma $F(a)\varepsilon_V^{-1}$ con $a \colon GV \to M$, poiché $F$ è pieno e $\varepsilon_V$ è un isomorfismo. Allora $F(f)b = 0$ implica $F(fa) = 0$, quindi $fa = 0$, $a = 0$ e $b = 0$. Così $F(f)$ è iniettivo. Per la suriettività usiamo $af = 0 \Rightarrow a = 0$ per i morfismi $a \colon M' \to U$, con $U = \operatorname{coker} f$, nello stesso modo.

2. Mandiamo un sottomodulo $L \subseteq M$ nell'immagine di $F(\iota_L)$, dove $\iota_L$ è l'inclusione; $F(\iota_L)$ è iniettivo per il punto 1. Se $L \subseteq L'$, allora $\iota_L$ si fattorizza attraverso $\iota_{L'}$, quindi le immagini sono una dentro l'altra. Viceversa, sia l'immagine di $F(\iota_L)$ contenuta nell'immagine di $F(\iota_{L'})$. Allora $F(\iota_L) = F(\iota_{L'})h$, e $h = F(c)$ poiché $F$ è pieno. Così $\iota_L = \iota_{L'}c$ poiché $F$ è fedele, e $L \subseteq L'$. Quindi l'applicazione conserva e riflette le inclusioni ed è iniettiva. Ora sia $\iota_U \colon U \to FM$ l'inclusione di un sottomodulo. Il morfismo $a = \eta_M^{-1}G(\iota_U) \colon GU \to M$ è iniettivo per il punto 1 per $G$; sia $L$ la sua immagine. La naturalità di $\varepsilon$ dà $FG(\iota_U) = \varepsilon_{FM}^{-1}\iota_U\varepsilon_U$, quindi $F(a) = \theta\iota_U\varepsilon_U$ con $\theta = (\varepsilon_{FM}F(\eta_M))^{-1}$, e l'immagine di $F(\iota_L)$ è $\theta(U)$. L'automorfismo $\theta$ è $F(c)$ per un automorfismo $c$ di $M$, poiché $F$ è pieno e fedele. Allora $c^{-1}(L)$ è un sottomodulo, e l'immagine di $F(\iota_{c^{-1}(L)})$ è $\theta^{-1}\theta(U) = U$.

3. Essere semplice, noetheriano o artiniano e la lunghezza dipendono solo dal reticolo dei sottomoduli, quindi segue dal punto 2. Un modulo è semisemplice quando ogni suo sottomodulo è un addendo diretto (@thm:ssm-equivalent). I sottomoduli $L$, $L'$ soddisfano $L \cap L' = 0$ e $L + L' = M$ esattamente quando $0$ e $M$ sono rispettivamente intersezione e unione nel reticolo, quindi il punto 2 conserva anche questo.

4. $M$ è finitamente generato esattamente quando ogni famiglia diretta di sottomoduli con unione $M$ contiene $M$. Per il «se» usiamo la famiglia dei sottomoduli finitamente generati. In una famiglia diretta l'unione è l'unione nel reticolo, quindi questa è una proprietà del reticolo e segue dal punto 2. $M$ è proiettivo quando ogni morfismo da $M$ si solleva lungo ogni morfismo suriettivo. Sia $g \colon N \to N'$ un morfismo $S$-lineare suriettivo e $h \colon FM \to N'$. Per il punto 1 per $G$, $G(g)$ è suriettivo, quindi $G(h)\eta_M$ si solleva a $u \colon M \to GN$. Allora $l = \varepsilon_N F(u)F(\eta_M)^{-1}\varepsilon_{FM}^{-1}$ soddisfa $gl = h$, per la naturalità di $\varepsilon$. Iniettivo è l'enunciato duale.

5. $M = M_1 \oplus M_2$ esattamente quando esistono morfismi $\iota_i \colon M_i \to M$ e $\pi_i \colon M \to M_i$ con $\pi_i\iota_i = 1$, $\pi_2\iota_1 = 0$, $\pi_1\iota_2 = 0$ e $\iota_1\pi_1 + \iota_2\pi_2 = 1$. Un funtore additivo conserva queste equazioni. Un modulo non nullo è indecomponibile esattamente quando $0$ e $1$ sono i suoi unici endomorfismi idempotenti, e $F$ dà un isomorfismo di anelli $\operatorname{End}_R(M) \to \operatorname{End}_S(FM)$. Inoltre $M = 0$ esattamente quando $\operatorname{End}_R(M) = 0$, quindi $M \neq 0$ esattamente quando $FM \neq 0$.
:::

## Una proprietà che non è conservata

::: proposition prop:mrt-free-not-kept (La libertà non è invariante di Morita) {lean="none: the proof needs the image of the field as a module over the matrix ring and a dimension argument that it is not free, a long argument that is not in Lean yet"}
Sia $k$ un campo e $F(M) = M^2$ l'equivalenza da $k\text{-Mod}$ a $M_2(k)\text{-Mod}$ del @thm:mrt-matrix. Allora $F(k)$ non è libero, e il modulo libero $M_2(k)$ di rango $1$ è $F(k^2)$.
:::

::: proof
$F(k)$ è il modulo delle colonne $k^2$, di dimensione $2$ su $k$. Un $M_2(k)$-modulo libero ha dimensione $4r$ su $k$ per un certo $r$, quindi $k^2$ non è libero; confronta la @prop:proj-columns. L'isomorfismo $M_2(k) \cong (k^2)^2$ è nell'@ex:mrt-lattices.
:::

Nemmeno il rango si conserva (@fig:mrt-not-free): $k^2$ ha rango $2$, e la sua immagine ha rango $1$.

::: figure fig:mrt-not-free {fig=a6-mrt-not-free width=0.85}
L'equivalenza $M \mapsto M^2$ dagli spazi vettoriali su $k$ ai moduli su $M_2(k)$, in termini di dimensioni. I moduli liberi su $k$ hanno dimensione $r$; i moduli liberi su $M_2(k)$ hanno dimensione $4r$. L'immagine di $k^r$ ha dimensione $2r$, quindi è libera solo per $r$ pari.
:::

::: check chk:mrt-equivalences
1. Perché un'equivalenza di Morita è iniettiva su ogni insieme di morfismi?
2. Quali di queste proprietà sono invarianti di Morita: semplice, libero, finitamente generato, di dimensione $2$ su $k$?
3. Quale modulo su $M_3(k)$ corrisponde a $k^3$?
:::
