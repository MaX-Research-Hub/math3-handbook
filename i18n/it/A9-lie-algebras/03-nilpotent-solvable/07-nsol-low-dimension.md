---
title: Algebre di Lie di dimensione tre
source: content/A9-lie-algebras/03-nilpotent-solvable/07-nsol-low-dimension.md
source_hash: "1188a9bb"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha trovato le due algebre di Lie di dimensione $2$: quella abeliana e l'algebra con $[x, y] = y$. Entrambe sono risolubili. In dimensione $3$ su $\mathbb{C}$ i teoremi di questo capitolo ordinano tutte le algebre di Lie secondo la dimensione di $[L, L]$ (@fig:nsol-dim-three). Nell'elenco, i commutatori di vettori della base che non sono indicati sono $0$, a parte la regola $[u, v] = -[v, u]$.

::: proposition prop:nsol-dim-three (Le algebre di Lie di dimensione tre) {lean="none: a classification up to isomorphism; Mathlib has no classification of Lie algebras of dimension three"}
Sia $L$ un'algebra di Lie di dimensione $3$ su $\mathbb{C}$. Allora $L$ è isomorfa a esattamente una delle algebre seguenti, ciascuna con una base $x, y, z$.

1. $\dim [L, L] = 0$: l'algebra abeliana.
2. $\dim [L, L] = 1$ e $[L, L] \subseteq Z(L)$: l'algebra di Heisenberg, con $[x, y] = z$.
3. $\dim [L, L] = 1$ e $[L, L] \not\subseteq Z(L)$: l'algebra con $[x, y] = y$, più la retta centrale $\mathbb{C}z$.
4. $\dim [L, L] = 2$: o l'algebra $L_\mu$ con $[x, y] = y$ e $[x, z] = \mu z$, per un certo $\mu \ne 0$, oppure l'algebra con $[x, y] = y$ e $[x, z] = y + z$. Qui $L_\mu$ è isomorfa a $L_\nu$ esattamente quando $\nu = \mu$ oppure $\nu = 1/\mu$.
5. $\dim [L, L] = 3$: l'algebra $\mathfrak{sl}_2$.
:::

::: figure fig:nsol-dim-three {fig=a9-nsol-dim-three width=0.95}
Le algebre di Lie di dimensione $3$ su $\mathbb{C}$ in cinque colonne, secondo la dimensione $0$, $1$, $2$ o $3$ di $[L, L]$, con la colonna della dimensione $1$ suddivisa in due. Ogni casella dà i commutatori non nulli di una base $x, y, z$. La colonna della dimensione $2$ contiene la famiglia $L_\mu$, un'algebra per ogni coppia $\{\mu, 1/\mu\}$, e l'algebra con un blocco di Jordan.
:::

::: proof
Ogni algebra esiste. Il Capitolo 1 dà l'algebra abeliana, $\mathfrak{sl}_2$ e l'algebra di Heisenberg $\mathfrak{n}_3$. L'algebra del punto 3 è il sottospazio generato da $E_{11}, E_{12}, E_{33}$ in $\mathfrak{gl}_3$. Per il punto 4, sia $\varphi$ una matrice invertibile $2 \times 2$ e in $\mathfrak{gl}_3$ sia $x$ la matrice a blocchi con $\varphi$ in alto a sinistra e $0$ altrove. Allora $[x, E_{13}]$ e $[x, E_{23}]$ sono le colonne $\varphi e_1$ e $\varphi e_2$ poste nella colonna $3$. Con $\varphi = \operatorname{diag}(1, \mu)$ si ottiene $L_\mu$, e con $\varphi = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ l'ultima algebra. Ciascuna è una sottoalgebra di $\mathfrak{gl}_3$, quindi l'identità di Jacobi vale. Un isomorfismo manda $[L, L]$ su $[L, L]$ e $Z(L)$ su $Z(L)$, quindi le algebre in punti diversi non sono isomorfe.

Punti 2 e 3. Sia $[L, L] = \mathbb{C}z$. Se $z$ è centrale, estendiamolo a una base $x, y, z$. Allora $[x, y] = cz$ con $c \ne 0$, altrimenti tutti i commutatori si annullano. Sostituendo $z$ con $cz$ si ottiene l'algebra di Heisenberg. Se $[L, L] = \mathbb{C}y$ con $y$ non centrale, scegliamo $x$ tale che $[x, y] \ne 0$. Allora $[x, y] = ay$ con $a \ne 0$, e sostituiamo $x$ con $x/a$, così che $[x, y] = y$. Estendiamo a una base $x, y, w$, con $[x, w] = by$ e $[y, w] = cy$. Allora $z = w + cx - by$ soddisfa $[x, z] = by - by = 0$ e $[y, z] = cy + c[y, x] = cy - cy = 0$. Quindi $z$ è centrale.

Punto 4. Sia $D = [L, L]$ di dimensione $2$. Entrambe le algebre di Lie di dimensione $2$ sono risolubili, e $L/D$ è abeliana, quindi $L$ è risolubile per la @prop:nsol-solvable-closed. Per il @cor:nsol-derived-nilpotent, $D$ è nilpotente. L'algebra con $[x, y] = y$ non è nilpotente, poiché la sua serie centrale discendente resta ferma a $\mathbb{C}y$. Quindi $D$ è abeliana. Scegliamo $x \notin D$. Allora $L = \mathbb{C}x + D$, e $[L, L]$ è generato da $[x, D]$ e $[D, D] = 0$. Quindi $\varphi = \operatorname{ad} x|_D$ manda $D$ su tutto $D$ ed è invertibile. Un'altra scelta $x' = sx + d$ con $s \ne 0$ e $d \in D$ dà $\operatorname{ad} x'|_D = s\varphi$, poiché $D$ è abeliana. Per la forma di Jordan (*Algebra lineare avanzata*, Capitolo 6), un'opportuna base $y, z$ di $D$ dà a $\varphi$ la matrice $\operatorname{diag}(\alpha, \beta)$ oppure un singolo blocco di Jordan con autovalore $\alpha$, con $\alpha \ne 0$. Sostituendo $x$ con $x/\alpha$ si ottiene $L_\mu$ con $\mu = \beta/\alpha$. Nel caso di Jordan, sostituendo $x$ con $x/\alpha$ e $z$ con $\alpha z$ si ottiene l'ultima algebra. Ora sia $\theta \colon L_\mu \to L_\nu$ un isomorfismo. Manda $D$ su $D$ e $x$ in un elemento $sx + d$, quindi $s\varphi_\nu$ e $\varphi_\mu$ sono simili. I loro autovalori coincidono: $\{s, s\nu\} = \{1, \mu\}$. Quindi $s = 1$ e $\nu = \mu$, oppure $s = \mu$ e $\nu = 1/\mu$. Viceversa, in $L_\mu$ la base $x/\mu, z, y$ ha i commutatori di $L_{1/\mu}$. Il blocco di Jordan resta un blocco di Jordan per similitudine e moltiplicazione per uno scalare, quindi l'ultima algebra non è nessuna $L_\mu$.

Punto 5. Sia $[L, L] = L$. Allora $L^1 = L$, quindi $L$ non è nilpotente, e per il @thm:nsol-engel qualche $x \in L$ ha $\operatorname{ad} x$ non nilpotente. Ogni $\operatorname{ad} u$ ha traccia $0$, poiché $\operatorname{ad}[a, b] = [\operatorname{ad} a, \operatorname{ad} b]$ ha traccia $0$ e i commutatori generano $L$. Inoltre $\operatorname{ad} x(x) = 0$, quindi gli autovalori di $\operatorname{ad} x$ sono $0, \alpha, \beta$ con $\alpha + \beta = 0$. Se $\alpha = 0$, tutti gli autovalori sono $0$ e $\operatorname{ad} x$ è nilpotente per il teorema di Cayley-Hamilton. Quindi $\alpha \ne 0$, e i tre autovalori $0, \alpha, -\alpha$ sono distinti. Prendiamo autovettori $x, y, z$, con $[x, y] = \alpha y$ e $[x, z] = -\alpha z$. Per l'identità di Jacobi

$$
[x, [y, z]] = [[x, y], z] + [y, [x, z]] = \alpha[y, z] - \alpha[y, z] = 0,
$$

quindi $[y, z] \in \mathbb{C}x$, il nucleo di $\operatorname{ad} x$. Scriviamo $[y, z] = cx$. Qui $c \ne 0$, altrimenti $[L, L]$ starebbe nel sottospazio generato da $y$ e $z$. Poniamo $h = 2x/\alpha$, $e = y$ e $f = 2z/(c\alpha)$. Allora $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = 2cx/(c\alpha) = h$, i commutatori di $\mathfrak{sl}_2$.
:::

Quindi $\mathfrak{sl}_2$ è l'unica algebra di Lie di dimensione $3$ su $\mathbb{C}$ che non è risolubile.

::: example ex:nsol-dim-three-examples (Trovare un'algebra nell'elenco)
L'algebra $\mathfrak{b}_2$ ha $[\mathfrak{b}_2, \mathfrak{b}_2] = \mathbb{C}E_{12}$, e $E_{12}$ non è centrale. Quindi rientra nel punto 3. La dimostrazione del punto 3 inizia con $x = E_{11}$ e $y = E_{12}$. Allora $w = E_{22}$ soddisfa $[x, w] = 0$ e $[y, w] = E_{12}$, quindi $b = 0$ e $c = 1$, e l'elemento centrale è $z = E_{22} + E_{11}$.
:::

::: check chk:nsol-low-dimension
1. In quale punto della @prop:nsol-dim-three si trova $L_1$? Com'è $\operatorname{ad} x$ su $D$ in quel caso?
2. Trova $Z(L)$ per l'algebra $L_\mu$.
3. Quali algebre dell'elenco sono nilpotenti?
:::
