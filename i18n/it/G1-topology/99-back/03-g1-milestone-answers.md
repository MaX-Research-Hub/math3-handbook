---
title: Risposte alla verifica del traguardo
source: content/G1-topology/99-back/03-g1-milestone-answers.md
source_hash: "2a25fb37"
translator: agent
reviewed_by: ""
---

Queste sono le risposte alla @sec:g1-milestone-check. Dopo ogni risposta trovi tra parentesi le sezioni da rileggere. Anche una dimostrazione diversa ma corretta è valida.

## Spazi, applicazioni e costruzioni

1. Sì. Gli insiemi di $\mathcal{T}$ formano una catena, quindi ogni loro unione e ogni loro intersezione finita sta in $\mathcal{T}$, e $\emptyset$ e $X$ appartengono a $\mathcal{T}$. Gli insiemi chiusi sono i complementari $X$, $\{ b, c \}$, $\{ c \}$ e $\emptyset$. La chiusura di $\{ b \}$ è il più piccolo insieme chiuso che contiene $b$, cioè $\{ b, c \}$. La parte interna di $\{ a, c \}$ è il più grande insieme aperto che contiene, cioè $\{ a \}$. (@sec:tsp-axioms e @sec:tsp-closed.)
2. Gli intervalli $[x, x + 1)$ ricoprono $\mathbb{R}$. L'intersezione di $[a, b)$ e $[c, d)$ è vuota oppure è l'intervallo $[\max(a, c), \min(b, d))$, quindi il criterio di base è soddisfatto. Ogni intervallo aperto $(a, b)$ è l'unione degli intervalli $[x, b)$ con $a < x < b$, quindi la topologia di Sorgenfrey è più fine. L'applicazione $x \mapsto -x$ non è continua: la controimmagine dell'insieme aperto $[0, 1)$ è $(-1, 0]$, e nessun intervallo $[0, \varepsilon)$ è contenuto in $(-1, 0]$. (@sec:tsp-bases e @sec:tmap-continuity.)
3. L'applicazione $f$ è continua e suriettiva, e $f(s) = f(t)$ con $s \ne t$ vale solo per $\{ s, t \} = \{ 0, 1 \}$. Lo spazio $[0, 1]$ è compatto e $S^1$ è uno spazio di Hausdorff, quindi $f$ è un'applicazione chiusa e allora un'applicazione quoziente. Per la proprietà universale del quoziente $f$ dà una biiezione continua da $[0, 1]/{\sim}$ su $S^1$. Il quoziente è compatto, quindi questa biiezione è un omeomorfismo. (@sec:spq-quotients e @sec:tcpt-hausdorff.)
4. Nella topologia prodotto, sì: una successione converge se e solo se converge ogni coordinata, e ogni coordinata $1/n$ tende a $0$. Nella topologia box, no: il prodotto $\prod_k (-1/k, 1/k)$ è un intorno di $0$, ma $x_n$ ne resta fuori, poiché la sua $n$-esima coordinata è $1/n$. (@sec:spq-products e @sec:tych-statement.)

## Proprietà degli spazi

5. Sia $h \colon [0, 1) \to (0, 1)$ un omeomorfismo. La sua restrizione è un omeomorfismo da $(0, 1)$ su $(0, 1) \setminus \{ h(0) \}$. Il primo spazio è connesso. Il secondo è l'unione di due intervalli aperti non vuoti e disgiunti, quindi non è connesso: contraddizione. (@sec:tcon-connected e @sec:tcon-invariants.)
6. Sia $f \colon X \to Y$ una biiezione così e sia $F \subseteq X$ chiuso. Allora $F$ è compatto, $f(F)$ è compatto e un sottoinsieme compatto di uno spazio di Hausdorff è chiuso. Quindi $f$ è un'applicazione chiusa e la sua inversa è continua. L'applicazione identità da $[0, 1]$ con la topologia usuale su $[0, 1]$ con la topologia indiscreta è continua e biettiva, ma non è un omeomorfismo. (@sec:tcpt-hausdorff.)
7. È $\mathbb{N} \cup \{ \infty \}$, dove gli insiemi aperti che contengono $\infty$ sono quelli il cui complementare è finito. L'applicazione $n \mapsto 1/n$, $\infty \mapsto 0$ è un omeomorfismo su $\{ 1/n : n \ge 1 \} \cup \{ 0 \}$. Per $\mathbb{Q}$, un intorno di $\infty$ ha la forma $\mathbb{Q}^* \setminus K$ con $K$ compatto. Un intorno $U$ di $0$ disgiunto da questo è contenuto in $K$. Un sottoinsieme compatto di $\mathbb{Q}$ ha interno vuoto, quindi un $U$ così non esiste, e $0$ e $\infty$ non hanno intorni disgiunti. (@sec:tcpt-local.)
8. Il piano è separabile, poiché $\mathbb{Q}^2$ è denso, e la sua antidiagonale $\{ (x, -x) \}$ è chiusa e discreta come sottospazio, con $\mathfrak{c}$ punti. Il lemma di Jones dice che in uno spazio separabile e normale un insieme così ha meno di $\mathfrak{c}$ punti. Quindi il piano non è normale, e il prodotto di due spazi normali può non essere normale. (@sec:sax-normal e @sec:sax-products.)
9. In uno spazio normale, per insiemi chiusi disgiunti $A$ e $B$ esiste una funzione continua $f \colon X \to [0, 1]$ con $f = 0$ su $A$ e $f = 1$ su $B$. Gli insiemi $f^{-1}([0, 1/3])$ e $f^{-1}([2/3, 1])$ sono chiusi e disgiunti. Contengono gli insiemi aperti $f^{-1}([0, 1/3))$ e $f^{-1}((2/3, 1])$, che contengono $A$ e $B$. (@sec:ury-lemma.)

## Convergenza e il traguardo

10. Una successione $(\alpha_n)$ di ordinali numerabili ha estremo superiore numerabile $\alpha < \omega_1$. Allora $(\alpha, \omega_1]$ è un intorno di $\omega_1$ che non contiene nessun termine della successione. L'insieme $[0, \omega_1)$ con il suo ordine è un insieme diretto, e la rete $x_\alpha = \alpha$ converge a $\omega_1$: ogni intorno contiene un intervallo $(\beta, \omega_1]$, che contiene $x_\alpha$ per ogni $\alpha > \beta$. (@sec:fil-sequences e @sec:fil-nets.)
11. Uno spazio è compatto se e solo se ogni suo ultrafiltro converge. Sia $\mathcal{U}$ un ultrafiltro su $\prod_i X_i$ con ogni $X_i$ compatto. Ogni immagine $p_i(\mathcal{U})$ è un ultrafiltro su $X_i$, quindi converge a un certo $x_i$. Un filtro su un prodotto converge a $x$ se e solo se la sua immagine in ogni fattore converge a $x_i$. Quindi $\mathcal{U}$ converge a $x = (x_i)$ e il prodotto è compatto. La dimostrazione usa le immagini degli ultrafiltri e la convergenza in un prodotto. (@sec:fil-ultrafilters, @sec:tych-statement e @sec:tych-proof.)
12. Il criterio della Domanda 11 usa il lemma sugli ultrafiltri: ogni filtro è contenuto in un ultrafiltro. Questo viene dal lemma di Zorn. La dimostrazione sceglie anche un limite $x_i$ in ogni fattore. Il teorema di Kelley dice che il teorema di Tychonoff implica l'assioma di scelta. Per gli spazi compatti di Hausdorff i limiti sono unici, quindi la dimostrazione non sceglie limiti, e questo caso è equivalente al lemma sugli ultrafiltri, che è più debole dell'assioma di scelta. (@sec:tych-choice.)

## Metriche e spazi di applicazioni

13. Uno spazio separabile metrizzabile è secondo numerabile. La retta di Sorgenfrey è separabile e non è secondo numerabile, quindi non è metrizzabile. Quindi nel teorema di metrizzazione di Urysohn l'ipotesi «secondo numerabile» non può essere sostituita con «primo numerabile e separabile», nemmeno per uno spazio regolare. (@sec:metz-question, @sec:metz-urysohn e @sec:sax-countability.)
14. Gli irrazionali sono l'intersezione degli insiemi aperti $\mathbb{R} \setminus \{ q \}$ con $q \in \mathbb{Q}$, un insieme $G_\delta$ dello spazio completo $\mathbb{R}$, quindi sono completamente metrizzabili. Se $\mathbb{Q} = \bigcap_n U_n$ con $U_n$ aperti, ogni $U_n$ è denso. Insieme agli aperti densi $\mathbb{R} \setminus \{ q \}$ formano una famiglia numerabile di aperti densi con intersezione vuota, e questo contraddice il teorema di Baire. (@sec:cplt-gdelta e @sec:cplt-baire.)
15. Per $f, g \in C(X, \mathbb{R}^n)$, l'applicazione $H(x, t) = (1 - t) f(x) + t g(x)$ è un'omotopia, quindi $t \mapsto H_t$ è un cammino da $f$ a $g$. Sì: la famiglia è puntualmente limitata da $1$, e $|\sin(y + c) - \sin(x + c)| \le |y - x|$, quindi è equicontinua, e per il teorema di Ascoli la chiusura è compatta. (@sec:fsp-evaluation e @sec:fsp-ascoli.)
