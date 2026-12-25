---
title: "Cause, tempo e regressione"
source: content/S22-statistics/11-mistakes/03-mis-cause.md
source_hash: "712b1ae2"
translator: agent
reviewed_by: ""
---

Un errore comune è leggere nei dati una causa che non possono dimostrare. Il Capitolo 6 ha mostrato che una correlazione non dimostra una causa (@sec:crr-cause), come nel caso del numero di scarpe e della lettura (@ex:crr-shoes). Questa sezione aggiunge altri due modi in cui si crede di vedere una causa che non c'è: l'ordine nel tempo e il ritorno verso la media.

## Dopo questo, quindi a causa di questo

::: definition def:mis-post-hoc (Fallacia post hoc)
La **fallacia post hoc** è la conclusione che un evento B sia stato causato da un evento A, solo perché B è seguito ad A. Il nome deriva dall'espressione latina «post hoc, ergo propter hoc»: dopo questo, quindi a causa di questo.
:::

Huff intitola il capitolo dedicato a questo errore «Post Hoc Rides Again» [@huff1954]. L'errore è naturale, perché una causa precede sempre il suo effetto. Ma il viceversa non vale: molti eventi precedono un effetto senza causarlo.

::: example ex:mis-cold (Una cura per il raffreddore)
Un uomo raffreddato beve una tisana per una settimana. Dopo la settimana il raffreddore è sparito. L'uomo dice che lo ha guarito la tisana. Ma la maggior parte dei raffreddori passa in una o due settimane senza alcuna cura, quindi questo non è una prova a favore della tisana. Per metterla alla prova servono un gruppo che la beve e un gruppo che non la beve, come nel Capitolo 1.
:::

## Regressione verso la media

L'errore successivo è più difficile da individuare. Compare ogni volta che scegliamo persone, o luoghi, in base a un valore estremo e poi li misuriamo di nuovo. Il Capitolo 7 ha trovato l'[[regression-effect|effetto di regressione]] con la retta dei minimi quadrati (@def:lsl-regression-effect): le coppie con un primo valore estremo hanno, in media, un secondo valore meno estremo. Qui vediamo lo stesso effetto in un modello semplice in cui ogni numero si può contare, senza alcuna retta.

Pensa a un punteggio come alla somma di due parti. Una parte è l'abilità reale dello studente. L'altra parte è la fortuna: le domande che sono capitate, il sonno della notte precedente. Uno studente con un punteggio alto probabilmente ha una buona abilità e probabilmente ha avuto anche fortuna. Alla prova successiva l'abilità resta, ma la fortuna è nuova.

::: example ex:mis-skill-luck (Abilità e fortuna)
I numeri di questo modello sono inventati. Ogni studente ha un'abilità $s$, uno dei valori 1, 2, 3, 4 o 5. A ciascuna di due prove lo studente ha una fortuna $\ell_1$ oppure $\ell_2$, uno dei valori $-2$, $-1$, 0, 1 o 2. I punteggi sono $t_1 = s + \ell_1$ e $t_2 = s + \ell_2$. Tutte le $5^3 = 125$ terne $(s, \ell_1, \ell_2)$ sono equiprobabili, quindi prendiamo una classe di 125 studenti, uno per ogni terna. I punteggi variano da $-1$ a 7 e la media di ciascuna prova è 3.
:::

::: proposition prop:mis-regression (Il secondo punteggio di un gruppo)
Nell'@ex:mis-skill-luck, prendi gli studenti il cui primo punteggio è $t$, per $t$ da $-1$ a 7. Il loro punteggio medio della seconda prova è $\frac{t + 3}{2}$.
:::

::: proof
Uno studente ha $t_1 = t$ quando $s + \ell_1 = t$. Per un dato livello di abilità $s$ esiste un solo valore di questa fortuna, $\ell_1 = t - s$, se questo numero è compreso tra $-2$ e 2. Quindi le abilità del gruppo sono i numeri interi $s$ con $1 \leq s \leq 5$ e $t - 2 \leq s \leq t + 2$, cioè da $u = \max(1, t - 2)$ a $v = \min(5, t + 2)$. Ciascuna coppia $(s, \ell_1)$ compare con tutti e 5 i valori di $\ell_2$. Quindi il gruppo ha 5 studenti per ogni abilità da $u$ a $v$, e la media dei loro $\ell_2$ è $\frac{-2 - 1 + 0 + 1 + 2}{5} = 0$. La media di $t_2 = s + \ell_2$ è la media delle abilità da $u$ a $v$, più 0. La media di numeri interi consecutivi è la media del primo e dell'ultimo, $\frac{u + v}{2}$. Se $t \leq 3$, allora $u = 1$ e $v = t + 2$, quindi $u + v = t + 3$. Se $t \geq 3$, allora $u = t - 2$ e $v = 5$, quindi di nuovo $u + v = t + 3$. Quindi il punteggio medio della seconda prova è $\frac{t + 3}{2}$.
:::

Il punteggio medio della seconda prova $\frac{t + 3}{2}$ si trova a metà strada tra il primo punteggio $t$ e la media 3 della classe. La @fig:mis-regression lo mostra. Gli studenti con i punteggi più alti alla prima prova, 6 e 7, sono 15. Il loro punteggio medio della prima prova è $\frac{19}{3} \approx 6.3$ e il loro punteggio medio della seconda prova è $\frac{14}{3} \approx 4.7$. I 15 studenti con i punteggi più bassi alla prima prova, $-1$ e 0, hanno punteggio medio della prima prova $-\frac{1}{3}$ e punteggio medio della seconda prova $\frac{4}{3}$. I migliori sono peggiorati e i peggiori sono migliorati, anche se tra le due prove non è cambiato nulla.

::: figure fig:mis-regression {fig=s22-mis-regression width=0.8}
Il punteggio medio della seconda prova degli studenti con ciascun punteggio della prima prova nell'@ex:mis-skill-luck. I punti stanno sulla retta $t_2 = \frac{t_1 + 3}{2}$, che è meno ripida della retta tratteggiata dei punteggi uguali.
:::

Questo è l'effetto di regressione del Capitolo 7 in forma esatta. La retta delle medie ha pendenza $\frac12$. L'abilità e la fortuna qui hanno la stessa dispersione, quindi in media metà di uno scarto estremo è abilità e metà è fortuna. La dispersione dei secondi punteggi è la stessa della prima prova. Quindi la classe non diventa più omogenea; solo un gruppo scelto per un primo valore estremo si avvicina alla media.

Una squadra sportiva che ha il suo anno migliore in un campionato, o uno studente con il voto più basso di una classe, di solito si avvicina alla media la volta successiva. Parte del valore estremo era fortuna, e la fortuna non si ripete. Attribuire il cambiamento a un intervento fatto nel frattempo è la fallacia della regressione del Capitolo 7 (@pit:lsl-fallacy).

::: pitfall pit:mis-regression-cause (Curare il gruppo peggiore)
Una città installa autovelox sulle 10 strade con il maggior numero di incidenti nell'ultimo anno, e l'anno dopo su queste strade ci sono meno incidenti. Per la regressione verso la media, probabilmente ci sarebbero stati meno incidenti anche senza autovelox. Per trovare l'effetto degli autovelox, prendi un gruppo di strade pericolose e metti gli autovelox in metà di esse, scelte a caso (@def:sty-rce).
:::

::: check chk:mis-cause
1. Una donna con il mal di schiena va da un guaritore nel giorno in cui il dolore è più forte. Due giorni dopo il dolore è diminuito. Indica due motivi che non dipendono dal guaritore.
2. Nell'@ex:mis-skill-luck, trova il punteggio medio della seconda prova degli studenti con primo punteggio 5.
3. Spiega perché gli studenti con primo punteggio 3 hanno punteggio medio della seconda prova 3.
:::
