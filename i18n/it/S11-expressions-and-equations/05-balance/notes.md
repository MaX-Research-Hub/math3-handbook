---
title: Note
source: content/S11-expressions-and-equations/05-balance/notes.md
source_hash: "fec7d146"
translator: agent
reviewed_by: ""
---

## Storia

Per molto tempo le equazioni si scrivevano a parole. La parola «algebra» deriva da un libro di Muhammad ibn Musa al-Khwārizmī, che lavorò a Baghdad alla Casa della Sapienza all'inizio del IX secolo. Il suo libro sulla risoluzione delle equazioni ha per titolo *Hisab al-jabr w'al-muqabala*, e la parola al-jabr in questo titolo ci dà la parola algebra [@oconnor1999a]. Al-jabr significa «completamento»: elimina un termine sottratto da un'equazione. Al-muqabala elimina termini dello stesso tipo che compaiono su entrambi i membri [@oconnor1999a]. Nel linguaggio di questo capitolo sono tutti e due passi che conservano l'insieme delle soluzioni. Da $2x - 3 = x + 5$, al-jabr aggiunge $3$ a entrambi i membri e dà $2x = x + 8$. Poi al-muqabala toglie $x$ da entrambi i membri e dà $x = 8$.

Il medico e matematico gallese Robert Recorde introdusse il segno «$=$» nel suo libro *The Whetstone of Witte* del 1557 [@oconnor2002]. Scelse due linee parallele della stessa lunghezza «bicause noe 2 thynges can be moare equalle», cioè perché non ci sono due cose più uguali di così [@oconnor2002].

::: note {for=history}
Lo sapevi? Recorde scrisse tutti i suoi libri in inglese, non in latino o in greco, così che più lettori potessero usarli. Con essi portò l'algebra in Inghilterra. *The Whetstone of Witte* è il suo libro sull'algebra [@oconnor2002].
:::

Il segno «$=$» non fu subito popolare. Alcuni autori usarono il segno $\|$, e molti usarono le lettere ae, dal latino aequalis, fino al 1700 circa [@oconnor2002]. Cajori ricostruisce la storia del segno di uguaglianza e dei suoi rivali [@cajori1928, Volume 1].

## Dove porta questo capitolo

Nel Capitolo 6 risolvi equazioni con uno o due passi, e nel Capitolo 7 equazioni con l'incognita in entrambi i membri, come nel rompicapo della venditrice al mercato. Il Capitolo 8 aggiunge frazioni e parentesi. In ogni capitolo i passi sono le due mosse del @thm:bal-moves, così ogni risoluzione è una catena di equazioni equivalenti. Il Capitolo 10 pone la stessa domanda per le disequazioni, dove la moltiplicazione per un numero negativo richiede attenzione. Il Capitolo 12 torna ai tre tipi di insieme delle soluzioni: un numero, nessun numero e tutti i numeri.

Nella libreria Lean Mathlib, le due parti del teorema hanno dei nomi. Il fatto che $b + a = c + a$ valga esattamente quando $b = c$ si chiama `add_left_inj`. Il fatto che $a \cdot c = b \cdot c$ valga esattamente quando $a = b$, per $c \ne 0$, si chiama `mul_left_inj'` [@mathlib2026].

## Altri libri

Wu [@wu2020] scrive per insegnanti. Definisce un'equazione come una domanda su quali numeri rendono vera una frase, e spiega perché ogni passo di una risoluzione è lecito. Gelfand e Shen [@gelfand1993] insegnano l'algebra con molti problemi brevi, e i loro problemi sulle equazioni sono un buon passo successivo dopo questo capitolo.
