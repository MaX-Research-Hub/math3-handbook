---
title: Un criterio con un grafo finito
source: content/G17-geometric-group-theory/08-property-t/05-kazh-zuk.md
source_hash: "e1f89683"
translator: agent
reviewed_by: ""
---

In questa sezione un calcolo finito dimostra la proprietà (T) per un gruppo infinito: gli autovalori di un grafo i cui vertici sono i generatori.

## Il grafo link

Sia $G$ un gruppo e $S$ un insieme finito e simmetrico di generatori con $1 \notin S$. Il *grafo link* $L(S)$ ha $S$ come insieme dei vertici, e un lato unisce $s$ e $t$ se $s^{-1}t \in S$. Poiché $S$ è simmetrico, questo non dipende dall'ordine di $s$ e $t$. Un lato significa che $1$, $s$, $t$ sono i vertici di un triangolo nel grafo di Cayley. Sia $n(s)$ il numero dei lati in $s$. L'operatore di media è
$$ (Af)(s) = \frac{1}{n(s)} \sum_{t \,\text{vicino a}\, s} f(t) \qquad (f \colon S \to \mathbb{C}) . $$
Con il prodotto scalare pesato $\langle f, h \rangle_n = \sum_s n(s) f(s)\overline{h(s)}$ si ha
$$ \langle (1 - A)f, f \rangle_n = \sum_s n(s)|f(s)|^2 - \sum_{(s,t)} f(t)\overline{f(s)} = \sum_{\{s, t\}} |f(s) - f(t)|^2 , $$ {#eq:kazh-link-energy}
dove $(s, t)$ percorre le coppie ordinate di vertici adiacenti e $\{s, t\}$ i lati. Quindi $1 - A$ è autoaggiunto rispetto a questo prodotto scalare, e i suoi autovalori sono $\geq 0$. Se $L(S)$ è connesso, all'autovalore $0$ corrispondono solo le funzioni costanti. In questo caso sia $\lambda_1$ il più piccolo autovalore positivo.

::: theorem thm:kazh-zuk (Un criterio spettrale)
Sia $S$ un insieme finito e simmetrico che genera $G$, con $1 \notin S$. Supponi che $L(S)$ abbia almeno un lato e sia connesso, e che $\lambda_1 > \frac12$. Allora $G$ ha la proprietà (T), e $(S, \varepsilon)$ è una coppia di Kazhdan per
$$ \varepsilon = \sqrt{2\Big( 2 - \frac{1}{\lambda_1} \Big)} . $$ {#eq:kazh-zuk-constant}
:::

Questo è il **criterio di Żuk**. Con il numero $\frac{2}{\sqrt3}(2 - \frac{1}{\lambda_1})$, che non è maggiore, si trova in [@zuk2003]. La forma con l'@eq:kazh-zuk-constant si trova in [@bekka2008, Teorema 5.6.1]. Per la dimostrazione serve un lemma che useremo di nuovo nella Sezione 8.8.

::: lemma lem:kazh-gap (Da una disuguaglianza a un gap)
Sia $T$ un operatore autoaggiunto limitato su $\mathcal{H}$ con $\langle Tv, v \rangle \geq 0$ per ogni $v$, e sia $c > 0$. Se $\|Tv\|^2 \geq c\,\langle Tv, v \rangle$ per ogni $v$, allora
$$ \langle Tv, v \rangle \geq c\,\|v\|^2 \qquad \text{per ogni } v \perp \ker T . $$
:::

::: proof
Sia $R$ la radice quadrata positiva di $T$ (@prop:gelf-square-root). Allora $\|Rv\|^2 = \langle Tv, v \rangle$, quindi $\ker R = \ker T$. Per un vettore $v = Ru$ si ha
$$ \langle Tv, v \rangle = \langle TRu, Ru \rangle = \langle Tu, R^2u \rangle = \|Tu\|^2 \geq c\,\langle Tu, u \rangle = c\,\|Ru\|^2 = c\,\|v\|^2 . $$
I vettori $Ru$ sono densi nel complemento ortogonale di $\ker R$ (@prop:sptr-kernel-range), e tutti e due i membri sono continui in $v$.
:::

::: proof
(dimostrazione del @thm:kazh-zuk) Sia $\pi$ una rappresentazione unitaria di $G$ su $\mathcal{H}$. Sia $N = \sum_s n(s)$.

*Passo 1: funzioni a valori in $\mathcal{H}$.* Per $f \colon S \to \mathcal{H}$ sia $m = \frac1N \sum_s n(s)f(s)$ la media pesata. Allora
$$ \sum_{\{s,t\}} \|f(s) - f(t)\|^2 \geq \lambda_1 \sum_s n(s)\|f(s) - m\|^2 = \lambda_1 \Big( \sum_s n(s)\|f(s)\|^2 - N\|m\|^2 \Big) . $$ {#eq:kazh-poincare}
Per le funzioni a valori in $\mathbb{C}$ questo vale per l'@eq:kazh-link-energy, poiché $f - m$ è ortogonale alle costanti, e lì $1 - A \geq \lambda_1$. In generale prendi una base ortonormale dello spazio generato dai valori di $f$ e somma le disuguaglianze per le coordinate.

*Passo 2: l'orbita di un vettore.* Sia $v \in \mathcal{H}$ e $f(s) = \pi(s)v$. La media è $m = Mv$ per l'operatore $M = \frac1N \sum_s n(s)\pi(s)$. Per $u \in S$ conta le coppie ordinate $(s, t)$ di vertici adiacenti con $s^{-1}t = u$. Corrispondono agli $s \in S$ con $su \in S$. Poni $r = s^{-1}$. Allora $r$ percorre gli elementi di $S$ con $u^{-1}r \in S$, cioè i vertici adiacenti a $u$. Quindi ci sono $n(u)$ coppie. L'applicazione $r \mapsto u^{-1}r$ manda i vertici adiacenti a $u$ in quelli adiacenti a $u^{-1}$, quindi $n(u^{-1}) = n(u)$, e $M$ è autoaggiunto. Per ogni coppia di questo tipo $\|\pi(s)v - \pi(t)v\| = \|v - \pi(u)v\|$. Un lato corrisponde a due coppie ordinate, quindi
$$ \sum_{\{s,t\}} \|\pi(s)v - \pi(t)v\|^2 = \frac12 \sum_{u \in S} n(u)\|v - \pi(u)v\|^2 = N\big( \|v\|^2 - \langle Mv, v \rangle \big) . $$ {#eq:kazh-zuk-count}
L'operatore $T = 1 - M$ è autoaggiunto, e per l'@eq:kazh-zuk-count $\langle Tv, v \rangle \geq 0$. Ora $\|v\|^2 - \|Mv\|^2 = 2\langle Tv, v \rangle - \|Tv\|^2$. Sostituisci tutto nell'@eq:kazh-poincare e dividi per $N$:
$$ \langle Tv, v \rangle \geq \lambda_1 \big( 2\langle Tv, v \rangle - \|Tv\|^2 \big) , \qquad \text{quindi} \qquad \|Tv\|^2 \geq c\,\langle Tv, v \rangle \quad \text{con } c = 2 - \frac{1}{\lambda_1} . $$

*Passo 3: la coppia.* Qui $c > 0$, poiché $\lambda_1 > \frac12$. Per l'@eq:kazh-zuk-count
$$ \langle Tv, v \rangle = \frac{1}{2N} \sum_{s \in S} n(s)\|\pi(s)v - v\|^2 \leq \frac12 \max_{s \in S} \|\pi(s)v - v\|^2 . $$
Tutti gli $n(s)$ sono positivi e $S$ genera $G$, quindi $\ker T$ è lo spazio dei vettori fissi. Se è $0$, allora per il @lem:kazh-gap $\langle Tv, v \rangle \geq c\|v\|^2$ per ogni $v$. Quindi qualche $s \in S$ sposta $v$ di almeno $\sqrt{2c}\,\|v\|$.
:::

::: example ex:kazh-zuk-first (Due verifiche della costante)
*Un gruppo finito.* Sia $G$ un gruppo con $m \geq 3$ elementi e sia $S = G \setminus \{ 1 \}$. Allora $L(S)$ è il grafo completo con $m - 1$ vertici, e $\lambda_1 = \frac{m - 1}{m - 2}$. Ottieni $\varepsilon^2 = 2\big( 2 - \frac{m-2}{m-1} \big) = \frac{2m}{m - 1}$. Questo è il numero ottimale della @prop:kazh-finite. Quindi nessuna formula migliore in $\lambda_1$ vale per tutti i grafi.

*Gli interi.* Sia $G = \mathbb{Z}$ e $S = \{ -2, -1, 1, 2 \}$. Il grafo link è il cammino $-2, -1, 1, 2$, e il suo $\lambda_1$ è esattamente $\frac12$. Il gruppo non ha la proprietà (T). Quindi non possiamo sostituire la condizione $\lambda_1 > \frac12$ con $\lambda_1 \geq \frac12$ [@bekka2008, Remark 5.6.2].
:::

## Relazioni di lunghezza tre

Da una presentazione non si vedono subito quali prodotti di generatori sono generatori, né se due generatori sono uguali nel gruppo. Ora definiamo un grafo a partire dalle relazioni, con lettere formali.

Sia $X$ un insieme finito e sia $R$ un elenco finito di parole $xyz$ di lunghezza $3$ nelle lettere $X \sqcup X^{-1}$. Supponi che siano ciclicamente ridotte: due lettere che si seguono nell'ordine ciclico $x, y, z, x$ non sono mai inverse. Sia $L(X, R)$ il grafo con i $2|X|$ vertici $X \sqcup X^{-1}$ in cui ogni parola $xyz$ dell'elenco dà tre lati:
$$ \{ x^{-1}, y \} , \qquad \{ y^{-1}, z \} , \qquad \{ z^{-1}, x \} . $$
Due vertici possono avere più lati tra loro, e le somme sui vertici adiacenti contano ogni lato.

::: corollary cor:kazh-triangular (Presentazioni con relazioni di lunghezza tre)
Sia $G = \langle X \mid R \rangle$ con $X$ e $R$ come sopra. Se $L(X, R)$ è connesso e il suo $\lambda_1$ è maggiore di $\frac12$, allora $(X, \varepsilon)$ è una coppia di Kazhdan di $G$ per il numero $\varepsilon$ dell'@eq:kazh-zuk-constant.
:::

::: proof
Sia $n(a)$ il numero dei lati nel vertice $a$. Una lettera $a$ in una posizione di una relazione dà un lato in $a$, verso l'inverso della lettera che la precede, e un lato in $a^{-1}$, verso la lettera che la segue. Quindi $n(a)$ e $n(a^{-1})$ sono tutti e due uguali al numero delle posizioni delle lettere $a$ e $a^{-1}$ nell'elenco. Sia $\pi$ una rappresentazione unitaria di $G$. Poni $f(a) = \pi(a)v$ e $M = \frac1N \sum_a n(a)\pi(a)$ con $N = \sum_a n(a)$. Il lato tra $x^{-1}$ e $y$ della relazione $xyz$ dà
$$ \|\pi(x^{-1})v - \pi(y)v\| = \|v - \pi(xy)v\| = \|v - \pi(z^{-1})v\| = \|\pi(z)v - v\| . $$
Allo stesso modo gli altri due lati danno le lettere $x$ e $y$. Quindi la somma su tutti i lati è la somma di $\|\pi(a)v - v\|^2$ su tutte le posizioni delle lettere, e questa è $\frac12\sum_a n(a)\|\pi(a)v - v\|^2$, con $a$ in $X \sqcup X^{-1}$. Questa è l'@eq:kazh-zuk-count. Gli altri passi della dimostrazione del @thm:kazh-zuk non cambiano.
:::

## Un gruppo con sette generatori

::: example ex:kazh-seven (Il piano con sette punti)
Sia $G$ il gruppo con generatori $x_0, \dots, x_6$ e le sette relazioni $x_ix_{i+1}x_{i+3} = 1$, con indici mod $7$. La relazione di numero $i$ dà i lati
$$ \{ x_i^{-1}, x_{i+1} \} , \qquad \{ x_{i+1}^{-1}, x_{i+3} \} , \qquad \{ x_{i+3}^{-1}, x_i \} . $$
Quindi $x_j^{-1}$ è unito a $x_{j+1}$, $x_{j+2}$ e $x_{j+4}$, ogni volta con un solo lato (@fig:kazh-heawood). Chiama $x_0, \dots, x_6$ punti e chiama i tre vertici adiacenti a $x_j^{-1}$ una retta. Le differenze tra due dei numeri $1, 2, 4$ sono $1, \dots, 6$ mod $7$, ognuna una volta. Quindi due rette qualsiasi hanno esattamente un punto in comune, e due punti qualsiasi stanno su una retta: questo è il piano proiettivo con sette punti.

Sia $B$ la matrice $7 \times 7$ con elemento $1$ per un punto su una retta e $0$ altrove. Allora $BB^{\mathsf T}$ ha elemento $3$ sulla diagonale e $1$ altrove. I suoi autovalori sono $9$, una volta, e $2$, sei volte. Ora $A$ è $\frac13$ della matrice con i blocchi $B$ e $B^{\mathsf T}$ accanto alla diagonale. I suoi autovalori sono le radici quadrate degli autovalori di $\frac19BB^{\mathsf T}$, con tutti e due i segni: $\pm 1$ e $\pm\frac{\sqrt2}{3}$. Il grafo è connesso, e
$$ \lambda_1 = 1 - \frac{\sqrt2}{3} = 0.5286 > \frac12 , \qquad \varepsilon = \sqrt{2\Big( 2 - \frac{1}{\lambda_1} \Big)} = 0.4652 . $$
Quindi $G$ ha la proprietà (T). Per l'@ex:catz-seven del Capitolo 9 è infinito. Questo è il nostro primo gruppo infinito con la proprietà.

Il @cor:kazh-abelian dice che l'abelianizzazione è finita. In $\mathbb{Z}^7$ le relazioni sono le righe di una matrice circolante con determinante $24$, e $G/[G, G] \cong (\mathbb{Z}/2)^3 \times \mathbb{Z}/3$.
:::

::: figure fig:kazh-heawood {fig=g17-kazh-heawood width=0.8}
Il grafo link dei sette generatori: sette punti $x_j$ (pieni), sette rette $x_j^{-1}$ (vuoti), tre lati per ogni vertice. I tre lati spessi provengono dalla relazione $x_0x_1x_3 = 1$.
:::

Il margine è piccolo, $0.5286$ contro $0.5$, ma basta. Il numero $0.4652$ è addirittura il più grande $\varepsilon$ per i sette generatori [@bekka2008, Esempio 5.7.10]. La formula dell'articolo di Żuk dà $0.1249$. Per ogni piano proiettivo finito, in cui ogni retta ha $q + 1$ punti, il grafo dei punti e delle rette ha $\lambda_1 = 1 - \frac{\sqrt q}{q + 1} > \frac12$ (@exr:kazh-plane).

::: algorithm alg:kazh-link (Grafo link e costante)
In ingresso: il numero $k$ dei generatori e un elenco di relazioni $xyz$ nelle lettere $\pm1, \dots, \pm k$. In uscita: $\lambda_1$, e $\varepsilon$ se $\lambda_1 > \frac12$.

1. Per ogni relazione aggiungi $1$ agli elementi della matrice $W$ di tipo $2k \times 2k$ nelle posizioni $(-x, y)$, $(-y, z)$, $(-z, x)$, e nelle posizioni trasposte.
2. Sia $n(a)$ la somma della riga $a$ di $W$. Fermati se il grafo non è connesso.
3. La matrice simmetrica con elemento $W_{ab}/\sqrt{n(a)n(b)}$ ha gli stessi autovalori di $A$. Calcolali con le rotazioni di Jacobi. Sia $\mu$ il secondo più grande.
4. Restituisci $\lambda_1 = 1 - \mu$, e $\varepsilon = \sqrt{2(2 - 1/\lambda_1)}$ se $\lambda_1 > \frac12$.
:::

Il programma trova $1 - \frac{\sqrt2}{3}$ per i sette generatori con precisione $10^{-10}$. Ecco il passo 1.

```go file=examples/G17/property_t/link.go region=link
// LinkGraph returns the matrix W of the link graph: W[a][b] is the number of
// the edges between a and b.
func LinkGraph(k int, relations []Relation) [][]float64 {
    w := newMatrix(2 * k)
    for _, r := range relations {
        for i := range r {
            a := vertex(-r[i], k)
            b := vertex(r[(i+1)%3], k)
            w[a][b]++
            w[b][a]++
        }
    }
    return w
}
```

Il criterio non si applica a $SL(3, \mathbb{Z})$: un gruppo per cui funziona fissa un punto anche nelle azioni su una classe più ampia di spazi, e $SL(3, \mathbb{Z})$ non lo fa [@bekka2008, Remark 5.6.2]. Per questo gruppo usiamo i suoi sottogruppi.

::: check chk:kazh-zuk
1. Calcola $L(S)$ per $G = \mathbb{Z}$ e $S = \{ -1, 1 \}$. Quale ipotesi del @thm:kazh-zuk non è soddisfatta?
2. Per quale $\lambda_1$ si ha $\varepsilon = 1$ nell'@eq:kazh-zuk-constant?
3. Trova le lettere e i lati che vengono dalla relazione $aab = 1$. Che cosa dice questa relazione sul gruppo?
:::
