---
title: Soluzioni
source: content/D1-discrete-mathematics/13-colorings-planar/solutions.md
source_hash: "81bbd4b0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:col-colorings
1. $\chi(C_6) = 2$. I colori $1, 2, 1, 2, 1, 2$ attorno al ciclo danno una 2-colorazione, e il ciclo ha un arco, quindi un colore non basta.
2. $\omega(K_{3,4}) = 2$, poiché il grafo ha archi ma nessun triangolo. $\alpha(K_{3,4}) = 4$: ogni vertice di un lato è unito a ogni vertice dell'altro, quindi un insieme indipendente sta in un solo lato, e il lato maggiore ha 4 vertici.
3. Dà $\chi(G) \ge 10/3$, quindi $\chi(G) \ge 4$.
:::

::: answer chk:col-greedy
1. Nell'ordine $1, 4, 2, 3$, i vertici 1 e 4 ricevono il colore 1, il vertice 2 riceve 2, e il vertice 3 vede i colori 2 e 1 e riceve 3. Quindi il metodo goloso usa 3 colori. L'ordine $1, 2, 3, 4$ dà i colori $1, 2, 1, 2$.
2. Dà $\chi \le 3 + 1 = 4$.
3. I termini sono $\min(7, 1) = 1$, $\min(7, 2) = 2$ e $\min(3, i) = 3$ per $i \ge 3$. La stima è 3.
:::

::: answer chk:col-bipartite
1. $C_{100}$ è 2-colorabile, poiché 100 è pari. $C_{101}$ non lo è, poiché è un ciclo dispari.
2. Un quadrato con entrambe le diagonali è $K_4$, quindi il suo numero cromatico è 4.
3. Il centro ha distanza 0 e riceve il colore 1, e tutti e cinque i vertici del bordo hanno distanza 1 e ricevono il colore 2. Ogni arco del bordo unisce due vertici di colore 2, e con il centro chiude un triangolo.
:::

::: answer chk:col-brooks
1. È connesso, non completo e non è un ciclo, quindi $\chi \le \Delta = 4$.
2. Ogni vertice di $C_5$ ha grado $2 = \Delta$, quindi non esiste un vertice $r$ di grado minore. Infatti $\chi(C_5) = 3 > \Delta$.
3. Il grafo completo $K_4$.
:::

::: answer chk:col-plane
1. $f = 2 - 10 + 15 = 7$.
2. Le lunghezze hanno somma $16 = 2e$, quindi $e = 8$.
3. No. Un grafo connesso con 5 vertici e 4 archi è un albero, e il @thm:euler-formula dà $f = 2 - 5 + 4 = 1$.
:::

::: answer chk:col-nonplanar
1. $K_6$ è connesso con $v = 6$ ed $e = 15$, ma $3v - 6 = 12 < 15$.
2. Al più $2 \cdot 10 - 4 = 16$ archi.
3. Sì. Metti i quattro vertici di un lato su una retta orizzontale, un vertice dell'altro lato sopra e uno sotto, e unisci ciascuno dei due ai quattro con segmenti rettilinei.
:::

::: answer chk:col-five-colors
1. I vicini usano i colori 1, 2, 3 e 4, quindi $v$ prende il colore 5.
2. I vertici $v_1$ e $v_3$ non sono consecutivi attorno a $v$. Quindi un ciclo per $v$, $v_1$ e $v_3$ ha $v_2$ da un lato e $v_4$, $v_5$ dall'altro.
3. Un vertice di grado 5 può avere cinque vicini con cinque colori diversi, e allora nessuno dei cinque colori è libero. La dimostrazione richiede sei colori, così che uno sia sempre disponibile.
:::

::: answer chk:col-edge
1. $\chi'(K_6) = 5$. Con $m = 5$ e $\infty = 5$, il turno 0 è formato da $\{0, 5\}$ e dalle coppie con $i + j \equiv 0 \pmod 5$: $\{1, 4\}$ e $\{2, 3\}$.
2. $\chi'(C_7) = 3$ e $\chi'(K_7) = 7$, per la @prop:col-round-robin.
3. Per l'@eq:col-index-lower il suo indice cromatico è almeno 5. Per il @thm:col-vizing è $\Delta$ oppure $\Delta + 1$, dove $\Delta \ge 5$.
:::

## Esercizi

::: solution exr:col-small-graphs
1. $\chi(K_{2,3}) = 2$: colora un lato con 1 e l'altro con 2. Il grafo ha un arco.
2. $\chi(W_6) = 3$: colora il bordo $1, 2, 1, 2, 1, 2$ e il centro con 3. Il centro e un arco del bordo formano un triangolo.
3. $\chi = 3$. I colori $1, 2, 1, 2, 3$ sui vertici esterni $0, \dots, 4$ e $2, 1, 3, 3, 2$ sui vertici interni $5, \dots, 9$ danno una 3-colorazione: controlla i cinque archi esterni, i cinque archi interni e i cinque raggi. Il ciclo esterno è un 5-ciclo, quindi due colori non bastano.
4. Nel complementare di $C_5$, ogni vertice $i$ è unito a $i + 2$ e $i + 3$ modulo 5. Quindi il complementare è il ciclo $0, 2, 4, 1, 3$, un $C_5$, e il suo numero cromatico è 3.
:::

::: solution exr:col-greedy-run
1. Nell'ordine $1, \dots, 6$ i colori sono $1, 2, 3, 1, 2, 3$: tre colori. Nell'ordine $5, 6, 4, 1, 2, 3$ il vertice 5 prende 1, poi 6 prende 2, 4 prende 3, 1 prende 1 e 2 prende 2. Il vertice 3 vede i colori 1, 2 e 3 su 1, 2 e 4, quindi prende 4: quattro colori.
2. $\chi(G) = 3$. Il triangolo $1, 2, 3$ richiede tre colori, e il primo ordine dà una 3-colorazione.
3. I gradi sono $2, 2, 3, 3, 2, 2$, quindi l'ordine è $3, 4, 1, 2, 5, 6$. I termini dell'@eq:col-welsh-powell sono $1, 2, 3, 3, 3, 3$, e la stima è 3.
:::

::: solution exr:col-euler-check
1. Le lunghezze delle facce hanno somma $3f = 2e$, e $v - e + f = 2$ con $v = 8$. Quindi $8 - e + \frac{2e}{3} = 2$, che dà $e = 18$ e $f = 12$.
2. $v = 2 + e - f = 2 + 12 - 5 = 9$.
3. Una risposta: un quadrato $1, 2, 3, 4$ con la diagonale $13$, e un vertice 5 esterno unito a 1 e 2. Le facce sono i triangoli $1, 2, 3$ e $1, 3, 4$ e $1, 2, 5$, e la faccia esterna con contorno $1, 5, 2, 3, 4$. Le lunghezze sono $3 + 3 + 3 + 5 = 14 = 2 \cdot 7$, e $5 - 7 + 4 = 2$.
:::

::: solution exr:col-edge-small
1. Il cammino ha $\Delta = 2$, e i colori $1, 2, 1, 2, 1$ sui suoi cinque archi in ordine danno una colorazione degli archi. Quindi $\chi' = 2$.
2. $\chi'(K_4) = 3$: i tre accoppiamenti perfetti $\{12, 34\}$, $\{13, 24\}$ e $\{14, 23\}$ sono le classi di colore. $\chi'(K_5) = 5$ per la @prop:col-round-robin.
3. $\chi'(K_{2,3}) = 3$. I due vertici $a, b$ del lato piccolo hanno grado 3, quindi $\chi' \ge 3$. Con l'altro lato $\{0, 1, 2\}$, da' all'arco $aj$ il colore $j + 1$ e all'arco $bj$ il colore $(j + 1 \bmod 3) + 1$.
4. Il centro ha grado 4, quindi $\chi'(W_4) \ge 4$. Chiama i vertici del bordo $r_1, \dots, r_4$ in ordine. Da' al raggio per $r_i$ il colore $i$, e agli archi del bordo $r_1 r_2$, $r_2 r_3$, $r_3 r_4$, $r_4 r_1$ i colori 3, 4, 1, 2. Questa è una colorazione degli archi, quindi $\chi'(W_4) = 4$.
:::

::: solution exr:col-euler-components
1. Procediamo per induzione su $e$. Se $e = 0$, il grafo è formato da $v$ punti, $k = v$ e $f = 1$, e $v - 0 + 1 = 1 + k$. Sia $e \ge 1$. Se $G$ ha un ciclo, togli un arco di un ciclo come nella dimostrazione del @thm:euler-formula: $e$ e $f$ diminuiscono di 1, e $k$ resta invariato, poiché gli estremi restano uniti. Se $G$ non ha cicli, qualche componente è un albero con un arco, e ha una foglia $x$. Togli l'arco incidente a $x$ ma mantieni $x$ come vertice isolato. Le facce non cambiano, per il ragionamento usato nella dimostrazione del teorema, e $x$ diventa una componente a sé. Quindi $e$ diminuisce di 1 e $k$ cresce di 1, e $v - (e - 1) + f = 1 + (k + 1)$ dà $v - e + f = 1 + k$. La differenza rispetto al caso connesso è che togliendo un arco incidente a una foglia ora si aggiunge una componente, mentre prima si toglieva la foglia stessa.
2. Chiama le componenti $H_1, \dots, H_k$, con $v_i$ vertici ed $e_i$ archi. Ognuna è planare. Se $v_i \ge 3$, allora $e_i \le 3v_i - 6 \le 3v_i$ per la @prop:planar-edge-bound. Se $v_i \le 2$, allora $e_i \le 1$, e comunque $e_i \le 3v_i$. Se qualche $H_i$ ha $v_i \ge 3$, somma: $e \le (3v_i - 6) + \sum_{j \ne i} 3v_j = 3v - 6$. Se tutte le componenti hanno al più 2 vertici, allora $e \le v/2$, e $v/2 \le 3v - 6$ per $v \ge 3$.
:::

::: solution exr:col-petersen-nonplanar
1. Disegna $G$ e supponi che abbia $f$ facce. Poiché $G$ è connesso e ha un ciclo, il contorno di ogni faccia contiene un ciclo, quindi ogni faccia ha lunghezza almeno $g$. Le lunghezze hanno somma $2e$, quindi $gf \le 2e$. Con $f = 2 - v + e$ dal @thm:euler-formula ottieni $g(2 - v + e) \le 2e$, cioè $(g - 2)e \le g(v - 2)$, che è la tesi.
2. Per $g = 3$ la stima è $3(v - 2) = 3v - 6$. Per $g = 4$ è $2(v - 2) = 2v - 4$, e un grafo senza triangoli ma con un ciclo ha calibro almeno 4.
3. Se il grafo di Petersen fosse planare, la parte 1 darebbe $15 \le \frac{5}{3} \cdot 8 = \frac{40}{3} < 14$. Questo è falso, quindi non è planare.
:::

::: solution exr:col-random-orders
Un'esecuzione con 10000 ordini casuali, ciascuno da un generatore con seme, ha dato i seguenti conteggi; i tuoi numeri differiranno un po'.

1. Per il grafo a corona con vertici numerati $a_1, \dots, a_m, b_1, \dots, b_m$, l'ordine di Welsh-Powell è proprio questa numerazione, poiché tutti i gradi sono uguali, e dà subito 2 colori. Un ordine casuale ha dato 2 colori in circa il 75, 87 e 94 per cento delle prove per $m = 4, 8, 16$. Quindi 100 ordini casuali trovano 2 colori.
2. Un ordine casuale ha dato 3 colori sul grafo di Petersen in circa l'87 per cento delle prove, e 4 colori sul grafo di Grötzsch in circa il 98 per cento.
3. Abbiamo provato tre grafi casuali con 50 vertici. In questi $\Delta + 1$ era 32, 32 e 30, e la stima dell'@eq:col-welsh-powell era ogni volta 25. L'ordine di Welsh-Powell ha usato 12, 12 e 11 colori, e il migliore tra 100 ordini casuali ne ha usati 11. Le stime basate sui gradi sono ben lontani da quello che il metodo goloso trova.
:::

::: solution exr:col-lean-cycle
1. Applica il teorema con `n = 7`; le ipotesi `2 ≤ 7` e `Odd 7` sono decise per calcolo:

```lean
example : (SimpleGraph.cycleGraph 7).chromaticNumber = 3 := by
  apply SimpleGraph.chromaticNumber_cycleGraph_of_odd <;> decide
```

2. Il grafo completo su `Fin 5` è 5-colorabile per `SimpleGraph.colorable_of_fintype`, poiché `Fin 5` ha 5 elementi, e un sottografo eredita la colorazione:

```lean
example (G : SimpleGraph (Fin 5)) (h : G ≤ SimpleGraph.completeGraph (Fin 5)) :
    G.Colorable 5 := by
  simpa using (SimpleGraph.colorable_of_fintype (SimpleGraph.completeGraph (Fin 5))).mono_left h
```

3. L'osservazione dice che una colorazione di $G$ si restringe a una colorazione di ogni sottografo $H$, quindi $\chi(H) \le \chi(G)$. La parte 2 è questo fatto per $G = K_5$ e $\chi(K_5) \le 5$.
:::

::: hint exr:col-lean-bipartite
Per la parte 2, costruisci la passeggiata `0 → 1 → 2 → 0` con `SimpleGraph.Walk.cons` e `SimpleGraph.Walk.nil`, dimostra ogni adiacenza per `decide`, e dimostra che la sua lunghezza 3 è dispari con `⟨1, rfl⟩`. Per la parte 3, usa l'induzione forte sulla lunghezza: se una passeggiata chiusa ripete un vertice diverso dagli estremi, si spezza in due passeggiate chiuse più corte, e una di esse ha lunghezza dispari.
:::

::: hint exr:col-degeneracy
Per la parte 1, sia $u_n$ un vertice di grado minimo in $G$, $u_{n-1}$ uno in $G - u_n$, e così via. Colora in modo goloso nell'ordine $u_1, \dots, u_n$: quando $u_i$ viene colorato, i suoi vicini già colorati sono tra $u_1, \dots, u_{i-1}$, e nel grafo formato da questi e $u_i$ il suo grado è al più $d$. Per la parte 2, ogni sottografo di un grafo planare è planare, quindi il @cor:col-degree-five si applica ad esso.
:::

::: hint exr:col-five-color
Per la parte 3, i vertici di $C$ diversi da $v$ hanno i colori 1 e 3, mentre $v_2$ e $v_4$ hanno i colori 2 e 4. Per la parte 5, ogni passo dell'induzione trova un vertice di grado al più 5 e fa al più una ricerca di una catena; la ricerca costa un multiplo di una costante di $n + m$.
:::

::: hint exr:col-platonic
Per la parte 3, $\frac1p + \frac1q > \frac12$ con $p, q \ge 3$ impone $\min(p, q) = 3$ e $\max(p, q) \le 5$. Per la parte 4, supponi che il pallone sia formato da $a$ pentagoni e $b$ esagoni. Allora $f = a + b$, $2e = 5a + 6b$ e $3v = 2e$; sostituisci nella formula di Eulero.
:::

::: hint exr:col-konig-edge
Per la parte 1, un insieme $S$ di vertici su un lato manda $d\lvert S \rvert$ archi verso i suoi vicini, e ogni vicino ne riceve al più $d$, quindi $S$ ha almeno $\lvert S \rvert$ vicini. Entrambi i lati hanno la stessa dimensione, poiché entrambi hanno $e/d$ vertici. Per la parte 2, togliendo un accoppiamento perfetto si ottiene un grafo bipartito $(d - 1)$-regolare.
:::

::: hint exr:col-mycielski
Per la parte 2, un triangolo non può contenere $z$ e un vertice $x_j$, poiché $z$ ha come unici vicini gli $y_i$, e due $y_i$ non sono mai uniti. Un triangolo $y_i x_j x_k$ darebbe il triangolo $x_i x_j x_k$ in $G$. Per la parte 4, $y_i$ è unito a tutti i vicini $x_j$ di $x_i$ in $G$, quindi il suo colore differisce dai loro. Inoltre nessun $y_i$ ha colore $k$, perché $y_i$ è unito a $z$.
:::
