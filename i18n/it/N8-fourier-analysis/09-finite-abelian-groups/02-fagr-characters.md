---
title: Caratteri
source: content/N8-fourier-analysis/09-finite-abelian-groups/02-fagr-characters.md
source_hash: "4a4d9bf3"
translator: agent
reviewed_by: ""
---

Un gruppo abeliano è un insieme $G$ con un'addizione associativa e commutativa, uno zero $0$ e un opposto $-x$ di ogni $x$. Un sottogruppo è un sottoinsieme che contiene $0$ ed è chiuso rispetto a somme e opposti. In questo capitolo $G$ è sempre finito, con $|G|$ elementi. Tre esempi sono i più importanti:

- $\mathbb{Z}/N\mathbb{Z}$, le classi di resto modulo $N$ con l'addizione (@def:residue-class);
- il prodotto $G \times H$ di due gruppi, dove le coppie $(x, y)$ si sommano componente per componente;
- $(\mathbb{Z}/q\mathbb{Z})^\times$, le classi modulo $q$ che hanno un inverso, con la moltiplicazione. Per $q \ge 2$ sono le classi $a$ con $\gcd(a, q) = 1$ (@prop:inverse-mod-n). Qui l'operazione è scritta come prodotto, lo zero del gruppo è la classe di $1$, e l'opposto di $a$ è $a^{-1}$.

Un omomorfismo è un'applicazione tra gruppi che rispetta le due operazioni.

::: definition def:fagr-character (Caratteri)
Un **carattere di un gruppo abeliano finito** $G$ è una funzione $\chi : G \to \mathbb{C}$ con $|\chi(x)| = 1$ e
$$ \chi(x + y) = \chi(x) \chi(y) \quad \text{per ogni }  x, y \in G . $$ {#eq:fagr-character}
:::

::: lean def:fagr-character
:::

Quindi un [[finite-abelian-character|carattere]] è un omomorfismo da $G$ ai numeri di modulo $1$ con la moltiplicazione. Dall'@eq:fagr-character ottieni $\chi(0) = \chi(0)^2$, quindi $\chi(0) = 1$, e poi $\chi(-x) = \chi(x)^{-1} = \overline{\chi(x)}$. La funzione che vale $1$ ovunque è un carattere: lo indichiamo con $\chi_0$ e lo chiamiamo banale.

Per $x \in G$ le somme $x, 2x, 3x, \dots$ non possono essere tutte distinte. Se $jx = lx$ con $j < l$, allora $(l - j)x = 0$. Il più piccolo $m \ge 1$ tale che $mx = 0$ è l'ordine di $x$. Allora $\chi(x)^m = \chi(mx) = 1$, quindi i valori di un carattere sono radici dell'unità (@def:uni-root-of-unity).

::: proposition prop:fagr-cyclic-characters (Caratteri di $\mathbb{Z}/N\mathbb{Z}$)
Per ogni $k \in \mathbb{Z}/N\mathbb{Z}$ la funzione
$$ \chi_k(j) = e^{2\pi i jk/N} $$ {#eq:fagr-cyclic}
è un carattere di $\mathbb{Z}/N\mathbb{Z}$. Questi $N$ caratteri sono distinti, non ce ne sono altri, e $\chi_k \chi_l = \chi_{k+l}$.
:::

::: proof
Il valore $e^{2\pi i jk/N}$ non cambia quando $j$ o $k$ varia di un multiplo di $N$, quindi $\chi_k$ è una funzione su $\mathbb{Z}/N\mathbb{Z}$ che dipende solo dalla classe di $k$. La legge degli esponenti dà l'@eq:fagr-character e $\chi_k \chi_l = \chi_{k+l}$. I valori $\chi_k(1) = e^{2\pi i k/N}$ per $k = 0, \dots, N - 1$ sono distinti, quindi i caratteri sono distinti.

Sia $\chi$ un carattere qualsiasi e $z = \chi(1)$. Allora $z^N = \chi(N) = \chi(0) = 1$. Le radici $N$-esime dell'unità sono i numeri $e^{2\pi i k/N}$, quindi $z = e^{2\pi i k/N}$ per qualche $k$, e $\chi(j) = \chi(1)^j = e^{2\pi i jk/N} = \chi_k(j)$.
:::

::: lean prop:fagr-cyclic-characters
:::

Le parti reali di quattro caratteri di $\mathbb{Z}/16\mathbb{Z}$ sono disegnate nella @fig:fagr-characters. Un carattere con $k$ grande non è necessariamente un'onda veloce: $\chi_{13} = \chi_{-3} = \overline{\chi_3}$, e nei punti $j$ la sua parte reale è quella di $\chi_3$. L'onda più veloce è $\chi_8(j) = (-1)^j$.

::: figure fig:fagr-characters {fig=n8-fagr-characters width=1.0}
I numeri $\operatorname{Re} \chi_k(j) = \cos \frac{2\pi jk}{16}$ per $j = 0, \dots, 15$ e $k = 1, 3, 8, 13$, con le curve del coseno che li interpolano. Le curve per $k = 3$ e $k = 13$ sono diverse, ma i loro valori nei sedici punti sono gli stessi.
:::

## Prodotti di gruppi

::: proposition prop:fagr-product (Caratteri di un prodotto) {lean="none: Mathlib has no description of the characters of a product of finite abelian groups"}
Siano $G$ e $H$ gruppi abeliani finiti. Se $\chi$ e $\psi$ sono caratteri di $G$ e $H$, allora
$$ (\chi \otimes \psi)(x, y) = \chi(x) \psi(y) $$ {#eq:fagr-product}
è un carattere di $G \times H$. Ogni carattere di $G \times H$ ha questa forma per una e una sola coppia $(\chi, \psi)$.
:::

::: proof
Il prodotto nell'@eq:fagr-product ha modulo $1$ e soddisfa l'@eq:fagr-character perché lo fanno entrambi i fattori. Sia $\eta$ un carattere di $G \times H$. Allora $\chi(x) = \eta(x, 0)$ e $\psi(y) = \eta(0, y)$ sono caratteri di $G$ e $H$. Poiché $(x, y) = (x, 0) + (0, y)$, ottieni $\eta = \chi \otimes \psi$. La coppia è unica, perché $(\chi \otimes \psi)(x, 0) = \chi(x)$ e $(\chi \otimes \psi)(0, y) = \psi(y)$.
:::

::: example ex:fagr-two-four (Il gruppo $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$)
Per la @prop:fagr-cyclic-characters i caratteri di $\mathbb{Z}/2\mathbb{Z}$ sono $(-1)^{kx}$ e quelli di $\mathbb{Z}/4\mathbb{Z}$ sono $i^{ly}$. Quindi il gruppo ha gli otto caratteri $(-1)^{kx} i^{ly}$ con $k \in \{0, 1\}$ e $l \in \{0, 1, 2, 3\}$. Sono le righe della @fig:fagr-product. La tabella mostra che questo gruppo è diverso da $\mathbb{Z}/8\mathbb{Z}$: tutti i suoi caratteri hanno come valori solo $1, i, -1, -i$, mentre $\chi_1$ su $\mathbb{Z}/8\mathbb{Z}$ assume il valore $e^{2\pi i/8}$.
:::

::: figure fig:fagr-product {fig=n8-fagr-product width=0.95}
I caratteri di $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$. La riga $(k, l)$ ha i valori di $(-1)^{kx} i^{ly}$ negli otto elementi $(x, y)$. Nella metà inferiore la parte destra è la parte sinistra con i segni opposti.
:::

## Ortogonalità

Per funzioni $f, g : G \to \mathbb{C}$ usiamo il prodotto scalare
$$ \langle f, g \rangle = \frac{1}{|G|} \sum_{x \in G} \overline{f(x)} \, g(x) , \qquad \lVert f \rVert_2^2 = \langle f, f \rangle . $$ {#eq:fagr-inner}
È una media sul gruppo, come sulla circonferenza nel Capitolo 3.

::: theorem thm:fagr-orthogonality (Ortogonalità dei caratteri)
Sia $\chi$ un carattere di $G$. Allora
$$ \frac{1}{|G|} \sum_{x \in G} \chi(x) = \begin{cases} 1 & \text{se }  \chi = \chi_0 , \\ 0 & \text{altrimenti.} \end{cases} $$ {#eq:fagr-sum-rule}
Quindi i caratteri di $G$ sono ortonormali: $\langle \chi, \chi \rangle = 1$, e $\langle \chi, \psi \rangle = 0$ per $\chi \ne \psi$.
:::

::: proof
Per $\chi = \chi_0$ tutti i termini sono $1$. Altrimenti esiste $a \in G$ con $\chi(a) \ne 1$. Quando $x$ percorre $G$, anche $x + a$ lo percorre, perché $x \mapsto x - a$ è l'applicazione inversa. Quindi $S = \sum_x \chi(x)$ soddisfa
$$ S = \sum_x \chi(x + a) = \chi(a) \sum_x \chi(x) = \chi(a) S , $$
e $(1 - \chi(a)) S = 0$ dà $S = 0$.

Per due caratteri $\chi$ e $\psi$ la funzione $\overline{\chi} \psi$ è un carattere, e $\langle \chi, \psi \rangle$ è la sua media. È banale esattamente quando $\psi(x) = \overline{\chi(x)}^{-1} = \chi(x)$ per ogni $x$.
:::

::: lean thm:fagr-orthogonality
:::

Per $G = \mathbb{Z}/N\mathbb{Z}$ e $\chi = \chi_m$ l'@eq:fagr-sum-rule diventa $\sum_j \omega^{jm} = N$ se $N$ divide $m$, e $0$ altrimenti, con $\omega = e^{2\pi i/N}$. Questa è la somma di potenze di S23 (@prop:uni-power-sums), e il caso $m = 1$ dice, per $N \ge 2$, che le radici $N$-esime dell'unità hanno somma zero (@thm:uni-sum-zero). S23 dice che questa regola è alla base della trasformata discreta. La sezione seguente mostra perché.

::: check chk:fagr-characters
1. Perché $\chi(-x) = \overline{\chi(x)}$ per un carattere $\chi$?
2. Quanti caratteri ha $\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$, e quali valori assumono?
3. Qual è la media di $\overline{\chi_2} \chi_5$ su $\mathbb{Z}/8\mathbb{Z}$?
:::
