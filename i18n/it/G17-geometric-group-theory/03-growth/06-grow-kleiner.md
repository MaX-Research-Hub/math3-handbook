---
title: Il teorema di Kleiner
source: content/G17-geometric-group-theory/03-growth/06-grow-kleiner.md
source_hash: "1eedc6c1"
translator: agent
reviewed_by: ""
---

Su $\mathbb{Z}^2$ le funzioni armoniche lipschitziane hanno dimensione $3$. Questa sezione mostra che la dimensione è finita in ogni gruppo di crescita polinomiale. L'idea è un gioco con due disuguaglianze. La prima dice che una funzione con gradiente piccolo è vicina alla sua media. La seconda dice che una funzione armonica non può avere un gradiente grande senza essere grande anche lei. Per una somma su un insieme finito $E \subseteq G$ scriviamo $\sum_E f = \sum_{x \in E} f(x)$.

::: lemma lem:grow-poincare (Disuguaglianza di Poincaré)
Sia $R \geq 1$ un intero, $f \colon G \to \mathbb{R}$, e sia $m$ la media di $f$ su $B(R)$. Allora
$$ \sum_{B(R)} |f - m|^2 \leq 2R^2 \, \frac{b(2R)}{b(R)} \sum_{B(2R)} |\nabla f|^2 . $$ {#eq:grow-poincare}
:::

::: proof
Sviluppa i quadrati per vedere che
$$ \sum_{x \in B(R)} |f(x) - m|^2 = \frac{1}{2b(R)} \sum_{x, y \in B(R)} |f(y) - f(x)|^2 . $$
Scrivi $y = xg$. Allora $g \in B(2R)$. Per ogni $g$ di questo tipo fissa una parola $s_1 \cdots s_k$ di lunghezza $k = |g| \leq 2R$, e poni $g_i = s_1 \cdots s_i$. Per la disuguaglianza di Cauchy e Schwarz
$$ |f(xg) - f(x)|^2 \leq k \sum_{i=1}^{k} |f(xg_{i-1}s_i) - f(xg_{i-1})|^2 \leq k \sum_{i=1}^{k} |\nabla f|^2(xg_{i-1}) . $$
Siano $x$ e $xg$ tutti e due in $B(R)$. Il punto $xg_{i-1}$ ha distanza $i - 1$ da $x$ e al più $k - i + 1$ da $xg$. Il minore di questi numeri è al più $\frac{k}{2} \leq R$, quindi $xg_{i-1} \in B(2R)$. Per $g$ e $i$ fissati, l'applicazione $x \mapsto xg_{i-1}$ è iniettiva. Quindi la somma su tutti questi $x$ è al più $k^2 \sum_{B(2R)} |\nabla f|^2 \leq 4R^2 \sum_{B(2R)} |\nabla f|^2$. Ci sono $b(2R)$ elementi $g$. Moltiplica per $\frac{1}{2b(R)}$.
:::

Il fattore $b(2R)/b(R)$ è limitato se la crescita è polinomiale e il raggio è buono. In un gruppo libero è circa $3^R$, e la disuguaglianza dice poco.

::: lemma lem:grow-reverse-poincare (Disuguaglianza inversa per funzioni armoniche)
Sia $R \geq 1$ un intero e sia $f \colon G \to \mathbb{R}$ armonica. Allora
$$ \sum_{B(R)} |\nabla f|^2 \leq \frac{|S|}{R^2} \sum_{B(2R + 1)} f^2 . $$ {#eq:grow-reverse}
:::

::: proof
Sia $\chi(x) = 1$ per $|x| \leq R + 1$, $\chi(x) = 0$ per $|x| \geq 2R + 1$, e $\chi(x) = (2R + 1 - |x|)/R$ tra i due. Lungo un lato $\chi$ varia al più di $\frac1R$. Per $x \in G$ e $s \in S$ poni $a = f(x)$, $a' = f(xs)$, $c = \chi(x)$ e $c' = \chi(xs)$. Svolgi i prodotti e trovi
$$ (c'a' - ca)^2 = (a' - a)(c'^2a' - c^2a) + aa'(c' - c)^2 . $$ {#eq:grow-product-rule}
Somma su tutte le coppie $(x, s)$. Tutte le somme sono finite. Sia $h = \chi^2 f$. Il primo termine a destra dà
$$ \sum_{x, s} (f(xs) - f(x))(h(xs) - h(x)) = -2 \sum_x h(x) \sum_s (f(xs) - f(x)) = 0 . $$
Qui la parte con $h(xs)$ diventa la parte con $-h(x)$ se sostituiamo $(x, s)$ con $(xs, s^{-1})$, e l'ultima somma è $0$ poiché $f$ è armonica. Nel secondo termine $c' \neq c$ solo se sia $x$ sia $xs$ stanno in $B(2R + 1)$. Con $aa' \leq \frac12(a^2 + a'^2)$ questo termine è al più
$$ \frac{1}{R^2} \sum_{\substack{x, s \\ x, xs \in B(2R + 1)}} \frac12 \big( f(x)^2 + f(xs)^2 \big) \leq \frac{|S|}{R^2} \sum_{B(2R + 1)} f^2 . $$
Nel primo membro dell'@eq:grow-product-rule teniamo solo gli $x \in B(R)$. Lì $c = c' = 1$, quindi otteniamo $\sum_{B(R)} |\nabla f|^2$.
:::

Abbiamo verificato tutti e due i lemmi in $H(\mathbb{Z})$ con otto funzioni armoniche su $B(9)$, cinque delle quali con valori casuali sulla sfera. Per queste, il primo membro dell'@eq:grow-reverse non ha mai superato $0.028$ del secondo membro.

## Lo spazio ha dimensione finita

::: theorem thm:grow-kleiner (Teorema di Kleiner)
Sia $b(n) \leq Cn^d$ per ogni $n \geq 1$. Allora le funzioni armoniche lipschitziane su $G$ formano uno spazio vettoriale di dimensione finita. La dimensione è al più un numero che dipende solo da $d$ e $|S|$.
:::

*Piano.* Sia $W$ uno spazio di queste funzioni di dimensione finita $D$. Per $f \in W$ poni $Q_R(f) = \sum_{B(R)} f^2$. Copri $B(R)$ con $N$ palle piccole (@fig:grow-covering). Se $f$ ha media $0$ su ognuna di esse, i due lemmi rendono $Q_R(f)$ molto più piccolo di $Q_{8R}(f)$. Queste sono solo $N$ condizioni. Quindi se $D$ è molto più grande di $N$, allora $Q_{8R}$ è molto più grande di $Q_R$ nella maggior parte delle direzioni di $W$. Ma la crescita polinomiale dice che $Q_{8R}$ non può essere così grande a tutte le scale $R$. Quindi $D$ è al più $2N$.

::: figure fig:grow-covering {fig=g17-grow-covering width=1.0}
Il ricoprimento nella dimostrazione per $\mathbb{Z}^2$, con $R = 16$ e $r = 2$. (a) Palle disgiunte $B(x_i, r)$ con centri in $B(R)$. Nessun'altra palla di questo tipo trova posto tra loro. (b) Le palle $B(x_i, 2r)$ coprono $B(R)$. Un punto può stare in più di una, ma il numero è limitato.
:::

::: proof
*Passo 1: il ricoprimento.* Sia $r \geq 1$ e $R = lr$ con $r$ e $l \geq 4$ interi. Scegli un numero massimo di punti $x_1, \dots, x_N$ in $B(R)$ tali che le palle $B(x_i, r)$ siano disgiunte. Appartengono a $B(R + r)$, quindi $N \leq b(2R)/b(r)$. Per ogni $x \in B(R)$ la palla $B(x, r)$ incontra qualche $B(x_i, r)$, quindi $x \in B(x_i, 2r)$. Così le palle $B(x_i, 2r)$ ricoprono $B(R)$. Se $x$ appartiene a $B(x_i, 4r)$ per $q$ indici $i$ distinti, allora $q$ palle disgiunte $B(x_i, r)$ sono contenute in $B(x, 5r)$. Quindi $q \leq b(5r)/b(r)$.

Sia $f$ armonica con media $0$ su ogni $B(x_i, 2r)$, e sia $K_1 \geq b(8r)/b(r)$. Il gruppo agisce per isometrie, quindi il @lem:grow-poincare vale per le palle attorno a $x_i$. Con il raggio $2r$ ottieni
$$ Q_R(f) \leq \sum_{i=1}^{N} \sum_{B(x_i, 2r)} f^2 \leq \sum_{i=1}^{N} 8r^2 K_1 \sum_{B(x_i, 4r)} |\nabla f|^2 \leq 8r^2 K_1^2 \sum_{B(2R)} |\nabla f|^2 , $$
poiché $B(x_i, 4r) \subseteq B(R + 4r) \subseteq B(2R)$, e ogni punto è contato al più $K_1$ volte. Per il @lem:grow-reverse-poincare con raggio $2R$, e poiché $4R + 1 \leq 8R$,
$$ Q_R(f) \leq 8r^2 K_1^2 \cdot \frac{|S|}{4R^2} \, Q_{8R}(f) = \frac{2 K_1^2 |S|}{l^2} \, Q_{8R}(f) . $$ {#eq:grow-small-form}

*Passo 2: le costanti.* Possiamo prendere $C$ più grande e supporre $C \geq 1$. Sia
$$ K_1 = 2^{12(d+1)} , \qquad K_3 = 2^{12(d+3)} , \qquad l = 2^a , \qquad K_2 = 2^{4(a+1)(d+1)} , $$
dove $a \geq 2$ è il più piccolo intero tale che $2K_1^2|S| \, l^{-2} \leq K_3^{-2}$. Tutte queste quantità dipendono solo da $d$ e $|S|$. Dimostriamo che $D \leq 2K_2$ per ogni spazio $W$ di funzioni armoniche lipschitziane di dimensione finita $D$. Allora l'intero spazio ha dimensione al più $2K_2$.

*Passo 3: le scale buone.* Le forme quadratiche $Q_R$ su $W$ crescono con $R$. Gli spazi $\{ f \in W : Q_R(f) = 0 \}$ diventano più piccoli al crescere di $R$, e solo $f = 0$ sta in tutti. Quindi esiste $j_0$ tale che $Q_R$ è definita positiva su $W$ per $R \geq 2^{j_0}$. Fissa una base di $W$, e sia $h(R) > 0$ il determinante della matrice di $Q_R$ per $R \geq 2^{j_0}$. Per $j \geq j_0$ poni
$$ u_j = \log_2 b(2^j) , \qquad v_j = \frac1D \log_2 h(2^j) . $$
Tutte e due le successioni sono non decrescenti. Per $u_j$ si ha $u_j \leq dj + \log_2 C$. Le funzioni della base soddisfano $|f(x)| \leq c(1 + |x|)$ per una certa $c$. Quindi gli elementi della matrice di $Q_R$ sono al più $c^2(1 + R)^2 b(R)$, e $h(R) \leq D! \, \big( c^2 (1 + R)^2 b(R) \big)^D$. Quindi $v_j \leq (d + 2)j + c'$ con una certa $c'$ che non dipende da $j$.

Sia $w_j$ una successione non decrescente con $w_j \leq ej + c''$. Per interi $p \geq 1$ e $n$, la somma delle differenze $w_{j+p} - w_j$ su $j_0 \leq j < j_0 + n$ è al più $p(w_{j_0+n+p} - w_{j_0})$, poiché si spezza in $p$ somme telescopiche. Questa è al più $pen$ più una costante. Quindi per $n$ grande, la parte di questi $j$ con $w_{j+p} - w_j > 4p(e + 1)$ è minore di $\frac14$. Usiamo questo fatto tre volte.

- $u_{j+3} - u_j \leq 12(d + 1)$, quindi $b(8r) \leq K_1 b(r)$ per $r = 2^j$.
- $u_{j+a+1} - u_j \leq 4(a + 1)(d + 1)$, quindi $N \leq b(2R)/b(r) \leq K_2$ per $R = 2^a r$.
- $v_{j+a+3} - v_{j+a} \leq 12(d + 3)$, quindi $h(8R) \leq K_3^D \, h(R)$.

Ognuna delle tre fallisce per meno di un quarto dei $j$ (per l'ultima sposta $j_0$ di $a$). Quindi esiste $j \geq j_0$ per cui valgono tutte e tre. Fissa questo $j$.

*Passo 4: confronto dei determinanti.* Scegli una base $e_1, \dots, e_D$ di $W$ che sia ortonormale rispetto a $Q_{8R}$ e ortogonale rispetto a $Q_R$, e poni $\lambda_i = Q_R(e_i)$. Allora $0 < \lambda_i \leq 1$ e
$$ \lambda_1 \lambda_2 \cdots \lambda_D = \frac{h(R)}{h(8R)} \geq K_3^{-D} . $$
Sia $E$ lo spazio generato dagli $e_i$ con $\lambda_i > K_3^{-2}$. Per $f \neq 0$ in $E$ si ha $Q_R(f) > K_3^{-2} Q_{8R}(f)$. Sia $W_0$ lo spazio delle $f \in W$ con media $0$ su ognuna delle $N$ palle $B(x_i, 2r)$. Per l'@eq:grow-small-form e la scelta di $a$ si ha $Q_R(f) \leq K_3^{-2} Q_{8R}(f)$ su $W_0$. Quindi $E \cap W_0 = 0$. La codimensione di $W_0$ è al più $N$, quindi $\dim E \leq N$. Se $D > N$, almeno $D - N$ dei $\lambda_i$ sono al più $K_3^{-2}$. Allora $K_3^{-D} \leq K_3^{-2(D - N)}$, quindi $D \geq 2(D - N)$, il che dà $D \leq 2N$. In ogni caso $D \leq 2N \leq 2K_2$.
:::

Guarda dove entra la crescita del gruppo. Dà le scale buone per le palle e una maggiorazione per il determinante. Le funzioni armoniche entrano solo con l'@eq:grow-reverse e con la maggiorazione $|f(x)| \leq c(1 + |x|)$. La stessa dimostrazione funziona con $c(1 + |x|)^k$ al suo posto. Quindi anche le funzioni armoniche con una data crescita polinomiale formano uno spazio di dimensione finita.

La maggiorazione è lontana dal vero. Per $\mathbb{Z}^2$ con $d = 2$ e $|S| = 4$ è $2^{1189}$, e la dimensione è $3$. Ci serve solo che la dimensione sia finita.

::: check chk:grow-kleiner
1. Calcola tutti e due i membri dell'@eq:grow-poincare per $G = \mathbb{Z}$, $S = \{ \pm 1 \}$, $f(x) = x$ e $R = 1$.
2. Trova una funzione su $\mathbb{Z}$ per cui l'@eq:grow-reverse non vale. Perché non c'è contraddizione?
3. Si ha $b(n) \leq Cn^d$ per ogni $n$. Perché questo non dà una maggiorazione per $b(8r)/b(r)$ per ogni $r$?
:::
