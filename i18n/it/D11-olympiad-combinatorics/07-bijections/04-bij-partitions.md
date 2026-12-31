---
title: Partizioni
source: content/D11-olympiad-combinatorics/07-bijections/04-bij-partitions.md
source_hash: "284b57bd"
translator: agent
reviewed_by: ""
---

Una [[integer-partition|partizione di un intero]] di $n$ è un elenco di interi positivi $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_r$ con somma $n$ (@def:integer-partition). Il suo diagramma di Ferrers ha una riga di $\lambda_i$ caselle per ogni parte, allineate a sinistra, con la riga più lunga in cima (@fig:gf-ferrers). Molte identità tra partizioni hanno dimostrazioni brevi con le funzioni generatrici, ma queste non dicono niente su quale partizione va in quale. Una biiezione sui diagrammi dà l'informazione che manca. D1 ha già due applicazioni di questo tipo: la [[conjugate-partition|partizione coniugata]], che legge il diagramma per colonne (@thm:conjugate-partition), e l'applicazione di Glaisher dalle parti dispari alle parti distinte (@thm:odd-equals-distinct). Questa sezione estende la seconda applicazione e poi dimostra il teorema pentagonale di Eulero con un'involuzione.

## Il teorema di Glaisher

Sia $k \ge 2$. Ogni intero positivo $q$ si scrive in modo unico come $q = p \cdot k^j$, con $j \ge 0$ e $k$ non divide $p$: dividi $q$ per $k$ finché si può. Ogni $m \ge 0$ ha una sola scrittura in base $k$, $m = d_0 + d_1 k + d_2 k^2 + \dots$, con cifre $0 \le d_j < k$. L'applicazione si regge su questi due fatti.

::: theorem thm:bij-glaisher (Teorema di Glaisher)
Siano $k \ge 2$ e $n \ge 0$. Le partizioni di $n$ in cui nessuna parte è divisibile per $k$ sono tante quante le partizioni di $n$ in cui nessuna parte compare $k$ volte o più [@glaisher1883].
:::

::: proof
Sia $\lambda$ una partizione di $n$ in cui nessuna parte è divisibile per $k$. Sia $p$ una parte che compare $m$ volte e scrivi $m = d_0 + d_1 k + d_2 k^2 + \dots$ in base $k$. Sostituisci le $m$ parti uguali a $p$ con $d_j$ parti uguali a $p k^j$, per ogni $j$. La somma non cambia, poiché $m p = \sum_j d_j \, p k^j$. Fai lo stesso per ogni valore $p$ delle parti e chiama il risultato $g(\lambda)$.

Una parte $q$ di $g(\lambda)$ ha la forma $p k^j$ con $k \nmid p$, e questa forma è unica. Quindi tutte le parti $q$ provengono da un unico valore $p$ e da un unico esponente $j$, e $q$ compare esattamente $d_j < k$ volte. Quindi $g(\lambda)$ è una partizione del secondo tipo.

Per l'inversa, sia $\mu$ una partizione di $n$ in cui ogni parte compare meno di $k$ volte. Scrivi ogni parte $q$ come $p k^j$ con $k \nmid p$ e sostituisci le $d$ copie di $q$ con $d k^j$ copie di $p$. Il risultato non ha parti divisibili per $k$. La parte $p$ ora compare $\sum_j d_j k^j$ volte, dove $d_j < k$ è il numero di volte che $p k^j$ compare in $\mu$. Per l'unicità della scrittura in base $k$, le cifre di questo numero sono le $d_j$, quindi $g$ manda il risultato in $\mu$. Allo stesso modo l'inversa di $g(\lambda)$ è $\lambda$.
:::

::: lean thm:bij-glaisher
:::

Per $k = 2$ il teorema mette in corrispondenza le parti dispari con le parti distinte, come in D1. La @fig:bij-glaisher mostra l'applicazione su una partizione di 20.

::: figure fig:bij-glaisher {fig=d11-bij-glaisher}
L'applicazione di Glaisher per $k = 2$. Primo riquadro: la partizione $5 + 3 + 3 + 3 + 1 + 1 + 1 + 1 + 1 + 1$ di 20 in parti dispari. Secondo riquadro: la sua immagine $6 + 5 + 4 + 3 + 2$ in parti distinte. La parte 3 compare $3 = 1 + 2$ volte e dà le parti 3 e 6. La parte 1 compare $6 = 2 + 4$ volte e dà le parti 2 e 4. Le linee spesse all'interno di una riga mostrano le parti che sono state unite.
:::

::: example ex:bij-glaisher-three (Il caso $k = 3$)
Prendi la partizione $5 + 2 + 2 + 2 + 2 + 1 + 1 + 1$ di 16, in cui nessuna parte è divisibile per 3. La parte 5 compare una volta. La parte 2 compare $4 = 1 + 1 \cdot 3$ volte, quindi dà una parte 2 e una parte 6. La parte 1 compare $3 = 0 + 1 \cdot 3$ volte, quindi dà una parte 3. L'immagine è $6 + 5 + 3 + 2$, una partizione di 16 in cui nessuna parte compare tre volte. L'inversa scompone 6 in due parti 2 e 3 in tre parti 1, e restituisce la prima partizione.
:::

## Il teorema pentagonale di Eulero

Sviluppa il prodotto $(1 - x)(1 - x^2)(1 - x^3) \cdots$. Ogni termine dello sviluppo sceglie un insieme finito di esponenti distinti, cioè una partizione $\lambda$ in parti distinte, e contribuisce con $(-1)^{r} x^{n}$, dove $r$ è il numero delle parti e $n$ la loro somma. Quindi il coefficiente di $x^n$ è $e(n) - o(n)$, dove $e(n)$ e $o(n)$ contano le partizioni di $n$ in un numero pari e dispari di parti distinte. Per $n = 7$ le partizioni in parti distinte sono $7$, $6 + 1$, $5 + 2$, $4 + 3$ e $4 + 2 + 1$, quindi $e(7) = 3$ e $o(7) = 2$. Eulero scoprì che la maggior parte di queste differenze è 0. D1 ha lasciato la dimostrazione come esercizio (@exr:gf-pentagonal); qui la vediamo per esteso, come esempio del @lem:bij-involution.

Per una partizione $\lambda$ in parti distinte con $r \ge 1$ parti, sia $b$ la sua parte più piccola, cioè l'ultima riga del diagramma. Sia $s$ il più grande numero tale che le prime $s$ righe abbiano lunghezze $\lambda_1, \lambda_1 - 1, \dots, \lambda_1 - s + 1$. Le ultime caselle di queste righe formano una diagonale. La mossa di Franklin è la seguente [@franklin1881]:

- se $b \le s$, togli l'ultima riga e aggiungi una casella a ciascuna delle prime $b$ righe;
- se $b > s$, togli l'ultima casella di ciascuna delle prime $s$ righe e aggiungile come nuova ultima riga di $s$ caselle.

La @fig:bij-franklin mostra la mossa sulla partizione $8 + 7 + 6 + 3 + 2$, dove $b = 2 \le 3 = s$.

::: figure fig:bij-franklin {fig=d11-bij-franklin}
La mossa di Franklin. Primo riquadro: la partizione $8 + 7 + 6 + 3 + 2$, con la base di $b = 2$ caselle in grigio e la pendenza di $s = 3$ caselle contornata. Secondo riquadro: la base spostata sulle prime due righe dà $9 + 8 + 6 + 3$, con $b = 3$ e $s = 2$. La sua pendenza è formata dalle due caselle in grigio, e la mossa su questa partizione le riporta in basso.
:::

La mossa non funziona in due casi, entrambi con la pendenza che attraversa tutte le $r$ righe. Se $s = r$ e $b = s$, l'ultima riga fa parte della pendenza e, dopo averla tolta, restano solo $s - 1$ righe a ricevere le sue caselle. Se $s = r$ e $b = s + 1$, togliendo la pendenza l'ultima riga si accorcia a $s$ caselle, la lunghezza della nuova riga, e le parti non sono più distinte. Queste partizioni eccezionali sono $(2s - 1) + (2s - 2) + \dots + s$, con somma $s(3s - 1)/2$, e $2s + (2s - 1) + \dots + (s + 1)$, con somma $s(3s + 1)/2$. Entrambe hanno $s$ parti. I numeri $s(3s \mp 1)/2$ sono i numeri pentagonali $1, 2, 5, 7, 12, 15, 22, 26, \dots$, e sono tutti diversi tra loro.

::: theorem thm:bij-pentagonal (Teorema pentagonale di Eulero)
Sia $n \ge 1$. Se $n = j(3j - 1)/2$ oppure $n = j(3j + 1)/2$ per un intero $j \ge 1$, allora $e(n) - o(n) = (-1)^j$. Per tutti gli altri $n$, $e(n) = o(n)$.
:::

::: proof
Sia $X$ l'insieme delle partizioni di $n$ in parti distinte, con segno $(-1)^r$. Sia $\varphi$ la mossa di Franklin sulle partizioni non eccezionali e l'identità su quelle eccezionali. Verifichiamo che $\varphi$ è un'involuzione che inverte il segno fuori dai suoi punti fissi. Allora il @lem:bij-involution dà $e(n) - o(n)$ come somma dei segni delle partizioni eccezionali di $n$. Ce n'è al più una, ed esiste esattamente quando $n = j(3j \mp 1)/2$, con $j$ parti.

Supponi prima $b \le s$ e che non sia $b = s = r$. Allora $b \le r - 1$, quindi le prime $b$ righe ci sono ancora dopo che l'ultima riga è stata tolta. Appartengono alla pendenza e, con una casella in più ciascuna, hanno ancora lunghezze consecutive. La riga $b + 1$ era di almeno una casella più corta della riga $b$, e ora è di almeno due caselle più corta. Quindi la nuova pendenza è esattamente $b$. La nuova base è una parte che era più grande di $b$ e non si è accorciata, quindi è più grande della nuova pendenza. Le parti sono ancora distinte. Se il risultato fosse eccezionale, la sua pendenza $b$ attraverserebbe tutte le sue $r - 1$ righe e la sua base sarebbe $b + 1$ o meno. Ma allora tutte le righe sono cresciute e la nuova base è almeno $(b + 1) + 1$. Quindi il risultato non è eccezionale, rientra nel secondo caso, e lì la mossa toglie le $b$ caselle che abbiamo aggiunto e riporta in basso l'ultima riga. Il numero delle parti è diminuito di uno.

Ora supponi $b > s$, e che non sia $b = s + 1$ con $s = r$. Le prime $s$ righe perdono una casella ciascuna e mantengono lunghezze consecutive. Se la pendenza non raggiunge l'ultima riga, quest'ultima mantiene le sue $b > s$ caselle. Se la raggiunge, allora $b \ge s + 2$ e l'ultima riga mantiene $b - 1 > s$ caselle. La riga $s + 1$, se non è la nuova riga, era di almeno due caselle più corta della riga $s$, quindi resta più corta. Quindi le parti sono distinte, la nuova base è $s$ e la nuova pendenza è almeno $s$. Il risultato ha $r + 1 > s$ righe, quindi non è eccezionale con base uguale alla sua pendenza. Rientra quindi nel primo caso, e lì la mossa riporta la nuova riga di $s$ caselle nelle prime $s$ righe. Il numero delle parti è aumentato di uno.

In entrambi i casi il numero delle parti cambia di uno, quindi il segno si inverte, e applicata due volte la mossa restituisce la partizione.
:::

Per $n = 7 = 2 \cdot 7/2$ abbiamo $j = 2$, e la partizione eccezionale è $4 + 3$. Il teorema dice $e(7) - o(7) = (-1)^2 = 1$, come abbiamo contato. Le altre quattro partizioni si accoppiano a due a due: $7$ con $6 + 1$, e $5 + 2$ con $4 + 2 + 1$. Per l'osservazione sul prodotto, il teorema è l'identità di D1
$$ \prod_{i \ge 1} (1 - x^i) = 1 + \sum_{j \ge 1} (-1)^j \bigl( x^{j(3j-1)/2} + x^{j(3j+1)/2} \bigr) = 1 - x - x^2 + x^5 + x^7 - x^{12} - x^{15} + \dots . $$

::: check chk:bij-partitions
1. Usa l'applicazione del @thm:bij-glaisher con $k = 3$ a $4 + 4 + 4 + 4 + 1 + 1$ e verifica l'immagine.
2. Trova la base, la pendenza e l'immagine secondo la mossa di Franklin di $6 + 4 + 3$.
3. Quale partizione di 12 in parti distinte è eccezionale, e qual è il suo segno?
:::
