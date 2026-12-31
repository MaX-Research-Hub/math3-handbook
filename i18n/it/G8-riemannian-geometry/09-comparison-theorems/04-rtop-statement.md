---
title: Il teorema di Toponogov
source: content/G8-riemannian-geometry/09-comparison-theorems/04-rtop-statement.md
source_hash: "fe006107"
translator: agent
reviewed_by: ""
---

## Due forme

::: theorem thm:rtop-toponogov (Toponogov)
Sia $M$ una varietà riemanniana completa, connessa, di dimensione $n \ge 2$ con $K \ge k$. Tutte le geodetiche di seguito hanno velocità unitaria.

1. *Cerniere.* Sia $\gamma \colon [0, a] \to M$ una geodetica minima da $q$ a $p$, e sia $c \colon [0, b] \to M$ una qualsiasi geodetica da $q$, con $b \le D_k$. Sia $\alpha$ l'angolo tra $\gamma'(0)$ e $c'(0)$. Allora
$$ d(p, c(b)) \le \operatorname{side}_k(a, b, \alpha) . $$ {#eq:rtop-toponogov}
2. *Triangoli.* Siano tre punti distinti di $M$ uniti da tre geodetiche minime, con perimetro minore di $2D_k$. Allora esiste un triangolo in $M_k^2$ con gli stessi lati, e ogni angolo del triangolo in $M$ è almeno l'angolo del triangolo in $M_k^2$ nello stesso vertice.
:::

Questo è il **teorema di Toponogov** (@fig:rtop-toponogov). Se $k \le 0$, allora $D_k = \infty$, e le condizioni $b \le D_k$ e sul perimetro sono vuote. Nella parte 1 si ha $a \le D_k$ per il @thm:svar-bonnet-myers, quindi $\operatorname{side}_k(a, b, \alpha)$ è definito.

Nella parte 2 il triangolo in $M_k^2$ esiste: ogni lato è al più la somma degli altri due, quindi è al più la metà del perimetro e minore di $D_k$. Allora la @prop:rtop-cosines dà gli angoli.

::: lemma lem:rtop-equivalent (Le due forme sono equivalenti)
Siano $0 < a, b < D_k$, e sia $d > 0$ tale che $|a - b| \le d \le a + b$ e $a + b + d < 2D_k$. Allora per $\alpha \in [0, \pi]$
$$ d \le \operatorname{side}_k(a, b, \alpha) \quad \Longleftrightarrow \quad \alpha \ge \angle_k(a, b, d) . $$ {#eq:rtop-equivalent}
:::

La dimostrazione è l'@exr:rtop-equivalent. Supponi che valga la parte 1. Prendi due lati di un triangolo come nella parte 2, con lunghezze $a$ e $b$ e l'angolo compreso $\alpha$, e sia $d$ la lunghezza del terzo lato. Per la parte 1 si ha $d \le \operatorname{side}_k(a, b, \alpha)$, quindi $\alpha \ge \angle_k(a, b, d)$. Questo dimostra la parte 2. Nella sezione seguente resta quindi solo la parte 1.

## Che cosa fanno le ipotesi

*Un lato è minimo.* L'altro lato può essere una qualsiasi geodetica, anche non minima. Ma se nessuno dei due lati è minimo, il teorema è falso. Sulla sfera di raggio $\frac23$ si ha $K = \frac94 \ge 1$. Due geodetiche di lunghezza $\pi$ da un punto con angolo retto terminano alla distanza $\frac{\pi}{3}$. Il modello per $k = 1$ dà $0$ (@exr:rtop-long-sides).

*La lunghezza dell'altro lato.* Per $k = 1$ e $b = 2\pi$ il lato $c$ del modello si chiude, e la distanza tra gli estremi in $S^2$ è $a$. Sulla sfera di raggio $\frac23$ il punto $c(2\pi)$ è $-q$. La sua distanza da $p$ è $\frac{2\pi}{3} - a$, che è maggiore di $a$ per $a < \frac{\pi}{3}$.

*Il perimetro.* Per $K \ge k > 0$ il perimetro di un triangolo con lati minimi è sempre al più $2D_k$. L'@exr:rtop-perimeter lo mostra con i metodi della sezione seguente. Se è $2D_k$ e i lati sono più corti di $D_k$, il triangolo nel modello è una circonferenza massima e tutti i suoi angoli sono $\pi$.

*La dimensione.* Per $n = 1$ non ci sono piani, e $K \ge k$ non dice niente. Una circonferenza di lunghezza $10$ ha geodetiche minime di lunghezza $5 > \pi$.

*Completezza.* La dimostrazione richiede geodetiche minime da $p$ a tutti i punti di $c$.

## Esempi

::: example ex:rtop-paraboloid-hinge (Una cerniera su un paraboloide)
Prendi il paraboloide $z = \frac12(x^2 + y^2)$, il suo punto più basso $q$, e la cerniera con i lati $1$, $1$ e l'angolo $60°$. I lati sono meridiani, che sono geodetiche. La curvatura è $1$ in $q$ e positiva ovunque. Quindi $k = 0$ dà $d \le 1$. Un programma (@sec:rtop-computing) trova $d = 0.910548$. Questo è comunque maggiore di $0.86851$, il valore per la curvatura $1$.
:::

::: figure fig:rtop-toponogov {fig=g8-rtop-toponogov width=1.0}
(a) Un triangolo con lati minimi sull'ellissoide con semiassi $1$, $1.2$, $1.5$, dove $K \ge 0.30864$. Due lati hanno lunghezza $1$, il terzo ha $0.92143$. Gli angoli sono $60°$, $69.60°$ e $68.15°$. (b) Il triangolo con gli stessi lati nel piano modello per $k = 0.30864$, su una sfera di raggio $1.8$. I suoi angoli sono minori: $57.37°$, $65.07°$ e $65.07°$.
:::

::: example ex:rtop-cpn (Uguaglianza in alcune direzioni)
In $\mathbb{C}P^n$, $n \ge 2$, vale $K \ge 1$. Prendi due geodetiche $[\cos t \, z + \sin t \, w]$ e $[\cos t \, z + \sin t \, w']$ di lunghezza $a < \frac{\pi}{2}$, con versori $z$, $w$, $w'$, tutti e due $w$ e $w'$ orizzontali in $z$, e $w' \perp w$ rispetto al prodotto scalare reale. Gli estremi hanno distanza $\arccos |\cos^2 a + \sin^2 a \, \langle w, w' \rangle_{\mathbb{C}}|$ (@ex:rgeo-cpn). Se $\langle w, w' \rangle_{\mathbb{C}} = 0$, allora la distanza è $\arccos(\cos^2 a) = \operatorname{side}_1(a, a, \frac{\pi}{2})$. Quindi c'è uguaglianza. Se $w' = iw$, allora è $\arccos \sqrt{\cos^4 a + \sin^4 a}$, che è minore. Questo è $\operatorname{side}_4(a, a, \frac{\pi}{2})$: la cerniera sta in un $\mathbb{C}P^1$, una sfera di raggio $\frac12$.
:::

::: check chk:rtop-statement
1. Sia $K \ge 0$, sia $\gamma$ una geodetica minima di lunghezza $3$ e $c$ una geodetica di lunghezza $4$, con angolo retto. Qual è la massima distanza possibile tra gli estremi?
2. Un triangolo con lati minimi di lunghezza $1$ sta su una varietà con $K \ge 1$. Che cosa sai dei suoi angoli?
3. Il teorema dice qualcosa per $K \le k$?
:::
