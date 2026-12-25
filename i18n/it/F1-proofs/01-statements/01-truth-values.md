---
title: Enunciati e loro valori di verità
source: content/F1-proofs/01-statements/01-truth-values.md
source_hash: "6fad5513"
translator: agent
reviewed_by: ""
---

Ecco cinque frasi del tipo che riempiono un libro di matematica.

1. 7 è un numero primo.
2. $2 + 2 = 5$.
3. Il quadrato di ogni numero reale è almeno 0.
4. Ogni numero pari maggiore di 2 è la somma di due numeri primi.
5. C'è un numero primo tra 90 e 96.

Ciascuna fa un'affermazione, e ogni affermazione è o vera o falsa. La prima è vera: gli unici divisori di 7 tra i numeri interi positivi sono 1 e 7. La seconda è falsa. La terza è vera, perché $x^2 = x \cdot x$ è un prodotto di due numeri con lo stesso segno, oppure è 0. La quinta è falsa: 91 è $7 \cdot 13$, 93 è $3 \cdot 31$, 95 è $5 \cdot 19$, e 90, 92, 94 e 96 sono pari. La quarta è la congettura di Goldbach del 1742. I computer l'hanno verificata per ogni numero pari fino a $4 \cdot 10^{18}$ [@oliveiraesilva2014], ma nessuno ne ha una dimostrazione e nessuno sa se sia vera. È comunque un'affermazione o vera o falsa: solo che non sappiamo quale delle due.

::: definition def:statement (Enunciato)
Un **enunciato** è una frase che è o vera o falsa, e non entrambe le cose. Il **valore di verità** di un enunciato è V quando l'enunciato è vero e F quando è falso.
:::

::: lean def:statement
:::

Quindi ciascuna delle cinque frasi è un enunciato. I valori di verità delle frasi da 1 a 5 sono V, F, V, sconosciuto a tutti oggi, e F. Un enunciato falso è pur sempre un enunciato: «$2 + 2 = 5$» fa un'affermazione chiara, e l'affermazione è sbagliata.

::: example ex:stmt-not-statements (Frasi che non sono enunciati)
Nessuna di queste frasi è un enunciato.

1. «7 è un numero primo?» Una domanda non afferma nulla.
2. «Risolvi $x + 3 = 5$.» Un comando non afferma nulla.
3. «$x + 1 = 3$.» La verità dipende da $x$: la frase è vera quando $x = 2$ e falsa quando $x = 5$. Finché $x$ non ha un valore, la frase non ha valore di verità.
4. «1000 è un numero grande.» La parola «grande» non ha un significato esatto, quindi la frase non è né vera né falsa finché non lo fissiamo.
:::

La terza frase dell'esempio merita un nome. Una frase con una lettera, come $x$, che diventa un enunciato appena la lettera prende un valore, è una frase aperta. Il Capitolo 2 studia le frasi aperte, che chiama predicati, e le parole «per ogni» e «esiste» che le trasformano in enunciati. «Per ogni numero reale $x$, $x^2 \ge 0$» è un enunciato, ed è vero. «Esiste un numero reale $x$ con $x + 1 = 3$» è un enunciato anch'esso.

In questo capitolo lavoriamo con enunciati interi e non guardiamo dentro. Indichiamo gli enunciati con le lettere minuscole $p$, $q$, $r$, $s$, come in algebra indichiamo i numeri con $x$ e $y$. Per esempio, sia $p$ l'enunciato «7 è un numero primo» e $q$ l'enunciato «$2 + 2 = 5$». Allora $p$ ha valore di verità V e $q$ ha valore di verità F.

::: remark rem:stmt-liar (Una frase che non può essere un enunciato)
La frase «Questa frase è falsa» non può essere un enunciato. Se fosse vera, allora ciò che dice varrebbe, quindi sarebbe falsa. Se fosse falsa, allora ciò che dice non varrebbe, quindi sarebbe vera. Ogni scelta del valore di verità porta all'altra. Questo è il paradosso del bugiardo. La matematica lo evita non lasciando mai che un enunciato parli della propria verità.
:::

I significati esatti contano. «1 è un numero primo» è un enunciato falso, perché un primo è un numero intero maggiore di 1 i cui unici divisori positivi sono 1 ed esso stesso, e 1 non è maggiore di 1. Un lettore con un'altra definizione di numero primo darebbe alla frase un altro valore di verità. Perciò ogni dimostrazione parte da definizioni che l'autore e il lettore condividono, e il Capitolo 3 comincia da lì.

::: pitfall pit:stmt-unknown-is-not-open
Un enunciato il cui valore di verità nessuno conosce, come la congettura di Goldbach, non è una frase aperta. Non ha alcuna lettera in attesa di un valore. È vero o falso già oggi, e una dimostrazione o un controesempio ci direbbe quale delle due. Una frase aperta come $x + 1 = 3$ non ha nessun valore di verità finché $x$ non ne prende uno.
:::

::: check chk:stmt-statements
1. Quali di queste frasi sono enunciati? Indica il valore di verità di ogni enunciato. (a) $3 > 5$. (b) $x^2 = 4$. (c) Chiudi la porta. (d) Esiste un numero primo massimo. (e) $10$ è un multiplo di $4$ o di $5$.
2. Sia $x = 3$. La frase aperta $x^2 - 5x + 6 = 0$ è ora un enunciato vero o falso? E con $x = 4$?
3. Indica un enunciato sui numeri interi il cui valore di verità non conosci.
:::
