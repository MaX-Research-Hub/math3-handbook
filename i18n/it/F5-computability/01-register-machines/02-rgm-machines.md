---
title: Macchine a registri
source: content/F5-computability/01-register-machines/02-rgm-machines.md
source_hash: "d8ef4e91"
translator: agent
reviewed_by: ""
---

La macchina a registri ha la memoria più semplice che si possa immaginare: una fila di caselle, ognuna contenente un numero naturale. Ha tre tipi di istruzioni, e un programma è un elenco numerato di esse. Questa sezione definisce la macchina, i suoi programmi e le sue esecuzioni, ed esegue due programmi, uno che somma e uno che non si ferma mai.

## Registri e istruzioni

::: definition def:rgm-machine (Macchina a registri)
Una **macchina a registri** ha infiniti registri $R_0, R_1, R_2, \dots$. Ogni registro contiene un numero naturale e, a ogni istante, tutti tranne un numero finito di registri contengono $0$. La macchina esegue un programma e conserva il numero dell'istruzione successiva del programma, che chiamiamo $\ell$.
:::

::: lean def:rgm-machine
:::

Scriviamo $R_r$ sia per il registro sia per il numero che contiene. I registri non hanno limite: un registro può contenere $10^{100}$ così come $3$, e un programma può usare tanti registri quanti ne nomina. Questa è l'assenza del limite prefissato che la @sec:rgm-algorithms richiede a un algoritmo. Un programma nomina solo un numero finito di registri, quindi ogni esecuzione ne usa un numero finito.

::: definition def:rgm-program (Programma)
Un'istruzione è una delle seguenti, dove $r$ e $k$ sono numeri naturali:

1. $\mathrm{inc}(r)$: aggiunge $1$ a $R_r$ e passa all'istruzione successiva;
2. $\mathrm{dec}(r, k)$: se $R_r > 0$, sottrae $1$ da $R_r$ e passa all'istruzione successiva; se $R_r = 0$, va all'istruzione $k$;
3. $\mathrm{halt}$: si ferma.

Un **programma** è un elenco finito $I_1, I_2, \dots, I_n$ di istruzioni, con $n \ge 0$. Il numero $j$ di $I_j$ è la sua posizione nell'elenco, e l'istruzione successiva a $I_j$ è $I_{j + 1}$.
:::

::: lean def:rgm-program
:::

La @fig:rgm-instructions disegna le tre istruzioni come caselle. Un incremento ha un'uscita e un decremento ne ha due: il test «$R_r$ è zero?» sceglie tra loro. Un programma in questo senso è chiamato anche programma a registri, quando il contesto comprende altri tipi di programma.

::: figure fig:rgm-instructions {fig=f5-rgm-instructions width=1.0}
Le tre istruzioni, in posizione $j$ di un programma. (a) $\mathrm{inc}(r)$ aggiunge $1$ a $R_r$ e passa a $j + 1$. (b) $\mathrm{dec}(r, k)$ sottrae $1$ da $R_r$ e passa a $j + 1$ quando $R_r > 0$, e salta a $k$ quando $R_r = 0$. (c) $\mathrm{halt}$ non ha uscita.
:::

Non esiste l'istruzione «vai a $k$». Un registro $z$ che nessuna istruzione del programma aumenta contiene $0$ per tutta l'esecuzione, se contiene $0$ all'inizio, e allora $\mathrm{dec}(z, k)$ salta sempre a $k$. I programmi di questo capitolo usano un tale registro per i salti, e scriviamo «vai a $k$» per $\mathrm{dec}(z, k)$.

## Configurazioni, passi ed esecuzioni

::: definition def:rgm-configuration (Configurazione, passo, esecuzione)
Sia $P = I_1, \dots, I_n$ un programma.

1. Una **configurazione di una macchina** è una terna $(\ell; r_0, r_1, \dots, r_m)$: il numero $\ell$ dell'istruzione successiva e i numeri nei registri $R_0, \dots, R_m$. Qui $m$ è almeno il numero degli ingressi e almeno ogni registro che $P$ nomina, e ogni registro oltre $R_m$ contiene $0$.
2. La configurazione è *in arresto* se $\ell$ non è uno tra $1, \dots, n$, oppure se $I_\ell$ è $\mathrm{halt}$.
3. Se la configurazione $c$ non è in arresto, un *passo* esegue $I_\ell$ come nella @def:rgm-program e produce la configurazione successiva $c'$. Una configurazione in arresto non ha configurazione successiva.
4. L'*esecuzione* di $P$ con ingressi $x_1, \dots, x_k$ parte dalla configurazione $c_0 = (1; 0, x_1, \dots, x_k, 0, \dots, 0)$, con l'ingresso in $R_1, \dots, R_k$ e $0$ in ogni altro registro, e compie passi $c_0, c_1, c_2, \dots$ finché può. L'esecuzione *si ferma* dopo $t$ passi se $c_t$ è in arresto. Altrimenti l'esecuzione è infinita.
5. La **traccia di un calcolo** è l'elenco $c_0, c_1, \dots$ delle configurazioni di un'esecuzione, finito quando l'esecuzione si ferma e infinito quando non lo fa.
:::

::: lean def:rgm-configuration
:::

Un'esecuzione è determinata dal programma e dall'ingresso: ogni configurazione che non è in arresto ha esattamente una configurazione successiva. Questa è la richiesta della @sec:rgm-algorithms che ogni passo sia determinato dalle istruzioni e dai dati correnti. Un salto a un numero che non è il numero di un'istruzione è permesso, e mette l'esecuzione in arresto, come $\mathrm{halt}$. In particolare il programma vuoto, con $n = 0$, si ferma subito su ogni ingresso.

L'esecuzione è un algoritmo sulle configurazioni, e il pacchetto Go `examples/F5/regm` la realizza.

::: algorithm alg:rgm-run (Eseguire un programma)
1. ingressi: un programma $P = I_1, \dots, I_n$, un ingresso $x_1, \dots, x_k$ e un limite $N$ sul numero di passi
2. $c \leftarrow (1; 0, x_1, \dots, x_k, 0, \dots, 0)$, $t \leftarrow 0$
3. finché $c$ non è in arresto: se $t = N$, fermarsi e segnalare che l'esecuzione non si è fermata dopo $N$ passi; altrimenti $c \leftarrow c'$ e $t \leftarrow t + 1$
4. restituire $t$ e $R_0$ di $c$
:::

Il limite $N$ è lì perché un'esecuzione potrebbe non fermarsi; con $N$ possiamo osservare l'inizio di qualsiasi esecuzione. La funzione `Step` del pacchetto esegue un'istruzione sul posto. Un registro oltre la fine della slice dei registri contiene $0$, e la slice cresce quando il programma lo nomina per la prima volta.

```go file=examples/F5/regm/regm.go region=step
in := p[c.L-1]
for in.R >= len(c.R) {
    c.R = append(c.R, 0)
}
switch in.Op {
case Inc:
    c.R[in.R]++
    c.L++
case Dec:
    if c.R[in.R] > 0 {
        c.R[in.R]--
        c.L++
    } else {
        c.L = in.K
    }
}
```

## Un programma che somma

Il programma Add della @fig:rgm-opening ha sette istruzioni:

$$ \begin{array}{ll} 1 & \mathrm{dec}(1, 4) \\ 2 & \mathrm{inc}(0) \\ 3 & \mathrm{dec}(3, 1) \\ 4 & \mathrm{dec}(2, 7) \\ 5 & \mathrm{inc}(0) \\ 6 & \mathrm{dec}(3, 4) \\ 7 & \mathrm{halt} \end{array} $$ {#eq:rgm-add}

Nessuna istruzione aumenta $R_3$, quindi le istruzioni 3 e 6 sono «vai a 1» e «vai a 4». Le istruzioni da 1 a 3 spostano le unità di $R_1$ in $R_0$ una alla volta, e le istruzioni da 4 a 6 fanno lo stesso per $R_2$.

::: proposition prop:rgm-add (Addizione)
Su ogni ingresso $x, y$, il programma Add dell'@eq:rgm-add si ferma dopo $3x + 3y + 2$ passi, con $x + y$ in $R_0$.
:::

::: proof
Contiamo i passi del primo ciclo per induzione. Se la configurazione è $(1; a, b, y, 0)$ con $b > 0$, tre passi portano a $(1; a + 1, b - 1, y, 0)$: l'istruzione 1 sottrae, l'istruzione 2 aggiunge e l'istruzione 3 torna indietro. Da $(1; 0, x, y, 0)$, dopo $3x$ passi la configurazione è $(1; x, 0, y, 0)$, e un passo in più salta a $(4; x, 0, y, 0)$. Allo stesso modo, $3y$ passi portano da lì a $(4; x + y, 0, 0, 0)$, e un passo in più salta a $(7; x + y, 0, 0, 0)$, che è in arresto. L'esecuzione compie $3x + 1 + 3y + 1$ passi.
:::

::: lean prop:rgm-add
:::

Con ingressi $3, 2$ l'esecuzione compie $3 \cdot 3 + 3 \cdot 2 + 2 = 17$ passi, come mostra la @fig:rgm-opening. Il test `ExampleWriteTrace` del pacchetto stampa la stessa traccia, riga per riga, e la verifica.

## Un programma che non si ferma mai

Il programma con la singola istruzione $\mathrm{dec}(0, 1)$ non si ferma mai. All'inizio $R_0 = 0$, quindi l'istruzione salta a sé stessa, e la configurazione $(1; 0, x)$ ritorna dopo un passo. Chiamiamo questo programma Loop.

Un'esecuzione che ritorna a una configurazione non si ferma mai, per l'argomento seguente. Se $c_s = c_{s + q}$ con $q \ge 1$, allora anche le configurazioni successive coincidono, poiché una configurazione determina la successiva. Quindi $c_{s + i} = c_{s + q + i}$ per ogni $i \ge 0$, e l'esecuzione ripete per sempre le configurazioni $c_s, \dots, c_{s + q - 1}$. Nessuna di esse è in arresto, poiché ciascuna ha una configurazione successiva. La @fig:rgm-never-halts mostra una tale esecuzione con $q = 8$.

::: figure fig:rgm-never-halts {fig=f5-rgm-never-halts width=1.0}
Il programma PingPong e la sua esecuzione con ingresso $1$. Le istruzioni da 1 a 3 spostano $R_1$ in $R_2$, e le istruzioni da 4 a 6 lo spostano di nuovo, con «vai a» tramite $\mathrm{dec}(3, \cdot)$. Le otto configurazioni $c_0, \dots, c_7$ sono tutte diverse, e $c_8 = c_0$, quindi l'esecuzione gira in tondo per sempre.
:::

La funzione `Cycle` del pacchetto trova la prima configurazione ripetuta di un'esecuzione, se ce n'è una entro un limite sul numero di passi. Su PingPong con ingresso $1$ restituisce $s = 0$ e $q = 8$. Il viceversa dell'argomento non vale: un'esecuzione può andare avanti per sempre senza ripetizioni, quando un registro cresce senza limite. La @sec:rgm-computable ne contiene un esempio.

::: check chk:rgm-machines
1. Esegui Add con ingressi $1, 1$ e scrivi la traccia come nella @fig:rgm-opening. Quanti passi servono?
2. Che cosa fa il programma $\mathrm{inc}(1), \mathrm{dec}(1, 1), \mathrm{halt}$ con ingresso $0$? E il programma $\mathrm{inc}(0), \mathrm{dec}(0, 5)$?
3. Scrivi le prime configurazioni dell'esecuzione di Loop con ingresso $5$. Quale configurazione ritorna per prima, e dopo quanti passi?
:::
