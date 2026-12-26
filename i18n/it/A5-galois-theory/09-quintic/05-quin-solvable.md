---
title: Equazioni di quinto grado risolubili
source: content/A5-galois-theory/09-quintic/05-quin-solvable.md
source_hash: "b4001dfb"
translator: agent
reviewed_by: ""
---

Alcuni polinomi di quinto grado su $\mathbb{Q}$ sono risolubili per radicali. Uno di questi è $x^5 - 2$, con gruppo $F_{20}$ (@prop:kumm-x5-minus-2). Questa sezione determina tutti i gruppi che un polinomio irriducibile di quinto grado può avere e ne deduce quali sono risolubili.

## Sottogruppi transitivi

::: definition def:quin-transitive-subgroup (Sottogruppo transitivo)
Un sottogruppo $G$ di $S_n$ è un **sottogruppo transitivo** quando agisce transitivamente su $\{1, \dots, n\}$: per ogni $i$ e $j$ esiste un $\sigma \in G$ tale che $\sigma(i) = j$.
:::

::: lean def:quin-transitive-subgroup
:::

Il gruppo di Galois di un polinomio irriducibile di grado $n$ è un sottogruppo transitivo di $S_n$, una volta numerate le radici (@prop:ftgt-transitive). Cambiando la numerazione delle radici si sostituisce a $G$ un suo coniugato $\pi G \pi^{-1}$, quindi il gruppo di un polinomio è definito a meno di coniugio in $S_n$.

Per dare un nome ai sottogruppi di $S_5$, numeriamo i punti $0, 1, 2, 3, 4$ e li leggiamo come elementi di $\mathbb{Z}/5$. Le applicazioni $k \mapsto ak + b$ con $a \in (\mathbb{Z}/5)^\times$ e $b \in \mathbb{Z}/5$ formano un gruppo $F_{20}$ di ordine 20. Contiene questi sottogruppi:

- le traslazioni $k \mapsto k + b$, un gruppo ciclico $C_5$ generato da $(0\ 1\ 2\ 3\ 4)$;
- le applicazioni $k \mapsto \pm k + b$, un gruppo diedrale $D_5$ di ordine 10, le simmetrie di un pentagono regolare con vertici $0, \dots, 4$;
- tutto $F_{20}$, generato dalle traslazioni e da $k \mapsto 2k$, che è il 4-ciclo $(1\ 2\ 4\ 3)$.

::: theorem thm:quin-transitive-s5 (I sottogruppi transitivi di $S_5$) {lean="none: the statement is a classification of subgroups of S_5 up to conjugacy, a computation left to a later pass"}
Ogni sottogruppo transitivo di $S_5$ è coniugato a esattamente uno tra $C_5$, $D_5$, $F_{20}$, $A_5$ e $S_5$, di ordini 5, 10, 20, 60 e 120. I primi tre sono risolubili, mentre $A_5$ e $S_5$ non lo sono.
:::

::: proof
Sia $G$ transitivo. L'orbita di 0 ha 5 punti, quindi 5 divide $\lvert G\rvert$ per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer). Poiché 25 non divide 120, un 5-sottogruppo di Sylow $P$ di $G$ ha ordine 5 ed è generato da un 5-ciclo. Coniugando $G$, possiamo assumere $P = C_5$. Per il terzo teorema di Sylow (@thm:syl-third), il numero $n_5$ dei 5-sottogruppi di Sylow di $G$ è $1 \bmod 5$ e divide $\lvert G\rvert/5$, un divisore di 24. Quindi $n_5$ vale 1 oppure 6.

Supponiamo che $n_5 = 1$. Allora $P$ è normale in $G$, quindi $G$ è contenuto nel normalizzatore $N$ di $P$ in $S_5$. Il gruppo $S_5$ ha 24 5-cicli, quattro in ciascun sottogruppo di ordine 5, quindi ha 6 di questi sottogruppi. Sono tutti coniugati (@thm:syl-second), quindi $N$ ha indice 6 e ordine 20. Coniugando una traslazione con $k \mapsto ak + b$ si ottiene una traslazione, quindi $F_{20} \subseteq N$, e dagli ordini segue che $N = F_{20}$. Il quoziente $F_{20}/C_5$ è ciclico di ordine 4, generato dall'immagine di $k \mapsto 2k$. Quindi i sottogruppi compresi tra $C_5$ e $F_{20}$ sono $C_5$, $D_5$ e $F_{20}$, di indice 4, 2 e 1.

Supponiamo che $n_5 = 6$. Allora 6 divide $\lvert G\rvert$, poiché $n_5$ è un indice in $G$. Insieme a 5, questo dà $30 \mid \lvert G\rvert$, quindi $\lvert G\rvert$ vale 30, 60 o 120. Un sottogruppo di ordine 60 ha indice 2, quindi è normale, ed è $A_5$ (@cor:alt-normal-sn). Se $\lvert G\rvert = 30$, allora $G \cap A_5$ ha ordine 30 o 15. L'ordine 30 dà indice 2 in $A_5$, e un sottogruppo normale del gruppo semplice $A_5$ (@thm:alt-a5-simple) non può avere indice 2. Un gruppo di ordine 15 è ciclico per i teoremi di Sylow, e $A_5$ non ha elementi di ordine 15. Quindi $\lvert G\rvert = 30$ è impossibile.

I cinque gruppi hanno ordini diversi, quindi non ce ne sono due coniugati tra loro. In $F_{20}$ la catena $\{e\} \subseteq C_5 \subseteq F_{20}$ ha quozienti abeliani $C_5$ e $C_4$, quindi $F_{20}$ e i suoi sottogruppi sono risolubili. I gruppi $A_5$ e $S_5$ non sono risolubili (@thm:solv-sn).
:::

La @fig:quin-s5-transitive rappresenta i cinque gruppi con i gradi sul campo generato da una radice. Se $\alpha$ è una radice e $G$ è il gruppo, il campo $\mathbb{Q}(\alpha)$ ha grado 5, e il campo di spezzamento $L$ ha grado $\lvert G\rvert$, quindi $[L : \mathbb{Q}(\alpha)]$ vale 1, 2, 4, 12 o 24.

::: figure fig:quin-s5-transitive {fig=a5-quin-s5-transitive width=0.9}
I cinque sottogruppi transitivi di $S_5$ a meno di coniugio, ordinati per inclusione. Accanto a ciascun gruppo sono indicati il suo ordine e il grado $[L : \mathbb{Q}(\alpha)]$ per un polinomio con quel gruppo. I tre gruppi ombreggiati sono contenuti in $F_{20}$ e sono risolubili. $A_5$ e $S_5$ non lo sono.
:::

::: proposition prop:quin-f20-solvable (Equazioni di quinto grado risolubili) {lean="none: the statement needs Galois's criterion in both directions, and Mathlib proves only one"}
Sia $f \in \mathbb{Q}[x]$ irriducibile di grado 5. Allora $f$ è risolubile per radicali esattamente quando il suo gruppo di Galois è coniugato a un sottogruppo di $F_{20}$.
:::

::: proof
Per il @thm:kumm-criterion, $f$ è risolubile per radicali esattamente quando il suo gruppo $G$ è risolubile. Per il @thm:quin-transitive-s5, $G$ è coniugato a uno di cinque gruppi, e quelli risolubili sono $C_5$, $D_5$ e $F_{20}$, cioè quelli contenuti in $F_{20}$.
:::

## Tre esempi risolubili

Il polinomio $x^5 - 2$ ha gruppo $F_{20}$, il caso risolubile più grande (@prop:kumm-x5-minus-2). Le sue radici sono $\alpha\zeta^k$ con $\alpha = \sqrt[5]{2}$ e $\zeta = e^{2\pi i/5}$. Numeriamo la radice $\alpha\zeta^k$ con $k \in \mathbb{Z}/5$. L'automorfismo con $\alpha \mapsto \alpha\zeta^b$ e $\zeta \mapsto \zeta^a$ manda la radice $k$ nella radice $ak + b$, un elemento di $F_{20}$.

Il polinomio $h = x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ ha le cinque radici reali $c_k = 2\cos(2\pi k/11)$ per $k = 1, \dots, 5$. È il polinomio minimo di $c_1 = \zeta_{11} + \zeta_{11}^{-1}$ su $\mathbb{Q}$, dove $\zeta_{11} = e^{2\pi i/11}$. Il suo campo di spezzamento $\mathbb{Q}(c_1)$ è il sottocampo reale del campo ciclotomico $\mathbb{Q}(\zeta_{11})$, di grado 5, e il suo gruppo è il quoziente di $(\mathbb{Z}/11)^\times$ per $\{\pm 1\}$. Tale quoziente è ciclico di ordine 5, quindi il gruppo di $h$ è $C_5$. L'automorfismo $\zeta_{11} \mapsto \zeta_{11}^2$ manda $c_k$ in $c_{2k}$, con $c_{-k} = c_k$. Quindi sposta gli indici secondo $1 \to 2 \to 4 \to 3 \to 5 \to 1$, un 5-ciclo (@fig:quin-cos11).

::: figure fig:quin-cos11 {fig=a5-quin-cos11 width=0.95}
Il polinomio $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$. A sinistra: il suo grafico con le cinque radici reali $2\cos(2\pi k/11)$. A destra: le radici undicesime dell'unità, accoppiate dal coniugio complesso, con $c_k = \zeta^k + \zeta^{-k}$ per $\zeta = e^{2\pi i/11}$. L'applicazione $\zeta \mapsto \zeta^2$ permuta ciclicamente le cinque coppie come $1 \to 2 \to 4 \to 3 \to 5$.
:::

Il terzo esempio è $f = x^5 - 5x + 12$. È irriducibile, poiché $f(x - 2) = x^5 - 10x^4 + 40x^3 - 80x^2 + 75x - 10$ soddisfa il criterio di Eisenstein con $p = 5$. Ha una radice reale, vicina a $-1.8421$, e due coppie di radici non reali. Il suo discriminante (@def:cgal-discriminant) è $64\,000\,000 = 8000^2$, un quadrato, e il suo gruppo è $D_5$, come mostrano il discriminante e la risolvente di sesto grado nell'@ex:cgal-sextic-four. Quindi questo polinomio è risolubile per radicali, anche se per scrivere le radici serve una pagina di radicali annidati.

Qui il coniugio è un prodotto di due trasposizioni. Con un 5-ciclo genera $D_5$, non $S_5$. Quindi l'ipotesi «esattamente due radici non reali» nel @thm:quin-prime-two-nonreal è necessaria.

## Il criterio di Galois

Galois diede un criterio per i gradi primi che non nomina i gruppi [@galois1846]. Noi lo dimostriamo per il grado 5.

::: theorem thm:quin-galois-prime (Il criterio di Galois per il grado 5) {lean="none: the statement needs Galois's criterion in both directions, and Mathlib proves only one"}
Sia $f \in \mathbb{Q}[x]$ irriducibile di grado 5, con campo di spezzamento $L$. Le seguenti condizioni sono equivalenti.
1. $f$ è risolubile per radicali su $\mathbb{Q}$.
2. $L = \mathbb{Q}(\alpha, \beta)$ per due radici distinte qualsiasi $\alpha$ e $\beta$ di $f$.
3. $L = \mathbb{Q}(\alpha, \beta)$ per qualche coppia di radici distinte $\alpha$ e $\beta$ di $f$.
:::

::: proof
Sia $G$ il gruppo, che agisce sulle radici. Supponiamo (1). Per la @prop:quin-f20-solvable possiamo numerare le radici con $\mathbb{Z}/5$ in modo che $G \subseteq F_{20}$. Un'applicazione $k \mapsto ak + b$ con due punti fissi $k \neq l$ soddisfa $a(k - l) = k - l$, quindi $a = 1$, e di conseguenza $b = 0$. Quindi solo l'identità di $G$ fissa due radici. Per il teorema fondamentale (@thm:ftgt-fundamental), il sottogruppo di $G$ che fissa $\mathbb{Q}(\alpha, \beta)$ è l'insieme degli elementi che fissano $\alpha$ e $\beta$, che è $\{e\}$. Quindi $\mathbb{Q}(\alpha, \beta) = L$, che è la condizione (2).

L'enunciato (2) implica immediatamente (3). Supponiamo (3). Allora $[L : \mathbb{Q}] = [\mathbb{Q}(\alpha, \beta) : \mathbb{Q}(\alpha)]\,[\mathbb{Q}(\alpha) : \mathbb{Q}] \le 4 \cdot 5 = 20$, poiché $\beta$ è una radice di $f/(x - \alpha)$, di grado 4 su $\mathbb{Q}(\alpha)$. Quindi $\lvert G\rvert \le 20$, e per il @thm:quin-transitive-s5 il gruppo è $C_5$, $D_5$ o $F_{20}$ a meno di coniugio. In ogni caso è risolubile, cioè vale (1).
:::

Per $x^5 - 4x + 2$ il campo $\mathbb{Q}(\alpha, \beta)$ ha grado 20, mentre $L$ ha grado 120. Nel caso risolubile, ogni radice è una funzione razionale di due altre radici qualsiasi. Galois dimostrò lo stesso risultato per ogni grado primo $p$, con $F_{20}$ sostituito dal gruppo delle applicazioni $k \mapsto ak + b$ su $\mathbb{Z}/p$, di ordine $p(p - 1)$.

::: check chk:quin-solvable
1. Elenca gli elementi di $D_5$ come applicazioni $k \mapsto \pm k + b$ di $\mathbb{Z}/5$, e scrivi $k \mapsto -k$ in notazione ciclica.
2. Perché $S_4$, che agisce su $\{1, 2, 3, 4\}$ all'interno di $S_5$, non è un sottogruppo transitivo di $S_5$?
3. Il gruppo di un polinomio irriducibile di quinto grado ha ordine 10. Il polinomio è risolubile per radicali? Vale $L = \mathbb{Q}(\alpha, \beta)$ per due radici?
:::
