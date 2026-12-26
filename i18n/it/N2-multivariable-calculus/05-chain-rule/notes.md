---
title: Note
source: content/N2-multivariable-calculus/05-chain-rule/notes.md
source_hash: "473287a2"
translator: agent
reviewed_by: ""
---

## Storia

Il manuale di calcolo differenziale di Eulero del 1755 tratta funzioni di due o più variabili e i loro differenziali [@euler1755]. Esso contiene il teorema sulle funzioni omogenee che noi chiamiamo identità di Eulero (@prop:euler-homogeneous). Eulero e i suoi successori usarono la regola della catena per le derivate parziali nella forma classica dell'@eq:chain-classical, con i differenziali e senza la nozione di applicazione lineare.

Carl Jacobi studiò nel 1841 il determinante delle derivate parziali di $n$ funzioni di $n$ variabili [@jacobi1841]. Jacobi lo chiamò determinante funzionale, ed è ora il determinante jacobiano. La regola dell'@eq:chain-det per le composizioni appartiene alla sua teoria.

La derivata come applicazione lineare arrivò più tardi, con il lavoro di Fréchet e altri all'inizio del XX secolo, e diede alla regola della catena la forma breve del @thm:chain-rule-rn. Jean Dieudonné costruì il suo corso di analisi sulla disuguaglianza del valor medio (@thm:mean-value-inequality) e non sul teorema di Lagrange. Solo la disuguaglianza vale per applicazioni a valori in $\mathbb{R}^m$ o in uno spazio di dimensione infinita [@dieudonne1960]. Jacques Hadamard chiese nel 1906 quando un'applicazione con matrice jacobiana invertibile in ogni punto è una biiezione [@hadamard1906]; l'@exr:chain-hadamard dà la sua risposta.

## Dove porta

Il Capitolo 6 applica due volte la regola della catena per ottenere derivate seconde lungo un segmento, e con esse la formula di Taylor in più variabili. Il Capitolo 8 usa la disuguaglianza del valor medio nella dimostrazione del teorema della funzione inversa, e la regola per la matrice jacobiana di un'applicazione inversa della @sec:chain-matrices. I determinanti delle applicazioni polare e sferica, $r$ e $\rho^2 \sin\varphi$, riappaiono nel Capitolo 11 come fattori nel cambio di variabili per gli integrali multipli. Le coordinate polari, cilindriche e sferiche costituiscono anche il contesto delle equazioni del calore e delle onde su dischi e palle nei volumi sulle equazioni differenziali.

## Altri libri

[@spivak1965, Capitolo 2] dimostra la regola della catena con la stessa stima del resto in poche righe. [@rudin1976, Capitolo 9] tratta la regola della catena e la disuguaglianza del valor medio per applicazioni tra spazi $\mathbb{R}^n$, con le norme operatore come qui. [@munkres1991, Capitolo 2] e [@hubbard2015, Capitolo 1] presentano molti esempi svolti della regola della catena con le matrici.
