---
title: Il teorema di immersione
source: content/F6-category-theory/09-abelian-categories/07-abc-embedding.md
source_hash: "5f7e70aa"
translator: agent
reviewed_by: ""
---

Questa sezione enuncia il teorema di immersione di Freyd-Mitchell: ogni categoria abeliana piccola è una sottocategoria piena di una categoria di moduli, per mezzo di un funtore esatto. Grazie a questo teorema, gli inseguimenti di diagrammi della @sec:abc-chase dimostrano il lemma dei cinque e il lemma del serpente in ogni categoria abeliana. Una sezione di collegamento rimanda poi ad A6, dove questi lemmi e l'esattezza del tensore e di Hom tornano per i moduli.

## Il teorema

Le dimostrazioni della @sec:abc-chase usano gli elementi dei moduli. Una categoria abeliana $\mathcal{A}$ non ha elementi, ma può avere un funtore esatto nei moduli che non perde informazioni. Il teorema afferma che un tale funtore esiste quando gli oggetti di $\mathcal{A}$ formano un insieme.

::: theorem thm:abc-freyd-mitchell (Il teorema di immersione di Freyd-Mitchell)
Sia $\mathcal{A}$ una categoria abeliana piccola. Allora esistono un anello $R$ e un funtore esatto [[fully-faithful-functor|pienamente fedele]] $F \colon \mathcal{A} \to \mathsf{Mod}_R$.
:::

::: lean thm:abc-freyd-mitchell
:::

Enunciamo il teorema senza dimostrazione. Il **teorema di immersione di Freyd-Mitchell** richiede più strumenti di quelli di cui dispone questo capitolo. Una dimostrazione immerge $\mathcal{A}$ nell'opposta $\mathcal{D}^{\mathrm{op}}$ di una categoria abeliana $\mathcal{D}$ con somme infinite e con un oggetto iniettivo $E$ che rileva i morfismi non nulli. Allora $F$ è un funtore Hom $\operatorname{Hom}(G, -)$ su $\mathcal{D}^{\mathrm{op}}$, dove $G$ è un prodotto di copie di $E$ in $\mathcal{D}$, e $R$ deriva dall'anello degli endomorfismi di $G$. Tre casi mostrano ciò che il teorema afferma.

1. *Gruppi abeliani finiti.* L'inclusione dei gruppi abeliani finiti in $\mathsf{Ab} = \mathsf{Mod}_{\mathbb{Z}}$ è pienamente fedele ed esatta, poiché i nuclei e i conuclei di gruppi finiti sono finiti.
2. *Moduli finitamente generati.* Per un anello noetheriano $R$, un sottomodulo di un modulo finitamente generato è finitamente generato. Quindi i moduli finitamente generati formano una sottocategoria abeliana piena di $\mathsf{Mod}_R$, e l'inclusione è esatta.
3. *Rappresentazioni.* Per un gruppo $G$, i funtori $\mathsf{B}G \to \mathsf{Ab}$ sono i moduli sull'anello di gruppo $\mathbb{Z}[G]$, e $[\mathsf{B}G, \mathsf{Ab}]$ è equivalente a $\mathsf{Mod}_{\mathbb{Z}[G]}$. Un'equivalenza è pienamente fedele ed esatta. Qui la categoria non è piccola, ma la conclusione vale comunque.

## Che cosa ci dà il teorema

Un funtore esatto [[faithful-functor|fedele]] $F \colon \mathcal{A} \to \mathcal{B}$ tra categorie abeliane riflette gli oggetti nulli. Se $F(X) = 0$, allora $F(1_X) = 0 = F(0)$, quindi $1_X = 0$ e $X$ è un oggetto nullo. Riflette anche l'esattezza. Sia $F(A) \to F(B) \to F(C)$ esatta. Allora $F(g f) = F(g) F(f) = 0$, quindi $g f = 0$ per fedeltà. La mancata esattezza in $B$ è misurata dal conucleo $H$ dell'applicazione $\operatorname{im} f \to \ker g$. Un funtore esatto conserva nuclei, conuclei e immagini, quindi $F(H)$ è lo stesso oggetto per la successione $F(A) \to F(B) \to F(C)$. Questo oggetto è $0$, dunque $H = 0$, e $A \to B \to C$ è esatta. Allo stesso modo $F$ riflette monomorfismi ed epimorfismi.

Ora sia $\mathcal{A}$ una categoria abeliana qualsiasi, e si prenda un diagramma in $\mathcal{A}$ con un numero finito di oggetti e morfismi. L'@exr:abc-mitchell mostra che il diagramma sta in una sottocategoria piena piccola $\mathcal{A}_0$ che è abeliana e ha i nuclei, i conuclei e i biprodotti di $\mathcal{A}$. Applica il @thm:abc-freyd-mitchell a $\mathcal{A}_0$. Il diagramma va in un diagramma di moduli con le stesse righe esatte e gli stessi quadrati commutativi. Per il lemma dei cinque, l'inseguimento di diagrammi mostra che $F(a_3)$ è un isomorfismo, quindi $a_3$ è mono ed epi, e un isomorfismo. Per il lemma del serpente, l'applicazione di connessione $\delta$ dei moduli è un morfismo $F(\ker c) \to F(\operatorname{coker} a)$. Poiché $F$ è pieno, è $F(\delta)$ per un morfismo $\delta$ di $\mathcal{A}_0$, e la successione a sei termini è esatta in $\mathcal{A}$ perché $F$ riflette l'esattezza. Perciò:

1. Il @thm:abc-five e il @thm:abc-snake valgono in ogni categoria abeliana.
2. Il @lem:abc-three-by-three vale in ogni categoria abeliana.
3. Ogni enunciato su un diagramma finito che il teorema dimostra per i moduli, in termini di esattezza, quadrati commutativi, monomorfismi ed epimorfismi, vale in ogni categoria abeliana.

Il teorema non trasferisce enunciati su somme o prodotti infiniti. Una categoria di fasci è abeliana, ma i prodotti infiniti di fasci non sono necessariamente esatti, mentre i prodotti di moduli sono esatti. Gli assiomi AB3-AB5 di Grothendieck (@exr:abc-grothendieck) ordinano le categorie abeliane secondo proprietà di questo tipo.

## Moduli, tensori e algebra omologica {#sec:abc-link-a6 link=A6}

Questa sezione collega il capitolo ad A6, e il resto del libro non dipende da essa. A6 dimostra il [[five-lemma|lemma dei cinque]] (@thm:exsq-five) e il lemma dei cinque breve (@prop:exsq-short-five) per i moduli, e il [[snake-lemma|lemma del serpente]] (@thm:exsq-snake) con il suo omomorfismo di connessione. Questi sono i casi del @thm:abc-five e del @thm:abc-snake. A6 dimostra anche che il prodotto tensoriale di moduli è esatto a destra (@thm:tnsm-right-exact, nella @sec:tnsm-right-exact) e che Hom è esatto a sinistra (@thm:hadj-left-exact, nella @sec:hadj-left-exact). La @prop:abc-adjoint-exact deriva entrambi dall'aggiunzione tensore-Hom dei moduli.

Un modulo $P$ è proiettivo quando $\operatorname{Hom}(P, -)$ è esatto (@def:proj-projective), e un modulo $I$ è iniettivo quando $\operatorname{Hom}(-, I)$ è esatto (@def:injf-injective). Queste definizioni hanno senso in ogni categoria abeliana. A10 costruisce i funtori derivati di un funtore esatto a sinistra o esatto a destra a partire da risoluzioni proiettive e iniettive. I funtori derivati di $\operatorname{Hom}$ e $\otimes$ misurano quanto questi funtori si allontanano dall'esattezza.

::: check chk:abc-embedding
1. Perché un funtore esatto fedele manda un oggetto non nullo in un oggetto non nullo?
2. Il funtore $\mathsf{Ab} \to \mathsf{Ab}$, $A \mapsto A \oplus A$, è fedele ed esatto. È pieno?
3. Nella dimostrazione del lemma del serpente in $\mathcal{A}$, dove entra la pienezza di $F$?
:::
