---
title: Il lemma di Zorn
source: content/F3-set-theory/07-axiom-of-choice/03-cho-zorn.md
source_hash: "b4ac22c1"
translator: agent
reviewed_by: ""
---

La maggior parte delle dimostrazioni algebriche che usano la scelta non costruisce un buon ordinamento. Prende un oggetto massimale: un ideale massimale, un insieme indipendente massimale, un'estensione massimale di un ordine. Il lemma di Zorn dà oggetti di questo tipo. Anzitutto diamo un nome ai sottoinsiemi su cui un ordine è totale.

::: definition def:cho-chain (Catena)
Sia $(P, \le)$ un insieme parzialmente ordinato. Una **catena** in $P$ è un sottoinsieme $C \subseteq P$ tale che $x \le y$ oppure $y \le x$ per ogni $x, y \in C$.
:::

::: lean def:cho-chain
:::

L'insieme vuoto è una catena, e così pure ogni insieme con un solo elemento. In un ordine totale ogni sottoinsieme è una catena. La @fig:cho-chain mostra una catena nei sottoinsiemi di $\{1, 2, 3\}$ e due suoi maggioranti.

::: figure fig:cho-chain {fig=f3-cho-chain width=0.55}
I sottoinsiemi di $\{1, 2, 3\}$ ordinati per inclusione. La catena $\emptyset \subseteq \{1\} \subseteq \{1, 2\}$ è in colore. I suoi maggioranti sono $\{1, 2\}$ e $\{1, 2, 3\}$, con un anello. L'elemento massimo è l'unico elemento massimale.
:::

::: theorem thm:cho-zorn (Lemma di Zorn)
Supponi l'assioma della scelta. Sia $(P, \le)$ un insieme parzialmente ordinato in cui ogni catena ha un maggiorante. Allora $P$ ha un elemento massimale.
:::

Chiamiamo questo enunciato **lemma di Zorn**. Il Capitolo 1 di A2 lo usava come assioma. Anche la catena vuota ha un maggiorante, quindi l'ipotesi rende $P$ non vuoto.

::: proof
Supponiamo che $P$ non abbia elementi massimali. Sia $C$ una catena e sia $u$ un maggiorante di $C$. Poiché $u$ non è massimale, esiste $v$ con $u < v$, e $v$ è un maggiorante stretto di $C$: $c < v$ per ogni $c \in C$. Quindi l'insieme $U(C)$ dei maggioranti stretti di $C$ è non vuoto per ogni catena $C$.

Sia $g$ una funzione di scelta per i sottoinsiemi non vuoti di $P$. Per ricorsione transfinita, poniamo $x_\alpha = g(U(\{x_\beta : \beta < \alpha\}))$, purché $\{x_\beta : \beta < \alpha\}$ sia una catena. Per induzione su $\alpha$, è sempre una catena: ogni $x_\alpha$ è un maggiorante stretto dei precedenti, quindi $x_\beta < x_\gamma$ per $\beta < \gamma$. Quindi la ricorsione non si arresta mai e l'applicazione $\alpha \mapsto x_\alpha$ è iniettiva. La sua restrizione al numero di Hartogs $h(P)$ è un'iniezione di $h(P)$ in $P$, il che contraddice il @thm:crd-hartogs.
:::

::: lean thm:cho-zorn
:::

La @fig:cho-zorn-proof mostra la salita della dimostrazione. È la dimostrazione del @thm:cho-well-ordering con un altro vestito: una funzione di scelta fa tutte le scelte, la ricorsione le segue, e il teorema di Hartogs fa terminare la salita.

::: figure fig:cho-zorn-proof {fig=f3-cho-zorn-proof width=0.75}
La salita nella dimostrazione del @thm:cho-zorn. Ogni $x_\alpha$ è un maggiorante stretto dei punti che lo precedono. Al limite $\omega$ i punti $x_n$ formano una catena e $x_\omega$ sta sopra tutti questi. Se $P$ non avesse elementi massimali, la salita continuerebbe lungo tutti gli ordinali minori di $h(P)$.
:::

Per usare il lemma di Zorn, verifica che ogni catena abbia un maggiorante. Per una famiglia di insiemi ordinata per inclusione, l'unione della catena è il candidato naturale. Poi dimostra che un elemento massimale è l'oggetto che cerchi. Per un insieme parzialmente ordinato finito non serve alcuna scelta: l'algoritmo seguente legge i punti in un ordine e conserva ogni punto confrontabile con tutti quelli conservati fino a quel momento.

::: algorithm alg:cho-maximal-chain (Una catena massimale di un insieme parzialmente ordinato finito)
1. dati: un insieme parzialmente ordinato finito $(P, \le)$
2. elenca i punti di $P$ come $p_1, \dots, p_n$
3. poni $C = \emptyset$
4. per $i = 1, \dots, n$: se $p_i$ è confrontabile con ogni punto di $C$, aggiungi $p_i$ a $C$
5. restituisci $C$
:::

Il risultato è una catena, poiché ogni punto aggiunto è confrontabile con quelli precedenti. È massimale: un punto $p_i$ che il ciclo rifiuta non è confrontabile con almeno un punto di $C$ al passo $i$, e quel punto resta in $C$. Il pacchetto `examples/F3/zorn` legge i punti secondo l'ordine di un'estensione lineare, dall'@alg:cho-linear-extension della Sezione 7.5:

```go file=examples/F3/zorn/zorn.go region=chain
var chain []int
for _, x := range LinearExtension(p) {
    ok := true
    for _, c := range chain {
        if !p.Comparable(x, c) {
            ok = false // x is not comparable to a point kept
            break
        }
    }
    if ok {
        chain = append(chain, x)
    }
}
return chain
```

In un insieme parzialmente ordinato infinito, lo stesso ciclo scorre su un buon ordinamento di $P$, e il buon ordinamento richiede la scelta. Questo è il principio di massimalità di Hausdorff della Sezione 7.5.

::: check chk:cho-zorn
1. Trova gli elementi massimali dell'insieme $\{2, 3, 4, 5, 6, 7, 8, 9\}$ ordinato per divisibilità. Dai una catena con tre elementi.
2. In $\omega$ con il suo ordine usuale, ogni catena è un insieme di numeri naturali. Quali catene hanno un maggiorante in $\omega$? Perché il lemma di Zorn non si applica?
3. Sia $P$ l'insieme dei sottoinsiemi finiti di $\omega$, ordinato per inclusione. Quale ipotesi del lemma di Zorn non è soddisfatta?
:::
