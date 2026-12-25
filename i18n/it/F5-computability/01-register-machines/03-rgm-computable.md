---
title: Funzioni parziali e funzioni calcolabili
source: content/F5-computability/01-register-machines/03-rgm-computable.md
source_hash: "e4a4a1ca"
translator: agent
reviewed_by: ""
---

Un programma trasforma un ingresso in un'uscita quando la sua esecuzione termina, e in nulla quando gira all'infinito. Quindi l'oggetto naturale che un programma calcola è una funzione che può essere indefinita per alcuni ingressi. Questa sezione dà un nome a tali funzioni, definisce quando un programma ne calcola una e scrive programmi per l'aritmetica della scuola.

## Funzioni parziali

::: definition def:rgm-partial-function (Funzione parziale)
Siano $A$ e $B$ degli insiemi. Una **funzione parziale** $f$ da $A$ a $B$, scritta $f \colon A \rightharpoonup B$, è una funzione da un sottoinsieme $\operatorname{dom} f$ di $A$ a $B$. L'insieme $\operatorname{dom} f$ è il *dominio* di $f$. Per $a \in A$ scriviamo $f(a) \downarrow$, e diciamo che $f(a)$ è *definita*, quando $a \in \operatorname{dom} f$, e $f(a) \uparrow$, e diciamo che $f(a)$ è *indefinita*, altrimenti. La funzione parziale è *totale* quando $\operatorname{dom} f = A$.
:::

::: lean def:rgm-partial-function
:::

Una funzione totale è una funzione nel senso di F1, e ogni funzione è una funzione parziale. La funzione vuota, con dominio vuoto, è anch'essa una funzione parziale. Per due espressioni costruite a partire da funzioni parziali, scriviamo $e_1 \simeq e_2$ quando entrambe sono indefinite, oppure entrambe sono definite e uguali. Quindi $f \simeq g$ significa che $f$ e $g$ hanno lo stesso dominio e coincidono su di esso. Una composizione come $f(g(a))$ è definita quando $g(a)$ è definita e $f$ è definita in $g(a)$. È indefinita altrimenti.

## Funzioni calcolabili

Ogni programma, fissato $k$ come numero di ingressi, definisce una funzione parziale.

::: definition def:rgm-computable (Funzione calcolabile)
Sia $P$ un programma e $k \ge 0$. La funzione parziale $\varphi^{(k)}_P \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ *calcolata da* $P$ è definita in $(x_1, \dots, x_k)$ quando l'esecuzione di $P$ sull'ingresso $x_1, \dots, x_k$ termina. Il suo valore in quel punto è il numero contenuto in $R_0$ al termine dell'esecuzione.

Una funzione parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è una **funzione calcolabile** quando $f = \varphi^{(k)}_P$ per un qualche programma $P$. Diciamo allora che $P$ *calcola* $f$.
:::

::: lean def:rgm-computable
:::

Quindi $P$ calcola $f$ quando due condizioni valgono per ogni ingresso $x$: l'esecuzione su $x$ termina esattamente quando $f(x)$ è definita, e quando termina, $R_0$ contiene $f(x)$. Una funzione totale è calcolabile quando qualche programma termina su ogni ingresso con il valore giusto. Le funzioni calcolabili sono dette anche funzioni parzialmente calcolabili, e alcuni libri le chiamano funzioni ricorsive parziali, per un motivo che il Capitolo 4 spiega. Scriviamo $\varphi_P$ per $\varphi^{(k)}_P$ quando $k$ è chiaro.

Ogni programma calcola esattamente una funzione parziale di $k$ argomenti per ogni $k$, e molti programmi calcolano la stessa funzione. Il programma Add dell'@eq:rgm-add calcola $(x, y) \mapsto x + y$ per la @prop:rgm-add. Il programma Loop calcola la funzione vuota, per ogni $k$. Il programma vuoto e il programma $\mathrm{halt}$ calcolano la funzione costante $0$. Il programma $\mathrm{inc}(0), \mathrm{halt}$ calcola la funzione costante $1$.

## Moltiplicazione

Un prodotto $xy$ è $y$ sommato $x$ volte. Il programma Mult aggiunge $y$ a $R_0$ una volta per ogni unità di $x$. Per aggiungere $y$ e conservarlo, sposta $R_2$ sia in $R_0$ sia in $R_3$, e poi sposta $R_3$ di nuovo in $R_2$. Il registro $4$ non viene mai incrementato, quindi $\mathrm{dec}(4, k)$ significa «vai a $k$».

$$ \begin{array}{llcll} 1 & \mathrm{dec}(1, 9) & \quad & 6 & \mathrm{dec}(3, 1) \\ 2 & \mathrm{dec}(2, 6) & & 7 & \mathrm{inc}(2) \\ 3 & \mathrm{inc}(0) & & 8 & \mathrm{dec}(4, 6) \\ 4 & \mathrm{inc}(3) & & 9 & \mathrm{halt} \\ 5 & \mathrm{dec}(4, 2) & & & \end{array} $$ {#eq:rgm-mult}

Un elenco di istruzioni con salti è difficile da leggere, e un diagramma di flusso rappresenta lo stesso programma con caselle e frecce. La @fig:rgm-flowchart è il diagramma di flusso di Mult.

::: figure fig:rgm-flowchart {fig=f5-rgm-flowchart width=0.95}
Il diagramma di flusso di Mult. Una casella di test chiede se un registro contiene $0$; la sua freccia «no» sottrae $1$ dal registro. Il ciclo interno a sinistra sposta $R_2$ in $R_0$ e $R_3$, il ciclo interno a destra sposta $R_3$ di nuovo in $R_2$, e il ciclo esterno esegue una volta per ogni unità di $R_1$. I numeri piccoli sono le istruzioni corrispondenti a ogni casella.
:::

::: proposition prop:rgm-mult (Moltiplicazione) {lean="none: the proof follows a run of the program step by step, and it is long"}
Su ogni ingresso $x, y$, il programma Mult dell'@eq:rgm-mult termina dopo $x(7y + 3) + 1$ passi, con $xy$ in $R_0$.
:::

::: proof
Mostriamo che da $(1; a, b, y, 0, 0)$ con $b > 0$, l'esecuzione raggiunge $(1; a + y, b - 1, y, 0, 0)$ dopo $7y + 3$ passi. L'istruzione 1 sottrae $1$ da $R_1$, in $1$ passo. Il ciclo delle istruzioni da 2 a 5 si ripete $y$ volte, e ogni giro di $4$ passi sposta un'unità da $R_2$ a $R_0$ e a $R_3$. Poi l'istruzione 2 trova $R_2 = 0$ e salta a 6, in $1$ passo. Ora $R_0 = a + y$, $R_2 = 0$ e $R_3 = y$. Il ciclo delle istruzioni da 6 a 8 si ripete $y$ volte, e ogni giro di $3$ passi sposta un'unità da $R_3$ di nuovo in $R_2$. Poi l'istruzione 6 trova $R_3 = 0$ e salta a 1, in $1$ passo. Il totale è $1 + 4y + 1 + 3y + 1 = 7y + 3$.

Per induzione sul numero di giri, l'esecuzione raggiunge $(1; xy, 0, y, 0, 0)$ dopo $x(7y + 3)$ passi. Poi l'istruzione 1 trova $R_1 = 0$ e salta a 9, che è halt.
:::

Sull'ingresso $3, 4$ l'esecuzione richiede $3 \cdot 31 + 1 = 94$ passi e produce $12$. Il numero di passi cresce come $7xy$, molto più rapidamente della grandezza degli ingressi scritti in decimale. La velocità non ha alcun ruolo in questo capitolo. Un programma che calcola una funzione è sufficiente, per quanto lentamente esegua, e il Capitolo 14 tornerà sulla velocità.

La stessa idea dà la sottrazione troncata, la funzione $x \mathbin{\dot -} y$ che è $x - y$ quando $x \ge y$ e $0$ altrimenti. Il programma Monus del pacchetto prende prima un'unità da $R_1$ per ogni unità di $R_2$, e poi sposta il resto di $R_1$ in $R_0$. Sull'ingresso $5, 2$ termina dopo $17$ passi con $3$.

## Divisione con resto

Per $x \in \mathbb{N}$ e $y \ge 1$, la divisione con resto dà gli unici $q, s \in \mathbb{N}$ con $x = qy + s$ e $s < y$. Il programma Div conta le unità di $x$ in giri di $y$. In ogni giro sposta le unità di $R_2$ in $R_3$ una alla volta, e prende un'unità da $R_1$ per ciascuna. Quando $R_2$ si svuota, un giro è completo: aggiunge $1$ a $R_0$ e sposta $R_3$ di nuovo in $R_2$. Quando $R_1$ si svuota per prima, $R_3$ contiene le unità dell'ultimo giro, incompleto, che sono il resto.

$$ \begin{array}{llcll} 1 & \mathrm{dec}(2, 5) & \quad & 6 & \mathrm{dec}(3, 1) \\ 2 & \mathrm{dec}(1, 9) & & 7 & \mathrm{inc}(2) \\ 3 & \mathrm{inc}(3) & & 8 & \mathrm{dec}(4, 6) \\ 4 & \mathrm{dec}(4, 1) & & 9 & \mathrm{halt} \\ 5 & \mathrm{inc}(0) & & & \end{array} $$ {#eq:rgm-div}

::: proposition prop:rgm-div (Divisione) {lean="none: the proof follows a run of the program step by step, and it is long"}
Siano $x, y \in \mathbb{N}$. Se $y \ge 1$, l'esecuzione di Div dell'@eq:rgm-div su $x, y$ termina con il quoziente $q$ di $x$ per $y$ in $R_0$ e il resto $s$ in $R_3$. Se $y = 0$, l'esecuzione non termina mai. Quindi Div calcola la funzione parziale $(x, y) \mapsto \lfloor x / y \rfloor$, indefinita quando $y = 0$.
:::

::: proof
Sia $y \ge 1$. Affermiamo che ogni volta che l'esecuzione si trova all'istruzione 1, esistono numeri $q$ e $s$ con $s \le y$ e $qy + s \le x$, e i registri contengono
$$ R_0 = q, \quad R_1 = x - (qy + s), \quad R_2 = y - s, \quad R_3 = s, \quad R_4 = 0. $$
All'inizio ciò vale con $q = s = 0$. Supponiamo che valga all'istruzione 1. Se $R_2 > 0$, dunque $s < y$, l'istruzione 1 sottrae da $R_2$. Se ora $R_1 > 0$, le istruzioni da 2 a 4 sottraggono da $R_1$, aggiungono a $R_3$ e tornano a 1, e l'affermazione vale con $s + 1$ al posto di $s$. Se $R_1 = 0$, l'istruzione 2 salta ad arresto. Se $R_2 = 0$, dunque $s = y$, l'istruzione 1 salta a 5, che aggiunge $1$ a $R_0$, e le istruzioni da 6 a 8 riportano $R_3$ in $R_2$, quindi tornano a 1. L'affermazione vale con $q + 1$ e $0$ al posto di $q$ e $s$.

Ogni passo attraverso l'istruzione 2 diminuisce $R_1$, che non può scendere sotto $0$, quindi l'esecuzione termina. Termina all'istruzione 2 con $R_1 = 0$, cioè $x = qy + s$, con $R_2 = y - s - 1$ dopo la sottrazione all'istruzione 1, quindi $s < y$. Quindi $q$ è il quoziente e $s$ il resto, e si trovano in $R_0$ e $R_3$.

Sia $y = 0$. All'inizio $R_2 = R_3 = 0$, quindi l'istruzione 1 salta a 5, $R_0$ guadagna $1$, e l'istruzione 6 salta di nuovo a 1, con $R_2 = R_3 = 0$ di nuovo. L'esecuzione gira all'infinito attraverso queste tre istruzioni.
:::

La @fig:rgm-division segue i registri sull'ingresso $17, 5$. L'esecuzione richiede $124$ passi e termina nella configurazione $(9; 3, 0, 2, 2, 0)$, con $17 = 3 \cdot 5 + 2$. Il test `TestStatedRuns` del pacchetto verifica le $125$ configurazioni di questa esecuzione. Il programma Rem del pacchetto esegue Div e poi sposta $R_3$ in $R_0$, quindi calcola il resto $x \bmod y$; su $17, 5$ termina dopo $138$ passi con $2$.

::: figure fig:rgm-division {fig=f5-rgm-division width=1.0}
I registri di Div sull'ingresso $17, 5$, in funzione del passo $t$. $R_1$ conta all'indietro i $17$. $R_2$ e $R_3$ si scambiano i $5$ avanti e indietro: ogni volta che $R_2$ si svuota, $R_0$ guadagna $1$ e $R_3$ riversa di nuovo in $R_2$. A $t = 124$ l'esecuzione termina con il quoziente $3$ in $R_0$ e il resto $2$ in $R_3$.
:::

L'esecuzione di Div su $x, 0$ non termina mai, e non ripete nemmeno una configurazione, poiché $R_0$ cresce di $1$ ogni tre passi. Questo è l'esempio promesso nella @sec:rgm-machines: un test per le configurazioni ripetute non può di per sé dimostrare che un'esecuzione non termina mai. Se qualche altro test possa farlo è il problema dell'arresto del Capitolo 6.

::: check chk:rgm-computable
1. Quale funzione parziale di un argomento calcola il programma $\mathrm{dec}(1, 3), \mathrm{dec}(2, 2)$? Quale di due argomenti?
2. Quanti passi richiede Mult sull'ingresso $0, y$, e sull'ingresso $x, 0$?
3. È totale la funzione $x \mapsto x \mathbin{\dot -} 1$? È totale la funzione $(x, y) \mapsto \lfloor x / y \rfloor$ su $\mathbb{N}^2$? Su $\mathbb{N} \times \{ 1, 2, 3, \dots \}$?
:::
