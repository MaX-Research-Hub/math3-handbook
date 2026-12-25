---
title: L'immersione di Yoneda
source: content/F6-category-theory/04-yoneda/04-yon-embedding.md
source_hash: "8ddf57f9"
translator: agent
reviewed_by: ""
---

I funtori Hom $\operatorname{Hom}(-, X)$, uno per ogni oggetto, sono i valori di un unico funtore. Questa sezione mostra che tale funtore non perde nulla: una categoria piccola si trova dentro la sua categoria dei prefasci come sottocategoria piena, a meno di equivalenza. Per un gruppo questo è il teorema di Cayley, e per un insieme parzialmente ordinato è l'immersione tramite insiemi discendenti.

## L'immersione

Un morfismo $h \colon X \to X'$ dà la trasformazione naturale $\operatorname{Hom}(-, h) \colon \operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$, $g \mapsto h \circ g$. Poiché $\operatorname{Hom}(-, h' \circ h) = \operatorname{Hom}(-, h') \circ \operatorname{Hom}(-, h)$ e $\operatorname{Hom}(-, 1_X)$ è l'identità, si tratta di un funtore.

::: definition def:yon-embedding (Immersione di Yoneda)
Sia $\mathcal{C}$ una categoria piccola. L'**immersione di Yoneda** è il funtore $\mathsf{y} \colon \mathcal{C} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ con $\mathsf{y}(X) = \operatorname{Hom}(-, X)$ e $\mathsf{y}(h) = \operatorname{Hom}(-, h)$.
:::

::: lean def:yon-embedding
:::

::: theorem thm:yon-embedding (L'immersione di Yoneda è pienamente fedele)
Sia $\mathcal{C}$ una categoria piccola. Il funtore $\mathsf{y}$ è pienamente fedele: per tutti gli oggetti $X$ e $X'$, l'applicazione $h \mapsto \operatorname{Hom}(-, h)$ è una biiezione da $\operatorname{Hom}(X, X')$ a $\operatorname{Nat}(\operatorname{Hom}(-, X), \operatorname{Hom}(-, X'))$.
:::

::: proof
Per il @cor:yon-hom, ogni trasformazione naturale $\operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$ è $\operatorname{Hom}(-, h)$ per un unico $h \colon X \to X'$. Questo dice che l'applicazione è suriettiva e iniettiva.
:::

::: lean thm:yon-embedding
:::

Quindi $\mathcal{C}$ è equivalente alla sottocategoria piena di $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ formata dai prefasci isomorfi a qualche $\operatorname{Hom}(-, X)$, che sono i prefasci rappresentabili. Questo segue dal @thm:eqv-criterion, poiché $\mathsf{y}$ è pienamente fedele e ogni tale prefascio è isomorfo a un oggetto della sua immagine. Una categoria piccola è, a meno di equivalenza, una sottocategoria piena di una categoria di funtori a valori in $\mathsf{Set}$, come un gruppo è un gruppo di permutazioni.

La @fig:yon-embedding rappresenta $\mathsf{y}$ per la categoria $\mathsf{2}$, con un unico morfismo $a \colon 0 \to 1$. Un prefascio su $\mathsf{2}$ è un'applicazione $F(a) \colon F(1) \to F(0)$. Il prefascio $\mathsf{y}(0)$ è l'applicazione da $\operatorname{Hom}(1, 0) = \varnothing$ a $\operatorname{Hom}(0, 0) = \{1_0\}$, e $\mathsf{y}(1)$ è l'applicazione da $\{1_1\}$ a $\{a\}$. Esiste una trasformazione naturale da $\mathsf{y}(0)$ a $\mathsf{y}(1)$, e nessuna in senso inverso, poiché non esiste alcuna applicazione da $\{1_1\}$ a $\varnothing$. Questi numeri sono le cardinalità degli insiemi Hom di $\mathsf{2}$, come afferma il @thm:yon-embedding.

::: figure fig:yon-embedding {fig=f6-yon-embedding width=0.85}
L'immersione di Yoneda della categoria $\mathsf{2}$. A sinistra: la categoria $\mathsf{2}$, con $a \colon 0 \to 1$. A destra: la sua immagine. Ogni prefascio è rappresentato da due insiemi, $F(1)$ in alto e $F(0)$ in basso, con l'applicazione $F(a)$ verso il basso. La freccia nel colore d'accento è $\mathsf{y}(a)$, con componente $1_0 \mapsto a$ nell'oggetto $0$. Il programma elenca le trasformazioni naturali tra $\mathsf{y}(0)$ e $\mathsf{y}(1)$, in entrambe le direzioni e da ciascuno a sé stesso, e trova $1$, $0$, $1$ e $1$, le cardinalità degli insiemi Hom di $\mathsf{2}$.
:::

## Oggetti isomorfi

Un funtore pienamente fedele riflette gli isomorfismi (@lem:eqv-reflect). Per l'immersione di Yoneda la dimostrazione funziona senza alcuna condizione di grandezza.

::: corollary cor:yon-iso (Oggetti con funtori Hom isomorfi)
Sia $\mathcal{C}$ una categoria localmente piccola e siano $X$ e $X'$ oggetti. Allora $X \cong X'$ esattamente quando $\operatorname{Hom}(-, X) \cong \operatorname{Hom}(-, X')$. Più precisamente, ogni isomorfismo naturale $\operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$ è $\operatorname{Hom}(-, h)$ per un unico isomorfismo $h \colon X \to X'$.
:::

::: proof
Se $h$ è un isomorfismo, $\operatorname{Hom}(-, h^{-1})$ è un inverso di $\operatorname{Hom}(-, h)$. Viceversa, sia $\alpha$ un isomorfismo naturale con inverso $\beta$. Per il @cor:yon-hom, $\alpha = \operatorname{Hom}(-, h)$ e $\beta = \operatorname{Hom}(-, k)$ per certi $h \colon X \to X'$ e $k \colon X' \to X$. Allora $\operatorname{Hom}(-, k \circ h) = \beta \circ \alpha$ è l'identità, cioè $\operatorname{Hom}(-, 1_X)$. Per l'unicità nel @cor:yon-hom, $k \circ h = 1_X$. Allo stesso modo $h \circ k = 1_{X'}$.
:::

::: lean cor:yon-iso
:::

Quindi un oggetto è determinato a meno di isomorfismo dai morfismi verso di esso, con le loro composizioni. I morfismi uscenti dall'oggetto lo determinano altrettanto bene, applicando nello stesso modo il @cor:yon-covariant. Questa è la forma precisa della frase all'inizio del capitolo.

## Gruppi, insiemi parzialmente ordinati e grafi

Per le due categorie della @sec:yon-cayley, il teorema restituisce le due immersioni.

::: example ex:yon-embedding (L'immersione per gruppi, insiemi parzialmente ordinati e grafi)
1. *Gruppi.* Sia $\mathcal{C} = \mathsf{B}G$. Allora $\mathsf{y}(\ast)$ è $G$ con $G$ che agisce a destra per moltiplicazione, e le trasformazioni naturali $\mathsf{y}(\ast) \Rightarrow \mathsf{y}(\ast)$ sono le applicazioni $\sigma \colon G \to G$ con $\sigma(h g) = \sigma(h) g$. Per il @thm:yon-embedding sono le applicazioni $\mathsf{y}(g) = \lambda_g$, una per ogni $g$, e $\mathsf{y}$ conserva i composti, quindi $g \mapsto \lambda_g$ è un isomorfismo su di esse. Questo è il @thm:yon-cayley. Ogni $\lambda_g$ è una biiezione di $G$, quindi $G$ è isomorfo a un sottogruppo di $S_G$, il che è il teorema di Cayley.
2. *Insiemi parzialmente ordinati.* Sia $\mathcal{C}$ la categoria di un insieme parzialmente ordinato $P$. Allora $\mathsf{y}(x)(y)$ ha un elemento quando $y \le x$ e nessuno altrimenti. Quindi $\mathsf{y}(x)$ è il insieme discendente $\mathord{\downarrow} x$, scritto come prefascio come nell'@ex:yon-lemma. Tra due prefasci di questo tipo esiste al massimo una trasformazione naturale, e ce n'è esattamente una quando il primo insieme discendente è contenuto nel secondo. Quindi il @thm:yon-embedding dice che $x \le x'$ esattamente quando $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$. Questa è la @prop:yon-down-sets.
3. *Grafi.* Sulla coppia parallela, $\mathsf{y}(0)$ è un vertice e $\mathsf{y}(1)$ è un arco con due estremi distinti. Esistono due morfismi di grafi da $\mathsf{y}(0)$ a $\mathsf{y}(1)$, che mandano il vertice nella sorgente o nella destinazione dell'arco. Sono $\mathsf{y}(u)$ e $\mathsf{y}(v)$.
:::

Il test `TestEmbeddingIsFullyFaithful` conta le trasformazioni naturali $\mathsf{y}(x) \Rightarrow \mathsf{y}(x')$ per tutti gli oggetti di tre categorie finite: la coppia parallela, i divisori di $12$ e $\mathsf{B}S_3$. Ogni conteggio è la cardinalità di $\operatorname{Hom}(x, x')$. Il test `TestCayley` verifica il punto 1 per $S_3$: ci sono sei trasformazioni, la trasformazione di $g$ è la moltiplicazione a sinistra per $g$, e $g \mapsto \lambda_g$ è un omomorfismo iniettivo $S_3 \to S_6$.

## Categorie grandi

La categoria di funtori $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ richiede che $\mathcal{C}$ sia piccola (@def:fnt-functor-category). Per una categoria grande come $\mathsf{Set}$ o $\mathsf{Grp}$, le trasformazioni naturali tra due prefasci possono formare una classe propria, quindi i prefasci non formano una categoria localmente piccola. Il lemma di Yoneda non ha bisogno di questa ipotesi. Confronta $\operatorname{Nat}(\operatorname{Hom}(-, X), F)$ con l'insieme $F(X)$ una coppia alla volta. Quindi il punto 1 del @thm:yon-lemma, il @cor:yon-hom e il @cor:yon-iso valgono per ogni categoria localmente piccola, ed è così che la sezione successiva le utilizza.

::: check chk:yon-embedding
1. Sia $\mathcal{C}$ la categoria $\mathsf{3}$ con l'ordine $0 < 1 < 2$. Scrivi il prefascio $\mathsf{y}(1)$ come tre insiemi e due applicazioni.
2. Sia $G = \mathbb{Z}/3$. Scrivi $\mathsf{y}(1)$ come applicazione di $G$ in sé stesso e verifica che commuta con ogni moltiplicazione a destra.
3. Sia $M$ un monoide. Usa il @thm:yon-embedding per $\mathsf{B}M$ per dimostrare che $M$ è isomorfo a un monoide di applicazioni $M \to M$ con composizione. Queste applicazioni devono essere biiezioni?
:::
