---
title: Soluzioni
source: content/A3-groups/09-composition-series/solutions.md
source_hash: "768ad93f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:jh-series
1. $\mathbb{Z}/30 \supseteq \langle 2 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$, di ordini $30, 15, 5, 1$, con fattori $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/5$.
2. No. L'ultimo fattore $\langle r \rangle \cong \mathbb{Z}/4$ non è semplice, poiché ha il sottogruppo $\langle r^2 \rangle$ di ordine 2. La catena $D_4 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$ è una serie di composizione, con tre fattori $\mathbb{Z}/2$.
3. I sottogruppi normali di $S_3$ sono $\{e\}$, $A_3$ e $S_3$, quindi $A_3$ è l'unico sottogruppo normale massimale. Poiché $A_3 \cong \mathbb{Z}/3$ è semplice, $S_3 \supseteq A_3 \supseteq \{e\}$ è l'unica serie di composizione.
:::

::: answer chk:jh-theorem
1. $36 = 2^2 \cdot 3^2$, quindi i fattori sono $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/3$. Una serie divide l'ordine per $2, 2, 3, 3$ in qualche ordine, e ci sono $4!/(2! \, 2!) = 6$ ordini, quindi 6 serie di composizione.
2. $|G| = 2 \cdot 3 \cdot 2 = 12$. Una serie di composizione di lunghezza 2 non è possibile, poiché per il @thm:jh-jordan-holder ogni serie di composizione di $G$ ha lunghezza 3.
3. Se $G$ è semplice, allora $G \supseteq \{e\}$ è una serie di composizione di lunghezza 1. Se $G$ ha lunghezza di composizione 1, allora $G \supseteq \{e\}$ è una serie di composizione, quindi $G \cong G/\{e\}$ è semplice.
:::

::: answer chk:jh-refinement
1. Sia $H$ la serie di ordini $12, 3, 1$ e $K$ la serie di ordini $12, 2, 1$. I termini $H_{i,j}$ hanno ordini $12, 6, 3, 1, 1$, con fattori $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \{0\}$. I termini $K_{j,i}$ hanno ordini $12, 6, 2, 1, 1$, con fattori $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \{0\}$. Il fattore in posizione $(0, 1)$ della prima, $\mathbb{Z}/2$, corrisponde al fattore in posizione $(1, 0)$ della seconda, e il fattore $\mathbb{Z}/3$ in posizione $(1, 0)$ corrisponde al fattore in posizione $(0, 1)$.
2. Come nella dimostrazione della @prop:jh-z-no-series, l'ultimo termine $G_{n-1}$ di una serie di composizione sarebbe un sottogruppo semplice di $\mathbb{Q}$ diverso da $\{0\}$. Prendi $x \neq 0$ in esso. Allora $\langle 2x \rangle$ è un sottogruppo di $G_{n-1}$ diverso da $\{0\}$, e non contiene $x$. Quindi $G_{n-1}$ non è semplice.
3. Con queste scelte, $A^*(A \cap B) = A$, $A^*(A \cap B^*) = A \cap N$, $B^*(A \cap B) = NA$ e $B^*(A^* \cap B) = N$. Quindi il lemma afferma che $A \cap N$ è normale in $A$ e $A/(A \cap N) \cong AN/N$, che è il secondo teorema di isomorfismo.
:::

::: answer chk:jh-examples
1. $D_5$ ha i fattori $\mathbb{Z}/2$ e $\mathbb{Z}/5$. Il gruppo $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$ ha i fattori $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$, per il @cor:jh-product-factors.
2. $72 = 2^3 \cdot 3^2$, quindi ci sono $5!/(3! \, 2!) = 10$ serie di composizione.
3. $A_4 \times \mathbb{Z}/5$ ha i fattori $\mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/5$. $S_5 \times S_3$ ha i fattori $\mathbb{Z}/2, A_5, \mathbb{Z}/2, \mathbb{Z}/3$.
:::

::: answer chk:jh-simple
1. I gruppi con esattamente un fattore di composizione sono i gruppi semplici, per la terza domanda della verifica nella @sec:jh-theorem.
2. $S_5$ ha i fattori $\mathbb{Z}/2$ e $A_5$, e $\mathbb{Z}/6$ ha i fattori $\mathbb{Z}/2$ e $\mathbb{Z}/3$. Quindi $S_5 \times \mathbb{Z}/6$ ha i fattori $\mathbb{Z}/2, A_5, \mathbb{Z}/2, \mathbb{Z}/3$.
3. $\mathbb{Z}/9$ e $\mathbb{Z}/3 \times \mathbb{Z}/3$. Solo il primo ha un elemento di ordine 9.
:::

## Esercizi

::: solution exr:jh-cyclic-count
$\mathbb{Z}/105 \supseteq \langle 3 \rangle \supseteq \langle 15 \rangle \supseteq \{0\}$, di ordini $105, 35, 7, 1$, con fattori $\mathbb{Z}/3, \mathbb{Z}/5, \mathbb{Z}/7$. Poiché $105 = 3 \cdot 5 \cdot 7$, ci sono $3! = 6$ serie di composizione. Il gruppo $\mathbb{Z}/16$ ha un sottogruppo di ciascun ordine $16, 8, 4, 2, 1$, quindi ha esattamente una serie di composizione, $\mathbb{Z}/16 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \langle 8 \rangle \supseteq \{0\}$, con quattro fattori $\mathbb{Z}/2$.
:::

::: solution exr:jh-which-series
1. No. L'ultimo fattore $V \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ non è semplice.
2. Sì. I fattori sono $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$.
3. No. Il primo fattore $(\mathbb{Z}/8)/\langle 4 \rangle$ ha ordine 4, quindi non è semplice.
4. No. Il termine ripetuto dà un fattore banale, e il gruppo banale non è semplice.
:::

::: solution exr:jh-d6-series
Sia $r$ la rotazione di ordine 6. Allora $D_6 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$, di ordini $12, 6, 3, 1$, ha i fattori $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$. La serie $D_6 \supseteq \langle r \rangle \supseteq \langle r^3 \rangle \supseteq \{e\}$, di ordini $12, 6, 2, 1$, ha i fattori $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2$.
:::

::: solution exr:jh-q8-series
L'unico elemento di ordine 2 in $Q_8$ è $-1$. Quindi ogni serie di composizione termina con $\langle -1 \rangle \supseteq \{1\}$, e il termine di ordine 4 è $\langle i \rangle$, $\langle j \rangle$ o $\langle k \rangle$. Ciascuno di questi ha indice 2, quindi è normale, e contiene $\langle -1 \rangle$ con indice 2. Quindi ci sono esattamente tre serie, ciascuna con tre fattori $\mathbb{Z}/2$.
:::

::: solution exr:jh-pq-squared
$\mathbb{Z}/p^2 q$ ha un sottogruppo di ciascun ordine che divide $p^2 q$. Una serie di composizione divide l'ordine per $p, p, q$ in qualche ordine, e ci sono tre ordini. Le serie hanno ordini
$$ p^2 q, \ pq, \ q, \ 1; \qquad p^2 q, \ pq, \ p, \ 1; \qquad p^2 q, \ p^2, \ p, \ 1 . $$
Ciascuna ha due fattori $\mathbb{Z}/p$ e un fattore $\mathbb{Z}/q$, quindi sono equivalenti.
:::

::: solution exr:jh-dihedral
Le rotazioni formano un sottogruppo normale $\langle r \rangle \cong \mathbb{Z}/n$ di indice 2. Per la @prop:jh-normal-factors i fattori di $D_n$ sono quelli di $\mathbb{Z}/n$ insieme a $D_n / \langle r \rangle \cong \mathbb{Z}/2$. Poiché $30 = 2 \cdot 3 \cdot 5$, la lunghezza di composizione di $D_{30}$ è $3 + 1 = 4$.
:::

::: solution exr:jh-length-bound
Per il teorema di Lagrange $|G|$ è il prodotto degli ordini dei fattori di composizione, e ogni ordine è almeno 2. Un fattore di ordine $m$ contribuisce con $\Omega(m) \geq 1$ fattori primi a $|G|$, quindi la lunghezza è al più $\Omega(|G|)$. L'uguaglianza vale esattamente quando ogni fattore ha ordine primo, e un gruppo di ordine primo è ciclico.
:::

::: solution exr:jh-order-eight
Ogni gruppo ha ordine $2^3$, quindi ciascuno ha tre fattori $\mathbb{Z}/2$ per la @prop:jh-p-group-series. I tre gruppi abeliani non sono isomorfi per il Capitolo 8. I gruppi $D_4$ e $Q_8$ non sono abeliani, e $D_4$ ha cinque elementi di ordine 2 mentre $Q_8$ ne ha uno. Quindi i fattori di composizione non determinano il gruppo.
:::

::: solution exr:jh-abelian-finite
Un gruppo abeliano semplice $S$ è ciclico di ordine primo. Ogni sottogruppo di $S$ è normale, quindi $S = \langle g \rangle$ per ogni $g \neq e$. Il gruppo $S$ non è infinito, poiché $\langle g^2 \rangle$ sarebbe allora un sottogruppo proprio diverso da $\{e\}$. Un gruppo ciclico $\mathbb{Z}/n$ è semplice solo se $n$ è primo. Se un gruppo abeliano $G$ ha una serie di composizione, ogni fattore è abeliano e semplice, quindi finito, e $|G|$ è il prodotto degli ordini dei fattori. Viceversa, ogni gruppo finito ha una serie di composizione per la @prop:jh-existence. I gruppi $\mathbb{Z}$ e $\mathbb{Q}$ sono infiniti e abeliani.
:::

::: solution exr:jh-series-compute
1. I conteggi sono 7 per $D_4$, 3 per $A_4$ e 9 per $\mathbb{Z}/2 \times \mathbb{Z}/6$.
2. $D_4$ ha tre sottogruppi di indice 2: $\langle r \rangle$ e i due gruppi di Klein $\{e, r^2, s, r^2 s\}$ e $\{e, r^2, rs, r^3 s\}$. Ciascuno è normale. Il gruppo ciclico $\langle r \rangle$ ha un sottogruppo di indice 2, e ciascun gruppo di Klein ne ha tre. Quindi ci sono $1 + 3 + 3 = 7$ serie.
3. Gli ordini dei fattori sono $2, 2, 3$ oppure $2, 3, 2$ oppure $3, 2, 2$ in ogni serie.
:::

::: solution exr:jh-subgroup-series
1. Per $h \in H \cap G_i$ e $x \in H \cap G_{i+1}$, l'elemento $h x h^{-1}$ appartiene a $H$, e a $G_{i+1}$ poiché $G_{i+1}$ è normale in $G_i$.
2. Applica il secondo teorema di isomorfismo in $G_i$ al sottogruppo $H \cap G_i$ e al sottogruppo normale $G_{i+1}$. Poiché $(H \cap G_i) \cap G_{i+1} = H \cap G_{i+1}$, il teorema dà $(H \cap G_i)/(H \cap G_{i+1}) \cong (H \cap G_i) G_{i+1} / G_{i+1}$, un sottogruppo di $G_i / G_{i+1}$.
3. $A_5$ ha lunghezza di composizione 1, e $A_4$ ha lunghezza di composizione 3, con fattori $\mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$. Il sottogruppo $A_4$ del gruppo semplice $A_5$ non è semplice.
:::

::: solution exr:jh-quotient-series
L'applicazione $G_i \to G_i N / G_{i+1} N$, $g \mapsto g G_{i+1} N$, è suriettiva, poiché $G_i N = G_i (G_{i+1} N)$. Qui $G_{i+1} N$ è normale in $G_i N$, perché sia $G_i$ sia $N$ lo normalizzano. Il nucleo contiene $G_{i+1}$. Quindi $G_i N/G_{i+1} N$ è un quoziente del gruppo semplice $G_i/G_{i+1}$, e quindi è banale oppure isomorfo a $G_i/G_{i+1}$. Per il terzo teorema di isomorfismo è isomorfo a $(G_i N/N)/(G_{i+1} N/N)$. Rimuovendo i termini ripetuti si ottiene una serie di composizione di $G/N$. Quindi il numero di fattori non banali è la lunghezza di composizione di $G/N$, e per la @prop:jh-normal-factors il numero di quelli banali è la lunghezza di composizione di $N$.
:::

::: solution exr:jh-p-group-orders
1. Il termine $G_{n-k}$ della @prop:jh-p-group-series ha ordine $p^k$ ed è normale in $G$.
2. Sotto $H$, usa la @prop:jh-p-group-series per $H$. Sopra $H$, mostriamo per induzione su $|G|$ che un sottogruppo proprio $H$ è contenuto con indice $p$ in un sottogruppo $H'$ nel quale è normale. Sia $Z$ il centro di $G$, che non è banale (@prop:act-p-group-center). Se $Z \not\subseteq H$, allora $H$ è normale in $HZ$ e $H \subsetneq HZ$. Prendi un sottogruppo di $HZ/H$ di ordine $p$ e la sua controimmagine. Se $Z \subseteq H$, applica l'induzione a $H/Z$ in $G/Z$, e risali per il teorema di corrispondenza. Ripeti il passo fino a raggiungere $G$.
:::

::: solution exr:jh-direct-cancel
Per il @cor:jh-product-factors i fattori di $G \times K$ sono quelli di $G$ e di $K$, e quelli di $H \times K$ sono quelli di $H$ e di $K$. Per il @thm:jh-jordan-holder questi due elenchi coincidono, quindi rimuovendo i fattori di $K$ si ottiene lo stesso elenco per $G$ e $H$. Per il viceversa prendi $G = \mathbb{Z}/4$ e $H = \mathbb{Z}/2 \times \mathbb{Z}/2$. Entrambi hanno i fattori $\mathbb{Z}/2, \mathbb{Z}/2$, e $\mathbb{Z}/4 \times \mathbb{Z}/2$ ha un elemento di ordine 4 mentre $(\mathbb{Z}/2)^3$ non ne ha nessuno.
:::

::: solution exr:jh-two-maximal
Come nella dimostrazione del @thm:jh-jordan-holder, $MN = G$, e il secondo teorema di isomorfismo dà $G/M = NM/M \cong N/(M \cap N)$. L'applicazione $G \to G/M \times G/N$, $g \mapsto (gM, gN)$, è un omomorfismo con nucleo $M \cap N$. È suriettiva: dato $(aM, bN)$, scrivi $a^{-1} b = mn$ con $m \in M$ e $n \in N$, e poni $g = am = bn^{-1}$. Allora $gM = aM$ e $gN = bN$. Il primo teorema di isomorfismo completa la dimostrazione.
:::

::: solution exr:jh-chief-series
1. Se $G \neq \{e\}$, scegli un sottogruppo normale $G_1 \neq G$ di $G$ di ordine massimo. Poi scegli un sottogruppo normale $G_2$ di $G$ contenuto in $G_1$, diverso da $G_1$, di ordine massimo, e continua. Gli ordini decrescono, quindi la catena raggiunge $\{e\}$.
2. Un prodotto e un'intersezione di sottogruppi normali di $G$ sono normali in $G$.
3. Per il punto 2, i raffinamenti di due serie principali nel @thm:jh-schreier consistono di sottogruppi normali di $G$. Come nella dimostrazione del @cor:jh-any-group, un raffinamento di una serie principale mediante soli sottogruppi normali di $G$ ripete termini. Rimuovendo i fattori banali da entrambe le parti si mettono in corrispondenza i fattori delle due serie principali.
4. $S_4 \supsetneq A_4 \supsetneq V \supsetneq \{e\}$. I tre sottogruppi di ordine 2 di $V$ sono coniugati in $S_4$, quindi nessun sottogruppo normale di $S_4$ sta strettamente tra $V$ e $\{e\}$. Un sottogruppo strettamente tra $A_4$ e $V$ avrebbe un ordine che è multiplo di 4, divide 12 e sta strettamente tra 4 e 12, e non esiste un numero così. Il sottogruppo $A_4$ ha indice 2 in $S_4$. Il fattore $V \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ non è semplice.
:::

::: solution exr:jh-zassenhaus-cyclic
1. Il sottogruppo $A^*(A \cap B)$ è la somma dei sottogruppi di ordini $a^*$ e $\gcd(a, b)$, quindi ha ordine $\operatorname{lcm}(a^*, \gcd(a, b))$. Gli altri tre sottogruppi si trovano nello stesso modo.
2. Il primo quoziente ha ordine $\operatorname{lcm}(4, 30) / \operatorname{lcm}(4, 5) = 60/20 = 3$, e il secondo ha ordine $\operatorname{lcm}(5, 30)/\operatorname{lcm}(5, \gcd(4, 30)) = 30/10 = 3$.
3. Fissa un primo, e siano $\alpha^* \leq \alpha$ e $\beta^* \leq \beta$ i suoi esponenti in $a^*, a, b^*, b$. L'esponente nel primo ordine è $\max(\alpha^*, \min(\alpha, \beta)) - \max(\alpha^*, \min(\alpha, \beta^*))$. Se $\min(\alpha, \beta) \leq \max(\alpha^*, \beta^*)$, si verifica che è $0$. Altrimenti è $\min(\alpha, \beta) - \max(\alpha^*, \beta^*)$. Il secondo ordine dà lo stesso valore per simmetria, poiché la formula $\max(0, \min(\alpha, \beta) - \max(\alpha^*, \beta^*))$ non cambia quando si scambiano $\alpha$ con $\beta$ e $\alpha^*$ con $\beta^*$.
:::

::: solution exr:jh-refine-to-composition
1. Rimuovi i termini ripetuti. Per ogni passo $G_i \supsetneq G_{i+1}$, il gruppo $G_i/G_{i+1}$ ha una serie di composizione per la @prop:jh-existence. I suoi termini sono $K/G_{i+1}$ per sottogruppi $K$ tra $G_{i+1}$ e $G_i$, e il terzo teorema di isomorfismo mostra che questi $K$ danno fattori semplici, come nella dimostrazione della @prop:jh-normal-factors. Inseriscili tra $G_i$ e $G_{i+1}$.
2. Un raffinamento della serie in una serie di composizione è almeno lungo quanto la serie. Per il @thm:jh-jordan-holder la sua lunghezza è la lunghezza di composizione di $G$.
3. Per la @prop:jh-normal-factors, i fattori di $G$ sono quelli di $N$ e di $G/N$, contati con la loro molteplicità. Basta contarli.
:::
