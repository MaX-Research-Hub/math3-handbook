---
title: Macro e diagrammi di flusso
source: content/F5-computability/01-register-machines/04-rgm-macros.md
source_hash: "2556645f"
translator: agent
reviewed_by: ""
---

Mult richiede già nove istruzioni e un programma che verifica la primalità ne richiederebbe molte di più. I programmatori non scrivono programmi di questo genere istruzione per istruzione. Scrivono righe che stanno per blocchi di istruzioni, e un programma, l'espansore, trasforma le righe in istruzioni. Questa sezione definisce quattro righe, goto, clear, copy e call, e dimostra che l'espansore conserva il significato del programma. D'ora in poi possiamo usare le righe liberamente.

## Quattro macro

Un *programma con macro* è un elenco numerato di righe, dove una riga è un'istruzione o una delle macro seguenti. I registri menzionati sono $r$, $s$ e $a_1, \dots, a_j$, e $k$ è un numero.

1. $\mathrm{goto}\ k$: vai alla riga $k$.
2. $\mathrm{clear}(r)$: imposta $R_r$ a $0$, e passa alla riga successiva.
3. $\mathrm{copy}(r, s)$: imposta $R_s$ al numero contenuto in $R_r$, conserva $R_r$, e passa alla riga successiva.
4. $R_s \leftarrow Q(R_{a_1}, \dots, R_{a_j})$, dove $Q$ è un programma: esegui $Q$ sull'ingresso $R_{a_1}, \dots, R_{a_j}$ nei suoi registri propri. Se l'esecuzione termina, imposta $R_s$ al suo valore $\varphi^{(j)}_Q(R_{a_1}, \dots, R_{a_j})$ e passa alla riga successiva. Se non termina, gira all'infinito.

Come per le istruzioni, un salto di una riga a un numero che non è il numero di una riga arresta il programma con macro, così come la riga $\mathrm{halt}$. Il programma chiamato da una riga vede solo i suoi registri, quindi non può cambiare i registri del programma con macro tranne $R_s$. Lo chiamiamo sottoprogramma.

L'espansione di ogni macro usa registri che il programma con macro non nomina. Sia $m$ il più grande registro nominato dal programma con macro, esclusi i programmi che esso chiama, oppure il numero dei suoi ingressi se questo è maggiore. Un registro di ingressi conserva il suo ingresso anche quando nessuna riga lo nomina, quindi non può servire come registro nuovo. L'espansione prende $z = m + 1$, che nessuna istruzione incrementa, così che $\mathrm{dec}(z, k)$ sia «vai a $k$», e $t = m + 2$ come registro di appoggio per la copia. Ogni riga di chiamata prende il proprio blocco di registri nuovi $u_0, u_1, \dots, u_q$ dopo questi, uno per ogni registro del sottoprogramma e del suo ingresso.

- $\mathrm{goto}\ k$ diventa $\mathrm{dec}(z, k)$.
- $\mathrm{clear}(r)$ diventa due istruzioni: $\mathrm{dec}(r, \cdot)$ esce dal blocco quando $R_r = 0$, e $\mathrm{dec}(z, \cdot)$ ci torna.
- $\mathrm{copy}(r, s)$ diventa nove istruzioni, illustrate nella @fig:rgm-macro: azzera $R_s$; sposta $R_r$ sia in $R_s$ sia in $R_t$; riporta $R_t$ in $R_r$. Il numero $R_r$ sopravvive, passando per $R_t$, e $R_t$ finisce a $0$.
- $R_s \leftarrow Q(R_{a_1}, \dots, R_{a_j})$ diventa quattro parti. Prima azzera $u_0, \dots, u_q$, e copia $R_{a_i}$ in $u_i$ per $i = 1, \dots, j$. Poi vengono le istruzioni di $Q$, con ogni registro $r$ rinominato $u_r$ e ogni salto spostato alla posizione del blocco. Un $\mathrm{halt}$ o un salto fuori da $Q$ porta alla fine di $Q$, e lì $u_0$ viene copiato in $R_s$.

::: figure fig:rgm-macro {fig=f5-rgm-macro width=1.0}
La macro $\mathrm{copy}(1, 2)$ e le nove istruzioni che essa rappresenta, in un programma che nomina $R_0$, $R_1$ e $R_2$. L'espansione usa i registri nuovi $z = R_3$, che non viene mai incrementato, e $t = R_4$. Le istruzioni 1 e 2 svuotano $R_2$, le istruzioni da 3 a 6 spostano $R_1$ in $R_2$ e $R_4$, e le istruzioni da 7 a 9 riportano $R_4$ in $R_1$; «vai a» è $\mathrm{dec}(3, \cdot)$.
:::

Il blocco di una macro costa più di un passo. Se $R_r$ contiene $x$ e $R_s$ contiene $y$, allora $\mathrm{clear}(s)$ richiede $2y + 1$ passi, e $\mathrm{copy}(r, s)$ richiede $(2y + 1) + (4x + 1) + (3x + 1) = 2y + 7x + 3$ passi; con $x = 3$ e $y = 2$ sono $28$ passi. Una chiamata costa l'azzeramento e la copia, i passi dell'esecuzione di $Q$, e la copia del valore.

## L'espansore

L'espansione è essa stessa un algoritmo, la cui uscita è un programma. Esso sostituisce ogni riga con il suo blocco, poi calcola dove inizia ogni blocco, e poi indirizza ogni salto a una riga all'inizio del blocco di quella riga.

::: algorithm alg:rgm-expand (Sviluppa un programma con macro)
1. ingresso: un programma con macro $L_1, \dots, L_n$; sia $m$ il più grande registro che esso nomina, oppure il numero dei suoi ingressi se questo è maggiore
2. $z \leftarrow m + 1$, $t \leftarrow m + 2$, e i registri nuovi delle chiamate inizino a $m + 3$
3. per $j = 1, \dots, n$: sia $B_j$ il blocco di $L_j$, con i suoi salti a righe del programma con macro contrassegnati come tali e i suoi salti interni al blocco contrassegnati dalla loro posizione nel blocco
4. $a_1 \leftarrow 1$, e $a_{j + 1} \leftarrow a_j + |B_j|$ per $j = 1, \dots, n$, così che $B_j$ inizi all'istruzione $a_j$
5. in ogni blocco, sostituisci un salto alla riga $k$ con un salto a $a_k$ quando $1 \le k \le n$ e con un salto a $a_{n + 1}$ altrimenti
6. in ogni blocco $B_j$, sostituisci un salto alla posizione $i$ di $B_j$ con un salto a $a_j + i$
7. restituisci il programma $B_1 B_2 \dots B_n$
:::

La funzione `ExpandK` del pacchetto lo fa quando è dato il numero di ingressi, con `clearBlock`, `copyBlock` e `callBlock` per i blocchi del passo 3. `Expand` è il caso senza ingressi oltre ai registri nominati.

::: proposition prop:rgm-macro (Macro) {lean="none: this library has no programs with macros yet"}
1. Per ogni programma con macro $M$, il programma $\operatorname{Expand}(M)$ dell'@alg:rgm-expand ha le stesse esecuzioni sui registri di $M$. Su ogni ingresso, termina esattamente quando $M$ termina, e allora i registri che $M$ nomina contengono gli stessi numeri in entrambi i casi.
2. Quindi ogni funzione parziale calcolabile da un programma con macro è calcolabile. In particolare, se $f \colon \mathbb{N}^j \rightharpoonup \mathbb{N}$ e $g_1, \dots, g_j \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ sono calcolabili, allora lo è anche la composizione $x \mapsto f(g_1(x), \dots, g_j(x))$, che è definita in $x$ quando tutte le $g_i(x)$ sono definite e $f$ è definita nella tupla dei loro valori.
:::

::: proof
1. Chiamiamo *pulita* una configurazione di $\operatorname{Expand}(M)$ quando la sua prossima istruzione è l'inizio $a_j$ di un blocco, oppure è $a_{n + 1}$, e $R_z = R_t = 0$. Il registro $z$ non viene mai incrementato, quindi contiene $0$ per tutta l'esecuzione. Ogni blocco che usa $t$ lo lascia a $0$. Verifichiamo riga per riga che un blocco avviato in una configurazione pulita fa ciò che la sua riga fa ai registri $R_0, \dots, R_m$. Esso finisce poi in una configurazione pulita all'inizio del blocco della riga a cui $M$ va successivamente. Per un'istruzione e per goto questa è la definizione. Per clear e copy è il conteggio dei cicli sopra. Per una chiamata, il blocco prima azzera $u_0, \dots, u_q$. Quindi la copia rinominata di $Q$ inizia con il suo ingresso in $u_1, \dots, u_j$ e $0$ negli altri registri propri, come in un'esecuzione di $Q$. I suoi passi sono quindi i passi dell'esecuzione di $Q$, rinominati, così il blocco prosegue all'infinito quando quell'esecuzione lo fa. Quando l'esecuzione termina, il blocco copia il valore in $R_s$. Per induzione sul numero di righe eseguite, l'esecuzione di $\operatorname{Expand}(M)$ passa per configurazioni pulite che corrispondono all'esecuzione di $M$ riga per riga. Quando $M$ va a una riga fuori da $1, \dots, n$ o incontra $\mathrm{halt}$, $\operatorname{Expand}(M)$ salta a $a_{n + 1}$ o incontra $\mathrm{halt}$ anch'esso, e termina.
2. La prima parte segue dalla parte 1, poiché il valore è in $R_0$ in entrambe le esecuzioni. Per la composizione, siano $G_1, \dots, G_j$ e $F$ programmi che calcolano $g_1, \dots, g_j$ e $f$. Il programma con macro
$$ R_{k + 1} \leftarrow G_1(R_1, \dots, R_k),\ \dots,\ R_{k + j} \leftarrow G_j(R_1, \dots, R_k),\ R_0 \leftarrow F(R_{k + 1}, \dots, R_{k + j}),\ \mathrm{halt} $$
gira all'infinito quando qualche $g_i(x)$ non è definita, e altrimenti termina con $f(g_1(x), \dots, g_j(x))$ in $R_0$ quando questa è definita, e gira all'infinito quando non lo è.
:::

Il test `TestExpand` del pacchetto esegue molti programmi con macro in entrambi i modi, tramite `RunMacro`, che esegue ogni riga secondo il suo significato, e tramite `Run` sull'espansione, e confronta i registri alla fine.

## Diagrammi di flusso

Un diagramma di flusso rappresenta un programma come caselle unite da frecce. Ha una casella di test per ogni $\mathrm{dec}$, con due uscite, e una casella per ogni esecuzione di $\mathrm{inc}$ e per ogni macro. Una freccia rappresenta ogni «passa alla riga successiva» e ogni salto. La @fig:rgm-flowchart è il diagramma di flusso di Mult. Un ciclo del programma è un ciclo di frecce, e la dimostrazione della @prop:rgm-mult conta i passi di ogni ciclo una volta e moltiplica per il numero di giri. I diagrammi di flusso sono stati il primo modo di scrivere programmi per i computer degli anni '40, e sono ancora il modo più rapido per leggere i cicli di un programma breve.

Per esempio, il quadrato $x \mapsto x^2$ è calcolabile, tramite il programma con macro $R_0 \leftarrow \mathrm{Mult}(R_1, R_1)$, $\mathrm{halt}$. Il suo diagramma di flusso è fatto di due caselle, e la sua espansione è un programma di poche decine di istruzioni che nessuno ha bisogno di scrivere.

::: check chk:rgm-macros
1. Sviluppa il programma con macro $\mathrm{clear}(1), \mathrm{inc}(1), \mathrm{halt}$ in istruzioni semplici. Quali registri usa?
2. Perché l'espansione di $\mathrm{copy}(r, s)$ richiede il registro di appoggio $t$? Che cosa va storto con «sposta $R_r$ in $R_s$»?
3. Perché il blocco di chiamata azzera $u_0, \dots, u_q$ ogni volta che inizia, e non solo una volta all'inizio dell'esecuzione?
:::
