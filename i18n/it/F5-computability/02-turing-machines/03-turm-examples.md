---
title: Esempi e diagrammi spazio-tempo
source: content/F5-computability/02-turing-machines/03-turm-examples.md
source_hash: "1f0955c6"
translator: agent
reviewed_by: ""
---

Una macchina di Turing è scritta come una tabella, ma le sue esecuzioni sono più facili da vedere come immagini. Questa sezione fa funzionare tre macchine: una che aggiunge $1$ in binario, una che copia una parola e una che decide i palindromi. Disegna le loro esecuzioni come diagrammi spazio-tempo e conta i loro passi.

## Il successore in binario

La macchina Succ ha gli stati $\mathit{right}$, $\mathit{carry}$, $\mathit{back}$ e $h$, lo stato iniziale $\mathit{right}$, e nove righe:

$$ \begin{array}{lll} \mathit{right}, 0 \mapsto 0, \mathrm{R}, \mathit{right} & \mathit{carry}, 1 \mapsto 0, \mathrm{L}, \mathit{carry} & \mathit{back}, 0 \mapsto 0, \mathrm{L}, \mathit{back} \\ \mathit{right}, 1 \mapsto 1, \mathrm{R}, \mathit{right} & \mathit{carry}, 0 \mapsto 1, \mathrm{L}, \mathit{back} & \mathit{back}, 1 \mapsto 1, \mathrm{L}, \mathit{back} \\ \mathit{right}, \sqcup \mapsto \sqcup, \mathrm{L}, \mathit{carry} & \mathit{carry}, \sqcup \mapsto 1, \mathrm{L}, \mathit{back} & \mathit{back}, \sqcup \mapsto \sqcup, \mathrm{R}, h \end{array} $$ {#eq:turm-succ}

::: proposition prop:turm-binary-successor (Successore in binario) {lean="none: the proof follows the runs of the machine on every input, and it is long"}
Sia $w$ una parola di lunghezza $n \ge 1$ su $\{ 0, 1 \}$, il numerale binario di un numero $x$, eventualmente con zeri iniziali. L'esecuzione di Succ su $w$ si ferma con la testina sul primo simbolo del numerale binario di $x + 1$, di lunghezza $n$, oppure di lunghezza $n + 1$ quando $w = 1^n$, e con ogni altra cella vuota. Richiede $2n + 2$ passi, oppure $2n + 3$ quando $w = 1^n$.
:::

::: proof
Scriviamo $w = u\,0\,1^s$ con $0 \le s < n$, oppure $w = 1^n$. Nello stato $\mathit{right}$ la macchina attraversa gli $n$ simboli in $n$ passi e si volta sulla cella vuota con un passo in più, quindi dopo $n + 1$ passi è in $\mathit{carry}$ sull'ultimo simbolo. In $\mathit{carry}$ ogni $1$ diventa $0$, un passo ciascuno, che è il riporto dell'addizione scolastica: $x$ termina con $s$ uni e $x + 1$ termina con $s$ zeri. Se $w = u\,0\,1^s$, il passo successivo trasforma lo $0$ in $1$, e il numerale è ora $u\,1\,0^s$, il numerale di $x + 1$. La testina si trova allora sull'ultimo simbolo di $u$, e $\mathit{back}$ percorre i $|u| = n - s - 1$ simboli di $u$ e si volta sulla cella vuota, $n - s$ passi. Il totale è $(n + 1) + (s + 1) + (n - s) = 2n + 2$. Se $w = 1^n$, gli $n$ uni diventano zeri, la cella vuota a sinistra di essi diventa $1$, il numerale è $1\,0^n$, e $\mathit{back}$ si volta subito sulla cella vuota successiva: $(n + 1) + (n + 1) + 1 = 2n + 3$ passi.
:::

Su $1011$, undici, l'esecuzione richiede $2 \cdot 4 + 2 = 10$ passi e lascia $1100$, dodici, come mostra la @fig:turm-opening. Le sue configurazioni sono
$$ \mathit{right}\,1011,\ 1\,\mathit{right}\,011,\ 10\,\mathit{right}\,11,\ \dots,\ 1011\,\mathit{right}\,\sqcup,\ 101\,\mathit{carry}\,1,\ \dots,\ \mathit{back}\,\sqcup 1100,\ h\,1100 . $$
Il test `TestPrint` del pacchetto stampa tutta la traccia e il diagramma. I passi di Succ crescono linearmente con la lunghezza dell'ingresso, cioè linearmente in $\log x$. Una macchina che aggiunge $1$ in unario ha bisogno di un solo percorso fino alla fine, ma la parola per $x$ in unario ha lunghezza $x$, esponenzialmente più lunga del suo numerale.

## Diagrammi spazio-tempo

Una configurazione è una fila di celle con una testina su una di esse, quindi un'esecuzione è un elenco di file. Disegnandole una sotto l'altra, con il tempo che scorre verso il basso della pagina, si ottiene un **diagramma spazio-tempo**. La riga $t$ è il nastro dopo $t$ passi, con la cella sotto la testina segnata e lo stato accanto alla riga. La @fig:turm-opening è il diagramma spazio-tempo di Succ su $1011$. Il percorso della testina nel diagramma mostra il piano della macchina a colpo d'occhio: verso destra fino alla fine, verso sinistra con il riporto, verso sinistra fino all'inizio.

Un diagramma mostra anche il costo di un'esecuzione. La sua altezza è il numero di passi, e la sua larghezza è il numero di celle che l'esecuzione visita. La @fig:turm-copy è il diagramma della macchina Copy, che trasforma una parola $w$ su $\{ 0, 1 \}$ in $w \sqcup w$. In ogni turno segna il prossimo simbolo di $w$ con $X$ per $0$ o $Y$ per $1$, e porta il simbolo nel suo stato fino alla fine della copia. Scrive il simbolo lì e torna indietro fino al segno, che ripristina. Ogni turno attraversa due volte lo spazio tra la parola e la sua copia, quindi la testina zigzaga nel diagramma, e ogni turno su una parola di lunghezza $n$ costa $2n + 3$ passi. Con $n$ turni e un percorso di ritorno alla fine, l'esecuzione richiede $2(n + 1)^2$ passi (@exr:turm-copy-count).

::: figure fig:turm-copy {fig=f5-turm-copy width=1.0}
Il diagramma spazio-tempo di Copy su $011$, in due colonne: passi da $0$ a $16$ e da $17$ a $32$. Ogni turno inizia in $q_0$, alle righe $0$, $9$ e $18$, segna un simbolo di $w$ con $X$ o $Y$ e lo porta verso destra oltre lo spazio. Scrive il simbolo alla fine della copia, torna indietro e ripristina il segno. L'esecuzione si ferma dopo $32 = 2 (3 + 1)^2$ passi con $011 \sqcup 011$, con la testina sul primo simbolo.
:::

## I palindromi

Un palindromo è una parola che si legge allo stesso modo al contrario, come $0110$ o $10101$. Per decidere se una parola lo è, la macchina Pal confronta il primo e l'ultimo simbolo, li cancella entrambi e continua con la parola che resta. La @fig:turm-state-diagram disegna la sua tabella come un diagramma di stati: un cerchio per ogni stato e una freccia per ogni riga, etichettata $a / b, D$ per «leggi $a$, scrivi $b$, muovi $D$».

::: figure fig:turm-state-diagram {fig=f5-turm-state-diagram width=1.0}
Il diagramma di stati di Pal. In $q_0$ la macchina cancella il primo simbolo e lo ricorda nello stato $r_0$ o $r_1$, che camminano verso destra fino alla fine. In $t_0$ o $t_1$ confronta l'ultimo simbolo: in caso di corrispondenza lo cancella e torna indietro in $b$, e in caso di mancata corrispondenza cancella il resto in $x$ e scrive $0$. Quando non resta nessun simbolo, scrive $1$. Lo stato $f$ porta la testina sulla risposta ed entra nello stato di arresto $h$.
:::

::: proposition prop:turm-palindromes (I palindromi sono decidibili) {lean="none: the proof follows the runs of the machine on every input, and it is long"}
Su ogni parola $w$ su $\{ 0, 1 \}$ la macchina Pal si ferma con $1$ sotto la testina se $w$ è un palindromo, con $0$ se non lo è, e con ogni altra cella vuota. Su una parola di lunghezza $n$ l'esecuzione richiede al massimo $\frac{(n + 1)(n + 2)}{2} + 1$ passi, con uguaglianza quando $w$ è un palindromo.
:::

::: proof
Sia $T(m)$ il numero di passi dallo stato $q_0$ sul primo simbolo di una parola di lunghezza $m$, con celle vuote su entrambi i lati, fino all'arresto. Se $m = 0$, la macchina scrive $1$ e si ferma in $2$ passi. Se $m = 1$, cancella il simbolo, si volta, scrive $1$ sulla cella vuota e si ferma, in $4$ passi. Un palindromo di lunghezza $0$ o $1$ è accettato.

Sia $m \ge 2$ e $w = a\,u\,c$. La macchina cancella $a$, percorre gli $m - 1$ simboli $u\,c$, si volta sulla cella vuota e legge $c$ nello stato $t_a$, $m + 1$ passi. Se $c = a$, cancella $c$, cammina verso sinistra su $u$ e si volta sulla cella vuota, altri $m$ passi, ed è in $q_0$ sul primo simbolo di $u$. Quindi $T(m) = 2m + 1 + T(m - 2)$, e $w$ è accettato esattamente quando $u$ lo è, il che è corretto, poiché $w$ è un palindromo esattamente quando $a = c$ e $u$ è un palindromo. Se $c \ne a$, la macchina cancella $c$ e gli $m - 2$ simboli di $u$ nello stato $x$, scrive $0$ sulla cella vuota e si ferma, in altri $m + 1$ passi, e $w$ è respinto, correttamente. Allora $T(m) = 2m + 2 \le 2m + 1 + T(m - 2)$.

I valori $T(0) = 2$, $T(1) = 4$ e $T(m) = 2m + 1 + T(m - 2)$ per i palindromi danno $T(n) = \frac{(n + 1)(n + 2)}{2} + 1$ per induzione, poiché $\frac{(n + 1)(n + 2)}{2} - \frac{(n - 1) n}{2} = 2n + 1$. Le altre parole richiedono meno passi.
:::

Quindi Pal decide i palindromi in circa $n^2/2$ passi: su $0^{40}$ richiede $862$ passi. Il quadrato deriva dai percorsi: ogni turno attraversa due volte ciò che resta della parola. Non si può fare molto meglio con un solo nastro. Hennie ha dimostrato che ogni macchina con un solo nastro che decide i palindromi richiede dell'ordine di $n^2$ passi su alcune parole di lunghezza $n$ [@hennie1965]. Con un secondo nastro il quadrato scompare, come mostra la @sec:turm-variants.

::: check chk:turm-examples
1. Quanti passi richiede Succ su $0111$ e su $111$? Che cosa lascia sul nastro?
2. Disegna le prime sei righe del diagramma spazio-tempo di Pal su $0110$.
3. Su quali parole di lunghezza $5$ Pal richiede il minor numero di passi, e quanti sono?
:::
