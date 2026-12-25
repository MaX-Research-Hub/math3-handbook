---
title: Esercizi
source: content/F1-proofs/01-statements/exercises.md
source_hash: "d95eb174"
translator: agent
reviewed_by: ""
---

::: exercise exr:stmt-which-statements {level=1}
Quali di queste frasi sono enunciati? Indica il valore di verità di ogni enunciato.

1. $2^{10} > 1000$.
2. 91 è un numero primo?
3. 91 è un numero primo.
4. $x^2 + 1 > 0$ per ogni numero reale $x$.
5. $x^2 + 1 = 0$.
6. Aggiungi 5 a entrambi i membri.
7. Ogni numero pari maggiore di 2 è somma di due primi.
:::

::: exercise exr:stmt-truth-tables {level=1}
Scrivi la tavola di verità di ogni formula. Di' quali formule sono tautologie e quali sono contraddizioni.

1. $p \wedge \neg q$.
2. $\neg(p \vee q) \vee p$.
3. $p \Rightarrow (q \Rightarrow p)$.
4. $(p \Rightarrow q) \wedge (p \wedge \neg q)$.
5. $(p \Rightarrow q) \wedge (q \Rightarrow r)$.
:::

::: exercise exr:stmt-translate {level=1}
Sia $p$ la frase «$x > 0$», $q$ la frase «$y > 0$» e $r$ la frase «$xy > 0$», per numeri reali $x$ e $y$. Scrivi ogni frase come formula.

1. $x$ e $y$ sono entrambi positivi.
2. Almeno uno tra $x$ e $y$ non è positivo.
3. Se $x$ e $y$ sono positivi, allora $xy$ è positivo.
4. $xy$ è positivo solo se $x$ è positivo.
5. $x$ è positivo, a meno che $xy$ non sia negativo o nullo.
6. $x$ è positivo oppure $y$ è positivo, ma non entrambi.
:::

::: exercise exr:stmt-to-english {level=1}
Sia $p$ la frase «il treno è in ritardo» e $q$ la frase «prendo l'autobus». Scrivi ogni formula come frase in linguaggio corrente.

1. $\neg p \wedge q$.
2. $p \Rightarrow q$.
3. $\neg q \Rightarrow \neg p$.
4. $q \Rightarrow p$.
5. $\neg(p \vee q)$.
6. $p \Leftrightarrow q$.

Quali di queste formule dicono la stessa cosa?
:::

::: exercise exr:stmt-negate {level=1}
Scrivi la negazione di ogni enunciato senza usare le parole «non è vero che». Usa le leggi di De Morgan e l'@ex:stmt-negate-implication.

1. 12 è divisibile per 3 e per 5.
2. $x \le 0$ oppure $x \ge 1$.
3. Se piove, la partita è annullata.
4. Il numero è primo e dispari.
5. Se $n$ è pari, allora $n^2$ è pari.
:::

::: exercise exr:stmt-converse-contrapositive {level=1}
Per ogni implicazione relativa a un intero $n$, scrivi il viceversa e il contronominale. Stabilisci quali dei tre enunciati sono veri per ogni intero $n$ e indica un valore di $n$ che mostra che quello falso non lo è.

1. Se $n > 5$, allora $n > 3$.
2. Se $n$ è divisibile per 10, allora $n$ è divisibile per 5.
3. Se $n^2 = 4$, allora $n = 2$.
:::

::: exercise exr:stmt-lean-read {level=1 lean=true}
Ecco quattro righe di Lean.

```lean
theorem t1 (p q : Prop) (hp : p) (hq : q) : p ∧ q := ⟨hp, hq⟩
theorem t2 (p q r : Prop) (h : p ∧ q ∧ r) : r := h.2.2
example : 10 - 3 = 7 := rfl
example (p q : Prop) (hq : q) (hpq : p → q) : p := hpq hq
```

1. Per `t1` e `t2`, nomina le ipotesi e scrivi l'enunciato con i simboli di questo libro.
2. Lean legge `p ∧ q ∧ r` come `p ∧ (q ∧ r)`. Spiega perché `h.2.2` è una dimostrazione di `r`.
3. Lean rifiuta una delle quattro righe. Quale, e perché? Quale errore della @sec:tautologies commette?
:::

::: exercise exr:stmt-laws-proof {level=2}
Dimostra ogni equivalenza due volte: una volta con una tavola di verità e una volta con una catena di leggi della @sec:equivalence.

1. $p \vee (p \wedge q) \equiv p$. (Per la catena, prima mostra $p \equiv p \wedge (q \vee \neg q)$.)
2. $\neg(p \Rightarrow q) \vee q \equiv p \vee q$.
3. $(p \Rightarrow r) \wedge (q \Rightarrow r) \equiv (p \vee q) \Rightarrow r$.
4. $p \Leftrightarrow q \equiv \neg p \Leftrightarrow \neg q$.
:::

::: exercise exr:stmt-second-distributive {level=2}
1. Scrivi la tavola di verità con otto righe che dimostra la seconda legge distributiva $p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)$.
2. Ricava la seconda legge dalla prima con le leggi di De Morgan: nega entrambi i membri e sostituisci ogni lettera con la sua negazione.
3. Trova numeri reali $a$, $b$, $c$ con $a + bc \ne (a + b)(a + c)$ e trova la condizione su $a$, $b$, $c$ perché valga l'uguaglianza.
:::

::: exercise exr:stmt-xor {level=2}
Scrivi $p \oplus q$ per l'o esclusivo dell'@ex:stmt-xor-table, che è vero esattamente quando una tra $p$ e $q$ è vera.

1. Dimostra che $p \oplus q \equiv \neg(p \Leftrightarrow q)$.
2. Dimostra che $(p \oplus q) \oplus r \equiv p \oplus (q \oplus r)$. Quando questa formula è vera?
3. Mostra che $p \oplus p$ è una contraddizione e che $(p \oplus q) \oplus q \equiv p$.
4. Mostra che $\wedge$ è distributiva rispetto a $\oplus$: $p \wedge (q \oplus r) \equiv (p \wedge q) \oplus (p \wedge r)$. $\vee$ è distributiva rispetto a $\oplus$?
:::

::: exercise exr:stmt-implication-brackets {level=2}
1. Mostra che $(p \Rightarrow q) \Rightarrow r$ e $p \Rightarrow (q \Rightarrow r)$ non sono logicamente equivalenti. Quindi le parentesi in una catena di frecce contano.
2. Dimostra che $p \Rightarrow (q \Rightarrow r) \equiv (p \wedge q) \Rightarrow r$.
3. Dimostra che $p \Rightarrow (q \wedge r) \equiv (p \Rightarrow q) \wedge (p \Rightarrow r)$.
4. $(p \vee q) \Rightarrow r$ è equivalente a $(p \Rightarrow r) \vee (q \Rightarrow r)$?
:::

::: exercise exr:stmt-valid-or-not {level=2}
Stabilisci se ogni ragionamento è valido. Per un ragionamento valido, nomina una forma della @prop:stmt-argument-forms che usa oppure dai una tavola. Per un ragionamento non valido, indica una riga della tavola che lo mostra.

1. $p \vee q$ e $\neg q$, quindi $p$.
2. $p \Rightarrow q$, $q \Rightarrow r$ e $\neg r$, quindi $\neg p$.
3. $p \Rightarrow q$ e $\neg p \Rightarrow q$, quindi $q$.
4. $p \Rightarrow q$ e $p \Rightarrow r$, quindi $q \Rightarrow r$.
5. Se il numero è divisibile per 9, allora è divisibile per 3. Il numero non è divisibile per 9. Quindi non è divisibile per 3.
:::

::: exercise exr:stmt-count-tables {level=2}
1. L'ultima colonna di una tavola di verità con le lettere $p$ e $q$ è un elenco di quattro valori V o F. Quante ultime colonne diverse ci sono?
2. Per ogni ultima colonna possibile, indica una formula con questa tavola. (Parecchie sono in questo capitolo.)
3. Quante ultime colonne diverse ha una tavola di verità con $n$ lettere? Calcola il numero per $n = 3$ e $n = 5$.
:::

::: exercise exr:stmt-go-laws {level=2 compute=true}
Usa il pacchetto Go `truthtable` della @sec:not-and-or. La sua funzione `Equivalent` verifica se due formule, scritte con `~ & | -> <->`, sono logicamente equivalenti.

1. Verifica così le leggi della @prop:stmt-laws e dell'@exr:stmt-laws-proof.
2. Siano $c_1$ e $c_2$ due connettivi tra $\wedge$, $\vee$, $\Rightarrow$. Scrivi un programma che verifica, per ciascuna delle nove coppie, se $p \mathbin{c_1} (q \mathbin{c_2} r) \equiv (p \mathbin{c_1} q) \mathbin{c_2} r$. Spiega ogni coppia che passa con le leggi di questo capitolo.
:::

::: exercise exr:stmt-lean-change {level=2 lean=true}
Scrivi una riga di Lean per ogni enunciato, nello stile della @sec:lean. Usa `h.1`, `h.2`, le parentesi angolari e macchine che prendono in ingresso una dimostrazione.

1. Per gli enunciati $p$ e $q$: se $p \wedge q$, allora $p$.
2. La regola della catena: da `hpq : p → q`, `hqr : q → r` e `hp : p`, una dimostrazione di `r`.
3. Da `hpq : p → q` e `hpr : p → r`, una dimostrazione di `p → q ∧ r`. (Usa `fun hp => ...`.)
4. Spiega a parole perché ciascuna delle tue righe è una dimostrazione corretta.
:::

::: exercise exr:stmt-dnf {level=3}
Una formula è in forma normale disgiuntiva quando è un «o» di termini, e ogni termine è un «e» di lettere e lettere negate, come $(p \wedge \neg q) \vee (\neg p \wedge q \wedge r)$.

1. Scrivi $p \Leftrightarrow q$ e $p \oplus q$ in forma normale disgiuntiva.
2. Trova una formula in forma normale disgiuntiva per la tavola con tre lettere che è V esattamente nelle righe in cui almeno due delle lettere sono V.
3. Dimostra che ogni tavola di verità, con un numero qualsiasi di lettere, è la tavola di una formula in forma normale disgiuntiva. Che cosa fai con una tavola che non ha V nell'ultima colonna?
:::

::: exercise exr:stmt-complete-sets {level=3}
Un insieme di connettivi è completo quando ogni tavola di verità è la tavola di una formula che usa solo questi connettivi.

1. Usa l'@exr:stmt-dnf e le leggi di De Morgan per dimostrare che $\{\neg, \wedge\}$ è completo e che $\{\neg, \vee\}$ è completo.
2. Dimostra che $\{\neg, \Rightarrow\}$ è completo.
3. Dimostra che $\{\wedge, \vee\}$ non è completo. Mostra che ogni formula con solo $\wedge$ e $\vee$ è vera nella riga in cui tutte le lettere sono V.
4. $\{\wedge, \vee, \Rightarrow\}$ è completo?
:::

::: exercise exr:stmt-nand {level=3}
Scrivi $p \uparrow q$ per $\neg(p \wedge q)$, «non entrambi», e $p \downarrow q$ per $\neg(p \vee q)$, «né ... né».

1. Esprimi $\neg p$, $p \wedge q$ e $p \vee q$ con solo $\uparrow$.
2. Deduci dall'@exr:stmt-complete-sets che $\{\uparrow\}$ è completo. Dimostra lo stesso per $\{\downarrow\}$.
3. Dimostra che nessun altro connettivo binario è completo da solo. (Guarda le righe in cui tutte le lettere sono V e in cui tutte le lettere sono F.)
:::

::: exercise exr:stmt-knights-knaves {level=4 source=smullyan1978}
Su un'isola ogni persona è un cavaliere, che dice sempre il vero, o un furfante, che mente sempre. Sia $a$ l'enunciato «A è un cavaliere». Una frase $S$ detta da A dà l'equivalenza $a \Leftrightarrow S$, che deve essere vera.

1. A dice: «Almeno uno tra noi due è un furfante.» Che cosa sono A e B?
2. A dice: «Siamo entrambi furfanti.» Che cosa sono A e B?
3. A dice: «Sono un furfante oppure B è un cavaliere.» Che cosa sono A e B?
4. Ti trovi a un bivio con un isolano e non sai se l'isolano è un cavaliere o un furfante. Una strada porta al villaggio. Trova una domanda con risposta sì o no che ti dica la strada. Dimostra con una tavola di verità che la tua domanda funziona.

Smullyan costruisce un intero libro di enigmi a partire da quest'isola [@smullyan1978, Capitolo 3].
:::

## Parliamone

- Spiega a un amico perché «se i maiali volano, allora $1 = 2$» è un enunciato vero. Usa la promessa della @fig:stmt-promise-cases.
- Trova tre frasi in un giornale, una legge o una pubblicità che usano «se», «solo se» o «a meno che». Scrivi ciascuna come formula e discuti se l'autore intendesse anche il viceversa.
- Discuti con un compagno la differenza tra «logicamente equivalente» ed «uguale». $p \wedge q$ è la stessa formula di $q \wedge p$?
- Prova l'enigma delle carte della pagina iniziale con un amico che non ha letto questo capitolo, e poi quella sull'età per bere. Quale gli riesce più facile, e perché?
- Digita le righe della @sec:lean nell'editor web di Lean, cambia un simbolo in ciascuna e guarda i messaggi che Lean dà.
