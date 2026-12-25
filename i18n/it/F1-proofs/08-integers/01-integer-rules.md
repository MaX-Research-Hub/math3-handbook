---
title: Gli interi
source: content/F1-proofs/08-integers/01-integer-rules.md
source_hash: "c02211c3"
translator: agent
reviewed_by: ""
---

Nei numeri naturali puoi sommare e moltiplicare, ma non puoi sempre sottrarre: $3 - 5$ non è un numero naturale. Un termometro che segna $-4$ gradi e un conto in banca in rosso di 30 euro hanno bisogno di numeri minori di 0. Quindi aggiungiamo i negativi $-1, -2, -3, \dots$ a $\mathbb{N}$ e otteniamo gli interi. Li usi nei calcoli da anni. In questa sezione scriviamo le regole che hai usato e le prendiamo come punto di partenza delle dimostrazioni in questo capitolo e nel prossimo.

## Le regole dell'aritmetica

::: definition def:integers (Gli interi)
Gli **interi** sono i numeri $\dots, -3, -2, -1, 0, 1, 2, 3, \dots$, e $\mathbb{Z}$ è il loro insieme. Per ogni $a, b, c \in \mathbb{Z}$, la somma $a + b$ e il prodotto $ab$ sono interi, e valgono queste regole.

1. L'ordine non conta: $a + b = b + a$ e $ab = ba$.
2. Le parentesi non contano: $(a + b) + c = a + (b + c)$ e $(ab)c = a(bc)$.
3. La moltiplicazione è distributiva rispetto all'addizione: $a(b + c) = ab + ac$.
4. Zero e uno: $a + 0 = a$ e $a \cdot 1 = a$, e $0 \neq 1$.
5. Opposti: esiste un intero $-a$ tale che $a + (-a) = 0$.
:::

La lettera $\mathbb{Z}$ viene dalla parola tedesca «Zahlen», numeri. Scriviamo $a - b$ per $a + (-b)$. I numeri naturali $0, 1, 2, \dots$ sono gli interi non negativi, quindi $\mathbb{N} \subseteq \mathbb{Z}$.

Queste cinque regole non sono proprie degli interi. Anche i numeri razionali e i numeri reali le soddisfano. Quindi le regole non possono dimostrare un fatto vero per gli interi ma falso per i razionali, come «non esiste un numero tra 0 e 1». Per quello servono le regole d'ordine, qui sotto. Prima vediamo che le cinque regole dimostrano già fatti che hai usato senza dimostrazione.

::: proposition prop:int-arith-rules (Prime conseguenze)
Per ogni intero $a$ e $b$:

1. $a \cdot 0 = 0$;
2. l'opposto è unico: se $a + x = 0$, allora $x = -a$;
3. $(-1) a = -a$ e $-(-a) = a$;
4. $(-a)(-b) = ab$.
:::

::: proof
1. Per la regola 4 e la regola 3, $a \cdot 0 = a (0 + 0) = a \cdot 0 + a \cdot 0$. Aggiungi $-(a \cdot 0)$ a entrambi i membri. Il membro di sinistra diventa 0 e il membro di destra diventa $a \cdot 0$, per le regole 2, 5 e 4. Quindi $0 = a \cdot 0$.
2. Supponiamo $a + x = 0$. Aggiungi $-a$ a entrambi i membri: $(-a) + (a + x) = (-a) + 0$. Per le regole 2, 1 e 5 il membro di sinistra è $((-a) + a) + x = 0 + x = x$, e il membro di destra è $-a$. Quindi $x = -a$.
3. Abbiamo $a + (-1)a = 1 \cdot a + (-1) a = (1 + (-1)) a = 0 \cdot a = 0$, per la regola 3 e il punto 1. Per il punto 2, $(-1)a = -a$. Inoltre $(-a) + a = 0$, quindi per il punto 2 con $-a$ al posto di $a$, l'intero $a$ è l'opposto di $-a$, cioè $-(-a) = a$.
4. Per il punto 3 e le regole 1 e 2, $(-a)(-b) = (-1)a(-1)b = (-1)(-1)ab$. Per il punto 3, $(-1)(-1) = -(-1) = 1$. Quindi $(-a)(-b) = ab$.
:::

::: lean prop:int-arith-rules
:::

Il punto 4 è la regola «meno per meno fa più», che confonde molti studenti. Qui non è una convenzione. Segue dalla proprietà distributiva: se $(-1)(-1)$ non fosse 1, allora $a(b + c) = ab + ac$ non varrebbe per qualche intero.

## Le regole d'ordine

Ora aggiungiamo ciò che distingue gli interi dai razionali. Diciamo che un intero $a$ è positivo quando $a \geq 1$ nell'ordine che conosci, e l'insieme degli interi positivi è $\{1, 2, 3, \dots\}$.

::: definition def:int-order (L'ordine degli interi)
Gli interi positivi sono i numeri naturali $1, 2, 3, \dots$. Soddisfano queste regole.

6. La somma e il prodotto di due interi positivi sono positivi.
7. Per ogni intero $a$ vale esattamente una di queste: $a$ è positivo, $a = 0$, oppure $-a$ è positivo.
8. Ogni insieme non vuoto di numeri naturali ha un elemento minimo (@thm:well-ordering).

Scriviamo $a < b$ quando $b - a$ è positivo, e $a \leq b$ quando $a < b$ oppure $a = b$.
:::

La regola 8 è il principio del buon ordinamento del Capitolo 7. I razionali soddisfano le regole 6 e 7, con i razionali positivi al posto degli interi positivi, ma non la regola 8: l'insieme dei razionali positivi non ha elemento minimo (@fig:least-element). Le regole da 1 a 8 insieme descrivono gli interi, e di loro non usiamo altri fatti. Il Capitolo 11 costruisce gli interi dai numeri naturali e dimostra le regole. Tutte le regole sulle disuguaglianze che conosci seguono dalle regole 6 e 7. Ecco quelle che ci servono, con due dimostrazioni.

::: proposition prop:int-order-rules (Regole delle disuguaglianze)
Per ogni intero $a$, $b$ e $c$:

1. se $a < b$ e $b < c$, allora $a < c$;
2. se $a < b$, allora $a + c < b + c$;
3. se $a < b$ e $c > 0$, allora $ac < bc$;
4. se $a < b$ e $c < 0$, allora $ac > bc$;
5. se $a \neq 0$, allora $a^2 > 0$; in particolare $1 = 1^2 > 0$.
:::

::: proof
Dimostriamo i punti 3 e 5. Gli altri si dimostrano allo stesso modo, e li chiede l'@exr:int-order-proofs.

3. I numeri $b - a$ e $c$ sono positivi, quindi per la regola 6 il loro prodotto $(b - a) c = bc - ac$ è positivo. Cioè $ac < bc$.
5. Per la regola 7, $a$ è positivo oppure $-a$ è positivo. Nel primo caso $a^2 = a \cdot a$ è positivo per la regola 6. Nel secondo caso $a^2 = (-a)(-a)$ per la @prop:int-arith-rules, ed è positivo per la regola 6.
:::

Il punto 4 è la regola che impone di cambiare verso alla disuguaglianza quando si moltiplica per un numero negativo: $2 < 3$, ma $(-1) \cdot 2 > (-1) \cdot 3$, cioè $-2 > -3$.

## Valore assoluto

Il valore assoluto di un intero $a$ è $\lvert a \rvert = a$ se $a \geq 0$ e $\lvert a \rvert = -a$ se $a < 0$. Quindi $\lvert 7 \rvert = 7$, $\lvert -7 \rvert = 7$ e $\lvert 0 \rvert = 0$. Il valore assoluto non è mai negativo, e $\lvert ab \rvert = \lvert a \rvert \lvert b \rvert$: verifica i quattro casi dei segni di $a$ e $b$. Per $a \neq 0$ abbiamo $\lvert a \rvert \geq 1$, perché $\lvert a \rvert$ è un intero positivo.

Il valore assoluto è la distanza da $a$ a 0 sulla retta dei numeri, e $\lvert a - b \rvert$ è la distanza da $a$ a $b$.

::: proposition prop:int-no-zero-divisors (Niente divisori di zero)
Siano $a$ e $b$ interi.

1. Se $ab = 0$, allora $a = 0$ oppure $b = 0$.
2. Se $ab = ac$ e $a \neq 0$, allora $b = c$.
:::

::: proof
1. Dimostriamo il contronominale. Supponiamo $a \neq 0$ e $b \neq 0$. Allora $\lvert a \rvert$ e $\lvert b \rvert$ sono positivi, quindi $\lvert ab \rvert = \lvert a \rvert \lvert b \rvert$ è positivo per la regola 6. Poiché $\lvert 0 \rvert = 0$ non è positivo, $ab \neq 0$.
2. Da $ab = ac$ si ottiene $a(b - c) = ab - ac = 0$. Poiché $a \neq 0$, il punto 1 dà $b - c = 0$, cioè $b = c$.
:::

Il punto 2 è la legge di cancellazione. È ciò che ti permette di risolvere $3x = 12$ «dividendo per 3», anche se gli interi non hanno in generale la divisione. Senza l'ipotesi $a \neq 0$ non vale: $0 \cdot 2 = 0 \cdot 5$, ma $2 \neq 5$.

::: example ex:int-between (Nessun intero tra 0 e 1)
Dimostriamo che non esiste un intero $n$ con $0 < n < 1$. Un tale $n$ sarebbe positivo, quindi un numero naturale con $n \geq 1$, il che contraddice $n < 1$. La dimostrazione usa il significato di «positivo» nella @def:int-order: gli interi positivi sono i numeri naturali da 1 in poi. Segue che per ogni intero $a$ non esiste alcun intero strettamente tra $a$ e $a + 1$: se $a < n < a + 1$, allora $0 < n - a < 1$.

Lo stesso enunciato è falso per i razionali. Il numero $\frac12$ sta tra 0 e 1. Quindi nessuna dimostrazione che usa solo le regole da 1 a 7 può dimostrarlo, perché le regole da 1 a 7 valgono anche per i razionali.
:::

::: pitfall pit:int-negative-factor
Un errore comune è moltiplicare una disuguaglianza per un numero di cui non si conosce il segno. Da $a < b$ non puoi concludere $ac < bc$ a meno che tu non sappia che $c > 0$. Per esempio, $1 < 2$ ma $1 \cdot (-3) > 2 \cdot (-3)$. In una dimostrazione, prima di moltiplicare entrambi i membri di una disuguaglianza per $c$, scrivi perché $c$ è positivo, oppure distingui i casi $c > 0$, $c = 0$ e $c < 0$.
:::

::: check chk:div-integers
1. Quale delle regole da 1 a 8 non vale per i numeri naturali? Quale non vale per i numeri razionali?
2. Usa le regole per dimostrare che $(a + b)^2 = a^2 + 2ab + b^2$ per ogni intero $a$ e $b$. Indica ogni regola che usi.
3. Dimostra che se $a \leq b$ e $c \leq d$, allora $a + c \leq b + d$.
:::
