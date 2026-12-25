---
title: Trova la regola
source: content/S8-patterns-rules-and-data/04-input-rule-output/03-iro-find-rule.md
source_hash: "97673855"
translator: agent
reviewed_by: ""
---

Ora torna alla macchina di Ben. Lan ha tre coppie: 3 dà 7, 10 dà 21 e 4 dà 9. Prova a indovinare una regola e la verifica su ogni coppia.

::: example ex:iro-guess (Indovina e verifica)
La prima ipotesi di Lan è «$+ 4$», perché $3 + 4 = 7$. Verificala sulla coppia successiva: $10 + 4 = 14$, ma l'uscita è 21. Quindi «$+ 4$» è sbagliata. La sua seconda ipotesi è «$\times 2$, poi $+ 1$». Verifica: $3 \times 2 + 1 = 7$, $10 \times 2 + 1 = 21$ e $4 \times 2 + 1 = 9$. Funziona per tutte e tre le coppie.
:::

Una sola coppia va bene per molte regole. Per 3 e 7, le regole «$+ 4$», «$\times 2$, poi $+ 1$» e «$\times 3$, poi $- 2$» vanno tutte bene. Quindi verifica sempre una regola su ogni coppia della tabella.

C'è un modo più veloce quando le entrate sono 1, 2, 3, 4 e così via. Guarda di quanto aumenta l'uscita ogni volta. La @fig:iro-find mostra una tabella le cui uscite aumentano di 4.

::: figure fig:iro-find {fig=s8-iro-find width=1}
Quando l'entrata aumenta di 1, l'uscita aumenta di 4. Quindi la macchina moltiplica per 4. Poi $1 \times 4 = 4$, e l'uscita 5 è 1 in più: la regola è «$\times 4$, poi $+ 1$».
:::

::: proposition prop:iro-goes-up (L'uscita aumenta del numero che moltiplica)
Prendi la macchina «$\times d$, poi $+ c$». Quando l'entrata aumenta di 1, l'uscita aumenta di $d$.
:::

::: proof (Perché funziona)
Quando l'entrata aumenta di 1, il primo passo dà un $d$ in più: per esempio $5 \times d$ al posto di $4 \times d$. Il secondo passo aggiunge lo stesso $c$ in tutti e due i casi. Quindi l'uscita è $d$ in più.
:::

Quindi quando le uscite aumentano di 4 ogni volta, moltiplica prima per 4. Poi confronta: $1 \times 4 = 4$, e l'uscita per 1 è 5, quindi aggiungi 1. La regola è «$\times 4$, poi $+ 1$», oppure $4n + 1$.

::: example ex:iro-find-two (Trova una regola)
Una tabella ha entrate 1, 2, 3, 4 e uscite 8, 11, 14, 17. Le uscite aumentano di 3, quindi moltiplica per 3. Poi $1 \times 3 = 3$, e l'uscita è 8, quindi aggiungi 5. La regola è «$\times 3$, poi $+ 5$». Verifica con l'entrata 4: $12 + 5 = 17$. Funziona.
:::

::: example ex:iro-find-gaps (Entrate con salti)
Una tabella ha entrate 2, 4, 6 e uscite 7, 13, 19. Le entrate aumentano di 2, e le uscite aumentano di 6. Quindi un'entrata in più dà 3 uscite in più: moltiplica per 3. Poi $2 \times 3 = 6$, e l'uscita è 7, quindi aggiungi 1. La regola è «$\times 3$, poi $+ 1$».
:::

::: pitfall pit:iro-one-pair (Una regola che va bene per una sola coppia)
Per la tabella della @fig:iro-find, Ben dice: «1 dà 5, quindi la regola è $+ 4$». Verificala con l'entrata 2: $2 + 4 = 6$, ma l'uscita è 9. Una regola deve andare bene per ogni coppia.
:::

::: check chk:iro-find-rule
1. Trova la regola: entrate 1, 2, 3, 4 e uscite 6, 11, 16, 21.
2. Trova la regola: entrate 1, 2, 3, 4 e uscite 1, 3, 5, 7.
3. Trova due regole diverse che trasformano 2 in 10. Poi trova una seconda coppia che vada bene per una sola delle due.
:::
