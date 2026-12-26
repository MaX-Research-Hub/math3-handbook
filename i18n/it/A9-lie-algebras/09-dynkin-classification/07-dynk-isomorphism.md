---
title: Dai sistemi di radici alle algebre di Lie
source: content/A9-lie-algebras/09-dynkin-classification/07-dynk-isomorphism.md
source_hash: "0236f966"
translator: agent
reviewed_by: ""
---

Ogni algebra di Lie semisemplice dà un sistema di radici. Possiamo tornare indietro? Cerchiamo prima relazioni nell'algebra che usano solo la matrice di Cartan.

## Generatori di un'algebra semisemplice

Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ con una sottoalgebra torale massimale $H$, il sistema di radici $\Phi$ e una base $\alpha_1, \dots, \alpha_n$ di $\Phi$. Per ogni $i$ prendiamo la copia di $\mathfrak{sl}_2$ della radice $\alpha_i$ (@thm:rtsp-sl2-of-root):
$$ e_i \in L_{\alpha_i}, \qquad f_i \in L_{-\alpha_i}, \qquad h_i = h_{\alpha_i} = [e_i, f_i] . $$
Per il Capitolo 6, $\beta(h_i) = \langle\beta, \alpha_i\rangle$ per ogni radice $\beta$. Quindi $h_i$ agisce su $L_{\alpha_j}$ come il numero $\langle\alpha_j, \alpha_i\rangle = c_{ji}$. Attenzione all'ordine degli indici: l'indice di $h$ è il secondo.

::: definition def:dynk-serre-relations (Relazioni di Serre)
Sia $C = (c_{ij})$ la matrice di Cartan di una base con $n$ elementi. Le **relazioni di Serre** di $C$ sono le seguenti relazioni per $3n$ elementi $e_i, f_i, h_i$, per tutti $i$ e $j$ da $1$ a $n$.

- (S1) $[h_i, h_j] = 0$.
- (S2) $[e_i, f_i] = h_i$, e $[e_i, f_j] = 0$ per $i \neq j$.
- (S3) $[h_i, e_j] = c_{ji}e_j$ e $[h_i, f_j] = -c_{ji}f_j$.
- (S4) $(\operatorname{ad} e_i)^{1 - c_{ji}}(e_j) = 0$ e $(\operatorname{ad} f_i)^{1 - c_{ji}}(f_j) = 0$ per $i \neq j$.

Scriviamo $L(C)$ per l'algebra di Lie su $\mathbb{C}$ con i generatori $e_i, f_i, h_i$ e queste relazioni (@def:pbw-relations).
:::

::: lean def:dynk-serre-relations
:::

Qui $c_{ji} = \langle\alpha_j, \alpha_i\rangle \leq 0$ per $i \neq j$, quindi l'esponente $1 - c_{ji}$ è $1$, $2$, $3$ o $4$. Per $c_{ji} = 0$ la relazione (S4) dice $[e_i, e_j] = 0$. In generale dice che la stringa di $\alpha_j$ lungo $\alpha_i$ termina in $\alpha_j - c_{ji}\alpha_i$.

::: proposition prop:dynk-serre-hold (Le relazioni valgono in $L$) {lean="none: needs the standard generators of a semisimple Lie algebra; Mathlib has the relations only in its own construction"}
Gli elementi $e_i, f_i, h_i$ di $L$ soddisfano le relazioni di Serre della matrice di Cartan di $\Phi$, e generano l'algebra di Lie $L$.
:::

::: proof
(S1) vale perché $H$ è abeliana, e (S3) perché $e_j \in L_{\alpha_j}$, $f_j \in L_{-\alpha_j}$ e $\alpha_j(h_i) = c_{ji}$. La prima parte di (S2) è la scelta di $f_i$. Per $i \neq j$ si ha $[e_i, f_j] \in L_{\alpha_i - \alpha_j}$. Per (B2), $\alpha_i - \alpha_j$ non è una radice, e non è $0$. Quindi la parentesi è $0$.

Per (S4) consideriamo la stringa di $\alpha_j$ lungo $\alpha_i$. Poiché $\alpha_j - \alpha_i$ non è una radice, $r = 0$, e $q = -\langle\alpha_j, \alpha_i\rangle = -c_{ji}$ per la @prop:rsys-strings. Quindi $\alpha_j + (1 - c_{ji})\alpha_i$ non è una radice. Non è nemmeno $0$, quindi il suo spazio della radice è $0$, e questo spazio contiene $(\operatorname{ad} e_i)^{1 - c_{ji}}(e_j)$. Per i $f_i$ sostituiamo ogni radice con la sua opposta.

*Questi elementi generano $L$.* Sia $K$ la sottoalgebra generata da essi. L'elemento $h_\alpha$ è un multiplo di $t_\alpha$, e gli $\alpha_i$ formano una base di $H^*$. Quindi gli $h_i$ formano una base di $H$, e $H \subseteq K$. Mostriamo $L_\beta \subseteq K$ per ogni radice positiva $\beta$ per induzione sull'altezza. Per una radice semplice $L_{\alpha_i} = \mathbb{C}e_i$. Se $\beta$ non è semplice, allora $\beta = \beta' + \alpha_i$ con una radice positiva $\beta'$ per la @prop:rsys-add-simple. Per il punto 3 della @prop:rtsp-string, $L_\beta = [L_{\alpha_i}, L_{\beta'}] \subseteq K$. Lo stesso ragionamento con i $f_i$ dà $L_{-\beta} \subseteq K$. Quindi $K = L$.
:::

::: example ex:dynk-serre-sp4 (L'ordine degli indici in $\mathfrak{sp}_4$)
In $\mathfrak{sp}_4$ prendiamo la base $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = 2\varepsilon_2$ di $C_2$. Con $1' = 3$ e $2' = 4$ come nel Capitolo 6, scegliamo
$$ e_1 = E_{12} - E_{43}, \quad e_2 = E_{24}, \quad f_1 = E_{21} - E_{34}, \quad f_2 = E_{42} . $$
Allora $h_1 = E_{11} - E_{22} - E_{33} + E_{44}$ e $h_2 = E_{22} - E_{44}$. Calcoliamo $[h_1, e_2] = -2e_2$ e $[h_2, e_1] = -e_1$. La matrice di Cartan ha $c_{12} = \langle\alpha_1, \alpha_2\rangle = -1$ e $c_{21} = \langle\alpha_2, \alpha_1\rangle = -2$. Quindi $h_1$ agisce su $e_2$ tramite $c_{21}$, non tramite $c_{12}$.

Lo stesso ordine compare in (S4). Abbiamo $[e_1, e_2] = E_{14} + E_{23}$ e $[e_1, [e_1, e_2]] = 2E_{13}$, che non è $0$. La terza parentesi con $e_1$ è $0$. Quindi l'esponente per $i = 1$, $j = 2$ è $3 = 1 - c_{21}$. Per $\mathfrak{sl}_3$ entrambi gli elementi sono $-1$, e un ordine sbagliato non sarebbe visibile.
:::

## Il teorema di Serre

Per la @prop:pbw-free-universal esiste un omomorfismo dall'algebra di Lie libera su $3n$ generatori a $L$ che manda i generatori negli elementi $e_i, f_i, h_i$ di $L$. Questi soddisfano le relazioni e generano $L$, quindi si ottiene un omomorfismo suriettivo $L(C) \to L$. È un isomorfismo? L'algebra $L(C)$ è un quoziente di un'algebra di Lie libera, e potrebbe essere più grande di $L$. Potrebbe perfino avere dimensione infinita. Il teorema seguente dice che ciò non accade, e non ha affatto bisogno dell'algebra $L$. È il **teorema di Serre sui generatori e le relazioni**, e lo enunciamo senza dimostrazione.

::: theorem thm:dynk-serre (Teorema di Serre, senza dimostrazione) {lean="none: Mathlib does not prove Serre's theorem, and the book gives no proof"}
Sia $\Phi$ un sistema di radici con una base $\alpha_1, \dots, \alpha_n$ e la matrice di Cartan $C$. Allora $L(C)$ è un'algebra di Lie semisemplice di dimensione finita. Gli elementi $h_1, \dots, h_n$ formano una base di una sottoalgebra torale massimale $H$ di $L(C)$. Sia $\alpha'_j \in H^*$ la funzione lineare con $\alpha'_j(h_i) = c_{ji}$. Allora $\alpha'_1, \dots, \alpha'_n$ è una base del sistema di radici di $L(C)$ rispetto a $H$, con matrice di Cartan $C$. Quindi questo sistema di radici è isomorfo a $\Phi$.
:::

Le dimostrazioni sono in [@serre1966, Capitolo VI, Appendice] e in [@humphreys1972, Sezione 18]. L'ultima frase segue dal @thm:dynk-cartan-determines. Il punto principale è che $L(C)$ non è né troppo grande né troppo piccola.

Per $C = (2)$ le relazioni sono quelle di $\mathfrak{sl}_2$, e il teorema è la @prop:pbw-sl2-presentation. Per gli altri tipi classici conosciamo un'algebra $L$ con il sistema di radici $\Phi$, e la novità è che le relazioni bastano a definirla. Per $E_6$, $E_7$, $E_8$, $F_4$ e $G_2$ la novità è che esiste un'algebra. Per $E_8$ l'algebra ha $24$ generatori, e nessuno deve scrivere le sue matrici $248 \times 248$.

Il teorema non vale per matrici che non sono di tipo finito. Per la matrice con righe $(2, -2)$ e $(-2, 2)$ le relazioni hanno senso, ma l'algebra ha dimensione infinita.

## Sistemi di radici isomorfi danno algebre isomorfe

::: theorem thm:dynk-isomorphism (Teorema di isomorfismo) {lean="none: Mathlib has no isomorphism theorem for semisimple Lie algebras"}
Siano $L$ e $L'$ algebre di Lie semisemplici su $\mathbb{C}$ con sottoalgebre torali massimali $H$ e $H'$ e sistemi di radici $\Phi$ e $\Phi'$. Sia $\varphi$ un isomorfismo da $\Phi$ a $\Phi'$. Allora esiste un isomorfismo $g \colon L \to L'$ di algebre di Lie con $g(H) = H'$ e $g(L_\beta) = L'_{\varphi(\beta)}$ per ogni $\beta \in \Phi$.
:::

Lo ricaviamo dal teorema di Serre.

::: proof
Sia $\alpha_1, \dots, \alpha_n$ una base di $\Phi$. Allora $\varphi(\alpha_1), \dots, \varphi(\alpha_n)$ è una base di $\Phi'$, ed entrambe hanno la stessa matrice di Cartan $C$, perché $\varphi$ conserva gli accoppiamenti. Scegliamo generatori $e_i, f_i, h_i$ di $L$ e $e'_i, f'_i, h'_i$ di $L'$ come sopra. Per la @prop:dynk-serre-hold e la @prop:pbw-free-universal esistono omomorfismi suriettivi $\pi \colon L(C) \to L$ e $\pi' \colon L(C) \to L'$ che mandano i generatori in questi elementi.

Per la decomposizione in spazi delle radici e il @thm:rtsp-dim-one, un'algebra semisemplice ha dimensione pari alla dimensione di una sottoalgebra torale massimale più il numero delle sue radici. Per $L$ e $L'$ questa è $n + |\Phi|$. Per il @thm:dynk-serre è anche $n + |\Phi|$ per $L(C)$. Quindi $\pi$ e $\pi'$ sono isomorfismi, e $g = \pi' \circ \pi^{-1}$ è un isomorfismo da $L$ a $L'$.

Si ha $g(h_i) = h'_i$, e questi elementi generano $H$ e $H'$. Quindi $g(H) = H'$. Per $x \in L_\beta$ si ha $[h_i, x] = \langle\beta, \alpha_i\rangle x$. Quindi $[h'_i, g(x)] = \langle\beta, \alpha_i\rangle g(x) = \langle\varphi(\beta), \varphi(\alpha_i)\rangle g(x)$ per tutti $i$. Dunque $g(x)$ sta nello spazio della radice di $\varphi(\beta)$. Entrambi gli spazi hanno dimensione $1$, quindi $g(L_\beta) = L'_{\varphi(\beta)}$.
:::

La dimostrazione usa solo la dimensione nel teorema di Serre. Altre dimostrazioni del teorema di isomorfismo non hanno bisogno delle relazioni [@humphreys1972, Sezione 14]. Esistono anche costruzioni dell'algebra dal sistema di radici che evitano l'algebra di Lie libera. Geck scrive matrici per $e_i$ e $f_i$ su uno spazio con una base di $n + |\Phi|$ elementi, e tutti i loro elementi sono interi $\geq 0$ [@geck2017].

::: check chk:dynk-isomorphism
1. Scrivi le relazioni (S4) per $G_2$ con $\alpha_1$ corta.
2. Sia $\Phi$ un sistema di radici. Dimostra che un'algebra di Lie semisemplice $L$ con il sistema di radici $\Phi$ ha un automorfismo che manda $L_\beta$ in $L_{-\beta}$ per ogni radice $\beta$.
3. Quale relazione di $\mathfrak{sp}_4$ non vale se si pone $1 - c_{ij}$ al posto di $1 - c_{ji}$ in (S4)?
:::
