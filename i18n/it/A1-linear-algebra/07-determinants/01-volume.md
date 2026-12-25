---
title: Area e volume
source: content/A1-linear-algebra/07-determinants/01-volume.md
source_hash: "744f354f"
translator: agent
reviewed_by: ""
---

Prendi due vettori $\mathbf{u} = (a, b)$ e $\mathbf{v} = (c, d)$ nel piano. Sono due lati di un parallelogramma, con un vertice nell'origine. Qual è la sua area? Il Capitolo 1 dà un modo per trovarla. Metti i vettori nello spazio come $(a, b, 0)$ e $(c, d, 0)$. Il loro [[cross-product|prodotto vettoriale]] è $(0, 0, ad - bc)$ e per la @prop:cross-orthogonal la sua lunghezza è l'area. Quindi
$$ \text{area} = |ad - bc| . $$ {#eq:area-two}
Per $\mathbf{u} = (3, 1)$ e $\mathbf{v} = (1, 2)$ l'area è $|3 \cdot 2 - 1 \cdot 1| = 5$. Puoi verificarlo con un disegno: il parallelogramma sta nel rettangolo $[0, 4] \times [0, 3]$ di area 12. Le parti del rettangolo esterne al parallelogramma sono due triangoli di area $\tfrac32$, due triangoli di area 1 e due quadrati unitari, che hanno somma 7.

## Area con segno

Il numero $ad - bc$ contiene più dell'area. Il suo segno indica l'ordine dei due lati. Ruota $\mathbf{u}$ verso $\mathbf{v}$ con un angolo minore di $180^\circ$. Se la rotazione è antioraria, come da $\mathbf{e}_1$ a $\mathbf{e}_2$, allora $ad - bc > 0$. Se la rotazione è oraria, allora $ad - bc < 0$. Scambia $\mathbf{u}$ e $\mathbf{v}$, e il numero cambia segno: $cb - da = -(ad - bc)$. La @fig:signed-area mostra un parallelogramma con i due ordini.

::: figure fig:signed-area {fig=a1-signed-area width=0.85}
Un parallelogramma con due segni. (a) Da $\mathbf{u} = (3, 1)$ a $\mathbf{v} = (1, 2)$ la rotazione è antioraria e l'area con segno è $3 \cdot 2 - 1 \cdot 1 = 5$. (b) Da $\mathbf{v}$ a $\mathbf{u}$ la rotazione è oraria e l'area con segno è $1 \cdot 1 - 2 \cdot 3 = -5$.
:::

Perché il segno segue la rotazione? Ruota entrambi i vettori dello stesso angolo, in modo che $\mathbf{u}$ punti nel verso positivo dell'asse $x$. La rotazione non cambia il numero $ad - bc$. Il suo valore assoluto è l'area, che una rotazione conserva. E mentre i vettori ruotano, il numero varia in modo continuo, quindi non può passare da $5$ a $-5$ senza attraversare 0, cosa che avviene solo per un parallelogramma piatto. Dopo la rotazione, $\mathbf{u} = (a, 0)$ con $a > 0$, e $ad - bc = ad$. Questo è positivo esattamente quando $d > 0$, cioè quando $\mathbf{v}$ sta sopra l'asse, così che la rotazione da $\mathbf{u}$ a $\mathbf{v}$ è antioraria. La @sec:volume-scaling dà la forma esatta di questo argomento in ogni dimensione.

Chiamiamo $ad - bc$ [area con segno]{.idx} della coppia ordinata $\mathbf{u}$, $\mathbf{v}$. Il segno non è un difetto: è proprio grazie al segno che quest'area si comporta bene rispetto alla somma, come mostra la sezione seguente.

## Parallelepipedi

Nello spazio, tre vettori formano una scatola dai lati obliqui. In $\mathbb{R}^n$, $n$ vettori fanno lo stesso.

::: definition def:parallelepiped (Parallelepipedo)
Siano $\mathbf{v}_1, \dots, \mathbf{v}_n$ vettori in $\mathbb{R}^n$. Il **parallelepipedo** su $\mathbf{v}_1, \dots, \mathbf{v}_n$ è l'insieme dei punti
$$ t_1 \mathbf{v}_1 + t_2 \mathbf{v}_2 + \dots + t_n \mathbf{v}_n \quad \text{con } 0 \le t_i \le 1 \text{ per ogni } i . $$
I vettori $\mathbf{v}_i$ sono i suoi [spigoli]{.idx} nell'origine.
:::

::: lean def:parallelepiped
:::

Per $n = 2$ il parallelepipedo è il parallelogramma su due vettori, e per $n = 1$ è il segmento da 0 a $v_1$. Per $\mathbf{e}_1, \dots, \mathbf{e}_n$ è il [cubo unitario]{.idx}, l'insieme dei punti con tutte le coordinate comprese tra 0 e 1. Se uno dei vettori è una combinazione degli altri, il parallelepipedo è piatto: sta in uno spazio più piccolo, come un parallelogramma con due lati paralleli che sta su una retta.

In $\mathbb{R}^3$, il Capitolo 1 ha trovato il volume. Il [[triple-product|prodotto misto]] $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$ è il volume del parallelepipedo su $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$, a meno del segno, e la @prop:triple-product lo dà come somma di sei prodotti di coordinate. La @fig:parallelepiped mostra un esempio. Il segno indica di nuovo un ordine: è positivo quando $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ puntano come $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$, nell'ordine della regola della mano destra.

::: figure fig:parallelepiped {fig=a1-parallelepiped width=0.5}
Il parallelepipedo su $\mathbf{u} = (2, 0, 0)$, $\mathbf{v} = (1, 2, 0)$ e $\mathbf{w} = (0.5, 0.5, 1.5)$. La base su $\mathbf{u}$ e $\mathbf{v}$ ha area 4, l'altezza di $\mathbf{w}$ sulla base è 1.5, e il volume è $4 \cdot 1.5 = 6$, il prodotto misto $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$.
:::

::: example ex:area-triangle (L'area di un triangolo)
Trova l'area del triangolo con vertici $P = (1, 1)$, $Q = (4, 2)$ e $R = (2, 5)$. Due lati uscenti da $P$ sono $\overrightarrow{PQ} = (3, 1)$ e $\overrightarrow{PR} = (1, 4)$. Il parallelogramma costruito su di essi ha area con segno $3 \cdot 4 - 1 \cdot 1 = 11$, e il triangolo è la sua metà. L'area è $\tfrac{11}{2}$. Il segno è positivo, quindi i vertici $P$, $Q$, $R$ si susseguono in senso antiorario.
:::

## Tre proprietà del volume

Vogliamo un volume con segno per $n$ vettori in $\mathbb{R}^n$, per ogni $n$. Formule come $ad - bc$ non dicono come andare avanti, quindi cerchiamo piuttosto delle proprietà. Scrivi $D(\mathbf{u}, \mathbf{v}) = ad - bc$ per l'area con segno. Saltano all'occhio tre proprietà.

Prima, il quadrato unitario ha area 1: $D(\mathbf{e}_1, \mathbf{e}_2) = 1$.

Seconda, se moltiplichiamo un lato per un numero $t$, l'area viene moltiplicata per $t$: $D(t\mathbf{u}, \mathbf{v}) = t\, D(\mathbf{u}, \mathbf{v})$. Per $t > 0$ la base cresce di un fattore $t$ e l'altezza resta la stessa. Per $t < 0$ il lato cambia anche verso, e il segno cambia. Lo stesso vale per il secondo lato.

Terza, se i due lati sono uguali, il parallelogramma è piatto: $D(\mathbf{u}, \mathbf{u}) = 0$.

Una quarta proprietà segue da queste e da un'altra regola della sezione seguente, ma puoi vederla anche direttamente. Aggiungi un multiplo di un lato all'altro. Il parallelogramma cambia forma, ma non area: $D(\mathbf{u}, \mathbf{v} + t\mathbf{u}) = D(\mathbf{u}, \mathbf{v})$. Il nuovo parallelogramma ha la stessa base $\mathbf{u}$, e la punta di $\mathbf{v} + t\mathbf{u}$ sta sulla retta per la punta di $\mathbf{v}$ parallela a $\mathbf{u}$, quindi anche l'altezza è la stessa. La @fig:shear-preserves-area mostra questo [scorrimento]{.idx}. In coordinate, $a(d + tb) - b(c + ta) = ad - bc$.

::: figure fig:shear-preserves-area {fig=a1-shear-preserves-area width=0.6}
Uno scorrimento conserva l'area. I parallelogrammi su $\mathbf{u}$, $\mathbf{v}$ e su $\mathbf{u}$, $\mathbf{v} + t\mathbf{u}$ hanno la stessa base $\mathbf{u}$ e la stessa altezza 2, perché le punte di $\mathbf{v}$ e $\mathbf{v} + t\mathbf{u}$ stanno su una retta parallela a $\mathbf{u}$. Entrambi hanno area 6.
:::

Aggiungere un multiplo di una riga a un'altra riga è il passo principale dell'eliminazione. Quindi l'eliminazione non cambia l'area con segno, ed è per questo che il determinante si può calcolare con la riduzione per righe (@sec:by-elimination). Nella sezione seguente scriviamo i lati come righe di una matrice e prendiamo le proprietà come definizione del determinante, in ogni dimensione.

::: pitfall pit:triangle-half
Il determinante dà l'area del parallelogramma, non del triangolo. Un triangolo con due lati $\mathbf{u}$ e $\mathbf{v}$ ha la metà di quell'area. Nello spazio, il tetraedro su $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ ha un sesto del volume del parallelepipedo.
:::

::: pitfall pit:sign-order
L'area con segno dipende dall'ordine dei lati. Prima di confrontare due aree con segno, controlla di aver preso i lati nello stesso ordine. Per un'area, prendi il valore assoluto.
:::

::: check chk:volume
1. Trova l'area con segno del parallelogramma su $(2, 5)$ e $(1, 3)$, e su $(1, 3)$ e $(2, 5)$.
2. Dimostra che $D(\mathbf{u}, 3\mathbf{u}) = 0$ per ogni $\mathbf{u}$ nel piano, e descrivi il parallelogramma.
3. Trova il volume del parallelepipedo su $(1, 0, 0)$, $(0, 2, 0)$ e $(1, 1, 3)$.
:::
