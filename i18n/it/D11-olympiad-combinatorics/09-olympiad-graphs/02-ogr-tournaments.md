---
title: Tornei e re
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/02-ogr-tournaments.md
source_hash: "5cc9e595"
translator: agent
reviewed_by: ""
---

In un torneo all'italiana due giocatori qualsiasi si incontrano una volta e uno di loro vince. Disegna i giocatori come punti e per ogni partita disegna una freccia dal vincitore allo sconfitto. Il risultato è un torneo: un insieme di giocatori con esattamente una freccia tra due giocatori qualsiasi. Scrivi $u \to v$ quando $u$ batte $v$. Il punteggio $s(v)$ di un giocatore $v$ è il numero di giocatori che $v$ batte. Ogni partita assegna una vittoria, quindi la somma dei punteggi di un torneo con $n$ giocatori è $\binom{n}{2}$.

In una freccia l'ordine dei giocatori conta, quindi un torneo non è un grafo nel senso di D1. Ma le stesse idee funzionano. In questa sezione un cammino in un torneo è un elenco $v_1, v_2, \dots, v_k$ di giocatori distinti con $v_1 \to v_2 \to \dots \to v_k$. Il cammino segue le frecce. Un cammino che contiene ogni giocatore è una classifica: ogni giocatore batte il successivo.

## Ogni torneo ha una classifica

Se $u \to v$, $v \to w$ e $w \to u$, i tre giocatori formano un ciclo e nessun ordine fra loro è coerente con tutte e tre le partite. Un torneo senza cicli di questo tipo è **transitivo**. In un torneo transitivo i giocatori possono essere elencati in modo che ogni giocatore batta tutti quelli successivi (@exr:ogr-transitive). In un torneo generale non possiamo pretendere tanto. Possiamo però chiedere un elenco in cui ogni giocatore batta il successivo.

::: theorem thm:ogr-redei (Rédei)
Ogni torneo ha un cammino attraverso tutti i suoi giocatori.
:::

::: proof
Usiamo l'induzione sul numero $n$ di giocatori. Un torneo con un solo giocatore è un cammino. Sia $n \ge 2$ e scegli un giocatore $v$. Per ipotesi induttiva gli altri $n - 1$ giocatori si trovano su un cammino $p_1 \to p_2 \to \dots \to p_{n-1}$. Inserisci $v$ in questo cammino.

Se $v \to p_1$, allora $v, p_1, \dots, p_{n-1}$ è un cammino. Se $p_{n-1} \to v$, allora $p_1, \dots, p_{n-1}, v$ è un cammino. Nel caso rimanente $p_1 \to v$ e $v \to p_{n-1}$. Sia $i$ l'indice più grande con $p_i \to v$. Allora $i < n - 1$, e $v$ batte $p_{i+1}$ per la scelta di $i$. Quindi $p_1, \dots, p_i, v, p_{i+1}, \dots, p_{n-1}$ è un cammino attraverso tutti gli $n$ giocatori.
:::

::: lean thm:ogr-redei
:::

La dimostrazione usa un solo punto in cui le frecce cambiano direzione: un giocatore $p_i$ che batte $v$, seguito da un giocatore $p_{i+1}$ che perde contro $v$. Qualsiasi punto di questo tipo va bene, e la @fig:ogr-insert ne trova uno per bisezione.

::: figure fig:ogr-insert {fig=d11-ogr-insert}
Primo riquadro: un cammino $p_0 \to \dots \to p_5$ e un nuovo giocatore $v$. La ricerca mantiene due indici, un giocatore che batte $v$ e uno successivo che perde contro $v$, e guarda il giocatore a metà fra i due. Le frecce in colore sono le partite che essa esamina. Secondo riquadro: $v$ viene inserito fra $p_1$, che lo batte, e $p_2$, che batte.
:::

La ricerca comincia con $p_1 \to v$ all'inizio e $v \to p_k$ alla fine del cammino. Poi esamina il giocatore nel mezzo. Se quel giocatore batte $v$, diventa il nuovo inizio; se perde contro $v$, diventa la nuova fine. Quando l'inizio e la fine sono adiacenti nel cammino, $v$ viene inserito fra loro. Ciò richiede circa $\log_2 k$ domande per un cammino di $k$ giocatori, invece di $k$ domande, che possono servire senza la bisezione.

::: algorithm alg:ogr-insertion (Una classifica per inserimento)
1. Comincia con il cammino vuoto
2. Prendi il prossimo giocatore $v$. Se il cammino è vuoto oppure $v$ batte il suo primo giocatore, inserisci $v$ all'inizio
3. Altrimenti, se l'ultimo giocatore del cammino batte $v$, inserisci $v$ alla fine
4. Altrimenti poni $lo$ alla prima e $hi$ all'ultima posizione. Finché $hi - lo > 1$, sia $mid$ il punto intermedio; se il giocatore in $mid$ batte $v$ poni $lo = mid$, altrimenti poni $hi = mid$. Inserisci $v$ davanti al giocatore in $hi$
5. Se c'è un giocatore rimasto, torna al passo 2; altrimenti restituisci il cammino
:::

Il programma examples/D11/tournament conserva le partite in una tabella, dove `Beats[u][v]` è vero quando $u$ batte $v$. La parte del ciclo che inserisce un giocatore nel cammino è la seguente.

```go file=examples/D11/tournament/tournament.go region=insert
k := len(p)
switch {
case k == 0 || t.Beats[v][p[0]]:
    p = append([]int{v}, p...)
case t.Beats[p[k-1]][v]:
    p = append(p, v)
default:
    lo, hi := 0, k-1 // p[lo] beats v, and v beats p[hi]
    for hi-lo > 1 {
        mid := (lo + hi) / 2
        if t.Beats[p[mid]][v] {
            lo = mid
        } else {
            hi = mid
        }
    }
    p = append(p[:hi], append([]int{v}, p[hi:]...)...)
}
```

Il ciclo mantiene vero il commento: il giocatore in `lo` batte $v$, e $v$ batte il giocatore in `hi`. Quindi la ricerca termina in un punto dove le frecce cambiano direzione. L'intera classifica usa al massimo circa $n \log_2 n$ partite, lo stesso ordine di un buon metodo di ordinamento. I test del programma verificano il cammino su 2000 tornei casuali.

L. Rédei dimostrò il @thm:ogr-redei nel 1934, e dimostrò anche di più [@redei1934]: il numero di cammini attraverso tutti i giocatori è sempre dispari. I test verificano ciò per ogni torneo con al massimo cinque giocatori. La dimostrazione è più difficile e non la riportiamo. Nel torneo iniziale della @fig:ogr-opening il cammino $4, 0, 1, 2, 3, 5$ è uno dei tanti, e il loro numero è dispari.

## Re

Una classifica non indica il giocatore migliore: in un ciclo $u \to v \to w \to u$, ciascuno dei tre giocatori è in testa a una classifica. Un'affermazione più debole guarda due passi. Un giocatore $x$ è un **re** se per ogni altro giocatore $y$ si ha $x \to y$, oppure $x \to z \to y$ per qualche giocatore $z$. Quindi un re batte ogni altro giocatore direttamente o attraverso un intermediario.

::: proposition prop:ogr-king (Landau)
In ogni torneo, un giocatore con il punteggio massimo è un re.
:::

::: proof
Sia $x$ un giocatore con il punteggio massimo e supponi che qualche giocatore $w$ non sia raggiungibile da $x$ in al massimo due passi. Allora $w \to x$, perché altrimenti $x \to w$. Sia $z$ un giocatore che $x$ batte. Se $z \to w$, allora $x \to z \to w$, cioè $x$ raggiunge $w$ in due passi, e questo è escluso. Quindi $w \to z$ per ciascuno dei $s(x)$ giocatori $z$ che $x$ batte. Insieme a $w \to x$, questo dà $s(w) \ge s(x) + 1$. Questo contraddice la scelta di $x$.
:::

H. G. Landau trovò questo fatto nel 1953, in uno studio su quali animali dominano quali in un gruppo [@landau1953]. La dimostrazione è il [[extremal-principle|principio dell'estremo]] del Capitolo 4 al lavoro: scegli il giocatore con il punteggio massimo, e un controesempio darebbe un punteggio maggiore. La @fig:ogr-king mostra un re e la dimostrazione.

::: figure fig:ogr-king {fig=d11-ogr-king}
Primo riquadro: il torneo della @fig:ogr-opening. Il giocatore 0 ha il punteggio massimo, 3, e batte i giocatori 1, 2 e 3 (frecce in colore). Raggiunge il giocatore 4 attraverso il giocatore 2 e il giocatore 5 attraverso il giocatore 3 (frecce spesse). Secondo riquadro: la dimostrazione. Se un giocatore $w$ battesse $x$ e ogni giocatore battuto da $x$, il punteggio di $w$ supererebbe quello di $x$.
:::

Un torneo può avere più re, e nella @fig:ogr-opening ogni giocatore con punteggio 3 è un re. Se nessun giocatore batte tutti gli altri, allora ci sono almeno tre re (@exr:ogr-king-source). Una ricerca su tutti i piccoli tornei mostra che il numero di re non è mai esattamente 2.

I punteggi dicono di più su un torneo. L'@exr:dbc-tournament ha contato i cicli di tre giocatori con un doppio conteggio: un torneo con $n$ giocatori ne ha $\binom{n}{3} - \sum_v \binom{s(v)}{2}$. Landau trovò anche quali elenchi di numeri sono i punteggi di qualche torneo; una metà della sua condizione è l'@exr:ogr-landau-necessary.

::: check chk:ogr-tournaments
1. Cinque giocatori hanno i punteggi $4, 3, 2, 1, 0$. Dimostra che il torneo è transitivo.
2. Inserisci il giocatore $v$ nel cammino $a \to b \to c$, dove $a \to v$, $b \to v$ e $v \to c$.
3. Nel ciclo $u \to v \to w \to u$, quali giocatori sono re?
4. Perché un giocatore che perde ogni partita non può essere un re, se $n \ge 2$?
:::
