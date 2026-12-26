---
title: Il disco e il semipiano
source: content/N5-complex-analysis/09-conformal/04-conf-disc.md
source_hash: "6f227fad"
translator: agent
reviewed_by: ""
---

Sia $\mathbb{D} = \{ z : |z| < 1 \}$ il disco unitario e $\mathbb{H} = \{ z : \operatorname{Im} z > 0 \}$ il semipiano superiore. Entrambi sono limitati da una circonferenza in $\hat{\mathbb{C}}$, e una trasformazione di Möbius trasforma l'uno nell'altro. Questa sezione descrive questa trasformazione e gli automorfismi di entrambe le regioni.

## La trasformazione di Cayley

::: definition def:conf-cayley (Trasformazione di Cayley)
La **trasformazione di Cayley** è la trasformazione di Möbius
$$ C(z) = \frac{z - i}{z + i} , \qquad C^{-1}(w) = i \, \frac{1 + w}{1 - w} . $$ {#eq:conf-cayley}
:::

::: lean def:conf-cayley
:::

::: proposition prop:conf-cayley (Il semipiano nel disco)
La trasformazione di Cayley manda $\mathbb{H}$ su $\mathbb{D}$ e $\mathbb{R} \cup \{\infty\}$ sulla circonferenza unitaria, con $C(i) = 0$, $C(0) = -1$, $C(1) = -i$ e $C(\infty) = 1$.
:::

::: proof
Il numero $|C(z)| = \frac{|z - i|}{|z + i|}$ è minore di $1$ esattamente quando $z$ è più vicino a $i$ che a $-i$, cioè quando $\operatorname{Im} z > 0$. È uguale a $1$ esattamente quando $z$ è reale. Poiché $C$ è una biiezione di $\hat{\mathbb{C}}$, e $C^{-1}$ manda $\mathbb{D}$ in $\mathbb{H}$ con lo stesso calcolo, $C$ manda $\mathbb{H}$ su $\mathbb{D}$.
:::

::: lean prop:conf-cayley
:::

La @fig:conf-cayley mostra l'immagine di una griglia di $\mathbb{H}$. Le rette orizzontali $\operatorname{Im} z = t$ vanno in circonferenze di $\mathbb{D}$ che toccano la circonferenza unitaria in $1 = C(\infty)$. Le rette verticali vanno in archi che incontrano la circonferenza unitaria ad angolo retto, poiché sono parti di rette che incontrano $\mathbb{R}$ ad angolo retto.

::: figure fig:conf-cayley {fig=n5-conf-cayley width=0.66 panels=2}
(a) Le rette $\operatorname{Re} z = k/2$, $-4 \le k \le 4$, e $\operatorname{Im} z = 0.25, 0.5, 1, 2$ in $\mathbb{H}$. (b) Le loro immagini tramite la trasformazione di Cayley. La retta $\operatorname{Im} z = t$ va nella circonferenza di centro $\frac{t}{1 + t}$ e raggio $\frac{1}{1 + t}$, che tocca la circonferenza unitaria in $1$. Il punto $i$ va in $0$.
:::

## Gli automorfismi del disco

Per $a \in \mathbb{D}$ sia
$$ \varphi_a(z) = \frac{z - a}{1 - \bar a z} . $$ {#eq:conf-phi}
Il suo polo $\frac{1}{\bar a}$ sta fuori dal disco chiuso, e $\varphi_a(a) = 0$. Un calcolo diretto dà l'identità
$$ 1 - |\varphi_a(z)|^2 = \frac{(1 - |a|^2)(1 - |z|^2)}{|1 - \bar a z|^2} , $$ {#eq:conf-phi-identity}
poiché $|1 - \bar a z|^2 - |z - a|^2 = 1 + |a|^2 |z|^2 - |z|^2 - |a|^2 = (1 - |a|^2)(1 - |z|^2)$.

::: proposition prop:conf-phi (Le applicazioni $\varphi_a$)
Sia $a \in \mathbb{D}$. L'applicazione $\varphi_a$ è un'applicazione conforme di $\mathbb{D}$ su $\mathbb{D}$ con $\varphi_a(a) = 0$, e $\varphi_a^{-1} = \varphi_{-a}$. Manda la circonferenza unitaria su se stessa, e
$$ \varphi_a'(0) = 1 - |a|^2 , \qquad \varphi_a'(a) = \frac{1}{1 - |a|^2} . $$ {#eq:conf-phi-derivative}
:::

::: proof
Per l'@eq:conf-phi-identity, $|\varphi_a(z)| < 1$ quando $|z| < 1$ e $|\varphi_a(z)| = 1$ quando $|z| = 1$. Un calcolo mostra che $\varphi_{-a}(\varphi_a(z)) = z$, quindi $\varphi_{-a}$ è l'inversa di $\varphi_a$, e manda $\mathbb{D}$ in $\mathbb{D}$ per lo stesso motivo. Dunque $\varphi_a$ è una biiezione di $\mathbb{D}$. Per l'@eq:conf-mobius-derivative, $\varphi_a'(z) = \frac{1 - |a|^2}{(1 - \bar a z)^2}$, che dà l'@eq:conf-phi-derivative e non è mai $0$.
:::

::: lean prop:conf-phi
:::

::: definition def:conf-disc-automorphism (Automorfismi del disco)
Un **automorfismo del disco** è un'applicazione conforme di $\mathbb{D}$ su $\mathbb{D}$. Le rotazioni $z \mapsto e^{i\theta} z$, le applicazioni $\varphi_a$ e le loro composizioni sono automorfismi del disco.
:::

::: lean def:conf-disc-automorphism
:::

La sezione successiva dimostra che ogni automorfismo del disco è $e^{i\theta} \varphi_a$ per un opportuno $\theta$ e $a$ (@thm:conf-disc-automorphisms). Con gli automorfismi, quindi, ogni punto si può portare in ogni altro: $\varphi_{-b} \circ \varphi_a$ manda $a$ in $b$. La @fig:conf-disc-automorphism mostra come $\varphi_a$ muove il disco. I punti vicini ad $a$ vanno vicino a $0$ e si allargano, e quelli sul lato opposto si avvicinano alla circonferenza.

::: figure fig:conf-disc-automorphism {fig=n5-conf-disc-automorphism width=0.66 panels=2}
(a) Le circonferenze $|z| = 0.2, 0.4, 0.6, 0.8$ e dodici raggi di $\mathbb{D}$. (b) Le loro immagini tramite $\varphi_a$ con $a = 0.5$. Le circonferenze vanno in circonferenze e i raggi in archi di circonferenze per $\varphi_a(0) = -0.5$ e $\varphi_a(\infty) = -\frac{1}{\bar a} = -2$.
:::

## Gli automorfismi del semipiano

Per una trasformazione di Möbius $T$ a matrice reale, un breve calcolo dà
$$ \operatorname{Im} T(z) = \frac{(ad - bc) \operatorname{Im} z}{|cz + d|^2} . $$ {#eq:conf-im}

::: proposition prop:conf-half-plane-automorphisms (Automorfismi del semipiano)
Siano $a, b, c, d$ reali con $ad - bc = 1$. Allora $T(z) = \frac{az + b}{cz + d}$ è un automorfismo di $\mathbb{H}$. Ogni automorfismo di $\mathbb{H}$ ha questa forma, e le matrici $M$ e $-M$ danno la stessa applicazione.
:::

::: proof
Per l'@eq:conf-im, $T$ manda $\mathbb{H}$ in $\mathbb{H}$, e lo fa anche la sua inversa, che ha matrice reale $\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$ di determinante $1$. Viceversa, sia $F$ un automorfismo di $\mathbb{H}$. Allora $C \circ F \circ C^{-1}$ è un automorfismo di $\mathbb{D}$, quindi è una trasformazione di Möbius per il @thm:conf-disc-automorphisms, e $F$ è una trasformazione di Möbius. Manda $\mathbb{H}$ su $\mathbb{H}$, quindi per continuità manda il bordo $\mathbb{R} \cup \{\infty\}$ su se stesso. Allora $F$ manda $0, 1, \infty$ in tre punti di $\mathbb{R} \cup \{\infty\}$, e la matrice dell'@alg:conf-three-points è reale. Per l'@eq:conf-im il suo determinante $\delta$ è positivo, poiché $F(i) \in \mathbb{H}$, e la matrice divisa per $\sqrt\delta$ ha determinante $1$. L'ultima affermazione è il punto 3 del @thm:conf-mobius-group.
:::

::: lean prop:conf-half-plane-automorphisms
:::

Dunque gli automorfismi di $\mathbb{H}$ corrispondono alle matrici reali $2 \times 2$ di determinante $1$, con $M$ e $-M$ identificati. L'applicazione $S(z) = -\frac{1}{z}$, con matrice $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, e la traslazione $z \mapsto z + 1$ hanno matrici intere. Le applicazioni con matrici intere di determinante $1$ sono le trasformazioni modulari della teoria dei numeri.

::: check chk:conf-disc
1. Trova un automorfismo di $\mathbb{D}$ che mandi $\frac12$ in $-\frac{i}{2}$.
2. Trova un automorfismo di $\mathbb{H}$ che mandi $i$ in $2 + 3i$.
3. Dimostra che $z \mapsto \frac{2z + 1}{z + 1}$ manda $\mathbb{H}$ su $\mathbb{H}$.
:::
