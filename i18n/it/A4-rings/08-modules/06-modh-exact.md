---
title: Successioni esatte
source: content/A4-rings/08-modules/06-modh-exact.md
source_hash: "e565f5de"
translator: agent
reviewed_by: ""
---

## Successioni esatte di moduli

A2, Capitolo 2 definisce le [[exact-sequence|successioni esatte]] di spazi vettoriali (@def:quo-exact-sequence). La definizione usa solo nuclei e immagini, quindi funziona anche per i moduli. Una successione di omomorfismi
$$ \cdots \to M_{i-1} \xrightarrow{\ f_{i-1}\ } M_i \xrightarrow{\ f_i\ } M_{i+1} \to \cdots $$
è esatta in $M_i$ quando $\operatorname{im} f_{i-1} = \ker f_i$, ed è esatta quando è esatta in ogni modulo interno. Una [[short-exact-sequence|successione esatta breve]] è una successione esatta
$$ 0 \to N \xrightarrow{\ f\ } M \xrightarrow{\ g\ } P \to 0 . $$
L'esattezza in $N$ dice che $f$ è iniettiva, l'esattezza in $P$ dice che $g$ è suriettiva, e l'esattezza in $M$ dice che $\operatorname{im} f = \ker g$. Quindi $N$ è una copia di un sottomodulo di $M$, e $P \cong M/f(N)$ per il primo teorema di isomorfismo.

::: example ex:modh-exact (Successioni esatte brevi)
1. Per un sottomodulo $N$ di $M$, l'inclusione e l'applicazione quoziente danno $0 \to N \to M \to M/N \to 0$.
2. Per un omomorfismo $\varphi: M \to N$, la successione $0 \to \ker\varphi \to M \to N \to \operatorname{coker}\varphi \to 0$ è esatta.
3. Per $n \geq 1$, la successione $0 \to \mathbb{Z} \xrightarrow{\ n\ } \mathbb{Z} \to \mathbb{Z}/n \to 0$ è esatta, dove la prima applicazione è la moltiplicazione per $n$ e la seconda è la riduzione modulo $n$. La @fig:modh-exact la disegna per $n = 3$.
4. La successione $0 \to \mathbb{Z}/2 \xrightarrow{\ f\ } \mathbb{Z}/4 \xrightarrow{\ g\ } \mathbb{Z}/2 \to 0$ con $f(x) = 2x$ e $g(x) = x$ modulo $2$ è esatta.
5. Per due moduli, $0 \to N \xrightarrow{\ \iota_1\ } N \oplus P \xrightarrow{\ p_2\ } P \to 0$ è esatta.
:::

::: figure fig:modh-exact {fig=a4-modh-exact width=0.85}
La successione esatta breve $0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/3 \to 0$. In alto: gli interi. Al centro: le loro immagini per moltiplicazione per $3$, i multipli di $3$, tra gli interi. In basso: le tre classi modulo $3$. L'immagine della prima applicazione è la classe di $0$, il nucleo della seconda applicazione.
:::

## Successioni spezzate

I punti 3 e 5 sembrano simili: in entrambi, il modulo centrale è costruito a partire dai due estremi. Nel punto 5 è la loro somma diretta. Nel punto 3 non lo è: $\mathbb{Z}$ non è isomorfo a $\mathbb{Z} \oplus \mathbb{Z}/n$ per $n \geq 2$, poiché $\mathbb{Z}$ non ha elementi non nulli $a$ con $na = 0$.

::: definition def:modh-split (Successione esatta spezzata)
Una successione esatta breve $0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$ è una **successione esatta spezzata**, o *si spezza*, quando esiste un omomorfismo $s: P \to M$ con $g s = \mathrm{id}_P$.
:::

::: lean def:modh-split
:::

::: theorem thm:modh-split (Lemma di spezzamento)
Per una successione esatta breve $0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$ di $R$-moduli, le seguenti condizioni sono equivalenti.

1. Esiste un omomorfismo $s: P \to M$ con $gs = \mathrm{id}_P$.
2. Esiste un omomorfismo $r: M \to N$ con $rf = \mathrm{id}_N$.
3. Esiste un isomorfismo $h: N \oplus P \to M$ con $h(n, 0) = f(n)$ e $g(h(n, p)) = p$ per ogni $n \in N$, $p \in P$.
:::

::: proof
3 implica 1 e 2. Poniamo $s(p) = h(0, p)$, così che $gs(p) = p$. Poniamo $r = p_1 h^{-1}$, dove $p_1(n, p) = n$. Allora $rf(n) = p_1 h^{-1} h(n, 0) = n$.

1 implica 3. Poniamo $h(n, p) = f(n) + s(p)$. È un omomorfismo, $h(n, 0) = f(n)$, e $g h(n, p) = gf(n) + gs(p) = 0 + p = p$, poiché $gf = 0$. È iniettiva: se $f(n) + s(p) = 0$, applichiamo $g$ per ottenere $p = 0$, e allora $f(n) = 0$ dà $n = 0$. È suriettiva: per $m \in M$ poniamo $p = g(m)$. Allora $g(m - s(p)) = p - p = 0$, quindi $m - s(p) = f(n)$ per un certo $n$, per l'esattezza in $M$, e $m = h(n, p)$.

Che 2 implica 3 è l'@exr:modh-splitting-lemma, che costruisce $h^{-1}(m) = (r(m), g(m))$.
:::

::: lean thm:modh-split
:::

Quindi una successione esatta breve si spezza esattamente quando il modulo centrale è la somma diretta dei due estremi, in un modo compatibile con le applicazioni. Allora $f(N)$ è un addendo diretto di $M$, con complemento $s(P)$.

::: example ex:modh-split (Successioni che si spezzano e successioni che non si spezzano)
1. Su un campo ogni successione esatta breve si spezza (A2, @prop:quo-split): una base di $P$ si solleva a $M$, e il sollevamento definisce $s$.
2. La successione $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ non si spezza per $n \geq 2$. Un'applicazione $s: \mathbb{Z}/n \to \mathbb{Z}$ è nulla, poiché $\mathbb{Z}$ non ha elementi non nulli annullati da $n$. Quindi $gs = 0 \neq \mathrm{id}$.
3. La successione $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ dell'@ex:modh-exact non si spezza. Un'applicazione $s$ con $gs = \mathrm{id}$ manderebbe $1$ in un elemento $y$ di ordine $2$ con $g(y) = 1$. Ma $2$ è l'unico elemento di ordine $2$ in $\mathbb{Z}/4$, e $g(2) = 0$. La successione vicina $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ si spezza. La @fig:modh-split le disegna affiancate.
:::

::: figure fig:modh-split {fig=a4-modh-split width=0.85}
Due successioni esatte brevi con gli stessi estremi $\mathbb{Z}/2$. A sinistra: il modulo centrale $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ ha un elemento di ordine $2$ sopra ogni elemento dell'estremo destro, e la freccia tratteggiata ne sceglie uno, dando uno spezzamento. A destra: in $\mathbb{Z}/4$ gli elementi sopra $1$ sono $1$ e $3$, entrambi di ordine $4$, quindi nessun omomorfismo ne sceglie uno.
:::

La proprietà universale dei moduli liberi dà una classe ampia di successioni che si spezzano.

::: proposition prop:modh-free-splits (Le successioni che terminano con un modulo libero si spezzano)
Se $P$ è libero, allora ogni successione esatta breve $0 \to N \to M \xrightarrow{g} P \to 0$ si spezza, e $M \cong N \oplus P$.
:::

::: proof
Sia $(e_i)$ una base di $P$. Poiché $g$ è suriettiva, scegliamo $m_i \in M$ con $g(m_i) = e_i$. Per il @thm:modh-free-universal esiste un omomorfismo $s: P \to M$ con $s(e_i) = m_i$. Allora $gs$ e $\mathrm{id}_P$ coincidono sulla base, quindi $gs = \mathrm{id}_P$ per l'unicità nello stesso teorema.
:::

::: lean prop:modh-free-splits
:::

Ad esempio, sia $\varphi: M \to \mathbb{Z}^k$ un omomorfismo suriettivo di gruppi abeliani. Allora $M \cong \ker\varphi \oplus \mathbb{Z}^k$. Il Capitolo 9 usa questo fatto per staccare la parte libera di un modulo su un dominio a ideali principali.

::: check chk:modh-exact
1. La successione $0 \to \mathbb{Z}/3 \xrightarrow{f} \mathbb{Z}/9 \xrightarrow{g} \mathbb{Z}/3 \to 0$, con $f(x) = 3x$ e $g(x) = x$ modulo $3$, è esatta? Si spezza?
2. La successione $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/6 \xrightarrow{g} \mathbb{Z}/3 \to 0$, con $f(x) = 3x$ e $g(x) = x$ modulo $3$, è esatta? Si spezza?
3. Sia $\varphi: \mathbb{Z}^3 \to \mathbb{Z}$, $\varphi(a, b, c) = a + b + c$. Trova uno spezzamento $s$ e una base di $\ker\varphi$.
:::
