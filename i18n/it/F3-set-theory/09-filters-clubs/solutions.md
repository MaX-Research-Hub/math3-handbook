---
title: Soluzioni
source: content/F3-set-theory/09-filters-clubs/solutions.md
source_hash: "9714ef38"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:club-filters
1. (a) Un filtro: è $\langle \{0, 1\} \rangle$. (b) Non è un filtro: i numeri pari e i numeri dispari sono entrambi infiniti e la loro intersezione è vuota. (c) Un filtro: è $\langle E \rangle$, dove $E$ è l'insieme dei numeri pari. (d) Un filtro, gli insiemi $A$ con $E \setminus A$ finito. La proprietà 4 vale perché $E \setminus (A \cap B) = (E \setminus A) \cup (E \setminus B)$. È non principale: un insieme $A$ con $\langle A \rangle$ uguale a questo appartiene a ogni $\omega \setminus \{e\}$ per $e \in E$, quindi $E \setminus A = E$ sarebbe infinito.
2. L'intersezione dei due insiemi è $\{b\}$, quindi il filtro è $\langle \{b\} \rangle = \{\{b\}, \{a, b\}, \{b, c\}, \{a, b, c\}\}$.
3. Gli insiemi $A \subseteq \omega_1$ il cui complementare è numerabile.
:::

::: answer chk:club-ultrafilters
1. Ce ne sono tre: $\langle \{a\} \rangle = \{\{a\}, \{a, b\}, \{a, c\}, \{a, b, c\}\}$, e analogamente $\langle \{b\} \rangle$ e $\langle \{c\} \rangle$.
2. (a) e (b) devono stare in $U$: sono cofiniti e $U$ non contiene alcun insieme finito. (c) e (d) possono non starci. I primi e gli altri numeri sono entrambi infiniti, quindi un ultrafiltro non principale contiene i primi e un altro contiene gli altri numeri. Lo stesso vale per i pari.
3. L'unione dei numeri pari e dei numeri dispari è $\omega$, che sta nel filtro di Fréchet. Nessuno dei due insiemi è cofinito.
:::

::: answer chk:club-ultrafilter-uses
1. Il primo limite è $0$, il limite usuale. Il secondo è $1$: per $\varepsilon > 0$, l'insieme degli $n$ con $|x_n - 1| < \varepsilon$ contiene tutti i numeri pari grandi, quindi contiene un insieme di $U$. Per la terza successione, gli $n$ pari danno $1$ quando $4 \mid n$ e $-1$ quando $n \equiv 2 \pmod 4$. Quindi il limite è $1$ oppure $-1$, a seconda che $U$ contenga o meno i multipli di $4$, e i dati non bastano a deciderlo.
2. I numeri pari formano un insieme omogeneo di colore $0$. Un insieme omogeneo di colore $1$ ha al più due elementi: tra tre numeri, due hanno la stessa parità e la loro somma è pari.
3. $[n \mapsto n] > [r]$ per ogni numero reale $r$, poiché l'insieme degli $n$ con $n > r$ è cofinito. La classe è infinita.
:::

::: answer chk:club-clubs
1. (a) Un club: è $0$ insieme agli ordinali limite numerabili. (b) Non è un club: è un insieme di ordinali successori, quindi non è chiuso. (c) Un club: una coda. (d) Un club: sono i multipli non nulli di $\omega^2$, l'immagine dell'applicazione normale $\alpha \mapsto \omega^2 \cdot (1 + \alpha)$.
2. Il suo estremo superiore è un'unione numerabile di ordinali numerabili, quindi è numerabile per la @prop:cho-countable-union, ed è minore di $\omega_1$.
3. La regolarità tiene $\beta_{n+1}$, un estremo superiore di $\lambda < \kappa$ ordinali, sotto $\kappa$. La condizione $\operatorname{cf} \kappa > \omega$ tiene $\alpha = \sup_n \beta_n$ sotto $\kappa$.
:::

::: answer chk:club-stationary
1. Un punto $\xi$ sta nell'intersezione diagonale se $\xi > \alpha + 1$ per ogni $\alpha < \xi$. Questo vale per $\xi = 0$ e per gli ordinali limite. Non vale per $\xi = \beta + 1$, con $\alpha = \beta$. Quindi la risposta è $\{0\}$ insieme agli ordinali limite.
2. No. È disgiunto dal club degli ordinali limite numerabili.
3. Un insieme numerabile $A$ è limitato da qualche $\beta < \omega_1$. La coda $C$ sopra $\beta$ è un club, quindi $S \cap C$ è stazionario, e $S \cap C \subseteq S \setminus A$.
:::

::: answer chk:club-fodor
1. Sì, poiché $0 < \alpha$ per ogni $\alpha > 0$. Il valore $0$ ha come argomenti tutti gli ordinali numerabili non nulli, e questi formano un club, quindi un insieme stazionario.
2. $\omega \cdot 5 = \omega \cdot 4 + \omega$, quindi $f(\omega \cdot 5) = 4$. Poi, $\omega^2 + \omega = \omega \cdot \omega + \omega$, quindi $f(\omega^2 + \omega) = \omega$. Infine, $\omega^2 = \omega \cdot \omega$ con $\omega$ limite, quindi non è della forma $\omega \cdot \beta + \omega$, e $f(\omega^2) = 0$.
3. La dimostrazione usa il fatto che $S$ è stazionario per trovare $\alpha \in S \cap C$ con $\alpha > 0$. Usa il fatto che $f$ è regressiva per ottenere $\gamma = f(\alpha) < \alpha$, e questo mette $\alpha$ in $C_\gamma$.
:::

::: answer chk:club-ulam
1. La proprietà 3. Gli ordinali limite e gli ordinali successori sono disgiunti, ed entrambi hanno complementare più che numerabile, quindi entrambi hanno $\mu = 0$. La loro unione è $\omega_1$ meno $\{0\}$, con $\mu = 1$.
2. L'unione è l'insieme dei $\beta > 5$. Un insieme $A_{5, n}$ può essere vuoto: se ogni $f_\beta$ con $\beta > 5$ manda $5$ in $0$, allora $A_{5, n} = \emptyset$ per ogni $n \ge 1$.
3. Nella scelta delle iniezioni $f_\beta$, una per ogni $\beta < \omega_1$. Il resto della dimostrazione usa elementi minimi.
:::

## Esercizi

::: solution exr:club-which-filters
1. Un filtro: l'ultrafiltro principale $\langle \{3\} \rangle$.
2. Un ideale, il duale del filtro di Fréchet. Non è un filtro, poiché contiene $\emptyset$.
3. Un filtro: il filtro principale dell'insieme dei multipli di $10$.
4. Né l'uno né l'altro. Non è un filtro, poiché $\{0, 1\} \cap \{2, 3\} = \emptyset$. Non è un ideale, poiché contiene $\omega$.
5. Né l'uno né l'altro. Gli insiemi $\omega \setminus \{0, 1, 2\}$ e $\omega \setminus \{3, 4, 5\}$ sono elementi, e alla loro intersezione mancano sei punti. Contiene $\omega$, quindi non è un ideale.
:::

::: solution exr:club-three-point
1. Gli ultrafiltri sono $\langle \{a\} \rangle$, $\langle \{b\} \rangle$ e $\langle \{c\} \rangle$. Ognuno ha come elementi i quattro insiemi che contengono il proprio punto. I primi due contengono $\{a, b\}$.
2. $\{a, b\} \cap \{a, c\} = \{a\}$ non è un elemento, quindi la proprietà 4 non vale.
3. $\langle A \rangle$ contiene $\{a, b\}$ se e solo se $A \subseteq \{a, b\}$. Quindi ce ne sono tre: $\langle \{a\} \rangle$, $\langle \{b\} \rangle$ e $\langle \{a, b\} \rangle$.
:::

::: solution exr:club-clubs-omega1
1. Un club: è non limitato, e un estremo superiore di ordinali maggiori o uguali a $\omega^\omega$ è maggiore o uguale a $\omega^\omega$.
2. Non è un club. I suoi elementi sono successori, e $\omega^2$ è l'estremo superiore degli elementi $\omega \cdot n + 1$, quindi l'insieme non è chiuso.
3. Non è un club. L'insieme contiene ogni $\omega \cdot \beta + \omega$, quindi è non limitato. Ma $\omega^2$ è l'estremo superiore degli elementi $\omega \cdot (n + 1)$, e $\omega^2$ è un limite di limiti, quindi l'insieme non è chiuso.
4. Un club, per la @prop:club-fixed-points: sono i punti fissi dell'applicazione normale $\alpha \mapsto \omega^\alpha$.
5. Non è un club. È chiuso, ma è limitato da $\omega^2 + 1$.
:::

::: solution exr:club-ultrafilter-char
1. Sia $U$ un ultrafiltro. L'unione degli $A_i$ è $S \in U$, quindi qualche $A_i \in U$, per il punto 3 della @prop:club-ultrafilter-char e per induzione su $k$. Due insiemi disgiunti non possono stare entrambi in $U$, poiché la loro intersezione è vuota. Viceversa, applica la condizione alla partizione di $S$ in $A$ e $S \setminus A$.
2. Sia $A \cup B \in U$. Dividi $S$ in $A$, $B \setminus A$ e $S \setminus (A \cup B)$. Esattamente una parte sta in $U$, e non è l'ultima, il cui complementare sta in $U$. Quindi $A \in U$, oppure $B \setminus A \in U$ e allora $B \in U$.
3. La famiglia $U_A = \{B \cap A : B \in U\}$ è la famiglia dei sottoinsiemi di $A$ che stanno in $U$, poiché $B \cap A \in U$ per $B \in U$. Quindi contiene $A$ e non $\emptyset$, ed è chiusa per sovrainsiemi dentro $A$ e per intersezioni. Per $C \subseteq A$, oppure $C \in U$, oppure $S \setminus C \in U$ e allora $A \setminus C = (S \setminus C) \cap A \in U_A$.
:::

::: solution exr:club-finite-principal
1. Se $F = \langle A \rangle$, allora l'intersezione dei suoi elementi è $A$, che appartiene a $F$. Viceversa, sia $K$ l'intersezione, con $K \in F$. Ogni elemento contiene $K$ e ogni sovrainsieme di $K$ appartiene a $F$, quindi $F = \langle K \rangle$.
2. Gli insiemi $A$ tali che $E \setminus A$ è finito, dove $E$ è l'insieme dei numeri pari. Non è principale, per il @chk:club-filters. Contiene $E$, che non è cofinito, quindi non è il filtro di Fréchet. Non è un ultrafiltro: non contiene né i multipli di $4$ né il loro complementare, poiché $E$ meno uno qualsiasi di questi insiemi è infinito.
3. Sia $A$ cofinito. L'insieme finito $S \setminus A$ non appartiene a $U$, per la @prop:club-finite-principal. Quindi $A \in U$.
:::

::: solution exr:club-two-clubs
1. L'intersezione è chiusa, poiché entrambi gli insiemi sono chiusi. Per mostrare che non è limitata, sia $\beta < \omega_1$. Sia $c_0$ l'elemento minimo di $C$ sopra $\beta$, sia $d_n$ l'elemento minimo di $D$ sopra $c_n$, e sia $c_{n+1}$ l'elemento minimo di $C$ sopra $d_n$. L'estremo superiore $\alpha$ di questi punti è un ordinale limite numerabile. Sia $C \cap \alpha$ sia $D \cap \alpha$ sono cofinali in $\alpha$, quindi $\alpha \in C \cap D$.
2. $C' \subseteq C$, poiché $C$ è chiuso. Sia $\alpha$ un limite con $\sup (C' \cap \alpha) = \alpha$, e sia $\gamma < \alpha$. Esiste $\delta \in C'$ con $\gamma < \delta < \alpha$, e $C \cap \delta$ è cofinale in $\delta$, quindi un punto di $C$ sta tra $\gamma$ e $\delta$. Quindi $C \cap \alpha$ è cofinale in $\alpha$, e $\alpha \in C'$. Per mostrare che non è limitato, prendi i punti $c_0 < c_1 < \dots$ di $C$ sopra $\beta$. Il loro estremo superiore sta in $C'$.
:::

::: solution exr:club-stationary-unbounded
1. Se $S$ è limitato da $\beta$, allora la coda $\{\xi : \xi > \beta\}$ è un club disgiunto da $S$.
2. Sia $C$ un club in $\omega_2$. Per $\xi < \omega_1$, sia $c_\xi$ l'elemento minimo di $C$ sopra tutti i $c_\eta$ con $\eta < \xi$. Sono meno di $\aleph_2$ ordinali, quindi il loro estremo superiore è minore di $\omega_2$, e $c_\xi$ esiste. Sia $\alpha = \sup_{\xi < \omega_1} c_\xi$. Allora $\alpha < \omega_2$, poiché $\omega_2$ è regolare, e $\alpha \in C$, poiché $C$ è chiuso. I punti $c_\xi$ sono cofinali in $\alpha$, quindi $\operatorname{cf} \alpha \le \omega_1$. Supponiamo che un insieme numerabile $X$ sia cofinale in $\alpha$. Per $x \in X$, sia $\xi_x$ il più piccolo $\xi$ con $c_\xi > x$. Gli $\xi_x$ sono una quantità numerabile, quindi sono limitati da qualche $\eta < \omega_1$, e allora $c_\eta > x$ per ogni $x \in X$, quindi $X$ non è cofinale. Quindi $\operatorname{cf} \alpha = \omega_1$.
3. Gli insiemi $S$ della @prop:club-cof-omega-stationary e $T$ del punto 2 sono disgiunti e stazionari. Se il filtro dei club contenesse $S$, allora un club starebbe dentro $S$ e non intersecherebbe $T$. Se contenesse $\omega_2 \setminus S$, un club non intersecherebbe $S$. Entrambe le cose sono impossibili.
:::

::: solution exr:club-ultralimit
1. Siano $L = \lim_U x_n$ e $M = \lim_U y_n$. Per $\varepsilon > 0$, l'insieme degli $n$ tali che $|x_n - L| < \varepsilon / 2$ e $|y_n - M| < \varepsilon / 2$ appartiene a $U$, e su di esso $|x_n + y_n - L - M| < \varepsilon$. Per i prodotti, sia $|x_n| \le B$ per ogni $n$. Allora $|x_n y_n - LM| \le B |y_n - M| + |M| |x_n - L|$, e lo stesso ragionamento funziona con $\delta$ abbastanza piccolo al posto di $\varepsilon / 2$.
2. Supponiamo che $L > M$ e sia $\varepsilon = (L - M)/2$. L'insieme degli $n$ tali che $x_n > L - \varepsilon$ e $y_n < M + \varepsilon$ appartiene a $U$, quindi non è vuoto. Per questi $n$, $y_n < x_n$, una contraddizione.
3. L'insieme degli $n$ tali che $|x_n - L| < \varepsilon$ è cofinito, quindi appartiene a $U$ per l'@exr:club-finite-principal. La successione $(-1)^n$ ha limite $1$ lungo ogni $U$ che contiene i numeri pari, e $-1$ lungo gli altri. La Sezione 9.2 mostra che esistono entrambi i tipi.
:::

::: solution exr:club-count-filters
1. Il programma trova $0, 1, 3, 7, 15$ filtri e $0, 1, 2, 3, 4$ ultrafiltri.
2. Senza il criterio sulle intersezioni, il programma conta le famiglie che contengono $S$, escludono $\emptyset$ e sono chiuse per sovrainsieme. Ne trova $0, 1, 4, 18$ e $166$. Sono le famiglie di sottoinsiemi chiuse verso l'alto, diverse dalla famiglia vuota e da $\mathcal{P}(S)$.
3. Per $S = \{0, 1\}$ le famiglie sono $\{S\}$, $\{S, \{0\}\}$, $\{S, \{1\}\}$ e $\{S, \{0\}, \{1\}\}$. L'ultima non è un filtro, poiché $\{0\} \cap \{1\} = \emptyset$.
:::

::: solution exr:club-ultrafilter-exists
Una famiglia $\mathcal{B}$ sta in $\mathcal{T}$ se e solo se ogni sottofamiglia finita di $\mathcal{B}$ sta in $\mathcal{T}$: la proprietà dell'intersezione finita di $F \cup \mathcal{B}$ riguarda un numero finito di elementi di $\mathcal{B}$ alla volta. Quindi $\mathcal{T}$ ha carattere finito. Contiene $\emptyset$, poiché $F$ ha la proprietà dell'intersezione finita. Per il lemma di Tukey ha un elemento massimale $\mathcal{B}$.

Aggiungere $F$, o l'intersezione di due elementi di $\mathcal{B}$, o un sovrainsieme di un elemento, conserva la proprietà dell'intersezione finita di $F \cup \mathcal{B}$. Per la massimalità, $\mathcal{B}$ contiene $F$ ed è chiuso per intersezioni e sovrainsiemi. Contiene $S$ e non $\emptyset$, quindi è un filtro. Sia $A \subseteq S$. Se $\mathcal{B} \cup \{A\} \notin \mathcal{T}$, allora qualche $B \in \mathcal{B}$ ha $B \cap A = \emptyset$, quindi $B \subseteq S \setminus A$ e $S \setminus A \in \mathcal{B}$. Se $\mathcal{B} \cup \{A\} \in \mathcal{T}$, allora $A \in \mathcal{B}$ per la massimalità. Quindi $\mathcal{B}$ è un ultrafiltro.
:::

::: solution exr:club-ramsey
1. Sia $X_0 = \omega$. Dato un $X_k$ infinito, sia $h_k = \min X_k$. Tra i due insiemi $\{m \in X_k : m > h_k, c(h_k, m) = i\}$ per $i = 0, 1$, almeno uno è infinito. Sia $i_k$ uguale a $0$ se il primo è infinito e $1$ altrimenti, e sia $X_{k+1}$ l'insieme corrispondente a $i_k$. Non si fa alcuna scelta. Un colore $i$ coincide con $i_k$ per infiniti valori di $k$. Sia $H$ l'insieme dei $h_k$ con $i_k = i$. Se $j < k$, allora $h_k \in X_k \subseteq X_{j+1}$, quindi $c(h_j, h_k) = i_j = i$.
2. Nella dimostrazione del @thm:club-ramsey, gli insiemi $R^0_n, \dots, R^{r-1}_n$ formano una partizione di un insieme di $U$, quindi esattamente uno appartiene a $U$, per l'@exr:club-ultrafilter-char. Il resto della dimostrazione è lo stesso, con $r$ insiemi $\{n : f(n) = i\}$.
3. Colora la coppia $n < m$ con $0$ se $x_n < x_m$ e con $1$ se $x_n > x_m$. Un insieme omogeneo infinito elenca gli indici di una sottosuccessione crescente o decrescente.
:::

::: solution exr:club-fodor
Sia $C$ un club disgiunto da $S$, e sia $f(\alpha) = \sup (C \cap \alpha)$ per $\alpha \in S$, con $\sup \emptyset = 0$. Allora $f(\alpha) \le \alpha$. Supponiamo che $f(\alpha) = \alpha > 0$. Un estremo superiore di ordinali sotto un successore $\gamma + 1$ è al più $\gamma$, quindi $\alpha$ è un limite. Allora $\alpha \in C$, poiché $C$ è chiuso, ma $\alpha \in S$. Quindi $f$ è regressiva. Sia $\gamma < \kappa$, e sia $c$ l'elemento minimo di $C$ maggiore di $\gamma$. Se $f(\alpha) = \gamma$, allora nessun punto di $C$ appartiene a $(\gamma, \alpha)$, quindi $\alpha \le c$. Quindi l'insieme degli $\alpha$ con $f(\alpha) = \gamma$ è limitato superiormente da $c + 1$, e non è stazionario per l'@exr:club-stationary-unbounded.
:::

::: solution exr:club-ulam
Sia $U$ un ultrafiltro di questo tipo su $\lambda^+$. Come nel testo, $U$ non contiene alcun insieme di cardinalità al più $\lambda$, e se un'unione di al più $\lambda$ insiemi sta in $U$, allora uno degli insiemi sta in $U$. Ogni $\beta < \lambda^+$ ha $|\beta| \le \lambda$. Con la scelta, fissa delle iniezioni $f_\beta : \beta \to \lambda$, e sia $A_{\alpha, \nu} = \{\beta : \alpha < \beta, f_\beta(\alpha) = \nu\}$ per $\alpha < \lambda^+$ e $\nu < \lambda$. Gli insiemi in una riga sono disgiunti, e l'unione di una colonna è $\{\beta : \beta > \alpha\}$, il cui complementare ha cardinalità al più $\lambda$. Quindi per ogni $\alpha$ qualche $A_{\alpha, \nu}$ sta in $U$; sia $\nu_\alpha$ il più piccolo $\nu$. L'applicazione $\alpha \mapsto \nu_\alpha$ da $\lambda^+$ a $\lambda$ non è iniettiva. Due indici $\alpha \ne \alpha'$ con $\nu_\alpha = \nu_{\alpha'}$ danno due insiemi disgiunti in $U$, una contraddizione.
:::

::: solution exr:club-tarski
Questo è un esercizio di lettura. Scrivi ogni misura con valori $0$ e $1$ come la famiglia degli insiemi di misura $1$, come nella Sezione 9.7. Poi confronta i passi della dimostrazione con i passi della dimostrazione del @thm:club-ultrafilter-exists: dove appare una catena di filtri, e dove l'unione della catena fa da maggiorante.
:::

::: solution exr:club-fodor-paper
Questo è un esercizio di lettura. Traduci ogni ipotesi su un insieme nel linguaggio dei club e della @def:club-stationary. Poi individua dove la dimostrazione usa un'intersezione diagonale, esplicitamente o in un'altra forma, e confrontala con la @prop:club-diagonal.
:::

::: solution exr:club-ulam-paper
Questo è un esercizio di lettura. Scrivi la misura come nel @thm:club-ulam, e gli insiemi della matrice come nell'@eq:club-ulam-matrix. Verifica quali proprietà della misura usa il ragionamento: l'additività su un'infinità numerabile di insiemi, i valori sui punti e i valori $0$ e $1$.
:::

::: solution exr:club-ramsey-paper
Questo è un esercizio di lettura. Scrivi le colorazioni dell'articolo come funzioni su $[\omega]^k$, come nella Sezione 9.3. Poi confronta la costruzione dell'insieme omogeneo con la dimostrazione del @thm:club-ramsey e con la dimostrazione senza scelta dell'@exr:club-ramsey.
:::
