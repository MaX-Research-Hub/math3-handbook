---
title: Oggetti estremali nei grafi
source: content/D11-olympiad-combinatorics/04-extremal/02-xtr-graphs.md
source_hash: "0edf9d30"
translator: agent
reviewed_by: ""
---

Un grafo finito ha un numero finito di cammini, un numero finito di cicli e un numero finito di vertici. Esiste quindi un cammino più lungo, un vertice di grado massimo e anche un vertice di grado minimo. In un grafo finito il passo 2 del principio dell'estremo è gratis, e il lavoro sta nei passi 1 e 3. In questa sezione ogni grafo è un grafo semplice finito, come nel Capitolo 9 di D1, e $\delta(G)$ è il grado minimo di un vertice di $G$.

## Un cammino di lunghezza massima

Sia $P = v_0 v_1 \dots v_m$ un [[graph-path|cammino]] di lunghezza massima in un grafo $G$. Il suo primo vertice $v_0$ ha una proprietà che viene dalla scelta fatta.

::: lemma lem:xtr-end (L'estremo di un cammino di lunghezza massima)
Ogni vicino di $v_0$ appartiene al cammino $P$.
:::

::: proof
Sia $w$ un vicino di $v_0$ che non appartiene a $P$. Allora $w v_0 v_1 \dots v_m$ è un cammino con $m + 1$ archi, più lungo di $P$. Ciò contraddice la scelta di $P$.
:::

Il lemma trasforma una condizione sui gradi in un cammino lungo o in un ciclo lungo. Se ogni vertice ha grado almeno $d$, allora $v_0$ ha almeno $d$ vicini, tutti tra $v_1, \dots, v_m$. Quindi $m \ge d$, e $G$ ha un cammino con almeno $d$ archi. I vicini chiudono anche [[graph-cycle|cicli]], come mostra la @fig:xtr-longest-path.

::: figure fig:xtr-longest-path {fig=d11-xtr-longest-path}
Un grafo con sette vertici in cui ogni vertice ha grado almeno 3, disegnato lungo il suo cammino più lungo $v_0 v_1 \dots v_6$. I vicini di $v_0$ sono $v_1$, $v_2$ e $v_4$, tutti sul cammino. Il più lontano di essi, $v_4$, chiude il ciclo ombreggiato $v_0 v_1 v_2 v_3 v_4$, di lunghezza 5.
:::

::: proposition prop:xtr-long-cycle (Un ciclo lungo)
Sia $G$ un grafo con $\delta(G) = d \ge 2$. Allora $G$ ha un ciclo di lunghezza almeno $d + 1$.
:::

::: proof
Prendi un cammino di lunghezza massima $v_0 v_1 \dots v_m$. Per il @lem:xtr-end, gli almeno $d$ vicini di $v_0$ stanno tra $v_1, \dots, v_m$. Sia $v_j$ il vicino con l'indice più grande. Gli indici dei $d$ vicini sono $d$ numeri distinti da 1 a $j$, quindi $j \ge d$. I vertici $v_0, v_1, \dots, v_j$ con l'arco $v_j v_0$ formano un ciclo di lunghezza $j + 1 \ge d + 1$. È un ciclo perché $j \ge d \ge 2$, quindi ha almeno tre vertici.
:::

::: lean prop:xtr-long-cycle
:::

La stima è la migliore possibile. Nel grafo completo $K_{d+1}$ ogni vertice ha grado $d$, e nessun ciclo ha più di $d + 1$ vertici. Il caso $d = 2$ merita di essere enunciato: un grafo in cui ogni vertice ha grado almeno 2 ha un ciclo. La sua contronominale dà il fatto del Capitolo 11 di D1: un albero con almeno due vertici ha un vertice di grado 1. L'estremo di un cammino di lunghezza massima in un albero è un vertice di questo tipo.

La scelta «di lunghezza massima» è stata il passo 1, e ha fatto tutto il lavoro. Altre scelte non funzionano. Un ciclo di lunghezza massima è la prima idea naturale, ma non possiamo dirne niente finché non sappiamo che un ciclo esiste. Un cammino è una scelta più sicura, poiché ogni grafo con un arco ne ha uno.

## Un vertice di grado massimo

::: example ex:xtr-degree-one (Gradi uguali, nessun vicino comune)
Un grafo finito ha almeno un arco, e due vertici dello stesso grado non hanno mai un vicino comune. Dimostra che almeno un vertice ha grado 1.
:::

Sia $v$ un vertice di grado massimo, e sia $\Delta$ il suo grado. Poiché il grafo ha un arco, $\Delta \ge 1$. I $\Delta$ vicini di $v$ hanno $v$ come vicino comune, quindi per ipotesi i loro gradi sono tutti diversi. Ciascuno di questi gradi è almeno 1, poiché il vertice è adiacente a $v$, e al più $\Delta$, poiché $\Delta$ è il grado massimo. Quindi $\Delta$ numeri distinti appartengono all'insieme $\{1, 2, \dots, \Delta\}$, che ha esattamente $\Delta$ elementi. Riempiono l'insieme, e uno dei vicini ha grado 1.

La scelta di un vertice di grado massimo ha dato due cose insieme: molti vicini, e una stima dall'alto dei loro gradi. Un vertice di grado minimo non darebbe nessuna delle due cose.

## Come scegliere

Le tre dimostrazioni di questa sezione seguono uno stesso schema. Abbiamo bisogno di una struttura, come un ciclo o un vertice di grado 1. Prendi un oggetto che è massimo o minimo in un certo senso, come un cammino di lunghezza massima o un vertice di grado massimo. Se la struttura mancasse, potremmo costruire un oggetto migliore, e questo è impossibile. La parte difficile è indovinare l'oggetto giusto. Ecco alcuni tentativi che funzionano spesso nei grafi:

- un cammino di lunghezza massima, o un ciclo di lunghezza massima una volta che si sa che un ciclo esiste;
- un vertice di grado massimo o di grado minimo;
- una partizione dei vertici in due parti con il maggior numero di archi tra le parti;
- un insieme di vertici il più grande possibile, senza archi al suo interno.

Il terzo tentativo risolve il problema del parlamento del Capitolo 3, @exr:mono-parliament, in una riga. La partizione con il maggior numero di archi tra le camere ha la proprietà, poiché spostare un membro che ha due o più nemici nella stessa camera aumenterebbe il conteggio. È la dimostrazione con il monovariante letta al contrario.

::: check chk:xtr-graphs
1. Nella @fig:xtr-longest-path, quale ciclo chiude il vicino $v_2$ di $v_0$? Esiste un ciclo più lungo di 5 nel grafo?
2. Un grafo ha $\delta(G) = 1$. Dimostra che ha un cammino con almeno un arco, e dai un esempio senza cicli.
3. Disegna un grafo con almeno un arco in cui due vertici dello stesso grado non hanno mai un vicino comune.
:::
