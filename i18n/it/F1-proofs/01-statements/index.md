---
title: Enunciati e connettivi
source: content/F1-proofs/01-statements/index.md
source_hash: "a52c4a0d"
translator: agent
reviewed_by: ""
---

Quattro carte sono su un tavolo, come nella @fig:stmt-cards. Ogni carta ha una lettera su un lato e un numero intero sull'altro. Qualcuno ti comunica una regola: se una carta ha una vocale su un lato, allora ha un numero pari sull'altro lato. Puoi girare alcune carte per verificare se la regola vale per queste quattro. Quali carte devi girare e quali puoi lasciare? Decidi prima di leggere il seguito e scrivi la tua risposta.

::: figure fig:stmt-cards {fig=f1-statements-opening width=0.9}
Le quattro carte dell'enigma. Ogni carta ha una lettera su un lato e un numero sull'altro. La regola da verificare è «se una carta ha una vocale su un lato, allora ha un numero pari sull'altro lato».
:::

Nel 1968 lo psicologo Peter Wason descrisse come le persone risolvono enigmi di questo tipo [@wason1968]. La maggior parte scelse la carta E, oppure le carte E e 4. In pochi scelsero la coppia giusta, che questo capitolo individua nella @sec:tautologies. L'enigma è difficile perché la parola «se» è difficile. Nel linguaggio quotidiano usiamo «se», «e», «o» e «non» in modo approssimativo, e chi ascolta indovina il resto. Una dimostrazione non può funzionare così. Ogni passo di una dimostrazione deve seguire dai passi precedenti, e chi legge deve poterlo verificare senza dover indovinare che cosa intendeva l'autore.

Quindi questo capitolo fissa il significato delle piccole parole. Un enunciato è una frase che è vera o falsa. Le parole «non», «e», «o», «se ... allora» e «se e solo se» costruiscono nuovi enunciati a partire da enunciati già dati, e la verità del nuovo enunciato dipende solo dalla verità delle parti. Una tavola che elenca tutti i casi, la tavola di verità, registra il comportamento di ogni parola. Con le tavole possiamo decidere quando due frasi dicono la stessa cosa, e quando un ragionamento è valido. Alla fine del capitolo vediamo come il programma Lean scrive un enunciato e verifica una sua dimostrazione.

## Obiettivi

Dopo questo capitolo saprai:

- decidere se una frase è un enunciato, e trovare il valore di verità di un enunciato costruito con connettivi;
- scrivere la tavola di verità di una formula che ha fino a quattro lettere;
- tradurre frasi dal linguaggio comune in formule e viceversa, e leggere correttamente «solo se», «a meno che» e «necessario»;
- dimostrare che due formule sono logicamente equivalenti, mediante una tavola di verità e mediante una catena di leggi;
- formare la negazione, il viceversa e il contronominale di un'implicazione, e dire quali di essi le sono equivalenti;
- decidere se un ragionamento è valido, e riconoscere le forme modus ponens e modus tollens;
- leggere una riga di Lean della forma `theorem nome : enunciato := dimostrazione`.

## Prerequisiti

Ti serve l'algebra della scuola: equazioni e disuguaglianze, e il significato di parole come pari, dispari e primo per i numeri interi. Nessun capitolo precedente è necessario. Gli esempi usano i numeri interi $\mathbb{Z}$, i numeri $\dots, -2, -1, 0, 1, 2, \dots$, e i numeri reali $\mathbb{R}$ della retta dei numeri della scuola.
