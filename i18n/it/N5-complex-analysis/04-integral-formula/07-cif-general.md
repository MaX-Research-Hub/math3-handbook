---
title: La formula generale
source: content/N5-complex-analysis/04-integral-formula/07-cif-general.md
source_hash: "b9649e38"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha enunciato il teorema di Cauchy per i cicli (@thm:cint-general) e ha rimandato la dimostrazione a questo capitolo. La dimostrazione seguente è di Dixon [@dixon1971]. Usa solo la formula su un disco, il teorema di Morera e il teorema di Liouville, e dimostra insieme la formula integrale per i cicli.

## L'enunciato

Ricorda dall'@eq:cint-cycle che un ciclo $\Gamma$ è una somma formale di curve chiuse lisce a tratti, con l'integrale e l'indice sommati sulle sue curve. La condizione del teorema è che $\Gamma$ non avvolga alcun punto esterno a $U$. La @fig:cif-cycle mostra un ciclo in una regione con due buchi.

::: figure fig:cif-cycle {fig=n5-cif-cycle width=0.55}
La regione $U$ è il disco $|z| < 2.5$ (con il bordo tratteggiato) privato di due dischi chiusi di raggio $0.3$, disegnati in grigio. Il ciclo $\Gamma = C(0, 2) - C(-1, 0.6) - C(1, 0.6)$ percorre in senso antiorario la circonferenza grande e in senso orario le due piccole. Il suo indice è $1$ sull'insieme colorato e $0$ dentro le circonferenze piccole e fuori da quella grande, quindi è $0$ in ogni punto esterno a $U$.
:::

::: theorem thm:cif-general-formula (Teorema e formula di Cauchy per i cicli) {lean="none: Mathlib has no cycles and no winding numbers in the plane, and no homology form of the formula of Cauchy"}
Sia $U$ un insieme aperto e sia $\Gamma$ un ciclo in $U$ con $n(\Gamma, a) = 0$ per ogni $a \notin U$. Allora per ogni $f$ olomorfa su $U$,
$$ n(\Gamma, z) f(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta \quad (z \in U \setminus \Gamma^*), \qquad \oint_\Gamma f(\zeta) \, d\zeta = 0 . $$ {#eq:cif-general}
:::

Prendi il ciclo della @fig:cif-cycle e un punto $z$ nell'insieme colorato. La formula dice che $f(z)$ è l'integrale sulla circonferenza grande meno gli integrali sulle due circonferenze piccole, ciascuno con il peso $1/(\zeta - z)$. Per la circonferenza $C(a, r)$ in un disco si ritrova il @thm:cif-integral-formula.

## La dimostrazione di Dixon

La dimostrazione richiede una funzione di due variabili. Sia $f$ olomorfa su $U$ e definisci $g$ su $U \times U$ ponendo
$$ g(\zeta, z) = \frac{f(\zeta) - f(z)}{\zeta - z} \quad (\zeta \neq z), \qquad g(z, z) = f'(z) . $$

::: lemma lem:cif-difference-quotient (Il rapporto incrementale è continuo)
La funzione $g$ è continua su $U \times U$. Per ogni $\zeta \in U$ fissato, la funzione $z \mapsto g(\zeta, z)$ è olomorfa su $U$.
:::

::: proof
Fuori dalla diagonale $\zeta = z$, la funzione $g$ è un quoziente di funzioni continue. Sia $z_0 \in U$ e $D(z_0, \delta) \subseteq U$. Per $\zeta, z$ in questo disco, il segmento $[z, \zeta]$ sta nel disco e $f$ è una primitiva di $f'$ lì. Quindi per $\zeta \neq z$,
$$ g(\zeta, z) = \frac{1}{\zeta - z} \int_{[z, \zeta]} f'(w) \, dw = \int_0^1 f'\big(z + t(\zeta - z)\big) \, dt , $$
e il secondo membro è uguale a $f'(z)$ anche quando $\zeta = z$. La funzione $f'$ è continua per il @cor:cif-smooth, ed è uniformemente continua su un disco chiuso più piccolo centrato in $z_0$. Quindi l'integrale tende a $f'(z_0)$ per $(\zeta, z) \to (z_0, z_0)$. Per $\zeta$ fissato, la funzione $z \mapsto g(\zeta, z)$ è olomorfa su $U \setminus \{\zeta\}$ e continua in $\zeta$, quindi è olomorfa su $U$ per il teorema di Goursat con un punto eccezionale (@thm:cint-goursat) e per il @thm:cif-morera.
:::

::: lean lem:cif-difference-quotient
:::

::: proof
(Dimostrazione del @thm:cif-general-formula.) Definiamo, per $z \in U$,
$$ h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta . $$
Per $z \in U \setminus \Gamma^*$ la definizione di indice dà
$$ h(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta - n(\Gamma, z) f(z) , $$ {#eq:cif-dixon-h}
quindi la formula @eq:cif-general dice che $h = 0$ su $U \setminus \Gamma^*$. Mostriamo che $h$ è la restrizione di una funzione intera limitata che tende a $0$ all'infinito.

Passo 1: $h$ è olomorfa su $U$. Spezza ogni curva di $\Gamma$ in tratti lisci $\gamma \colon [\alpha, \beta] \to U$. Su ogni tratto la funzione integranda $g(\gamma(t), z) \gamma'(t)$ è continua in $(t, z)$ e olomorfa in $z$, per il @lem:cif-difference-quotient. Quindi la @prop:cif-integral-holomorphic si applica a ogni tratto e $h$ è olomorfa su $U$.

Passo 2: un'estensione. Sia $V = \{ z \in \mathbb{C} \setminus \Gamma^* : n(\Gamma, z) = 0 \}$. È aperto, perché l'indice è costante sulle componenti dell'insieme aperto $\mathbb{C} \setminus \Gamma^*$ (@thm:cint-index-integer). Per ipotesi $V$ contiene ogni punto esterno a $U$, quindi $U \cup V = \mathbb{C}$. Su $V$ definisci
$$ h_1(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$
È olomorfa su $V$ ancora per la @prop:cif-integral-holomorphic. Su $U \cap V$ l'indice è $0$, quindi lì $h = h_1$ per l'@eq:cif-dixon-h. Così la funzione $\varphi$ uguale a $h$ su $U$ e a $h_1$ su $V$ è ben definita e intera.

Passo 3: $\varphi$ è identicamente $0$. L'insieme $V$ contiene la componente non limitata di $\mathbb{C} \setminus \Gamma^*$, quindi contiene tutti gli $z$ con $|z| > \rho$, per un opportuno $\rho$. Per questi $z$ la stima con la lunghezza dà
$$ |\varphi(z)| = |h_1(z)| \le \frac{L(\Gamma) \max_{\Gamma^*} |f|}{2\pi \, \operatorname{dist}(z, \Gamma^*)} \to 0 \quad (|z| \to \infty) , $$
dove $L(\Gamma)$ è la somma delle lunghezze delle curve di $\Gamma$. Quindi $\varphi$ è limitata all'esterno di un disco grande, e limitata su quel disco chiuso per continuità. Per il @thm:cif-liouville, $\varphi$ è costante e il suo limite all'infinito è $0$. Dunque $h = 0$ su $U$ e la formula è dimostrata.

Per il teorema, fissa $z \in U \setminus \Gamma^*$; un punto di questo tipo esiste, perché $U$ è aperto e la traccia $\Gamma^*$ non contiene alcun disco. Applica la formula a $F(\zeta) = (\zeta - z) f(\zeta)$, che si annulla in $z$:
$$ 0 = n(\Gamma, z) F(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{F(\zeta)}{\zeta - z} \, d\zeta = \frac{1}{2\pi i} \oint_\Gamma f(\zeta) \, d\zeta . $$
:::

La dimostrazione usa l'indice solo attraverso due fatti: è un intero costante sulle componenti, ed è $0$ sulla componente non limitata. Non richiede omotopie né proprietà topologiche della regione oltre alla condizione sull'indice.

## Due casi particolari

Se ogni curva chiusa $\gamma$ in $U$ è nullomotopa, allora $n(\gamma, a) = 0$ per $a \notin U$ per il @thm:cint-homotopy, e la formula vale per ogni curva chiusa in $U$. Per una corona circolare $A = \{ r < |z - c| < R \}$ e $r < \rho_1 < \rho_2 < R$, il ciclo $C(c, \rho_2) - C(c, \rho_1)$ soddisfa la condizione, come ha mostrato la @sec:cint-general. Quindi per $\rho_1 < |z - c| < \rho_2$,
$$ f(z) = \frac{1}{2\pi i} \oint_{C(c, \rho_2)} \frac{f(\zeta)}{\zeta - z} \, d\zeta - \frac{1}{2\pi i} \oint_{C(c, \rho_1)} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$ {#eq:cif-annulus}
Il Capitolo 5 sviluppa i due integrali in potenze di $z - c$ e di $1/(z - c)$, come nel @thm:cif-analytic, e trova la serie di Laurent di $f$.

::: check chk:cif-general
1. Nella regione della @fig:cif-cycle, sia $\Gamma' = C(0, 2) - C(-1, 0.6)$. È vero che $n(\Gamma', a) = 0$ per ogni $a \notin U$? Che cosa non va nell'@eq:cif-general per $f(z) = 1/(z - 1)$?
2. Sia $f$ olomorfa su $\mathbb{C} \setminus \{0\}$. Dimostra che $\oint_{C(0, 1)} f = \oint_{C(0, 5)} f$ usando il @thm:cif-general-formula.
3. Dove nella dimostrazione del @thm:cif-general-formula si usa la condizione $n(\Gamma, a) = 0$ per $a \notin U$?
:::
