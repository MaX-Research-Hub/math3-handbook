---
title: Soluzioni
source: content/D3-graph-theory/03-factors/solutions.md
source_hash: "0954ce0c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fctr-factors
1. Il turno 2: gli archi $5\,2$, $1\,3$ e $0\,4$.
2. Ogni arco ha un estremo in $X$ e uno in $Y$. Quindi $k \lvert X \rvert = m = k \lvert Y \rvert$, e $k \ge 1$ dà $\lvert X \rvert = \lvert Y \rvert$.
3. Un 1-fattore richiede $n$ pari. Allora ogni $r$ con $1 \le r \le n - 1$ va bene: l'unione di $r$ fattori di una 1-fattorizzazione di $K_n$ è $r$-regolare e contiene un 1-fattore.
:::

::: answer chk:fctr-petersen
1. L'ipotesi $\lvert F \rvert \le r - 1$ dà $rq - 2 \lvert F \rvert \ge rq - 2(r - 1)$. La connettività per archi dà $\lvert [K, \overline{K}] \rvert \ge r - 1$ per ogni componente dispari $K$.
2. Solo con $z'$. Ogni accoppiamento perfetto contiene il ponte, per la @prop:fctr-bridge-no-matching.
3. Per esempio $\{0\,1, 2\,3, 4\,9, 5\,7, 6\,8\}$.
:::

::: answer chk:fctr-two-factors
1. Gli archi $0 \to 1 \to 2 \to 3 \to 4 \to 5 \to 0$ danno l'accoppiamento perfetto $\{0^+ 1^-, 1^+ 2^-, \dots, 5^+ 0^-\}$ di $H$. Il suo 2-fattore è l'esagono $0\,1\,2\,3\,4\,5$.
2. Il circuito euleriano di ogni ciclo lo percorre tutto. Ogni $u^+$ e ogni $u^-$ ha allora un arco in $H$, quindi $H$ è esso stesso un accoppiamento perfetto. La dimostrazione restituisce $G$.
3. $C_1 = 6, 1, 2, 0, 3, 5, 4, 6$. È il secondo ciclo della @fig:fctr-walecki, con le corde $1\,2$, $2\,0$, $0\,3$, $3\,5$ e $5\,4$.
:::

::: answer chk:fctr-claw-free
1. $K_{2,3}$ non è privo di artigli: un vertice del lato con due vertici ha tre vicini, e questi non sono adiacenti tra loro. L'ottaedro è privo di artigli: i quattro vicini di un vertice formano un 4-ciclo, e tra tre vertici qualsiasi di un 4-ciclo ce ne sono due adiacenti.
2. La nuova componente ha $1$ vertice per $s$, un numero dispari di vertici da ciascuna delle $a$ componenti dispari, e un numero pari dalle altre. Quindi la sua dimensione ha la parità di $1 + a$.
3. Il grafo di Petersen non ha triangoli, quindi i tre vicini di un vertice non sono adiacenti a due a due e formano con esso un artiglio. La @fig:fctr-every-edge mostra un accoppiamento perfetto.
:::

::: answer chk:fctr-f-factor
1. $4m - n = 60 - 10 = 50$: ogni vertice dà tre vertici esterni e due interni.
2. Non ci sono vertici interni. $G_f$ è un insieme di $m$ disgiunti sugli archi, uno per ogni arco di $G$, ed è esso stesso un accoppiamento perfetto. L'$f$-fattore è $G$ stesso.
3. No. La somma 14 è pari, ma per $k = 2$ la condizione diventa $8 \le 2 + 2 + 1 + 1 = 6$.
:::

## Esercizi

::: solution exr:fctr-small
1. Per $K_4$: $\{01, 23\}$, $\{02, 13\}$, $\{03, 12\}$. Per $K_{3,3}$ con lati $a_0, a_1, a_2$ e $b_0, b_1, b_2$: il fattore $F_t = \{a_i b_{i+t}\}$, con indici modulo 3, per $t = 0, 1, 2$.
2. Un 2-fattore è un insieme di cicli di lunghezza almeno 3 che coprono tutti i 5 vertici, e $5$ non è somma di due lunghezze così. Quindi è un 5-ciclo. La costruzione di Walecki con $k = 2$ dà i cicli $4\,0\,1\,3\,2$ e $4\,1\,2\,0\,3$.
3. Gli accoppiamenti perfetti di $K_4$ sono i tre della parte 1. Il triangolo $012$ contiene $01$, $02$ e $12$, un arco ciascuno.
:::

::: solution exr:fctr-figures
1. `Walecki(3)` restituisce $6\,0\,1\,5\,2\,4\,3$, $\ 6\,1\,2\,0\,3\,5\,4$ e $6\,2\,3\,1\,4\,0\,5$, i tre cicli della figura.
2. Il risultato dipende dal circuito euleriano e dall'accoppiamento che i programmi trovano, quindi può differire dalla figura. In tutti i casi il programma restituisce due fattori 2-regolari che si dividono i 12 archi.
3. Con $f(v) = 1$ il risultato è un accoppiamento perfetto con 5 archi. Con $f(v) = 2$ è un 2-fattore con 10 archi. Il grafo di Petersen non ha cicli hamiltoniani, quindi il 2-fattore è composto da due 5-cicli.
:::

::: solution exr:fctr-claw-check
Il ciclo $C_n$, il grafo completo $K_n$ e $K_{2,2} = C_4$ sono privi di artigli: in un ciclo ogni vertice ha solo due vicini, e in $K_n$ tutti i vicini sono adiacenti. Il cubo $Q_3$ non lo è: è bipartito, quindi i tre vicini di un vertice non sono adiacenti a due a due. Il grafo delle linee di $K_4$ è l'ottaedro, che è privo di artigli, come ogni grafo delle linee.
:::

::: solution exr:fctr-count-k6
Ogni 1-fattorizzazione ha esattamente un fattore che contiene $01$. Questo fattore è $01$ insieme a un accoppiamento perfetto di $K_4$ su $\{2, 3, 4, 5\}$, quindi ci sono tre scelte. Per simmetria puoi prendere $\{01, 23, 45\}$. Il resto è l'ottaedro con le coppie opposte $\{0, 1\}$, $\{2, 3\}$ e $\{4, 5\}$.

Il fattore dell'ottaedro per $02$ è $\{02, 14, 35\}$ oppure $\{02, 15, 34\}$. Lo scambio tra 4 e 5 trasforma l'uno nell'altro, quindi prendi il primo. Il fattore per $03$ deve evitare $14$, quindi è $\{03, 15, 24\}$. Il fattore per $04$ deve evitare $35$ e $15$, quindi è $\{04, 13, 25\}$. L'ultimo fattore è $\{05, 12, 34\}$. Quindi l'ottaedro ha esattamente due 1-fattorizzazioni, e $K_6$ ne ha $3 \cdot 2 = 6$. Una ricerca al computer lo conferma.
:::

::: solution exr:fctr-hamiltonian-cubic
Un grafo cubico ha $3n = 2m$, quindi $n$ è pari. Un ciclo hamiltoniano $C$ ha $n$ archi, e i suoi archi in posizione dispari e pari formano due accoppiamenti perfetti $M_1$ e $M_2$. Ogni vertice ha un arco esterno a $C$, quindi il resto $M_3 = E(G) \setminus E(C)$ è anch'esso un accoppiamento perfetto. Allora $\{M_1, M_2, M_3\}$ è una 1-fattorizzazione.
:::

::: solution exr:fctr-gadget-count
Sia $N$ un accoppiamento perfetto di $G_f$ che dà l'$f$-fattore $H$. Per un arco di $H$, i suoi due vertici esterni sono accoppiati tra loro. Per un arco esterno a $H$, ogni vertice esterno è accoppiato a un vertice interno. Quindi $N$ è determinato a meno della biiezione tra i $\deg_G(v) - f(v)$ vertici esterni liberi di $v$ e i vertici interni di $v$. Ogni biiezione va bene, quindi ce ne sono $\prod_v (\deg_G(v) - f(v))!$. Per un grafo cubico e $f(v) = 1$ questo dà $2^n$.
:::

::: solution exr:fctr-claw-critical
Sia $G$ 2-connesso, privo di artigli, con $n$ dispari, e sia $v$ un vertice. Allora $G - v$ è connesso, è privo di artigli come sottografo indotto di $G$, e ha $n - 1$ vertici, un numero pari. Per il @thm:fctr-sumner ha un accoppiamento perfetto. Quindi $G$ è fattor-critico.
:::

::: solution exr:fctr-paths-two
Possiamo supporre che $H$ abbia un arco. Sia $L$ il grafo delle linee di $H$. Due archi di $H$ uniti da un cammino di $H$ sono uniti da un cammino di $L$, quindi $L$ è connesso. È privo di artigli, come mostra la @sec:fctr-claw-free, e ha un numero pari di vertici. Per il @thm:fctr-sumner ha un accoppiamento perfetto. Ogni sua coppia è formata da due archi $uv$ e $vw$ con un estremo comune, e $u \ne w$ in un grafo semplice. Quindi la coppia è un cammino di lunghezza 2, e questi cammini formano una partizione degli archi.
:::

::: solution exr:fctr-erdos-gallai-small
1. $3, 3, 2, 2, 2$: la somma è 12, e le condizioni per $k = 1, \dots, 5$ diventano $3 \le 4$, $6 \le 8$, $8 \le 10$, $10 \le 14$ e $12 \le 20$. Un 5-ciclo $v_1 \dots v_5$ con la corda $v_1 v_3$ ha questi gradi.
2. $5, 5, 4, 3, 2, 1$: per $k = 2$ la condizione diventa $10 \le 2 + 2 + 2 + 2 + 1 = 9$, che è falsa. Direttamente: i due vertici di grado 5 sono adiacenti a tutti gli altri, quindi nessun vertice può avere grado 1.
3. $3, 3, 3, 3, 3, 3$: la somma è 18 e tutte le condizioni sono soddisfatte. Il grafo $K_{3,3}$ ha questi gradi.

`FFactor` su $K_5$ e $K_6$ con $f(v_i) = d_i$ restituisce un fattore nei casi 1 e 3, e `nil` nel caso 2.
:::

::: solution exr:fctr-plesnik-sharp
Sia $S = \{s_1, \dots, s_{r-2}\}$. Prendi $r$ grappoli. Ogni grappolo è $K_{r+2}$ senza due cammini disgiunti che passano per tutti i suoi vertici: un cammino $a_1 a_2 \dots a_r$ e un arco $b_1 b_2$. I vertici $a_2, \dots, a_{r-1}$ hanno allora grado $r - 1$ e gli altri grado $r$. In ogni grappolo unisci $s_j$ ad $a_{j+1}$. Ora ogni vertice ha grado $r$, e $n = (r - 2) + r(r + 2)$ è pari, poiché $r$ è dispari. Il grafo $G - S$ ha $r$ componenti con $r + 2$ vertici ciascuna, tutte dispari, e $r > \lvert S \rvert$. Quindi $G$ non ha accoppiamenti perfetti. Per $r = 3$ ottieni la @fig:tutte-odd.

Sia $F$ un insieme di meno di $r - 2$ archi. Un grappolo ha $r + 2$ vertici, di grado almeno $r - 1$ al suo interno. Prendi un taglio per archi di un grappolo, con $j$ vertici dalla parte più piccola. Ciascuno di essi ha al più $j - 1$ vicini da quella parte, quindi il taglio ha almeno $j(r - j)$ archi. Per $1 \le j \le (r + 1)/2$ questo è almeno $r - 1$. Quindi ogni grappolo resta connesso in $G - F$. Contrai ogni grappolo in un vertice. Il risultato è $K_{r-2, r}$, la cui connettività per archi è $r - 2$. Quindi $G - F$ è connesso, e $G$ è $(r - 2)$-connesso per archi.
:::

::: solution exr:fctr-bipartite-coloring
1. Aggiungi vertici isolati finché i due lati hanno la stessa dimensione. Su ciascun lato la somma dei gradi è il numero degli archi. Quindi, finché un vertice $x$ ha grado minore di $\Delta$, anche un vertice $y$ sull'altro lato ha grado minore di $\Delta$. Aggiungi un arco $xy$, magari parallelo a uno che c'è già. Alla fine si arriva a un multigrafo bipartito $\Delta$-regolare che contiene $G$.
2. Per il @thm:fctr-regular-bipartite, che vale anche per i multigrafi, il grafo più grande si divide in $\Delta$ accoppiamenti perfetti. Le loro parti in $G$ sono $\Delta$ accoppiamenti che si dividono $E(G)$, cioè una colorazione degli archi con $\Delta$ colori.
:::

::: solution exr:fctr-petersen-paper
Petersen rispose a una questione della teoria degli invarianti. Un grafo sui vertici $1, \dots, n$ rappresenta il prodotto delle forme lineari $x_i - x_j$ lungo i suoi archi $ij$. In un grafo regolare di grado $r$ ogni variabile compare con grado $r$. La questione era se un prodotto così si divide in prodotti dello stesso tipo e di grado minore. Un prodotto di questo genere è il prodotto lungo gli archi di un sottografo regolare ricoprente. Quindi un fattore del polinomio è un fattore del grafo, e questa è l'origine del termine. Petersen dimostrò che un grafo regolare di grado pari si divide in 2-fattori (@cor:fctr-two-factorable), e che un grafo cubico richiede una condizione come l'assenza di ponti per avere un 1-fattore.
:::

::: solution exr:fctr-tutte-paper
Sia $R = V(G) \setminus (S \cup T)$, e sia $C$ una componente di $G - S - T$. Gli archi di $G$ che escono da $C$ portano a $S$ o a $T$. La somma dei gradi in $H$ dà $f(C) = 2 e_H(C) + e_H(C, S) + e_H(C, T)$. Poiché $e_G(C, T) + e_H(C, T) \equiv e_G(C, T) - e_H(C, T) \pmod 2$,
$$ f(C) + e_G(C, T) \equiv e_H(C, S) + e_{G - H}(C, T) \pmod 2 . $$
Quindi una componente dispari ha un arco di $H$ verso $S$ oppure un arco di $G - H$ verso $T$. Sommando sulle componenti dispari:
$$ q(S, T) \le e_H(S, R) + e_{G - H}(T, R) . $$
I vertici di $S$ hanno $f(S)$ archi di $H$, quindi $e_H(S, R) \le f(S) - e_H(S, T)$. Un vertice $v \in T$ ha $\deg_{G - S}(v)$ archi in $G - S$, e $f(v) - e_H(v, S)$ di essi stanno in $H$. Quindi $e_{G - H}(T, R) \le \sum_{v \in T} \deg_{G - S}(v) - f(T) + e_H(S, T)$. La somma delle due stime dà la condizione. L'articolo di Tutte dimostra il viceversa con il gadget: applica il teorema di Tutte a $G_f$, e una scelta accurata dell'insieme in $G_f$ dà gli insiemi $S$ e $T$.
:::

::: solution exr:fctr-sumner-square
1. Prendi un vertice $v$ con tre rami $v\,a_1\,a_2$, $v\,b_1\,b_2$ e $v\,c_1\,c_2$. Nel quadrato, $v$ è adiacente a $a_2$, $b_2$ e $c_2$, che distano 4 tra loro in $G$. Quindi formano con $v$ un artiglio.
2. Un albero ricoprente $T$ ha $T^2 \subseteq G^2$, quindi basta accoppiare $T^2$. Procedi per induzione sul numero pari $n$; il caso $n = 2$ è un singolo arco. Scegli come radice di $T$ un vertice $r$, e sia $u$ un vertice di profondità massima, con genitore $p$. Tutti i figli di $p$ sono foglie. Se $p$ ha un secondo figlio $u'$, allora $u$ e $u'$ distano 2: accoppiali e toglili tutti e due. Altrimenti $u$ è l'unico figlio di $p$, e $p \ne r$ poiché $n > 2$: accoppia $u$ con $p$ e togli tutti e due. In entrambi i casi il resto è un albero con $n - 2$ vertici, e il quadrato di un sottoalbero è un sottografo di $T^2$. L'induzione completa la dimostrazione.
:::
