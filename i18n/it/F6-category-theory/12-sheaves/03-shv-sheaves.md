---
title: Fasci
source: content/F6-category-theory/12-sheaves/03-shv-sheaves.md
source_hash: "bef30663"
translator: agent
reviewed_by: ""
---

Questa sezione definisce i fasci tramite due condizioni sui ricoprimenti e li scrive come un unico equalizzatore. Dimostra che le funzioni soggette a una condizione locale formano dei fasci, dà prefasci per i quali l'una o l'altra condizione non vale e descrive i fasci sugli spazi discreti, di Sierpiński e finiti.

## Località e incollamento

Un [[open-cover|ricoprimento]] di un insieme aperto $U$ è una famiglia di insiemi aperti $U_i$, indicizzata da un insieme $I$, con unione $U$. Una famiglia di sezioni $s_i \in F(U_i)$ è compatibile quando $s_i|_{U_i \cap U_j} = s_j|_{U_i \cap U_j}$ per ogni $i, j \in I$, come nell'@eq:shv-compatible.

::: definition def:shv-sheaf (Fascio)
Un prefascio $F$ su uno spazio $X$ è un **fascio** quando per ogni insieme aperto $U$ e ogni ricoprimento di $U$ tramite gli aperti $U_i$:

1. (località) due sezioni $s, t \in F(U)$ con $s|_{U_i} = t|_{U_i}$ per ogni $i$ sono uguali;
2. (incollamento) per ogni famiglia compatibile $s_i \in F(U_i)$ esiste una sezione $s \in F(U)$ con $s|_{U_i} = s_i$ per ogni $i$.

La seconda condizione è l'**assioma di incollamento**. I fasci su $X$ formano la sottocategoria piena $\mathsf{Sh}(X)$ di $\mathsf{PSh}(X)$. Un fascio di gruppi abeliani è un prefascio di gruppi abeliani che è un fascio di insiemi.
:::

::: lean def:shv-sheaf
:::

La località rende unica la sezione $s$ dell'assioma di incollamento. L'insieme vuoto ha il ricoprimento vuoto, con $I = \varnothing$. Ha esattamente una famiglia, quella vuota, che è compatibile. Quindi la località dice che $F(\varnothing)$ ha al massimo un elemento e l'incollamento dice che ne ha almeno uno. Per un fascio, $F(\varnothing)$ è un insieme con un solo elemento.

Un ricoprimento che contiene $U$ stesso non impone alcuna condizione. Se $U_k = U$, allora $s|_{U_k} = s$, quindi la località vale. Una famiglia compatibile si incolla in $s = s_k$, poiché $s_k|_{U_i} = s_k|_{U_k \cap U_i} = s_i|_{U_k \cap U_i} = s_i$.

## L'equalizzatore

Fissa un ricoprimento di $U$ mediante insiemi aperti $U_i$. Sia $e$ la restrizione di una sezione a ogni $U_i$, e siano $p$ e $q$ le restrizioni della $i$-esima e della $j$-esima componente di una famiglia a $U_i \cap U_j$:
$$ F(U) \xrightarrow{e} \prod_{i \in I} F(U_i) \rightrightarrows \prod_{(i, j) \in I \times I} F(U_i \cap U_j) , \qquad p((s_k)_k)_{ij} = s_i|_{U_i \cap U_j} , \quad q((s_k)_k)_{ij} = s_j|_{U_i \cap U_j} . $$ {#eq:shv-equalizer}

::: theorem thm:shv-equalizer (La condizione di fascio come equalizzatore)
Un prefascio $F$ su $X$ è un fascio esattamente quando, per ogni ricoprimento di ogni insieme aperto, l'applicazione $e$ dell'@eq:shv-equalizer è un equalizzatore di $p$ e $q$ (@def:lim-equalizer).
:::

::: proof
Per l'@eq:shv-restriction, $p(e(s))_{ij} = (s|_{U_i})|_{U_i \cap U_j} = s|_{U_i \cap U_j} = q(e(s))_{ij}$, quindi $p \circ e = q \circ e$. Per la @prop:lim-set, un equalizzatore di $p$ e $q$ in $\mathsf{Set}$ è l'inclusione dell'insieme delle famiglie $t$ tali che $p(t) = q(t)$, cioè delle famiglie compatibili. Quindi $e$ è un equalizzatore esattamente quando è una biiezione verso questo insieme. È iniettiva esattamente quando la località vale per il ricoprimento, e la sua immagine è l'insieme delle famiglie compatibili esattamente quando vale l'incollamento.
:::

::: lean thm:shv-equalizer
:::

La @fig:shv-equalizer disegna l'equalizzatore e lo verifica per un ricoprimento dello spazio span.

::: figure fig:shv-equalizer {fig=f6-shv-equalizer width=0.95}
La condizione di fascio come equalizzatore. A sinistra: per un ricoprimento di $U$ mediante insiemi aperti $U_i$, l'applicazione $e \colon F(U) \to \prod F(U_i)$ restringe una sezione a ciascun $U_i$. Le due applicazioni $p, q \colon \prod F(U_i) \rightrightarrows \prod F(U_i \cap U_j)$ restringono la componente $i$-esima e quella $j$-esima a $U_i \cap U_j$. $F$ è un fascio quando $e$ è un equalizzatore di $p$ e $q$ per ogni ricoprimento. A destra: il ricoprimento di $\{a, b\}$ mediante $\{a\}$ e $\{b\}$ nello spazio span. Poiché $\{a\} \cap \{b\} = \varnothing$, tutte e $4$ le coppie sono compatibili. Per il prefascio $F$ degli insiemi aperti, $e$ è una biiezione su di esse. Per il prefascio costante $P$ con valore $\{0, 1\}$, $e$ raggiunge solo le $2$ coppie $(0, 0)$ e $(1, 1)$.
:::

Il funtore dimenticante dai gruppi abeliani agli insiemi è un aggiunto destro, quindi conserva gli equalizzatori (@thm:adj-preserves-limits), e un omomorfismo biiettivo è un isomorfismo. Quindi un prefascio di gruppi abeliani è un fascio esattamente quando i diagrammi dell'@eq:shv-equalizer sono equalizzatori di gruppi abeliani.

## Fasci di funzioni

::: proposition prop:shv-continuous (Fasci di applicazioni e di sezioni)
Siano $X$ e $Y$ spazi. Il prefascio $C(-, Y)$ delle applicazioni continue su $X$ è un fascio. Per un'applicazione continua $p \colon E \to X$, il prefascio $\Gamma(-, p)$ delle sezioni di $p$ è un fascio. Il prefascio $D$ delle funzioni derivabili su $\mathbb{R}$ è un fascio.
:::

::: proof
Due applicazioni su $U$ che coincidono su ciascun $U_i$ coincidono in ogni punto di $U$, quindi la località vale. Per una famiglia compatibile di applicazioni continue $s_i \colon U_i \to Y$, poniamo $s(x) = s_i(x)$ per un qualsiasi $i$ con $x \in U_i$. La compatibilità rende questa definizione indipendente da $i$. Per un insieme aperto $W \subseteq Y$, la controimmagine $s^{-1}(W)$ è l'unione degli aperti $s_i^{-1}(W)$, quindi $s$ è continua (@def:mcont-continuous). Se ogni $s_i$ è una sezione di $p$, allora $p(s(x)) = p(s_i(x)) = x$, quindi $s$ è una sezione. Se ogni $s_i$ è derivabile, allora $s$ coincide con $s_i$ sull'aperto $U_i$ intorno a $x$, quindi $s$ è derivabile in $x$ con $s'(x) = s_i'(x)$.
:::

::: lean prop:shv-continuous
:::

Il prefascio $O$ degli aperti è isomorfo a $C(-, S)$, quindi è un fascio. La stessa dimostrazione funziona per ogni classe di funzioni definita da una condizione locale: funzioni lisce, funzioni olomorfe su aperti di $\mathbb{C}$ e soluzioni di un'equazione differenziale.

::: example ex:shv-non-sheaves (Prefasci che non sono fasci)
1. *Funzioni limitate.* La località vale per il prefascio $B$ delle applicazioni continue limitate su $\mathbb{R}$, poiché le sue sezioni sono funzioni. L'incollamento non vale per il ricoprimento di $\mathbb{R}$ tramite gli intervalli $(n - 1, n + 1)$ della @fig:shv-opening.
2. *Costanti.* Sia $|A| \ge 2$. Su $\mathbb{R}$, ricopri $U = (0, 1) \cup (2, 3)$ con i suoi due intervalli e scegli sezioni $a \ne b$ in $P_A$ su di essi. La famiglia è compatibile, poiché l'intersezione è vuota e $P_A(\varnothing)$ è un punto. Nessun elemento di $P_A(U) = A$ si restringe a entrambe, quindi l'incollamento non vale. Nello spazio span, l'incollamento non vale allo stesso modo per il ricoprimento di $\{a, b\}$ tramite $\{a\}$ e $\{b\}$, come nella @fig:shv-equalizer.
3. *Troppe sezioni.* Nello spazio discreto $\{p, q\}$, poni $F(\{p, q\}) = \{0, 1\}$ e sia $F$ un punto sugli altri aperti. L'incollamento vale, ma la località non vale per il ricoprimento tramite $\{p\}$ e $\{q\}$, poiché $0$ e $1$ hanno le stesse restrizioni.
:::

Se $P_A(\varnothing)$ fosse $A$ con $|A| \ne 1$, basterebbe il ricoprimento vuoto perché $P_A$ non fosse un fascio. Con un punto in $\varnothing$, che $P_A$ sia un fascio dipende dalla connessione degli aperti.

::: proposition prop:shv-constant-connected (Quando il prefascio costante è un fascio) {lean="none: the gluing of compatible constant families over a connected open set by a clopen argument and the converse with two disjoint open sets, with the constant presheaf as a functor on open sets, take over 150 lines"}
Sia $|A| \ge 2$. Il prefascio costante $P_A$ su $X$ è un fascio esattamente quando ogni insieme aperto non vuoto di $X$ è [[top-connected-space|connesso]].
:::

::: proof
Supponiamo che ogni insieme aperto non vuoto sia connesso e sia $(a_i)$ una famiglia compatibile per un ricoprimento di $U \ne \varnothing$. Chiamiamo $i$ e $j$ collegati quando $U_i \cap U_j \ne \varnothing$, così che $a_i = a_j$, e raggruppiamo gli indici collegati in classi. L'unione degli $U_i$ in una classe e l'unione degli $U_i$ in tutte le altre classi sono aperte e disgiunte, quindi la connessione di $U$ dà una sola classe di insiemi $U_i$ non vuoti. Quindi tutti gli $a_i$ con $U_i \ne \varnothing$ sono uguali a un unico $a \in A$, che li incolla. La località vale, poiché $P_A(U) \to P_A(U_i)$ è l'identità per $U_i \ne \varnothing$. Viceversa, se $U = V \cup W$ con $V$ e $W$ aperti, disgiunti e non vuoti, allora due elementi $a \ne b$ su $V$ e $W$ formano una famiglia compatibile che non si incolla.
:::

## Fasci su spazi piccoli

Su uno spazio discreto la condizione di fascio riduce tutto ai punti.

::: proposition prop:shv-discrete (Fasci su uno spazio discreto) {lean="none: the equivalence between sheaves on a discrete space and families of sets, with the product formula from unique gluing, is long"}
Sia $X$ uno spazio discreto. La restrizione agli insiemi con un punto induce un'equivalenza da $\mathsf{Sh}(X)$ alla categoria $\mathsf{Set}^X$ delle famiglie di insiemi $(A_x)_{x \in X}$, e un fascio ha $F(U) \cong \prod_{x \in U} F(\{x\})$.
:::

::: proof
Ricopri $U$ con i suoi punti. Punti distinti hanno intersezioni vuote e $F(\varnothing)$ è un punto, quindi ogni famiglia è compatibile. La condizione di fascio per questo ricoprimento dice che $F(U) \to \prod_{x \in U} F(\{x\})$ è una biiezione. Un morfismo $\varphi$ di fasci è determinato dalle sue componenti $\varphi_{\{x\}}$, per naturalità e località, e ogni famiglia di applicazioni $A_x \to B_x$ induce un morfismo $\prod_{x \in U} A_x \to \prod_{x \in U} B_x$. Viceversa, il prefascio $U \mapsto \prod_{x \in U} A_x$ con le proiezioni come applicazioni di restrizione è un fascio: una famiglia su un ricoprimento è compatibile esattamente quando coincide nei punti delle intersezioni.
:::

Nello spazio di Sierpiński, il punto $0$ appartiene solo all'aperto $S$, quindi ogni ricoprimento di $S$ contiene $S$. Ogni ricoprimento di $\{1\}$ contiene $\{1\}$. Un ricoprimento che contiene l'intero insieme non impone alcuna condizione, quindi conta solo il ricoprimento vuoto di $\varnothing$.

::: proposition prop:shv-sierpinski (Fasci sullo spazio di Sierpiński) {lean="none: the sheaf condition on the Sierpiński space and the equivalence with the category of arrows between sets are long"}
Un prefascio $F$ sullo spazio di Sierpiński $S$ è un fascio esattamente quando $F(\varnothing)$ è un punto. Quindi un fascio su $S$ è un'applicazione di insiemi $F(S) \to F(\{1\})$, e $\mathsf{Sh}(S)$ è equivalente alla categoria delle applicazioni di insiemi, con i quadrati commutativi come morfismi.
:::

Il programma conferma questo risultato. Elenca i $36$ prefasci su $S$ i cui insiemi hanno $1$ o $2$ elementi e trova $8$ fasci tra questi, ovvero i prefasci con un insieme di un punto $F(\varnothing)$.

Su uno spazio finito, ogni punto $x$ ha il più piccolo aperto $U_x$, e ogni aperto $U$ è ricoperto dagli insiemi $U_x$ con $x \in U$. La condizione di fascio per questo ricoprimento determina già $F(U)$.

::: proposition prop:shv-finite (Fasci su uno spazio finito) {lean="none: sheaves on a finite space are functors on the least open sets of the points, and both directions and the extension are long"}
Sia $X$ uno spazio finito e $F$ un fascio su $X$. Per ogni insieme aperto $U$, l'applicazione $s \mapsto (s|_{U_x})_{x \in U}$ è una biiezione da $F(U)$ all'insieme delle famiglie $(s_x)_{x \in U}$ con $s_x \in F(U_x)$ e $s_x|_{U_y} = s_y$ per ogni $y \in U_x$. Ogni funtore sugli insiemi $U_x$ con le loro inclusioni si estende in questo modo a un fascio.
:::

::: proof
Per la condizione di fascio, $F(U)$ è in biiezione con le famiglie compatibili per il ricoprimento tramite gli insiemi $U_x$. Se $y \in U_x$, allora $U_y \subseteq U_x$, quindi la compatibilità su $U_x \cap U_y = U_y$ dà $s_x|_{U_y} = s_y$. Viceversa, se la famiglia soddisfa questa condizione, allora $U_x \cap U_y$ è ricoperto dagli insiemi $U_z \subseteq U_x \cap U_y$. Lì $s_x|_{U_z} = s_z = s_y|_{U_z}$, quindi la località dà la compatibilità su $U_x \cap U_y$. Per la seconda affermazione, definiamo $F(U)$ come l'insieme di queste famiglie, con la restrizione data dall'eliminazione delle componenti. Le famiglie su un ricoprimento che coincidono sulle intersezioni coincidono in ogni punto, quindi si incollano in un'unica famiglia. Su $U_x$ una famiglia è determinata dalla sua componente in $x$, quindi il nuovo fascio ha i valori dati sugli insiemi $U_x$.
:::

Quindi $F(U)$ è il limite degli insiemi $F(U_x)$ per $x \in U$. Il fascio è l'estensione di Kan destra (@def:kan-right) dei suoi valori sugli insiemi $U_x$ lungo la loro inclusione in $\mathsf{Open}(X)^{\mathrm{op}}$.

::: example ex:shv-span (Fasci sullo spazio span)
Nello spazio span, $U_a = \{a\}$, $U_b = \{b\}$ e $U_c = X$. Per la @prop:shv-finite, un fascio è dato dalle due applicazioni di restrizione $F(\{a\}) \leftarrow F(X) \to F(\{b\})$, uno span di insiemi, e $F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$. Il prefascio $O$ della @fig:shv-presheaf ha $|O(\{a, b\})| = 4 = 2 \cdot 2$. Il programma elenca i $904$ prefasci i cui insiemi hanno $1$ o $2$ elementi, e $26$ di essi sono fasci.
:::

## Verifica della condizione di fascio

Su uno spazio finito un programma può verificare ogni ricoprimento. La funzione `Covers` elenca gli insiemi di aperti contenuti in $U$ con unione $U$, e la funzione `Families` elenca le famiglie compatibili di un ricoprimento scegliendo una componente alla volta.

::: algorithm alg:shv-check (Verifica la condizione di fascio su uno spazio finito)
1. per ogni insieme aperto $U$ e ogni ricoprimento di $U$ tramite gli aperti $U_1, \dots, U_k$
2. | per ogni $s \in F(U)$, calcola la famiglia $(s|_{U_1}, \dots, s|_{U_k})$
3. | se due sezioni danno la stessa famiglia, segnala che la località non vale
4. | elenca le famiglie compatibili, scegliendo $s_i \in F(U_i)$ che coincidano con $s_1, \dots, s_{i-1}$ sulle intersezioni
5. | se ci sono più famiglie compatibili che sezioni, segnala che l'incollamento non vale
6. segnala che $F$ è un fascio
:::

::: lean alg:shv-check
:::

```go file=examples/F6/sheaf/sheaf.go region=check
seen := map[string]bool{}
for x := 0; x < p.Size[p.Index(u)]; x++ {
    key := make([]int, len(cover))
    for i, v := range cover {
        key[i] = p.Restrict(u, v, x)
    }
    if seen[fmt.Sprint(key)] {
        ok, why = false, fmt.Sprintf("locality fails for the cover %b of %b", cover, u)
        return false
    }
    seen[fmt.Sprint(key)] = true
}
if fams := p.Families(cover); len(fams) != len(seen) {
    ok, why = false, fmt.Sprintf("gluing fails for the cover %b of %b", cover, u)
    return false
}
```

Le famiglie della riga 2 sono compatibili, per la dimostrazione del @thm:shv-equalizer. Quindi quando sono tutte distinte e in numero uguale alle famiglie compatibili, $e$ è una biiezione verso le famiglie compatibili. Un insieme aperto con $m$ sottoinsiemi aperti ha al massimo $2^m$ ricoprimenti, e lo spazio span ne ha $32$ in tutto. Per la @prop:shv-finite, i ricoprimenti tramite gli insiemi $U_x$ basterebbero per un fascio, ma il programma verifica tutti i ricoprimenti, come chiede la definizione.

Il programma verifica anche la @prop:shv-constant-connected su tutte le $29$ topologie su $3$ punti. Il prefascio costante con valore $\{0, 1\}$ è un fascio su $16$ di esse, esattamente quelle in cui ogni insieme aperto non vuoto è connesso.

::: check chk:shv-sheaves
1. Il prefascio delle funzioni costanti $\mathbb{R} \to \mathbb{R}$ su $\mathbb{R}$, con un punto su $\varnothing$, è un fascio sullo spazio $\mathbb{R}$?
2. Nello spazio di Sierpiński, $F(S) = \{0, 1\}$, $F(\{1\}) = \{0\}$ e $F(\varnothing) = \{0\}$ è un fascio?
3. Nello spazio span, quanti elementi ha $F(\{a, b\})$ per un fascio con $|F(\{a\})| = 2$ e $|F(\{b\})| = 3$?
:::
