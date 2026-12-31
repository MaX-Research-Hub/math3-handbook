---
title: Soluzioni
source: content/D11-olympiad-combinatorics/02-invariants/solutions.md
source_hash: "2f718dd8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ivt-what-stays
1. La somma sulla lavagna è un invariante, poiché la mossa toglie $a + b$ e aggiunge $a + b$. Parte da 55, quindi l'ultimo numero è 55, qualunque sia l'ordine delle mosse.
2. Con una moneta girata per mossa, i quattro stati HH, HT, TT, TH formano un ciclo di quattro archi e c'è una sola componente connessa. Con entrambe le monete girate, HH è unito a TT e HT a TH, e ci sono due componenti.
3. Per $a, b \ge 0$ si ha $\lvert a - b \rvert \le \max(a, b)$, quindi il nuovo numero non è maggiore del numero massimo sulla lavagna. L'ultimo numero è al più 10 e, essendo dispari, è al più 9.
:::

::: answer chk:ivt-parity
1. No. Una mossa del cavallo porta da una casella chiara a una scura o viceversa, quindi il colore della casella del cavallo cambia a ogni mossa. Dopo 25 mosse si trova sul colore opposto.
2. Girare tre bicchieri cambia il numero di bicchieri rivolti verso l'alto di $-3$, $-1$, $1$ oppure $3$, un numero dispari, quindi la parità di questo numero cambia a ogni mossa. Passa da 0 a 8, entrambi pari, quindi il numero di mosse è pari. Quattro mosse che funzionano, con i bicchieri numerati da 1 a 8, sono $\{1, 7, 8\}$, $\{2, 7, 8\}$, $\{3, 7, 8\}$ e $\{4, 5, 6\}$: i bicchieri 7 e 8 vengono girati tre volte e gli altri una volta.
3. No. La lampada 1 è nella classe 1 e la lampada 5 nella classe 2, quindi $c_0 = 0$, $c_1 = 1$ e $c_2 = 1$, e $c_0 + c_1$ è dispari.
:::

::: answer chk:ivt-remainders
1. Marrone. Tutti possono diventare marroni solo se $g \equiv c \pmod 3$, e $14 \equiv 17$. Per il grigio servirebbe $15 \equiv 17$ e per il cremisi $14 \equiv 15$, ed entrambe falliscono. L'@exr:ivt-chameleons mostra che il colore marrone è raggiungibile.
2. $W = 0 \cdot 1000 + 1 \cdot 1011 = 1011 \equiv 1 \pmod 5$, quindi il gioco si può vincere solo nel vertice 1.
3. MIIIIII ha 6 lettere I e MUUU non ne ha nessuna, e 3 divide sia 6 sia 0, quindi la proposizione le esclude. MUII ha 2 lettere I e la proposizione non la esclude. (Si può ottenere: MI, MII, MIIII, MIIIIIIII, MIIIIIIIIU, MUIIIIIU, MUIIUU, MUII.)
:::

::: answer chk:ivt-algebraic
1. Il prodotto di $1 + x$ è $2 \cdot 3 \cdot 4 \cdot 5 = 120$, quindi l'ultimo numero $x$ soddisfa $1 + x = 120$ e $x = 119$.
2. La somma dei reciproci è un invariante, $2 + 3 + 6 = 11$, quindi l'ultimo numero è $\frac{1}{11}$.
3. Si parte da $3, 4, 12$, con prodotto 144, e si applica la mossa a $a = 3$, $b = 4$. La nuova coppia è $\frac{9 - 16}{5} = -\frac75$ e $\frac{12 + 12}{5} = \frac{24}{5}$, e il prodotto diventa $-\frac75 \cdot \frac{24}{5} \cdot 12 = -\frac{2016}{25}$.
:::

::: answer chk:ivt-permutations
1. In $2\,4\,1\,3$ le inversioni sono $(2, 1)$, $(4, 1)$ e $(4, 3)$, quindi ce ne sono 3. In $4\,3\,2\,1$ ogni coppia è un'inversione, quindi ce ne sono $\binom42 = 6$.
2. No. L'elenco è $15, 14, \dots, 1, 16$. I primi 15 elementi sono in ordine inverso, il che dà $\binom{15}{2} = 105$ inversioni, e l'elemento 16 in fondo non ne aggiunge nessuna. Con $d = 0$ la somma è 105, che è dispari.
3. Si scambiano i primi due elementi di $1\,2\,3$ per ottenere $2\,1\,3$, e poi gli ultimi due per ottenere $2\,3\,1$. Sono necessari due scambi: un solo scambio darebbe una permutazione dispari. Le inversioni sono $(2, 1)$ e $(3, 1)$, due, quindi la permutazione è pari.
:::

::: answer chk:ivt-complete
1. Le lampade 2 e 3 si trovano nelle classi 2 e 0, quindi $c_0 = 1$, $c_1 = 0$, $c_2 = 1$, e $c_0 + c_1$ è dispari: lo stato non è raggiungibile. Le lampade 1, 2, 4, 5 danno $c_0 = 0$, $c_1 = 2$, $c_2 = 2$, quindi entrambe le somme sono pari, e le mosse su $\{1, 2, 3\}$ e $\{3, 4, 5\}$ raggiungono lo stato.
2. Le somme di riga $(r_1, r_2)$ sono $(2, 0)$, $(1, 1)$ oppure $(0, 2)$, e le somme di colonna sono una delle stesse tre. Ciascuna delle $3 \cdot 3 = 9$ coppie appartiene a una classe.
3. No. L'elenco ha la singola inversione $(8, 7)$ e lo spazio vuoto è nell'angolo, quindi $\operatorname{inv} + d = 1$ è dispari.
:::

## Esercizi

::: solution exr:ivt-board-thirty
La somma sulla lavagna cambia di $\lvert a - b \rvert - (a + b) = -2\min(a, b)$, un numero pari, quindi la sua parità è un invariante. Parte da $1 + 2 + \dots + 30 = 465$, che è dispari. Alla fine la somma è l'ultimo numero, quindi è dispari.
:::

::: solution exr:ivt-cups
Girare quattro bicchieri cambia il numero di bicchieri rivolti verso l'alto di $-4$, $-2$, $0$, $2$ oppure $4$, quindi la sua parità è un invariante. Parte da 0 e dovrebbe finire a 7, e questo è impossibile. Con cinque bicchieri per mossa, chiama i bicchieri $A, B, C, D, 1, 2, 3$ e gira $\{A, B, C, D, 1\}$, $\{A, B, C, D, 2\}$ e $\{A, B, C, D, 3\}$. Ciascuno tra $A, B, C, D$ viene girato tre volte e ciascuno tra 1, 2, 3 una volta, quindi ogni bicchiere viene girato un numero dispari di volte e finisce rivolto verso l'alto.
:::

::: solution exr:ivt-inversions-count
In $5\,1\,4\,2\,3$ l'elemento 5 precede quattro elementi minori e l'elemento 4 ne precede due, quindi ci sono 6 inversioni. In $2\,3\,4\,5\,1$ solo l'elemento 1 è fuori posto, ed è dopo quattro elementi maggiori, quindi ce ne sono 4. Entrambe le permutazioni sono pari.
:::

::: solution exr:ivt-sum-board
Una mossa abbassa la somma sulla lavagna di 1 e abbassa anche il numero di elementi sulla lavagna di 1. Quindi la somma meno il conteggio è un invariante. Parte da $210 - 20 = 190$. Alla fine resta un solo numero $x$, e $x - 1 = 190$, quindi $x = 191$.
:::

::: solution exr:ivt-difference-final
La somma parte da 55, che è dispari, quindi l'ultimo numero è dispari. Per le domande della Sezione 1, il numero massimo non cresce mai, quindi l'ultimo numero è al più 10. È quindi uno tra $1, 3, 5, 7, 9$.

Ciascuno di essi può essere l'ultimo numero. Le mosse $(10, 9)$, $(8, 7)$, $(6, 5)$, $(4, 3)$, $(2, 1)$ lasciano cinque 1, e quattro di essi si cancellano a coppie in 0: l'ultimo numero è 1. Le mosse $(10, 7)$, $(9, 8)$, $(6, 5)$, $(4, 3)$, $(2, 1)$ lasciano $3, 1, 1, 1, 1$; i quattro 1 si cancellano in 0 e l'ultimo numero è 3. Le mosse $(2, 3)$, $(4, 5)$, $(6, 7)$, $(8, 9)$ lasciano $1, 1, 1, 1, 1, 10$. Sottrai $j$ degli 1 dal 10, uno alla volta, per ottenere $10 - j$, e cancella a coppie gli altri $5 - j$ numeri 1. Con $j = 5$, $j = 3$ e $j = 1$ l'ultimo numero è 5, 7 e 9.
:::

::: solution exr:ivt-chameleons
Scrivi lo stato come (grigio, marrone, cremisi), partendo da $(14, 15, 17)$. Quattordici incontri tra un camaleonte grigio e uno cremisi danno $(0, 43, 3)$. Un incontro tra un camaleonte marrone e uno cremisi dà $(2, 42, 2)$. Altri due incontri tra un camaleonte grigio e uno cremisi danno $(0, 46, 0)$, e tutti i 46 camaleonti sono marroni.
:::

::: solution exr:ivt-product-board
Per la @prop:ivt-product-board il prodotto di $1 + x$ su tutta la lavagna è un invariante. Parte da $2 \cdot 3 \cdots (n + 1) = (n + 1)!$, quindi l'ultimo numero è $(n + 1)! - 1$.
:::

::: solution exr:ivt-harmonic
Poiché $\frac{a + b}{ab} = \frac1a + \frac1b$, la somma dei reciproci dei numeri è un invariante. Parte da $1 + \frac12 + \dots + \frac16 = \frac{49}{20}$. L'ultimo numero è il suo reciproco, $\frac{20}{49}$.
:::

::: solution exr:ivt-cycle-parity
Un ciclo $(a_1\,a_2 \dots a_m)$ è il prodotto di $m - 1$ scambi di $a_1$ con $a_2$, poi $a_1$ con $a_3$, e così via fino a $a_1$ con $a_m$, eseguiti dall'ultimo al primo. Un punto fisso è un ciclo con $m = 1$ e non richiede alcuno scambio. Se i cicli di $p$ hanno lunghezze $m_1, \dots, m_c$, allora $p$ è un prodotto di $\sum (m_j - 1) = n - c$ scambi, e per il @cor:ivt-swap-count $\operatorname{inv}(p) \equiv n - c \pmod 2$. Un ciclo di lunghezza pari $m$ insieme a $n - m$ punti fissi ha $c = n - m + 1$ cicli, quindi $n - c = m - 1$ è dispari.
:::

::: solution exr:ivt-shifted-fifteen
No. L'elenco è $16, 1, 2, \dots, 15$. L'elemento 16 si trova davanti a 15 elementi minori, e gli altri sono in ordine, quindi ci sono 15 inversioni. Lo spazio vuoto dista 3 righe e 3 colonne dall'angolo in basso a destra, quindi $d = 6$. La somma $15 + 6 = 21$ è dispari, e per il @thm:ivt-fifteen la posizione non è risolvibile.
:::

::: solution exr:ivt-knights
Nomina le caselle per riga (alta, media, bassa) e colonna (sinistra, centrale, destra). Dal centro non è possibile nessuna mossa del cavallo, e le mosse del cavallo tra le altre otto caselle formano un unico ciclo: in alto a sinistra, a destra al centro, in basso a sinistra, in alto al centro, in basso a destra, a sinistra al centro, in alto a destra, in basso al centro, e di nuovo in alto a sinistra. Un cavallo si muove verso un vicino libero su questo ciclo, quindi nessun cavallo può superare un altro, e l'ordine dei quattro cavalli lungo il ciclo è un invariante.

Gli angoli percorrono il ciclo nell'ordine in alto a sinistra, in basso a sinistra, in basso a destra, in alto a destra. All'inizio i colori in questo ordine sono bianco, nero, nero, bianco: i due cavalli bianchi sono vicini nell'ordine ciclico. Con i cavalli bianchi su due angoli opposti, i colori in questo ordine si alternano: bianco, nero, bianco, nero. Quindi quella disposizione non è raggiungibile. (Una ricerca al calcolatore trova 280 disposizioni raggiungibili, tra cui quella con i colori invertiti, che richiede 16 mosse.)
:::

::: solution exr:ivt-bfs-code
Cambia `Moves` in una scatola di 2 righe e 3 colonne, e `Solved` in $1\,2\,3\,4\,5\,0$. La ricerca trova 360 posizioni. La più lontana richiede 21 mosse, e c'è una sola posizione di questo tipo: $4\,5$ e lo spazio vuoto nella riga superiore, $1\,2\,3$ nella riga inferiore. Una mossa verticale scambia due elementi dell'elenco distanti tre posizioni, quindi la dimostrazione del @thm:ivt-fifteen vale anche con $d$ la distanza dello spazio vuoto dall'angolo in basso a destra. La parità di $\operatorname{inv} + d$ divide le $6! = 720$ disposizioni in due metà di 360, e la ricerca raggiunge tutte quelle di una metà, quindi il test è completo.
:::

::: solution exr:ivt-lean
Prendi un tipo induttivo con tre costruttori per le lettere, e una relazione induttiva `Derivable` su liste di lettere con un costruttore per la parola iniziale MI e uno per ogni regola. Il conteggio delle lettere I è `List.count`. La dimostrazione è un'induzione su `Derivable` con l'enunciato «il conteggio non è divisibile per 3», e ogni caso è un breve calcolo con `omega` modulo 3, come nella dimostrazione della @prop:ivt-miu. L'Archive di Mathlib contiene un trattamento completo del puzzle nei suoi file sul linguaggio MIU. Per lo scambio, `Equiv.Perm.sign_swap` di Mathlib afferma che il segno di `Equiv.swap x y` è $-1$ quando $x \ne y$.
:::

::: solution exr:ivt-pentagon-win
Indica con $v_i$ la variazione prodotta dal turno nel vertice $i$ con $m = 1$: aggiunge 2 nel vertice $i$ e $-1$ nei vertici $i + 2$ e $i + 3$. Un turno con un certo $m$ aggiunge $m v_i$, quindi ogni combinazione intera di $v_0, \dots, v_4$ è la variazione prodotta da una successione di turni. Due combinazioni bastano. Prima,
$$ v_0 - v_1 + v_2 = (1, -2, 1, 0, 0) , $$
e ruotando il pentagono, per ogni vertice $u$ una qualche combinazione aggiunge 1 ai due vicini di $u$ e $-2$ in $u$. Seconda,
$$ -3v_0 + 3v_1 - v_2 + v_4 = (-5, 5, 0, 0, 0) , $$
quindi una qualche combinazione sposta 5 da un vertice qualsiasi al successivo.

Sia $k \equiv W \pmod 5$, e sia $y$ lo stato finale con 2011 nel vertice $k$ meno lo stato iniziale. Allora la somma delle componenti di $y$ è 0, e la loro somma pesata è $2011k - W \equiv k - W \equiv 0 \pmod 5$. Numera i vertici a partire da $k$, in modo che $k$ sia il vertice 0. Usa la prima combinazione nel vertice 3 per annullare la componente nel vertice 4. Poi usa nel vertice 2 per annullare la componente nel vertice 3, e nel vertice 1 per annullare quella nel vertice 2. Ogni passaggio mantiene gli annullamenti già fatti. Ciò che resta è $(a, b, 0, 0, 0)$, e i turni usati non cambiano la somma né la somma pesata modulo 5. Quindi $a + b = 0$ e $b \equiv 0 \pmod 5$: il resto è un multiplo della seconda combinazione. Mettendo insieme i passaggi si scrive $y$ come combinazione intera dei $v_i$, e i turni di quella combinazione vincono il gioco in $k$.
:::

::: hint exr:ivt-miu-complete
Il raddoppio dà $\mathrm{M}\mathrm{I}^{2^j}$, e le potenze di 2 modulo 3 seguono l'andamento $1, 2, 1, 2, \dots$. Scegli $j$ con $2^j \ge k$ e $2^j \equiv k \pmod 3$, e scrivi $2^j - k = 3t$. Sostituisci $t$ blocchi III alla fine con U, e cancella le lettere U a coppie. Se $t$ è dispari, aggiungi prima una U con la regola 1.
:::

::: solution exr:ivt-lamps-circle
Numera le lampade $0, 1, \dots, n - 1$ lungo il cerchio, e leggi i numeri modulo $n$. Come nella riga, l'ordine delle mosse non conta, e ogni mossa è annullabile.

Supponi $3 \nmid n$. Le mosse su $\{k, k + 1, k + 2\}$ e $\{k + 1, k + 2, k + 3\}$ insieme commutano solo le lampade $k$ e $k + 3$. Poiché $3 \nmid n$, i passi di 3 lungo il cerchio visitano ogni lampada, quindi una catena di queste coppie commuta due lampade qualsiasi e nessuna altra. Una mossa commuta $k$, $k + 1$, $k + 2$, e la coppia $\{k + 1, k + 2\}$ ne commuta due di nuovo, quindi la lampada $k$ si può commutare senza commutare altre lampade. Allora ogni stato è raggiungibile.

Supponi $3 \mid n$. Allora la classe di una lampada modulo 3 è ben definita lungo tutto il cerchio, e una mossa commuta una lampada per ogni classe. Come nella @prop:ivt-lamps, $c_0 + c_1$ e $c_1 + c_2$ modulo 2 sono invarianti, quindi sono raggiungibili solo gli stati con $c_0$, $c_1$, $c_2$ tutti della stessa parità, che sono un quarto degli stati, $2^{n-2}$. Tutti essi sono raggiungibili. Due lampade della stessa classe sono collegate da una catena di passi di 3. Quindi le mosse di coppia sopra commutano due lampade qualsiasi della stessa classe, e raggiungono ogni stato con tutti e tre i conteggi pari. Un'altra mossa rende tutti e tre i conteggi dispari, e le mosse di coppia raggiungono poi ogni stato con tutti e tre i conteggi dispari.
:::

::: solution exr:ivt-chameleon-rule
Se tutti i camaleonti finiscono cremisi, allora $g = b = 0$ alla fine, quindi $g \equiv b \pmod 3$ alla fine, e quindi anche all'inizio per la Sezione 3. Se tutti i camaleonti sono grigi e ce ne sono $3t \ge 3$, nessun incontro è possibile e restano grigi; lo stesso vale per i marroni.

Supponi $g \equiv b \pmod 3$ esclusa l'eccezione, e di' $g \ge b$. Finché $g > b$, riduci $g - b$ di 3 come segue. Se $c \ge 1$, un incontro tra un camaleonte grigio e uno cremisi dà $(g - 1, b + 2, c - 1)$. Se $c = 0$, allora $b \ge 1$: per $b = 0$ ci si troverebbe nell'eccezione. Un incontro tra un camaleonte grigio e uno marrone dà $(g - 1, b - 1, 2)$, che mantiene $g - b$, e poi segue un incontro tra un grigio e un cremisi. In ogni caso $g > b$ prima del passaggio garantisce $g \ge 1$. Quando $g = b$, $g$ incontri tra un camaleonte grigio e uno marrone rendono tutti i camaleonti cremisi.
:::

::: hint exr:ivt-fifteen-solvable
Sposta lo spazio vuoto nell'angolo in basso a destra; allora $d = 0$ e la permutazione delle tessere è pari. Dimostra che le tre tessere di un blocco due per due con lo spazio vuoto possono essere permutate ciclicamente. Poi porta tre tessere qualsiasi in un blocco così, permutale ciclicamente e annulla le prime mosse: così tre tessere qualsiasi possono essere permutate ciclicamente. Dimostra poi che ogni permutazione pari è un prodotto di cicli di lunghezza 3.
:::
