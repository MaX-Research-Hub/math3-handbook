---
title: Numeri che salgono a salti uguali
source: content/S8-patterns-rules-and-data/01-what-comes-next/03-nxt-step-rule.md
source_hash: "6686a5cd"
translator: agent
reviewed_by: ""
---

Lan mette da parte delle monete. All'inizio ne ha 5. Ogni settimana aggiunge 3 monete. Dopo le settimane 1, 2, 3 e 4 ha 8, 11, 14 e 17 monete. La @fig:nxt-hops mostra questi numeri come salti su una linea dei numeri.

::: figure fig:nxt-hops {fig=s8-nxt-hops width=1}
Le monete di Lan: parte da 5 e salta di 3 ogni settimana, fino a 8, 11, 14 e 17. Tutti i salti sono uguali.
:::

L'elenco 5, 8, 11, 14, 17 ha un inizio e un salto. Parte da 5, e ogni numero è 3 in più del numero precedente. Quindi il salto è 3. «Parti da 5 e aggiungi 3 ogni volta» è una **regola del passo**. Una regola del passo dice il primo numero e come ottenere ogni numero dal numero precedente.

::: example ex:nxt-down (Un elenco che scende)
Ben ha 50 adesivi. Ogni giorno ne dà 4 a un amico. Giorno dopo giorno ne ha 46, 42, 38, 34. La regola del passo è «parti da 50 e togli 4 ogni volta».
:::

::: example ex:nxt-next (I numeri successivi)
La regola del passo è «parti da 2 e aggiungi 7 ogni volta». L'elenco è 2, 9, 16, 23, 30, 37. Per trovare ogni numero, aggiungi 7 al numero precedente.
:::

::: example ex:nxt-double (Salti che crescono)
La pianta di Kim ha 1 foglia. Ogni settimana il numero di foglie raddoppia: 1, 2, 4, 8, 16. La regola è «parti da 1 e raddoppia ogni volta». Questa è una regola, ma i salti non sono uguali: sono 1, 2, 4 e 8. In questo libro, una regola del passo aggiunge o toglie sempre lo stesso numero.
:::

Una regola del passo è facile da usare per il numero successivo. Ma per un numero più avanti nell'elenco devi usarla molte volte. Per la settimana 20 del risparmio di Lan devi aggiungere 3 venti volte. Nel Capitolo 3 trovi una regola più veloce.

::: pitfall pit:nxt-start (Dove comincia l'elenco)
Kim legge «parti da 5 e aggiungi 3 ogni volta». Scrive 8, 11, 14, 17 e dimentica il 5. L'inizio è il primo numero dell'elenco. Scrivilo prima, e poi aggiungi il salto.
:::

::: check chk:nxt-step
1. Scrivi i primi 6 numeri dell'elenco: parti da 4 e aggiungi 5 ogni volta.
2. Scrivi i primi 6 numeri dell'elenco: parti da 60 e togli 8 ogni volta.
3. Lan ha 5 monete e ne aggiunge 3 ogni settimana. Quante monete ha dopo 8 settimane?
:::
