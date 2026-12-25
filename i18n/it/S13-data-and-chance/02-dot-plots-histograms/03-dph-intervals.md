---
title: Raggruppare i dati
source: content/S13-data-and-chance/02-dot-plots-histograms/03-dph-intervals.md
source_hash: "1fb5cae2"
translator: agent
reviewed_by: ""
---

Le 30 altezze di Leo vanno da 136 cm a 171 cm, e quasi ogni altezza è diversa. Il diagramma a punti delle altezze è lungo e piatto, con colonne di uno o due punti. Per vedere la forma, Leo divide la retta dei numeri in parti della stessa lunghezza, 5 cm ciascuno, e conta le altezze in ogni parte. La @fig:dph-intervals mostra i punti e le divisioni.

::: figure fig:dph-intervals {fig=s13-dph-intervals width=1}
Le 30 altezze come diagramma a punti, divise in classi di 5 cm. Il numero sopra ogni classe è la sua frequenza. Un'altezza che cade su un confine, come 150 cm, va nella classe a destra.
:::

## Classi

::: definition def:dph-interval (Classe e tabella delle frequenze per classi) {lean="none: the school names for a half-open interval of values used to group numerical data and for the table of the counts in such intervals"}
Una **classe** è una parte della retta dei numeri che va da un valore $a$ fino a un valore $b$, che contiene $a$ e non contiene $b$. La scriviamo «da $a$ a meno di $b$». L'ampiezza della classe è $b - a$. Una **tabella delle frequenze per classi** elenca classi che si susseguono e, per ogni classe, il numero di dati che vi appartengono.
:::

Perché «a meno di $b$»? Un'altezza di 150 cm deve andare in una sola classe, non in due. Con la regola «l'estremo sinistro è dentro, l'estremo destro è fuori», 150 va nella classe da 150 a meno di 155, non nella classe da 145 a meno di 150.

::: proposition prop:dph-one (Ogni valore cade in esattamente una classe)
Prendi le classi di ampiezza $w$ che iniziano in $a$: da $a$ a meno di $a + w$, da $a + w$ a meno di $a + 2w$, e così via, fino alla classe che finisce in $a + K \times w$. Ogni valore $v$ con $a \leq v < a + K \times w$ cade in esattamente una di queste classi.
:::

::: proof
La classe numero $k$, contando da 0, va da $a + k \times w$ a meno di $a + (k + 1) \times w$. Il valore $v$ ci cade esattamente quando $k \times w \leq v - a < (k + 1) \times w$, cioè quando $k \leq \dfrac{v - a}{w} < k + 1$. Per ogni numero da 0 a meno di $K$ c'è esattamente un numero intero $k$ con questa proprietà: la parte intera di $\dfrac{v - a}{w}$. Quindi $v$ cade in esattamente una classe.
:::

Quindi, come nel Capitolo 1, la somma delle frequenze di una tabella delle frequenze per classi è il numero dei dati, quando le classi coprono tutti i dati.

La dimostrazione dà anche un modo veloce per trovare la classe di un valore. Per $v = 157$, $a = 135$ e $w = 5$: $\dfrac{157 - 135}{5} = 4.4$, quindi $k = 4$, e 157 è nella classe da $135 + 20 = 155$ a meno di 160.

::: example ex:dph-table (La tabella delle frequenze per classi di Leo)
Costruisci una tabella delle frequenze per classi delle 30 altezze con classi di 5 cm.

Passo 1. L'altezza minima è 136 e la massima è 171. Inizia da 135 e finisci a 175, così che le classi inizino a multipli di 5 e coprano tutti i dati.

Passo 2. Conta le altezze in ogni classe, dalla @fig:dph-intervals. Da 135 a meno di 140: 2. Da 140 a meno di 145: 3. Poi 7, 8, 4, 3, 2 e 1.

Passo 3. Controlla: $2 + 3 + 7 + 8 + 4 + 3 + 2 + 1 = 30$.
:::

Una tabella per classi perde alcune informazioni. Dalla tabella sappiamo che 8 alunni misurano da 150 a meno di 155 cm, ma non sappiamo più le loro altezze esatte. In cambio, vediamo la forma.

::: example ex:dph-bad-intervals (Un controesempio: classi che si sovrappongono)
Sam usa le classi da 135 a 140, da 140 a 145, da 145 a 150, e così via, e mette ogni altezza che cade su un confine in entrambe le classi. La sua tabella conta 150 due volte e ha totale 33. Queste non sono classi nel nostro senso, perché 150 appartiene a due di esse. La regola «da $a$ a meno di $b$» lo impedisce.
:::

## Scegliere le classi

Per dati scolastici, di solito funzionano bene da 5 a 10 classi. Con poche classi la forma si nasconde; con troppe classi, molte hanno 0 o 1 valore. Scegli un'ampiezza facile da leggere, come 2, 5, 10 o 20, e fai iniziare la prima classe a un multiplo dell'ampiezza. La Sezione 4 mostra che cosa succede con un'ampiezza scelta male.

Quando i dati sono arrotondati, serve attenzione. Leo ha misurato al centimetro più vicino, quindi un'altezza scritta come 150 cm è compresa tra 149.5 cm e 150.5 cm. Per dati scolastici ignoriamo questo mezzo centimetro e lavoriamo con i valori scritti.

::: pitfall pit:dph-gaps-in-table (Classi con buchi)
Kim usa le classi da 135 a 139, da 140 a 144, da 145 a 149, e così via, per altezze in centimetri interi. Questo funziona per i suoi numeri interi. Ma poi un'altezza di 139.5 cm non rientra in nessuna classe. Le classi consecutive «da $a$ a meno di $b$» non lasciano buchi, qualunque siano i dati.
:::

::: check chk:dph-intervals
1. In quale classe di ampiezza 5, che inizia a 135, cade l'altezza 165 cm? E 164 cm?
2. Costruisci una tabella delle frequenze per classi con ampiezza 10, che inizia a 0, per i dati 3, 17, 25, 8, 12, 14, 31, 19, 22, 10, 6, 28.
3. I dati vanno da 47 a 93. Scegli un'ampiezza e una prima classe.
4. Perché una tabella delle frequenze per classi perde alcune informazioni sui dati?
:::
