---
title: Gruppi di Galois infiniti e topologia di Krull
source: content/A5-galois-theory/12-infinite-galois/03-igal-krull.md
source_hash: "84fe6468"
translator: agent
reviewed_by: ""
---

Per $\overline{\mathbb{F}}_p$ gli automorfismi si ricavano dai sottocampi finiti. Questa sezione fa lo stesso per ogni estensione algebrica che è normale e separabile. Dà inoltre al gruppo di Galois la topologia di cui ha bisogno il teorema fondamentale.

## Gruppi di Galois come limiti inversi

Un'estensione algebrica $L/K$, finita o no, si dice di Galois quando è normale (@def:sepn-normal) e separabile. Questa è la @def:ftgt-galois-extension senza la condizione che $L/K$ sia finita. Scriviamo $\operatorname{Gal}(L/K)$ per $\operatorname{Aut}(L/K)$. Le estensioni $\overline{\mathbb{F}}_p/\mathbb{F}_p$, $\mathbb{Q}(\zeta_{p^k} : k \geq 1)/\mathbb{Q}$ e $\overline{\mathbb{Q}}/\mathbb{Q}$ (@ex:fext-algebraic-numbers) sono di Galois, dove $\zeta_{p^k} = e^{2\pi i/p^k}$.

::: proposition prop:igal-finite-pieces (I pezzi finiti)
Sia $L/K$ di Galois e sia $\mathcal{E}$ l'insieme dei campi intermedi $E$ con $E/K$ finita di Galois.

1. Ogni $\alpha \in L$ appartiene a qualche $E \in \mathcal{E}$.
2. Se $E, E' \in \mathcal{E}$, allora il campo composto $EE'$ appartiene a $\mathcal{E}$.
3. Ogni $\sigma \in \operatorname{Gal}(L/K)$ manda ogni $E \in \mathcal{E}$ su sé stesso.
:::

::: proof
1. Il polinomio minimo $m_\alpha$ è separabile e si spezza su $L$, poiché $L/K$ è separabile e normale. Sia $E$ il campo generato su $K$ dalle sue radici. È un campo di spezzamento di un polinomio separabile, quindi $E \in \mathcal{E}$ per il @thm:ftgt-galois-equiv.

2. È il punto 2 della @prop:ftgt-compositum.

3. Il campo $E$ è il campo di spezzamento di un polinomio $f \in K[x]$. Allora $\sigma$ permuta le radici di $f$ in $L$, quindi $\sigma(E) \subseteq E$. Un'applicazione $K$-lineare e iniettiva dello spazio di dimensione finita $E$ in sé stesso è suriettiva.
:::

::: lean prop:igal-finite-pieces
:::

Per il punto 3, la restrizione fornisce un omomorfismo $\operatorname{Gal}(L/K) \to \operatorname{Gal}(E/K)$ per ogni $E \in \mathcal{E}$. Ordiniamo $\mathcal{E}$ per inclusione. Per il punto 2 è un insieme diretto, e per $E \subseteq E'$ la restrizione fornisce le applicazioni $\operatorname{Gal}(E'/K) \to \operatorname{Gal}(E/K)$.

::: theorem thm:igal-galois-limit (Il gruppo di Galois come limite inverso)
Sia $L/K$ di Galois. La restrizione fornisce un isomorfismo
$$ \operatorname{Gal}(L/K) \to \varprojlim_{E \in \mathcal{E}} \operatorname{Gal}(E/K) . $$
Quindi $\operatorname{Gal}(L/K)$ è un gruppo profinito.
:::

::: proof
Le restrizioni $\sigma|_E$ sono compatibili, e la restrizione rispetta i prodotti. Se ogni $\sigma|_E$ è l'identità, allora $\sigma$ fissa $L$ per il punto 1 della @prop:igal-finite-pieces.

Sia $(\sigma_E)$ una famiglia compatibile. Per $\alpha \in L$ scegliamo un $E \ni \alpha$ e poniamo $\sigma(\alpha) = \sigma_E(\alpha)$. Se anche $\alpha \in E'$, allora $\sigma_{EE'}$ si restringe a $\sigma_E$ e a $\sigma_{E'}$, quindi le due scelte coincidono. Due elementi qualsiasi appartengono a un comune $E$, dove $\sigma_E$ è un automorfismo di campo. Quindi $\sigma$ è un omomorfismo che fissa $K$, e la famiglia $(\sigma_E^{-1})$ ne fornisce l'inversa.
:::

::: lean thm:igal-galois-limit
:::

Per $\overline{\mathbb{F}}_p$ i campi in $\mathcal{E}$ sono gli $\mathbb{F}_{p^n}$, e il teorema è il @thm:igal-galois-fp.

## Estensione degli automorfismi

Il teorema fondamentale richiede di più: ogni automorfismo di un pezzo finito deve estendersi a $L$. Lo dimostriamo quando $L$ è numerabile. Questo caso copre ogni estensione di questo capitolo, tranne $K^{\mathrm{sep}}$ in generale, nella della @sec:igal-absolute. Un'estensione algebrica di un campo numerabile è numerabile, poiché i polinomi sono una quantità numerabile e ciascuno ha un numero finito di radici (@prop:card-countable-union).

::: proposition prop:igal-extend (Estensione delle immersioni)
Sia $L/K$ di Galois con $L$ numerabile e sia $F$ un campo intermedio. Ogni omomorfismo $\rho \colon F \to L$ che fissa $K$ si estende a un automorfismo di $L$.
:::

::: proof
Elenchiamo gli elementi di $L$ come $\alpha_1, \alpha_2, \dots$. Sia $M_n$ il campo generato su $K$ dalle radici di $m_{\alpha_1}\cdots m_{\alpha_n}$. Allora $M_1 \subseteq M_2 \subseteq \cdots$ sono finiti di Galois su $K$, e la loro unione è $L$.

Estendiamo $\rho$ a $FM_1$, poi a $FM_2$, e così via, dove ogni passo estende il precedente. Supponiamo che $\tau$ sia definita su un campo $A$ con $F \subseteq A$, e sia $\beta \in L$. Il polinomio minimo $g$ di $\beta$ su $A$ divide $m_\beta$. Quindi $g^\tau$ divide $m_\beta^\tau = m_\beta$, le cui radici stanno in $L$. Scegliamo una radice $\beta'$ di $g^\tau$ in $L$. Per il @thm:splf-extension, $\tau$ si estende ad $A(\beta)$ con $\beta \mapsto \beta'$. Aggiungendo uno alla volta i generatori di $M_n$, che sono in numero finito, si porta $\tau$ da $FM_{n-1}$ a $FM_n$.

L'unione di queste applicazioni è un omomorfismo $\sigma \colon L \to L$ che fissa $K$. L'omomorfismo manda ogni $M_n$ in $M_n$, come nel punto 3 della @prop:igal-finite-pieces, e quindi su $M_n$. Dunque $\sigma$ è suriettivo su $L$.
:::

::: lean prop:igal-extend
:::

Per $L$ non numerabile la stessa dimostrazione funziona con il lemma di Zorn (@thm:fld-zorn) al posto dell'induzione. Il punto 1 del @thm:aclo-uniqueness fornisce quel ragionamento. Con $F = E \in \mathcal{E}$, la proposizione dice che la restrizione $\operatorname{Gal}(L/K) \to \operatorname{Gal}(E/K)$ è suriettiva.

## La topologia di Krull

Sia $G = \operatorname{Gal}(L/K)$. Per $E \in \mathcal{E}$ poniamo $N_E = \operatorname{Gal}(L/E)$, il kernel della restrizione a $E$. È un sottogruppo normale, e $G/N_E \cong \operatorname{Gal}(E/K)$ ha ordine $[E : K]$ quando la restrizione è suriettiva.

::: definition def:igal-krull (Topologia di Krull)
Sia $L/K$ di Galois con gruppo $G$. Un sottoinsieme $U \subseteq G$ è aperto nella **topologia di Krull** quando per ogni $\sigma \in U$ esiste un $E \in \mathcal{E}$ tale che $\sigma N_E \subseteq U$. Un sottoinsieme è chiuso quando il suo complementare è aperto. La chiusura $\overline{A}$ di $A \subseteq G$ è l'insieme dei $\sigma$ tali che ogni $\sigma N_E$ incontra $A$.
:::

::: lean def:igal-krull
:::

L'insieme $\sigma N_E$ è formato dagli elementi che coincidono con $\sigma$ su $E$. Quindi $\sigma$ appartiene alla chiusura di $A$ quando, su ogni pezzo finito $E$, qualche elemento di $A$ coincide con $\sigma$. Per un sottogruppo $H$ si scrive
$$ \overline{H} = \{\sigma \in G : \sigma|_E \in H|_E \text{ per ogni } E \in \mathcal{E}\} , $$
dove $H|_E$ è l'immagine di $H$ in $\operatorname{Gal}(E/K)$. Un sottogruppo è chiuso quando $\overline{H} = H$. Per il punto 2 della @prop:igal-finite-pieces, $N_E \cap N_{E'} = N_{EE'}$, quindi gli insiemi aperti formano davvero una topologia.

::: proposition prop:igal-closed-open (Sottogruppi aperti e chiusi)
Sia $L/K$ di Galois con gruppo $G$, e sia $H$ un sottogruppo.

1. $\overline{H}$ è un sottogruppo che contiene $H$, e $\overline{\overline{H}} = \overline{H}$. Se $H \subseteq H'$, allora $\overline{H} \subseteq \overline{H'}$.
2. Per ogni campo intermedio $F$, finito su $K$ o no, $\operatorname{Gal}(L/F)$ è chiuso.
3. $H$ è aperto esattamente quando contiene qualche $N_E$. Un sottogruppo aperto è chiuso e ha indice finito.
4. Un sottogruppo chiuso di indice finito è aperto.
:::

::: proof
1. Se $\sigma|_E, \tau|_E \in H|_E$, allora $(\sigma\tau^{-1})|_E \in H|_E$. Se $\sigma \in \overline{\overline{H}}$ e $E \in \mathcal{E}$, qualche $\tau \in \overline{H}$ coincide con $\sigma$ su $E$, e qualche $h \in H$ coincide con $\tau$ su $E$. L'ultima affermazione segue dalla formula.

2. Sia $\sigma \in \overline{\operatorname{Gal}(L/F)}$ e $\alpha \in F$. Prendiamo un $E \in \mathcal{E}$ con $\alpha \in E$, e un $\tau \in \operatorname{Gal}(L/F)$ con $\tau|_E = \sigma|_E$. Allora $\sigma(\alpha) = \tau(\alpha) = \alpha$.

3. Un $H$ aperto contiene $1$, quindi contiene qualche $N_E$. Viceversa, se $N_E \subseteq H$ allora $\sigma N_E \subseteq H$ per ogni $\sigma \in H$. L'indice di $H$ è al più quello di $N_E$, che è al più $\lvert\operatorname{Gal}(E/K)\rvert$. Se $\sigma \in \overline{H}$, allora qualche $h \in H$ coincide con $\sigma$ su $E$, quindi $\sigma \in hN_E \subseteq H$.

4. Siano $\sigma_1 H, \dots, \sigma_r H$ le classi laterali diverse da $H$, e sia $\tau \in H$. Allora $\sigma_i^{-1}\tau \notin H = \overline{H}$. Quindi qualche $\sigma_i^{-1}\tau N_{E_i}$ non incontra $H$, cioè $\tau N_{E_i}$ non incontra $\sigma_i H$. Con $E = E_1\cdots E_r$, l'insieme $\tau N_E$ non incontra nessun $\sigma_i H$, quindi $\tau N_E \subseteq H$.
:::

::: lean prop:igal-closed-open
:::

## I sottogruppi aperti degli interi profiniti

Prendiamo $L = \overline{\mathbb{F}}_p$, con $G \cong \widehat{\mathbb{Z}}$. Il kernel $N_{\mathbb{F}_{p^n}}$ è l'insieme delle famiglie con $a_n = 0$. È $n\widehat{\mathbb{Z}}$, cioè i multipli di $n$ (@exr:igal-finite-index). Quindi i sottogruppi aperti sono i sottogruppi che contengono qualche $n\widehat{\mathbb{Z}}$, e gli aperti base sono le classi laterali $a + n\widehat{\mathbb{Z}}$.

Le classi laterali si annidano al crescere di $n$ rispetto alla divisibilità. Per la parte 2-adica si annidano come nella @fig:igal-cosets. Ogni classe laterale di $2^k\mathbb{Z}_2$ si divide in due classi laterali di $2^{k+1}\mathbb{Z}_2$, e un elemento è l'unico punto comune a una catena decrescente di classi laterali.

::: figure fig:igal-cosets {fig=a5-igal-cosets width=0.95}
Le classi laterali di $2^k\mathbb{Z}_2$ in $\mathbb{Z}_2$ per $k = 0, \dots, 4$, disegnate come barre annidate. Ogni barra è etichettata con il suo resto modulo $2^k$ e si divide in due barre, per i due sollevamenti. Le barre evidenziate $0, 1, 3, 3, 11$ si restringono all'elemento $1/3$.
:::

Il sottogruppo $\langle\operatorname{Fr}\rangle = \{\operatorname{Fr}^k : k \in \mathbb{Z}\}$ non è chiuso. Per ogni famiglia $(a_n)$ e per ogni livello $n$, la potenza $\operatorname{Fr}^{a_n}$ coincide con l'automorfismo della famiglia su $\mathbb{F}_{p^n}$. Quindi $\overline{\langle\operatorname{Fr}\rangle} = G$, ma $\langle\operatorname{Fr}\rangle \neq G$ per l'@ex:igal-not-power. Un sottogruppo la cui chiusura è $G$ si dice denso. Quindi $\operatorname{Fr}$ è un generatore topologico di $G$: la chiusura del gruppo che genera è $G$.

::: check chk:igal-krull
1. Sia $L = \overline{\mathbb{F}}_p$. Quali elementi di $G$ appartengono all'aperto $\operatorname{Fr}\,N_{\mathbb{F}_{p^6}}$? Scrivi le loro famiglie ai livelli 2, 3 e 6.
2. Il sottogruppo $\{0\}$ di $\widehat{\mathbb{Z}}$ è aperto? È chiuso?
3. Perché la restrizione $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \to \operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$ ha kernel di indice esattamente $n$?
:::
