---
title: Gruppi di numeri e di matrici
source: content/A3-groups/01-symmetries/03-grp-examples.md
source_hash: "bc3e1459"
translator: agent
reviewed_by: ""
---

I gruppi sono stati trovati in molti luoghi prima di avere un nome: nei numeri, nei resti, nelle matrici. Questa sezione raccoglie gli esempi che il resto del libro usa di continuo. Per ciascuno verifichiamo chiusura, associatività, elemento neutro e inversi.

## I numeri con addizione e moltiplicazione

Gli interi $\mathbb{Z}$, i razionali $\mathbb{Q}$, i reali $\mathbb{R}$ e i numeri complessi $\mathbb{C}$ sono gruppi abeliani con l'addizione. L'elemento neutro è $0$ e l'inverso di $a$ è $-a$. Associatività e commutatività sono regole dell'aritmetica. Questi gruppi sono infiniti.

Con la moltiplicazione, $0$ non ha inverso. Escludiamolo. I razionali non nulli $\mathbb{Q}^\times$, i reali non nulli $\mathbb{R}^\times$ e i numeri complessi non nulli $\mathbb{C}^\times$ sono gruppi abeliani con la moltiplicazione, con elemento neutro $1$ e inverso $1/a$. Il prodotto di due numeri non nulli è non nullo, quindi la chiusura vale. I reali positivi $\mathbb{R}_{>0}$ formano anch'essi un gruppo con la moltiplicazione, così come l'insieme $\{1, -1\}$. Gli interi non nulli no: $2$ non ha inverso tra loro.

## Gli interi modulo n

Sia $n \geq 1$. F1 ha costruito l'insieme $\mathbb{Z}_n$ delle classi di resto $[0], [1], \dots, [n - 1]$ degli interi modulo $n$ (@def:residue-class), e ha mostrato che le regole
$$ [a] + [b] = [a + b], \qquad [a] \cdot [b] = [ab] $$
non dipendono dai rappresentanti (@ex:rel-addition-mod-n). In questo libro scriviamo $\mathbb{Z}/n$ per questo insieme. Spesso omettiamo le parentesi quadre e scriviamo la classe $[a]$ come il numero $a$ in $\{0, 1, \dots, n - 1\}$.

::: example ex:grp-integers-mod-n (Il gruppo Z/n)
Le classi modulo $n$ formano un gruppo abeliano di ordine $n$ con l'addizione. Associatività e commutatività valgono perché valgono per i rappresentanti: $([a] + [b]) + [c] = [(a + b) + c] = [a + (b + c)] = [a] + ([b] + [c])$. L'elemento neutro è $[0]$ e l'inverso di $[a]$ è $[-a] = [n - a]$. La somma di due classi è il resto della somma nella divisione per $n$.
:::

Su un orologio, le ore formano $\mathbb{Z}/12$: otto ore dopo le 7 sono le 3, poiché $7 + 8 = 15 = 12 + 3$. La @fig:grp-clock rappresenta questa somma. Il gruppo $\mathbb{Z}/12$ è il gruppo delle dodici rotazioni che portano la lancetta di un orologio da un'ora a un'altra. Le rotazioni del triangolo nella @sec:grp-symmetries si comportano come $\mathbb{Z}/3$ nello stesso modo.

::: figure fig:grp-clock {fig=a3-grp-clock width=0.4}
Il gruppo $\mathbb{Z}/12$ come orologio. Per sommare 8 a 7, fai otto passi in senso orario da 7: l'arco finisce a 3, quindi $7 + 8 = 3$ in $\mathbb{Z}/12$.
:::

Con la moltiplicazione, $\mathbb{Z}/n$ non è un gruppo per $n \geq 2$: la classe $[0]$ non ha inverso, poiché $[0][b] = [0] \neq [1]$. Altre classi possono non avere inverso. In $\mathbb{Z}/6$ la classe $[2]$ non ne ha nessuno, poiché $2b$ è pari e non è mai $1$ più di un multiplo di $6$. F1 ha trovato quali classi hanno inversi: quelle dei numeri primi con $n$ (@prop:inverse-mod-n).

::: definition def:grp-units-mod-n (Il gruppo delle unità modulo n)
Sia $n \geq 2$. Il **gruppo delle unità** modulo $n$ è l'insieme
$$ U(n) = \{ [a] \in \mathbb{Z}/n : \gcd(a, n) = 1 \} $$
con il prodotto $[a][b] = [ab]$. I suoi elementi sono le [unità]{.idx} modulo $n$.
:::

La condizione $\gcd(a, n) = 1$ non dipende dal rappresentante $a$ della classe. Infatti, se $a' = a + kn$, un divisore comune di $a'$ e $n$ divide $a$, e vale anche il viceversa.

::: proposition prop:grp-units-group (Le unità formano un gruppo)
Per $n \geq 2$, $U(n)$ è un gruppo abeliano di ordine $\varphi(n)$, dove $\varphi$ è la funzione di Eulero.
:::

::: proof
Per la @prop:inverse-mod-n, $U(n)$ è l'insieme delle classi $[a]$ che hanno un inverso modulo $n$: una classe $[x]$ con $[a][x] = [1]$. Chiusura: se $[a]$ e $[b]$ hanno gli inversi $[x]$ e $[y]$, allora $[ab][yx] = [a(by)x] = [ax] = [1]$, quindi $[ab]$ ha un inverso e appartiene a $U(n)$. Associatività e commutatività valgono perché valgono per i rappresentanti. La classe $[1]$ appartiene a $U(n)$ ed è l'elemento neutro. L'inverso $[x]$ di $[a]$ ha inverso $[a]$, quindi $[x]$ appartiene a $U(n)$. Infine, le classi in $U(n)$ sono le classi dei numeri $k$ con $1 \leq k \leq n$ e $\gcd(k, n) = 1$. Poiché $n \geq 2$, il numero $n$ stesso non è primo con $n$, quindi questi $k$ sono distinti modulo $n$, e sono $\varphi(n)$ (@def:euler-phi).
:::

Per esempio $U(10) = \{1, 3, 7, 9\}$, di ordine $\varphi(10) = 4$, e $3 \cdot 7 = 21 = 1$, quindi $3$ e $7$ sono inversi. Per un primo $p$, ogni classe non nulla è un'unità, e $U(p)$ ha ordine $p - 1$. La @fig:grp-units-table mostra la tabella di $U(15)$, di ordine $\varphi(15) = 8$.

::: figure fig:grp-units-table {fig=a3-grp-units-table width=0.6}
La tabella di $U(15)$. L'elemento nella riga $a$ e nella colonna $b$ è $ab$ modulo 15. Ogni riga e ogni colonna contiene ogni unità una volta. L'$1$ cerchiato nella riga $a$ si trova nella colonna di $a^{-1}$; per esempio $2 \cdot 8 = 16 = 1$. I colori danno l'ordine dell'elemento, definito nella @sec:grp-order: grigio per $1$, blu per $2$, arancione per $4$.
:::

## Le matrici

In A1 hai moltiplicato e invertito matrici. Le matrici invertibili di una data dimensione formano il gruppo più usato fuori dalla teoria dei numeri.

::: definition def:grp-general-linear (Gruppo lineare generale)
Sia $F$ un campo e $n \geq 1$. Il **gruppo lineare generale** $\mathrm{GL}_n(F)$ è l'insieme delle matrici invertibili $n \times n$ a coefficienti in $F$, con il prodotto tra matrici.
:::

Il prodotto di due matrici invertibili è invertibile, con $(AB)^{-1} = B^{-1}A^{-1}$ (@prop:inverse-product). Il prodotto tra matrici è associativo (@prop:product-rules). La matrice identità $I_n$ è l'elemento neutro del gruppo, e la matrice inversa $A^{-1}$ è l'inverso. Quindi $\mathrm{GL}_n(F)$ è un gruppo. Per $n = 1$ è $F^\times$, gli elementi non nulli di $F$ con la moltiplicazione. Per $n \geq 2$ non è abeliano. Per esempio, su qualsiasi campo,
$$ \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix} . $$

Una matrice è invertibile esattamente quando il suo determinante non è zero (@thm:det-invertible). Il determinante di un prodotto è il prodotto dei determinanti (@thm:det-product). Quindi le matrici di determinante $1$ sono chiuse per prodotti e inversi, e formano anch'esse un gruppo, il [gruppo lineare speciale]{.idx} $\mathrm{SL}_n(F)$. Le matrici reali ortogonali $n \times n$ formano il [gruppo ortogonale]{.idx} $\mathrm{O}(n)$: per la @prop:orth-matrix-group, prodotti e inversi di matrici ortogonali sono ortogonali. Nel piano, $\mathrm{O}(2)$ è formato dalle rotazioni attorno all'origine e dalle riflessioni rispetto a rette per l'origine (@prop:orth-two-by-two). Queste conservano le distanze, e la @sec:grp-dihedral trova tra loro le simmetrie di un poligono regolare.

Sul campo $\mathbb{F}_2$ con due elementi, $\mathrm{GL}_2(\mathbb{F}_2)$ è finito. Una matrice $2 \times 2$ su $\mathbb{F}_2$ è invertibile quando le sue colonne sono non nulle e diverse. Ci sono $3$ scelte per la prima colonna e $2$ per la seconda, quindi $|\mathrm{GL}_2(\mathbb{F}_2)| = 6$. L'@exr:grp-gl2-f2 mostra che questo gruppo ha la stessa tabella delle simmetrie di un triangolo.

## Il gruppo della circonferenza

I numeri complessi di modulo $1$ stanno sulla circonferenza goniometrica. Poiché $|zw| = |z||w|$, il prodotto di due di essi ha modulo $1$, così come $1/z = \bar z$. Quindi formano un gruppo abeliano con la moltiplicazione, il [gruppo della circonferenza]{.idx}
$$ \mathbb{T} = \{ z \in \mathbb{C} : |z| = 1 \} . $$
Scrivi $z = \cos\theta + i \sin\theta$. Allora moltiplicare per $z$ ruota il piano dell'angolo $\theta$, e moltiplicare due numeri scritti così somma gli angoli. Quindi $\mathbb{T}$ è il gruppo delle rotazioni del piano attorno all'origine.

Dentro $\mathbb{T}$ si trovano le radici dell'unità. Le radici $n$-esime dell'unità, cioè le soluzioni di $z^n = 1$, sono i numeri $\zeta^k$ per $k = 0, 1, \dots, n - 1$, dove $\zeta = \cos(2\pi/n) + i \sin(2\pi/n)$. Il prodotto di due radici $n$-esime dell'unità è ancora una di esse, e lo è anche l'inverso, quindi formano un gruppo di ordine $n$ (@fig:grp-roots-of-unity). La moltiplicazione per $\zeta$ ruota il piano di $360/n$ gradi e trasforma in sé l'$n$-gono regolare di vertici $\zeta^k$.

::: figure fig:grp-roots-of-unity {fig=a3-grp-roots-of-unity width=0.45}
Le radici seste dell'unità $1, \zeta, \dots, \zeta^5$ con $\zeta = \cos 60^\circ + i \sin 60^\circ$. Sono i vertici di un esagono regolare. La moltiplicazione per $\zeta$ porta ciascuna al vertice successivo (frecce), e $\zeta^6 = 1$.
:::

## Il gruppo di Klein a quattro elementi

Un rettangolo che non è un quadrato ha quattro simmetrie: l'identità $e$, la rotazione $h$ di $180$ gradi, la riflessione $a$ rispetto all'asse orizzontale e la riflessione $b$ rispetto all'asse verticale. La sua tabella è:

| | $e$ | $a$ | $b$ | $h$ |
| --- | --- | --- | --- | --- |
| $e$ | $e$ | $a$ | $b$ | $h$ |
| $a$ | $a$ | $e$ | $h$ | $b$ |
| $b$ | $b$ | $h$ | $e$ | $a$ |
| $h$ | $h$ | $b$ | $a$ | $e$ |

Ogni elemento è il proprio inverso, e il prodotto di due elementi diversi da $e$ è il terzo. Riflettere rispetto a entrambi gli assi, in qualsiasi ordine, ruota il rettangolo di $180$ gradi.

::: definition def:grp-klein-four (Il gruppo di Klein a quattro elementi)
Il **gruppo di Klein a quattro elementi** $V_4$ è il gruppo $\{e, a, b, c\}$ di ordine 4 in cui $a^2 = b^2 = c^2 = e$ e il prodotto di due qualsiasi tra $a$, $b$, $c$ è il terzo.
:::

La tabella qui sopra è la tabella di $V_4$, con $c = h$. Un'altra copia è $U(8) = \{1, 3, 5, 7\}$: qui $3^2 = 9 = 1$, $5^2 = 25 = 1$, $7^2 = 49 = 1$, e $3 \cdot 5 = 15 = 7$. Una terza copia è l'insieme delle matrici diagonali $2 \times 2$ a elementi $\pm 1$. Il gruppo di ordine 4 in cui un singolo elemento genera tutti gli altri, come $\mathbb{Z}/4$, ha una tabella diversa, e la @sec:grp-isomorphic rende precisa questa differenza.

::: check chk:grp-examples
1. Elenca gli elementi di $U(12)$ e trova l'inverso di ciascuno.
2. L'insieme delle matrici reali $2 \times 2$ di determinante $2$ è un gruppo con il prodotto?
3. Quali tra $1$, $-1$, $i$, $-i$ sono radici quarte dell'unità? Formano un gruppo con la moltiplicazione?
:::
