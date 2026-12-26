---
title: Gruppi liberi e presentazioni
source: content/A3-groups/11-free-groups/index.md
source_hash: "8f838f73"
translator: agent
reviewed_by: ""
---

Prendi due lettere $a$ e $b$, e moltiplicale senza alcuna regola se non $a a^{-1} = a^{-1} a = e$ e $b b^{-1} = b^{-1} b = e$. I prodotti $ab$ e $ba$ sono diversi, $a^2 b$ e $b a^2$ sono diversi, e nessuna parola è uguale a $e$ a meno che non si riduca a nulla. Il grafo di Cayley di questo gruppo è un albero: da ogni elemento, quattro archi conducono a quattro elementi nuovi, e nessun cammino torna indietro senza ripercorrere i propri passi. La @fig:pres-opening disegna i primi cinque livelli dell'albero.

::: figure fig:pres-opening {fig=a3-pres-opening width=0.6}
Il grafo di Cayley del gruppo libero su $a$ e $b$. Gli archi orizzontali sono etichettati $a$, quelli verticali $b$, e la lunghezza dei passi si dimezza a ogni livello in modo che i rami non si incontrino. Ci sono $4 \cdot 3^{n-1}$ elementi alla distanza $n$ da $e$.
:::

Questo gruppo è il gruppo libero $F_2$. Ogni gruppo con due generatori è un suo quoziente, e si ottiene un gruppo particolare aggiungendo regole come $a^n = e$ o $ab = ba$. Un elenco di generatori e regole è una presentazione, ed è il modo più breve per scrivere la maggior parte dei gruppi. Questo capitolo costruisce i gruppi liberi, definisce le presentazioni e determina l'ordine di un gruppo presentato con il metodo di Todd e Coxeter. Dimostriamo che i sottogruppi di un gruppo libero sono liberi, e concludiamo con un limite: nessun algoritmo decide l'uguaglianza delle parole in ogni gruppo presentato.

## Obiettivi

Dopo questo capitolo saprai:

- ridurre una parola in lettere e loro inverse, e spiegare perché il risultato non dipende dall'ordine delle cancellazioni;
- descrivere il gruppo libero su un insieme tramite le sue parole ridotte e la sua proprietà universale;
- leggere una presentazione, dimostrare che un dato gruppo ha una data presentazione e trovare presentazioni di $D_n$, $\mathbb{Z}^2$ e $Q_8$;
- eseguire l'enumerazione delle classi laterali a mano su una presentazione piccola e con un programma su una più grande;
- trovare generatori liberi di un sottogruppo di indice finito in un gruppo libero a partire dal suo grafo di Schreier e calcolare il suo rango;
- esporre ciò che si sa sul problema della parola e leggere la presentazione del gruppo delle trecce a tre fili.

## Prerequisiti

Dal Capitolo 2 ti servono [[subgroup-generated|i sottogruppi generati]] e le parole nei generatori (@prop:cos-words), i [[cayley-graph|grafi di Cayley]] (@def:cos-cayley-graph) e il gruppo dei quaternioni (@def:cos-quaternion). Dal Capitolo 3 ti servono i [[normal-subgroup|sottogruppi normali]], i quozienti e le applicazioni da un quoziente (la @prop:hom-universal, il @thm:hom-first-isomorphism) e l'abelianizzazione (@prop:hom-abelianization). Dal Capitolo 4 ti servono le [[group-action|azioni]] e il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer). Dal Capitolo 8 ti servono i gruppi abeliani liberi e il loro rango (la @def:fab-free-abelian, il @thm:fab-rank-invariant).
