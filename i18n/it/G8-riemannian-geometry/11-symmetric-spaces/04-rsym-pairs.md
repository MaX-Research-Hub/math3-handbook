---
title: Coppie simmetriche
source: content/G8-riemannian-geometry/11-symmetric-spaces/04-rsym-pairs.md
source_hash: "8439868f"
translator: agent
reviewed_by: ""
---

Se $M$ è simmetrica e $o \in M$, la simmetria $s_o$ agisce sulle isometrie con $\varphi \mapsto s_o \varphi s_o$. Questa è un'involuzione del gruppo. Ora procediamo nel senso opposto, da un gruppo con un'involuzione allo spazio.

::: definition def:rsym-pair (Coppia simmetrica)
Sia $G$ un gruppo di Lie connesso, $\sigma \colon G \to G$ un omomorfismo liscio con $\sigma \circ \sigma = \mathrm{id}$ e $\sigma \ne \mathrm{id}$, e sia $G^\sigma = \{g \in G : \sigma(g) = g\}$, con la componente $(G^\sigma)_0$ di $e$. Sia $K \subseteq G$ un sottogruppo compatto che è una sottovarietà regolare, con
$$ (G^\sigma)_0 \subseteq K \subseteq G^\sigma . $$
Allora $(G, K)$ con $\sigma$ è una **coppia simmetrica**.
:::

Sia $\mathfrak{g}$ l'algebra di Lie di $G$ e sia $\theta = d\sigma_e$. Allora $\theta^2 = 1$, e $\theta$ conserva la parentesi (@thm:lgp-homomorphism). Poni
$$ \mathfrak{k} = \{X \in \mathfrak{g} : \theta X = X\} , \qquad \mathfrak{p} = \{X \in \mathfrak{g} : \theta X = -X\} , \qquad \mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p} . $$
Per $X \in \mathfrak{k}$ si ha $\sigma(\exp tX) = \exp(t\theta X) = \exp tX$, quindi $\exp tX \in (G^\sigma)_0 \subseteq K$. Su $K$ si ha $\sigma = \mathrm{id}$, quindi $\mathfrak{k}$ è tutta l'algebra di Lie di $K$. I segni di $\theta$ danno la tabella della @fig:rsym-pairs:
$$ [\mathfrak{k}, \mathfrak{k}] \subseteq \mathfrak{k} , \qquad [\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p} , \qquad [\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k} . $$ {#eq:rsym-brackets}
Sia $\mathrm{Ad}(g) = d(x \mapsto gxg^{-1})_e$. Per $k \in K$ si ha $\sigma(kgk^{-1}) = k\sigma(g)k^{-1}$, quindi $\mathrm{Ad}(k)$ commuta con $\theta$ e manda $\mathfrak{p}$ in sé.

::: figure fig:rsym-pairs {fig=g8-rsym-pairs width=0.95}
(a) La tabella delle parentesi dell'@eq:rsym-brackets. (b) Una matrice simmetrica $3 \times 3$ e una antisimmetrica, come elementi di $\mathfrak{p}$ e $\mathfrak{k}$ per la coppia $(\mathrm{SL}(3, \mathbb{R}), \mathrm{SO}(3))$. La parentesi di due matrici simmetriche è antisimmetrica.
:::

## Il quoziente come varietà

In G4 un gruppo agisce su una varietà data. Qui dobbiamo costruire la varietà.

::: lemma lem:rsym-quotient (Quozienti per sottogruppi compatti)
Sia $K$ un sottogruppo compatto di un gruppo di Lie $G$ e una sottovarietà regolare, e sia $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$ per un sottospazio $\mathfrak{p}$. Sia $\pi \colon G \to G/K$ la proiezione e $o = \pi(e)$. Esiste una e una sola struttura di varietà liscia su $G/K$ per cui $\pi$ è una submersione. Con questa struttura $G$ agisce in modo liscio su $G/K$, e $Y \mapsto \pi(\exp Y)$ è un diffeomorfismo da un intorno di $0$ in $\mathfrak{p}$ su un intorno di $o$.
:::

::: proof
*Una fetta.* Sia $F \colon \mathfrak{p} \times K \to G$, $F(Y, k) = \exp(Y)k$. La sua derivata in $(0, e)$ è $(Y, X) \mapsto Y + X$, una biiezione. Poiché $F(Y, kk') = F(Y, k)k'$, la derivata in $(Y, k)$ è una biiezione per ogni $k \in K$ se $Y$ è sufficientemente piccolo. Inoltre $F$ è iniettiva su $V \times K$ per un aperto piccolo $V \ni 0$. In caso contrario esisterebbero $Y_i, Y_i' \to 0$ in $\mathfrak{p}$ e $h_i \in K$ con $\exp(Y_i) h_i = \exp(Y_i')$ e $(Y_i, h_i) \ne (Y_i', e)$. Allora $h_i \to e$, e $F(Y_i, h_i) = F(Y_i', e)$. Questo è impossibile per $i$ sufficientemente grande, perché $F$ è iniettiva vicino a $(0, e)$. Quindi $F$ è un diffeomorfismo da $V \times K$ su un aperto di $G$.

*Topologia.* Dai a $G/K$ la topologia quoziente. L'applicazione $\pi$ è aperta, poiché $\pi^{-1}(\pi(U)) = UK$ è aperto per $U$ aperto. Quindi $G/K$ ha una base numerabile. L'insieme $\{(a, b) : a^{-1}b \notin K\}$ è aperto in $G \times G$, perché $K$ è chiuso. La sua immagine con l'applicazione aperta $\pi \times \pi$ è il complementare della diagonale. Quindi $G/K$ è uno spazio di Hausdorff.

*Carte.* Per $g \in G$ sia $\psi_g \colon V \to G/K$, $\psi_g(Y) = g\exp(Y)K$. È iniettiva, continua e aperta. Se $g\exp(Y)K = h\exp(Y')K$, allora $Y'$ è la prima componente di $F^{-1}(h^{-1}g\exp(Y))$, una funzione liscia di $Y$. Quindi le inverse delle $\psi_g$ formano un atlante. Su $gF(V \times K)$ l'applicazione $\pi$ è $gF(Y, k) \mapsto Y$ nella carta, una submersione.

*Azione e unicità.* L'applicazione $(a, g) \mapsto \pi(ag)$ è liscia e si fattorizza attraverso la submersione $\mathrm{id} \times \pi$. Quindi l'azione è liscia per il @cor:sie-characteristic. Per due strutture lo stesso corollario mostra che l'identità di $G/K$ è un diffeomorfismo.
:::

## Lo spazio simmetrico di una coppia

::: theorem thm:rsym-pair (Le coppie danno spazi simmetrici)
Sia $(G, K)$ una coppia simmetrica, $M = G/K$, e identifica $\mathfrak{p}$ con $T_oM$ con $d\pi_e$.

1. Le metriche di $M$ per cui $G$ agisce per isometrie corrispondono ai prodotti scalari di $\mathfrak{p}$ che $\mathrm{Ad}(K)$ conserva. Ne esiste almeno uno.
2. Con ognuna di queste metriche $M$ è uno spazio simmetrico, e $s_o(gK) = \sigma(g)K$.
:::

::: proof
*Parte 1.* Per $k \in K$ e $Y \in \mathfrak{p}$ si ha $k\exp(tY)K = \exp(t \, \mathrm{Ad}(k)Y)K$. Quindi la derivata di $x \mapsto kx$ in $o$ è $\mathrm{Ad}(k)$ su $\mathfrak{p}$. Se $G$ agisce per isometrie, $\mathrm{Ad}(K)$ conserva il prodotto scalare in $o$. Viceversa, supponi che $\mathrm{Ad}(K)$ conservi un prodotto scalare di $\mathfrak{p} = T_oM$. Trasportalo in $gK$ con $g$. Gli elementi $gk$ danno lo stesso prodotto scalare, quindi è ben definito, e $G$ lo conserva. Vicino a $o$ si può prendere $g = \exp Y$ in $\pi(\exp Y)$. Questo dipende in modo liscio dal punto per il @lem:rsym-quotient, quindi la metrica è liscia.

Un prodotto scalare conservato da $\mathrm{Ad}(K)$ esiste. Prendi un prodotto scalare $\langle \, , \rangle'$ di $\mathfrak{p}$ e la media di $\langle \mathrm{Ad}(k)X, \mathrm{Ad}(k)Y \rangle'$ su $k \in K$, con il volume invariante del gruppo compatto $K$, come nella dimostrazione della @prop:rmet-biinvariant.

*Parte 2.* La varietà $M$ è connessa, poiché lo è $G$. Poiché $\sigma$ è l'identità su $K$, l'applicazione $s(gK) = \sigma(g)K$ è ben definita, ed è liscia per il @cor:sie-characteristic. Soddisfa $s \circ s = \mathrm{id}$ e $s(\exp(Y)K) = \exp(-Y)K$ per $Y \in \mathfrak{p}$, quindi $ds_o = -1$. Per $a \in G$ si ha $s(ax) = \sigma(a)s(x)$. Quindi la derivata di $s$ in $ao$ è il prodotto delle derivate di $a^{-1}$, di $s$ in $o$ e di $\sigma(a)$, e queste sono isometrie. Quindi $s$ è un'isometria e la simmetria in $o$. La simmetria in $ao$ è $a \circ s \circ a^{-1}$.
:::

::: example ex:rsym-sphere-pair (Sfere e spazi proiettivi)
Sia $G = \mathrm{SO}(n + 1)$ con $n \ge 2$, $D = \operatorname{diag}(1, -1, \dots, -1)$ e $\sigma(g) = DgD$. Le matrici con $\sigma(g) = g$ hanno due blocchi, un numero $\pm 1$ e un elemento di $\mathrm{O}(n)$ con lo stesso determinante. Per $K = (G^\sigma)_0 \cong \mathrm{SO}(n)$ ottieni $G/K = S^n$, e per $K = G^\sigma$ ottieni $\mathbb{R}P^n$. Quindi una sola $\sigma$ può dare due spazi. Qui $\mathfrak{p}$ è formato dalle matrici antisimmetriche con elementi solo nella prima riga e nella prima colonna.
:::

::: example ex:rsym-group-pair (Un gruppo come quoziente)
Sia $U = \mathrm{SU}(2)$, $G = U \times U$ e $\sigma(a, b) = (b, a)$. Allora $K = G^\sigma$ è la diagonale, e $(a, b)K \mapsto ab^{-1}$ è una biiezione da $G/K$ su $U$. Trasforma l'azione di $(a, b)$ in $x \mapsto axb^{-1}$. Quindi le metriche di $G/K$ sono le metriche biinvarianti di $U$. Si ha $\mathfrak{p} = \{(X, -X)\}$, e $(\exp X, \exp(-X))$ va in $\exp(2X)$. Lo stesso vale per ogni gruppo di Lie connesso compatto $U$. Per $\mathrm{SU}(2) = S^3$ la simmetria in $1$ è $q \mapsto q^{-1} = \bar{q}$.
:::

## Ogni spazio simmetrico proviene da una coppia

::: proposition prop:rsym-converse (Dallo spazio alla coppia)
Sia $M$ uno spazio simmetrico con $\dim M \ge 1$, e $o \in M$. Sia $G$ la componente di $\mathrm{id}$ in $\operatorname{Iso}(M)$, $K = \{g \in G : go = o\}$, e $\sigma(g) = s_o g s_o$. Allora $(G, K)$ è una coppia simmetrica, e $gK \mapsto go$ è un'isometria da $G/K$ su $M$, per la metrica di $M$ trasportata su $G/K$.
:::

La dimostrazione usa un fatto che questo libro enuncia senza dimostrazione nella Sezione 6.8: $\operatorname{Iso}(M)$ è un gruppo di Lie che agisce in modo liscio su $M$ [@myerssteenrod1939]. Questo vale per la topologia compatta-aperta.

::: proof
Le trasvezioni $\tau_t$ stanno in $G$, perché $t \mapsto \tau_t$ è un cammino continuo da $\mathrm{id}$. Per il @thm:rsym-homogeneous ogni punto è $\tau_t(o)$ per qualche trasvezione, quindi $G$ agisce in modo transitivo. Per il @thm:lgp-homogeneous $K$ è chiuso e un sottogruppo di Lie, e $g \mapsto go$ è una submersione con fibre $gK$. Quindi $G/K \to M$ è un diffeomorfismo, per il @cor:sie-characteristic in tutte e due le direzioni.

*$K$ è compatto.* Sia $k_i \in K$. Una sottosuccessione delle isometrie lineari $d(k_i)_o$ di $T_oM$ converge a qualche $I$. Allora $k_i(\exp_o v) = \exp_o(d(k_i)_o v) \to \exp_o(Iv)$, uniformemente per $v$ limitati. Quindi $k_i$ converge, uniformemente sugli insiemi limitati, a un'applicazione $k$ che conserva le distanze. Lo stesso vale per le inverse, quindi $k$ è una biiezione e un'isometria per il @thm:hori-myers-steenrod. Sta nel gruppo chiuso $K$.

*Il gruppo dei punti fissi.* Per $k \in K$ l'@eq:rsym-conjugate dà $k s_o k^{-1} = s_o$, quindi $K \subseteq G^\sigma$. Se $g \in G^\sigma$, allora $s_o(go) = go$. Il punto $o$ è isolato tra i punti fissi di $s_o$. Quindi $\{g \in (G^\sigma)_0 : go = o\}$ è aperto e chiuso in $(G^\sigma)_0$, e contiene $e$. Quindi $(G^\sigma)_0 \subseteq K$. Infine $\sigma \ne \mathrm{id}$, perché $\sigma(\tau_t) = \tau_{-t}$ per le trasvezioni lungo una geodetica per $o$.
:::

::: check chk:rsym-pairs
1. Quale parte dell'@eq:rsym-brackets vale per un sottogruppo generale $K$ e un complementare $\mathfrak{p}$?
2. Dove nella dimostrazione del @lem:rsym-quotient si usa che $K$ è compatto o chiuso?
3. Nell'@ex:rsym-group-pair, qual è l'azione di $K$ su $T_1U$?
:::
