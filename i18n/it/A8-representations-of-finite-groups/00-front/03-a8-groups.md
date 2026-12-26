---
title: I gruppi di questo libro
source: content/A8-representations-of-finite-groups/00-front/03-a8-groups.md
source_hash: "1a43520e"
translator: agent
reviewed_by: ""
---

Undici gruppi piccoli attraversano questo libro. Ogni capitolo li incontra prima di enunciare un teorema, e ogni teorema viene verificato sulle loro tabelle. Questa pagina dà ogni gruppo con il suo ordine, generatori e relazioni, la figura o l'insieme su cui agisce, e le sue classi di coniugio. Cinque dei gruppi sono gruppi di simmetrie delle figure della @fig:a8-shapes. Una classe di coniugio è data dall'ordine dei suoi elementi e dalla sua dimensione. Per esempio, «ordine 2: 3» è una classe di 3 elementi di ordine 2. Il pacchetto Go `examples/A8/groups` costruisce ogni gruppo a partire da due o tre generatori, come gruppo di permutazioni, e verifica l'ordine e le classi di questa pagina.

::: figure fig:a8-shapes {fig=a8-front-shapes width=0.95}
Cinque figure e i gruppi delle loro simmetrie. Il triangolo e il quadrato, con tutte le loro simmetrie, danno $S_3$ e $D_4$. Le rotazioni del tetraedro, del cubo e dell'icosaedro danno $A_4$, $S_4$ e $A_5$. Gli spigoli sul retro dei tre solidi sono tratteggiati.
:::

## I gruppi ciclici $C_n$

$C_n = \langle r \mid r^n = 1 \rangle$ ha ordine $n$. È il gruppo delle rotazioni di un poligono regolare di $n$ lati, e il gruppo moltiplicativo delle radici $n$-esime dell'unità. È abeliano, quindi ogni elemento è una classe a sé. Per esempio, $C_6$ ha 6 classi di dimensione 1: una di ordine 1, una di ordine 2, due di ordine 3 e due di ordine 6. I gruppi ciclici sono i primi esempi dei Capitoli 1, 2 e 4, e il Capitolo 5 induce da essi.

## Il gruppo simmetrico $S_3$

$S_3 = \langle r, s \mid r^3 = s^2 = 1,\ srs^{-1} = r^{-1} \rangle$ ha ordine 6. È il gruppo di tutte le simmetrie di un triangolo equilatero, e il gruppo di tutte le permutazioni dei suoi tre vertici. La rotazione $r$ di $2\pi/3$ è il 3-ciclo $(1\ 2\ 3)$, e la riflessione $s$ è una trasposizione. Le classi sono ordine 1: 1, ordine 2: 3 (le riflessioni) e ordine 3: 2 (le due rotazioni). $S_3$ apre i Capitoli 1 e 3, e il Capitolo 11 lo studia su $\mathbb{F}_2$ e $\mathbb{F}_3$.

## Il gruppo diedrale $D_4$ e il gruppo dei quaternioni $Q_8$

$D_4 = \langle r, s \mid r^4 = s^2 = 1,\ srs^{-1} = r^{-1} \rangle$ ha ordine 8. È il gruppo di tutte le simmetrie di un quadrato, con $r$ rotazione di $\pi/2$. Le classi sono ordine 1: 1, ordine 2: 1 (la rotazione $r^2$ di $\pi$) e ordine 4: 2 (le rotazioni di $\pm\pi/2$). Le altre due classi sono ordine 2: 2 (le riflessioni nelle diagonali) e ordine 2: 2 (le riflessioni nelle rette per i punti medi di lati opposti).

$Q_8 = \langle i, j \mid i^4 = 1,\ i^2 = j^2,\ jij^{-1} = i^{-1} \rangle$ ha ordine 8. I suoi elementi sono $\pm 1$, $\pm i$, $\pm j$ e $\pm k$, con $k = ij$, e si moltiplicano come i quaternioni. Il Capitolo 1 li scrive come matrici complesse $2 \times 2$. Le classi sono ordine 1: 1, ordine 2: 1 (l'elemento $-1$) e tre classi di ordine 4 con 2 elementi ciascuna: $\{\pm i\}$, $\{\pm j\}$ e $\{\pm k\}$. $D_4$ e $Q_8$ non sono isomorfi, poiché $D_4$ ha 5 elementi di ordine 2 e $Q_8$ ne ha uno. Il Capitolo 4 mostra che hanno la stessa tabella dei caratteri, e il Capitolo 10 li distingue mediante l'indicatore di Frobenius-Schur.

## Il gruppo alternato $A_4$

$A_4 = \langle a, b \mid a^2 = b^3 = (ab)^3 = 1 \rangle$ ha ordine 12. È il gruppo delle permutazioni pari di quattro punti, e il gruppo delle rotazioni di un tetraedro regolare, che permutano i suoi quattro vertici. Le classi sono ordine 1: 1, ordine 2: 3, ordine 3: 4 e ordine 3: 4. I 3 elementi di ordine 2 sono le rotazioni di $\pi$ attorno agli assi per i punti medi di due spigoli opposti. Gli 8 elementi di ordine 3 sono le rotazioni di $2\pi/3$ e $4\pi/3$ attorno agli assi per un vertice e il centro della faccia opposta. Formano due classi di 4: visto dal vertice, ogni rotazione gira in un senso o nell'altro. $A_4$ ha 4 classi e 3 caratteri di grado 1, quindi il Capitolo 4 trova la sua tabella rapidamente, e il Capitolo 5 la ritrova per induzione.

## Il gruppo simmetrico $S_4$

$S_4 = \langle a, b \mid a^2 = b^3 = (ab)^4 = 1 \rangle$ ha ordine 24. È il gruppo di tutte le permutazioni di quattro punti, e il gruppo di tutte le simmetrie di un tetraedro regolare. È anche il gruppo delle rotazioni di un cubo, che permutano le quattro diagonali lunghe del cubo. Le classi sono date dai tipi di ciclo, e nel cubo queste sono le rotazioni:

- ordine 1: 1, l'identità;
- ordine 2: 3, i prodotti di due trasposizioni disgiunte, le rotazioni di $\pi$ attorno agli assi per i centri di due facce opposte;
- ordine 2: 6, le trasposizioni, le rotazioni di $\pi$ attorno agli assi per i punti medi di due spigoli opposti;
- ordine 3: 8, i 3-cicli, le rotazioni di $\pm 2\pi/3$ attorno alle diagonali lunghe;
- ordine 4: 6, i 4-cicli, le rotazioni di $\pm\pi/2$ attorno agli assi per i centri di due facce opposte.

$S_4$ è presente in ogni capitolo del libro. Il Capitolo 4 si apre con la sua tabella, e il Capitolo 11 lo studia su $\mathbb{F}_2$ e $\mathbb{F}_3$.

## Il gruppo alternato $A_5$

$A_5 = \langle a, b \mid a^2 = b^3 = (ab)^5 = 1 \rangle$ ha ordine 60. È il gruppo delle permutazioni pari di cinque punti, e il gruppo delle rotazioni di un icosaedro regolare. Le classi sono queste rotazioni dell'icosaedro:

- ordine 1: 1, l'identità;
- ordine 2: 15, le rotazioni di $\pi$ attorno ai 15 assi per i punti medi di due spigoli opposti;
- ordine 3: 20, le rotazioni di $\pm 2\pi/3$ attorno ai 10 assi per i centri di due facce opposte;
- ordine 5: 12, le rotazioni di $\pm 2\pi/5$ attorno ai 6 assi per due vertici opposti;
- ordine 5: 12, le rotazioni di $\pm 4\pi/5$ attorno agli stessi assi.

$A_5$ è semplice, per A3, Capitolo 6. Il Capitolo 4 costruisce la sua tabella, il Capitolo 7 usa la tabella per verificare i lemmi del teorema di Burnside, e il Capitolo 10 decide quali delle sue rappresentazioni sono reali.

## Il gruppo simmetrico $S_5$

$S_5$ è il gruppo di tutte le permutazioni di cinque punti, di ordine 120. È generato dalla trasposizione $(1\ 2)$ e dal 5-ciclo $(1\ 2\ 3\ 4\ 5)$. Le sue classi sono i suoi tipi di ciclo. Sono ordine 1: 1, ordine 2: 10 (trasposizioni), ordine 2: 15 (due trasposizioni disgiunte), ordine 3: 20 (3-cicli) e ordine 4: 30 (4-cicli). Le ultime due sono ordine 5: 24 (5-cicli) e ordine 6: 20 (un 3-ciclo per una trasposizione disgiunta). Il Capitolo 4 costruisce la sua tabella, e i Capitoli 8 e 9 costruiscono la tabella di nuovo a partire da partizioni e tableaux di Young.

## Il gruppo di Frobenius $F_{20}$

$F_{20}$ è il gruppo delle applicazioni $x \mapsto ax + b$ del campo $\mathbb{F}_5$, con $a \neq 0$, rispetto alla composizione. Ha ordine 20. È generato da $t : x \mapsto x + 1$ e $m : x \mapsto 2x$, con $t^5 = m^4 = 1$ e $mtm^{-1} = t^2$, quindi è il prodotto semidiretto $C_5 \rtimes C_4$ della domanda 8 della @sec:a8-are-you-ready. Agisce sui cinque punti di $\mathbb{F}_5$. Le classi sono ordine 1: 1, ordine 2: 5 (le applicazioni $x \mapsto -x + b$), ordine 4: 5 (le applicazioni $x \mapsto 2x + b$), ordine 4: 5 (le applicazioni $x \mapsto 3x + b$) e ordine 5: 4 (le traslazioni $x \mapsto x + b$ con $b \neq 0$). Il Capitolo 5 costruisce la sua tabella per induzione da $C_5$, il Capitolo 6 con il metodo del piccolo gruppo, e il Capitolo 7 la usa come esempio di gruppo di Frobenius.

## I gruppi $\mathrm{SL}_2(\mathbb{F}_3)$ e $\mathrm{GL}_2(\mathbb{F}_3)$

$\mathrm{GL}_2(\mathbb{F}_3)$ è il gruppo delle matrici invertibili $2 \times 2$ sul campo $\mathbb{F}_3$, di ordine $(9 - 1)(9 - 3) = 48$. Agisce sugli 8 vettori non nulli di $\mathbb{F}_3^2$, e sulle 4 rette per l'origine. L'azione sulle rette ha nucleo $\{\pm I\}$ e dà un isomorfismo di $\mathrm{GL}_2(\mathbb{F}_3)/\{\pm I\}$ con $S_4$. Il gruppo è generato dalle matrici
$$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \quad \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}.$$
Il gruppo ha 8 classi: ordine 1: 1, ordine 2: 1 (la matrice $-I$), ordine 2: 12, ordine 3: 8, ordine 4: 6, ordine 6: 8, ordine 8: 6 e ordine 8: 6. A4, Sezione 10.8 ha contato queste classi, e il Capitolo 6 trova i gradi dei caratteri di $\mathrm{GL}_2$ su ogni campo finito.

$\mathrm{SL}_2(\mathbb{F}_3)$ è il sottogruppo delle matrici di determinante 1, di ordine 24. È generato dalla prima matrice sopra e dalla sua trasposta. Ha 7 classi: ordine 1: 1, ordine 2: 1, ordine 3: 4, ordine 3: 4, ordine 4: 6, ordine 6: 4 e ordine 6: 4. I suoi 6 elementi di ordine 4, insieme a $\pm I$, formano un sottogruppo normale isomorfo a $Q_8$, generato da
$$\begin{pmatrix} 0 & 2 \\ 1 & 0 \end{pmatrix} \quad \text{e} \quad \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}.$$
Il quoziente di $\mathrm{SL}_2(\mathbb{F}_3)$ per $\{\pm I\}$ è isomorfo ad $A_4$, mentre $S_4$ contiene $A_4$ come sottogruppo. I due gruppi hanno lo stesso ordine, ma $\mathrm{SL}_2(\mathbb{F}_3)$ ha 7 classi di coniugio e $S_4$ ne ha 5, quindi i gruppi e le loro tabelle differiscono. Il Capitolo 4 calcola entrambe le tabelle con il programma della Sezione 4.7.
