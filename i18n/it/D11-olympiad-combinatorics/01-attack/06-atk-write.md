---
title: Scrivere la soluzione
source: content/D11-olympiad-combinatorics/01-attack/06-atk-write.md
source_hash: "6b53e86b"
translator: agent
reviewed_by: ""
---

In gara, chi corregge dà punti per quello che è scritto sul foglio, non per quello che sai. Il correttore non vede le tue tabelle né i tuoi tentativi falliti, e un amico o un gruppo di studio che legge la tua soluzione ha solo la pagina. Perciò un problema risolto non è finito finché un'altra persona non può controllare la soluzione riga per riga. Questa sezione dice che cosa contiene una soluzione così e mostra una stesura debole e una buona relative allo stesso problema.

## Che cosa contiene una soluzione

Un problema che chiede «trova tutti gli $n$ tali che...» o «quanti sono...» ha una risposta, e una soluzione completa è fatta di tre parti.

1. **La risposta**, dichiarata all'inizio, in una forma che non lascia dubbi: «i numeri $n$ con $n \equiv 0$ oppure $3 \pmod 4$», non «i multipli di 4 e altri ancora».
2. **La dimostrazione che la risposta funziona.** Per ogni valore indicato, mostra che ha la proprietà, di solito con una costruzione che il lettore può verificare.
3. **La dimostrazione che nient'altro funziona.** Mostra che ogni valore con la proprietà compare nella risposta. Questa parte è spesso la più difficile, ed è quella che le soluzioni deboli omettono.

Un problema che chiede «dimostra che...» non ha una risposta da dichiarare, ma le altre regole sono le stesse. Ogni passo ha una ragione, e la ragione è scritta. Ogni lettera è definita prima di essere usata. Una suddivisione in casi enuncia tutti i casi e tratta ciascuno di essi. Un fatto standard (il principio dei cassetti, il lemma delle strette di mano, una formula del Capitolo 1) si può citare per nome; un fatto che hai trovato da solo va dimostrato.

## Un problema e due stesure

::: example ex:atk-equal-split-problem (Due insiemi con somme uguali)
Trova tutti gli interi positivi $n$ tali che l'insieme $\{1, 2, \dots, n\}$ si possa dividere in due insiemi con la stessa somma.
:::

Casi piccoli prima. Per $n = 1, 2$ non funziona. Per $n = 3$: $\{1, 2\}$ e $\{3\}$. Per $n = 4$: $\{1, 4\}$ e $\{2, 3\}$. Per $n = 5, 6$ non funziona, poiché il totale $15$ oppure $21$ è dispari. Per $n = 7$: $\{1, 2, 4, 7\}$ e $\{3, 5, 6\}$, entrambi con somma 14. Per $n = 8$: $\{1, 4, 5, 8\}$ e $\{2, 3, 6, 7\}$. La tabella suggerisce che $n$ funziona quando $n$ dà resto 0 o 3 dividendo per 4.

Ecco una stesura debole di questa soluzione, di quelle che i correttori vedono spesso.

::: example ex:atk-bad-solution (Una stesura debole)
«La somma è $n(n+1)/2$, che deve essere pari. Proviamo i casi piccoli: 3 funziona ($1 + 2 = 3$), 4 funziona ($1 + 4 = 2 + 3$), 7 e 8 funzionano. 5 e 6 non funzionano. Quindi la risposta è $n = 4k$ oppure $4k + 3$. Per gli altri la somma è dispari, quindi è impossibile.»
:::

Ha la risposta giusta, e ogni frase che contiene è vera. Un correttore le darebbe comunque pochi punti.

- La risposta arriva per ultima ed è scritta come «$n = 4k$ oppure $4k + 3$» senza un intervallo per $k$. È incluso $n = 0$? È ammesso $k = 0$ in $4k + 3$?
- La dimostrazione che i valori funzionano si riduce a quattro esempi. Quattro esempi non mostrano che $n = 100$ o $n = 1003$ funziona. È di nuovo l'avvertimento della Sezione 2: una tabella non è una dimostrazione.
- La dimostrazione che nient'altro funziona dice «la somma è dispari» senza mostrare perché $n(n + 1)/2$ è dispari esattamente quando $n \equiv 1$ oppure $2 \pmod 4$.
- La ragione «la somma deve essere pari» è enunciata senza la propria ragione: il totale è il doppio della somma di un insieme.

Ecco una stesura completa. Mantiene l'ordine delle tre parti.

::: proposition prop:atk-equal-split (Somme uguali)
L'insieme $\{1, 2, \dots, n\}$ si può dividere in due insiemi con la stessa somma se e solo se $n \equiv 0 \pmod 4$ oppure $n \equiv 3 \pmod 4$.
:::

::: proof
**La risposta.** Gli interi $n \ge 1$ che lasciano resto 0 o 3 dividendo per 4.

**Nient'altro funziona.** Supponi $\{1, \dots, n\} = A \cup B$ con $A \cap B = \emptyset$ e la stessa somma $s$ in $A$ e in $B$. Allora $2s = 1 + 2 + \dots + n = n(n+1)/2$, quindi $n(n+1)/2$ è pari, cioè $4$ divide $n(n+1)$. Tra i due numeri consecutivi $n$ e $n + 1$ uno è dispari, quindi 4 divide l'altro. Se $4 \mid n$, allora $n \equiv 0 \pmod 4$. Se $4 \mid n + 1$, allora $n \equiv 3 \pmod 4$.

**Questi valori funzionano.** Prima sia $n = 4q$ con $q \ge 1$. Dividi $\{1, \dots, n\}$ nei $q$ blocchi $\{a, a + 1, a + 2, a + 3\}$ con $a = 1, 5, 9, \dots, n - 3$. In ogni blocco, metti $a$ e $a + 3$ in $A$ e $a + 1$ e $a + 2$ in $B$. Entrambe le coppie hanno somma $2a + 3$, quindi ogni blocco aggiunge la stessa quantità a $A$ e a $B$, e le somme di $A$ e $B$ sono uguali.

Ora sia $n = 4q + 3$ con $q \ge 0$. Metti 1 e 2 in $A$ e 3 in $B$: entrambi ottengono somma 3. Dividi il resto, $\{4, \dots, n\}$, nei $q$ blocchi $\{a, \dots, a + 3\}$ con $a = 4, 8, \dots, n - 3$, e dividi ogni blocco come prima. Anche stavolta le somme di $A$ e $B$ sono uguali.
:::

::: lean prop:atk-equal-split
:::

La @fig:atk-split mostra la costruzione per $n = 8$ e $n = 11$.

::: figure fig:atk-split {fig=d11-atk-split}
Le suddivisioni della dimostrazione della @prop:atk-equal-split per $n = 8$ e $n = 11$. Le caselle colorate formano un insieme e quelle bianche l'altro. In ogni blocco di quattro, i due numeri esterni vanno in un insieme e i due interni nell'altro. Per $n = 11$ i primi tre numeri formano l'avvio $1 + 2 = 3$.
:::

La stesura buona non è molto più lunga di quella debole. È diversa perché ogni affermazione è giustificata: la risposta ha un intervallo chiaro, ogni caso della costruzione è descritto per ogni $n$, e il ragionamento sulla parità ha la sua ragione.

## Abitudini per la stesura

- **La bozza e la copia finale sono testi diversi.** L'ordine in cui hai trovato la soluzione raramente è quello migliore per presentarla. Nella stesura la costruzione generale viene prima, e i casi piccoli spariscono.
- **Nomina i casi.** «Caso 1: $n$ pari. Caso 2: $n$ dispari.» Un lettore non dovrebbe mai dover indovinare se manca un caso.
- **Controlla i casi limite.** $n$ piccolo, $n = 0$ se è ammesso, insiemi vuoti, uguaglianza in una disuguaglianza. La costruzione per $n = 4q + 3$ qui sopra deve funzionare anche per $q = 0$, dove non ci sono blocchi, e funziona.
- **Leggila come la legge il lettore.** Quando hai finito, leggi la stesura come se non avessi mai visto il problema, e segna ogni punto in cui hai dovuto ripensare alla bozza. Ogni segno è una frase che manca.

L'ultima abitudine è il «guardare indietro» della @fig:atk-polya-loop. Pólya chiede anche, quando guardi indietro, se sai vedere il risultato a colpo d'occhio, se puoi usarlo per un altro problema o ottenerlo in un modo diverso [@polya2014]. Per le somme uguali, un modo diverso è costruire gli insiemi in modo goloso: scendi da $n$ e metti ogni numero nell'insieme con la somma minore. Gli esercizi chiedono se questo funziona sempre.

::: check chk:atk-write
1. Nella dimostrazione della @prop:atk-equal-split, dai gli insiemi $A$ e $B$ per $n = 12$.
2. Una soluzione dice: «Per $n \ge 3$ la disuguaglianza vale, perché vale per $n = 3, 4, 5$ e il primo membro cresce più in fretta del secondo.» Che che cosa manca?
3. Scrivi la risposta dell'@ex:atk-handshake nella forma della dimostrazione della @prop:atk-equal-split: prima la risposta, poi le ragioni.
:::
