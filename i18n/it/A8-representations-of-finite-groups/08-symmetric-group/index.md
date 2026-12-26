---
title: Rappresentazioni del gruppo simmetrico
source: content/A8-representations-of-finite-groups/08-symmetric-group/index.md
source_hash: "e7e9367c"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 abbiamo trovato i cinque caratteri irriducibili di $S_4$ e li abbiamo chiamati $1$, $\operatorname{sgn}$, $\chi_2$, $\chi_3$ e $\chi_3'$ (@sec:ctab-opening). Questi nomi registrano soltanto l'ordine in cui abbiamo trovato i caratteri. Il gruppo $S_{10}$ ha $42$ caratteri irriducibili, e nomi di questo genere non aiutano in quel caso. Esiste una regola che assegna un nome a ogni carattere irriducibile di $S_n$, e un modo per calcolarlo a partire dal nome? Le classi di $S_n$ corrispondono alle partizioni di $n$, quindi il numero dei caratteri irriducibili è il numero delle partizioni. La @fig:symr-opening mostra le cinque partizioni di $4$ come file di caselle, ciascuna con la sua classe di $S_4$. Questo capitolo associa un carattere irriducibile a ogni partizione.

::: figure fig:symr-opening {fig=a8-symr-opening width=0.95}
Le cinque partizioni di $4$ come diagrammi di Young, ognuna sopra una permutazione di quel tipo di ciclo e con la dimensione della sua classe in $S_4$. Il diagramma $(4)$ corrisponde ai $4$-cicli, e il diagramma $(1, 1, 1, 1)$ corrisponde all'identità. Il capitolo associa a ogni diagramma un carattere irriducibile di $S_4$.
:::

Lo strumento è un modulo di permutazione $M^\lambda$ per ogni partizione $\lambda$. Il gruppo $S_n$ agisce sui modi di dividere $\{1, \dots, n\}$ in righe di dimensioni $\lambda_1, \lambda_2, \dots$, e $M^\lambda$ è la rappresentazione di permutazione di questa azione. Il suo carattere $\xi^\lambda$ è facile da calcolare, ma non è irriducibile. La formula di Mackey del Capitolo 6 mostra che $\xi^\lambda$ e $\varepsilon\xi^{\lambda'}$ hanno esattamente un carattere irriducibile in comune, dove $\varepsilon$ è il segno e $\lambda'$ è la partizione coniugata. Lo chiamiamo $\chi^\lambda$. Un ordine parziale sulle partizioni, l'ordine di dominanza, controlla le altre componenti di $\xi^\lambda$. Così il processo di Gram-Schmidt trasforma gli $\xi^\lambda$ nella tabella di $S_n$. L'ultima sezione restringe i $\chi^\lambda$ ad $A_n$. Il Capitolo 9 costruisce un modulo per ogni $\chi^\lambda$ e ne calcola il grado. Un pacchetto Go elenca le classi, calcola gli $\xi^\lambda$ e trova le tabelle di $S_5$ e $S_6$.

## Obiettivi

Dopo questo capitolo saprai:

- contare le classi di $S_n$ e calcolare l'ordine $z_\lambda$ di un centralizzatore;
- disegnare diagrammi di Young, trovare partizioni coniugate e confrontare partizioni nell'ordine di dominanza;
- costruire il modulo di permutazione di Young $M^\lambda$ e calcolare il suo carattere contando i tabloidi fissati;
- dimostrare che $\xi^\lambda$ e $\varepsilon\xi^{\lambda'}$ hanno in comune esattamente un carattere irriducibile $\chi^\lambda$, e che questi sono tutti i caratteri irriducibili di $S_n$;
- calcolare la tabella di $S_n$ per piccoli $n$ mediante il processo di Gram-Schmidt;
- restringere i caratteri irriducibili di $S_n$ ad $A_n$.

## Prerequisiti

Da A3 servono il tipo di ciclo di una permutazione (@def:alt-cycle-type), il coniugio in $S_n$ (@thm:alt-conjugacy), le dimensioni delle classi (@prop:alt-class-size) e le classi che si spezzano in $A_n$ (@prop:alt-class-split). Dal Capitolo 1 serve la rappresentazione segno (@prop:rgal-sign-standard). Dal Capitolo 3 servono il prodotto scalare dei caratteri (@def:chor-inner-product), le relazioni di ortogonalità (@thm:chor-orthogonality), il criterio $\langle \chi, \chi \rangle = 1$ (@thm:chor-irreducibility) e il conteggio dei caratteri irriducibili (@cor:chor-sum-squares). Dal Capitolo 5 servono i caratteri indotti (@thm:indr-induced-character), la reciprocità di Frobenius (@thm:indr-frobenius-reciprocity), l'induzione del carattere banale (@prop:indr-induced-perm), la formula del prodotto (@prop:indr-push-pull) e le azioni doppiamente transitive (@thm:indr-doubly-transitive). Dal Capitolo 6 servono le classi laterali doppie (@def:mck-double-coset), i numeri di intrecciamento (@cor:mck-intertwining) e la restrizione a un sottogruppo di indice $2$ (@cor:mck-index-two). Da D1 servono le partizioni di un intero e le partizioni coniugate.
