---
title: Più funzioni che programmi
source: content/F5-computability/01-register-machines/07-rgm-counting.md
source_hash: "4a132614"
translator: agent
reviewed_by: ""
---

Un programma è una lista finita di istruzioni, e un'istruzione è data da al massimo due numeri. Quindi i programmi possono essere elencati, uno per ogni numero naturale, mentre le funzioni da $\mathbb{N}$ a $\mathbb{N}$ no. Questa sezione numera i programmi e ne trae la conseguenza: la maggior parte delle funzioni non è calcolabile, e un ragionamento diagonale ne indica una.

## Numerazione dei programmi

Assegna un numero a ogni istruzione:
$$ \#\mathrm{halt} = 0, \qquad \#\mathrm{inc}(r) = 2r + 1, \qquad \#\mathrm{dec}(r, k) = 2\pi(r, k) + 2. $$
Ogni numero è il numero di esattamente una istruzione: $0$ è halt, un numero dispari $2r + 1$ è $\mathrm{inc}(r)$, e un numero pari $c \ge 2$ è $\mathrm{dec}(\pi_1(\tfrac{c - 2}{2}), \pi_2(\tfrac{c - 2}{2}))$, poiché $\pi$ è una biiezione. Il numero del programma $I_1, \dots, I_n$ è il codice $\operatorname{code}(\# I_1, \dots, \# I_n)$ del @thm:rgm-sequence-coding.

::: proposition prop:rgm-numbering (Numerazione dei programmi) {lean="none: the proof needs the sequence coding, which this library has not stated yet"}
Ogni numero naturale $e$ è il numero di esattamente un programma, scritto $P_e$. Le applicazioni $e \mapsto P_e$ e $P \mapsto$ (il suo numero) sono date da algoritmi.
:::

::: proof
L'applicazione dai programmi ai numeri è il composto di due biiezioni: dalle liste di istruzioni alle liste di numeri, tramite $\#$, e dalle liste di numeri ai numeri, tramite $\operatorname{code}$. Entrambe sono calcolate dagli algoritmi della @sec:rgm-coding, e allo stesso modo le loro inverse.
:::

Scriviamo $\varphi^{(k)}_e$ per la funzione parziale $\varphi^{(k)}_{P_e}$ di $k$ argomenti calcolata da $P_e$, e $\varphi_e$ per $\varphi^{(1)}_e$. Il numero $e$ è un *indice* di $\varphi_e$. I primi programmi sono brevi. $P_0$ è il programma vuoto, $P_1$ è $\mathrm{halt}$, e $P_2$ è $\mathrm{inc}(0)$, che calcola la costante $1$. $P_{22}$ è $\mathrm{dec}(0, 1)$, il programma Loop, e $P_{24}$ è $\mathrm{dec}(1, 0), \mathrm{inc}(0)$, che calcola il segno di $x$: $0$ per $x = 0$ e $1$ per $x > 0$. Le funzioni `ProgramOf` e `ProgramCode` del pacchetto calcolano le due applicazioni.

## La maggior parte delle funzioni non è calcolabile

::: theorem thm:rgm-uncomputable-exists (Esistono funzioni non calcolabili)
1. Esiste solo una quantità numerabile di funzioni calcolabili $\mathbb{N} \rightharpoonup \mathbb{N}$, e una quantità più che numerabile di funzioni $\mathbb{N} \to \{ 0, 1 \}$. Quindi qualche funzione $\mathbb{N} \to \{ 0, 1 \}$ non è calcolabile, e qualche sottoinsieme di $\mathbb{N}$ non è decidibile.
2. La funzione $d \colon \mathbb{N} \to \{ 0, 1 \}$ data da
$$ d(e) = \begin{cases} 1 & \text{se } \varphi_e(e) \downarrow \text{ e } \varphi_e(e) = 0, \\ 0 & \text{altrimenti} \end{cases} $$
è totale e non calcolabile. Quindi l'insieme $D = \{ e : \varphi_e(e) \downarrow \text{ e } \varphi_e(e) = 0 \}$, con $\chi_D = d$, non è decidibile.
:::

::: proof
1. Ogni funzione calcolabile di un argomento è $\varphi_e$ per un certo $e$, quindi $e \mapsto \varphi_e$ manda $\mathbb{N}$ sulle funzioni calcolabili, che sono dunque numerabili. Le funzioni $\mathbb{N} \to \{ 0, 1 \}$ sono le funzioni indicatrici dei sottoinsiemi di $\mathbb{N}$, e per il @thm:cantor-diagonal ce ne sono una quantità più che numerabile. Un insieme numerabile non può contenere un insieme più che numerabile, quindi alcune di queste funzioni non sono calcolabili.
2. La funzione $d$ è totale, poiché ogni caso assegna un valore. Sia $e$ un numero qualsiasi. Se $\varphi_e(e)$ è definito e uguale a $0$, allora $d(e) = 1 \neq \varphi_e(e)$. Altrimenti $d(e) = 0$, mentre $\varphi_e(e)$ è indefinito o diverso da $0$. In entrambi i casi $d$ e $\varphi_e$ differiscono in $e$, quindi $d \neq \varphi_e$. Poiché $e$ era un numero qualsiasi, $d$ non è calcolabile.
:::

::: lean thm:rgm-uncomputable-exists
:::

La dimostrazione della parte 2 è il ragionamento diagonale di Cantor di F1, applicato alla lista $\varphi_0, \varphi_1, \varphi_2, \dots$ delle funzioni calcolabili. La @fig:rgm-counting mostra le sue prime righe. Il valore $d(e)$ si legge dalla cella diagonale della riga $e$ e viene cambiato, così che $d$ differisce dalla riga $e$ nella colonna $e$.

::: figure fig:rgm-counting {fig=f5-rgm-counting width=1.0}
I programmi $P_e$ per $e = 0, \dots, 9$, $22$ e $24$, con le loro uscite sugli ingressi da $0$ a $3$ e su $e$ stesso; una freccia verso l'alto significa che l'esecuzione non si ferma mai. La funzione diagonale $d$ dà $1$ dove $\varphi_e(e) = 0$ e $0$ altrove, quindi $d$ differisce dalla funzione della riga $e$ nell'ingresso $e$, la cella in ombra.
:::

Perché un programma non può calcolare $d$ eseguendo $P_e$ su $e$? Può avviare l'esecuzione, e se l'esecuzione si ferma può leggere la risposta. Se l'esecuzione non si ferma, il programma attende all'infinito e non risponde mai $0$. Per calcolare $d$ bisognerebbe sapere in anticipo se l'esecuzione si ferma. Il Capitolo 6 dimostra che nessun programma lo sa: l'insieme degli $e$ per cui $P_e$ si ferma su $e$ non è nemmeno decidibile. La figura poteva decidere le sue dodici righe perché ogni esecuzione che non si ferma lì ripete una configurazione, che il programma della figura rileva. La @sec:rgm-computable ha mostrato che questo test non funziona per ogni esecuzione.

La parte 1 dice più della parte 2: le funzioni calcolabili sono una parte numerabile di un insieme più che numerabile, quindi nel senso della cardinalità quasi nessuna funzione è calcolabile. Ma la parte 1 non indica nessuna funzione, e la parte 2 sì. Le funzioni che i matematici incontrano, come le somme, i prodotti e i primi di questo capitolo, sono calcolabili perché sono state definite per regole. I Capitoli 6 e 7 trovano funzioni non calcolabili tra domande naturali, come se un programma si fermi, o se due programmi calcolano la stessa funzione.

::: check chk:rgm-counting
1. Quali istruzioni hanno i numeri $3$, $4$ e $8$?
2. Che cosa sono $P_3$ e $P_4$? Quali funzioni di un argomento calcolano?
3. Perché la dimostrazione della parte 2 non mostra che la funzione $e \mapsto \varphi_e(e) + 1$ è non calcolabile? Dove quella funzione è indefinita?
:::
