---
title: Successioni esatte e funtori esatti
source: content/F6-category-theory/09-abelian-categories/05-abc-exact.md
source_hash: "2696d943"
translator: agent
reviewed_by: ""
---

Questa sezione definisce le successioni esatte in una categoria abeliana e i funtori che le conservano. Un funtore può conservare l'esattezza a sinistra, a destra o su entrambi i lati. I funtori Hom sono esatti a sinistra e non necessariamente esatti a destra. Un aggiunto destro è esatto a sinistra e un aggiunto sinistro è esatto a destra.

## Successioni esatte

Sia $\mathcal{A}$ abeliana e siano $f \colon A \to B$ e $g \colon B \to C$ tali che $g f = 0$. Per il @thm:abc-coimage-image, $f = i e$ con $i \colon \operatorname{im} f \to B$ l'immagine ed $e = \bar f q$ epi. Allora $g i e = 0$, quindi $g i = 0$, e $i$ si fattorizza attraverso il nucleo $j \colon \ker g \to B$ come $i = j w$. La successione $A \to B \to C$ è esatta in $B$ quando $w$ è un isomorfismo, cioè quando $i$ è un nucleo di $g$. Una successione di più morfismi è esatta quando è esatta in ogni oggetto intermedio. In $\mathsf{Mod}_R$ ciò significa $f(A) = \ker g$, e per gli spazi vettoriali è la [[exact-sequence|successione esatta]] di A2 (@def:quo-exact-sequence).

Una [[short-exact-sequence|successione esatta breve]] è una successione esatta $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$. L'esattezza in $A$ dice che $f$ è mono, l'esattezza in $C$ dice che $g$ è epi, e l'esattezza in $B$ dice allora che $f$ è un nucleo di $g$. Per la condizione 3 della @def:abc-abelian, $g$ è anche un conucleo di $f$. Allo stesso modo, $0 \to A \to B \to C$ è esatta esattamente quando $A \to B$ è un nucleo di $B \to C$, e $A \to B \to C \to 0$ è esatta esattamente quando $B \to C$ è un conucleo di $A \to B$. Seguono tre esempi.

1. *Gruppi abeliani finiti.* La @fig:abc-exact mostra $0 \to \mathbb{Z}/4 \to \mathbb{Z}/12 \to \mathbb{Z}/3 \to 0$ e due successioni con i gruppi esterni $\mathbb{Z}/2$. In una successione esatta breve di gruppi finiti $|B| = |A| \, |C|$, poiché $C \cong B / f(A)$.
2. *Spazi vettoriali.* In $\mathsf{Vect}_K$ ogni successione esatta breve si scinde: $B \cong A \oplus C$ (@prop:quo-split).
3. *Successioni scisse.* Per i moduli $A$ e $C$, la successione $0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$ è esatta. Le [[split-exact-sequence|successioni esatte scisse]] di A4 (@def:modh-split) sono le successioni isomorfe a questa (@thm:modh-split). La successione $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ non si scinde, poiché $\mathbb{Z}/4 \not\cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$.

Il pacchetto verifica l'esattezza di una successione di applicazioni tra gruppi abeliani finiti elencando i nuclei e le immagini.

::: algorithm alg:abc-exact (Esattezza di una successione di gruppi abeliani finiti)
1. per ogni coppia $f_k \colon A_k \to A_{k + 1}$, $f_{k + 1} \colon A_{k + 1} \to A_{k + 2}$ di applicazioni consecutive
2. | sia $I = \{f_k(x) : x \in A_k\}$ e $N = \{y \in A_{k + 1} : f_{k + 1}(y) = 0\}$
3. | se $I \ne N$, restituisci false
4. restituisci true
:::

::: lean alg:abc-exact
:::

Il passo 2 applica $f_k$ agli $|A_k|$ elementi di $A_k$ e $f_{k + 1}$ agli $|A_{k + 1}|$ elementi di $A_{k + 1}$. Quindi il costo è $O(|A_1| + \dots + |A_m|)$ valutazioni delle matrici. Una successione esatta breve richiede anche che $f_1$ sia mono e $f_m$ sia epi, e a questo servono i metodi `IsMono` e `IsEpi`. Ecco il ciclo.

```go file=examples/F6/abelian/abelian.go region=exact
for k := 0; k+1 < len(fs); k++ {
    f, g := fs[k], fs[k+1]
    if !equalSets(f.Image(), g.Kernel()) { // im f = ker g in A_{k+1}
        return false
    }
}
```

## Funtori esatti

Un [[additive-functor|funtore additivo]] manda i morfismi nulli in morfismi nulli, quindi manda una successione con $g f = 0$ in una successione con $F(g) F(f) = 0$. Non conserva necessariamente l'esattezza.

::: definition def:abc-exact-functor (Funtori esatti)
Sia $F \colon \mathcal{A} \to \mathcal{B}$ un funtore additivo tra categorie abeliane. Allora $F$ è un **funtore esatto a sinistra** se per ogni successione esatta breve $0 \to A \to B \to C \to 0$ di $\mathcal{A}$ la successione $0 \to F(A) \to F(B) \to F(C)$ è esatta. È un **funtore esatto a destra** se $F(A) \to F(B) \to F(C) \to 0$ è esatta per ogni successione di questo tipo. È un **funtore esatto** se è esatto a sinistra e esatto a destra, cioè se manda successioni esatte brevi in successioni esatte brevi.
:::

::: lean def:abc-exact-functor
:::

Un funtore esatto a sinistra manda ogni successione esatta $0 \to A \to B \to C$ in una successione esatta. Infatti $A \to B \to \operatorname{im}(B \to C) \to 0$ è esatta breve, e $\operatorname{im}(B \to C) \to C$ è mono. Un funtore esatto a sinistra conserva i monomorfismi, come mostra il caso $0 \to A \to B \to B/A \to 0$. Quindi $F(\operatorname{im}) \to F(C)$ è mono, e il nucleo di $F(B) \to F(C)$ è $F(A)$. Quindi un funtore è esatto a sinistra esattamente quando conserva i nuclei. Dualmente, un funtore è esatto a destra esattamente quando conserva i conuclei.

::: theorem thm:abc-hom-left-exact (I funtori Hom sono esatti a sinistra)
Sia $\mathcal{A}$ abeliana e sia $X$ un oggetto. Se $0 \to A \xrightarrow{f} B \xrightarrow{g} C$ è esatta, allora
$$ 0 \to \operatorname{Hom}(X, A) \xrightarrow{f_\ast} \operatorname{Hom}(X, B) \xrightarrow{g_\ast} \operatorname{Hom}(X, C) $$
è una successione esatta di gruppi abeliani, dove $f_\ast(h) = f h$. Se $A \xrightarrow{f} B \xrightarrow{g} C \to 0$ è esatta, allora $0 \to \operatorname{Hom}(C, X) \xrightarrow{g^\ast} \operatorname{Hom}(B, X) \xrightarrow{f^\ast} \operatorname{Hom}(A, X)$ è esatta, dove $g^\ast(h) = h g$. Quindi $\operatorname{Hom}(X, -) \colon \mathcal{A} \to \mathsf{Ab}$ e $\operatorname{Hom}(-, X) \colon \mathcal{A}^{\mathrm{op}} \to \mathsf{Ab}$ sono esatti a sinistra.
:::

::: proof
Le applicazioni $f_\ast$ e $g_\ast$ sono omomorfismi per bilinearità. Poiché $f$ è mono, $f h = f h'$ dà $h = h'$, quindi $f_\ast$ è iniettiva. Poiché $g f = 0$, $g_\ast f_\ast = 0$, quindi l'immagine di $f_\ast$ è contenuta nel nucleo di $g_\ast$. Sia $h \colon X \to B$ con $g h = 0$. Il morfismo $f$ è un nucleo di $g$, quindi $h = f u$ per un certo $u \colon X \to A$, e $h = f_\ast(u)$. Quindi il nucleo di $g_\ast$ è contenuto nell'immagine di $f_\ast$, e la successione è esatta.

Il secondo enunciato è il primo per la categoria abeliana $\mathcal{A}^{\mathrm{op}}$, dove $C \to B \to A \to 0$ si inverte in $0 \to C \to B \to A$, e $\operatorname{Hom}_{\mathcal{A}^{\mathrm{op}}}(X, -) = \operatorname{Hom}_{\mathcal{A}}(-, X)$. Questo è il principio di dualità (@thm:cat-duality).
:::

::: lean thm:abc-hom-left-exact
:::

La dimostrazione è la proprietà universale del nucleo, letta sugli elementi di $\operatorname{Hom}(X, B)$. Segue anche dal @thm:lim-hom-preserves, poiché il nucleo è un limite. Il funtore $\operatorname{Hom}(X, -)$ non è necessariamente esatto a destra. La @fig:abc-left-exact applica $\operatorname{Hom}(\mathbb{Z}/2, -)$ a una successione esatta breve, e l'@exr:abc-hom-not-right-exact verifica i dettagli.

::: figure fig:abc-left-exact {fig=f6-abc-left-exact width=0.9}
Il funtore $\operatorname{Hom}(\mathbb{Z}/2, -)$ conserva l'esattezza di $0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ all'estremità sinistra, ma non all'estremità destra. A sinistra: la successione esatta breve $0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$, con l'applicazione $2$ e la riduzione modulo $2$. A destra: la sua immagine sotto $\operatorname{Hom}(\mathbb{Z}/2, -)$ è $0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0$, poiché un'applicazione $\mathbb{Z}/2 \to A$ è un elemento $a$ di $A$ con $2a = 0$. La successione $0 \to 0 \to 0 \to \mathbb{Z}/2$ è esatta, ma l'applicazione $0 \to \mathbb{Z}/2$ non è suriettiva. Il programma trova gli elementi $a$ con $2a = 0$ in $\mathbb{Z}$, tra gli interi da $-50$ a $50$, e in $\mathbb{Z}/2$, e verifica che l'immagine dell'ultima applicazione contiene $1$ dei $2$ elementi.
:::

## Aggiunti ed esattezza

::: proposition prop:abc-adjoint-exact (Gli aggiunti sono esatti da un lato)
Siano $F \colon \mathcal{A} \to \mathcal{B}$ e $G \colon \mathcal{B} \to \mathcal{A}$ funtori additivi tra categorie abeliane con $F \dashv G$. Allora $G$ è esatto a sinistra e $F$ è esatto a destra.
:::

::: proof
Il funtore $G$ è un [[right-adjoint|aggiunto destro]], quindi conserva tutti i limiti (@thm:adj-preserves-limits). Un nucleo di $g \colon B \to C$ è un equalizzatore di $g$ e $0$, e $G(0) = 0$. Quindi $G$ manda un nucleo di $g$ in un nucleo di $G(g)$. Se $0 \to A \to B \to C$ è esatta, allora $A \to B$ è un nucleo di $B \to C$. Quindi $G(A) \to G(B)$ è un nucleo di $G(B) \to G(C)$, e $0 \to G(A) \to G(B) \to G(C)$ è esatta. L'enunciato per $F$ è duale, e l'@exr:abc-prove-adjoint lo esplicita.
:::

::: lean prop:abc-adjoint-exact
:::

Seguono tre esempi.

1. *Tensore e Hom.* Su $\mathsf{Ab}$, $- \otimes B \dashv \operatorname{Hom}(B, -)$ (@exr:adj-kan). Quindi $- \otimes B$ è esatto a destra, e $\operatorname{Hom}(B, -)$ è esatto a sinistra, come mostra anche il @thm:abc-hom-left-exact. Applicato a $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$, il funtore $- \otimes \mathbb{Z}/2$ dà $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$. Questa è esatta, ma la prima applicazione non è iniettiva, quindi $- \otimes \mathbb{Z}/2$ non è esatto a sinistra.
2. *Riduzione modulo $2$.* Il funtore $A \mapsto A/2A$ da $\mathsf{Ab}$ a $\mathsf{Vect}_{\mathbb{F}_2}$ è l'aggiunto sinistro dell'inclusione, poiché ogni omomorfismo da $A$ a un gruppo $V$ con $2V = 0$ si annulla su $2A$. Quindi è esatto a destra. È isomorfo a $- \otimes \mathbb{Z}/2$, e il primo esempio mostra che non è esatto a sinistra.
3. *Dimenticare gli scalari.* Il funtore dimenticante $U \colon \mathsf{Mod}_R \to \mathsf{Ab}$ ha l'aggiunto sinistro $A \mapsto R \otimes A$ e l'aggiunto destro $A \mapsto \operatorname{Hom}(R, A)$. Quindi $U$ è esatto a sinistra e a destra, cioè è esatto. Ciò concorda con la verifica diretta: i nuclei e le immagini dei moduli sono quelli dei loro gruppi sottostanti.

Un'equivalenza tra categorie abeliane è esatta, poiché è sia un aggiunto sinistro sia un aggiunto destro. Il funtore $\mathsf{Ab} \to \mathsf{Mod}_{\mathbb{Z}}$ della @prop:eqv-ab-zmod è un esempio. La sezione di collegamento alla fine della @sec:abc-embedding nomina i moduli $P$ per i quali $\operatorname{Hom}(P, -)$ è esatto.

::: check chk:abc-exact
1. È esatta la successione $0 \to \mathbb{Z}/3 \xrightarrow{4} \mathbb{Z}/12 \xrightarrow{1} \mathbb{Z}/4 \to 0$? Qui $4$ significa $x \mapsto 4x$ e $1$ è la riduzione modulo $4$.
2. Applica $\operatorname{Hom}(\mathbb{Z}/3, -)$ alla successione della domanda 1. Il risultato è esatto a destra?
3. Il funtore $A \mapsto A \oplus A$ su $\mathsf{Ab}$ è esatto?
:::
