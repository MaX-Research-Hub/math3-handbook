---
title: Pareggia le torri
source: content/S8-patterns-rules-and-data/08-the-mean/01-fsh-level.md
source_hash: "74d87c37"
translator: agent
reviewed_by: ""
---

Ben ha un modo per dividere le mele senza contarle tutte. Fa una torre di cubetti per ogni bambino, un cubetto per ogni mela. Poi sposta i cubetti dalle torri più alte a quelle più basse finché tutte le torri sono alte uguali. La @fig:fsh-level mostra i suoi spostamenti.

::: figure fig:fsh-level {fig=s8-fsh-level width=1}
(a) Torri di 7, 3, 6 e 4 cubetti. Ben sposta i 2 cubetti cerchiati dalla torre di Kim alla sua, e il cubetto cerchiato dalla torre di Mai a quella di Sam. I quadretti tratteggiati mostrano dove vanno. (b) Dopo gli spostamenti, tutte e quattro le torri sono alte 5 cubetti.
:::

La torre di Kim è di 2 cubetti troppo alta, e quella di Ben è di 2 cubetti troppo bassa. Quindi 2 cubetti passano da Kim a Ben. La torre di Mai è di 1 cubetto troppo alta, e quella di Sam è di 1 cubetto troppo bassa. Quindi 1 cubetto passa da Mai a Sam. Ora ogni torre è alta 5.

L'altezza delle torri dopo che le hai pareggiate si chiama **media** dei numeri. La media di 7, 3, 6 e 4 è 5. La media è la parte giusta: quello che tocca a ciascuno quando si divide il totale in parti uguali. Il suo nome completo è media aritmetica.

::: example ex:fsh-three (Tre torri)
Le torri sono di 2, 9 e 7 cubetti. La torre di 9 dà 3 cubetti alla torre di 2, e anche la torre di 7 le dà 1 cubetto. Ora le torri sono 6, 6 e 6. La media di 2, 9 e 7 è 6.
:::

::: pitfall pit:fsh-take-all (Spostamenti che non pareggiano)
Ben sposta 3 cubetti dalla torre di Kim, che ha 7, alla sua, che ha 3. Ora la sua torre è di 6 e quella di Kim è di 4. Le torri non sono ancora pari. Sposta solo quello che sta in più, e riempi solo dove manca. Puoi anche spostare un cubetto alla volta e guardare di nuovo.
:::

::: check chk:fsh-level
1. Pareggia le torri 5, 1 e 3. Qual è la loro media?
2. Pareggia le torri 8, 2, 5 e 5. Qual è la loro media?
3. Quattro torri sono tutte alte 6. Qual è la loro media?
:::
