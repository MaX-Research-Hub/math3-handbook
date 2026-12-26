---
title: Caratteri
source: content/N7-functional-analysis/11-banach-algebras/03-gelf-characters.md
source_hash: "6b742842"
translator: agent
reviewed_by: ""
---

La valutazione $f \mapsto f(s)$ in un punto $s$ di $K$ è un'applicazione lineare su $C(K)$ che rispetta i prodotti. L'idea di Gelfand è trovare applicazioni di questo tipo su ogni algebra di Banach commutativa e di trattarle come i punti di uno spazio. In questa sezione $A$ è un'algebra di Banach commutativa con unità.

::: definition def:gelf-character (Carattere)
Un **carattere** di $A$ è un'applicazione lineare $\varphi \colon A \to \mathbb{C}$, non identicamente $0$, tale che $\varphi(a b) = \varphi(a) \varphi(b)$ per ogni $a, b \in A$.
:::

::: lean def:gelf-character
:::

Su $\ell^1(\mathbb{Z})$ l'applicazione $\varphi(x) = \sum_n x_n$ è un carattere, poiché la somma della convoluzione @eq:gelf-convolution è il prodotto delle somme. In termini di $W$, questa è la valutazione in $t = 0$. Il risultato successivo mostra che i caratteri sono limitati, senza ipotesi di continuità.

::: lemma lem:gelf-character-norm (I caratteri hanno norma 1)
Sia $\varphi$ un carattere di $A$. Allora $\varphi(1) = 1$, $\varphi(a) \in \sigma(a)$ per ogni $a \in A$, e $\varphi$ è limitata con $\lVert \varphi \rVert = 1$.
:::

::: proof
Prendi $a$ con $\varphi(a) \ne 0$. Da $\varphi(a) = \varphi(a 1) = \varphi(a) \varphi(1)$ ottieni $\varphi(1) = 1$. Se $b$ è invertibile, allora $1 = \varphi(b) \varphi(b^{-1})$, quindi $\varphi(b) \ne 0$. Inoltre $\varphi(\varphi(a) - a) = \varphi(a) - \varphi(a) = 0$, quindi $\varphi(a) - a$ non è invertibile e $\varphi(a) \in \sigma(a)$. Per la @prop:gelf-spectrum, $|\varphi(a)| \le \lVert a \rVert$. Dunque $\lVert \varphi \rVert \le 1$, e $\varphi(1) = 1 = \lVert 1 \rVert$ dà l'uguaglianza.
:::

::: lean lem:gelf-character-norm
:::

## Ideali

Un ideale di $A$ è un sottospazio lineare $J$ tale che $a j \in J$ per ogni $a \in A$ e $j \in J$. È proprio se $J \ne A$. Un ideale massimale è un ideale proprio che non è contenuto in nessun ideale proprio più grande. Un ideale proprio non contiene elementi invertibili $u$, altrimenti $a = (a u^{-1}) u \in J$ per ogni $a$. Quindi un ideale proprio non interseca la palla aperta di raggio $1$ centrata in $1$, per la parte 1 della @prop:gelf-units-open. La sua chiusura è di nuovo un ideale, ed è proprio, poiché non contiene $1$. Quindi ogni ideale massimale è chiuso.

Per un carattere $\varphi$, il nucleo $\ker \varphi$ è un ideale. È proprio, poiché $\varphi(1) = 1$. Per $C(K)$ e la valutazione in $s$, il nucleo è l'ideale delle funzioni che si annullano in $s$.

::: proposition prop:gelf-maximal (Caratteri e ideali massimali)
1. L'applicazione $\varphi \mapsto \ker \varphi$ è una biiezione dai caratteri di $A$ agli ideali massimali di $A$.
2. Ogni ideale proprio di $A$ è contenuto in un ideale massimale. Quindi $a \in A$ è invertibile esattamente quando $\varphi(a) \ne 0$ per ogni carattere $\varphi$.
:::

::: proof
Per la parte 1, sia $\varphi$ un carattere. Ogni $a$ si scrive come $a = (a - \varphi(a) 1) + \varphi(a) 1$ con $a - \varphi(a) 1 \in \ker \varphi$. Quindi $A = \ker \varphi + \mathbb{C} 1$. Un ideale $J$ che contiene $\ker \varphi$ e un elemento $b$ con $\varphi(b) \ne 0$ contiene anche $1 = (b - (b - \varphi(b) 1)) / \varphi(b)$. Quindi $J = A$, e $\ker \varphi$ è massimale. Se $\ker \varphi = \ker \psi$, allora $a - \varphi(a) 1 \in \ker \psi$, quindi $\psi(a) = \varphi(a)$. L'applicazione è iniettiva.

Sia $J$ un ideale massimale. È chiuso, quindi il quoziente $A / J$ è uno spazio di Banach con la norma quoziente, per il @thm:bsp-quotient-banach. Il prodotto $(a + J)(b + J) = a b + J$ è ben definito, poiché $J$ è un ideale. Per $j, k \in J$, $(a + j)(b + k) \in a b + J$, quindi $\lVert a b + J \rVert \le \lVert a + j \rVert \lVert b + k \rVert$. Passa all'estremo inferiore su $j$ e $k$: la norma quoziente soddisfa la disuguaglianza della @def:gelf-banach-algebra. Inoltre $\lVert 1 + J \rVert \le \lVert 1 \rVert = 1$, e $1 + J \ne 0$ soddisfa $\lVert 1 + J \rVert \le \lVert 1 + J \rVert^2$. Quindi $\lVert 1 + J \rVert = 1$, e $A / J$ è un'algebra di Banach commutativa con unità.

Sia $a \notin J$. L'insieme $J + a A$ è un ideale più grande di $J$, quindi è $A$, e $1 = j + a b$ per qualche $j \in J$ e $b \in A$. Allora $(a + J)(b + J) = 1 + J$. Quindi ogni elemento non nullo di $A / J$ è invertibile, e il @thm:gelf-mazur dà $A / J = \{ z (1 + J) \}$. Sia $\varphi(a)$ il numero tale che $a + J = \varphi(a) (1 + J)$. Allora $\varphi$ è lineare e moltiplicativa, $\varphi(1) = 1$, e $\ker \varphi = J$.

Per la parte 2, sia $J_0$ un ideale proprio. Gli ideali propri che contengono $J_0$, ordinati per inclusione, hanno la proprietà che ogni catena ha un maggiorante, la loro unione. L'unione è un ideale proprio, poiché non contiene $1$. Il lemma di Zorn dà un elemento massimale, che è un ideale massimale. Se $a$ non è invertibile, allora $a A$ è un ideale che non contiene $1$. È contenuto in un ideale massimale $\ker \varphi$, quindi $\varphi(a) = 0$. Viceversa, se $a$ è invertibile, allora $\varphi(a) \ne 0$ per la dimostrazione del @lem:gelf-character-norm.
:::

::: lean prop:gelf-maximal
:::

## Lo spazio dei caratteri

::: definition def:gelf-character-space (Spazio dei caratteri)
Lo **spazio dei caratteri** $\Delta(A)$ di $A$ è l'insieme dei caratteri di $A$, con la topologia debole\* di $A^*$ (@def:wtop-weak-star). Per la @prop:gelf-maximal è in biiezione con l'insieme degli ideali massimali, e si chiama anche **spazio degli ideali massimali** di $A$.
:::

::: lean def:gelf-character-space
:::

Una rete $(\varphi_\alpha)$ di caratteri converge a $\varphi$ in $\Delta(A)$ esattamente quando $\varphi_\alpha(a) \to \varphi(a)$ per ogni $a \in A$. Questo dà all'insieme dei caratteri di un'algebra di Banach commutativa la topologia debole\*, e il teorema di Banach-Alaoglu lo rende uno spazio compatto.

::: theorem thm:gelf-compact-space (Lo spazio dei caratteri è compatto)
Lo spazio dei caratteri $\Delta(A)$ è uno spazio compatto di Hausdorff e non vuoto.
:::

::: proof
Per il @lem:gelf-character-norm, $\Delta(A)$ è contenuto nella palla unitaria chiusa di $A^*$. Questa palla è compatta nella topologia debole\* per il @thm:wtop-alaoglu, la cui dimostrazione per scalari complessi usa dischi al posto degli intervalli. Sia $\psi$ un elemento della chiusura debole\* di $\Delta(A)$. Fissati $a, b$, le applicazioni $\varphi \mapsto \varphi(a b) - \varphi(a) \varphi(b)$ e $\varphi \mapsto \varphi(1)$ sono debolmente\* continue su $A^*$. Assumono i valori $0$ e $1$ su $\Delta(A)$, quindi assumono gli stessi valori in $\psi$. Dunque $\psi$ è moltiplicativa e $\psi(1) = 1$, quindi $\psi \in \Delta(A)$. Quindi $\Delta(A)$ è un sottoinsieme chiuso di uno spazio compatto, quindi è compatto. La topologia debole\* è di Hausdorff (Sezione 7.4). L'ideale $\{0\}$ è proprio, quindi per la @prop:gelf-maximal è contenuto in un ideale massimale, e quindi esiste un carattere.
:::

::: lean thm:gelf-compact-space
:::

## I caratteri di C(K)

Per $s \in K$, sia $\delta_s(f) = f(s)$ su $C(K)$. Ogni $\delta_s$ è un carattere. Non ce ne sono altri.

::: proposition prop:gelf-ck-characters (I caratteri di $C(K)$)
Sia $K$ uno spazio compatto di Hausdorff. I caratteri di $C(K)$ sono le valutazioni $\delta_s$, $s \in K$, e $s \mapsto \delta_s$ è un omeomorfismo di $K$ su $\Delta(C(K))$.
:::

::: proof
Sia $\varphi$ un carattere, e $J = \ker \varphi$. Supponi che per ogni $s \in K$ esista qualche $f_s \in J$ con $f_s(s) \ne 0$. Gli insiemi aperti $\{ f_s \ne 0 \}$ ricoprono $K$, quindi lo ricopre un numero finito di questi, per $s_1, \dots, s_m$. La funzione $g = \sum_i \overline{f_{s_i}} \, f_{s_i} = \sum_i |f_{s_i}|^2$ appartiene a $J$ ed è positiva su $K$. Quindi $g$ è invertibile in $C(K)$, e questo è impossibile in un ideale proprio. Dunque esiste $s$ tale che $f(s) = 0$ per ogni $f \in J$, quindi $J \subseteq \ker \delta_s$. I due ideali sono massimali, quindi $J = \ker \delta_s$ e $\varphi = \delta_s$ per la @prop:gelf-maximal. L'applicazione $s \mapsto \delta_s$ è un omeomorfismo sulla sua immagine per la @prop:wtop-dirac, e la sua immagine è tutto $\Delta(C(K))$.
:::

::: lean prop:gelf-ck-characters
:::

Quindi lo spazio $K$ si può leggere dall'algebra $C(K)$. La @fig:gelf-characters mostra la copia di $K = [0, 1]$ nel duale. Ogni funzionale $\varphi$ è rappresentato dal punto $(\varphi(u_1), \varphi(u_2))$, con $u_1(s) = s$ e $u_2(s) = s^2$.

::: figure fig:gelf-characters {fig=n7-gelf-characters width=0.95}
A sinistra: le funzioni $u_1(s) = s$ e $u_2(s) = s^2$ su $K = [0, 1]$, con un punto $s$. A destra: i funzionali su $C[0, 1]$ disegnati secondo i loro valori in $u_1$ e $u_2$. I caratteri $\delta_s$ danno l'arco $(s, s^2)$, una copia di $K$. Il funzionale $u \mapsto \int_0^1 u \, ds$ ha norma $1$ e dà il punto $(\frac12, \frac13)$ fuori dall'arco. Non è un carattere.
:::

L'integrale non è moltiplicativo, poiché $\int_0^1 s^2 \, ds = \frac13$ e $\big( \int_0^1 s \, ds \big)^2 = \frac14$. Nella figura, la condizione moltiplicativa $\varphi(u_2) = \varphi(u_1)^2$ è la parabola stessa.

::: check chk:gelf-characters
1. Dimostra che il nucleo di un carattere è chiuso, senza usare il @lem:gelf-character-norm.
2. Trova l'ideale massimale di $C[0, 1]$ che contiene $f(s) = s - \frac12$.
3. L'ideale delle funzioni $f \in C[0, 1]$ che si annullano su $[0, \frac12]$ è massimale?
:::
