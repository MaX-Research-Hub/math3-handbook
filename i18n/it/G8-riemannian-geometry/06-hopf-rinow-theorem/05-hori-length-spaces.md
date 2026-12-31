---
title: Spazi di lunghezza
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/05-hori-length-spaces.md
source_hash: "2f89df70"
translator: agent
reviewed_by: ""
---

Il passo da (c) a (b) nel @thm:hori-hopf-rinow parla solo di distanze e insiemi compatti. In questa sezione $(X, d)$ è uno spazio metrico e una curva è un'applicazione continua $c \colon [a, b] \to X$.

::: definition def:hori-length-space (Spazio di lunghezza)
La lunghezza di una curva $c \colon [a, b] \to X$ è
$$ L(c) = \sup \sum_{i = 1}^{m} d(c(t_{i-1}), c(t_i)) \in [0, \infty] , $$ {#eq:hori-length}
con l'estremo superiore su tutte le partizioni $a = t_0 \le t_1 \le \dots \le t_m = b$. Uno **spazio di lunghezza** è uno spazio metrico $X$ tale che per ogni $x, y \in X$ la distanza $d(x, y)$ sia l'estremo inferiore delle lunghezze delle curve da $x$ a $y$.
:::

In ogni spazio metrico $L(c) \ge d(c(a), c(b))$, per la partizione con un solo passo. La circonferenza in $\mathbb{R}^2$ con la distanza di $\mathbb{R}^2$ non è uno spazio di lunghezza: i punti antipodali hanno distanza $2$, ma le curve che li collegano hanno lunghezza almeno $\pi$. La superficie di un cubo, con l'estremo inferiore delle lunghezze come distanza, è uno spazio di lunghezza.

Una varietà riemanniana connessa $M$ è uno spazio di lunghezza, e per una curva liscia a tratti la nuova lunghezza coincide con la vecchia. Infatti sia $\ell(t)$ la nuova lunghezza di $c$ su $[a, t]$. Per $h > 0$ si ha $d(c(t), c(t + h)) \le \ell(t + h) - \ell(t) \le \int_t^{t + h} |c'|$. Dividi per $h$ e fai tendere $h \to 0$. Tutti e due i membri tendono a $|c'(t)|$, per l'@exr:rgeo-distance. Quindi $\ell' = |c'|$ tranne in un numero finito di angoli.

::: lemma lem:hori-semicontinuous (Lunghezze e limiti)
Siano le curve $c_k \colon [a, b] \to X$ convergenti alla curva $c$ in ogni punto di $[a, b]$. Allora $L(c) \le \liminf_k L(c_k)$.
:::

::: proof
Per una fissata partizione, la somma nell'@eq:hori-length per $c$ è il limite delle somme per $c_k$, quindi è al più $\liminf_k L(c_k)$. Prendi l'estremo superiore su tutte le partizioni.
:::

La lunghezza può calare nel passaggio al limite. Le curve a zigzag con $k$ denti di pendenza $\pm 1$ su $[0, 1]$ hanno lunghezza $\sqrt{2}$ e convergono a un segmento di lunghezza $1$.

::: theorem thm:hori-cohn-vossen (Cohn-Vossen)
Sia $X$ uno spazio di lunghezza completo come spazio metrico e localmente compatto.

1. Ogni sottoinsieme chiuso e limitato di $X$ è compatto.
2. Per ogni $x, y \in X$ esiste una curva $c \colon [0, 1] \to X$ da $x$ a $y$ tale che $d(c(s), c(t)) = |s - t| \, d(x, y)$ per ogni $s, t$. In particolare $L(c) = d(x, y)$.
:::

::: proof
Usiamo più volte il passo seguente. (*) Siano $d(p, x) > r > 0$ e $\eta > 0$. Allora esiste un $y$ con $d(p, y) = r$ e $d(y, x) < d(p, x) - r + \eta$. Per vederlo, prendi una curva da $p$ a $x$ di lunghezza minore di $d(p, x) + \eta$. La distanza da $p$ assume il valore $r$ in qualche punto $y$. La parte prima di $y$ ha lunghezza almeno $r$, quindi il resto è più corto di $d(p, x) - r + \eta$.

*Parte 1.* Fissa $p \in X$. Basta mostrare che tutte le $\bar{B}_r(p)$ sono compatte. Sia $R$ l'estremo superiore degli $r > 0$ per cui questo vale. Poiché $X$ è localmente compatto, $R > 0$. Supponi che $R < \infty$.

*La palla di raggio $R$ è compatta.* È un sottoinsieme chiuso di uno spazio completo, quindi è completo. Mostriamo che per ogni $\varepsilon$ con $0 < \varepsilon < R$ è coperta da un numero finito di palle di raggio $2\varepsilon$. La palla $\bar{B}_{R - \varepsilon/2}(p)$ è compatta, quindi contiene un numero finito di punti $y_1, \dots, y_m$ tali che ogni suo punto sia a distanza minore di $\varepsilon$ da uno di questi. Sia $x \in \bar{B}_R(p)$. Per (*) con $r = R - \frac{\varepsilon}{2}$ e $\eta = \frac{\varepsilon}{2}$ esiste un punto $y$ della palla minore con $d(y, x) < \varepsilon$, oppure $x$ appartiene alla palla minore stessa. Quindi $d(x, y_i) < 2\varepsilon$ per qualche $i$. Uno spazio metrico completo con queste coperture finite per ogni $\varepsilon$ è compatto.

*Una palla più grande è compatta.* Ogni punto di $\bar{B}_R(p)$ ha un intorno compatto. Un numero finito dei loro interni copre $\bar{B}_R(p)$. Sia $V$ l'unione di questi interni. È aperto e contenuto in un insieme compatto $U$. La distanza dei punti del compatto $\bar{B}_R(p)$ da $X \setminus V$ ha un estremo inferiore positivo $2\eta$. (Prendi $\eta = 1$ se $V = X$.) Sia $d(p, x) \le R + \eta$. Per (*) con $r = R$ esiste un punto $y \in \bar{B}_R(p)$ con $d(y, x) < 2\eta$, quindi $x \in V$. Così $\bar{B}_{R + \eta}(p)$ è un sottoinsieme chiuso di $U$, quindi è compatto. Questa è una contraddizione con la scelta di $R$.

*Parte 2.* Siano $x \ne y$ e $\ell = d(x, y)$. Troviamo prima un *punto medio*, cioè un punto $z$ tale che $d(x, z) = d(z, y) = \frac{\ell}{2}$. Per (*) con $p = x$ esistono punti $z_k$ con $d(x, z_k) = \frac{\ell}{2}$ e $d(z_k, y) < \frac{\ell}{2} + \frac1k$. Per la parte 1 una successione estratta ha un limite $z$. Allora $d(x, z) = \frac{\ell}{2}$ e $d(z, y) \le \frac{\ell}{2}$, e la disuguaglianza triangolare dà l'uguaglianza.

Ora poni $c(0) = x$, $c(1) = y$, sia $c(\frac12)$ un punto medio tra $x$ e $y$, e procedi con $c(\frac14)$ e $c(\frac34)$ tra i loro vicini, e così via (@fig:hori-length-space). Così si definisce $c$ sull'insieme $D$ di tutti i numeri $j/2^n$ in $[0, 1]$. I vicini al livello $n$ hanno distanza $\ell/2^n$. Quindi $d(c(s), c(t)) \le |s - t| \, \ell$ per $s, t \in D$. Se non fosse un'uguaglianza per qualche $s < t$, allora $d(x, y)$ sarebbe minore di $s\ell + (t - s)\ell + (1 - t)\ell = \ell$. Quindi è un'uguaglianza. Poiché $X$ è completo e $D$ è denso in $[0, 1]$, $c$ si estende a un'applicazione continua su $[0, 1]$ con la stessa uguaglianza. Ogni somma nell'@eq:hori-length è $\ell$, quindi $L(c) = \ell$.
:::

::: figure fig:hori-length-space {fig=g8-hori-length-space width=1.0}
I punti medi costruiscono un cammino minimo sulla superficie di un cubo di lato $1$, dal centro $x$ di una faccia a un vertice $y$ della faccia opposta. La distanza è $\frac{\sqrt{10}}{2} = 1.581$. (a) Un punto medio. (b) Tre punti. (c) Sette punti e il cammino limite.
:::

Non si può togliere né la compattezza locale né la completezza. Il piano privato di un punto è localmente compatto e non completo. In uno spazio di Hilbert di dimensione infinita, che è uno spazio di lunghezza completo, le palle chiuse non sono compatte.

Per una varietà riemanniana il teorema dà di nuovo il passo da (c) a (b) e le curve minime. Non contiene (a) e (d), che parlano di geodetiche definite per tutti i tempi. Per gli spazi di lunghezza localmente compatti esiste anche una versione con una condizione sulle curve minime da un punto [@bishop2013, Sezione 8].

Su una varietà, le curve che conservano le distanze in questo senso sono geodetiche, anche se non supponi l'esistenza di una derivata.

::: lemma lem:hori-metric-geodesic (Curve che conservano le distanze)
Sia $M$ una varietà riemanniana connessa, $I$ un intervallo e $\sigma \ge 0$. Sia $c \colon I \to M$ un'applicazione tale che ogni $t_0 \in I$ abbia un intorno in $I$ con $d(c(s), c(t)) = \sigma |s - t|$ per ogni $s, t$ in questo intorno. Allora $c$ è una geodetica di velocità $\sigma$.
:::

::: proof
Per $\sigma = 0$ l'applicazione $c$ è costante. Sia $\sigma > 0$ e $t_0 \in I$, e prendi $W \ni c(t_0)$ e $\varepsilon$ dal @lem:rgeo-uniformly-normal. Siano $s < u$ vicini a $t_0$, con $c([s, u]) \subset W$. Sia $\gamma \colon [s, u] \to M$ la geodetica minima da $c(s)$ a $c(u)$. Per il @thm:rgeo-locally-shortest è l'unica curva minima liscia a tratti di velocità costante tra loro. Per $s < t < u$ unisci le geodetiche minime da $c(s)$ a $c(t)$ e da $c(t)$ a $c(u)$. La lunghezza totale è $\sigma(t - s) + \sigma(u - t) = d(c(s), c(u))$. Quindi questa curva è $\gamma$, a meno del parametro, e $c(t)$ è il punto di $\gamma$ alla distanza $\sigma(t - s)$ da $c(s)$. Quindi $c(t) = \gamma(t)$. Questo vale per ogni $t \in [s, u]$, e $[s, u]$ può essere un intervallo piccolo qualsiasi intorno a $t_0$ in $I$.
:::

::: check chk:hori-length-spaces
1. $\mathbb{R}^2$ con la distanza $|x_1 - y_1| + |x_2 - y_2|$ è uno spazio di lunghezza? La curva minima tra due punti è unica?
2. L'insieme $\mathbb{Q}$ con la distanza usuale è uno spazio di lunghezza?
3. Dove nella dimostrazione della parte 1 si usa che $X$ è completo?
:::
