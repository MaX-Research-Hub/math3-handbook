---
title: "Il teorema di Stallings"
source: content/G17-geometric-group-theory/06-bass-serre-theory/07-bsth-stallings.md
source_hash: "a4e2c613"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha costruito un albero a partire da tagli stretti di un grafo di Cayley. Ora, con il teorema di struttura, leggiamo il gruppo su questo albero.

Diciamo che un gruppo $G$ *si spezza* su un gruppo $C$ in due casi. O $G = A *_C B$ con $C \neq A$ e $C \neq B$, oppure $G$ è un'estensione HNN $A *_\varphi$ con $\varphi \colon C \to D$. Le condizioni sono necessarie, poiché $G = G *_C C$ per ogni sottogruppo $C$.

::: theorem thm:bsth-stallings (Teorema di Stallings sulle estremità) {lean="none: Mathlib has the ends of a graph and no theorem of this kind; the statement is new"}
Un gruppo finitamente generato ha più di un'estremità esattamente quando si spezza su un gruppo finito.
:::

::: proof
*Dalle estremità a uno spezzamento.* Per il @thm:gend-structure-tree, $G$ agisce senza inversioni su un albero $T$ con un'orbita di lati, stabilizzatori di lati finiti e nessun vertice fisso per $G$. Quindi il grafo quoziente ha un lato $e$ ed è connesso. Se è un laccio, allora $G$ è un'estensione HNN di un gruppo di un vertice mediante un isomorfismo tra sottogruppi finiti (@thm:bsth-structure). Altrimenti $G = A *_C B$, dove $A$ e $B$ sono gli stabilizzatori degli estremi di un lato di $T$ e $C$ è lo stabilizzatore finito di questo lato. Se $C = A$, allora $G = B$ fissa un vertice, il che è falso. Allo stesso modo $C \neq B$.

*Da uno spezzamento alle estremità.* Supponi che $G$ si spezzi sul gruppo finito $C$, e sia $T$ l'albero dello spezzamento. Sia $o$ il lato che parte dal vertice $A$ e appartiene alla classe laterale banale. Senza $o$ l'albero si divide in due pezzi, $T_-$ con il vertice $A$ e $T_+$. Sia $M$ l'insieme di tutti gli $g \in G$ tali che $gA$ è un vertice di $T_+$. Dimostriamo che $M$ è un taglio del grafo di Cayley per un insieme finito di generatori $S$.

Sia $g \in M$ e $gs \notin M$, o viceversa, con $s \in S$. Allora $o$ sta sul cammino $[gA, gsA] = g[A, sA]$, quindi $g^{-1}o$ sta su $[A, sA]$. C'è solo un numero finito di lati di questo tipo, e per ognuno di loro gli $g$ possibili formano una classe laterale di uno stabilizzatore finito. Quindi $\partial M$ è finito.

Per un prodotto amalgamato scegli $a \in A \setminus C$ e $b \in B \setminus C$. Il cammino dal vertice $A$ a $(ba)^nA$ per $n \geq 1$ inizia con $o$, e il cammino verso $(ab)^nA$ inizia con $aC \neq o$. Quindi tutti gli $(ba)^n$ stanno in $M$ e tutti gli $(ab)^n$ in $M^*$. Per un'estensione HNN il cammino da $A$ a $t^nA$ inizia con $o$ per $n \geq 1$, e per $n \leq -1$ inizia con un altro lato. Per le forme normali questi elementi sono tutti distinti. Quindi $M$ e $M^*$ sono infiniti. Per la @prop:gend-cuts-ends, $G$ ha più di un'estremità.
:::

Questo è il **teorema di Stallings sulle estremità**. Il caso di due estremità è compreso: $\mathbb{Z}$ è un'estensione HNN del gruppo banale, e $D_\infty = \mathbb{Z}/2 * \mathbb{Z}/2$. Per infinite estremità i gruppi dei vertici possono spezzarsi di nuovo.

::: remark rem:bsth-accessible (Gruppi accessibili)
Ripeti lo spezzamento su gruppi finiti finché un gruppo di un vertice ha più di un'estremità. Se il processo termina, ottieni un grafo finito di gruppi con gruppi dei lati finiti e gruppi dei vertici con al più un'estremità. Hanno questa forma esattamente i gruppi accessibili della @def:gend-accessible [@thomassenwoess1993]. Per il @thm:gend-dunwoody tutti i gruppi finitamente presentati sono accessibili, ma non tutti quelli finitamente generati.
:::

## Gruppi con un sottogruppo libero di indice finito

::: lemma lem:bsth-pieces (I pezzi sono finitamente generati) {lean="none: no Mathlib theorem of this kind"}
Sia $G$ finitamente generato e sia $G = A *_C B$ oppure $G = A *_\varphi$ con un gruppo finito $C$. Allora $A$ è finitamente generato, e lo è anche $B$.
:::

::: proof
Scrivi un numero finito di generatori di $G$ come prodotti di elementi di $A$ e $B$, oppure di $A$ e $t^{\pm 1}$. Sia $A_0 \leq A$ il sottogruppo generato dai fattori in $A$ e da $C$; nel secondo caso anche da $\varphi(C)$. Definisci $B_0$ allo stesso modo. Sia $a \in A$ e scrivi $a$ come prodotto di fattori in $A_0$ e $B_0$, oppure come parola nella forma dell'@eq:bsth-word con tutti gli $g_k \in A_0$. Scegli un prodotto così con il minor numero di fattori, o di lettere stabili. Allora è ridotto, poiché $C \leq A_0 \cap B_0$ e $C, \varphi(C) \leq A_0$. Per il @cor:bsth-amalgam-reduced o il @thm:bsth-britton è formato da un solo elemento di $A_0$. Quindi $A = A_0$, e allo stesso modo $B = B_0$.
:::

::: theorem thm:bsth-virtually-free-torsion (Gruppi virtualmente liberi senza torsione) {lean="none: no Mathlib theorem of this kind; the statement is new"}
Un gruppo finitamente generato, senza torsione, con un sottogruppo libero di indice finito è libero.
:::

::: proof
Un sottogruppo libero di indice finito contiene un sottogruppo normale di indice finito (@lem:wmet-finitely-many), e questo è libero di rango finito (@thm:wmet-finite-index). Per un gruppo virtualmente libero finitamente generato $G$ sia $r(G)$ il rango minimo di un sottogruppo normale libero di indice finito. Usiamo l'induzione su $r(G)$. Sia $F$ un sottogruppo di questo tipo di rango $r = r(G)$.

*$r = 0$.* $G$ è finito e senza torsione, quindi $G = 1$.

*$r = 1$.* Per il @thm:gend-two, $G$ ha un sottogruppo normale finito $N$ tale che $G/N$ è $\mathbb{Z}$ oppure $\mathbb{Z}/2 * \mathbb{Z}/2$. $G$ è senza torsione, quindi $N = 1$ e $G \cong \mathbb{Z}$.

*$r \geq 2$.* $F$ ha infinite estremità, e così anche $G$ (@thm:gend-invariant). Per il @thm:bsth-stallings, $G$ si spezza su un gruppo finito, e questo gruppo è banale. Quindi $G = G_1 * G_2$ con $G_1, G_2 \neq 1$, oppure $G = G_1 * \mathbb{Z}$. Nel secondo caso $G_1 \neq 1$, poiché $r(\mathbb{Z}) = 1$, e poniamo $G_2 = \mathbb{Z}$. Per il @lem:bsth-pieces tutti e due i gruppi sono finitamente generati, e sono infiniti, poiché sono senza torsione. Il gruppo $F \cap G_i$ è normale di indice finito in $G_i$, quindi è libero e non banale. Per il @thm:bsth-kurosh, $F$ è un prodotto libero in cui $F \cap G_1$ e $F \cap G_2$ sono due dei fattori. La somma dei ranghi dei fattori è $r$, quindi $r(G_i) \leq \operatorname{rank}(F \cap G_i) < r$. Per induzione $G_1$ e $G_2$ sono liberi, e così anche $G$.
:::

Swan dimostrò lo stesso risultato senza l'ipotesi che il gruppo sia finitamente generato [@swan1969]. Se c'è torsione, otteniamo grafi di gruppi finiti.

::: proposition prop:bsth-virtually-free (Grafi finiti di gruppi finiti) {lean="none: Mathlib has no graphs of groups"}
Sia $(\mathcal{G}, Y)$ un grafo finito di gruppi con gruppi dei vertici finiti. Allora $\pi_1(\mathcal{G})$ è virtualmente libero.
:::

::: proof
Sia $X$ un insieme finito il cui numero di elementi sia un multiplo comune degli ordini $|G_v|$. Fai agire ogni $G_v$ liberamente su $X$, cioè $X$ è un'unione disgiunta di copie di $G_v$. Per un lato $e$ il gruppo $G_e$ agisce su $X$ in due modi, tramite $\alpha_e$ e tramite $\omega_e$. Tutte e due le azioni sono libere con lo stesso numero di orbite. Quindi esiste una permutazione $\theta_e$ di $X$ tale che $\theta_e \, \omega_e(c) \, \theta_e^{-1} = \alpha_e(c)$ per $c \in G_e$. Vogliamo che $\theta_e = 1$ per i lati di $Y_0$. Per farlo percorriamo $Y_0$ da un vertice e, a ogni nuovo vertice, sostituiamo l'azione con una coniugata.

Ora $t_e \mapsto \theta_e$ e le azioni dei $G_v$ definiscono un omomorfismo da $\pi_1(\mathcal{G}, Y_0)$ nel gruppo finito delle permutazioni di $X$. È iniettivo su ogni $G_v$. Quindi il suo nucleo incontra tutti i coniugati dei $G_v$ solo in $1$. Per il @cor:bsth-subgroups il nucleo è libero e il suo indice è finito.
:::

Viceversa, ogni gruppo virtualmente libero finitamente generato è il gruppo fondamentale di un grafo finito di gruppi finiti. Non dimostriamo questo teorema di Karrass, Pietrowski e Solitar [@karrass1973].

::: check chk:bsth-stallings
1. Su quale gruppo finito si spezza $SL(2, \mathbb{Z})$, e quante estremità ha?
2. Dimostra che $\mathbb{Z}^2$ non si spezza su un gruppo finito. Su quale gruppo si spezza?
3. In che punto la dimostrazione del @thm:bsth-virtually-free-torsion non vale per $SL(2, \mathbb{Z})$?
:::
