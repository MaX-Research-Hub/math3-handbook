---
title: Proprietà dell'integrale
source: content/N1-calculus/10-riemann-integral/05-ri-properties.md
source_hash: "c961fa6f"
translator: agent
reviewed_by: ""
---

La definizione dà l'integrale di $x^2$ su $[0, 1]$, ma ogni nuova funzione richiederebbe un nuovo calcolo. Le regole di questa sezione costruiscono nuovi integrali a partire da quelli noti. Un lemma fa la maggior parte del lavoro: la differenza $M_k - m_k$ su un pezzo è la massima differenza fra due valori di $f$ sul pezzo.

::: lemma lem:ri-oscillation (La differenza su un pezzo)
Sia $f$ limitata su un intervallo $J$, con estremo superiore $M$ ed estremo inferiore $m$ su $J$. Allora
$$ M - m = \sup \{ |f(x) - f(y)| : x, y \in J \} . $$
:::

::: proof
Per $x, y \in J$, sia $f(x)$ sia $f(y)$ appartengono a $[m, M]$, quindi $|f(x) - f(y)| \le M - m$. Viceversa, sia $\eta > 0$. Per la @prop:reals-sup-approx esistono punti $x, y \in J$ con $f(x) > M - \eta/2$ e $f(y) < m + \eta/2$, quindi $|f(x) - f(y)| \ge f(x) - f(y) > M - m - \eta$. Quindi nessun numero minore di $M - m$ è un maggiorante, e $M - m$ è l'estremo superiore.
:::

::: lean lem:ri-oscillation
:::

Quindi se $|g(x) - g(y)| \le |f(x) - f(y)|$ per tutti gli $x, y$ di ogni pezzo, le differenze di $g$ sono al massimo quelle di $f$, e $U(g, P) - L(g, P) \le U(f, P) - L(f, P)$ per ogni partizione. Lo usiamo per $g = |f|$.

::: theorem thm:integral-properties (Proprietà dell'integrale)
Siano $f$ e $g$ integrabili su $[a, b]$ e sia $c$ un numero reale.

1. Linearità. Le funzioni $f + g$ e $cf$ sono integrabili, e
$$ \int_a^b (f + g) = \int_a^b f + \int_a^b g , \qquad \int_a^b cf = c \int_a^b f . $$
2. Additività. Per $a < c' < b$, una funzione limitata $h$ è integrabile su $[a, b]$ se e solo se è integrabile su $[a, c']$ e su $[c', b]$, e allora
$$ \int_a^b h = \int_a^{c'} h + \int_{c'}^b h . $$
3. Confronto. Se $f(x) \le g(x)$ per ogni $x \in [a, b]$, allora $\int_a^b f \le \int_a^b g$.
4. Valore assoluto. La funzione $|f|$ è integrabile.
:::

::: proof
1. Sia $P$ una partizione. Su ogni pezzo, $f(x) + g(x) \le M_k(f) + M_k(g)$ per ogni $x$, quindi $M_k(f + g) \le M_k(f) + M_k(g)$, e nello stesso modo $m_k(f + g) \ge m_k(f) + m_k(g)$. Dunque
$$ L(f, P) + L(g, P) \le L(f + g, P) \le U(f + g, P) \le U(f, P) + U(g, P) . $$ {#eq:ri-sum-sandwich}
Sia $\varepsilon > 0$. Per il criterio di Riemann (@thm:riemann-criterion) esistono partizioni $P_1$ e $P_2$ con differenze minori di $\varepsilon/2$ per $f$ e per $g$, e per il lemma di raffinamento (@lem:ri-refinement) il loro raffinamento comune $P$ ha entrambe le differenze minori di $\varepsilon/2$. Per l'@eq:ri-sum-sandwich la differenza di $f + g$ per $P$ è minore di $\varepsilon$, quindi $f + g$ è integrabile. Sia $\int (f + g)$ sia $\int f + \int g$ stanno tra gli estremi dell'@eq:ri-sum-sandwich, che differiscono di meno di $\varepsilon$. Quindi i due numeri differiscono di meno di $\varepsilon$ per ogni $\varepsilon > 0$, e sono uguali.

Per $c \ge 0$ gli estremi si moltiplicano per $c$: $M_k(cf) = c M_k(f)$ e $m_k(cf) = c m_k(f)$. Quindi $L(cf, P) = c L(f, P)$ e $U(cf, P) = c U(f, P)$, e la tesi segue dalle definizioni. Per $c = -1$, l'estremo superiore di $-f$ è meno l'estremo inferiore di $f$, quindi $U(-f, P) = -L(f, P)$ e $L(-f, P) = -U(f, P)$. Quindi $L(-f) = -U(f) = -\int f$ e $U(-f) = -L(f) = -\int f$. Un $c$ negativo si scrive $(-1)|c|$.

2. Supponiamo che $h$ sia integrabile su $[a, b]$ e sia $\varepsilon > 0$. Prendiamo una partizione $P$ di $[a, b]$ con una differenza minore di $\varepsilon$, e aggiungiamo il punto $c'$. Per il lemma di raffinamento (@lem:ri-refinement) la differenza resta minore di $\varepsilon$. La nuova partizione si spezza in una partizione $P'$ di $[a, c']$ e una partizione $P''$ di $[c', b]$, ed entrambe le somme si spezzano:
$$ U(h, P \cup \{c'\}) - L(h, P \cup \{c'\}) = \big( U(h, P') - L(h, P') \big) + \big( U(h, P'') - L(h, P'') \big) . $$
Entrambi i termini a destra sono maggiori o uguali a 0, quindi ciascuno è minore di $\varepsilon$, e per il criterio di Riemann (@thm:riemann-criterion) $h$ è integrabile su entrambe le parti. Viceversa, se $h$ è integrabile su entrambe le parti, prendiamo partizioni $P'$ e $P''$ con differenze minori di $\varepsilon/2$; la loro unione è una partizione di $[a, b]$ con una differenza minore di $\varepsilon$. In entrambi i casi le somme inferiori soddisfano $L(h, P' \cup P'') = L(h, P') + L(h, P'')$, e lo stesso vale per le somme superiori. Il numero $\int_a^{c'} h + \int_{c'}^b h$ sta fra esse, così come $\int_a^b h$. Differiscono di meno di $\varepsilon$, quindi sono uguali.

3. La funzione $g - f$ è integrabile per la parte 1 e non è mai negativa, quindi nessuna delle sue somme inferiori è negativa, e $\int (g - f) \ge 0$. Per la parte 1, $\int g - \int f \ge 0$.

4. Per ogni $x$ e $y$, $\big| |f(x)| - |f(y)| \big| \le |f(x) - f(y)|$, per la disuguaglianza triangolare (@thm:reals-triangle). Per il @lem:ri-oscillation e l'osservazione che lo segue, $U(|f|, P) - L(|f|, P) \le U(f, P) - L(f, P)$ per ogni $P$. Una partizione con una differenza piccola per $f$ ha una differenza piccola per $|f|$, e il criterio di Riemann (@thm:riemann-criterion) si applica.
:::

Anche i prodotti di funzioni integrabili sono integrabili. La dimostrazione usa il @lem:ri-oscillation nello stesso modo, ed è l'@exr:ri-product. Con la parte 4 e la parte 3 dimostri $\big| \int_a^b f \big| \le \int_a^b |f|$ nell'@exr:ri-abs-integral. La @fig:ri-integral-additivity mostra la parte 2.

::: figure fig:ri-integral-additivity {fig=n1-integral-additivity width=0.8}
La regione sotto $f(x) = 0.6 + 1.4x - 0.75x^2 + 0.12x^3$ su $[a, b] = [0.4, 3.6]$, tagliata in $c = 1.9$. Le due parti hanno aree $\int_a^c f \approx 2.0064$ e $\int_c^b f \approx 2.2636$, e insieme danno l'area $\int_a^b f \approx 4.2701$ della regione intera.
:::

L'additività è il fatto 3 della @sec:ri-area, e il confronto è il fatto 2. La parte 3 con funzioni costanti e l'@ex:ri-constant dà le stime
$$ m(b - a) \le \int_a^b f \le M(b - a) \qquad\text{quando } m \le f(x) \le M \text{ su } [a, b] . $$ {#eq:ri-integral-bounds}

## Orientamento

Finora abbiamo avuto $a < b$. L'additività diventa più semplice da usare con due convenzioni:
$$ \int_a^a f = 0 , \qquad \int_b^a f = - \int_a^b f . $$
Con queste convenzioni, l'additività vale per tre punti qualsiasi $a$, $b$, $c$ di un intervallo su cui $f$ è integrabile, in qualsiasi ordine:
$$ \int_a^b f = \int_a^c f + \int_c^b f . $$ {#eq:ri-additivity-any-order}
Per esempio, se $a < b < c$, la parte 2 dà $\int_a^c f = \int_a^b f + \int_b^c f$, quindi $\int_a^b f = \int_a^c f - \int_b^c f = \int_a^c f + \int_c^b f$. Gli altri ordini si verificano nello stesso modo. Anche la linearità vale con le convenzioni. La regola del confronto e l'@eq:ri-integral-bounds richiedono $a < b$: per $a > b$ le disuguaglianze si invertono.

::: example ex:ri-linear-combination (Un polinomio da tre integrali)
Dall'@ex:ri-constant, dall'@ex:ri-x-squared e da $\int_0^1 x \, dx = \tfrac12$ (@chk:ri-definition), la linearità dà
$$ \int_0^1 (3x^2 - 2x + 5) \, dx = 3 \cdot \frac13 - 2 \cdot \frac12 + 5 \cdot 1 = 5 . $$
:::

::: example ex:ri-estimate (Una stima senza calcolare)
Sia $f(x) = 1/(1 + x^2)$ su $[0, 1]$. La funzione è continua, quindi è integrabile. Decresce da 1 a $\tfrac12$, quindi l'@eq:ri-integral-bounds dà
$$ \frac12 \le \int_0^1 \frac{dx}{1 + x^2} \le 1 . $$
Taglia in $\tfrac12$ e usa le stesse stime su ciascuna metà, con $f(\tfrac12) = \tfrac45$:
$$ \frac12 \cdot \frac45 + \frac12 \cdot \frac12 = 0.65 \le \int_0^1 \frac{dx}{1 + x^2} \le \frac12 \cdot 1 + \frac12 \cdot \frac45 = 0.9 . $$
Questi sono una somma inferiore e una somma superiore per la partizione $\{0, \tfrac12, 1\}$. Il Capitolo 16 mostra che l'integrale è $\pi/4 \approx 0.785$.
:::

::: pitfall pit:ri-abs-converse
L'inverso della parte 4 è falso. Sia $D$ la funzione di Dirichlet del Capitolo 5, uguale a 1 nei punti razionali e a 0 nei punti irrazionali, e sia $f = 2D - 1$. Allora $|f| = 1$ è integrabile, ma $f$ non lo è, come nella @sec:ri-not-integrable.
:::

::: check chk:ri-properties
1. Usa la linearità e l'@ex:ri-x-squared per calcolare $\int_0^1 (x - 1)^2 \, dx$.
2. Dimostra che $\int_0^1 x^2 (1 - x)^2 \, dx \le \tfrac{1}{16}$ senza calcolare l'integrale.
3. Usa l'@eq:ri-additivity-any-order per scrivere $\int_2^5 f - \int_3^5 f$ come un solo integrale.
:::
