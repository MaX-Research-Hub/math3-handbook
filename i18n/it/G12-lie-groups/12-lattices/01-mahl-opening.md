---
title: Una reticolo casuale
source: content/G12-lie-groups/12-lattices/01-mahl-opening.md
source_hash: "e314207f"
translator: agent
reviewed_by: ""
---

La parola *reticolo* ha due significati in questo capitolo. Un *reticolo in* $\mathbb{R}^n$ è l'insieme $\Lambda = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$ di tutte le combinazioni a coefficienti interi di una base di $\mathbb{R}^n$. Un *reticolo in un gruppo di Lie* è un sottogruppo discreto con la proprietà che la Sezione 12.2 definisce. I reticoli in $\mathbb{R}^n$ sono i primi esempi del secondo significato, con il gruppo $\mathbb{R}^n$.

Se $g$ è la matrice con colonne $v_1, \dots, v_n$, allora $\Lambda = g\mathbb{Z}^n$. La scatola $\{ \sum_i x_iv_i : 0 \le x_i < 1 \}$ è una *cella* di $\Lambda$, e il suo volume è $|\det g|$. Il numero non dipende dalla base. Due basi di $\Lambda$ differiscono per una matrice a coefficienti interi con inversa a coefficienti interi, il cui determinante è $\pm 1$. Chiamiamo $|\det g|$ il *covolume* di $\Lambda$. D'ora in poi il covolume è $1$, salvo diversa indicazione.

C'è un caso facile di posizione casuale. Mantieni $\Lambda$ fisso e spostalo con un vettore casuale.

::: example ex:mahl-shift (Uno spostamento casuale)
Sia $\Lambda = g\mathbb{Z}^n$ con $\det g = 1$, sia $C$ la sua cella e sia $B$ un insieme di Borel di volume $A$. Scegli un punto $x$ di $C$ in modo casuale, con legge uniforme. Il numero medio di punti di $x + \Lambda$ in $B$ è
$$ \int_C \sum_{v \in \Lambda} \mathbf{1}_B(x + v) \, dx = \sum_{v \in \Lambda} \int_{C + v} \mathbf{1}_B(y) \, dy = \int_{\mathbb{R}^n} \mathbf{1}_B(y) \, dy = A , $$ {#eq:mahl-shift}
perché le traslazioni $C + v$ della cella ricoprono $\mathbb{R}^n$ senza sovrapposizioni. Una somma su $\Lambda$ e un integrale su una cella diventano un unico integrale su $\mathbb{R}^n$. Questo passaggio è chiamato *piegatura* (unfolding), e l'intero capitolo lo utilizza.
:::

La nostra domanda è più difficile. Il punto $0$ resta al suo posto, ed è la forma del reticolo ad essere casuale. L'insieme di tutti i reticoli di covolume $1$ ha un gruppo che agisce su di esso: $h \in SL(n, \mathbb{R})$ manda $\Lambda$ in $h\Lambda$. L'azione è transitiva, perché $g\mathbb{Z}^n$ è l'immagine di $\mathbb{Z}^n$. Se un vettore della base viene sostituito col suo opposto, il determinante cambia segno, quindi possiamo assumere $\det g = 1$. Lo stabilizzatore di $\mathbb{Z}^n$ è $SL(n, \mathbb{Z})$. Quindi l'insieme dei reticoli è il quoziente $SL(n, \mathbb{R})/SL(n, \mathbb{Z})$, e una legge uniforme dovrebbe essere una misura di probabilità su di esso invariante per $SL(n, \mathbb{R})$. Il Capitolo 5 dice quando esiste una misura invariante. La nuova domanda è se la sua massa totale sia finita.

Supponi che esista una legge di questo tipo sui reticoli del piano. Per una funzione $f \ge 0$ su $\mathbb{R}^2$ sia $E(f)$ la media di $\sum_{v \in \Lambda,\, v \ne 0} f(v)$. La legge è invariante, quindi $E(f \circ h) = E(f)$ per ogni $h \in SL(2, \mathbb{R})$. Quindi $E(f)$ è l'integrale di $f$ rispetto a una misura su $\mathbb{R}^2 \setminus \{0\}$ invariante per $SL(2, \mathbb{R})$. L'area è una misura di questo tipo, e per il @thm:lhaa-quotient-measure non ne esiste altra a meno che per multipli. Ci si aspetta quindi che $E(f) = c\int f$. In un disco grande il numero di punti del reticolo è vicino all'area, il che suggerisce che $c = 1$.

Questo argomento presenta una lacuna: $E(f)$ potrebbe essere infinito. La Sezione 12.6 dà una dimostrazione priva di questo lacuna. Conta inoltre i *vettori primitivi* di $\Lambda$, ovvero quelli che non sono della forma $mw$ con $w \in \Lambda$ e $m \ge 2$. Il loro numero medio in una regione di area $A$ è $6A/\pi^2 \approx 0.6079A$.

::: check chk:mahl-opening
1. Dimostra che $(2, 0)$, $(1, \frac12)$ è una base di un reticolo di covolume $1$. Il reticolo contiene $(0, 1)$? È un vettore primitivo?
2. Perché il numero medio di punti in $B$ non contiene informazioni sulla forma di $B$?
3. Che cosa non va in dimensione $1$?
:::
