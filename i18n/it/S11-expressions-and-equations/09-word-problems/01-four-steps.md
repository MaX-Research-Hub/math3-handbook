---
title: Quattro passi per un problema
source: content/S11-expressions-and-equations/09-word-problems/01-four-steps.md
source_hash: "dae571ce"
translator: agent
reviewed_by: ""
---

Un club sportivo ordina magliette. Ogni maglietta costa 6 euro e la consegna costa 15 euro per l'intero ordine. Il conto è di 117 euro. Quante magliette ha ordinato il club? La @fig:wor-four-steps mostra i quattro passi che trasformano questa storia in una risposta.

::: figure fig:wor-four-steps {fig=s11-wor-four-steps width=0.95}
I quattro passi per le magliette: (a) nomina l'incognita, (b) scrivi l'equazione, (c) risolvi, (d) controlla la risposta e dilla a parole. La freccia tratteggiata mostra che la verifica torna alla storia, non all'equazione.
:::

## I quattro passi

Ecco i quattro passi per le magliette. Copri ogni passo, fallo per conto tuo e poi confronta.

::: example ex:wor-shirts (Le magliette di un club)
Passo 1. Dai un nome all'incognita, con la sua unità. Sia $n$ il numero di magliette. Allora $n$ è un numero intero, perché conta le magliette.

Passo 2. Scrivi l'equazione. Le magliette costano $6n$ euro e la consegna aggiunge 15 euro. Il conto è di 117 euro. Quindi l'equazione è $6n + 15 = 117$.

Passo 3. Risolvi l'equazione, come nel Capitolo 6.

$$
\begin{aligned} 6n + 15 &= 117 && \text{l'equazione} \\ 6n &= 102 && \text{togli } 15 \\ n &= 17 && \text{dividi per } 6 \end{aligned}
$$

Passo 4. Rispondi a parole e confronta con la storia. Il club ha ordinato 17 magliette. Verifica: 17 magliette costano $17 \cdot 6 = 102$ euro e con la consegna il conto è $102 + 15 = 117$ euro. È proprio il conto della storia.
:::

Nel Passo 2 abbiamo scritto il conto in due modi. Un modo è il conto calcolato, $6n + 15$. L'altro è il conto dato dalla storia, 117. L'equazione dice che i due modi danno lo stesso numero di euro. Un'equazione che fa questo per una storia ha un nome.

::: definition def:wor-model (Modello) {lean="none: a word of school language for an equation that stands for a story, not a statement"}
Un **modello** di una storia è un'equazione che rappresenta la storia. Ogni sua lettera è un numero della storia, con un'unità, e i due membri dicono la stessa quantità in due modi. Si dice anche **modello matematico**.
:::

Quindi $6n + 15 = 117$ è un modello della storia delle magliette. Il modello dimentica i colori delle magliette e il nome del club. Tiene i numeri che servono alla domanda. Quando risolviamo il modello, troviamo il numero $n$, e poi torniamo alla storia per dire che cosa significa quel numero.

::: example ex:wor-cinema (Biglietti per un gruppo)
Un biglietto del cinema costa 9 euro per un adulto e 6 euro per un bambino. Un gruppo di 2 adulti e alcuni bambini paga 54 euro. Quanti bambini ci sono nel gruppo?

Passo 1. Sia $c$ il numero di bambini.

Passo 2. Gli adulti pagano $2 \cdot 9 = 18$ euro e i bambini pagano $6c$ euro, quindi $18 + 6c = 54$.

Passo 3. Togli 18: $6c = 36$. Dividi per 6: $c = 6$.

Passo 4. Nel gruppo ci sono 6 bambini. Verifica: $18 + 6 \cdot 6 = 18 + 36 = 54$ euro.
:::

L'equazione $6 + 15n = 117$ non è un modello della storia delle magliette. È un'equazione, e ha la soluzione $n = 7.4$. Ma dice che ogni maglietta costa 15 euro e la consegna costa 6 euro. È una storia diversa. Prima di risolvere, rileggi la tua equazione come una storia e confrontala con il problema.

## Due errori comuni

::: pitfall pit:wor-name (Dai un nome all'incognita come numero)
Non scrivere «$x$ = Ana» né «$t$ = tempo». Ana è una persona, mentre una lettera rappresenta un numero. Scrivi «$x$ è la quota di Ana in euro» oppure «$t$ è il tempo in ore». L'unità di misura ti dice come leggere la risposta. Se $t$ è un tempo in ore, allora $t = 0.5$ significa mezz'ora. Se non hai indicato l'unità, non puoi sapere se è mezz'ora o mezzo minuto.
:::

A volte l'equazione ha una soluzione, ma il problema non la accetta. Per un viaggio di 230 persone si usano pullman da 50 posti ciascuno. Quanti pullman servono? Sia $b$ il numero di pullman. Se tutti i posti sono occupati, allora $50b = 230$ e $b = 4.6$. Ma 4.6 pullman non esistono. La @fig:wor-buses mostra la risposta.

::: figure fig:wor-buses {fig=s11-wor-buses width=0.8}
230 persone su pullman da 50 posti. Quattro pullman pieni trasportano 200 persone e le ultime 30 persone hanno bisogno di un quinto pullman. In quel pullman restano 20 posti vuoti.
:::

::: pitfall pit:wor-story (Una soluzione dell'equazione che non si adatta alla storia)
Una soluzione del modello non è sempre una risposta alla domanda. Se l'incognita conta pullman, persone o magliette, deve essere un numero intero. Se è una lunghezza o un'età, non può essere negativa. Per il viaggio, $b = 4.6$ ci dice che 4 pullman sono troppo pochi, quindi la risposta è 5 pullman. Un altro esempio: in un club con 3 iscritti le ragazze sono 5 in più dei ragazzi. Con $g$ ragazze il modello è $g + (g - 5) = 3$, quindi $g = 4$ e ci sono $-1$ ragazzi. Nessun club corrisponde a questa storia, quindi la storia non ha risposta.
:::

::: check chk:wor-four-steps
1. Una borsa costa 7 euro e una penna costa 2 euro. Compri una borsa e alcune penne per 19 euro. Dai un nome all'incognita, scrivi l'equazione, risolvi e rispondi a parole.
2. Quale equazione è un modello di «Penso a un numero, gli tolgo 4, moltiplico per 3 e ottengo 15»? (a) $3n - 4 = 15$; (b) $3(n - 4) = 15$. Trova il numero.
3. 100 alunni vanno in gita su barche che portano 8 alunni ciascuna. Di quante barche hanno bisogno?
:::
