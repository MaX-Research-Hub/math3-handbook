---
title: Il teorema generale del funtore aggiunto
source: content/F6-category-theory/07-adjoint-functor-theorems/03-aft-general.md
source_hash: "b6030b96"
translator: agent
reviewed_by: ""
---

Questa sezione mette insieme le due precedenti. Un aggiunto sinistro in $X$ è un oggetto iniziale di una categoria costruita a partire da $X$ e da $G$. Quando $G$ conserva i limiti questa categoria è completa e la condizione dell'insieme delle soluzioni le dà un insieme debolmente iniziale.

## Categorie comma

::: definition def:aft-comma (Categoria comma)
Sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore e sia $X$ un oggetto di $\mathcal{C}$. La **categoria comma** $(X \downarrow G)$ ha come oggetti le coppie $(A, a)$ formate da un oggetto $A$ di $\mathcal{D}$ e un morfismo $a \colon X \to G(A)$. Un morfismo $(A, a) \to (B, b)$ è un morfismo $h \colon A \to B$ di $\mathcal{D}$ tale che $G(h) \circ a = b$. Composizione e identità sono quelle di $\mathcal{D}$.
:::

::: lean def:aft-comma
:::

Il funtore $(A, a) \mapsto A$ è il funtore dimenticante da $(X \downarrow G)$ a $\mathcal{D}$. L'insieme Hom da $(A, a)$ a $(B, b)$ è un sottoinsieme di $\mathcal{D}(A, B)$, quindi $(X \downarrow G)$ è localmente piccola. Quando $\mathcal{C} = \mathsf{Set}$ e $X = \{\ast\}$, un morfismo $\{\ast\} \to G(A)$ è un elemento di $G(A)$. Allora $(\{\ast\} \downarrow G)$ è la categoria degli elementi $\operatorname{el}(G)$ della @def:yon-elements. In generale, $(X \downarrow G) = \operatorname{el}(\mathcal{C}(X, G(-)))$. Seguono tre casi particolari.

1. Sia $U \colon \mathsf{Grp} \to \mathsf{Set}$ il funtore dimenticante e sia $S$ un insieme. Un oggetto di $(S \downarrow U)$ è un gruppo $H$ con un'applicazione $f \colon S \to H$, e un morfismo è un omomorfismo che commuta con le applicazioni da $S$.
2. Sia $G \colon Q \to P$ un'applicazione monotona tra insiemi parzialmente ordinati, vista come funtore. Per $x \in P$, la categoria comma $(x \downarrow G)$ è l'insieme $\{ y \in Q : x \le G(y) \}$ con l'ordine di $Q$.
3. Sia $I \colon \mathsf{CHaus} \to \mathsf{Top}$ l'inclusione della sottocategoria piena degli spazi compatti di Hausdorff e sia $X$ uno spazio. Un oggetto di $(X \downarrow I)$ è uno spazio compatto di Hausdorff $K$ con un'applicazione continua $X \to K$.

::: lemma lem:aft-comma-initial (Le frecce universali sono oggetti iniziali)
Una coppia $(A, \eta)$ è una freccia universale da $X$ a $G$ esattamente quando è un oggetto iniziale di $(X \downarrow G)$. Quindi $G$ ha un aggiunto sinistro esattamente quando $(X \downarrow G)$ ha un oggetto iniziale per ogni oggetto $X$ di $\mathcal{C}$.
:::

::: proof
Per la @def:adj-universal-arrow, $(A, \eta)$ è universale quando ogni oggetto $(Y, f)$ di $(X \downarrow G)$ ha esattamente un $h \colon A \to Y$ con $G(h) \circ \eta = f$. Questi $h$ sono i morfismi $(A, \eta) \to (Y, f)$, quindi ciò afferma che $(A, \eta)$ è iniziale. La seconda affermazione segue dal @thm:adj-universal-arrows.
:::

::: lean lem:aft-comma-initial
:::

::: lemma lem:aft-comma-complete (Le categorie comma sono complete)
Sia $\mathcal{D}$ completa e sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore che conserva i limiti. Allora $(X \downarrow G)$ è completa per ogni oggetto $X$ di $\mathcal{C}$, e il suo funtore dimenticante verso $\mathcal{D}$ conserva i limiti.
:::

::: proof
Sia $K \colon J \to (X \downarrow G)$ un diagramma con $J$ piccola, con $K(j) = (A_j, a_j)$. Sia $(L, p)$ un limite del diagramma $j \mapsto A_j$ in $\mathcal{D}$. Poiché $G$ conserva i limiti, $(G(L), G(p))$ è un limite di $j \mapsto G(A_j)$. Per ogni $u \colon j \to j'$ in $J$, $K(u)$ è un morfismo della categoria comma, quindi $G(K(u)) \circ a_j = a_{j'}$. Quindi gli $a_j$ formano un cono da $X$, ed esiste esattamente un $\ell \colon X \to G(L)$ con $G(p_j) \circ \ell = a_j$ per ogni $j$. Allora ogni $p_j$ è un morfismo $(L, \ell) \to (A_j, a_j)$, e questi formano un cono su $K$.

Sia $(B, b)$ un oggetto con un cono di morfismi $q_j \colon (B, b) \to (A_j, a_j)$. I $q_j$ formano un cono su $j \mapsto A_j$ in $\mathcal{D}$, quindi esiste esattamente un $m \colon B \to L$ con $p_j \circ m = q_j$ per ogni $j$. Allora $G(p_j) \circ G(m) \circ b = G(q_j) \circ b = a_j$ per ogni $j$, quindi $G(m) \circ b = \ell$ per l'unicità di $\ell$. Quindi $m$ è un morfismo $(B, b) \to (L, \ell)$, ed è l'unico con $p_j \circ m = q_j$. Quindi $(L, \ell)$ è un limite di $K$, con proiezioni $p_j$.
:::

::: lean lem:aft-comma-complete
:::

## La condizione dell'insieme delle soluzioni

Quando $\mathcal{D}$ è completa e $G$ conserva i limiti, il @lem:aft-comma-complete, il @thm:aft-initial e il @lem:aft-comma-initial forniscono un aggiunto sinistro purché ogni categoria comma abbia un insieme debolmente iniziale. Questa è la condizione di Freyd.

::: definition def:aft-solution-set (Condizione dell'insieme delle soluzioni)
Un funtore $G \colon \mathcal{D} \to \mathcal{C}$ soddisfa la **condizione dell'insieme delle soluzioni** quando per ogni oggetto $X$ di $\mathcal{C}$ esiste un insieme di morfismi $f_i \colon X \to G(A_i)$, $i \in I$, con la seguente proprietà. Ogni morfismo $f \colon X \to G(Y)$ è della forma $f = G(h) \circ f_i$ per qualche $i \in I$ e qualche $h \colon A_i \to Y$. L'insieme delle coppie $(A_i, f_i)$ è un insieme delle soluzioni in $X$.
:::

::: lean def:aft-solution-set
:::

Quindi un insieme delle soluzioni in $X$ è un insieme debolmente iniziale di $(X \downarrow G)$. Il morfismo $h$ non è necessariamente unico. La @fig:aft-solution-set mostra la condizione e un caso finito di essa. Seguono quattro casi particolari.

::: figure fig:aft-solution-set {fig=f6-aft-solution-set width=0.9}
La condizione dell'insieme delle soluzioni come fattorizzazione attraverso un insieme di oggetti. A sinistra: la condizione per un funtore $G$ in un oggetto $X$. Ogni morfismo $f \colon X \to G(Y)$ si fattorizza come $f = G(h) \circ f_i$ attraverso uno dei morfismi $f_i \colon X \to G(A_i)$ dell'insieme delle soluzioni, mediante un morfismo $h \colon A_i \to Y$, tratteggiato. A destra: le applicazioni dall'insieme $\{x\}$ con un elemento al gruppo simmetrico $S_3$, una per ogni elemento di $S_3$, e il sottogruppo generato dall'immagine di ciascuna applicazione. Ogni applicazione si fattorizza attraverso l'inclusione del proprio sottogruppo, quindi i cinque sottogruppi formano un insieme delle soluzioni per le applicazioni da $\{x\}$ a $S_3$. Il programma calcola il sottogruppo generato da ogni elemento. Verifica che ce ne sono $5$, di ordini $1$, $2$, $2$, $2$ e $3$, e che l'applicazione $x \mapsto \sigma$ assume valori nel sottogruppo generato da $\sigma$.
:::

1. Quando $\mathcal{D}$ è piccola, tutte le coppie $(A, f)$ con $f \colon X \to G(A)$ formano un insieme, e questo insieme è un insieme delle soluzioni in $X$. Quindi ogni funtore da una categoria piccola soddisfa la condizione. Questo copre le applicazioni monotone tra insiemi parzialmente ordinati.
2. Se $G$ ha un aggiunto sinistro $F$, allora la sola unità $\eta_X \colon X \to G(F(X))$ è un insieme delle soluzioni in $X$, per la @def:adj-universal-arrow.
3. Per il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$, ogni applicazione $f \colon S \to H$ si fattorizza attraverso il sottogruppo $\langle f(S) \rangle$. Questi sottogruppi hanno grandezza limitata, ma formano una classe propria. La @sec:aft-free-groups sceglie un insieme di essi, a meno di isomorfismo.
4. Il funtore $G \colon \mathsf{Ord}^{\mathrm{op}} \to \mathbf{1}$ della @sec:aft-question non soddisfa la condizione. Un insieme delle soluzioni in $\ast$ sarebbe un insieme $W$ di ordinali debolmente iniziale in $\mathsf{Ord}^{\mathrm{op}}$, e la @sec:aft-initial ha mostrato che un insieme così non esiste.

## Il teorema

::: theorem thm:aft-general (Teorema generale del funtore aggiunto)
Sia $\mathcal{D}$ una categoria completa e sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore. Allora $G$ ammette un aggiunto sinistro esattamente quando $G$ conserva i limiti e soddisfa la condizione dell'insieme delle soluzioni.
:::

::: proof
Se $G$ ha un aggiunto sinistro, allora $G$ conserva i limiti per il @thm:adj-preserves-limits, e le unità danno insiemi delle soluzioni, per il secondo caso sopra.

Viceversa, supponiamo che $G$ conservi i limiti e soddisfi la condizione dell'insieme delle soluzioni, e fissiamo un oggetto $X$ di $\mathcal{C}$. Troviamo un oggetto iniziale di $(X \downarrow G)$ in quattro passi.

1. La categoria $(X \downarrow G)$ è completa e localmente piccola, per il @lem:aft-comma-complete.
2. Un insieme delle soluzioni $\{(A_i, f_i)\}$ in $X$ è un insieme debolmente iniziale di $(X \downarrow G)$. Il suo prodotto è $(P, p)$, con $P = \prod_i A_i$ e $p \colon X \to G(P)$ il morfismo con componenti $f_i$, come nella dimostrazione del @lem:aft-comma-complete.
3. Sia $(E, x)$ l'equalizzatore comune di tutti gli endomorfismi di $(P, p)$ in $(X \downarrow G)$.
4. Per la dimostrazione del @thm:aft-initial, $(E, x)$ è un oggetto iniziale di $(X \downarrow G)$.

Per il @lem:aft-comma-initial, $(E, x)$ è una freccia universale da $X$ a $G$. Poiché $X$ era arbitrario, $G$ ha un aggiunto sinistro, per il @thm:adj-universal-arrows.
:::

::: lean thm:aft-general
:::

Questo teorema è il **teorema generale del funtore aggiunto**. La dimostrazione costruisce $F(X)$ come equalizzatore in un prodotto degli oggetti di un insieme delle soluzioni. La @fig:aft-general mostra i passi e li esegue in un caso nel quale ogni passo è visibile.

::: figure fig:aft-general {fig=f6-aft-general width=0.95}
I passi della dimostrazione del teorema generale del funtore aggiunto. A sinistra: la categoria comma da $X$ a $G$. Un oggetto è un morfismo $X \to G(A)$ e un morfismo da $(A, a)$ a $(B, b)$ è un morfismo $h \colon A \to B$ tale che $G(h) \circ a = b$. Poiché $G$ conserva i limiti, il prodotto $P$ dell'insieme delle soluzioni $A_1, \dots, A_k$ è dotato del morfismo $p \colon X \to G(P)$ le cui componenti sono gli $f_i$. A destra: i quattro passi, dall'insieme delle soluzioni al prodotto $(P, p)$, da $(P, p)$ all'equalizzatore $(E, x)$ di tutti i suoi endomorfismi e da $(E, x)$ alla freccia universale $(F(X), \eta_X)$. Il programma esegue questi passi per l'inclusione $G$ degli insiemi chiusi di uno spazio in tutti i suoi sottoinsiemi, per ciascuna delle $29$ topologie su $3$ punti. Per ogni sottoinsieme $A$, l'insieme delle soluzioni è l'insieme dei chiusi che contengono $A$. Il loro prodotto è la loro intersezione, il passo all'equalizzatore non cambia nulla in un preordine e il risultato è la chiusura di $A$. Il programma verifica che il risultato è il più piccolo chiuso che contiene $A$ e che è un aggiunto sinistro di $G$.
:::

L'aggiunto sinistro è unico a meno di isomorfismo (@thm:adj-unique), quindi la costruzione non influisce sul risultato. Ma la dimostrazione mostra qualcosa di più dell'esistenza. Dimostra che $F(X)$ ammette un monomorfismo in un prodotto di oggetti dell'insieme delle soluzioni. Per i gruppi, questo afferma che il gruppo libero su $S$ è un sottogruppo di un prodotto di gruppi generato dalle immagini di $S$.

## Insiemi parzialmente ordinati

Sia $Q$ un insieme parzialmente ordinato in cui ogni sottoinsieme ha un estremo inferiore, e sia $G \colon Q \to P$ un'applicazione monotona in un insieme parzialmente ordinato $P$. Come categorie, $Q$ è completa, e $G$ conserva i limiti esattamente quando conserva tutti gli estremi inferiori. La condizione dell'insieme delle soluzioni vale per il primo caso sopra. Quindi il @thm:aft-general afferma che $G$ ha un aggiunto sinistro esattamente quando conserva tutti gli estremi inferiori. La dimostrazione dà
$$ F(x) = \bigwedge \{ y \in Q : x \le G(y) \} , $$
il prodotto nella categoria comma $(x \downarrow G)$, poiché il passo sull'equalizzatore non fa nulla. Si tratta della @prop:adj-galois-meets, con $P$ un insieme parzialmente ordinato arbitrario. Per l'inclusione degli insiemi chiusi di uno spazio in tutti i suoi sottoinsiemi, $F$ è la chiusura, come nella @fig:aft-general.

::: algorithm alg:aft-poset (Aggiunto sinistro di un'applicazione tra insiemi parzialmente ordinati finiti, per intersezioni)
1. per ogni $x \in P$
2. | sia $T_x = \{ y \in Q : x \le G(y) \}$, la categoria comma $(x \downarrow G)$
3. | sia $m$ l'estremo inferiore di $T_x$ in $Q$; se non esiste, fermati: non esiste un aggiunto sinistro
4. | se $x \not\le G(m)$, fermati: non esiste un aggiunto sinistro
5. | poni $F(x) = m$
6. controlla che $x \le G(y)$ esattamente quando $F(x) \le y$, per tutti $x$ e $y$
:::

::: lean alg:aft-poset
:::

Quando $G$ conserva gli estremi inferiori, $G(m)$ è l'estremo inferiore di $G(T_x)$, quindi $x \le G(m)$ e il passo 4 non si ferma. Allora $m$ è l'elemento minimo di $T_x$, quindi l'@alg:aft-poset restituisce la stessa applicazione dell'@alg:adj-galois. Il passo 2 richiede $O(|Q|)$ confronti per ogni $x$. Nel passo 3, `Meet` confronta ogni elemento di $Q$ con tutti gli elementi di $T_x$, il che richiede $O(|Q|^2)$ confronti. Il passo 6 richiede $O(|P| \, |Q|)$, quindi l'intero algoritmo richiede tempo $O(|P| \, |Q|^2)$. Ecco il ciclo.

```go file=examples/F6/aft/aft.go region=poset
for x := 0; x < P.N; x++ {
    var comma []int
    for y := 0; y < Q.N; y++ {
        if P.Leq[x][G[y]] {
            comma = append(comma, y)
        }
    }
    m, ok := Meet(Q, comma)
    if !ok || !P.Leq[x][G[m]] {
        return nil, false // the meet is not in the comma set
    }
    F[x] = m
}
```

La funzione `PreservesMeets` verifica l'altro lato del teorema: esamina tutti i sottoinsiemi di $Q$ e confronta $G$ di ogni estremo inferiore con l'estremo inferiore dell'immagine. I test verificano che `LeftAdjoint` riesce esattamente quando `PreservesMeets` vale, per applicazioni monotone casuali tra reticoli piccoli.

::: check chk:aft-general
1. Sia $G \colon \mathsf{Ab} \to \mathsf{Set}$ il funtore dimenticante e $S = \{a\}$. Descrivi due oggetti di $(S \downarrow G)$ e un morfismo tra loro.
2. Sia $G \colon \{0 < 1\} \to \{0 < 1 < 2\}$ l'applicazione monotona con $G(0) = 0$ e $G(1) = 2$. Calcola le categorie comma $(x \downarrow G)$ e trova l'aggiunto sinistro.
3. Nel secondo passo della dimostrazione del @thm:aft-general, perché il prodotto $(P, p)$ è calcolato dal prodotto $P$ in $\mathcal{D}$?
:::
