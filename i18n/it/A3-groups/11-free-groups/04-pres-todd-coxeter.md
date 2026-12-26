---
title: Enumerazione delle classi laterali
source: content/A3-groups/11-free-groups/04-pres-todd-coxeter.md
source_hash: "6da7895f"
translator: agent
reviewed_by: ""
---

Quanti elementi ha $\langle a, b \mid a^2, b^3, (ab)^3 \rangle$? Il teorema di von Dyck dà una limitazione inferiore: gli elementi $(1\ 2)(3\ 4)$ e $(1\ 2\ 3)$ di $A_4$ soddisfano le relazioni e generano $A_4$, quindi il gruppo ha almeno 12 elementi. Per una limitazione superiore bisogna elencare gli elementi, oppure le classi laterali di un sottogruppo, usando solo le relazioni. Todd e Coxeter trovarono un metodo per farlo nel 1936 [@toddcoxeter1936]. La @fig:pres-coset-table mostra il risultato per questo gruppo.

## Tabelle delle classi laterali

Sia $G = \langle S \mid R \rangle$ con $S$ e $R$ finiti, e sia $H$ il sottogruppo generato da alcune parole $w_1, \dots, w_m$. Lavoriamo con le classi laterali destre $Hg$. Il gruppo agisce su di esse a destra: $x$ manda la classe laterale $Hg$ in $Hgx$. L'applicazione $Hg \mapsto g^{-1} H$ è una biiezione dalle classi laterali destre a quelle sinistre, quindi ci sono $[G : H]$ classi laterali destre.

Per una riga $i$ di una tabella e una parola $w = x_1 \cdots x_n$, leggere $w$ da $i$ significa seguire le caselle $i \cdot x_1$, poi $(i \cdot x_1) \cdot x_2$, e così via. Scriviamo $i \cdot w$ per la riga in cui si finisce.

::: definition def:pres-coset-table (Tabella delle classi laterali)
Una tabella delle classi laterali per $H$ in $G = \langle S \mid R \rangle$ è una tabella con righe $1, \dots, N$ e una colonna per ogni lettera $x \in S \cup S^{-1}$. Le sue caselle $i \cdot x$ contengono numeri di riga, e
1. $i \cdot x = j$ esattamente quando $j \cdot x^{-1} = i$;
2. leggere ogni relatore $r \in R$ da ogni riga $i$ riporta a $i$;
3. leggere ogni $w_k$ dalla riga 1 riporta alla riga 1;
4. ogni riga è $1 \cdot u$ per qualche parola $u$.
:::

Trovare una tabella delle classi laterali è l'**enumerazione delle classi laterali**. Una tabella è il grafo di Schreier di $H$ scritto come elenco: si disegna un vertice per ogni riga e una freccia etichettata $x$ da $i$ a $i \cdot x$. Per $H = \{e\}$ questo è il grafo di Cayley di $G$.

::: proposition prop:pres-todd-coxeter (La tabella conta le classi laterali)
Sia data una tabella delle classi laterali per $H$ in $G$ con righe $1, \dots, N$. Supponiamo che ogni riga $i$ porti una parola $u_i$, con $u_1 = 1$, tale che $H u_i x = H u_j$ in $G$ ogni volta che $i \cdot x = j$. Allora $N = [G : H]$, e $i \mapsto H u_i$ è una biiezione dalle righe alle classi laterali destre di $H$.
:::

::: proof
In primo luogo, leggere una parola $w$ da una riga dipende solo dall'elemento di $G$ che $w$ nomina. Per la condizione 1, leggere $x x^{-1}$ da qualsiasi riga vi riporta, quindi la lettura dipende solo dalla forma ridotta di $w$. Leggere $g r g^{-1}$ con $r \in R$ da una riga $i$ porta a $j = i \cdot g$, e per la condizione 2 riporta a $j$, e poi a $i$. Quindi gli elementi di $\langle\langle R \rangle\rangle$ fissano ogni riga, e due parole che nominano lo stesso elemento di $G$ conducono alla stessa riga. Quindi $G$ agisce sulle righe a destra, e per la condizione 3 ogni elemento di $H$ fissa la riga 1.

L'applicazione $\beta : Hg \mapsto 1 \cdot g$ è ben definita: per $h \in H$, $1 \cdot (hg) = (1 \cdot h) \cdot g = 1 \cdot g$. È suriettiva per la condizione 4. Quindi $N \leq [G : H]$.

L'applicazione $\alpha : i \mapsto H u_i$ è suriettiva. Sia $g = x_1 \cdots x_n$ e poniamo $i_0 = 1$ e $i_k = i_{k-1} \cdot x_k$. Per l'ipotesi $H u_{i_k} = H u_{i_{k-1}} x_k$, quindi $H u_{i_n} = H u_1 x_1 \cdots x_n = Hg$. Quindi $[G : H] \leq N$. Entrambi gli insiemi hanno $N$ elementi, e l'applicazione suriettiva $\alpha$ è una biiezione.
:::

Le parole $u_i$ registrano perché ogni riga rappresenta una classe laterale. Il metodo che segue le crea man mano che procede, e riempie una casella solo quando si sa che l'equazione $H u_i x = H u_j$ vale in $G$.

## Una prima enumerazione a mano

Sia $G = \langle a, b \mid a^2, b^2, (ab)^3 \rangle$ e $H = \langle a \rangle$. Poiché $a^2 = b^2 = e$, abbiamo $a^{-1} = a$ e $b^{-1} = b$ in $G$, quindi teniamo una colonna per $a$ e una per $b$, e $i \cdot a = j$ significa anche $j \cdot a = i$.

1. La riga 1 rappresenta $H$, con $u_1 = 1$. Poiché $a \in H$, si ha $Ha = H$, quindi $1 \cdot a = 1$.
2. La casella $1 \cdot b$ è vuota. Definiamo una nuova riga $2 = 1 \cdot b$, con $u_2 = b$. Allora $2 \cdot b = 1$.
3. Leggiamo $(ab)^3 = ababab$ dalla riga 1: $1 \xrightarrow{a} 1 \xrightarrow{b} 2$, e $2 \cdot a$ è vuota. Definiamo $3 = 2 \cdot a$, con $u_3 = ba$, quindi $3 \cdot a = 2$.
4. Leggiamo lo stesso relatore all'indietro dalla riga 1. L'ultima lettera è $b$, e $2 \cdot b = 1$, quindi prima dell'ultima lettera siamo alla riga 2. Prima della lettera $a$ siamo in $2 \cdot a = 3$. In avanti, dopo $a b a$ siamo alla riga 3. La quarta lettera $b$ deve condurre dalla riga 3 alla riga 3: deduciamo $3 \cdot b = 3$.

Ora ogni casella è piena:

| riga | $a$ | $b$ |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 3 | 1 |
| 3 | 2 | 3 |

Puoi verificare che ogni relatore, letto da ogni riga, vi riporta. Per esempio, $ababab$ dalla riga 2 visita $3, 3, 2, 1, 1, 2$. Quindi $[G : H] = 3$ per la @prop:pres-todd-coxeter. Poiché $a^2 = e$, il sottogruppo $H$ ha al più 2 elementi, e $|G| \leq 6$. Le trasposizioni $(1\ 2)$ e $(2\ 3)$ soddisfano le relazioni e generano $S_3$, quindi von Dyck dà $|G| \geq 6$. Quindi $G \cong S_3$. Sulle righe, $a$ agisce come $(2\ 3)$ e $b$ come $(1\ 2)$: l'azione sulle classi laterali è $S_3$ stesso.

## Il metodo

Il metodo di Todd e Coxeter ripete tre tipi di passi. Una definizione riempie una casella vuota $i \cdot x$ con una nuova riga $j$, con la parola $u_j = u_i x$. Una deduzione è il passo 4 qui sopra: leggere un relatore da una riga in avanti e all'indietro lascia un vuoto, e il relatore lo riempie. Una coincidenza avviene quando le due letture si incontrano in righe diverse $p \neq q$. Allora $H u_p = H u_q$, e fondiamo le due righe. La fusione può causare altre fusioni, poiché $p \cdot x$ e $q \cdot x$ devono allora coincidere a loro volta.

::: algorithm alg:pres-todd-coxeter (Enumerazione delle classi laterali)
Ingressi: una presentazione finita $\langle S \mid R \rangle$ e parole $w_1, \dots, w_m$ che generano $H$. Output: una tabella delle classi laterali per $H$.

1. Inizia con la riga 1 e una tabella vuota. Leggi ogni $w_k$ dalla riga 1, riempiendo i vuoti con definizioni, deduzioni e coincidenze.
2. Prendi le righe $c = 1, 2, \dots$ in ordine. Se la riga $c$ è stata fusa in una riga precedente, saltala. Altrimenti leggi ogni relatore dalla riga $c$, riempiendo i vuoti nello stesso modo. Poi riempi ogni casella ancora vuota della riga $c$ con una definizione.
3. Fermati quando non resta nessuna riga. Le righe che non sono state fuse, numerate in ordine, formano la tabella.
:::

Questo ordine di lavoro è la strategia di Haselgrove, Leech e Trotter. Ogni passo conserva la proprietà della @prop:pres-todd-coxeter: la casella $i \cdot x$ riceve $j$ solo quando $H u_i x = H u_j$ vale in $G$. Quando il metodo si ferma, la tabella soddisfa le condizioni da 1 a 4, e il suo numero di righe è $[G : H]$. Quando $[G : H]$ è finito, il metodo si ferma dopo un numero finito di passi. Non lo dimostriamo, e il numero di passi può essere molto maggiore dell'indice. Il pacchetto `toddcoxeter` legge una parola da una riga in entrambe le direzioni come segue.

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=scan
f, i := c, 0        // the forward trace has reached f after i letters
b, j := c, len(w)-1 // the backward trace has reached b before letter j
for {
    for i <= j && e.table[f][col(w[i])] >= 0 {
        f = e.table[f][col(w[i])]
        i++
    }
    if i > j { // the trace closes: f and b are the same coset
        if f != b {
            e.coincidence(f, b)
        }
        return nil
    }
    for j >= i && e.table[b][col(-w[j])] >= 0 {
        b = e.table[b][col(-w[j])]
        j--
    }
    if j < i {
        e.coincidence(f, b)
        return nil
    }
    if i == j { // one gap: a deduction
        e.table[f][col(w[i])] = b
        e.table[b][col(-w[i])] = f
        return nil
    }
    if err := e.define(f, col(w[i])); err != nil {
        return err
    }
}
```

La funzione `coincidence` fonde due righe e tutte le righe che vanno fuse di conseguenza, tenendo il numero minore. Il ciclo principale è il passo 2.

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=hlt
for c := 0; c < len(e.table); c++ {
    for _, r := range relators {
        if e.p[c] != c {
            break // row c was identified with an earlier row
        }
        if err := e.scan(c, r); err != nil {
            return nil, err
        }
    }
    if e.p[c] != c {
        continue
    }
    for x := 0; x < 2*k; x++ {
        if e.table[c][x] < 0 {
            if err := e.define(c, x); err != nil {
                return nil, err
            }
        }
    }
}
```

## Il gruppo $A_4$

Per $G = \langle a, b \mid a^2, b^3, (ab)^3 \rangle$ e $H = \langle a \rangle$ il programma definisce sette righe. Una di esse risulta rappresentare la stessa classe laterale di una riga precedente, e restano sei righe. La @fig:pres-coset-table mostra la tabella e il suo grafo di Schreier.

::: figure fig:pres-coset-table {fig=a3-pres-coset-table width=0.95}
(a) La tabella delle classi laterali di $\langle a \rangle$ in $\langle a, b \mid a^2, b^3, (ab)^3 \rangle$. (b) La stessa tabella come grafo. Le frecce sono le caselle della colonna $b$, e formano i due triangoli $1 \to 2 \to 3$ e $4 \to 5 \to 6$. Le linee sono le caselle della colonna $a$, che vengono a coppie poiché $a^2 = e$, con cappii alle righe 1 e 6.
:::

Leggiamo $(ab)^3$ dalla riga 1 nella tabella: $1 \xrightarrow{a} 1 \xrightarrow{b} 2 \xrightarrow{a} 4 \xrightarrow{b} 5 \xrightarrow{a} 3 \xrightarrow{b} 1$. Quindi $[G : \langle a \rangle] = 6$, e $|G| \leq 6 \cdot 2 = 12$. Con la limitazione inferiore da $A_4$, otteniamo $|G| = 12$ e $G \cong A_4$. Sulle righe, $a$ agisce come $(2\ 4)(3\ 5)$ e $b$ come $(1\ 2\ 3)(4\ 5\ 6)$. Queste due permutazioni generano un gruppo di ordine 12, l'azione di $A_4$ sulle sei classi laterali di un sottogruppo di ordine 2.

## L'ordine di un gruppo presentato

Con $H = \{e\}$, dato da nessuna parola, le righe sono gli elementi di $G$, e il numero di righe è $|G|$. I test del pacchetto danno i seguenti ordini.

| Presentazione | Ordine | Gruppo |
|---|---|---|
| $\langle a, b \mid a^3, b^2, abab \rangle$ | 6 | $S_3$ |
| $\langle a, b \mid a^n, b^2, abab \rangle$, $n = 4, 5, 7$ | $2n$ | $D_n$ |
| $\langle a, b \mid a^2, b^3, (ab)^3 \rangle$ | 12 | $A_4$ |
| $\langle a, b \mid a^2, b^3, (ab)^4 \rangle$ | 24 | $S_4$ |
| $\langle a, b \mid a^2, b^3, (ab)^5 \rangle$ | 60 | $A_5$ |
| $\langle a, b \mid a^4, a^2 b^{-2}, b a b^{-1} a \rangle$ | 8 | $Q_8$ |
| $\langle a, b \mid a^3, b^3, a b a^{-1} b^{-1} \rangle$ | 9 | $\mathbb{Z}/3 \times \mathbb{Z}/3$ |
| $\langle a, b \mid a b a^{-1} b^{-2}, b a b^{-1} a^{-2} \rangle$ | 1 | banale |

Il programma trova gli ordini, e i gruppi nell'ultima colonna si ricavano dal teorema di von Dyck, come per $A_4$. Le coincidenze fanno gran parte del lavoro. Per il gruppo di ordine 60 il programma definisce 82 righe, e 22 di esse si fondono in altre. Per il gruppo banale della @sec:pres-presentations definisce 12 righe, e tutte si fondono nella riga 1. Per $\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$ l'enumerazione non si ferma mai, e il programma rinuncia dopo un numero fisso di righe.

::: check chk:pres-todd-coxeter
1. Nella tabella di $S_3$ qui sopra, leggi $b a b a$ dalla riga 1. Quale classe laterale è $H b a$?
2. Nella @fig:pres-coset-table, trova la riga $1 \cdot b a b^{-1}$ e verifica che $b^{-1}$ annulli $b$ in ogni riga.
3. Perché l'enumerazione delle classi laterali su $H = \{e\}$ non si ferma mai per una presentazione di un gruppo infinito?
:::
