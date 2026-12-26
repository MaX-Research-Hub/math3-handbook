---
title: Applicazioni multilineari
source: content/A2-advanced-linear-algebra/12-exterior-algebra/01-wedge-multilinear.md
source_hash: "d19d02ce"
translator: agent
reviewed_by: ""
---

Il Capitolo 11 ha trasformato le applicazioni di due vettori in applicazioni lineari. Il determinante di una matrice $n \times n$ è un'applicazione di $n$ vettori, le sue colonne, e il prodotto misto $u \cdot (v \times w)$ di A1 è un'applicazione di tre. Questa sezione dà la nozione generale e poi la classe speciale di applicazioni che contiene il determinante.

::: definition def:wedge-multilinear (Applicazione multilineare)
Siano $V_1, \dots, V_k$ e $W$ spazi vettoriali su un campo $F$. Un'applicazione $f : V_1 \times \dots \times V_k \to W$ è un'**applicazione multilineare**, o applicazione $k$-lineare, se è lineare in ogni argomento quando gli altri argomenti sono fissati: per ogni $i$,
$$ f(\dots, v_i + v_i', \dots) = f(\dots, v_i, \dots) + f(\dots, v_i', \dots), \qquad f(\dots, c\, v_i, \dots) = c\, f(\dots, v_i, \dots), $$
dove i puntini indicano gli stessi vettori in tutti i membri. Quando $W = F$, un'applicazione multilineare è una forma multilineare. Quando tutti i $V_i$ sono uno stesso spazio $V$, scriviamo $V^k$ per $V \times \dots \times V$.
:::

::: lean def:wedge-multilinear
:::

Un'applicazione bilineare della @def:tp-bilinear è un'applicazione 2-lineare. Ecco altri esempi, ciascuno su un campo $F$.

::: example ex:wedge-multilinear-maps (Applicazioni multilineari)
1. Per i funzionali lineari $\varphi_1, \dots, \varphi_k$ su $V$, l'applicazione $(v_1, \dots, v_k) \mapsto \varphi_1(v_1) \varphi_2(v_2) \cdots \varphi_k(v_k)$ è una forma $k$-lineare su $V^k$.
2. Il determinante della matrice con colonne $v_1, \dots, v_n$ è una forma $n$-lineare su $(F^n)^n$. Questa è la prima regola della @def:determinant, applicata alla trasposta (@prop:det-transpose).
3. L'applicazione $(u, v) \mapsto u \otimes v$ del Capitolo 11 è bilineare, e $(v_1, \dots, v_k) \mapsto v_1 \otimes \dots \otimes v_k$ è $k$-lineare con valori nel prodotto tensoriale $V_1 \otimes \dots \otimes V_k$.
:::

L'ultimo esempio è quello universale. La costruzione della @sec:tp-construction funziona per $k$ fattori senza modifiche. Ogni applicazione $k$-lineare $f$ su $V_1 \times \dots \times V_k$ si scrive $L(v_1 \otimes \dots \otimes v_k)$ per esattamente un'applicazione lineare $L$, e i tensori $e^{(1)}_{i_1} \otimes \dots \otimes e^{(k)}_{i_k}$ dei vettori di base formano una base. Quindi le forme $k$-lineari su $V^k$, con $\dim V = n$, formano uno spazio di dimensione $n^k$.

## Applicazioni alternanti

Il determinante ha altre due proprietà: è nullo quando due colonne sono uguali, e cambia segno quando due colonne si scambiano di posto. A1 ha preso la prima come regola e ha dedotto la seconda. Noi facciamo lo stesso.

::: definition def:wedge-alternating (Applicazione alternante)
Un'applicazione $k$-lineare $f : V^k \to W$ è **alternante** se $f(v_1, \dots, v_k) = 0$ ogni volta che $v_i = v_j$ per un certo $i \ne j$.
:::

::: lean def:wedge-alternating
:::

::: proposition prop:wedge-alternating-rules (Regole per le applicazioni alternanti)
Sia $f : V^k \to W$ un'applicazione alternante.

1. Se due argomenti si scambiano di posto, $f$ cambia segno: $f(\dots, v_j, \dots, v_i, \dots) = -f(\dots, v_i, \dots, v_j, \dots)$.
2. Per ogni permutazione $\sigma$ di $\{1, \dots, k\}$, $f(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = \operatorname{sgn} \sigma \; f(v_1, \dots, v_k)$.
3. Se si aggiunge un multiplo di un argomento a un altro, $f$ non cambia.
4. Se $v_1, \dots, v_k$ sono linearmente dipendenti, allora $f(v_1, \dots, v_k) = 0$.
:::

::: proof
Per la parte 1, scriviamo solo le posizioni $i$ e $j$ e poniamo $v_i + v_j$ in entrambe. L'applicazione è alternante, quindi questo dà 0, e la linearità in ciascuna delle due posizioni dà
$$ 0 = f(v_i + v_j, v_i + v_j) = f(v_i, v_i) + f(v_i, v_j) + f(v_j, v_i) + f(v_j, v_j) = f(v_i, v_j) + f(v_j, v_i) . $$
Per la parte 2, scriviamo $\sigma$ come prodotto di trasposizioni. Ciascuna cambia il segno per la parte 1, e il numero di trasposizioni è pari esattamente quando $\operatorname{sgn} \sigma = 1$ (@def:permutation-sign). Per la parte 3, $f(\dots, v_i + c v_j, \dots, v_j, \dots) = f(\dots, v_i, \dots, v_j, \dots) + c f(\dots, v_j, \dots, v_j, \dots)$, e l'ultimo termine è 0. Per la parte 4, uno dei vettori, diciamo $v_i$, è una combinazione $\sum_{j \ne i} c_j v_j$ degli altri. La linearità nella posizione $i$ dà $f(v_1, \dots, v_k) = \sum_{j \ne i} c_j f(\dots, v_j, \dots)$, dove $v_j$ occupa la posizione $i$, e ogni termine ha $v_j$ in due posizioni, quindi è 0.
:::

::: lean prop:wedge-alternating-rules
:::

La @fig:wedge-dependent mostra la parte 4 per il volume nello spazio: quando il terzo spigolo di un parallelepipedo cade nel piano degli altri due, il parallelepipedo è piatto. La parte 4 dice anche che un'applicazione $k$-lineare alternante su uno spazio di dimensione $n < k$ è nulla, poiché $k$ vettori in uno spazio di questo tipo sono sempre dipendenti.

::: figure fig:wedge-dependent {fig=a2-wedge-dependent width=0.95}
I parallelepipedi con $u = (1.4, 0, 0)$, $v = (0.4, 1.3, 0)$ e $w = (0.3, 0.4, h)$ per $h = 1.2$, $0.6$ e $0$. Il determinante $\det[u \; v \; w] = 1.82 h$ è una forma alternante dei tre spigoli. In (c) i tre vettori sono complanari, quindi dipendenti, e il volume è 0.
:::

::: pitfall pit:wedge-antisymmetric (I cambi di segno non danno applicazioni alternanti in caratteristica 2)
Un'applicazione $k$-lineare con la proprietà della parte 1 si dice antisimmetrica. Se $1 + 1 \ne 0$ in $F$, essa è alternante, poiché $f(v, v) = -f(v, v)$ dà $2 f(v, v) = 0$. Su $\mathbb{F}_2$ la forma $f(x, y) = x_1 y_1$ è antisimmetrica, perché $-1 = 1$, ma $f(e_1, e_1) = 1$. Ecco perché la @def:wedge-alternating chiede che la forma sia nulla su argomenti uguali, e non un cambio di segno.
:::

## Il determinante come forma alternante

Le forme $n$-lineari alternanti su $F^n$ sono tutte multipli di una di esse. È il teorema di unicità di A1 in una nuova forma.

::: proposition prop:wedge-top-forms (Forme alternanti di $n$ vettori in $F^n$)
Sia $D$ una forma $n$-lineare alternante su $(F^n)^n$. Allora $D(v_1, \dots, v_n) = D(e_1, \dots, e_n) \det[v_1 \; \cdots \; v_n]$ per ogni $v_1, \dots, v_n$. Quindi queste forme costituiscono uno spazio di dimensione 1, generato dal determinante.
:::

::: proof
Scriviamo $v_j = \sum_i a_{ij} e_i$. Sviluppiamo $D(v_1, \dots, v_n)$ per linearità in ogni posizione:
$$ D(v_1, \dots, v_n) = \sum_{i_1, \dots, i_n} a_{i_1 1} a_{i_2 2} \cdots a_{i_n n} \, D(e_{i_1}, \dots, e_{i_n}) . $$
Un termine con due indici uguali è 0, poiché $D$ è alternante. Negli altri termini, $j \mapsto i_j$ è una permutazione $\sigma$, e la parte 2 della @prop:wedge-alternating-rules dà $D(e_{\sigma(1)}, \dots, e_{\sigma(n)}) = \operatorname{sgn} \sigma \, D(e_1, \dots, e_n)$. Quindi
$$ D(v_1, \dots, v_n) = D(e_1, \dots, e_n) \sum_{\sigma} \operatorname{sgn} \sigma \; a_{\sigma(1) 1} \cdots a_{\sigma(n) n} , $$
e la somma è il determinante della matrice $A = [a_{ij}]$ per il @thm:det-formula e la @prop:det-transpose.
:::

::: lean prop:wedge-top-forms
:::

La dimostrazione funziona su ogni campo, e mostra da dove deriva la formula con le permutazioni: gli $n^n$ termini dello sviluppo si riducono agli $n!$ termini con indici distinti. La prossima sezione trasforma questo calcolo in uno spazio.

::: check chk:wedge-multilinear
1. L'applicazione $(u, v, w) \mapsto u \cdot (v \times w)$ su $(\mathbb{R}^3)^3$ è alternante? L'applicazione $(u, v) \mapsto u \times v$ è alternante?
2. Sia $f$ una forma 3-lineare alternante con $f(e_1, e_2, e_3) = 2$. Calcola $f(e_3, e_1, e_2)$ e $f(e_1 + e_2, e_2, e_3)$.
3. Qual è la dimensione dello spazio di tutte le forme 3-lineari su $(F^2)^3$, e quella dello spazio di quelle alternanti?
:::
