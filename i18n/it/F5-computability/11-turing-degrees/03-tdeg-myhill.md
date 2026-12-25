---
title: Il teorema di isomorfismo di Myhill
source: content/F5-computability/11-turing-degrees/03-tdeg-myhill.md
source_hash: "65d0cad9"
translator: agent
reviewed_by: ""
---

Due insiemi che sono $1$-equivalenti differiscono solo per una rinumerazione degli elementi, e la rinumerazione è calcolabile. La dimostrazione è l'«avanti e indietro» di F2 (@thm:dfn-cantor), con le riduzioni al posto dell'ordine.

Un *isomorfismo calcolabile* da $A$ a $B$ è una biiezione calcolabile $h \colon \mathbb{N} \to \mathbb{N}$ tale che $x \in A \iff h(x) \in B$ per ogni $x$. Anche la sua inversa è calcolabile: per trovare $h^{-1}(y)$, cerca l'$x$ con $h(x) = y$.

::: theorem thm:tdeg-myhill-isomorphism (Teorema di isomorfismo di Myhill) {lean="none: the proof builds the isomorphism by a back and forth construction, and it is long"}
Se $A \le_1 B$ e $B \le_1 A$, allora esiste un isomorfismo calcolabile da $A$ a $B$.
:::

::: proof
Sia $f$ una riduzione iniettiva di $A$ in $B$, e sia $g$ una riduzione iniettiva di $B$ in $A$. Costruiamo funzioni finite e iniettive $h_0 \subseteq h_1 \subseteq \cdots$ con $x \in A \iff h_k(x) \in B$ per ogni $x$ nel dominio. Sia $h_0 = \emptyset$.

*Avanti.* Al passo $2n + 1$, sia $x$ il più piccolo numero fuori dal dominio di $h = h_{2n}$. Poniamo $x_0 = x$ e $y_0 = f(x_0)$. Finché $y_j$ è nell'immagine di $h$, poniamo $x_{j + 1} = h^{-1}(y_j)$ e $y_{j + 1} = f(x_{j + 1})$. Per ogni $j$, $x \in A \iff y_j \in B$: ciò vale per $j = 0$ perché $f$ è una riduzione, e $y_j \in B \iff x_{j + 1} \in A \iff y_{j + 1} \in B$ per la proprietà di $h$ e di $f$. I numeri $x_0, x_1, \dots$ sono distinti. Altrimenti prendiamo il più piccolo $j$ tale che $x_j = x_i$ per un certo $i < j$. Allora $i \ge 1$, poiché $x_0$ è fuori dal dominio e $x_j$ ci è dentro. Quindi $y_{i - 1} = h(x_i) = h(x_j) = y_{j - 1}$, e $x_{i - 1} = x_{j - 1}$ perché $f$ è iniettiva, contro la scelta di $j$. Il dominio di $h$ è finito, quindi qualche $y_m$ è fuori dall'immagine. Poniamo $h_{2n + 1} = h \cup \{ (x, y_m) \}$.

*Indietro.* Al passo $2n + 2$, fai lo stesso con $B$, $A$, $g$ e $h^{-1}$ per il più piccolo numero fuori dall'immagine di $h_{2n + 1}$.

Sia $h$ l'unione delle $h_k$. Come nel @thm:dfn-cantor, il passo $2n + 1$ mette $0, \dots, n$ nel dominio e il passo $2n + 2$ mette $0, \dots, n$ nell'immagine. Quindi $h$ è una biiezione con $x \in A \iff h(x) \in B$. È calcolabile: per trovare $h(x)$, esegui i passi fino al passo $2x + 1$.
:::

Il passo avanti segue una catena. In Go si legge così, dove `inv` è l'inversa di $h$:

```go file=examples/F5/priority/simple.go region=forth
y := f(x)
chain := []int{y}
for {
    x1, used := inv[y]
    if !used {
        break
    }
    y = f(x1) // h(x1) was the old y; now y = f(x1), and x1 ∈ A ⟺ y ∈ B ⟺ x ∈ A
    chain = append(chain, y)
}
```

Siano $A$ l'insieme dei numeri pari e $B$ quello dei multipli di $3$. Le funzioni `F`, $f(x) = x + \lfloor x / 2 \rfloor$, e `G`, $g(y) = 2y$ se $3 \mid y$ e $g(y) = 2y + 1$ altrimenti, sono riduzioni iniettive. La @fig:tdeg-back-and-forth mostra i primi $10$ passi di `BackForth`. Al passo $3$ il valore $f(1) = 1$ è già occupato, poiché il passo $2$ ha associato $h(3) = 1$. Quindi la catena prosegue con $f(3) = 4$, e $h(1) = 4$.

::: figure fig:tdeg-back-and-forth {fig=f5-tdeg-back-and-forth width=1.0}
I primi $10$ passi di `BackForth` per i numeri pari (in alto, colorati) e i multipli di $3$ (in basso, colorati). Le linee continue sono passi avanti, quelle tratteggate passi indietro, e ogni linea porta il numero del passo. Il passo $3$ segue la catena $f(1) = 1 = h(3)$, $f(3) = 4$.
:::

::: proposition prop:tdeg-creative-iso (Tutti gli insiemi creativi sono copie di $K$) {lean="none: the proof needs Myhill's theorems, which this library has not stated yet"}
Ogni insieme creativo è isomorfo in modo calcolabile a $K$. In particolare ciò vale per $K_0$ e per $\mathrm{Thm}_T$ della @prop:tdeg-theory-creative.
:::

::: proof
Sia $C$ creativo. Allora $K \le_1 C$ per il @thm:tdeg-myhill-creative, e $C \le_1 K$, poiché $C$ è r.e. (@exr:rice-k-complete). Applichiamo il @thm:tdeg-myhill-isomorphism.
:::

::: check chk:tdeg-myhill
1. Trova un isomorfismo calcolabile dai numeri pari ai numeri dispari.
2. Perché il passo avanti richiede che $f$ sia iniettiva?
3. $\{ 0 \}$ e $\{ 0, 1 \}$ sono isomorfi in modo calcolabile?
:::
