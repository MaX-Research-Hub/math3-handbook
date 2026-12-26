---
title: Soluzioni
source: content/A7-commutative-algebra/05-integral-extensions/solutions.md
source_hash: "9aa65a6e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:intx-opening
1. Per l'@eq:intx-omega, $\omega^3 = \omega^2 - \omega = -1$. Allora $\omega^5 = \omega^3 \omega^2 = -(\omega - 1) = 1 - \omega$.
2. $x^2 - x - 1$, poiché $\bigl((1 + \sqrt 5)/2\bigr)^2 = (3 + \sqrt 5)/2 = (1 + \sqrt 5)/2 + 1$.
3. $N(2 + \omega) = 4 + 2 + 1 = 7$, e il suo coniugato è $2 + \bar\omega = 3 - \omega$. Infatti $(2 + \omega)(3 - \omega) = 6 + \omega - \omega^2 = 7$.
:::

::: answer chk:intx-integral
1. Qui $i \cdot 1 = i$ e $i \cdot i = -1$, quindi $P = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ e $\det(xI_2 - P) = x^2 + 1$. Il trucco restituisce $i^2 + 1 = 0$.
2. È generato come anello da $\tfrac12$. Un numero finito di elementi di $\mathbb{Z}[\tfrac12]$ ha un denominatore comune $2^N$, quindi il loro $\mathbb{Z}$-sottomodulo generato non contiene $2^{-N-1}$.
3. Moltiplicando l'@eq:intx-integral-equation per $a^n$ si ottiene $(ab)^n + a a_1 (ab)^{n-1} + \dots + a^n a_n = 0$. Per $a + b$, il polinomio $f(x - a)$ è monico di grado $n$ su $A$, con radice $a + b$.
:::

::: answer chk:intx-closure
1. $(3 + \sqrt{-7})/2$ ha $t = 3$ e $n = (9 + 7)/4 = 4$, quindi è intero, radice di $x^2 - 3x + 4$. $(1 + \sqrt{-7})/4$ ha $t = \tfrac12$, quindi non lo è.
2. $3 \equiv 3$ e $-6 \equiv 2 \pmod 4$, quindi $\mathbb{Z}[\sqrt 3]$ e $\mathbb{Z}[\sqrt{-6}]$ sono integralmente chiusi. $13 \equiv 1 \pmod 4$, quindi $(1 + \sqrt{13})/2$ manca in $\mathbb{Z}[\sqrt{13}]$.
3. Sia $S = \mathbb{Z} \setminus p\mathbb{Z}$. La chiusura integrale di $\mathbb{Z}[\sqrt{-3}]$ in $\mathbb{Q}(\sqrt{-3})$ è $\mathbb{Z}[\omega]$ per la @prop:intx-quadratic. Per il punto 1 della @prop:intx-normal-local, la chiusura integrale di $S^{-1}\mathbb{Z}[\sqrt{-3}]$ in $\mathbb{Q}(\sqrt{-3})$ è $S^{-1}\mathbb{Z}[\omega]$. Per $p = 3$, $2 \in S$ e $\omega = (1 + \sqrt{-3})/2$ appartiene a $S^{-1}\mathbb{Z}[\sqrt{-3}]$, quindi i due anelli coincidono. Per $p = 2$, ogni elemento di $S^{-1}\mathbb{Z}[\sqrt{-3}]$ è della forma $(a + b\sqrt{-3})/s$ con $s$ dispari, e $\omega$ non è di questa forma.
:::

::: answer chk:intx-going-up
1. $\mathbb{Z}[\sqrt{-5}]/(2) \cong \mathbb{F}_2[x]/(x^2 + 1) = \mathbb{F}_2[x]/((x + 1)^2)$ ha un solo primo. Quindi l'unico primo sopra $2$ è $(2, 1 + \sqrt{-5})$, e l'incomparabilità non ha nulla da verificare.
2. $(x - 1, y - 1)$ e $(x - 1, y + 1)$, i due punti sopra $x = 1$ della parabola $x = y^2$.
3. $\mathbb{Q}$ non è intero su $\mathbb{Z}$, poiché $\tfrac12$ non è intero. Inoltre $\dim \mathbb{Q} = 0 \ne 1 = \dim \mathbb{Z}$.
:::

::: answer chk:intx-going-down
1. I primi sopra $(5)$ sono $(2 + i)$ e $(2 - i)$. Un primo sopra $(5)$ contiene $5 = (2 + i)(2 - i)$, quindi contiene $2 + i$ oppure $2 - i$. Sia $(2 + i)$ sia $(2 - i)$ stanno sopra $(5)$, quindi per la @prop:intx-incomparability il primo è uno dei due. Modulo $(x - 2, 2 - i)$ si ha $i \equiv 2$, quindi $2 + i \equiv 4 \not\equiv 0$ in $\mathbb{F}_5$. Solo $(2 - i)$ è contenuto nel primo dato.
2. Se $as = 0$ nel dominio $B$, allora $a = 0$ oppure $s = 0$. Ma $0 \in \mathfrak{p}'$ e $0 \in \mathfrak{q}$.
3. Sì. La base $\mathbb{Z}$ è integralmente chiusa, e $\mathbb{Z}[\sqrt{-3}]$ è un dominio. Non è necessariamente integralmente chiuso. Direttamente: ogni $\mathfrak{q}$ sopra $(p)$ contiene $(0)$, che sta sopra $(0)$.
:::

::: answer chk:intx-gaussian
1. Le radici di $x^2 + 1$ modulo $13$ sono $5$ e $8$. Allora $(13, i - 5) = (3 + 2i)$, poiché $3 + 2 \cdot 5 = 13$ e $N(3 + 2i) = 13$. Analogamente $(13, i - 8) = (13, i + 5) = (3 - 2i)$.
2. Supponiamo $(3) = IJ$. L'ideale $(3)$ è primo e contiene $IJ$, quindi contiene, diciamo, $I$. Inoltre $(3) = IJ \subseteq I$, quindi $I = (3)$. Allora $3 \in 3J$, quindi $1 \in J$.
3. Modulo $7$, $x^2 + 5 \equiv x^2 - 2 = (x - 3)(x + 3)$, quindi $g = 2$ e $f = 1$. Modulo $11$, $x^2 + 5 \equiv x^2 - 6$, e $6$ non è un quadrato modulo $11$. Quindi $g = 1$ e $f = 2$.
:::

::: answer chk:intx-finite
1. $\operatorname{Tr}(1) = 2$, $\operatorname{Tr}(2i) = 0$ e $\operatorname{Tr}(-4) = -8$, quindi $\operatorname{disc}\mathbb{Z}[2i] = -16 = 2^2 \cdot (-4)$. L'indice è $2$.
2. $1/2$ e $\sqrt 2/4$. Per esempio $\operatorname{Tr}(\sqrt 2 \cdot \sqrt 2/4) = \operatorname{Tr}(\tfrac12) = 1$.
3. Qui $L = K$, e la traccia da $L$ a $K$ è l'identità. Quindi $\operatorname{Tr}(\omega) = \omega \notin A$, benché $\omega$ sia intero su $A$. Il polinomio minimo $x - \omega$ non appartiene ad $A[x]$, quindi il @lem:intx-minpoly non vale.
:::

## Esercizi

::: solution exr:intx-sqrt2-sqrt3
Sia $\alpha = \sqrt 2 + \sqrt 3$. Allora $\alpha^2 = 5 + 2\sqrt 6$, quindi $(\alpha^2 - 5)^2 = 24$ e $\alpha^4 - 10\alpha^2 + 1 = 0$. Inoltre $\alpha^3 = 11\sqrt 2 + 9\sqrt 3$, quindi $\sqrt 2 = (\alpha^3 - 9\alpha)/2$ e $\sqrt 3 = \alpha - \sqrt 2$ appartengono a $\mathbb{Q}(\alpha)$. Quindi $\mathbb{Q}(\alpha) = \mathbb{Q}(\sqrt 2, \sqrt 3)$. Se $\sqrt 3 = a + b\sqrt 2$ con $a, b \in \mathbb{Q}$, allora $2ab = 0$, e $a^2 = 3$ oppure $2b^2 = 3$, il che è impossibile. Quindi $\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$, il grado è $4$, e il polinomio di grado $4$ è irriducibile. È monico su $\mathbb{Z}$, quindi $\alpha$ è intero.
:::

::: solution exr:intx-half
Supponiamo $2^{-n} + a_1 2^{-n+1} + \dots + a_n = 0$ con $a_i \in \mathbb{Z}$. Moltiplicando per $2^n$ si ottiene $1 + 2a_1 + 4a_2 + \dots + 2^n a_n = 0$. Modulo $2$ questo dice $1 \equiv 0$.
:::

::: solution exr:intx-sqrt5
Con $\varphi = (1 + \sqrt 5)/2$, $\varphi^2 = (3 + \sqrt 5)/2 = \varphi + 1$. Gli elementi di $\mathbb{Z}[\sqrt 5]$ sono $a + b\sqrt 5$ con $a, b$ interi, e $\varphi$ ha $a = b = \tfrac12$. Appartiene al campo delle frazioni $\mathbb{Q}(\sqrt 5)$ ed è intero, quindi $\mathbb{Z}[\sqrt 5]$ non è integralmente chiuso.
:::

::: solution exr:intx-tower
1. Scriviamo $z \in A''$ come $\sum_j a'_j y_j$ con $a'_j \in A'$, e ogni $a'_j = \sum_i a_{ij} x_i$ con $a_{ij} \in A$. Allora $z = \sum_{i, j} a_{ij} x_i y_j$.
2. Un'equazione come l'@eq:intx-integral-equation con $a_i \in A$ ha i suoi coefficienti in ogni anello $A' \supseteq A$.
3. Per il punto 2 della proposizione, $b_l$ è intero su $A_{l-1}$ per il punto 2. Quindi $A_l$ è un $A_{l-1}$-modulo finito per il @thm:intx-integral-criteria, e il punto 1 con l'induzione dà la tesi. Il punto 4 è lo stesso ragionamento per $B' \subseteq B'[c]$. Per $\mathbb{Z}[\sqrt 2, \sqrt 3]$, $\mathbb{Z}[\sqrt 2]$ ha generatori $1, \sqrt 2$, e $\mathbb{Z}[\sqrt 2][\sqrt 3]$ ha generatori $1, \sqrt 3$ su di esso. Quindi $1, \sqrt 2, \sqrt 3, \sqrt 6$ generano.
:::

::: solution exr:intx-ufd-normal
1. Scriviamo $a$ e $b$ come elementi invertibili per prodotti di primi. Semplifichiamo ogni primo che compare in entrambi, tante volte quante compare in entrambi. Il processo termina, poiché $b$ ha un numero finito di fattori primi.
2. La dimostrazione è quella della @prop:intx-ufd-normal. L'anello $k[x, y]$ è un dominio a fattorizzazione unica per il @cor:pring-z-ufd, quindi è integralmente chiuso.
3. $\omega$ appartiene a $\mathbb{Q}(\sqrt{-3})$, è intero, e non appartiene a $\mathbb{Z}[\sqrt{-3}]$. Quindi $\mathbb{Z}[\sqrt{-3}]$ non è integralmente chiuso, e per la proposizione non è un dominio a fattorizzazione unica. Nell'@eq:intx-four, gli elementi $2$ e $1 \pm \sqrt{-3}$ hanno norma $4$, e nessun elemento ha norma $2$, poiché $a^2 + 3b^2 = 2$ non ha soluzione. Quindi tutti e tre sono irriducibili. Gli elementi invertibili di $\mathbb{Z}[\sqrt{-3}]$ sono $\pm 1$, poiché $a^2 + 3b^2 = 1$ impone $b = 0$. Quindi $2$ non è associato a $1 \pm \sqrt{-3}$.
:::

::: solution exr:intx-quadratic
1. Poniamo $t = 2r$ e $w = 2s$. Allora $4n = t^2 + 3w^2$, quindi $3w^2 \in \mathbb{Z}$, e $w \in \mathbb{Z}$ poiché il denominatore di $w$ al quadrato divide $3$. Ora $t^2 + 3w^2 \equiv t^2 - w^2 \equiv 0 \pmod 4$, e i quadrati sono $0$ o $1$ modulo $4$, quindi $t \equiv w \pmod 2$. Allora $x = (t - w)/2 + w\omega \in \mathbb{Z}[\omega]$.
2. Come nel punto 1, $w \in \mathbb{Z}$ e $t^2 + 5w^2 \equiv t^2 + w^2 \equiv 0 \pmod 4$. Questo impone $t$ e $w$ pari, quindi $r, s \in \mathbb{Z}$. Viceversa, entrambi gli anelli sono interi su $\mathbb{Z}$, poiché $\omega$ e $\sqrt{-5}$ sono radici di polinomi monici a coefficienti interi. Quindi ogni anello è la chiusura integrale completa.
3. $N(a + b\omega) = a^2 + ab + b^2$. Poiché $4N = (2a + b)^2 + 3b^2$, la norma $1$ impone $|b| \le 1$ e la norma $3$ impone $|b| \le 2$. Provando questi valori di $b$ si ottengono gli elenchi. La norma $1$ dà i sei elementi invertibili $\pm 1$, $\pm\omega$ e $\pm(1 - \omega)$. La norma $3$ dà $\pm(1 + \omega)$, $\pm(2 - \omega)$ e $\pm(1 - 2\omega)$, i sei associati di $\sqrt{-3} = 2\omega - 1$.
:::

::: solution exr:intx-field
1. Se $a_n = 0$, allora $b(b^{n-1} + \dots + a_{n-1}) = 0$. Per $b \ne 0$ in un dominio il secondo fattore è zero, un'equazione di grado minore.
2. La dimostrazione è quella della @prop:intx-field. In $k[x]/(x^2)$ la classe di $x$ è una radice di $T^2$, quindi l'anello è intero sul campo $k$, ma $x$ è nilpotente e non è un elemento invertibile.
3. La dimostrazione è quella del punto 2. $\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$, quindi $(1 + i)$ è massimale. Contiene $2 = -i(1 + i)^2$ e non contiene $1$, quindi $(1 + i) \cap \mathbb{Z} = (2)$, che è massimale come afferma la proposizione.
:::

::: solution exr:intx-cusp
1. $A \subseteq k[x] \subseteq k(x)$, e $x = x^3/x^2$ appartiene al campo delle frazioni di $A$. Quindi entrambi i campi sono $k(x)$.
2. $x$ è una radice di $T^2 - x^2 \in A[T]$, quindi $k[x] = A[x]$ è intero per la @prop:intx-tower. È un dominio a fattorizzazione unica, quindi integralmente chiuso.
3. Un elemento di $k(x)$ intero su $A$ è intero su $k[x]$, quindi appartiene a $k[x]$. Viceversa $k[x]$ è intero su $A$. Quindi la chiusura è $k[x]$, che contiene $x \notin A$.
:::

::: solution exr:intx-discriminant
1. $\operatorname{Tr}(1) = 2$, $\operatorname{Tr}(\sqrt{-5}) = 0$ e $\operatorname{Tr}(-5) = -10$. La base duale è $1/2$ e $-\sqrt{-5}/10$. Il reticolo $\mathbb{Z}\tfrac12 + \mathbb{Z}\tfrac{\sqrt{-5}}{10}$ contiene $\mathbb{Z} + \mathbb{Z}\sqrt{-5}$ con indice $2 \cdot 10 = 20 = \lvert -20 \rvert$.
2. La moltiplicazione per $\sqrt 2$ ha polinomio caratteristico $(x^2 - 2)^2$ su $\mathbb{Q}(\sqrt 2, \sqrt 3)$, quindi $\operatorname{Tr}(\sqrt 2) = 0$, e analogamente per $\sqrt 3$ e $\sqrt 6$. Un prodotto di due vettori della base diversi è un multiplo razionale di $\sqrt 2$, $\sqrt 3$ o $\sqrt 6$, con traccia $0$. I quadrati $1, 2, 3, 6$ hanno tracce $4, 8, 12, 24$. Quindi il discriminante è $4 \cdot 8 \cdot 12 \cdot 24 = 9216$.
3. $y = (\sqrt 2 + \sqrt 6)/2$ ha $y^2 = (8 + 4\sqrt 3)/4 = 2 + \sqrt 3$, quindi $(y^2 - 2)^2 = 3$ e $y^4 - 4y^2 + 1 = 0$. Nella base $1, \sqrt 2, \sqrt 3, \sqrt 6$, $y$ ha coordinate $0, \tfrac12, 0, \tfrac12$, quindi $y \notin \mathbb{Z}[\sqrt 2, \sqrt 3]$.
:::

::: solution exr:intx-integral-criteria
1. Sia $\theta(m_i) = p_{i1} m_1 + p_{i2} m_2$ e $Q = xI_2 - P$. La sua aggiunta è $\begin{pmatrix} x - p_{22} & p_{12} \\ p_{21} & x - p_{11} \end{pmatrix}$, e moltiplicando $Q (m_1, m_2)^{\mathsf T} = 0$ per essa si ottiene $\det(Q) m_i = 0$. Qui $\det Q = x^2 - (p_{11} + p_{22})x + (p_{11}p_{22} - p_{12}p_{21})$, con gli altri due coefficienti in $I$.
2. $C = \mathbb{Z}[\sqrt[3]{2}, \sqrt 2]$ è generato dai sei prodotti $\sqrt[3]{2}^a \sqrt 2^b$ con $a < 3$ e $b < 2$. Contiene $\sqrt[3]{2} + \sqrt 2$.
3. Prendiamo $A = \mathbb{Z}$, $b = \tfrac12 \in \mathbb{Q}$ e $M = \mathbb{Z}/3$, dove $\tfrac12$ agisce come $2$, l'inverso di $2$ modulo $3$. Allora $M$ è un $\mathbb{Z}[\tfrac12]$-modulo non nullo, finito su $\mathbb{Z}$, ma $3M = 0$, quindi non è fedele.
:::

::: solution exr:intx-lying-over
1. Per $b \in B$ con un'equazione come l'@eq:intx-integral-equation e $s \in S$, dividiamo per $s^n$, come nella dimostrazione della @prop:intx-normal-local.
2. Un anello non nullo ha un ideale massimale per il lemma di Zorn (@prop:rquo-maximal-exists). L'anello $A_{\mathfrak{p}}$ non è nullo, poiché $0 \notin A \setminus \mathfrak{p}$. Si immerge in $B_{\mathfrak{p}}$ per la @prop:injf-localization-exact, quindi $B_{\mathfrak{p}} \ne 0$.
3. La dimostrazione è quella del @thm:intx-lying-over. Modulo $x - 4$ l'anello diventa $k[y]/((y - 2)(y + 2))$, con i primi $(x - 4, y - 2)$ e $(x - 4, y + 2)$. Modulo $x$ diventa $k[y]/(y^2)$, con l'unico primo $(x, y)$.
:::

::: solution exr:intx-normal-local
1. Dividiamo l'@eq:intx-integral-equation per $s^n$.
2. Questa è la seconda metà della dimostrazione della @prop:intx-normal-local. Il coefficiente di $(tb)^{n-i}$ è $\alpha_i = a_i s^i t^i / s_i$, che appartiene ad $A$ poiché $s_i$ divide $t$. Sia $E$ il primo membro, in modo che $uE = 0$ in $B$. Allora $u^n E = (utb)^n + \sum_i u^i \alpha_i (utb)^{n - i} = 0$, un'equazione monica per $utb$ su $A$. L'elemento $u$ è necessario perché $E = 0$ vale solo in $S^{-1}B$.
3. $A_{x^2}$ contiene $x = x^3/x^2$ e $1/x = x/x^2$, e ogni $f/x^{2j}$ appartiene a $k[x, 1/x]$. Questo anello è una localizzazione dell'anello integralmente chiuso $k[x]$, quindi è integralmente chiuso per il punto 1 della @prop:intx-normal-local. Se $\mathfrak{m}$ contiene $x^2$, allora $(x^3)^2 = (x^2)^3 \in \mathfrak{m}$, quindi $x^3 \in \mathfrak{m}$ e $\mathfrak{m} = (x^2, x^3)$. Altrimenti $A_{\mathfrak{m}}$ è una localizzazione di $A_{x^2}$, quindi integralmente chiuso.
:::

::: solution exr:intx-going-down
1. $(as)(a's') = (aa')(ss')$ con $aa' \notin \mathfrak{p}'$ e $ss' \notin \mathfrak{q}$, poiché entrambi sono primi, e $1 = 1 \cdot 1 \in U$. Per $0$, vedi la risposta al @chk:intx-going-down.
2. Poniamo $h(x) = a^{-r} m_y(ax)$. È monico, e $h(s) = a^{-r} m_y(as) = a^{-r} m_y(y) = 0$. Una scomposizione $h = h_1 h_2$ su $K$ dà $m_y(x) = a^r h_1(x/a) h_2(x/a)$, una scomposizione di $m_y$ con gli stessi gradi. Quindi $h$ è irriducibile, ed è il polinomio minimo di $s$.
3. Prendiamo $a = 1$ per vedere che il primo non incontra $B \setminus \mathfrak{q}$, e $s = 1$ per vedere che non incontra $A \setminus \mathfrak{p}'$. Nell'esempio, $(2 + i)$ contiene $5$, è contenuto in $(x, 2 + i)$, e si contrae a $(5)$. Se $as \in (2 + i)$ con $a \in \mathbb{Z}[x]$, allora $a \in (2 + i) \cap \mathbb{Z}[x] = (5)$ oppure $s \in (2 + i) \subseteq \mathfrak{q}$. Quindi non incontra $U$.
:::

::: solution exr:intx-cusp-curve
1. Modulo $y^2 - x^3$, ogni $f$ è $f_0(x) + y f_1(x)$. Allora $\varphi(f) = f_0(t^2) + t^3 f_1(t^2)$, dove la prima parte ha solo gradi pari e la seconda solo gradi dispari. Quindi $\varphi(f) = 0$ impone $f_0 = f_1 = 0$.
2. $R$ è isomorfo all'immagine $k[t^2, t^3]$, un sottoanello di $k[t]$. Il suo campo delle frazioni contiene $t = t^3/t^2$, l'immagine di $y/x$, quindi è $k(t)$.
3. Questo è l'@exr:intx-cusp con $t$ al posto di $x$.
:::

::: solution exr:intx-going-down-fails
1. $y \in A$ e $x^2 - x \in A$, e $x$ è una radice di $T^2 - T - (x^2 - x)$. Quindi $B = A[x]$ è intero. Un $f \in \mathfrak{p}'$ si annulla sulla retta $x + y = 1$, quindi $f(1, 0) = 0$. Poiché $f \in A$, inoltre $f(0, 0) = f(1, 0) = 0$, quindi $f \in \mathfrak{p}$. L'elemento $x^2 - x$ appartiene a $\mathfrak{p}$, ma ponendo $y = 1 - x$ resta $x^2 - x \neq 0$, quindi non appartiene a $(x + y - 1)B$.
2. $g = (x + y - 1)(y - x)$ ha $g(0, y) = y(y - 1) = g(1, y)$, quindi $g \in \mathfrak{p}' \subseteq \mathfrak{q}'$. Ora $x + y - 1 \notin \mathfrak{q}$, poiché il suo valore nell'origine è $-1$. Quindi $x + y - 1 \notin \mathfrak{q}'$, e $y - x \in \mathfrak{q}'$.
3. $f(0, y) = 0 = f(1, y)$, quindi $f \in A$. Appartiene a $(y - x)B \subseteq \mathfrak{q}'$, quindi $f \in \mathfrak{q}' \cap A = \mathfrak{p}' \subseteq (x + y - 1)B$. Ma $f(x, 1 - x) = x(x - 1)(1 - 2x) \ne 0$. Quindi non esiste un tale $\mathfrak{q}'$.
:::

::: solution exr:intx-cohen-seidenberg
1. Dato $\mathfrak{q}_0$ sopra $\mathfrak{p}_0$, il @thm:intx-going-up dà $\mathfrak{q}_1 \supseteq \mathfrak{q}_0$ sopra $\mathfrak{p}_1$, e l'induzione continua. Per il going down, sia $A \subseteq B$ un'estensione intera di domini con $A$ integralmente chiuso. Sia $\mathfrak{p}_0 \subseteq \dots \subseteq \mathfrak{p}_n$ una catena di primi di $A$, e $\mathfrak{q}_n$ un primo sopra $\mathfrak{p}_n$. Allora esistono primi $\mathfrak{q}_0 \subseteq \dots \subseteq \mathfrak{q}_n$ con $\mathfrak{q}_i$ sopra $\mathfrak{p}_i$. Partiamo da $\mathfrak{q}_n$ e applichiamo il @thm:intx-going-down $n$ volte.
2. $\mathfrak{p} \subseteq \mathfrak{p}B \cap A$. Se $a \in \mathfrak{p}B \cap A$, il @lem:intx-ideal-integral dà $a^n = -(a_1 a^{n-1} + \dots + a_n)$ con $a_i \in \mathfrak{p}$, quindi $a^n \in \mathfrak{p}$ e $a \in \mathfrak{p}$.
3. Poniamo $S = A \setminus \mathfrak{p}$. Per il punto 2, $\mathfrak{p}B$ non incontra $S$, e il lemma di Zorn dà $\mathfrak{q}$. Se $b, b' \notin \mathfrak{q}$, allora $\mathfrak{q} + bB$ e $\mathfrak{q} + b'B$ incontrano $S$, in $s$ e $s'$. Allora $ss' \in \mathfrak{q} + bb'B$, quindi $bb' \notin \mathfrak{q}$. Quindi $\mathfrak{q}$ è primo. Contiene $\mathfrak{p}$ e non incontra $S$, quindi $\mathfrak{q} \cap A = \mathfrak{p}$.
:::

::: solution exr:intx-compute
Il primo $2$ si ramifica, con la radice $1$. I primi che si spezzano sono $5$, $13$, $17$ e $29$, con le radici $2, 3$, poi $5, 8$, poi $4, 13$, poi $12, 17$. Questi sono i primi minori di $30$ che sono $\equiv 1 \pmod 4$. I primi inerti sono $3$, $7$, $11$, $19$ e $23$. Per le radici minori, $(5, i - 2) = (2 - i)$, $(13, i - 5) = (3 + 2i)$, $(17, i - 4) = (4 - i)$ e $(29, i - 12) = (5 + 2i)$. In ogni caso $a + br \equiv 0 \pmod p$ e $a^2 + b^2 = p$.
:::

::: solution exr:intx-lean
La libreria dimostra l'enunciato come istanza `UniqueFactorizationMonoid.instIsIntegrallyClosed`.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsDomain R] [UniqueFactorizationMonoid R] :
    IsIntegrallyClosed R := by
  exact UniqueFactorizationMonoid.instIsIntegrallyClosed
```
:::
