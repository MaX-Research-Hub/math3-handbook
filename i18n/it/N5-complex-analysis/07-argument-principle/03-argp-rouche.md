---
title: Il teorema di Rouché
source: content/N5-complex-analysis/07-argument-principle/03-argp-rouche.md
source_hash: "1ca0fb97"
translator: agent
reviewed_by: ""
---

Per contare gli zeri di $f$ all'interno di una curva, possiamo confrontare $f$ con una funzione più semplice $g$ i cui zeri conosciamo. Se le due funzioni sono vicine sulla curva, rispetto alla grandezza di $f$, allora hanno lo stesso numero di zeri all'interno.

## Il teorema

::: theorem thm:argp-rouche (Teorema di Rouché) {lean="none: rests on thm:argp-argument-principle"}
Sia $U$ un insieme aperto e siano $f$ e $g$ olomorfe su $U$. Sia $\Gamma$ un ciclo in $U$ tale che $n(\Gamma, w) = 0$ per ogni $w \notin U$. Se
$$ |f(z) - g(z)| < |f(z)| \qquad \text{per ogni } z \in \Gamma^* , $$ {#eq:argp-rouche}
allora $\sum_a n(\Gamma, a) \, m_a(f) = \sum_a n(\Gamma, a) \, m_a(g)$, dove $m_a(f)$ e $m_a(g)$ sono gli ordini degli zeri di $f$ e $g$ in $a$. In particolare, se $\gamma$ gira una volta attorno a una regione limitata $D$ con $\bar D \subseteq U$, allora $f$ e $g$ hanno lo stesso numero di zeri in $D$.
:::

::: proof
Per l'@eq:argp-rouche, $f(z) \ne 0$ e $g(z) \ne 0$ su $\Gamma^*$. L'insieme $V$ dei punti di $U$ dove $f \ne 0$ e $g \ne 0$ contiene $\Gamma^*$, e su $V$ il quoziente $h = g/f$ è olomorfa. Dividendo l'@eq:argp-rouche per $|f(z)|$ si ottiene $|1 - h(z)| < 1$ su $\Gamma^*$. Quindi ogni curva chiusa di $h \circ \Gamma$ sta nel disco $D(1, 1)$. L'insieme $\mathbb{C} \setminus D(1, 1)$ è connesso, non limitato e contiene $0$, dunque sta tutto nella componente non limitata del complementare dell'immagine, e $n(h \circ \Gamma, 0) = 0$ per il @thm:cint-index-integer. Per l'@eq:argp-substitution e l'@eq:argp-log-rules,
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{g'}{g} \, dz - \frac{1}{2\pi i} \oint_\Gamma \frac{f'}{f} \, dz = \frac{1}{2\pi i} \oint_\Gamma \frac{h'}{h} \, dz = n(h \circ \Gamma, 0) = 0 . $$
Sia $U_0$ l'unione delle componenti di $U$ che incontrano $\Gamma^*$. È aperto, e né $f$ né $g$ è identicamente nulla su una componente di $U_0$. Se $W$ è un'altra componente di $U$, la sua chiusura è connessa e non incontra $\Gamma^*$, e i suoi punti del bordo stanno fuori da $U$. Quindi l'indice è costante su $\bar W$ e vale $0$ nei punti del bordo, e $n(\Gamma, w) = 0$ per ogni $w \notin U_0$. Per il @thm:argp-argument-principle applicato a $U_0$, entrambi gli integrali danno le somme nell'enunciato.
:::

Chiamiamo il @thm:argp-rouche **teorema di Rouché**. Spesso si enuncia nella forma $g = f + h$: se $|h| < |f|$ sulla curva, allora $f + h$ ha tanti zeri quanti $f$ all'interno. La funzione $h$ è una perturbazione troppo piccola per cambiare il conteggio.

Pensa a una passeggiata intorno a un palo in $0$. Un uomo cammina lungo $f(\gamma)$ e il suo cane lungo $g(\gamma)$ al guinzaglio, che è sempre più corto della distanza dall'uomo al palo. Allora il cane gira intorno al palo tante volte quante l'uomo. La @fig:argp-rouche mostra una passeggiata di questo tipo.

::: figure fig:argp-rouche {fig=n5-argp-rouche width=0.5}
Le immagini della circonferenza unitaria mediante $f(z) = z^3 - 3z/10$ (l'uomo) e $g(z) = f(z) + 7/20 + z/4$ (il cane), con il guinzaglio da $f(z)$ a $g(z)$ disegnato in $40$ punti. Sulla circonferenza $|f| \ge 7/10$ e il guinzaglio è lungo al massimo $3/5$, quindi non passa mai per $0$. Entrambe le curve girano tre volte attorno a $0$.
:::

## Ancora il teorema fondamentale dell'algebra

Sia $p(z) = z^n + c_{n-1} z^{n-1} + \dots + c_0$ con $n \ge 1$. Prendi $f(z) = z^n$ e $R > \max(1, |c_0| + \dots + |c_{n-1}|)$. Su $|z| = R$,
$$ |p(z) - z^n| \le \sum_{k < n} |c_k| R^k \le R^{n-1} \sum_{k < n} |c_k| < R^n = |z^n| . $$
Per il teorema di Rouché, $p$ ha $n$ zeri in $D(0, R)$, come $z^n$. Questa è una seconda dimostrazione del teorema fondamentale dell'algebra (@thm:cif-fta), che in più conta gli zeri e ne maggiora il modulo.

Lo stesso confronto dà gli zeri di un polinomio in dischi e in corone circolari. Su una circonferenza, scegli il termine del polinomio che vi è più grande e confronta il polinomio con quel termine.

::: example ex:argp-quintic (Zeri in una corona circolare)
Sia $p(z) = z^5 + 3z + 1$. Su $|z| = 1$, confronta $p$ con $f(z) = 3z$. Allora $|p - f| = |z^5 + 1| \le 2 < 3 = |f|$, quindi $p$ ha uno zero nel disco unitario, come $3z$. Su $|z| = 2$, confronta con $z^5$: $|3z + 1| \le 7 < 32$, quindi $p$ ha cinque zeri in $D(0, 2)$. Nessuno zero sta sulla circonferenza $|z| = 1$. Quindi quattro zeri stanno nella corona circolare $1 < |z| < 2$. La @fig:argp-annulus li mostra.
:::

::: figure fig:argp-annulus {fig=n5-argp-annulus width=0.45}
Gli zeri di $z^5 + 3z + 1$ e le circonferenze $|z| = 1$ e $|z| = 2$ del conteggio di Rouché. Uno zero, vicino a $-0.33$, sta nel disco unitario, e quattro stanno nella corona circolare colorata, con moduli $1.26$ e $1.37$.
:::

## Gli zeri dipendono continuamente dai coefficienti

::: corollary cor:argp-roots-continuous (Gli zeri si muovono in modo continuo) {lean="none: rests on thm:argp-rouche"}
Sia $p$ un polinomio di grado $n$ con uno zero di ordine $m$ in $a$, e sia $\varepsilon > 0$ minore della distanza da $a$ agli altri zeri di $p$. Allora esiste $\eta > 0$ tale che ogni polinomio $q$ di grado al più $n$ i cui coefficienti differiscono da quelli di $p$ di meno di $\eta$ ha esattamente $m$ zeri in $D(a, \varepsilon)$.
:::

::: proof
La circonferenza $C(a, \varepsilon)$ non contiene alcuno zero di $p$, quindi $\delta = \min_{|z - a| = \varepsilon} |p(z)| > 0$. Sia $\rho = |a| + \varepsilon$. Se ogni coefficiente di $q - p$ ha modulo minore di $\eta$, allora sulla circonferenza $|q(z) - p(z)| < \eta (1 + \rho + \dots + \rho^n)$. Scegli $\eta$ in modo che $\eta (1 + \rho + \dots + \rho^n) \le \delta$. Allora $|q - p| < |p|$ sulla circonferenza, e $q$ ha $m$ zeri in $D(a, \varepsilon)$ per il @thm:argp-rouche.
:::

Uno zero doppio può spezzarsi in due zeri semplici con una piccola perturbazione, come mostra $z^2 - \eta$, ma i due restano vicini al vecchio zero. Si muovono in modo continuo, ma non liscio: per $\eta$ piccolo $\pm \sqrt{\eta}$ si sposta molto più di $\eta$.

::: check chk:argp-rouche
1. Dimostra che $z^4 + 6z + 3$ ha uno zero nel disco unitario e quattro in $D(0, 2)$.
2. Quanti zeri ha $z^6 - 5z^4 + z - 1$ nel disco unitario?
3. Sulla circonferenza unitaria, vale l'@eq:argp-rouche per $f(z) = z$ e $g(z) = 2z$? Vale con i ruoli di $f$ e $g$ scambiati?
:::
