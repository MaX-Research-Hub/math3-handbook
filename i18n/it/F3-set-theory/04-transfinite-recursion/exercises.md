---
title: Esercizi
source: content/F3-set-theory/04-transfinite-recursion/exercises.md
source_hash: "8ed157bc"
translator: agent
reviewed_by: ""
---

::: exercise exr:tfr-induction-facts {level=1}
Dimostra ogni enunciato per induzione transfinita, usando i tre casi della @prop:tfr-induction-three dove sono utili.

1. Sia $F(0) = \emptyset$, $F(\alpha + 1) = F(\alpha) \cup \{F(\alpha)\}$ e $F(\lambda) = \bigcup_{\beta < \lambda} F(\beta)$ per i limiti $\lambda$. Allora $F(\alpha) = \alpha$ per ogni $\alpha$.
2. Sia $g(0) = 1$, $g(\alpha + 1) = g(\alpha) + 1$ e $g(\lambda) = \lambda$ per i limiti $\lambda$. Calcola $g(3)$, $g(\omega)$ e $g(\omega + 2)$. Poi dimostra che $g(\alpha) = \alpha + 1$ per ogni $\alpha < \omega$ e $g(\alpha) = \alpha$ per ogni $\alpha \ge \omega$.
:::

::: exercise exr:tfr-ranks-small {level=1}
Sull'insieme $A = \{1, 2, \dots, 12\}$, poni $y \mathrel{R} x$ quando $y$ divide $x$ e $y \ne x$.

1. Calcola il rango di ogni elemento di $A$ con la regola della @sec:tfr-well-founded.
2. Dai una catena discendente più lunga a partire da $12$.
3. Dimostra che il rango di $n$ è il numero di fattori primi di $n$, contati con moltiplicità.
:::

::: exercise exr:tfr-which-well-founded {level=1}
Quali di queste relazioni sono ben fondate? Per ciascuna che non lo è, dai un insieme non vuoto senza elemento minimale.

1. $y \mathrel{R} x \iff y > x$, su $\omega$.
2. $y \mathrel{R} x \iff y \subsetneq x$, sull'insieme dei sottoinsiemi finiti di $\omega$.
3. $y \mathrel{R} x \iff y = x + 1$, su $\omega$.
4. $y \mathrel{R} x \iff |y| < |x|$, sull'insieme dei numeri interi, con $|y|$ il valore assoluto.
5. $\in$ su un qualsiasi insieme.
6. Una relazione finita senza cicli $x_0 \mathrel{R} x_1 \mathrel{R} \dots \mathrel{R} x_k \mathrel{R} x_0$, con $k \ge 0$. Dimostra la tua risposta.
:::

::: exercise exr:tfr-which-extensional {level=1}
Quali di queste relazioni sono estensionali (@def:tfr-extensional)?

1. $<$ su $\omega$.
2. $\in$ sull'insieme $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$.
3. $\in$ sull'insieme $\{\{\emptyset\}, \{\{\emptyset\}\}\}$.
4. Divisibilità propria su $\{1, 2, 3, 6\}$.
5. Divisibilità propria su $\{1, 2, 4, 8\}$.
:::

::: exercise exr:tfr-wf-induction-proof {level=2}
Dimostra la @prop:tfr-well-founded-induction. Poi usala per dimostrare: se $R$ è ben fondata su $A$ e $F$ e $F'$ sono funzioni su $A$ con $F(x) = G(x, F \restriction \operatorname{pred}_R(x))$ e $F'(x) = G(x, F' \restriction \operatorname{pred}_R(x))$ per ogni $x$, allora $F = F'$.
:::

::: exercise exr:tfr-descending {level=2}
Sia $R$ una relazione su un insieme $A$.

1. Dimostra che se $R$ è ben fondata, non esiste una successione $(x_n)_{n \in \omega}$ in $A$ con $x_{n+1} \mathrel{R} x_n$ per ogni $n$.
2. Supponiamo che $R$ non sia ben fondata e sia $X$ un sottoinsieme non vuoto di $A$ senza elemento minimale. Costruisci una successione come nel punto 1, scegliendo $x_0$ e poi ogni $x_{n+1}$ a partire da $x_n$. Indica quali scelte richiede la costruzione. Il Capitolo 7 dà un nome al principio che le consente, l'assioma della scelta dipendente.
3. Dimostra che per un insieme finito $A$ non serve alcun principio di scelta: $R$ è ben fondata esattamente quando non ha cicli.
:::

::: exercise exr:tfr-iterates {level=2}
Siano $f$ e $g$ funzioni normali.

1. Dimostra che $f \circ g$ è normale.
2. Dimostra che se $f(\alpha) > \alpha$, allora le iterate $f^n(\alpha)$ crescono strettamente, quindi il loro estremo superiore è un ordinale limite.
3. Per $f(\alpha) = \omega + \alpha$, calcola le iterate $f^n(1)$ per $n \le 3$ e il loro estremo superiore. Confronta con $\sup_n f^n(0)$.
4. Per $h(\alpha) = \alpha + 1$, calcola $\sup_n h^n(0)$. È un punto fisso di $h$? Quale ipotesi del @thm:tfr-fixed-point non vale?
:::

::: exercise exr:tfr-hf-ranks {level=2}
L'appartenenza su ogni insieme è ben fondata, quindi ogni elemento di un insieme finito transitivo $T$ ha un rango in $(T, \in)$.

1. Dimostra che il rango di $x$ non dipende dall'insieme transitivo $T$ che contiene $x$.
2. Calcola i ranghi di $\emptyset$, $\{\emptyset\}$, $\{\{\emptyset\}\}$, $\{\emptyset, \{\emptyset\}\}$ e $\{\{\{\emptyset\}\}\}$.
3. Dimostra che il rango del numero naturale $n$ è $n$.
4. Dimostra che un insieme ereditariamente finito ha rango $n$ esattamente quando appartiene a $H_{n+1}$ e non a $H_n$, con gli insiemi $H_n$ della @sec:zfc-hereditarily-finite.
:::

::: exercise exr:tfr-which-normal {level=2}
Quali di queste funzioni di classe sono normali? Per ciascuna che non lo è, indica quale condizione della @def:tfr-normal non vale.

1. $f(\alpha) = \alpha + 2$.
2. $f(0) = 5$, $f(\alpha + 1) = f(\alpha) + 1$, $f(\lambda) = \sup_{\beta < \lambda} f(\beta)$.
3. $f(0) = 0$, $f(\alpha + 1) = f(\alpha) + 2$, $f(\lambda) = \sup_{\beta < \lambda} f(\beta) + 1$.
4. $f(\alpha) = \sup \{\beta + 1 : \beta < \alpha\}$.
:::

::: exercise exr:tfr-recursion-proof {level=3}
Dimostra il @thm:tfr-recursion-wf. Chiama un insieme $D \subseteq A$ chiuso verso il basso se $y \mathrel{R} x$ e $x \in D$ implicano $y \in D$. Chiama una funzione $g$ un'approssimazione se il suo dominio è un insieme $D$ chiuso verso il basso e $g(x) = G(x, g \restriction \operatorname{pred}_R(x))$ per ogni $x \in D$.

1. Dimostra che due approssimazioni coincidono sull'intersezione dei loro domini.
2. Per $x \in A$, sia $\downarrow x$ il più piccolo insieme chiuso verso il basso che contiene $x$. Dimostra che esiste e prova con la @prop:tfr-well-founded-induction che ogni $x$ ammette un'approssimazione con dominio $\downarrow x$.
3. Dimostra che l'unione di queste approssimazioni è la funzione $F$ del teorema e che è unica.
4. Indica dove la tua dimostrazione usa il rimpiazzamento.
:::

::: exercise exr:tfr-fixed-point-proof {level=3}
Dimostra il @thm:tfr-fixed-point. Sia $f$ normale e $\beta = \sup_n f^n(\alpha)$.

1. Dimostra che $f(\beta) = \beta$, nei due casi del testo: le iterate si fermano a un punto fisso, oppure crescono strettamente.
2. Dimostra che $\alpha \le \beta$ e che ogni punto fisso $\delta \ge \alpha$ soddisfa $f^n(\alpha) \le \delta$ per ogni $n$. Concludi che $\beta$ è il punto fisso minimo $\ge \alpha$.
3. Sia $S$ un insieme non vuoto di punti fissi. Dimostra che $\sup S$ è un punto fisso. Tratta a parte il caso in cui $S$ ha un elemento massimo.
4. Dimostra che esiste una funzione normale $g$ i cui valori sono i punti fissi di $f$, in ordine crescente.
:::

::: exercise exr:tfr-mostowski-proof {level=3}
Completa la dimostrazione del @thm:tfr-mostowski. Sia $R$ ben fondata ed estensionale su $A$ e siano $\pi$ e $T$ come nella dimostrazione.

1. Dimostra che $\pi$ è iniettiva. Usa la @prop:tfr-well-founded-induction sull'insieme degli $x$ tali che $\pi(x) = \pi(y)$ implica $x = y$ per ogni $y \in A$.
2. Dimostra che $\pi(y) \in \pi(x)$ implica $y \mathrel{R} x$.
3. Sia $T'$ un insieme transitivo e $\sigma : A \to T'$ una biiezione con $y \mathrel{R} x \iff \sigma(y) \in \sigma(x)$. Dimostra che $\sigma(x) = \{\sigma(y) : y \mathrel{R} x\}$ per ogni $x$. Concludi che $\sigma = \pi$ e $T' = T$.
:::

::: exercise exr:tfr-collapse-omega {level=3}
1. Calcola il collasso di Mostowski di $(\omega, <)$. Dimostra la tua risposta per induzione.
2. Su $\omega$, poni $\prec$ come l'ordine $1 \prec 2 \prec 3 \prec \dots \prec 0$: l'ordine usuale sui numeri interi positivi, con $0$ dopo tutti gli altri. Calcola il collasso di $(\omega, \prec)$ e la sua immagine.
3. Sia $\omega \times \omega$ dotato dell'ordine lessicografico. Calcola il collasso del punto $(1, 0)$, del punto $(1, 3)$ e del punto $(2, 0)$.
:::

::: exercise exr:tfr-hartogs {level=4 source=hartogs1915}
Questo esercizio dimostra il teorema di Hartogs senza usare l'assioma della scelta. Sia $X$ un insieme.

1. Dimostra che le coppie $(Y, <)$ con $Y \subseteq X$ e $<$ un buon ordinamento su $Y$ formano un insieme $W(X)$, per separazione da $\mathcal{P}(X) \times \mathcal{P}(X \times X)$.
2. Manda ogni coppia di $W(X)$ nel suo tipo d'ordine, cioè l'immagine del suo collasso di Mostowski (@ex:tfr-collapse-well-order). Dimostra per rimpiazzamento che i tipi d'ordine formano un insieme $h(X)$.
3. Dimostra che $h(X)$ è l'insieme degli ordinali $\alpha$ per i quali esiste un'iniezione $\alpha \to X$, che $h(X)$ è un ordinale e che non esiste un'iniezione $h(X) \to X$.
4. Supponiamo che per due insiemi qualsiasi $A$ e $B$ esista un'iniezione $A \to B$ oppure un'iniezione $B \to A$. Dimostra che ogni insieme è ben ordinabile.
5. Leggi il riassunto dell'articolo di Hartogs del 1915 nelle note. In quale sistema di assiomi lavorò, e che cosa mostrò il suo risultato sulla confrontabilità degli insiemi e sull'assioma della scelta?
:::

::: exercise exr:tfr-cantor-derived {level=4 source=cantor1883}
Per un insieme chiuso $P$ di numeri reali, il suo insieme derivato $P'$ è l'insieme dei suoi punti di accumulazione. Sono gli $x$ tali che ogni intorno aperto di $x$ contiene un punto di $P$ diverso da $x$. Definisci $P^{(0)} = P$, $P^{(\alpha + 1)} = (P^{(\alpha)})'$ e $P^{(\lambda)} = \bigcap_{\beta < \lambda} P^{(\beta)}$ per i limiti $\lambda$.

1. Calcola $P'$ e $P''$ per $P = \{0\} \cup \{1/n : n \ge 1\}$. Dimostra che $P = \{0\} \cup \{1/m + 1/n : m, n \ge 1\}$ è chiuso e calcola $P'$, $P''$ e $P'''$.
2. Dimostra che ogni $P^{(\alpha)}$ è chiuso e che $P^{(\beta)} \subseteq P^{(\alpha)}$ per $\alpha \le \beta$.
3. Dimostra che se $P^{(\alpha + 1)} = P^{(\alpha)}$, allora $P^{(\beta)} = P^{(\alpha)}$ per ogni $\beta \ge \alpha$.
4. Dimostra che esiste un ordinale numerabile $\alpha$ con $P^{(\alpha + 1)} = P^{(\alpha)}$. Manda ogni $\alpha$ con $P^{(\alpha + 1)} \ne P^{(\alpha)}$ in un intervallo a estremi razionali che interseca $P^{(\alpha)}$ in esattamente un punto e dimostra che l'applicazione è iniettiva.
5. Leggi le note sugli articoli di Cantor sugli insiemi di punti. Quali numeri usò Cantor per indicizzare gli insiemi derivati e a quale teorema sugli insiemi chiusi condusse l'iterazione?
:::

::: exercise exr:tfr-collapse-compute {level=2 compute=true}
Su $A = \{a, b, c, d, e, f\}$, poni $R$ con le coppie
$$ a \mathrel{R} b , \quad b \mathrel{R} c , \quad a \mathrel{R} d , \quad b \mathrel{R} d , \quad a \mathrel{R} e , \quad c \mathrel{R} e , \quad d \mathrel{R} f , \quad e \mathrel{R} f . $$

1. Calcola i ranghi con l'@alg:tfr-rank e verifica che $R$ è estensionale.
2. Calcola il collasso $\pi(x)$ di ogni punto come insieme e il suo codice di Ackermann con l'@alg:tfr-collapse.
3. Aggiungi un punto $g$ con $a \mathrel{R} g$. La relazione è ancora estensionale? Quale codice ottiene $g$?
:::
