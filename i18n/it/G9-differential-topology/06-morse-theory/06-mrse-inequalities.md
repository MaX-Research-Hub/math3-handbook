---
title: Conteggio
source: content/G9-differential-topology/06-morse-theory/06-mrse-inequalities.md
source_hash: "734a033e"
translator: agent
reviewed_by: ""
---

Ogni punto critico è una cella, e l'algebra lineare confronta le celle di un complesso con la sua omologia. Il risultato è una catena di disuguaglianze tra i numeri $c_\lambda$ di punti critici e i numeri di Betti.

## Le disuguaglianze

Fissa un campo $F$. In questa sezione $b_k = \dim_F H_k(M; F)$ è il $k$-esimo numero di Betti di $M$ su $F$, con l'omologia della @sec:coh-coefficients. Per $F = \mathbb{Q}$ è il solito [[betti-number|numero di Betti]].

::: theorem thm:mrse-inequalities (Disuguaglianze di Morse) {lean="none: Mathlib has no Morse functions"}
Siano $M$ e $f$ come nel @thm:mrse-cw, per esempio una funzione di Morse su una varietà chiusa $M$, e sia $c_k$ il numero dei suoi punti critici di indice $k$. Allora per ogni campo $F$ e ogni $k \geq 0$
$$ c_k \geq b_k , $$ {#eq:mrse-weak}
$$ c_k - c_{k-1} + c_{k-2} - \dots \pm c_0 \ \geq \ b_k - b_{k-1} + b_{k-2} - \dots \pm b_0 , $$ {#eq:mrse-strong}
$$ \chi(M) = \sum_\lambda (-1)^\lambda c_\lambda . $$ {#eq:mrse-euler}
Inoltre esistono interi $r_k \geq 0$ tali che
$$ \sum_k c_k t^k - \sum_k b_k t^k = (1 + t) \sum_k r_k t^k . $$ {#eq:mrse-polynomial}
:::

Queste sono le **disuguaglianze di Morse**, quelle *deboli* @eq:mrse-weak e quelle *forti* @eq:mrse-strong.

::: proof
Sia $K$ il complesso CW finito del @thm:mrse-cw, e sia $C_k$ il suo gruppo cellulare con coefficienti in $F$. Quindi $\dim C_k = c_k$, e per il @thm:cell-cellular-singular e il @thm:coh-uct-homology il complesso $C$ ha omologia $H_k(K; F) \cong H_k(M; F)$. Sia $r_k$ il rango di $\partial_{k+1} \colon C_{k+1} \to C_k$, con $r_{-1} = 0$. Il nucleo di $\partial_k$ ha dimensione $c_k - r_{k-1}$, quindi
$$ b_k = c_k - r_{k-1} - r_k . $$
Questo dà l'@eq:mrse-weak. Moltiplica per $t^k$ e somma tutte queste equazioni per ottenere l'@eq:mrse-polynomial. Nella somma alternata di $c_i - b_i = r_i + r_{i-1}$ per $i \leq k$ tutti i termini si cancellano tranne $r_k$, quindi la differenza tra i due membri dell'@eq:mrse-strong è $r_k \geq 0$. Per $t = -1$ l'@eq:mrse-polynomial dice che $\sum (-1)^k c_k = \sum (-1)^k b_k$. Il primo membro è la caratteristica di Eulero di $K$, calcolata dalle sue celle, ed è $\chi(M)$ per il @thm:cell-euler-invariance.
:::

Per una varietà chiusa l'@eq:mrse-euler segue anche dal Capitolo 4. Sia $\xi$ un campo di tipo gradiente. Ha uno zero in ogni punto critico, e lì è $(-\mathbf{x}, \mathbf{y})$ con determinante $(-1)^\lambda$. Per il @lem:oint-index-diffeo questo è l'indice dello zero, e il @thm:oint-poincare-hopf somma questi indici a $\chi(M)$.

Le disuguaglianze forti dicono di più di quelle deboli insieme alla formula per $\chi$. Una funzione di Morse su $S^3$ potrebbe avere i numeri $2, 0, 0, 2$? Le disuguaglianze deboli sono soddisfatte, e la somma alternata è $\chi(S^3) = 0$. Ma per $k = 1$ la disuguaglianza forte richiede $0 - 2 \geq 0 - 1$, il che è falso. Il motivo si vede: due minimi su una varietà connessa richiedono un punto di indice $1$ che colleghi le loro due valli.

::: example ex:mrse-dent (Una sfera con una depressione)
Una funzione di Morse su $S^2$ con un minimo, due massimi e una sella ha i numeri $1, 1, 2$. La differenza rispetto ai numeri di Betti è $(1 + t + 2t^2) - (1 + t^2) = (1 + t)\, t$. Quindi $r_1 = 1$: il bordo di un massimo colpisce la cella della sella, e insieme non sono necessari. Il Capitolo 7 mostra come una coppia di questo tipo possa essere rimossa.
:::

Possiamo usare le disuguaglianze in tutte e due le direzioni. Una funzione con pochi punti critici limita dall'alto l'omologia. L'omologia nota limita dal basso il numero di punti critici di tutte le funzioni di Morse: ce ne sono almeno $\sum_k b_k$, per ogni campo. Sul toro ce ne sono almeno quattro.

## Funzioni perfette

::: definition def:mrse-perfect (Funzione di Morse perfetta) {lean="none: Mathlib has no Morse functions"}
Una funzione di Morse come nel @thm:mrse-cw è una **funzione di Morse perfetta** sul campo $F$ se $c_k = \dim_F H_k(M; F)$ per ogni $k$.
:::

Per la dimostrazione precedente questo significa che tutti i morfismi di bordo su $F$ sono $0$. C'è un caso in cui questo non richiede alcun calcolo.

::: corollary cor:mrse-lacunary (Il principio delle lacune) {lean="none: Mathlib has no Morse functions"}
Siano $M$ e $f$ come nel @thm:mrse-cw, e supponi che non ci siano due punti critici con indici che differiscono di esattamente $1$. Allora $H_k(M; \mathbb{Z})$ è libero di rango $c_k$ per ogni $k$, e $f$ è perfetta su ogni campo.
:::

::: proof
Nel complesso cellulare di $K$, su $\mathbb{Z}$ o su $F$, ogni applicazione $\partial_k$ ha come dominio $0$ o come codominio $0$. Quindi tutte le applicazioni sono $0$, e l'omologia è il complesso stesso.
:::

Per esempio, tutti gli indici possono essere pari, come negli spazi proiettivi della sezione successiva. Il toro ha funzioni perfette su ogni campo, con i numeri $1, 2, 1$, ma lì il corollario non dice niente.

Non ogni varietà chiusa ammette una funzione perfetta. Una funzione che fosse perfetta su $\mathbb{Q}$ su una $3$-varietà con omologia razionale di $S^3$ avrebbe due punti critici, e per il @thm:mrse-reeb la varietà sarebbe omeomorfa a $S^3$. La varietà $\mathbb{R}P^3$ ha questa omologia razionale, poiché $H_k(\mathbb{R}P^3)$ per $0 \leq k \leq 3$ è $\mathbb{Z}$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}$. Ma il suo gruppo fondamentale non è banale.

## Conteggio delle linee di flusso

I numeri $r_k$ dipendono dalle applicazioni di bordo, e il @thm:mrse-cw non dice quali siano. Si possono ricavare dal flusso. Enunciamo il risultato senza dimostrazione.

Sia $M$ chiusa, e prolunga i dischi discendenti e ascendenti lungo il flusso il più possibile. Chiamiamo un campo di tipo gradiente un *campo di Morse-Smale* se ogni disco discendente prolungato è trasversale a ogni disco ascendente prolungato. Una piccola perturbazione di qualsiasi campo di tipo gradiente dà un tale campo. Se l'indice di $p$ è di uno più dell'indice di $q$, ci sono solo un numero finito di linee di flusso da $q$ a $p$. Sia $n(p, q) \in \mathbb{Z}/2$ il loro numero modulo $2$. Sia $C_k$ lo spazio vettoriale su $\mathbb{Z}/2$ la cui base è l'insieme dei punti critici di indice $k$. Allora
$$ \partial p = \sum_{q} n(p, q) \, q , \qquad p \text{ di indice } k, \ q \text{ di indice } k - 1 , $$ {#eq:mrse-flow-complex}
definisce un complesso di catene, e la sua omologia è $H_k(M; \mathbb{Z}/2)$ [@nicolaescu2011]. Con orientazioni dei dischi discendenti, ogni linea di flusso riceve un segno, e i conti con i segni danno $H_k(M; \mathbb{Z})$.

La Sezione 7.5 dimostra una versione di questo risultato. Lì i dischi vengono ingrossati, e il numero delle linee di flusso diventa il numero di intersezione di due sfere in un livello.

::: check chk:mrse-inequalities
1. Una funzione di Morse su una $4$-varietà chiusa ha i numeri $1, 0, 3, 0, 1$. Trova $H_k(M; \mathbb{Z})$ per ogni $k$ e $\chi(M)$.
2. Una funzione di Morse sul toro può avere esattamente tre punti critici? Può averne esattamente cinque?
3. Una $n$-varietà chiusa e connessa con $n \geq 2$ ammette una funzione di Morse con due minimi. Qual è il numero minimo di punti critici di indice $1$?
4. Una funzione di Morse su una varietà chiusa non ha alcun punto critico di indice $k$. Che cosa si deduce su $H_k(M; F)$?
:::
