---
title: La misura di Lebesgue su $\mathbb{R}^n$
source: content/N6-measure/03-lebesgue-measure/07-omeas-rn.md
source_hash: "8cd027f0"
translator: agent
reviewed_by: ""
---

Tutto ciò che abbiamo fatto finora funziona in $\mathbb{R}^n$ con le scatole al posto degli intervalli. Una scatola è un prodotto $B = I_1 \times \dots \times I_n$ di intervalli limitati, con volume $|B| = \ell(I_1) \cdots \ell(I_n)$.

## Misura esterna e scatole

La misura esterna di Lebesgue di $E \subseteq \mathbb{R}^n$ è
$$ m^*(E) = \inf \Big\{ \sum_k |B_k| : B_k \text{ scatole aperte}, \ E \subseteq \bigcup_k B_k \Big\}, $$ {#eq:omeas-outer-rn}
e un insieme è misurabile secondo Lebesgue se soddisfa il criterio di Carathéodory per questa $m^*$. La dimostrazione della @prop:omeas-outer-properties vale parola per parola, quindi $m^*$ è una misura esterna, e il @thm:omeas-caratheodory fornisce la σ-algebra $\mathcal{L}(\mathbb{R}^n)$ e la misura $m$ su di essa. Quando serve indicare la dimensione, scriviamo $m_n$.

La parte nuova è l'analogo del @thm:omeas-interval. Nel piano, ricopri $Q = [0, 2] \times [0, 1]$ con i rettangoli aperti $(-0.1, 1.2) \times (-0.1, 1.1)$ e $(0.9, 2.1) \times (-0.2, 1.2)$. Le rette che contengono i lati dividono il piano in celle. Una cella non può essere metà dentro e metà fuori da un rettangolo del ricoprimento, quindi ogni cella di $Q$ appartiene a uno di essi. L'area di $Q$ è la somma delle aree delle sue celle, e ogni cella è contata almeno una volta nelle aree dei rettangoli del ricoprimento. Quindi la somma di queste aree è almeno $2$.

::: proposition prop:omeas-box
Per ogni scatola $B \subseteq \mathbb{R}^n$, aperta, chiusa o nessuna delle due, $m^*(B) = |B|$.
:::

::: proof
Sia $Q$ una scatola chiusa. Ingrandendo leggermente $Q$ si ottiene una scatola aperta di volume vicino a $|Q|$, quindi $m^*(Q) \le |Q|$. Ora siano date scatole aperte $B_k$ che ricoprono $Q$. Per il teorema di Heine-Borel un numero finito di esse, $B_1, \dots, B_N$, ricopre $Q$. Per ogni coordinata $i$ elenchiamo tutti gli estremi dei lati $i$-esimi di $Q, B_1, \dots, B_N$. Questi punti dividono $\mathbb{R}$ in intervalli e i prodotti di questi intervalli dividono $\mathbb{R}^n$ in celle. Ciascuna cella è un prodotto di intervalli tra punti elencati consecutivi, quindi per ogni scatola $B_j$ la cella aperta è contenuta in $B_j$ oppure è disgiunta da $B_j$. Ciascuna cella di $Q$ contiene un punto di qualche $B_j$, quindi la cella appartiene alla chiusura di $B_j$. Il volume è additivo sulle celle di una scatola: basta sviluppare $\prod_i \ell(I_i) = \prod_i \sum_r \ell(I_{i,r})$. Dunque
$$ |Q| = \sum_{\text{celle } P \subseteq Q} |P| \le \sum_{j=1}^{N} \ \sum_{\text{celle } P \subseteq \overline{B_j}} |P| = \sum_{j=1}^{N} |B_j|. $$
Quindi $m^*(Q) = |Q|$. Ogni scatola $B$ è compresa tra due scatole chiuse di volumi vicini a $|B|$, il che dà $m^*(B) = |B|$.
:::

La dimostrazione del @lem:omeas-half-line funziona per i semispazi $\{x : x_i > a\}$, poiché un iperpiano $x_i = a$ taglia ogni scatola in due scatole i cui volumi si sommano. Ogni insieme aperto è un'unione numerabile di scatole aperte con vertici a coordinate razionali, quindi ogni insieme di Borel è misurabile, e $m(B) = |B|$ per ogni scatola. La dimostrazione del @thm:omeas-regularity si adatta allo stesso modo.

## Contare i quadrati

Dividi il piano in quadrati di lato $2^{-k}$. I quadrati interni a $E$ danno una minorazione per $m(E)$, e i quadrati che incontrano $E$ danno una maggiorazione. La @fig:omeas-dyadic-disc mostra questo per il disco unitario.

::: figure fig:omeas-dyadic-disc {fig=n6-omeas-dyadic-disc width=0.95}
Il disco unitario su griglie di quadrati di lato $\frac12$, $\frac14$ e $\frac18$. I quadrati scuri sono contenuti nel disco; quelli chiari lo incontrano senza esservi contenuti. L'area scura è minore di $\pi$, l'area totale è maggiore.
:::

::: algorithm alg:omeas-dyadic (Conteggio diadico interno ed esterno)
1. dato un insieme chiuso $E$ in una scatola $R$ con i vertici sulla griglia di lato $h = 2^{-k}$
2. poni $a = 0$ e $A = 0$
3. per ogni quadrato chiuso $Q$ di lato $h$ nella griglia di $R$
4. | se $Q \subseteq E$, poni $a = a + 1$
5. | se $Q \cap E \ne \varnothing$, poni $A = A + 1$
6. restituisci $a h^2$ e $A h^2$
:::

I passi da 3 a 5 corrispondono a queste righe. L'insieme risponde ai passi 4 e 5 tramite i metodi `Contains` e `Meets`.

```go file=examples/N6/outer/outer.go region=dyadic
for i := 0; i < nx; i++ {
    for j := 0; j < ny; j++ {
        q := Box{r.X0 + float64(i)*h, r.Y0 + float64(j)*h,
            r.X0 + float64(i+1)*h, r.Y0 + float64(j+1)*h}
        if s.Contains(q) {
            inner++
        }
        if s.Meets(q) {
            outer++
        }
    }
}
```

I quadrati si sovrappongono solo lungo i lati, di misura $0$, quindi $a h^2 \le m(E) \le A h^2$. Per il disco unitario il programma dà queste stime.

| $k$ | area interna | area esterna | scarto |
|---|---|---|---|
| 1 | 1 | 4 | 3 |
| 5 | 3.007812 | 3.253906 | 0.246094 |
| 10 | 3.137589 | 3.145397 | 0.007809 |

Lo scarto si dimezza quando $k$ aumenta di uno: circa $8 \cdot 2^k$ quadrati di area $4^{-k}$ incontrano la circonferenza.

## Contenuto di Jordan

In N2 un insieme limitato $D$ è misurabile secondo Jordan se il suo bordo ha contenuto nullo (@def:jordan-measurable), e il suo volume è $v(D) = \int 1_D$. Le somme di Riemann inferiore e superiore di $1_D$ rispetto a una griglia sono le aree interna ed esterna dell'@alg:omeas-dyadic.

::: proposition prop:omeas-jordan
Ogni insieme $D \subseteq \mathbb{R}^n$ misurabile secondo Jordan è misurabile secondo Lebesgue, e $m(D) = v(D)$.
:::

::: proof
Il bordo $\partial D$ ha contenuto nullo, quindi può essere ricoperto da un numero finito di scatole di volume totale minore di $\varepsilon$, per ogni $\varepsilon > 0$. Dunque $m^*(\partial D) = 0$. L'interno di $D$ è aperto, quindi di Borel. Poiché $D$ è l'unione del suo interno e dell'insieme $D \cap \partial D$ di misura esterna $0$, è misurabile.

Per la griglia di lato $2^{-k}$, l'area interna $a_k$ e l'area esterna $A_k$ soddisfano $a_k \le m(D) \le A_k$, come sopra. Sono la somma inferiore e la somma superiore di $1_D$ rispetto a quella griglia. Poiché $1_D$ è integrabile secondo Riemann (N2, @thm:mult-integrable-content-zero), entrambe le somme tendono a $\int 1_D = v(D)$ al crescere di $k$. Dunque $m(D) = v(D)$.
:::

Il viceversa non vale. Sia $S$ l'insieme di Cantor «grasso» e $E = S \times [0, 1]$. Gli insiemi $S_k \times [0, 1]$ hanno area $\frac12 + 2^{-k-1}$ e decrescono a $E$, quindi $m(E) = \frac12$. Ma nessun quadrato è contenuto in $E$, quindi ogni conteggio interno è $0$, mentre i conteggi esterni tendono a $\frac12$ (@exr:omeas-dyadic-counts). Dunque $E$ non è misurabile secondo Jordan, benché abbia misura di Lebesgue.

## Traslazioni e dilatazioni

::: proposition prop:omeas-dilation
Sia $E \subseteq \mathbb{R}^n$ misurabile secondo Lebesgue, $x \in \mathbb{R}^n$ e $r \ne 0$. Allora $E + x$ e $rE$ sono misurabili secondo Lebesgue, con
$$ m(E + x) = m(E), \qquad m(rE) = |r|^n \, m(E). $$ {#eq:omeas-dilation}
:::

La @fig:omeas-dilation mostra il fattore $|r|^n$ per una L formata da tre quadrati unitari e $r = 2$.

::: figure fig:omeas-dilation {fig=n6-omeas-dilation width=0.75}
A sinistra: un insieme $E$ di tre quadrati unitari. A destra: l'insieme $2E$. Ogni quadrato unitario di $E$ diventa un quadrato di lato $2$, formato da quattro quadrati unitari (uno è contornato), quindi $m(2E) = 4 \cdot 3 = 12$.
:::

::: proof
L'applicazione $\phi(y) = ry + x$ trasforma una scatola $B$ in una scatola con tutti i lati moltiplicati per $|r|$, quindi $|\phi(B)| = |r|^n |B|$. I ricoprimenti di $E$ con scatole aperte si trasformano in ricoprimenti di $\phi(E)$ e viceversa, quindi $m^*(\phi(S)) = |r|^n m^*(S)$ per ogni insieme $S$. La dimostrazione della @prop:omeas-translate-line mostra allora che $\phi(E)$ soddisfa il criterio.
:::

Il Capitolo 11 dimostra la regola generale $m(T(E)) = |\det T| \, m(E)$ per un'applicazione lineare $T$, della quale l'@eq:omeas-dilation è il caso $T = r I$.

## L'unica misura invariante

La dimostrazione conta di nuovo cubi. I cubi diadici di livello $k$ sono le scatole $\prod_i (j_i 2^{-k}, (j_i + 1) 2^{-k}]$ con $j_i$ interi. Sono traslazioni l'una dell'altra, e $2^{nk}$ di esse ricoprono $(0, 1]^n$.

::: theorem thm:omeas-translation-unique (Unicità della misura di Lebesgue)
Sia $\mu$ una misura sugli insiemi di Borel di $\mathbb{R}^n$ tale che $\mu(E + x) = \mu(E)$ per ogni insieme di Borel $E$ e ogni $x \in \mathbb{R}^n$, e con $c = \mu((0, 1]^n) < \infty$. Allora $\mu = c \, m$ sugli insiemi di Borel. In particolare, la misura di Lebesgue è l'unica misura di Borel invariante per traslazioni che assegna a $(0, 1]^n$ la misura $1$.
:::

::: proof
Un cubo diadico $P$ di livello $k$ ha $2^{nk}$ traslazioni che ricoprono $(0, 1]^n$, quindi $2^{nk} \mu(P) = c$ e $\mu(P) = c \, 2^{-nk} = c \, m(P)$. Ogni insieme limitato è contenuto in un numero finito di traslazioni di $(0, 1]^n$, quindi $\mu$ è finita sugli insiemi limitati.

Sia $B = \prod_i (a_i, b_i]$ una scatola semiaperta limitata. Sia $D_k$ l'unione dei cubi diadici di livello $k$ contenuti in $B$, e $D_k'$ l'unione di quelli che incontrano $B$. Allora $D_k \subseteq B \subseteq D_k'$, ed entrambi sono unioni finite e disgiunte di cubi, sui quali $\mu = c \, m$. Dunque
$$ c \, m(D_k) \le \mu(B) \le c \, m(D_k'). $$
Poiché $D_k \supseteq \prod_i (a_i + 2^{-k}, b_i - 2^{-k}]$ e $D_k' \subseteq \prod_i (a_i - 2^{-k}, b_i + 2^{-k}]$ quando $2^{-k}$ è abbastanza piccolo, entrambe le stime tendono a $c \, m(B)$. Dunque $\mu(B) = c \, m(B)$.

Sia $\mathcal{A}_n$ l'insieme delle unioni finite e disgiunte di scatole $\prod_i (a_i, b_i]$ con $-\infty \le a_i < b_i \le \infty$. Come sulla retta, questa è un'algebra che genera gli insiemi di Borel, e $m$ su $\mathcal{A}_n$ è una premisura σ-finita. Una scatola non limitata è l'unione crescente di scatole limitate, quindi per la continuità dal basso $\mu = c \, m$ su $\mathcal{A}_n$. Sia $\mu$ sia $c \, m$ sono misure sugli insiemi di Borel che estendono la premisura σ-finita $c \, m$ su $\mathcal{A}_n$, quindi sono uguali per il @thm:omeas-extension.
:::

La condizione $c < \infty$ è essenziale. La misura che assegna a ogni insieme di Borel non vuoto la misura $\infty$ è invariante per traslazioni, e lo è anche la misura di conteggio; nessuna delle due è un multiplo di $m$.

::: check chk:omeas-rn
1. Calcola $m_2$ del triangolo con vertici $(0, 0)$, $(1, 0)$, $(0, 1)$ tramite la @prop:omeas-jordan, e spiega perché il lato diagonale ha misura $0$.
2. Nella @fig:omeas-dyadic-disc con $k = 1$, perché tutti e $16$ i quadrati incontrano il disco?
3. Sia $E \subseteq \mathbb{R}^3$ misurabile con $m(E) = 5$. Calcola $m(-2E + (1, 1, 1))$.
:::
