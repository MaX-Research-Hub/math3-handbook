---
title: Ultrafiltri in generale
source: content/F2-logic/02-boolean-algebras-sat/06-bool-zorn.md
source_hash: "fd3a7fa6"
translator: agent
reviewed_by: ""
---

## Il lemma sugli ultrafiltri tramite il lemma di Zorn {#sec:bool-zorn-link link=A2}

Questa sezione collega il capitolo al [[zorns-lemma|lemma di Zorn]] di A2 (@thm:fld-zorn), e il resto del libro non ne dipende, tranne per un uso nel Capitolo 8. Esso elimina la condizione «numerabile» dal @lem:bool-ultrafilter-exists, e quindi dal teorema di Stone.

::: theorem thm:bool-ultrafilter-lemma (Lemma sugli ultrafiltri)
Sia $B$ un'algebra di Boole. Ogni filtro proprio $F$ di $B$ è contenuto in un ultrafiltro.
:::

::: proof
Sia $P$ l'insieme dei filtri propri di $B$ che contengono $F$, ordinato da $\subseteq$. Non è vuoto, poiché $F \in P$. Sia $C$ una catena non vuota in $P$ e $G$ l'unione dei suoi elementi. Due elementi di $G$ appartengono a elementi $G_1$ e $G_2$ di $C$, e uno dei due contiene l'altro, poiché $C$ è una catena. Quindi entrambi gli elementi appartengono a un filtro proprio di $C$, e le condizioni di un filtro valgono per $G$. Inoltre $0 \notin G$. Quindi $G \in P$, e $G$ è un maggiorante di $C$. Per il lemma di Zorn $P$ ha un elemento massimale $U$. Un filtro proprio $U_1 \supseteq U$ contiene anch'esso $F$, quindi appartiene a $P$, e per massimalità $U_1 = U$. Quindi $U$ è un ultrafiltro.
:::

::: lean thm:bool-ultrafilter-lemma
:::

Con il @thm:bool-stone, ogni algebra di Boole è isomorfa a un'algebra di insiemi. La dimostrazione del @lem:bool-ultrafilter-exists richiedeva un elenco di decisioni; il lemma di Zorn sostituisce l'elenco, ma non fornisce un metodo per trovare $U$.

Applica il lemma al filtro dei sottoinsiemi cofiniti di un insieme infinito $I$ in $\mathcal{P}(I)$: fornisce un ultrafiltro $U$ che contiene ogni insieme cofinito. Nessun insieme finito appartiene a $U$, poiché il suo complementare sì. Quindi $U$ non è il filtro principale $\{A : i \in A\}$ di un punto $i$: è un ultrafiltro non principale. La dimostrazione non fornisce una descrizione di un tale ultrafiltro di $\mathcal{P}(\mathbb{N})$, ma essi esistono, e il Capitolo 8 costruisce ultraprodotti con essi.
