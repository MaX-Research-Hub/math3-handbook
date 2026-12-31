---
title: Quattro gruppi da tenere a mente
source: content/G17-geometric-group-theory/01-cayley-graphs/07-wmet-gallery.md
source_hash: "b5e16b9c"
translator: agent
reviewed_by: ""
---

Quattro gruppi tornano di continuo in questo libro: $\mathbb{Z}^n$, il gruppo di Heisenberg intero, il gruppo del lampionaio e $BS(1, 2)$. Per ognuno vogliamo una forma normale, cioè un nome per ogni elemento, e una stima della lunghezza di parola. In $\mathbb{Z}^n$ con la base standard l'elemento $v$ ha lunghezza $|v_1| + \dots + |v_n|$. Ognuno degli altri tre richiede un'idea.

## Il gruppo di Heisenberg

::: definition def:wmet-heisenberg (Gruppo di Heisenberg)
Il **gruppo di Heisenberg intero** $H(\mathbb{Z})$ è il gruppo delle matrici
$$ (p, q, r) = \begin{pmatrix} 1 & p & r \\ 0 & 1 & q \\ 0 & 0 & 1 \end{pmatrix} , \quad p, q, r \in \mathbb{Z} . $$
Scrivi $x = (1, 0, 0)$, $y = (0, 1, 0)$ e $z = (0, 0, 1)$.
:::

Il prodotto è $(p, q, r)(p', q', r') = (p + p', q + q', r + r' + pq')$. Quindi $z$ commuta con tutti gli elementi, e $[x, y] = z$, poiché $xy = (1, 1, 1)$ e $yx = (1, 1, 0)$. Vale $(p, q, r) = z^r y^q x^p$. Questa è la forma normale, e $x$ e $y$ generano $H(\mathbb{Z})$. Il centro è $\langle z \rangle$, e il quoziente per esso è $\mathbb{Z}^2$. La moltiplicazione a destra per $x^{\pm 1}$ cambia solo $p$, di $\pm 1$. La moltiplicazione a destra per $y^{\pm 1}$ cambia $q$ di $\pm 1$ e l'elemento d'angolo $r$ di $\pm p$. Quindi l'angolo cresce con velocità $p$, come un'area (@fig:wmet-heisenberg).

::: figure fig:wmet-heisenberg {fig=g17-wmet-heisenberg width=0.95}
La palla di raggio $4$ attorno a $1$ nel gruppo di Heisenberg con generatori $x$ e $y$: $135$ elementi, disegnati nei punti $(p, q, r)$ dello spazio, con un'unità più corta per $r$. Un lato va da $g$ a $gx$ oppure $gy$. I lati per $x$ sono in piano, e quelli per $y$ salgono con pendenza $p$. Il cammino spesso legge $xyx^{-1}y^{-1}$ da $1$ e termina in $z$.
:::

::: proposition prop:wmet-heisenberg-centre (Lunghezze nel centro)
Per i generatori $x$ e $y$ di $H(\mathbb{Z})$ si ha $|z^{n^2}| \le 4n$ per $n \ge 1$, e
$$ 2 \sqrt{k} \le |z^k| \le 4 \sqrt{k} + 4 \quad \text{per } k \ge 1 . $$ {#eq:wmet-heisenberg-centre}
:::

::: proof
Sia una parola con $i$ lettere $x^{\pm 1}$ e $j$ lettere $y^{\pm 1}$. Mentre la leggiamo, $|p| \le i$, e ognuna delle $j$ lettere $y^{\pm 1}$ cambia l'angolo di $|p|$. Quindi l'angolo del prodotto è in valore assoluto al più $ij \le \frac14 (i + j)^2$. Per $z^k$ questo dà $k \le \frac14 |z^k|^2$.

Per la maggiorazione sia $n = \lceil \sqrt{k} \rceil$ e $k = nm + r$ con $0 \le r < n$. Se $r = 0$, prendi la parola $x^n y^m x^{-n} y^{-m}$. L'angolo cambia solo mentre $p = n$, così termina in $nm = k$. Se $r > 0$, prendi la parola $x^n y^m x^{-(n-r)} y x^{-r} y^{-(m+1)}$. Una lettera $y$ viene letta con $p = r$, quindi l'angolo termina in $nm + r = k$, e $p$ e $q$ terminano a $0$. La parola ha lunghezza $2n + 2m + 2$, oppure $2n + 2m$ se $r = 0$. Poiché $n \le \sqrt{k} + 1$ e $m \le k/n \le \sqrt{k}$, questa è al più $4\sqrt{k} + 4$. Per $k = n^2$ è $4n$.
:::

Quindi $|z^{100}| \le 40$, benché $z^{100}$ richieda $100$ passi dentro $\langle z \rangle$.

::: definition def:wmet-distortion (Distorsione)
Sia $H$ un sottogruppo di $G$, con insiemi finiti $T$ e $S$ di generatori per $H$ e $G$. La **distorsione di un sottogruppo** $H$ è la funzione $\Delta$ per cui $\Delta(n)$ è la massima lunghezza $|h|_T$ di un elemento $h \in H$ con $|h|_S \le n$. Il sottogruppo è *non distorto* se $\Delta(n) \le Cn$ per una costante $C$ e per ogni $n$, e altrimenti è *distorto*.
:::

Per la @prop:wmet-change-generators altri insiemi finiti di generatori cambiano $\Delta$ solo per fattori costanti, in $n$ e nel valore. Per l'@eq:wmet-heisenberg-centre il centro del gruppo di Heisenberg ha $\Delta(n) \le \frac14 n^2$, e $\Delta(4n) \ge n^2$. Quindi la sua distorsione è quadratica.

## Il gruppo del lampionaio

Una strada ha una lampada a ogni intero, e un uomo cammina lungo la strada. Il suo stato è una coppia $(A, p)$: l'insieme finito $A \subseteq \mathbb{Z}$ delle lampade accese e la posizione $p \in \mathbb{Z}$ dell'uomo. L'uomo può accendere o spegnere la lampada dove si trova, oppure fare un passo (@fig:wmet-lamplighter).

::: definition def:wmet-lamplighter (Gruppo del lampionaio)
Il **gruppo del lampionaio** $L_2$ è l'insieme di queste coppie con prodotto $(A, p)(B, q) = (A \mathbin{\triangle} (B + p), p + q)$, dove $\triangle$ è la differenza simmetrica. I suoi generatori sono $a = (\{0\}, 0)$ e $t = (\varnothing, 1)$.
:::

La moltiplicazione a destra per $a$ accende o spegne la lampada in $p$, e la moltiplicazione a destra per $t$ sposta l'uomo da $p$ a $p + 1$. Quindi $L_2$ è un prodotto semidiretto di $\bigoplus_{\mathbb{Z}} \mathbb{Z}/2$ e $\mathbb{Z}$, scritto anche $\mathbb{Z}/2 \wr \mathbb{Z}$. Gli elementi $a_i = t^i a t^{-i} = (\{i\}, 0)$ accendono o spengono una lampada ognuno. Commutano e hanno ordine $2$. I relatori $a^2$ e $[a_i, a_j]$ danno una presentazione di $L_2$: con essi ogni parola può essere riordinata in un prodotto di $a_i$ distinti e una potenza di $t$.

::: proposition prop:wmet-lamplighter-length (Lunghezza nel gruppo del lampionaio)
Sia $g = (A, p)$, e siano $l \le 0$ e $r \ge 0$ l'elemento minore e l'elemento maggiore di $A \cup \{ 0, p \}$. Allora
$$ |g| = |A| + (r - l) + \min \left( |l| + r - p , \ r + p - l \right) . $$ {#eq:wmet-lamplighter-length}
:::

::: proof
Una parola in $a$ e $t$ per $g$ descrive un cammino dell'uomo da $0$ a $p$. L'uomo accende o spegne ogni lampada in $A$ almeno una volta, quindi ci sono almeno $|A|$ lettere $a^{\pm 1}$, e il cammino visita $l$ e $r$. Se visita prima $l$, ha almeno $|l| + (r - l) + (r - p)$ passi, e se visita prima $r$, almeno $r + (r - l) + (p - l)$ passi. Questo dimostra che $|g|$ è almeno il secondo membro. Per l'altro verso prendi il più breve di questi due cammini, $0 \to l \to r \to p$ oppure $0 \to r \to l \to p$. Passa per ogni punto di $A$, e l'uomo accende o spegne ogni lampada in $A$ alla sua prima visita.
:::

::: figure fig:wmet-lamplighter {fig=g17-wmet-lamplighter width=0.95}
L'elemento $(\{ -2, 3 \}, 1)$ del gruppo del lampionaio: le lampade in $-2$ e $3$ sono accese, e l'uomo termina in $1$. Il cammino che va prima a sinistra ha $9$ passi, e quello che va prima a destra ne ha $11$. Quindi la lunghezza è $2 + 5 + \min(4, 6) = 11$ per l'@eq:wmet-lamplighter-length.
:::

## Un gruppo che raddoppia

::: definition def:wmet-bs (Gruppi di Baumslag-Solitar)
Per interi $m, n \ne 0$ il **gruppo di Baumslag-Solitar** $BS(m, n)$ è $\langle a, t \mid t a^m t^{-1} = a^n \rangle$.
:::

Qui prendiamo $BS(1, 2)$, con la relazione $tat^{-1} = a^2$. La coniugazione per $t$ raddoppia l'esponente di $a$. Quindi $t^nat^{-n} = a^{2^n}$, e questo elemento ha lunghezza al più $2n + 1$.

::: proposition prop:wmet-bs-normal (Forma normale in BS(1, 2))
Mandando $a$ in $u \mapsto u + 1$ e $t$ in $u \mapsto 2u$ ottieni un isomorfismo da $BS(1, 2)$ al gruppo delle applicazioni $u \mapsto 2^k u + d$ di $\mathbb{R}$ con $k \in \mathbb{Z}$ e $d \in \mathbb{Z}[\frac12]$. L'elemento con l'applicazione $u \mapsto 2^k u + d$ è $t^{-i} a^m t^{i+k}$ per ogni $i \ge \max(0, -k)$ con $m = 2^i d \in \mathbb{Z}$.
:::

::: proof
Le due applicazioni soddisfano la relazione: $2(\frac{u}{2} + 1) = u + 2$. Quindi per il @thm:pres-dyck definiscono un omomorfismo $\varphi$. La relazione dà $ta = a^2t$ e $at^{-1} = t^{-1}a^2$, e lo stesso per $a^{-1}$. Con queste regole possiamo spostare ogni $t^{-1}$ in una parola verso sinistra e ogni $t$ verso destra. Quindi ogni elemento è $t^{-i}a^mt^j$ con $i, j \ge 0$. La sua applicazione è $u \mapsto 2^{j-i}u + 2^{-i}m$. Se questa è l'identità, allora $m = 0$ e $i = j$, quindi l'elemento è $1$, e $\varphi$ è iniettivo. Per dati $k$ e $d$, ogni $i$ come nell'enunciato dà questa applicazione, quindi $\varphi$ è suriettivo.
:::

In particolare $a$ ha ordine infinito, e $\langle a \rangle$ è distorto: $\Delta(2n + 1) \ge 2^n$. Per un'immagine, colloca l'elemento con l'applicazione $u \mapsto 2^ku + d$ all'altezza $k$ sopra il punto $d$ di una retta. Un lato $a$ va di $2^k$ verso destra, e un lato $t$ sale di $1$. Il relatore è il bordo di un mattone con un lato $a$ in alto e due in basso. Gli elementi con $d \in 2^k\mathbb{Z}$ formano un foglio di mattoni (@fig:wmet-bs). In tutto il complesso di Cayley due fogli salgono da ogni retta orizzontale, uno per i vertici di posto pari e uno per quelli di posto dispari, quindi il complesso è un albero di questi fogli.

::: figure fig:wmet-bs {fig=g17-wmet-bs width=0.95}
Una parte di un foglio del grafo di Cayley di $BS(1, 2)$. I lati vanno da $g$ a $ga$, verso destra, e da $g$ a $gt$, verso l'alto. L'elemento $u \mapsto 2^ku + d$ è all'altezza $k$ sopra $d$. Il cammino spesso legge $t^4 a t^{-4}$ e va da $1$ ad $a^{16}$ in $9$ passi. Lungo la retta inferiore il cammino ha $16$ passi.
:::

::: check chk:wmet-gallery
1. Calcola $x^2 y x^{-2} y^{-1}$ nel gruppo di Heisenberg.
2. Trova la lunghezza dell'elemento $(\{ 1, 4 \}, 0)$ del gruppo del lampionaio.
3. Quale applicazione appartiene a $t^{-1}at$ in $BS(1, 2)$?
4. $\langle t \rangle$ è distorto in $BS(1, 2)$?
:::
