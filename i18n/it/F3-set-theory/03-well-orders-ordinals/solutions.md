---
title: Soluzioni
source: content/F3-set-theory/03-well-orders-ordinals/solutions.md
source_hash: "170428ed"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:wo-well-orders
1. L'insieme $\{1 - \tfrac{1}{n} : n \ge 1\} = \{0, \tfrac{1}{2}, \tfrac{2}{3}, \tfrac{3}{4}, \dots\}$ è un buon ordinamento: $n \mapsto 1 - \tfrac{1}{n}$ è crescente, quindi l'insieme è una copia di $\mathbb{N} \setminus \{0\}$. L'insieme $\{\tfrac{1}{n} : n \ge 1\} = \{1, \tfrac{1}{2}, \tfrac{1}{3}, \dots\}$ non lo è: l'intero insieme non ha elemento minimo.
2. Il successore immediato di $(0, 5)$ è $(0, 6)$. Gli elementi senza predecessore immediato sono $(0, 0)$, l'elemento minimo, e $(1, 0)$, che ha sotto di sé l'intera prima copia.
3. Nel primo turno l'elemento $2$ è il minimo: $2 \mathrel{R} 0$ e $2 \mathrel{R} 1$, e nessun elemento è in relazione con 2. Poi $0$ è il minimo tra $\{0, 1\}$, e infine $1$. La lista è $2, 0, 1$, quindi $R$ è un buon ordinamento.
:::

::: answer chk:wo-segments
1. Sono quattro: $\varnothing$, $\{0\}$, $\{0, 1\}$ e $\{0, 1, 2\}$. I primi tre sono $W_0$, $W_1$ e $W_2$. L'ultimo è l'intero ordinamento, che non è proprio.
2. No. L'applicazione è un isomorfismo di $\mathbb{N}$ su $\{1, 2, 3, \dots\}$, che non è un segmento iniziale, poiché omette $0$. Questo si accorda con la proposizione, la cui forma generale vieta solo le applicazioni in un segmento $W_a$.
3. Il segmento sotto $\infty$ è $\mathbb{N}$. Non è isomorfo all'intero ordinamento, poiché l'intero ordinamento ha un elemento massimo mentre $\mathbb{N}$ non ne ha.
:::

::: answer chk:wo-comparison
1. Caso 2. La corrispondenza è $n \mapsto (0, n)$ e $\infty \mapsto (1, 0)$, e $A$ è isomorfo al segmento di $B$ sotto $b = (1, 1)$.
2. Per il passo 2: se $a \in D$ e $a' < a$, allora l'isomorfismo di $A_a$ su $B_{f(a)}$ si restringe a un isomorfismo di $A_{a'}$ su un segmento di $B$, quindi $a' \in D$.
3. Le liste sono $2, 0, 1$ e $1, 3, 0, 2$. La corrispondenza è $f(2) = 1$, $f(0) = 3$, $f(1) = 0$. Poiché $3 < 4$, la risposta è $A \cong B_2$, il segmento $\{1, 3, 0\}$ di $B$.
:::

::: answer chk:wo-ordinals
1. $\{0, 1, 3\}$ non lo è, poiché $2 \in 3$ e $2$ manca. $\{0, 1, 2, 3\} = 4$ è un ordinale. $\{0, \{0\}, \{\{0\}\}\}$ è un insieme transitivo, ma $0$ e $\{\{0\}\}$ non sono confrontabili per $\in$, quindi non è un ordinale. $\omega \setminus \{0\}$ non è transitivo, poiché $0 \in 1$.
2. $\sup \{1, 4\} = 4$, $\sup \omega = \bigcup \omega = \omega$ e $\sup(\omega + 1) = \omega$.
3. L'insieme $\alpha \cap \beta$ è un insieme di ordinali, ed è transitivo, come intersezione di insiemi transitivi. Quindi è un ordinale per la @prop:wo-sup. Per la @prop:wo-ordinal-trichotomy, $\alpha \subseteq \beta$ oppure $\beta \subseteq \alpha$, quindi $\alpha \cap \beta$ è il minore dei due.
:::

::: answer chk:wo-order-types
1. I tipi sono $4$ e $\omega + 1$. L'insieme $\{-n : n \in \mathbb{N}\}$ non è ben ordinato, quindi non ha tipo d'ordine.
2. Il segmento è $\{0\} \times \mathbb{N}$ seguito da $(1, 0)$, $(1, 1)$ e $(1, 2)$. Il suo tipo è $\omega + 3$.
3. I valori $F(a)$ sono ordinali, e non stanno in un insieme dato in anticipo: non esiste un insieme di tutti gli ordinali dal quale ricavarli. Lo schema di rimpiazzamento raccoglie i valori di $F$ sull'insieme $D$ in un insieme.
:::

::: answer chk:wo-burali-forti
1. $\omega + 3$ è il successore di $\omega + 2$. $\omega \cdot 2$ è un limite. $0$ non è né l'uno né l'altro.
2. $\sup S = \bigcup S = \omega \cdot 2$, che sta sopra ogni $\omega + n$ e non appartiene a $S$. Qualsiasi ordinale $\ge \omega \cdot 2$ va altrettanto bene.
3. Nel passo che forma $\mathrm{On} = \{x \in \Omega : x \text{ è un ordinale}\}$ dall'insieme $\Omega$.
:::

::: answer chk:wo-countable
1. $f(3) = 0$. Per $a_1 = 0$, solo $U = \{0\}$ è non vuoto, quindi $f(0) = -1$. Per $a_2 = 1$, $L = \{-1\}$ e $U = \{0\}$, quindi $f(1) = -\tfrac{1}{2}$. Per $a_3 = 4$, $L = \{0, -1, -\tfrac{1}{2}\}$ e $U$ è vuoto, quindi $f(4) = 1$. Per $a_4 = 2$, $L = \{-1, -\tfrac{1}{2}\}$ e $U = \{0, 1\}$, quindi $f(2) = -\tfrac{1}{4}$.
2. Il punto $(2, 1)$ è l'elemento 1 della copia in $I_2 = [\tfrac{3}{4}, \tfrac{7}{8})$, in $\tfrac{3}{4} + (1 - 2^{-1}) \cdot \tfrac{1}{8} = \tfrac{13}{16}$.
3. Sì: $\omega + 5$ è numerabile, quindi appartiene a $\omega_1$. Sì: $\omega_1 + 1 = \omega_1 \cup \{\omega_1\}$.
:::

## Esercizi

::: solution exr:wo-which-orders
1. Sì, un sottoinsieme di $\mathbb{N}$; il suo tipo è $\omega$.
2. Sì: $-1 < -\tfrac{1}{2} < -\tfrac{1}{3} < \dots$, una copia di $\omega$.
3. Sì, di tipo $\omega \cdot 2$. Un sottoinsieme non vuoto ha un elemento pari minimo oppure, se non contiene elementi pari, un elemento dispari minimo.
4. Sì. Ogni coppia ha solo un numero finito di coppie sotto di sé, quindi ogni sottoinsieme non vuoto ha un elemento minimo: prendi un elemento e guarda gli elementi sotto di esso, che sono in numero finito. Il suo tipo è $\omega$.
5. Sì. Questo è $\mathbb{N}$ elencato in un nuovo modo, di tipo $\omega$: ogni elemento ha solo un numero finito di elementi davanti a sé.
6. No. L'insieme $\{\mathrm{b}, \mathrm{ab}, \mathrm{aab}, \dots\}$ non ha elemento minimo, poiché $\mathrm{a}^{k+1}\mathrm{b}$ viene prima di $\mathrm{a}^k\mathrm{b}$.
:::

::: solution exr:wo-finite-types
1. I tipi sono $3$, $4$ (l'ordine è $\varnothing, \{1\}, \{2\}, \{1, 2\}$) e $0$.
2. Applica $n \mapsto n - 1$ per $n \ge 1$, e $0 \mapsto \omega$. Questa è una biiezione su $\omega \cup \{\omega\}$, ed è crescente: mantiene l'ordine dei numeri positivi, e manda $0$, l'elemento massimo, nell'elemento massimo $\omega$.
3. L'ordine del punto 2 ha un elemento massimo, mentre l'ordine usuale non ne ha.
:::

::: solution exr:wo-successor-limit
1. Successore di $4$.
2. Limite.
3. Successore di $\omega$.
4. Limite.
5. Successore di $\omega \cdot 2$.
6. Limite.
7. $\sup \{2, 4, 6\} = 6$, il successore di $5$. $\sup \{2n : n \in \omega\} = \omega$, un limite.
:::

::: solution exr:wo-segments-small
1. I segmenti iniziali sono $\varnothing$, ogni $n = \{0, \dots, n - 1\}$, $\omega$ e $\omega + 1$. Tutti tranne $\omega + 1$ sono propri. Per la @prop:wo-segments-are-wa ogni segmento proprio è un segmento sotto un punto: $n = (\omega + 1)_n$ e $\omega = (\omega + 1)_\omega$.
2. Se $(i, m) < (0, n)$, allora $i = 0$, quindi l'insieme è chiuso verso il basso. È il segmento sotto $(1, 0)$.
3. Se $y$ appartiene all'unione e $x < y$, allora $y$ appartiene a uno dei segmenti, quindi anche $x$. Se $y$ appartiene all'intersezione e $x < y$, allora $x$ appartiene a ciascuno dei segmenti.
:::

::: solution exr:wo-increasing
Se $f(x) < x$, allora $f(f(x)) < f(x)$, poiché $f$ è crescente, e per induzione $f^{n+1}(x) < f^n(x)$ per ogni $n$. Quindi $x > f(x) > f(f(x)) > \dots$ è una successione infinita decrescente, che il punto 4 della @prop:wo-basic-facts vieta. Sui razionali in $[0, 1]$ l'applicazione $f(x) = x / 2$ è crescente e $f(\tfrac{1}{2}) = \tfrac{1}{4} < \tfrac{1}{2}$.
:::

::: solution exr:wo-iso-unique
Sia $a$ l'elemento minimo tale che $f(a) \ne g(a)$, e supponi $f(a) < g(a)$. Supponi $f(a) = g(c)$. Se $c < a$, allora $g(c) = f(c)$, quindi $f(c) = f(a)$ e $c = a$, il che è falso. Se $c = a$, allora $f(a) = g(a)$, il che è falso. Se $c > a$, allora $g(c) > g(a) > f(a)$, il che è falso. Quindi $f(a)$ non è nell'immagine di $g$, ma $g$ è suriettiva su $B$. Quindi $f = g$.
:::

::: solution exr:wo-lex-not-iso
1. In $\omega \times 2$ l'ordine è $(0, 0) < (0, 1) < (1, 0) < (1, 1) < \dots$, e $(n, i) \mapsto 2n + i$ è un isomorfismo su $\omega$.
2. In $2 \times \omega$ l'elemento $(1, 0)$ ha infiniti elementi sotto di sé. In $\omega$ ogni elemento ha un numero finito di elementi sotto di sé, e un isomorfismo manda l'insieme sotto $x$ sull'insieme sotto la sua immagine. Quindi gli ordini non sono isomorfi. Il tipo di $2 \times \omega$ è $\omega \cdot 2$.
3. Il primo è una fila di tipo $\omega$; il secondo è due file così, una dopo l'altra, come la terza fila della @fig:wo-opening.
:::

::: solution exr:wo-transitive-ordinals
1. $\{0, 1, 2, \omega\}$ non è transitivo, poiché $3 \in \omega$. L'insieme $\omega \cup \{\omega, \omega + 1\}$ è transitivo, poiché $\omega + 1 = \omega \cup \{\omega\}$ ne è un sottoinsieme, quindi è un ordinale, precisamente $\omega + 2$. Il terzo insieme non è transitivo: $3 \in 4$ e $3$ manca.
2. Entrambi sono insiemi di ordinali. Se $y \in x \in \alpha \cap \beta$, allora $y \in \alpha$ e $y \in \beta$. Se $y \in x \in \alpha \cup \beta$, allora $y$ è in $\alpha$ oppure in $\beta$. Quindi entrambi gli insiemi sono transitivi, ed entrambi sono ordinali per la @prop:wo-sup.
3. L'insieme $\{0, 1, \{1\}\}$ è transitivo, e $0$ e $\{1\}$ non sono confrontabili per $\in$.
:::

::: solution exr:wo-descending
Supponiamo che $S \subseteq L$ sia non vuoto e senza elemento minimo. Allora ogni $x \in S$ ha qualche $y \in S$ con $y < x$: per confrontabilità, un elemento senza nulla di $S$ sotto di sé sarebbe minimo. Prendi $g$ come nel principio, e $x_0 \in S$, e poni $x_{n+1} = g(x_n)$, per ricorsione su $n$. Allora $x_0 > x_1 > x_2 > \dots$, il che è escluso. Quindi $L$ è un ben ordinamento.
:::

::: solution exr:wo-compute-type
1. I valori $3x \bmod 5$ per $x = 0, \dots, 4$ sono $0, 3, 1, 4, 2$. La lista è $0, 2, 4, 1, 3$, e i segmenti al disotto di questi elementi hanno tipi $0, 1, 2, 3, 4$.
2. Ora $4 \mathrel{R} 0$ e $0 \mathrel{R} 4$. Nel turno 1 nessun elemento è minimo: $0$ non va perché $4 \mathrel{R} 0$, e ogni altro elemento non va perché non è in relazione con $0$, tranne $4$, che non è in relazione con $2$.
3. Le liste sono $0, 2, 4, 1, 3$ e $2, 0, 1$. La coppia è $0 \mapsto 2$, $2 \mapsto 0$, $4 \mapsto 1$, e il secondo ordine termina prima. Quindi il caso è $+1$: il secondo ordine è isomorfo al segmento $\{0, 2, 4\}$ del primo, il segmento al disotto di $1$.
:::

::: solution exr:wo-comparison
1. L'insieme $\gamma = \alpha \cap \beta$ è un ordinale per l'@exr:wo-transitive-ordinals. Supponi $\gamma \ne \alpha$, e sia $\delta$ l'elemento minimo di $\alpha \setminus \gamma$. Se $\varepsilon \in \delta$, allora $\varepsilon \in \alpha$, e $\varepsilon \in \gamma$ per la scelta di $\delta$. Se $\varepsilon \in \gamma$, allora $\varepsilon$ e $\delta$ sono elementi di $\alpha$, quindi sono confrontabili; $\varepsilon = \delta$ e $\delta \in \varepsilon$ porrebbe $\delta$ in $\gamma$, poiché $\gamma$ è transitivo. Quindi $\varepsilon \in \delta$. Perciò $\gamma = \delta \in \alpha$. Allo stesso modo $\gamma \ne \beta$ dà $\gamma \in \beta$. Se valessero entrambi, allora $\gamma \in \alpha \cap \beta = \gamma$, il che è falso. Quindi $\gamma = \alpha$, cioè $\alpha \subseteq \beta$, oppure $\gamma = \beta$. Con la seconda parte della dimostrazione della @prop:wo-ordinal-trichotomy, ciò dà la tricotomia.
2. La @prop:wo-ordinal-elements usa solo le definizioni. La @prop:wo-sup e il @thm:wo-ordinal-type usano la confrontabilità degli ordinali, che è la @prop:wo-ordinal-trichotomy, e i fatti della @sec:wo-segments.
3. Sia $A \cong \alpha$ e $B \cong \beta$ per il @thm:wo-ordinal-type. Se $\alpha = \beta$, allora $A \cong B$. Se $\alpha \in \beta$, allora $\alpha = \beta_\alpha$, e l'isomorfismo di $\beta$ su $B$ lo manda su un segmento $B_b$, quindi $A \cong B_b$. Il caso $\beta \in \alpha$ è analogo.
:::

::: solution exr:wo-embed-in-q
Costruisci biiezioni finite crescenti $f_0 \subseteq f_1 \subseteq \dots$ tra sottoinsiemi finiti di $A$ e $B$, con $f_0 = \varnothing$. Al passo $2k + 1$, sia $a$ il primo elemento della lista di $A$ che non è nel dominio di $f_{2k}$. Gli elementi del dominio sotto $a$ vanno in un insieme finito $L \subseteq B$, e quelli sopra $a$ vanno in un insieme finito $U$, con $L$ sotto $U$. Poiché $B$ è denso e senza estremi, esiste $b \in B$ sopra $L$ e sotto $U$; prendi il primo tale $b$ nella lista di $B$, e aggiungi $(a, b)$. Il passo $2k + 2$ fa lo stesso da $B$ a $A$. L'unione delle $f_n$ è crescente, è definita su tutto $A$ grazie ai passi dispari, ed è suriettiva su $B$ grazie ai passi pari. Gli ordini $\mathbb{Q}$ e $\mathbb{Q} \cap (0, 1)$ sono entrambi numerabili, densi e senza estremi, quindi sono isomorfi.
:::

::: solution exr:wo-bounded
1. L'ordinale $\sup S + 1$ non appartiene a $S$, quindi l'insieme $(\sup S + 2) \setminus S$ è non vuoto. Il suo elemento minimo $\mu$ non appartiene a $S$. Un ordinale $\gamma < \mu$ appartiene a $\sup S + 2$, e quindi appartiene a $S$. Perciò $\mu$ è l'ordinale minimo che non appartiene a $S$.
2. L'insieme è transitivo: se $\beta \in \alpha \in S$, allora $\beta < \alpha$, quindi $\beta \in S$. È un ordinale per la @prop:wo-sup.
3. Sia $\gamma$ il tipo di $\alpha + 1$ seguito da una copia di $\mathbb{N}$. L'ordine non ha elemento massimo, quindi $\gamma$ è un limite per la @prop:wo-three-kinds. L'ordine $\alpha + 1$ è un segmento iniziale proprio, quindi $\alpha + 1 < \gamma$ per il @thm:wo-comparison. Se i limiti formassero un insieme $L$, allora il limite sopra $\sup L$ sarebbe in $L$ e sopra $\sup L$.
4. Se i successori formassero un insieme, conterrebbe $\alpha + 1 > \alpha$ per ogni $\alpha$, quindi non avrebbe maggiorante, in contrasto con la @prop:wo-bounded.
:::

::: solution exr:wo-real-countable
Fissa una lista $r_0, r_1, \dots$ di $\mathbb{Q}$, e sia $q_x$ il primo razionale della lista compreso tra $x$ e $x'$. Se $x < y$ in $W$, allora $x' \le y$, quindi $q_x < x' \le y < q_y$. Perciò $x \mapsto q_x$ è iniettiva su $W$ privato del suo elemento massimo, se esiste, e $W$ è numerabile. L'ordinale $\omega_1$ non è numerabile, quindi non è il tipo di un sottoinsieme di $\mathbb{R}$.
:::

::: solution exr:wo-order-preserving-type
Se $\operatorname{type}(A) > \operatorname{type}(B)$, allora per il @thm:wo-comparison esiste un isomorfismo $h : B \to A_a$ per un certo $a \in A$. Allora $h \circ f : A \to A$ è crescente con valori in $A_a$, in contrasto con la @prop:wo-no-segment-iso. Per un sottoinsieme $X$ di $\alpha$, l'applicazione inclusione è crescente, quindi $\operatorname{type}(X) \le \alpha$.
:::

::: solution exr:wo-burali-forti-paper
Una sintesi. Burali-Forti lavorò con quelle che chiamò classi perfettamente ordinate, una nozione che ritenne corrispondesse agli insiemi ben ordinati di Cantor e che in realtà è diversa [@moore1981]. Sosteneva che i tipi d'ordine di queste classi non sono tutti confrontabili, quindi l'analogo della @prop:wo-ordinal-trichotomy non vale. Il suo obiettivo era un teorema sui tipi, non un paradosso. Lettori successivi applicarono il suo argomento agli insiemi ben ordinati di Cantor, dove la confrontabilità vale, e allora esso produce una contraddizione nella teoria degli insiemi ingenua. Moore e Garciadiego ricostruiscono questo cambiamento di significato. In ZFC il ragionamento dimostra il @thm:wo-burali-forti: gli ordinali non formano un insieme.
:::

::: solution exr:wo-von-neumann-paper
Una sintesi. Gli ordinali di von Neumann sono insiemi ben ordinati nei quali ogni elemento è l'insieme degli elementi che lo precedono [@vonneumann1923]. Questo è il punto 1 della @prop:wo-ordinal-elements, e con essa ogni ordinale è l'insieme degli ordinali minori. Il teorema secondo cui ogni insieme ben ordinato è isomorfo a un ordinale è il @thm:wo-ordinal-type. La sua dimostrazione deve raccogliere gli ordinali dei segmenti $W_a$ in un unico insieme, e non esiste un insieme dato in anticipo che li contenga tutti. Quindi la separazione non basta, ed è necessario uno schema di rimpiazzamento, come spiega la @sec:wo-order-types.
:::
