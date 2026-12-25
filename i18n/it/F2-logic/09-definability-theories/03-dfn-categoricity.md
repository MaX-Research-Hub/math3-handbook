---
title: Categoricità e criterio di Vaught
source: content/F2-logic/09-definability-theories/03-dfn-categoricity.md
source_hash: "ea5bafd8"
translator: agent
reviewed_by: ""
---

Una teoria con un modello infinito ha modelli di ogni cardinalità infinita (@cor:lsk-no-fixed-size), quindi non può descrivere una sola struttura infinita a meno di isomorfismo. Può però descrivere a meno di isomorfismo i modelli di una sola cardinalità. Questa sezione mostra che questa proprietà più debole basta per rendere una teoria completa.

## Ordini lineari densi

::: definition def:dfn-dlo (Ordine lineare denso senza estremi)
Sia $\mathcal{L} = \{<\}$. Un **ordine lineare denso** senza estremi è un ordine lineare che soddisfa
$$
\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y)) , \qquad \forall x \, \exists y \, (y < x) , \qquad \forall x \, \exists y \, (x < y) .
$$
Il primo enunciato dice che l'ordine è *denso*, e gli altri due dicono che non esistono né un elemento minimo né uno massimo. Sia $\mathrm{DLO}$ la teoria assiomatizzata da questi tre enunciati e dai tre assiomi degli ordini lineari.
:::

::: lean def:dfn-dlo
:::

I razionali $(\mathbb{Q}, <)$ e i reali $(\mathbb{R}, <)$ sono modelli di $\mathrm{DLO}$, e lo è anche ogni loro intervallo aperto. L'ordine $(\mathbb{Z}, <)$ non è denso, poiché nessun intero sta tra $0$ e $1$. Un modello di $\mathrm{DLO}$ è infinito: da un elemento $a$, gli assiomi danno $b > a$, poi $c > b$, e così via.

## Il teorema di Cantor

La dimostrazione del teorema seguente costruisce un isomorfismo a partire da pezzi finiti. Un *isomorfismo parziale finito* da $(A, <)$ a $(B, <)$ è un'applicazione $p$ da un insieme finito $D \subseteq A$ a $B$ tale che $a < a'$ implica $p(a) < p(a')$ per ogni $a, a' \in D$. Una $p$ così è iniettiva, poiché $a \neq a'$ in un ordine lineare dà $a < a'$ oppure $a' < a$.

::: lemma lem:dfn-extension (Un passo avanti e indietro)
Siano $(A, <)$ e $(B, <)$ modelli di $\mathrm{DLO}$, e sia $p$ un isomorfismo parziale finito da $A$ a $B$. Per ogni $a \in A$ esiste $b \in B$ tale che $p \cup \{(a, b)\}$ sia un isomorfismo parziale finito. Per ogni $b \in B$ esiste $a \in A$ tale che $p \cup \{(a, b)\}$ sia un isomorfismo parziale finito.
:::

::: proof
Sia $\{c_1, \dots, c_k\}$ il dominio di $p$, con $c_1 < \dots < c_k$, quindi $p(c_1) < \dots < p(c_k)$. Se $a = c_i$ per un certo $i$, poniamo $b = p(c_i)$. Altrimenti $a$ si trova in uno degli intervalli: sotto $c_1$, tra $c_i$ e $c_{i + 1}$, oppure sopra $c_k$. Scegliamo $b$ nell'intervallo corrispondente di $B$: sotto $p(c_1)$, che esiste poiché $B$ non ha elemento minimo; strettamente tra $p(c_i)$ e $p(c_{i + 1})$, che esiste poiché $B$ è denso; oppure sopra $p(c_k)$. Se $k = 0$, va bene qualsiasi $b$. Allora $b$ ha la stessa posizione relativa rispetto ai $p(c_i)$ che $a$ ha rispetto ai $c_i$, quindi l'applicazione estesa conserva l'ordine. La seconda affermazione segue con lo stesso ragionamento con $A$ e $B$ scambiati, applicato a $p^{-1}$.
:::

::: theorem thm:dfn-cantor (Teorema di Cantor sugli ordini densi numerabili)
Due modelli numerabili qualsiasi di $\mathrm{DLO}$ sono isomorfi. Quindi ogni ordine lineare denso numerabile senza estremi è isomorfo a $(\mathbb{Q}, <)$.
:::

::: proof
Siano $(A, <)$ e $(B, <)$ modelli numerabili. Sono infiniti, quindi possiamo elencarli come $A = \{a_0, a_1, a_2, \dots\}$ e $B = \{b_0, b_1, b_2, \dots\}$ e costruire isomorfismi parziali finiti $p_0 \subseteq p_1 \subseteq p_2 \subseteq \cdots$, partendo dall'applicazione vuota $p_0$.

- *Avanti.* Al passo $2n + 1$, sia $a$ il primo elemento dell'elenco di $A$ che non appartiene al dominio di $p_{2n}$. Per il @lem:dfn-extension scegliamo $b$ tale che $p_{2n + 1} = p_{2n} \cup \{(a, b)\}$ sia un isomorfismo parziale finito.
- *Indietro.* Al passo $2n + 2$, sia $b$ il primo elemento dell'elenco di $B$ che non appartiene all'immagine di $p_{2n + 1}$. Scegliamo $a$ tale che $p_{2n + 2} = p_{2n + 1} \cup \{(a, b)\}$ sia un isomorfismo parziale finito.

Sia $p$ l'unione di tutti i $p_k$. È un'applicazione, poiché ogni $p_k$ estende i precedenti. Conserva l'ordine, poiché due punti qualsiasi del suo dominio appartengono al dominio di un $p_k$. I passi avanti introducono $a_0, \dots, a_n$ nel dominio al passo $2n + 1$, poiché ogni passo avanti prende il primo elemento mancante. Quindi il dominio è $A$, e per i passi indietro l'immagine è $B$. Quindi $p$ è una biiezione da $A$ su $B$ che conserva l'ordine. Anche la sua inversa conserva l'ordine: se $p(a) < p(a')$, allora $a' < a$ e $a' = a$ sono impossibili. Quindi $p$ è un isomorfismo.
:::

::: lean thm:dfn-cantor
:::

La @fig:dfn-back-and-forth mostra un passo avanti e un passo indietro. Il metodo si chiama **avanti e indietro**. Una dimostrazione che usa solo passi avanti dà un'applicazione definita su tutto $A$ che conserva l'ordine, ma potrebbe lasciare fuori punti di $B$. I passi indietro rendono l'applicazione suriettiva.

::: figure fig:dfn-back-and-forth {fig=f2-dfn-back-and-forth width=0.95}
Due passi della dimostrazione del @thm:dfn-cantor, con due coppie già accoppiate. Avanti: il nuovo punto $a$ di $A$ sta tra il primo e il secondo punto accoppiato, quindi il suo compagno $b$ viene scelto tra i loro compagno in $B$, ed è possibile poiché $B$ è denso. Indietro: il nuovo punto $b'$ di $B$ sta sopra tutti i punti accoppiati, quindi il suo compagno $a'$ viene scelto sopra tutti i punti accoppiati di $A$, ed è possibile poiché $A$ non ha elemento massimo.
:::

## Teorie categoriche

::: definition def:dfn-categorical (Teoria categorica)
Sia $K$ un insieme infinito. Una teoria $T$ è **categorica** nella cardinalità di $K$ quando $T$ ha un modello il cui universo è in biiezione con $K$, e due modelli qualsiasi di questo tipo sono isomorfi. È *categorica nel numerabile* quando ciò vale per $K = \mathbb{N}$.
:::

::: lean def:dfn-categorical
:::

Per il @thm:dfn-cantor, $\mathrm{DLO}$ è categorica nel numerabile. Non è categorica nella cardinalità di $\mathbb{R}$. Gli ordini $(\mathbb{R}, <)$ e $\mathbb{R} \setminus \{0\}$ con l'ordine usuale sono entrambi modelli, ed entrambi hanno la cardinalità di $\mathbb{R}$. In $(\mathbb{R}, <)$ ogni insieme non vuoto con un maggiorante ha un estremo superiore. Nel secondo ordine l'insieme dei numeri negativi ha il maggiorante $1$ ma non ha estremo superiore. Un isomorfismo conserva gli estremi superiori, quindi i due ordini non sono isomorfi.

::: theorem thm:dfn-vaught (Criterio di Vaught)
Sia $\mathcal{L}$ numerabile, e sia $T$ una teoria in $\mathcal{L}$ che ha un modello, non ha modelli finiti, ed è categorica nella cardinalità di un insieme infinito $K$. Allora $T$ è completa.
:::

::: proof
Supponiamo che $T$ non sia completa. Allora esiste un enunciato $\sigma$ tale che $T \not\models \sigma$ e $T \not\models \neg \sigma$. Quindi sia $T \cup \{\neg \sigma\}$ sia $T \cup \{\sigma\}$ hanno modelli, e questi modelli sono infiniti, poiché $T$ non ha modelli finiti. Per il @cor:lsk-no-fixed-size ciascuna delle due teorie ha un modello il cui universo è in biiezione con $K$. Entrambi i modelli sono modelli di $T$, quindi sono isomorfi. Ma uno soddisfa $\sigma$ e l'altro no, e questo contraddice il @thm:fol-isomorphism-invariance.
:::

::: lean thm:dfn-vaught
:::

::: proposition prop:dfn-dlo-complete (DLO è completa)
La teoria $\mathrm{DLO}$ è completa. Quindi $\operatorname{Th}(\mathbb{Q}, <) = \operatorname{Th}(\mathbb{R}, <) = \mathrm{DLO}$, e $(\mathbb{Q}, <) \equiv (\mathbb{R}, <)$.
:::

::: proof
La teoria $\mathrm{DLO}$ ha il modello $(\mathbb{Q}, <)$, non ha modelli finiti, ed è categorica nel numerabile per il @thm:dfn-cantor. Per il @thm:dfn-vaught è completa. Il resto segue dalla @prop:dfn-complete-iff-equivalent.
:::

::: lean prop:dfn-dlo-complete
:::

Quindi gli enunciati di $\{<\}$ veri in $(\mathbb{Q}, <)$ sono esattamente quelli che seguono dai sei assiomi. Per decidere se $(\mathbb{Q}, <)$ soddisfa $\sigma$, possiamo guardare un modello qualsiasi di $\mathrm{DLO}$, di qualsiasi cardinalità. La @sec:dfn-quantifier-elimination dà una seconda dimostrazione della @prop:dfn-dlo-complete che dà anche un algoritmo.

## Campi algebricamente chiusi

Lo stesso criterio si applica ai campi. Enunciamo la parte algebrica senza dimostrazione. Richiede le basi di trascendenza della teoria dei campi, che i volumi di algebra trattano.

::: proposition prop:dfn-acf-complete (ACF è completa)
Sia $p$ uguale a $0$ o un numero primo. Due campi algebricamente chiusi qualsiasi di caratteristica $p$ i cui universi sono in biiezione con un insieme più che numerabile sono isomorfi. Quindi $\mathrm{ACF}_p$ è categorica in ogni cardinalità più che numerabile, e $\mathrm{ACF}_p$ è completa.
:::

::: proof
Prendiamo la prima affermazione dall'algebra. Per la seconda, $\mathrm{ACF}_p$ ha un modello: per $p = 0$ il campo $\mathbb{C}$, e per un primo $p$ la chiusura algebrica di $\mathbb{F}_p$. Non ha modelli finiti. Se $K = \{c_1, \dots, c_n\}$ è un campo finito, allora il polinomio $(x - c_1) \cdots (x - c_n) + 1$ assume il valore $1$ in ogni elemento, quindi non ha radici in $K$. Il linguaggio $\mathcal{L}_{\mathrm{ring}}$ è numerabile. Per il @thm:dfn-vaught, $\mathrm{ACF}_p$ è completa.
:::

::: lean prop:dfn-acf-complete
:::

La teoria $\mathrm{ACF}_0$ non è categorica nel numerabile. Il campo dei numeri complessi che sono radici di polinomi a coefficienti razionali è numerabile e algebricamente chiuso. Una chiusura algebrica del campo delle funzioni razionali $\mathbb{Q}(t)$ è anch'essa numerabile, e contiene l'elemento $t$, che non è radice di alcun polinomio di questo tipo. Un isomorfismo tra campi è l'identità su $\mathbb{Q}$, quindi conserva questa proprietà, e i due campi non sono isomorfi.

::: check chk:dfn-categoricity
1. Trova due elementi di $(\mathbb{Z}, <)$ senza nulla in mezzo. Quale assioma di $\mathrm{DLO}$ non vale?
2. Sono isomorfi $(\mathbb{Q}, <)$ e i razionali dell'intervallo $(0, 1)$ con il loro ordine?
3. Sia $\mathcal{L} = \emptyset$, con l'uguaglianza come unico simbolo, e $T = \operatorname{Cn}(\emptyset)$. Dimostra che $T$ è categorica in ogni cardinalità infinita ma non è completa. Quale ipotesi del @thm:dfn-vaught non vale?
:::
