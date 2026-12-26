---
title: Spezzamento
source: content/A6-modules/02-exact-sequences/04-exsq-split.md
source_hash: "d85e2587"
translator: agent
reviewed_by: ""
---

## Il lemma di spezzamento su un anello qualsiasi

Una successione esatta breve $0 \to N \xrightarrow{f} M \xrightarrow{g} P \to 0$ [[split-exact-sequence|si spezza]] quando $g$ ammette un inverso destro $s$, un omomorfismo tale che $gs = \mathrm{id}_P$. In A4 abbiamo dimostrato il lemma di spezzamento (@thm:modh-split): la successione si spezza esattamente quando $f$ ammette un inverso sinistro, ed esattamente quando esiste un isomorfismo $N \oplus P \to M$ che rende commutativo il diagramma. La dimostrazione usa somme, nuclei e l'esattezza della riga e non moltiplica mai due scalari, quindi vale identica per i moduli sinistri su un anello qualsiasi. Il lemma dei cinque breve dà immediatamente l'ultima condizione. Se $s$ esiste, l'applicazione $h(n, p) = f(n) + s(p)$ è un morfismo di successioni esatte brevi da $0 \to N \to N \oplus P \to P \to 0$ a quella data, con l'identità alle due estremità. Dunque $h$ è un isomorfismo per la @prop:exsq-short-five.

## Successioni che non si spezzano

Sia $p$ un primo. La successione
$$ 0 \to \mathbb{Z}/p \xrightarrow{\ f\ } \mathbb{Z}/p^2 \xrightarrow{\ g\ } \mathbb{Z}/p \to 0, \qquad f(x) = px, \quad g(x) = x \bmod p, $$ {#eq:exsq-zp2}
è esatta: $f$ è iniettiva, $g$ è suriettiva, e sia $\operatorname{im} f$ sia $\ker g$ sono i multipli di $p$. Non si spezza. Uno spezzamento $s$ manderebbe $1$ in un elemento $y$ con $py = s(p \cdot 1) = s(0) = 0$. In $\mathbb{Z}/p^2$ gli elementi con $py = 0$ sono i multipli di $p$, e $g$ li manda a $0$, non a $1$. Un altro modo di vederlo: uno spezzamento darebbe $\mathbb{Z}/p^2 \cong \mathbb{Z}/p \oplus \mathbb{Z}/p$, ma $\mathbb{Z}/p^2$ ha un elemento di ordine $p^2$ mentre $\mathbb{Z}/p \oplus \mathbb{Z}/p$ non ne ha nessuno. La @fig:exsq-split confronta i due gruppi di ordine $4$.

::: figure fig:exsq-split {fig=a6-exsq-split width=0.9}
Le tavole di addizione di $\mathbb{Z}/2 \oplus \mathbb{Z}/2$, dove $ab$ sta per $(a, b)$, e di $\mathbb{Z}/4$, nell'ordine $0, 2, 1, 3$. Le caselle colorate sono le somme che ricadono nel sottogruppo dei primi due elementi. Le caselle contornate contengono $x + x$ per i due elementi $x$ sopra $1$. A sinistra contengono $(0, 0)$, quindi la successione si spezza. A destra contengono $2$, quindi nessun elemento sopra $1$ ha ordine $2$ e la successione non si spezza.
:::

## Su un anello a divisione ogni successione si spezza

Su un campo ogni successione esatta breve di spazi vettoriali si spezza (@prop:quo-split). La dimostrazione funziona anche su un anello a divisione.

::: proposition prop:exsq-division-ring-splits (Le successioni su un anello a divisione si spezzano)
Sia $D$ un anello a divisione. Ogni successione esatta breve $0 \to N \to M \xrightarrow{g} P \to 0$ di $D$-moduli sinistri si spezza.
:::

::: proof
La dimostrazione in A2 che ogni spazio vettoriale ammette una base (@thm:fld-basis-exists) usa il lemma di Zorn, le somme e gli inversi degli scalari non nulli. Non usa mai $ab = ba$, quindi vale per i $D$-moduli sinistri: $P$ ha una base, dunque $P$ è libero. Una successione esatta breve che termina con un modulo libero si spezza (@prop:modh-free-splits), e quella dimostrazione vale anch'essa su un anello qualsiasi: scegliamo $m_i$ con $g(m_i) = e_i$ per ogni vettore $e_i$ di una base di $P$, e poniamo $s(e_i) = m_i$.
:::

::: lean prop:exsq-division-ring-splits
:::

Dunque su un anello a divisione ogni sottomodulo è un addendo diretto. Il Capitolo 10 mostra che gli anelli con questa proprietà per tutti i loro moduli sono esattamente gli anelli semisemplici, come $M_n(D)$ e le algebre di gruppo $\mathbb{C}[G]$ dei gruppi finiti. Su $\mathbb{Z}$ la proprietà non vale, come mostra l'@eq:exsq-zp2.

::: check chk:exsq-split
1. La successione $0 \to \mathbb{Z}/2 \xrightarrow{f} \mathbb{Z}/6 \xrightarrow{g} \mathbb{Z}/3 \to 0$, con $f(x) = 3x$ e $g(x) = x \bmod 3$, si spezza? Se sì, trova $s$.
2. La successione $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ si spezza?
3. Su $\mathbb{H}$, il modulo sinistro $\mathbb{H}^2$ ha il sottomodulo $\mathbb{H} \cdot (1, i)$. Trova un complemento.
:::
