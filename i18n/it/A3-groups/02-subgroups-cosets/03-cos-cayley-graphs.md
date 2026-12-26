---
title: Grafi di Cayley
source: content/A3-groups/02-subgroups-cosets/03-cos-cayley-graphs.md
source_hash: "1b471474"
translator: agent
reviewed_by: ""
---

Una tabella di Cayley elenca tutti i $n^2$ prodotti di un gruppo, e per $n = 24$ sono già 576 caselle. Un insieme di generatori dice di più con meno. Disegna un punto per ogni elemento e una freccia da $x$ a $xs$ per ogni generatore $s$. Il risultato è una mappa del gruppo: un cammino lungo le frecce a partire da $e$ compone una parola nei generatori, e termina nell'elemento che la parola nomina.

## La definizione

::: definition def:cos-cayley-graph (Grafo di Cayley)
Sia $G$ un gruppo e $S$ un sottoinsieme di $G$. Il **grafo di Cayley** di $G$ rispetto a $S$ ha un vertice per ogni elemento di $G$, e una freccia da $x$ a $xs$, etichettata $s$, per ogni $x$ in $G$ e ogni $s$ in $S$.
:::

Assegniamo a ogni generatore un proprio colore o stile di linea. Quando $s^2 = e$, la freccia da $x$ a $xs$ e la freccia da $xs$ di nuovo a $xs \cdot s = x$ vengono a coppie, e disegniamo la coppia come una singola linea senza punta. Un cammino da $x$ che segue le frecce etichettate $s_1, \dots, s_k$, e che può procedere all'indietro lungo una freccia etichettata $s_i$ per usare $s_i^{-1}$, termina in $x s_1^{\pm 1} \cdots s_k^{\pm 1}$. Quindi la @prop:cos-words dà il primo fatto su questi grafi.

::: proposition prop:cos-cayley-connected (Generatori e grafi connessi)
Il grafo di Cayley di $G$ rispetto a $S$ è connesso, ignorando le direzioni delle frecce, esattamente quando $S$ genera $G$.
:::

::: proof
I vertici collegati a $e$ da un cammino sono le parole in $S$, quindi formano $\langle S \rangle$ per la @prop:cos-words. Se $\langle S \rangle = G$, ogni vertice è collegato a $e$, e quindi due vertici qualsiasi sono collegati passando per $e$. Se il grafo è connesso, ogni elemento è collegato a $e$, quindi $\langle S \rangle = G$.
:::

Il grafo ha lo stesso aspetto da ogni vertice. Moltiplicare a sinistra per un elemento $g$ manda il vertice $x$ in $gx$ e la freccia da $x$ a $xs$ nella freccia da $gx$ a $gxs$, con la stessa etichetta. Quindi ogni $g$ trasforma l'intero grafo in sé stesso, mantenendo le etichette, e manda $e$ in $g$.

## Esempi

Il grafo di Cayley di $\mathbb{Z}/n$ per $S = \{1\}$ è un ciclo di $n$ frecce, $0 \to 1 \to \dots \to n - 1 \to 0$. Questo è l'orologio del Capitolo 1, e dà il nome ai gruppi ciclici.

Per $D_n$ con i generatori $r$ e $s$, poni $r^k$ su un $n$-gono interno e $r^k s$ su uno esterno allo stesso angolo. Le frecce per $r$ vanno da $r^k$ a $r^{k+1}$ sull'$n$-gono interno. Su quello esterno vanno all'indietro: $(r^k s) r = r^k (s r) = r^k r^{-1} s = r^{k-1} s$, per la relazione $sr = r^{-1}s$ della @prop:grp-dihedral-relations. Le linee per $s$ collegano $r^k$ a $r^k s$. La @fig:cos-cayley-dihedral mostra $D_6$.

::: figure fig:cos-cayley-dihedral {fig=a3-cos-cayley-dihedral width=0.55}
Il grafo di Cayley di $D_6$ per i generatori $r$ (frecce) e $s$ (tratteggiata). Le frecce procedono in senso antiorario sull'esagono interno delle rotazioni e in senso orario sull'esagono esterno delle riflessioni.
:::

Un gruppo ha molti insiemi generatori, e ciascuno dà il proprio grafo. La @fig:cos-cayley-s3 disegna $S_3$ due volte. Per $(1\ 2\ 3)$ e $(1\ 2)$ il grafo è quello di $D_3$, due triangoli con frecce in versi opposti. Per le due trasposizioni $(1\ 2)$ e $(2\ 3)$ è un esagono i cui lati si alternano tra i due generatori. Un cammino che compie un giro completo dell'esagono legge $(1\ 2)(2\ 3)(1\ 2)(2\ 3)(1\ 2)(2\ 3) = e$, una relazione tra i generatori.

::: figure fig:cos-cayley-s3 {fig=a3-cos-cayley-s3 width=0.95}
Due grafi di Cayley di $S_3$. A sinistra i generatori sono $(1\ 2\ 3)$ (frecce) e $(1\ 2)$ (tratteggiata). A destra sono $(1\ 2)$ (piena) e $(2\ 3)$ (tratteggiata). Un arco unisce $x$ al prodotto di $x$ per il generatore, scritto a destra.
:::

Il gruppo $\mathbb{Z}^2$ delle coppie di interi con l'addizione è generato da $(1, 0)$ e $(0, 1)$. Il suo grafo di Cayley è la griglia quadrata della @fig:cos-cayley-z2. Ogni quadratino della griglia si chiude, perché $x + (1, 0) + (0, 1) = x + (0, 1) + (1, 0)$. Nel grafo di $S_3$ a sinistra della @fig:cos-cayley-s3, il cammino «prima $(1\ 2\ 3)$, poi $(1\ 2)$» e il cammino nell'altro ordine terminano in vertici diversi: il gruppo non è abeliano.

::: figure fig:cos-cayley-z2 {fig=a3-cos-cayley-z2 width=0.85}
Una finestra del grafo di Cayley di $\mathbb{Z}^2$ per $(1, 0)$ (frecce verso destra) e $(0, 1)$ (frecce tratteggiate verso l'alto). I due cammini in grassetto da $(0, 0)$ usano gli stessi passi in ordini diversi e terminano nello stesso punto $(2, 1)$.
:::

## Il gruppo dei quaternioni

I quaternioni di Hamilton danno un gruppo di ordine 8 che non è $D_4$.

::: definition def:cos-quaternion (Gruppo dei quaternioni)
Il **gruppo dei quaternioni** $Q_8$ è l'insieme $\{1, -1, i, -i, j, -j, k, -k\}$ con il prodotto dato dalle regole
$$ i^2 = j^2 = k^2 = -1, \qquad ij = k, \quad jk = i, \quad ki = j, \qquad ji = -k, \quad kj = -i, \quad ik = -j , $$ {#eq:cos-quaternion-rules}
dove $1$ è l'elemento neutro, $-1$ commuta con ogni elemento, $(-1)^2 = 1$, e $-x$ significa $(-1)x$.
:::

Dalle regole non è chiaro che il prodotto sia associativo. Un modello risolve la questione. Prendi le matrici $2 \times 2$ a elementi complessi
$$ \mathbf{1} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad \mathbf{i} = \begin{bmatrix} i & 0 \\ 0 & -i \end{bmatrix}, \quad \mathbf{j} = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}, \quad \mathbf{k} = \begin{bmatrix} 0 & i \\ i & 0 \end{bmatrix} , $$
dove $i^2 = -1$ all'interno delle matrici. Un breve calcolo dà $\mathbf{i}^2 = \mathbf{j}^2 = \mathbf{k}^2 = -\mathbf{1}$, $\mathbf{i}\mathbf{j} = \mathbf{k}$, $\mathbf{j}\mathbf{k} = \mathbf{i}$ e $\mathbf{k}\mathbf{i} = \mathbf{j}$, e le altre regole seguono. Quindi le otto matrici $\pm\mathbf{1}$, $\pm\mathbf{i}$, $\pm\mathbf{j}$, $\pm\mathbf{k}$ si moltiplicano secondo l'@eq:cos-quaternion-rules. Sono chiuse per prodotto, e il prodotto di matrici è associativo. Quindi $Q_8$ è un gruppo, un sottogruppo delle matrici complesse $2 \times 2$ invertibili.

In $Q_8$ l'elemento $-1$ ha ordine 2, e i sei elementi $\pm i$, $\pm j$, $\pm k$ hanno ordine 4, poiché i loro quadrati sono $-1$. Quindi $Q_8$ ha un elemento di ordine 2, mentre $D_4$ ne ha cinque. Per la @prop:grp-isomorphism-invariants, $Q_8 \not\cong D_4$. Entrambi i gruppi hanno ordine 8 e nessuno dei due è abeliano, poiché $ij = k \neq -k = ji$. Il gruppo è generato da $i$ e $j$, poiché $k = ij$ e $-1 = i^2$.

## Calcolo di un sottogruppo generato

Il grafo di Cayley fornisce un algoritmo per $\langle S \rangle$ in un gruppo finito: parti da $e$ e segui le frecce finché compare qualcosa di nuovo. Questa è una ricerca in ampiezza nel grafo. Nel Capitolo 1 la chiusura moltiplicava a sinistra; il pacchetto `subgroups` moltiplica a destra, come fanno le frecce del grafo, e lavora con gli indici di una tabella di Cayley.

::: algorithm alg:cos-closure (Il sottogruppo generato da un insieme)
1. Metti $e$ in un elenco $L$ e segnalo come visto
2. per ogni elemento $x$ di $L$, in ordine
3. | per ogni generatore $g$ in $S$, poni $y = xg$
4. | | se $y$ non è stato visto, segnalo e aggiungilo in fondo a $L$
5. restituisci $L$
:::

```go file=examples/A3/subgroups/subgroups.go region=closure
seen := map[int]bool{0: true}
found := []int{0}
for next := 0; next < len(found); next++ {
    x := found[next]
    for _, g := range gens {
        y := t[x][g] // first g, then x
        if !seen[y] {
            seen[y] = true
            found = append(found, y)
        }
    }
}
```

Ogni elemento di $L$ è un prodotto di generatori, quindi $L \subseteq \langle S \rangle$. Ogni prodotto $g_1 \cdots g_k$ di generatori è raggiungibile da $g_1 \cdots g_{k-1}$ lungo una freccia, quindi per induzione su $k$ appartiene a $L$. Poiché il gruppo è finito, la @prop:cos-finite-subgroup mostra che questi prodotti formano $\langle S \rangle$. Il lavoro è una lettura nella tabella per ogni coppia formata da un elemento di $\langle S \rangle$ e un generatore.

::: check chk:cos-cayley-graphs
1. Disegna il grafo di Cayley di $\mathbb{Z}/6$ per $S = \{2, 3\}$. È connesso?
2. Nel grafo di $D_6$ della @fig:cos-cayley-dihedral, segui il cammino $r, r, s, r$ da $e$. Dove termina?
3. Calcola $ij$, $ji$ e $(ij)^2$ in $Q_8$.
:::
