---
title: Il teorema fondamentale
source: content/G2-classical-geometry/05-affine-geometry/04-afg-fundamental.md
source_hash: "e8ac314d"
translator: agent
reviewed_by: ""
---

Una biiezione affine manda rette in rette. Su $\mathbb{R}$, in dimensione almeno $2$, vale il viceversa.

::: theorem thm:afg-fundamental (Teorema fondamentale della geometria affine) {lean="none: the proof is long and is left to a later pass"}
Sia $n \ge 2$ e sia $f \colon \mathbb{R}^n \to \mathbb{R}^n$ una biiezione che manda ogni retta in una retta. Allora $f$ è affine.
:::

Questo è il **teorema fondamentale della geometria affine**. La dimostrazione ha cinque passi.

## Passo 1: sottospazi e parallele

Anche l'inversa $f^{-1}$ manda rette in rette: se $P'$, $Q'$ stanno su una retta $m$ e $P$, $Q$ sono le loro controimmagini, allora $f(PQ) = m$.

Sia poi $S \subseteq \mathbb{R}^n$ un insieme non vuoto che contiene la retta passante per due qualsiasi dei suoi punti. Allora $S$ è un sottospazio affine. Fissiamo $P \in S$ e poniamo $W = \{ Q - P : Q \in S \}$. Se $w \in W$, il punto $P + tw$ sta sulla retta passante per $P$ e $P + w$, quindi $tw \in W$. Se $u, w \in W$, i punti $P + 2u$ e $P + 2w$ appartengono a $S$, e anche il loro punto medio $P + u + w$. Quindi $W$ è un sottospazio e $S = P + W$.

Se $S$ è un sottospazio affine, l'insieme $f(S)$ contiene la retta passante per $f(X)$ e $f(Y)$ per ogni $X, Y \in S$, poiché tale retta è l'immagine della retta $XY$. Quindi $f(S)$ è un sottospazio affine. Prendiamo una catena $S_0 \subset S_1 \subset \dots \subset S_k = S$ di sottospazi affini con $\dim S_i = i$. Le immagini formano una catena di sottospazi affini distinti, e $f(S_0)$ è un punto, quindi $\dim f(S) \ge k$. Lo stesso vale per $f^{-1}$, quindi $\dim f(S) = \dim S$. In particolare $f$ manda piani in piani.

Due rette distinte sono parallele esattamente quando stanno in un piano e non si incontrano, per il @cor:afg-lines-planes. L'applicazione $f$ conserva entrambe le proprietà, quindi manda rette parallele in rette parallele.

## Passo 2: l'applicazione è additiva

Sia $g = \tau \circ f$, dove $\tau$ è la traslazione di vettore $-f(0)$. Allora $g$ manda rette in rette e $g(0) = 0$, e basta mostrare che $g$ è lineare. Mostriamo prima che $g(u + v) = g(u) + g(v)$.

Siano $u$ e $v$ linearmente indipendenti. Allora $0$, $u$, $u + v$, $v$ sono i vertici di un parallelogramma: $u + v$ è il punto in cui la retta per $u$ parallela alla retta $0v$ incontra la retta per $v$ parallela alla retta $0u$. I punti $0$, $g(u)$, $g(v)$ non stanno su un'unica retta, poiché $g^{-1}$ manda rette in rette. Poiché $g$ conserva rette e parallele, $g(u + v)$ è il punto in cui la retta per $g(u)$ parallela a $0\,g(v)$ incontra la retta per $g(v)$ parallela a $0\,g(u)$. Questo punto è $g(u) + g(v)$.

Ora siano $u$ e $v$ dipendenti. Se $u = 0$ o $v = 0$, non c'è nulla da dimostrare. Altrimenti scegliamo $w$ fuori dalla retta $\mathbb{R} u$, il che è possibile poiché $n \ge 2$. Le coppie $u$, $v + w$ e $v$, $w$ sono indipendenti, quindi
$$ g(u + v + w) = g(u) + g(v + w) = g(u) + g(v) + g(w) . $$
Anche la coppia $u + v$, $w$ è indipendente, a meno che $u + v = 0$, quindi $g(u + v + w) = g(u + v) + g(w)$. Questa uguaglianza vale anche quando $u + v = 0$, poiché $g(0) = 0$. Confrontando si ottiene $g(u + v) = g(u) + g(v)$.

## Passo 3: una sola funzione degli scalari

Sia $v \ne 0$. L'applicazione $g$ manda la retta $\mathbb{R} v$ per $0$ nella retta per $0$ e $g(v)$, quindi $g(tv) = \varphi_v(t) \, g(v)$ per una biiezione $\varphi_v \colon \mathbb{R} \to \mathbb{R}$ con $\varphi_v(0) = 0$ e $\varphi_v(1) = 1$.

Siano $v$ e $w$ indipendenti e $t \ne 0$. La retta per $tv$ e $tw$ è parallela alla retta per $v$ e $w$, o coincide con essa quando $t = 1$. Quindi $g(tv) - g(tw) = \varphi_v(t) g(v) - \varphi_w(t) g(w)$ è un multiplo di $g(v) - g(w)$. I vettori $g(v)$ e $g(w)$ sono indipendenti, quindi $\varphi_v(t) = \varphi_w(t)$. Se $v$ e $w$ sono dipendenti, confrontiamo entrambi con un terzo vettore indipendente da essi. Quindi tutte le $\varphi_v$ coincidono con un'unica funzione $\varphi$.

Per il Passo 2, $\varphi(s + t) g(v) = g(sv + tv) = \bigl(\varphi(s) + \varphi(t)\bigr) g(v)$. Per $t \ne 0$, $g(stv) = \varphi(s) g(tv) = \varphi(s) \varphi(t) g(v)$, e inoltre $g(stv) = \varphi(st) g(v)$. Quindi $\varphi$ è una biiezione tale che
$$ \varphi(s + t) = \varphi(s) + \varphi(t) , \qquad \varphi(st) = \varphi(s) \varphi(t) , $$
cioè un [[automorphism|automorfismo]] del campo $\mathbb{R}$.

## Passo 4: gli automorfismi di campo dei numeri reali

::: lemma lem:afg-real-automorphism (Automorfismi dei reali)
L'unico automorfismo del campo $\mathbb{R}$ è l'identità.
:::

::: proof
Sia $\varphi$ un automorfismo. Allora $\varphi(1) = 1$, e per additività $\varphi(k) = k$ per ogni intero $k$ e $\varphi(p/q) = p/q$ per ogni numero razionale. Se $s \ge 0$, allora $s = r^2$ per un reale $r$, e $\varphi(s) = \varphi(r)^2 \ge 0$. Quindi $s \le t$ implica $\varphi(s) \le \varphi(t)$. Per un reale $x$ e razionali $a < x < b$ si ha $a \le \varphi(x) \le b$. Poiché $a$ e $b$ si possono scegliere vicini a $x$ quanto vogliamo, segue $\varphi(x) = x$.
:::

::: lean lem:afg-real-automorphism
:::

## Passo 5: conclusione della dimostrazione

Per i Passi 3 e 4, $g(tv) = t g(v)$ per ogni $t$ e $v$, e per il Passo 2, $g$ è additiva. Quindi $g$ è lineare e $f$ è affine. Ciò dimostra il @thm:afg-fundamental.

## Dove il teorema non vale

Per $n = 1$ ogni biiezione manda l'unica retta in sé, e $x \mapsto x^3$ non è affine. Su $\mathbb{C}$ l'applicazione $(z_1, z_2) \mapsto (\bar z_1, \bar z_2)$ manda rette in rette, poiché $\overline{P + t v} = \bar P + \bar t \bar v$, ma non è $\mathbb{C}$-lineare. Qui il Passo 4 non vale: la coniugazione è un automorfismo di campo di $\mathbb{C}$ diverso dall'identità.

Sia $F$ un campo con almeno tre elementi e $n \ge 2$. Lo stesso schema dimostra che una biiezione di $F^n$ che manda rette in rette ha la forma $x \mapsto M \varphi(x) + t$ [@berger1987, Capitolo 2]. Qui $\varphi$ è un automorfismo di $F$, applicato a ogni coordinata. Un'applicazione di questo tipo è [semiaffine]{.idx}. Per il campo $\mathbb{F}_2$ il teorema non vale: ogni retta ha due punti, quindi ogni biiezione manda rette in rette. Le $24$ biiezioni di $\mathbb{F}_2^2$ sono tutte affini, ma solo $8 \cdot 168 = 1344$ delle $8! = 40320$ biiezioni di $\mathbb{F}_2^3$ sono affini. L'@exr:afg-f2-bijections indica dove la dimostrazione non funziona.

::: check chk:afg-fundamental
1. L'applicazione $(x, y) \mapsto (x^3, y)$ di $\mathbb{R}^2$ manda rette in rette?
2. Nel Passo 1, perché da $f(S_0) \subset f(S_1) \subset \dots$ segue $\dim f(S) \ge k$?
3. Trova una biiezione di $\mathbb{R}^2$ che manda ogni retta per $0$ in una retta per $0$, ma che non è affine.
:::
