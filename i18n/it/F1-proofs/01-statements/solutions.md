---
title: Soluzioni
source: content/F1-proofs/01-statements/solutions.md
source_hash: "daa58f35"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:stmt-statements
1. (a) Un enunciato, falso. (b) Non è un enunciato: la sua verità dipende da $x$. (c) Non è un enunciato: un comando. (d) Un enunciato, falso: ci sono infiniti primi. (e) Un enunciato, vero: 10 è un multiplo di 5.
2. Per $x = 3$: $9 - 15 + 6 = 0$, un enunciato vero. Per $x = 4$: $16 - 20 + 6 = 2$, quindi l'enunciato è falso.
3. Per esempio: «ogni numero pari maggiore di 2 è somma di due primi», oppure «ci sono infiniti primi $p$ tali che anche $p + 2$ sia primo».
:::

::: answer chk:stmt-not-and-or
1. $p$ è F e $q$ è V. Quindi $\neg p$ è V, $p \wedge q$ è F, $p \vee q$ è V e $\neg p \wedge \neg q$ è F.
2. $2^4 = 16$ righe. Le prime tre sono V V V V, V V V F, V V F V e l'ultima è F F F F (nell'ordine $p, q, r, s$).
3. Nelle righe V V, V F, F V, F F i valori sono V, F, V, V.
4. «$1 \le x \le 2$» è $\neg(x < 1) \wedge \neg(x > 2)$. La sua negazione è $(x < 1) \vee (x > 2)$, per la legge di De Morgan della @sec:equivalence o per la tavola di $\wedge$.
:::

::: answer chk:stmt-if-then
1. «Se $3 < 2$, allora $3 = 5$» è vero, perché l'ipotesi è falsa. «$3 < 2$ se e solo se $3 = 5$» è vero, perché entrambe le parti sono false.
2. «Se un triangolo è equilatero, allora è isoscele.» Questo è vero. Il viceversa «se un triangolo è isoscele, allora è equilatero» è falso: il triangolo con lati 2, 2, 3 è isoscele e non equilatero.
3. $p$ falso e $q$ vero.
4. No. La promessa è «se prendi il dolce, allora hai finito il piatto». La sua ipotesi, «prendi il dolce», è falsa, quindi la promessa è stata mantenuta.
:::

::: answer chk:stmt-equivalence
1. $x \le 0$ oppure $y \le 0$.
2. Contronominale: «se un numero intero non è divisibile per 5, allora non termina per 5». È vero, come lo è l'implicazione. Viceversa: «se un numero intero è divisibile per 5, allora termina per 5». È falso: 10 è divisibile per 5 e termina per 0.
3. $\neg(p \vee \neg q) \equiv \neg p \wedge \neg\neg q \equiv \neg p \wedge q$, per la legge di De Morgan e la doppia negazione.
4. No. Nella riga in cui $p$ è F e $q$ è V, $p \Rightarrow q$ è V e $\neg p \Rightarrow \neg q$ è F.
:::

::: answer chk:stmt-tautologies
1. Una tautologia. La prima parte $p \Rightarrow q$ è falsa solo quando $p$ è V e $q$ è F, e in quella riga la seconda parte $q \Rightarrow p$ è vera.
2. Valido. La premessa $\neg p$ è vera solo quando $p$ è F, e allora $p \vee q$ è vera solo quando $q$ è V.
3. Modus tollens.
4. Chi beve la birra (controlla l'età) e la persona di 16 anni (controlla la bevanda). Chi beve il succo e la persona di 25 anni non possono violare la regola.
:::

::: answer chk:stmt-lean
1. Il nome è `mp_example`. Le ipotesi sono `p q : Prop` (due enunciati), `hp : p` e `hpq : p → q`. L'enunciato è `q` e la dimostrazione è `hpq hp`.
2. Per gli enunciati $p$ e $q$: se $p \wedge q$, allora $p$. In simboli, $(p \wedge q) \Rightarrow p$.
3. Lean accetta la prima riga, perché $3 + 4$, calcolato, dà 7. Rifiuta la seconda riga.
:::

## Esercizi

::: solution exr:stmt-which-statements
1. Un enunciato, vero: $2^{10} = 1024$.
2. Non è un enunciato: una domanda.
3. Un enunciato, falso: $91 = 7 \cdot 13$.
4. Un enunciato, vero: $x^2 \ge 0$, quindi $x^2 + 1 \ge 1$.
5. Non è un enunciato: una frase aperta con la lettera $x$.
6. Non è un enunciato: un comando.
7. Un enunciato. È la congettura di Goldbach, e nessuno ne conosce il valore di verità.
:::

::: solution exr:stmt-truth-tables
Diamo l'ultima colonna nell'ordine delle righe della @sec:not-and-or.

1. F, V, F, F. Nessuna delle due.
2. V, V, F, V. Nessuna delle due.
3. V, V, V, V. Una tautologia: quando $p$ è V, l'implicazione interna $q \Rightarrow p$ è V.
4. F, F, F, F. Una contraddizione: la seconda parte è vera solo nella riga V F, dove la prima parte è falsa.
5. Con tre lettere, da V V V a F F F: V, F, F, F, V, F, V, V. Nessuna delle due.
:::

::: solution exr:stmt-translate
1. $p \wedge q$.
2. $\neg p \vee \neg q$, che è equivalente a $\neg(p \wedge q)$.
3. $(p \wedge q) \Rightarrow r$.
4. $r \Rightarrow p$.
5. «$A$ a meno che non valga $B$» significa «se non $B$, allora $A$». Qui $B$ è $\neg r$, quindi la formula è $\neg\neg r \Rightarrow p$, cioè $r \Rightarrow p$. Dice la stessa cosa del punto 4.
6. $(p \vee q) \wedge \neg(p \wedge q)$.
:::

::: solution exr:stmt-to-english
1. Il treno non è in ritardo e prendo l'autobus.
2. Se il treno è in ritardo, prendo l'autobus.
3. Se non prendo l'autobus, il treno non è in ritardo.
4. Se prendo l'autobus, il treno è in ritardo. (Prendo l'autobus solo se il treno è in ritardo.)
5. Il treno non è in ritardo e non prendo l'autobus. (Né il treno è in ritardo, né prendo l'autobus.)
6. Prendo l'autobus se e solo se il treno è in ritardo.

I punti 2 e 3 dicono la stessa cosa: sono un'implicazione e il suo contronominale.
:::

::: solution exr:stmt-negate
1. 12 non è divisibile per 3, oppure 12 non è divisibile per 5. (La negazione è vera.)
2. $x > 0$ e $x < 1$, cioè $0 < x < 1$.
3. Piove e la partita non è annullata.
4. Il numero non è primo, oppure è pari.
5. $n$ è pari e $n^2$ è dispari.
:::

::: solution exr:stmt-converse-contrapositive
1. Viceversa: se $n > 3$, allora $n > 5$. Contronominale: se $n \le 3$, allora $n \le 5$. L'implicazione e il contronominale sono veri. Il viceversa cade per $n = 4$.
2. Viceversa: se $n$ è divisibile per 5, allora $n$ è divisibile per 10. Contronominale: se $n$ non è divisibile per 5, allora $n$ non è divisibile per 10. L'implicazione e il contronominale sono veri. Il viceversa cade per $n = 5$.
3. Viceversa: se $n = 2$, allora $n^2 = 4$. Contronominale: se $n \ne 2$, allora $n^2 \ne 4$. Il viceversa è vero. L'implicazione e il contronominale non valgono entrambi per $n = -2$, come prevede la @prop:contrapositive.
:::

::: solution exr:stmt-lean-read
1. Per `t1` le ipotesi sono gli enunciati `p` e `q` e le dimostrazioni `hp : p` e `hq : q`. L'enunciato è $p \wedge q$: da $p$ e $q$ otteniamo $p \wedge q$. Per `t2` le ipotesi sono gli enunciati `p`, `q`, `r` e `h : p ∧ q ∧ r`. L'enunciato è $r$: in simboli, $(p \wedge (q \wedge r)) \Rightarrow r$.
2. `h` dimostra `p ∧ (q ∧ r)`, quindi `h.2` dimostra la seconda parte `q ∧ r`, e `h.2.2` dimostra la sua seconda parte `r`.
3. Lean rifiuta l'ultima riga. La macchina `hpq` trasforma una dimostrazione di `p` in una dimostrazione di `q`, ma qui riceve una dimostrazione di `q`, e la riga vuole dimostrare `p`. Il ragionamento «$p \Rightarrow q$ e $q$, quindi $p$» è l'errore dell'@pit:stmt-affirm-consequent, e non è valido, quindi nessuna dimostrazione può funzionare. La riga `10 - 3 = 7` è accettata, perché $10 - 3$, calcolato, dà 7.
:::

::: solution exr:stmt-laws-proof
1. La tavola di $p \vee (p \wedge q)$ è V, V, F, F, la stessa della colonna di $p$. Per la catena, $q \vee \neg q$ è V in ogni riga, quindi $p \wedge (q \vee \neg q)$ ha il valore di $p$ in ogni riga, e $p \equiv p \wedge (q \vee \neg q)$. Allora
$$ \begin{aligned} p \vee (p \wedge q) &\equiv (p \wedge (q \vee \neg q)) \vee (p \wedge q) \\ &\equiv ((p \wedge q) \vee (p \wedge \neg q)) \vee (p \wedge q) && \text{prima legge distributiva} \\ &\equiv (p \wedge q) \vee (p \wedge \neg q) && \text{leggi commutativa, associativa, idempotente} \\ &\equiv p \wedge (q \vee \neg q) \equiv p && \text{prima legge distributiva.} \end{aligned} $$
2. Entrambi i membri hanno la tavola V, V, V, F. Per l'@ex:stmt-negate-implication e la seconda legge distributiva, $\neg(p \Rightarrow q) \vee q \equiv (p \wedge \neg q) \vee q \equiv (p \vee q) \wedge (\neg q \vee q)$. Come nel punto 1, $\neg q \vee q$ è V in ogni riga, quindi questo è equivalente a $p \vee q$.
3. Entrambi i membri sono falsi esattamente nelle righe V V F, V F F e F V F, dove $r$ è falso e $p$ o $q$ è vero. La catena: $(p \Rightarrow r) \wedge (q \Rightarrow r) \equiv (\neg p \vee r) \wedge (\neg q \vee r) \equiv (\neg p \wedge \neg q) \vee r \equiv \neg(p \vee q) \vee r \equiv (p \vee q) \Rightarrow r$, per la @prop:implication-as-or, la seconda legge distributiva con la legge commutativa, la legge di De Morgan e ancora la @prop:implication-as-or.
4. Entrambi i membri sono veri esattamente nelle righe V V e F F. La catena: $\neg p \Leftrightarrow \neg q \equiv (\neg p \Rightarrow \neg q) \wedge (\neg q \Rightarrow \neg p) \equiv (q \Rightarrow p) \wedge (p \Rightarrow q) \equiv p \Leftrightarrow q$, per la @prop:stmt-iff-two-implications, la @prop:contrapositive due volte e la legge commutativa.
:::

::: solution exr:stmt-second-distributive
1. Nelle righe da V V V a F F F, $q \wedge r$ è V, F, F, F, V, F, F, F. Quindi $p \vee (q \wedge r)$ è V, V, V, V, V, F, F, F. Le colonne $p \vee q$ e $p \vee r$ sono V, V, V, V, V, V, F, F e V, V, V, V, V, F, V, F, e la loro congiunzione è V, V, V, V, V, F, F, F. Le due colonne coincidono.
2. Per le leggi di De Morgan, $\neg(p \vee (q \wedge r)) \equiv \neg p \wedge (\neg q \vee \neg r)$ e $\neg((p \vee q) \wedge (p \vee r)) \equiv (\neg p \wedge \neg q) \vee (\neg p \wedge \neg r)$. Queste due sono equivalenti per la prima legge distributiva con $\neg p$, $\neg q$, $\neg r$ al posto di $p$, $q$, $r$. Due formule le cui negazioni coincidono in ogni riga coincidono in ogni riga, quindi la seconda legge vale.
3. Per $a = b = c = 1$: $a + bc = 2$ e $(a + b)(a + c) = 4$. In generale $(a + b)(a + c) = a^2 + ab + ac + bc$, quindi l'uguaglianza vale esattamente quando $a^2 + ab + ac = a$, cioè $a(a + b + c - 1) = 0$: quando $a = 0$ oppure $a + b + c = 1$.
:::

::: solution exr:stmt-xor
1. $p \oplus q$ è F, V, V, F e $p \Leftrightarrow q$ è V, F, F, V. Ogni valore di una colonna è la negazione dell'altra.
2. La formula $p \oplus q$ è V esattamente quando una tra $p$ e $q$ è V, e $\oplus\, r$ cambia il valore esattamente quando $r$ è V. Quindi $(p \oplus q) \oplus r$ è V esattamente quando un numero dispari di lettere è V. Lo stesso ragionamento vale per $p \oplus (q \oplus r)$. Entrambe le colonne sono V, F, F, V, F, V, V, F nelle righe da V V V a F F F.
3. $p \oplus p$ confronta $p$ con sé stesso, quindi è F in entrambe le righe. Poi, $p \oplus$ F ha il valore di $p$, e $p \oplus$ V ha il valore di $\neg p$. Se $q$ è F, $(p \oplus q) \oplus q$ è $p$. Se $q$ è V, è $\neg\neg p$, che è $p$.
4. Se $p$ è F, entrambi i membri sono F. Se $p$ è V, entrambi i membri hanno il valore di $q \oplus r$. Quindi $\wedge$ è distributiva rispetto a $\oplus$. L'operazione $\vee$ non lo è: nella riga V V V, $p \vee (q \oplus r)$ è V e $(p \vee q) \oplus (p \vee r)$ è V $\oplus$ V, che è F.
:::

::: solution exr:stmt-implication-brackets
1. Nella riga F V F, $(p \Rightarrow q) \Rightarrow r$ è V $\Rightarrow$ F, che è F, mentre $p \Rightarrow (q \Rightarrow r)$ è V, perché $p$ è F.
2. $p \Rightarrow (q \Rightarrow r) \equiv \neg p \vee (\neg q \vee r) \equiv (\neg p \vee \neg q) \vee r \equiv \neg(p \wedge q) \vee r \equiv (p \wedge q) \Rightarrow r$, per la @prop:implication-as-or due volte, la legge associativa, la legge di De Morgan e la @prop:implication-as-or.
3. $p \Rightarrow (q \wedge r) \equiv \neg p \vee (q \wedge r) \equiv (\neg p \vee q) \wedge (\neg p \vee r) \equiv (p \Rightarrow q) \wedge (p \Rightarrow r)$, per la seconda legge distributiva.
4. No. Nella riga V F F, $(p \vee q) \Rightarrow r$ è F, mentre $(p \Rightarrow r) \vee (q \Rightarrow r)$ è F $\vee$ V, che è V. Infatti $(p \Rightarrow r) \vee (q \Rightarrow r) \equiv \neg p \vee \neg q \vee r \equiv (p \wedge q) \Rightarrow r$.
:::

::: solution exr:stmt-valid-or-not
1. Valido. La premessa $\neg q$ vale solo quando $q$ è F, e allora $p \vee q$ vale solo quando $p$ è V.
2. Valido. La regola della catena dà $p \Rightarrow r$ dalle prime due premesse, e il modus tollens con $\neg r$ dà $\neg p$.
3. Valido. Supponiamo che una riga renda $q$ falso. Allora $p \Rightarrow q$ è vero solo se $p$ è F, e $\neg p \Rightarrow q$ è vero solo se $\neg p$ è F, cioè $p$ è V. Entrambi non possono valere, quindi in ogni riga dove entrambe le premesse sono vere, $q$ è vera.
4. Non valido. Nella riga dove $p$ è F, $q$ è V e $r$ è F, entrambe le premesse sono vere, perché $p$ è falso e $q \Rightarrow r$ è falso.
5. Non valido. Nega l'ipotesi (@pit:stmt-deny-antecedent). Il numero 3 non è divisibile per 9, ma è divisibile per 3.
:::

::: solution exr:stmt-count-tables
1. Ognuna delle quattro righe prende V o F, quindi ci sono $2^4 = 16$ ultime colonne.
2. La tavola dopo questo elenco dà una formula per ogni ultima colonna. La colonna elenca i valori nelle righe V V, V F, F V, F F.
3. Una tavola con $n$ lettere ha $2^n$ righe, e ogni riga prende V o F, quindi ci sono $2^{2^n}$ ultime colonne. Per $n = 3$ ce ne sono $2^8 = 256$, e per $n = 5$ ce ne sono $2^{32} = 4\,294\,967\,296$.

| Colonna | Formula | Colonna | Formula |
| --- | --- | --- | --- |
| V V V V | $p \vee \neg p$ | F V V V | $\neg(p \wedge q)$ |
| V V V F | $p \vee q$ | F V V F | $p \oplus q$ |
| V V F V | $q \Rightarrow p$ | F V F V | $\neg q$ |
| V V F F | $p$ | F V F F | $p \wedge \neg q$ |
| V F V V | $p \Rightarrow q$ | F F V V | $\neg p$ |
| V F V F | $q$ | F F V F | $\neg p \wedge q$ |
| V F F V | $p \Leftrightarrow q$ | F F F V | $\neg p \wedge \neg q$ |
| V F F F | $p \wedge q$ | F F F F | $p \wedge \neg p$ |
:::

::: solution exr:stmt-go-laws
1. Ogni chiamata come `Equivalent("~(p & q)", "~p | ~q")` restituisce `true`. I test del pacchetto fanno lo stesso per le leggi della @prop:stmt-laws.
2. Un ciclo sulle nove coppie costruisce le due stringhe, per esempio `"p -> (q | r)"` e `"(p -> q) | r"`, e chiama `Equivalent`. Tre coppie passano: $(\wedge, \wedge)$ e $(\vee, \vee)$, che sono le leggi associative, e $(\Rightarrow, \vee)$. Quest'ultima vale perché $p \Rightarrow (q \vee r) \equiv \neg p \vee (q \vee r) \equiv (\neg p \vee q) \vee r \equiv (p \Rightarrow q) \vee r$.
:::

::: solution exr:stmt-lean-change
```lean
example (p q : Prop) (h : p ∧ q) : p := h.1

example (p q r : Prop) (hpq : p → q) (hqr : q → r) (hp : p) : r := hqr (hpq hp)

example (p q r : Prop) (hpq : p → q) (hpr : p → r) : p → q ∧ r :=
  fun hp => ⟨hpq hp, hpr hp⟩
```

Nella prima riga, `h.1` è la prima parte della coppia `h`, una dimostrazione di `p`. Nella seconda riga, `hpq hp` è una dimostrazione di `q`, e la macchina `hqr` la trasforma in una dimostrazione di `r`. Nella terza riga, l'enunciato è un'implicazione, quindi la dimostrazione è una macchina. Data una dimostrazione `hp` di `p`, restituisce la coppia di `hpq hp`, una dimostrazione di `q`, e `hpr hp`, una dimostrazione di `r`.
:::

::: hint exr:stmt-dnf
Per ogni riga della tavola con un V, forma la «e» delle lettere che sono V in quella riga e le negazioni delle lettere che sono F. Questo termine è vero solo in quella riga. La «o» di questi termini ha la tavola data. Per una tavola senza V, usa $p \wedge \neg p$. Per il punto 2, la formula $(p \wedge q) \vee (p \wedge r) \vee (q \wedge r)$ è più breve di quella che dà il metodo.
:::

::: hint exr:stmt-complete-sets
Sostituisci ogni $\vee$ in una forma normale disgiuntiva con $A \vee B \equiv \neg(\neg A \wedge \neg B)$, e ogni $\wedge$ con $A \wedge B \equiv \neg(\neg A \vee \neg B)$. Per $\{\neg, \Rightarrow\}$ usa $A \vee B \equiv \neg A \Rightarrow B$. Per il punto 3, costruisci le formule passo per passo: una lettera è V nella riga con tutte V, e $\wedge$ e $\vee$ di due parti che sono V danno V. Quindi nessuna formula con solo $\wedge$ e $\vee$ ha la tavola di $\neg p$. Lo stesso ragionamento risolve il punto 4, perché V $\Rightarrow$ V è V.
:::

::: hint exr:stmt-nand
$\neg p \equiv p \uparrow p$, $p \wedge q \equiv (p \uparrow q) \uparrow (p \uparrow q)$ e $p \vee q \equiv (p \uparrow p) \uparrow (q \uparrow q)$. Per il punto 3, un connettivo completo $c$ deve dare F nella riga V V, altrimenti, come nell'@exr:stmt-complete-sets, ogni formula è V nella riga con tutte V. Allo stesso modo deve dare V nella riga F F. Restano quattro tavole: due sono $\uparrow$ e $\downarrow$, e le altre due sono $\neg p$ e $\neg q$, che costruiscono solo formule con una lettera.
:::

::: hint exr:stmt-knights-knaves
In ogni rompicapo, prova $a$ vero e $a$ falso, e trova il valore di $b$ che rende vero $a \Leftrightarrow S$. Le risposte sono: (1) A è un cavaliere e B è un furfante; (2) A è un furfante e B è un cavaliere; (3) entrambi sono cavalieri. Per il punto 4, sia $k$ «sei un cavaliere» e $\ell$ «la strada di sinistra porta al villaggio», e chiedi «è vero $k \Leftrightarrow \ell$?». Un cavaliere risponde sì quando la domanda è vera, e un furfante risponde sì quando è falsa. Quindi la risposta è sì esattamente quando $k \Leftrightarrow (k \Leftrightarrow \ell)$ è vera, e questa formula è equivalente a $\ell$.
:::
