---
title: Oggetti iniziali da insiemi debolmente iniziali
source: content/F6-category-theory/07-adjoint-functor-theorems/02-aft-initial.md
source_hash: "550805a2"
translator: agent
reviewed_by: ""
---

Un oggetto iniziale è un limite dell'intera categoria. Questa sezione sostituisce l'intera categoria con un insieme di oggetti e dimostra che una categoria completa dotata di un tale insieme ha un oggetto iniziale. Mostra anche perché serve un insieme: una categoria piccola completa è un preordine.

## Insiemi debolmente iniziali

::: definition def:aft-weakly-initial (Insieme debolmente iniziale)
Sia $\mathcal{C}$ una categoria. Un insieme $W$ di oggetti di $\mathcal{C}$ è un **insieme debolmente iniziale** quando ogni oggetto $X$ di $\mathcal{C}$ ammette almeno un morfismo $w \to X$ da qualche $w \in W$.
:::

::: lean def:aft-weakly-initial
:::

Un oggetto iniziale $I$ dà luogo all'insieme debolmente iniziale $\{I\}$. La differenza è che i morfismi da $W$ non sono necessariamente unici. Seguono tre esempi.

1. Nella categoria degli insiemi non vuoti, $\{\{0\}\}$ è debolmente iniziale, poiché ogni insieme non vuoto ammette un'applicazione da $\{0\}$. Questa categoria non ha oggetto iniziale. Un oggetto iniziale $I$ sarebbe non vuoto e allora avrebbe due applicazioni diverse in $\{0, 1\}$. La categoria ha tutti i prodotti, con il prodotto vuoto $\{0\}$. Ma nessun insieme non vuoto ha un'applicazione in $\{0\}$ che renda uguali le due applicazioni $\{0\} \to \{0, 1\}$, quindi questo equalizzatore non esiste.
2. In un preordine, un insieme $W$ è debolmente iniziale quando ogni oggetto sta sopra qualche elemento di $W$. Nel troncamento finito $\{0, 1, \dots, n\}$ di $\mathsf{Ord}^{\mathrm{op}}$ nella @fig:aft-question, un insieme è debolmente iniziale esattamente quando contiene $n$.
3. Sia $\mathcal{E}$ la categoria delle coppie $(G, g)$ formate da un gruppo finito $G$ i cui elementi soddisfano tutti $x^6 = 1$ e da un elemento $g \in G$. Un morfismo $(G, g) \to (H, h)$ è un omomorfismo che manda $g$ in $h$. L'ordine di ogni $g$ divide $6$, quindi il gruppo ciclico $\langle g \rangle$ è isomorfo a $\mathbb{Z}/d$ con $d \in \{1, 2, 3, 6\}$. L'omomorfismo $\mathbb{Z}/d \to G$ che manda $1 \mapsto g$ è un morfismo $(\mathbb{Z}/d, 1) \to (G, g)$. Quindi le quattro coppie $(\mathbb{Z}/d, 1)$ formano un insieme debolmente iniziale.

## Il teorema dell'oggetto iniziale

La dimostrazione prende il prodotto di un insieme debolmente iniziale e poi lo riduce con un equalizzatore. La @fig:aft-weakly-initial mostra i due passi, in generale e nel terzo esempio qui sopra.

::: figure fig:aft-weakly-initial {fig=f6-aft-weakly-initial width=0.95}
Un oggetto iniziale da un insieme debolmente iniziale, tramite un prodotto e un equalizzatore. A sinistra: la dimostrazione del teorema. Un insieme debolmente iniziale $w_1, \dots, w_k$, il suo prodotto $P$ con le proiezioni, gli endomorfismi $s$ di $P$ e l'equalizzatore $e \colon E \to P$ di tutti loro. Ogni oggetto $X$ riceve un morfismo da qualche $w_i$, e quindi da $P$ e da $E$. A destra: gli stessi passi nella categoria delle coppie $(G, g)$ formate da un gruppo finito $G$ con esponente che divide $6$ e da un elemento $g$ di $G$. Un morfismo $(G, g) \to (H, h)$ è un omomorfismo che manda $g$ in $h$. I quattro gruppi ciclici $\mathbb{Z}/1$, $\mathbb{Z}/2$, $\mathbb{Z}/3$ e $\mathbb{Z}/6$, ciascuno con il generatore $1$, formano un insieme debolmente iniziale, poiché ogni $(G, g)$ riceve un morfismo dal gruppo ciclico generato da $g$. Il loro prodotto è $P = \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6$ con $p = (1, 1, 1)$, e l'equalizzatore degli endomorfismi di $(P, p)$ è il sottogruppo generato da $p$, una copia di $\mathbb{Z}/6$. Il programma elenca i $1296$ endomorfismi del gruppo $P$, conserva i $36$ che fissano $p$ e verifica che gli elementi fissati da tutti loro siano i $6$ multipli di $p$. Verifica poi che $(\mathbb{Z}/6, 1)$ ha esattamente un morfismo in ogni coppia $(G, g)$ con $G$ prodotto di al massimo due tra i gruppi $\mathbb{Z}/2$, $\mathbb{Z}/3$ e $\mathbb{Z}/6$.
:::

Il teorema richiede che gli endomorfismi di un oggetto formino un insieme. Ciò vale perché ogni categoria di questo libro è localmente piccola (@def:cat-small).

::: theorem thm:aft-initial (Oggetti iniziali da insiemi debolmente iniziali)
Sia $\mathcal{C}$ una categoria completa dotata di un insieme debolmente iniziale $W$. Allora $\mathcal{C}$ ha un oggetto iniziale.
:::

::: proof
Sia $P = \prod_{w \in W} w$, con le proiezioni $\pi_w$. Per ogni oggetto $X$ esiste un morfismo $f \colon w \to X$ con $w \in W$, e quindi $f \circ \pi_w \colon P \to X$. Quindi $\{P\}$ è debolmente iniziale.

Gli endomorfismi di $P$ formano un insieme $\mathcal{C}(P, P)$. Sia $e \colon E \to P$ il loro equalizzatore comune: il limite del diagramma con i due oggetti $P$, $P$ e tutti gli endomorfismi di $P$ come frecce. Quindi $s \circ e = e$ per ogni $s \colon P \to P$, ed $e$ è universale con questa proprietà. Un morfismo $f \colon P \to X$ dà luogo al morfismo $f \circ e \colon E \to X$, quindi $\{E\}$ è debolmente iniziale. Inoltre $e$ è un monomorfismo, poiché due morfismi $a, b$ con $e \circ a = e \circ b$ sono due fattorizzazioni dello stesso cono attraverso il limite.

Siano $h, k \colon E \to X$. Sia $m \colon M \to E$ l'equalizzatore di $h$ e $k$, e sia $r \colon P \to M$ un morfismo, che esiste poiché $\{P\}$ è debolmente iniziale. Allora $e \circ m \circ r$ è un endomorfismo di $P$, quindi
$$ e \circ (m \circ r \circ e) = (e \circ m \circ r) \circ e = e = e \circ 1_E . $$
Poiché $e$ è un monomorfismo, $m \circ r \circ e = 1_E$. Allora
$$ h = h \circ m \circ r \circ e = k \circ m \circ r \circ e = k , $$
poiché $h \circ m = k \circ m$. Quindi ogni oggetto riceve esattamente un morfismo da $E$, e $E$ è iniziale.
:::

::: lean thm:aft-initial
:::

Nel terzo esempio, il prodotto dell'insieme debolmente iniziale è $(P, p)$ con $P = \mathbb{Z}/1 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6$ e $p = (0, 1, 1, 1)$, che a meno di isomorfismo è la coppia $(\mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6, (1, 1, 1))$ della figura. Un endomorfismo di $(P, p)$ fissa $p$, e quindi fissa ogni multiplo di $p$. Il programma dietro la @fig:aft-weakly-initial trova che questi $6$ multipli sono gli unici punti fissi comuni. Quindi $E = \langle p \rangle$, e $(E, p) \cong (\mathbb{Z}/6, 1)$, che è l'oggetto iniziale: esiste ed è unico un omomorfismo $\mathbb{Z}/6 \to G$ con $1 \mapsto g$, poiché $g^6 = 1$. La categoria $\mathcal{E}$ non è completa. Un prodotto $(Q, q)$ di un numero numerabile di copie di $(\mathbb{Z}/2, 0)$ darebbe una biiezione dall'insieme finito $\mathcal{E}((\mathbb{Z}/2, 0), (Q, q))$ su $\prod_n \mathcal{E}((\mathbb{Z}/2, 0), (\mathbb{Z}/2, 0))$. Questo prodotto di insiemi ha $2^{\aleph_0}$ elementi, poiché ogni fattore ha i $2$ elementi $0$ e l'identità. Quindi un tale prodotto non esiste in $\mathcal{E}$. La dimostrazione usa solo il prodotto delle quattro coppie e un equalizzatore di un insieme finito di morfismi, e questi esistono in $\mathcal{E}$.

## Una categoria piccola completa è un preordine

Perché non prendere come $W$ l'insieme di tutti gli oggetti? Una categoria completa i cui oggetti formano un insieme ha pochi morfismi. Il teorema seguente di Freyd [@freyd1964] mostra che è necessariamente un preordine.

::: theorem thm:aft-freyd-preorder (Freyd)
Sia $\mathcal{C}$ una categoria piccola completa. Allora tra due oggetti qualsiasi di $\mathcal{C}$ esiste al massimo un morfismo, quindi $\mathcal{C}$ è un preordine.
:::

::: proof
Supponiamo che $f \ne g$ siano due morfismi $X \to Y$. Sia $I$ l'insieme di tutti i morfismi di $\mathcal{C}$ e sia $Y^I = \prod_{i \in I} Y$. Per ogni sottoinsieme $T \subseteq I$, sia $u_T \colon X \to Y^I$ il morfismo la cui componente in $i$ è $f$ quando $i \in T$ e $g$ quando $i \notin T$. Sottoinsiemi diversi danno componenti diverse, quindi $T \mapsto u_T$ è iniettiva, per l'unicità nella @def:lim-product. Ogni $u_T$ è un morfismo di $\mathcal{C}$, il che dà un'applicazione iniettiva $j \colon \mathcal{P}(I) \to I$. L'applicazione $I \to \mathcal{P}(I)$ che manda $j(T)$ in $T$ e ogni altro elemento in $\varnothing$ è suriettiva, il che contraddice il @thm:cantor-power-set.
:::

::: lean thm:aft-freyd-preorder
:::

Quindi l'insieme debolmente iniziale nel @thm:aft-initial non può essere l'insieme di tutti gli oggetti, tranne in un preordine. Una categoria completa che non è un preordine ha una classe propria di oggetti, e il teorema richiede un insieme di essi con morfismi verso tutti. In $\mathsf{Ord}^{\mathrm{op}}$ non esiste un tale insieme: un insieme $W$ di ordinali ha come maggiorante $\gamma = \bigcup W$, e l'ordinale $\gamma + 1$ non riceve alcun morfismo da $W$ in $\mathsf{Ord}^{\mathrm{op}}$.

## Il caso del preordine finito

In un preordine ogni endomorfismo è un'identità, quindi il passo dell'equalizzatore nel @thm:aft-initial non cambia nulla. L'oggetto iniziale è l'estremo inferiore di $W$, se esiste. Il pacchetto `aft` lo trova in un insieme parzialmente ordinato finito.

::: algorithm alg:aft-initial (Oggetto iniziale di un insieme parzialmente ordinato finito da un insieme debolmente iniziale)
1. per ogni $x \in P$
2. | se nessun $w \in W$ soddisfa $w \le x$, fermati: $W$ non è debolmente iniziale
3. sia $m$ l'estremo inferiore di $W$; se non esiste, fermati
4. se qualche $x \in P$ ha $m \not\le x$, fermati
5. restituisci $m$
:::

::: lean alg:aft-initial
:::

Quando $W$ è debolmente iniziale ed $m$ esiste, ogni $x$ sta sopra qualche $w \in W$, e quindi sopra $m$. Quindi il passo 4 non si ferma mai, ma il programma lo verifica comunque. Il passo 2 richiede $O(|P| \, |W|)$ confronti, e la funzione `Meet` richiede altri $O(|P| \, |W|)$. Ecco il ciclo.

```go file=examples/F6/aft/aft.go region=initial
for x := 0; x < P.N; x++ { // W must be weakly initial
    hit := false
    for _, w := range W {
        if P.Leq[w][x] {
            hit = true
            break
        }
    }
    if !hit {
        return -1, false
    }
}
m, ok := Meet(P, W) // the product of W in the preorder
if !ok {
    return -1, false
}
for x := 0; x < P.N; x++ {
    if !P.Leq[m][x] {
        return -1, false
    }
}
```

::: check chk:aft-initial
1. Nell'insieme parzialmente ordinato dei divisori di $12$, ordinato per divisibilità, $\{2, 3\}$ è debolmente iniziale? E $\{1\}$?
2. Nella categoria $\mathcal{E}$, $\{(\mathbb{Z}/6, 1)\}$ è debolmente iniziale? E $\{(\mathbb{Z}/2, 1), (\mathbb{Z}/3, 1)\}$?
3. Nella dimostrazione del @thm:aft-initial, perché l'equalizzatore comune di tutti gli endomorfismi di $P$ è un limite di un diagramma piccolo?
:::
