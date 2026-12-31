---
title: Gli accoppiamenti al lavoro
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/05-ogr-matchings.md
source_hash: "4841300c"
translator: agent
reviewed_by: ""
---

Un [[matching|accoppiamento]] in un [[bipartite-graph|grafo bipartito]] con parti $X$ e $Y$ accoppia alcuni vertici di $X$ con vertici diversi di $Y$ lungo gli archi. Il teorema di Hall dice quando un accoppiamento copre tutto $X$: esattamente quando ogni insieme $S \subseteq X$ ha almeno $\lvert S \rvert$ vicini (@thm:hall). In un problema, il difficile è vedere le due parti. Questa sezione le trova in un gioco di carte e in un orario scolastico.

## Una condizione sui gradi

La condizione di Hall riguarda ogni sottoinsieme di $X$, e i sottoinsiemi sono molti. Un conteggio degli archi spesso la dimostra per tutti in una volta. In questa sezione i grafi possono essere [[multigraph|multigrafi]], quindi due vertici possono essere uniti da più archi; il teorema di Hall guarda solo i vicini, quindi vale comunque.

::: lemma lem:ogr-degree-hall (I gradi decidono)
Sia $G$ un multigrafo bipartito con parti $X$ e $Y$, e sia $d \ge 1$. Se ogni vertice di $X$ ha grado almeno $d$ e ogni vertice di $Y$ ha grado al più $d$, allora $G$ ha un accoppiamento che copre $X$.
:::

::: proof
Sia $S \subseteq X$ e sia $N(S)$ l'insieme dei vertici di $Y$ uniti a qualche vertice di $S$. Almeno $d \lvert S \rvert$ archi escono da $S$ e ciascuno di essi termina in $N(S)$. Al più $d \lvert N(S) \rvert$ archi terminano in $N(S)$. Quindi $d \lvert S \rvert \le d \lvert N(S) \rvert$, e quindi $\lvert N(S) \rvert \ge \lvert S \rvert$. Per il teorema di Hall un accoppiamento copre $X$.
:::

Con $d = k$ e ogni grado uguale a $k$, il lemma dà un accoppiamento perfetto in un grafo bipartito $k$-regolare. È il @cor:match-regular di D1, dimostrato lì con lo stesso conteggio.

## Il gioco delle cinque carte

Un mago e un assistente eseguono questo gioco. Uno spettatore sceglie cinque carte da un mazzo di 52 e le dà all'assistente. L'assistente nasconde una delle cinque carte e mostra le altre quattro al mago, una dopo l'altra. Il mago allora nomina la carta nascosta. Non c'è nessun segnale segreto: l'unico messaggio è la scelta delle quattro carte e il loro ordine.

Una strategia è una regola che dice all'assistente quale carta nascondere e in quale ordine mostrare le altre, per ogni mano di cinque carte. Il mago deve essere in grado di invertire la regola, quindi due mani diverse non devono mai portare allo stesso elenco di quattro carte. Questo è un accoppiamento.

::: proposition prop:ogr-card-trick (Quanto è grande un mazzo)
Per il gioco delle cinque carte con un mazzo di $N$ carte, una strategia esiste se e solo se $N \le 124$.
:::

::: proof
Sia $X$ l'insieme delle mani di cinque carte, e sia $Y$ l'insieme degli elenchi ordinati di quattro carte diverse. Unisci una mano $H$ a un elenco $L$ quando le carte di $L$ stanno in $H$. Una strategia è la stessa cosa di un accoppiamento che copre $X$: l'assistente mostra l'elenco accoppiato alla mano, e il mago dall'elenco ricava la mano e nomina la quinta carta.

Una mano ha 5 scelte per la carta nascosta e $4! = 24$ ordini per le altre, quindi il suo grado è $5! = 120$. Un elenco di quattro carte può venire da ogni mano che gli aggiunge una delle altre $N - 4$ carte, quindi il suo grado è $N - 4$. Se $N \le 124$, allora $N - 4 \le 120$, e il @lem:ogr-degree-hall con $d = 120$ dà l'accoppiamento.

Se $N \ge 125$, conta i vertici. Un accoppiamento che copre $X$ richiede $\lvert X \rvert \le \lvert Y \rvert$, ma
$$ \frac{\lvert X \rvert}{\lvert Y \rvert} = \frac{\binom{N}{5}}{N (N - 1)(N - 2)(N - 3)} = \frac{N - 4}{120} > 1 . $$
Quindi non esiste nessuna strategia.
:::

La @fig:ogr-cards mostra lo stesso grafo nel caso più piccolo, con mani di due carte e una carta mostrata.

::: figure fig:ogr-cards {fig=d11-ogr-cards}
Il gioco con mani di due carte, dove l'assistente mostra una carta. Primo riquadro: un mazzo di 3 carte. Ogni mano e ogni carta ha grado 2, e l'accoppiamento perfetto colorato è una strategia: la carta nascosta è quella successiva alla carta mostrata nel ciclo $1 \to 2 \to 3 \to 1$. Secondo riquadro: un mazzo di 4 carte. Ci sono 6 mani e solo 4 carte da mostrare, quindi nessun accoppiamento copre le mani.
:::

La dimostrazione mostra che una strategia esiste, ma non dà una regola che una persona possa ricordare. Per un mazzo di 52 carte, W. Fitch Cheney trovò una regola di questo tipo.

::: example ex:ogr-cheney (La regola di Fitch Cheney)
Pensa ai 13 valori A, 2, ..., 10, J, Q, K (asso, dal 2 al 10, fante, donna, re) come ai numeri da 1 a 13 sul quadrante di un orologio. Tra cinque carte, due hanno lo stesso seme, per il principio dei cassetti con quattro semi. Tra due valori diversi sull'orologio, uno è al più 6 passi avanti rispetto all'altro in senso orario. L'assistente nasconde la carta che è avanti, e mostra per prima l'altra carta di quel seme. Le altre tre carte hanno un ordine fisso, per valore e poi per seme (fiori, quadri, cuori, picche). Chiamale bassa, media e alta. I loro sei ordini danno i numeri da 1 a 6: bassa-media-alta è 1, bassa-alta-media è 2, media-bassa-alta è 3, media-alta-bassa è 4, alta-bassa-media è 5 e alta-media-bassa è 6.

Prendi la mano 4♣, J♣, 7♦, Q♠, 2♥. I due fiori sono J e 4, e 4 è 6 passi avanti rispetto a J: Q, K, A, 2, 3, 4. Quindi l'assistente nasconde 4♣, mostra J♣ per primo, e poi mostra Q♠, 7♦, 2♥, che è alta-media-bassa, il numero 6. Il mago conta 6 passi di fiori da J e nomina il quattro di fiori.
:::

La regola di Fitch Cheney usa solo 6 dei 24 ordini delle carte mostrate, e ha bisogno dei semi. La @prop:ogr-card-trick mostra che con tutti e 24 gli ordini un mazzo di 124 carte è possibile. Kleber [@kleber2002] racconta la storia del gioco e dà il conteggio della @prop:ogr-card-trick. Per mani di $k$ carte la stessa dimostrazione dà il mazzo più grande $k! + k - 1$ (@exr:ogr-cards-general).

## Orari scolastici

Una scuola ha insegnanti e classi, e ogni insegnante deve tenere un elenco di lezioni, ciascuna in una classe. In una fascia oraria, un insegnante tiene al più una lezione e una classe ha al più una lezione. Prendi gli insegnanti e le classi come le due parti di un multigrafo bipartito, con un arco per ogni lezione. Due lezioni dello stesso insegnante nella stessa classe sono due archi tra gli stessi due vertici. Una fascia oraria è allora un accoppiamento, e un orario con $k$ fasce suddivide gli archi in $k$ accoppiamenti.

Un insegnante con $k$ lezioni ha bisogno di almeno $k$ fasce. Scrivi $\Delta(G)$ per il grado massimo del multigrafo $G$. La risposta è che $\Delta(G)$ fasce bastano sempre.

::: proposition prop:ogr-timetable (Kőnig)
Gli archi di ogni multigrafo bipartito $G$ si suddividono in $\Delta(G)$ accoppiamenti.
:::

::: proof
Siano $X$ e $Y$ le parti, e sia $k = \Delta(G)$. Prima aggiungi vertici senza archi alla parte più piccola, in modo che $\lvert X \rvert = \lvert Y \rvert = n$. In ogni parte la somma dei gradi è il numero $e$ di archi. Se qualche vertice ha grado minore di $k$, allora $e < kn$, quindi ogni parte ha un vertice di grado minore di $k$. Unisci due vertici così scelti, uno per parte, con un nuovo arco. Ripeti finché ogni grado è $k$.

Ora il multigrafo è $k$-regolare, e il @lem:ogr-degree-hall con $d = k$ dà un accoppiamento perfetto. Toglilo. Il resto è $(k - 1)$-regolare, e se $k - 1 \ge 1$ ha anch'esso un accoppiamento perfetto. Dopo $k$ passi ogni arco sta in uno dei $k$ accoppiamenti. Cancella gli archi e i vertici aggiunti. Gli accoppiamenti restano accoppiamenti, e contengono ogni lezione esattamente una volta.
:::

La @fig:ogr-timetable mostra una scuola piccola con 8 lezioni e l'orario ricavato dalla dimostrazione.

::: figure fig:ogr-timetable {fig=d11-ogr-timetable}
Primo riquadro: tre insegnanti $t_1, t_2, t_3$ e tre classi $c_1, c_2, c_3$, con un arco per ciascuna delle 8 lezioni. Il grado massimo è 3, e i tre colori suddividono gli archi in tre accoppiamenti. Secondo riquadro: l'orario. Ogni colore è una fascia oraria, e la voce è la classe dell'insegnante in quella fascia. L'insegnante $t_2$ ha solo due lezioni ed è libero in una fascia.
:::

D. Kőnig dimostrò il caso regolare nel 1916 [@konig1916]. In D1 gli stessi accoppiamenti completano un rettangolo latino fino a un quadrato latino (@exr:match-latin-square), e le colorazioni d'archi del Capitolo 13 di D1 riguardano grafi non per forza bipartiti. Ecco un altro uso.

::: example ex:ogr-rooks (Torri su caselle segnate)
Su una scacchiera $n \times n$, alcune caselle sono segnate, con esattamente $k \ge 1$ caselle segnate in ogni riga e in ogni colonna. Allora le caselle segnate si suddividono in $k$ insiemi, ciascuno di $n$ caselle con una casella in ogni riga e in ogni colonna. Quindi $n$ torri su caselle segnate possono essere collocate senza che due stiano nella stessa riga o nella stessa colonna. Prendi le righe e le colonne come le due parti, e unisci una riga a una colonna quando la loro casella comune è segnata. Il grafo è $k$-regolare, e la @prop:ogr-timetable lo suddivide in $k$ accoppiamenti perfetti. Un accoppiamento perfetto sceglie una casella segnata in ogni riga, tutte in colonne diverse.
:::

::: check chk:ogr-matchings
1. Nel @lem:ogr-degree-hall, sia $X$ con 3 vertici di grado 2 e $Y$ con 6 vertici di grado 1. C'è un accoppiamento che copre $X$? E uno che copre $Y$?
2. Per mani di quattro carte con tre carte mostrate in ordine, quali sono i gradi nel grafo della @prop:ogr-card-trick, e quante carte può avere al massimo il mazzo?
3. Nella regola di Fitch Cheney, i due cuori sono 3♥ e 9♥. Quale nasconde l'assistente, e quale numero devono mostrare le altre tre carte?
4. L'insegnante $t_1$ tiene 4 lezioni, e ogni altro insegnante e ogni classe ne ha al più 4. Di quante fasce ha bisogno l'orario?
:::
