---
title: "Variabili aleatorie e valore atteso"
source: content/S21-counting-and-probability/11-numbers-from-chance/index.md
source_hash: "163d0e88"
translator: agent
reviewed_by: ""
---

Una classe di 30 alunni fa un gioco. Ogni alunno scrive il proprio nome su una carta. L'insegnante mescola le 30 carte e ne distribuisce una a ciascun alunno. Quanti alunni ricevono la propria carta? La risposta cambia a ogni distribuzione. A volte non la riceve nessuno, a volte un alunno solo, e ogni tanto cinque alunni. Ma quanti alunni ricevono in media la propria carta? La risposta è esattamente 1, ed è 1 anche per una classe di 5 alunni o di 500.

::: figure fig:rvr-opening {fig=s21-rvr-opening width=0.85}
La probabilità che esattamente $k$ dei 30 alunni ricevano la propria carta, da $k = 0$ a 6. Le barre per $k = 0$ e $k = 1$ valgono tutte e due circa 0.368. La media del numero di alunni, pesata con queste probabilità, è esattamente 1.
:::

La @fig:rvr-opening mostra le probabilità per ogni numero di alunni. Per trovarle servono le dismutazioni del Capitolo 6 e una lunga somma. Per trovare la media basta un ragionamento breve, quello della @sec:rvr-linearity. Il numero di alunni che ricevono la propria carta è un numero che dipende dal caso. Un numero di questo tipo si chiama variabile aleatoria. Il suo valore atteso, che hai incontrato in S13 come vincita media di un gioco, indica dove si trovano in media i suoi valori. La sua deviazione standard indica quanto sono dispersi.

::: note {for=teachers}
La @sec:rvr-numbers definisce una variabile aleatoria come una regola che assegna un numero a ciascun esito di uno spazio campionario finito. Gli studenti pensano spesso che una variabile aleatoria sia un numero che cambia; insisti sul fatto che la regola è fissa e che è solo l'esito a essere casuale. La @sec:rvr-distribution raccoglie le probabilità $P(X = x)$ nella distribuzione di $X$. La @sec:rvr-expected richiama il valore atteso di S13 e lo calcola in due modi: sui valori e sugli esiti. La @sec:rvr-linearity dimostra che il valore atteso di una somma è la somma dei valori attesi, senza nessuna condizione, e usa le variabili indicatrici per trovare medie senza conoscere la distribuzione. La @sec:rvr-spread misura la dispersione con la varianza e la deviazione standard. Il Capitolo 12 usa tutte e cinque le sezioni per la distribuzione binomiale.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. descrivere una variabile aleatoria come una regola che assegna un numero a ciascun esito, e scrivere eventi come $X = 2$ o $X \ge 2$ come insiemi di esiti;
2. costruire la tabella della distribuzione di una variabile aleatoria e verificare che le sue probabilità abbiano somma 1;
3. trovare il valore atteso $E(X)$ dalla distribuzione o dagli esiti, e usare $E(aX + b) = aE(X) + b$;
4. usare la linearità del valore atteso e le variabili indicatrici per trovare una media senza conoscere la distribuzione;
5. trovare la varianza e la deviazione standard di una variabile aleatoria, e usarle per confrontare la dispersione di due variabili aleatorie.

## Che cosa ti serve

Da S13, Capitolo 10, ti serve il [[expected-value|valore atteso]] di un gioco. Dal Capitolo 7 ti servono lo [[sample-space-school|spazio campionario]], gli [[event-school|eventi]] e i modelli di probabilità della @sec:eql-model. Dal Capitolo 6 ti servono le [[derangement-school|dismutazioni]] per un esempio, e dal Capitolo 9 gli [[independent-events-school|eventi indipendenti]] per una regola nella @sec:rvr-spread.
