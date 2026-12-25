---
title: Pianificare un'indagine
source: content/S13-data-and-chance/01-asking-questions/04-ask-plan.md
source_hash: "9a9d9309"
translator: agent
reviewed_by: ""
---

Mai torna dalla preside con il suo diagramma a barre. La preside lo legge e fa altre domande. «La tua classe ha 30 alunni. La classe B ne ha 20 e 10 di loro vengono a piedi. Nella tua vengono a piedi in 12. Quindi nella tua classe si va a piedi di più?» Mai capisce che la risposta dipende da che cosa significa «più». Per rispondere a domande così, le serve un piano prima di raccogliere i dati.

## Quattro passi

::: definition def:ask-survey (Indagine) {lean="none: the school name for collecting data by asking the same questions to the members of a group"}
Un'**indagine** raccoglie dati facendo le stesse domande a ogni membro di un gruppo, o ad alcuni membri. Le risposte sono i dati.
:::

Un'indagine è un modo per raccogliere dati. Possiamo anche misurare, come per le altezze degli alunni, oppure osservare e contare, come le auto che passano davanti alla scuola in dieci minuti. Ogni ricerca statistica segue i quattro passi della @fig:ask-steps.

::: figure fig:ask-steps {fig=s13-ask-steps width=0.75}
I quattro passi di un'indagine. La risposta a una domanda porta spesso a una nuova domanda, e si ricomincia.
:::

1. Fai una domanda statistica e indica il gruppo e il dato.
2. Raccogli i dati, con un'indagine, misurando o contando.
3. Rappresenta i dati, in una tabella e in un grafico.
4. Rispondi alla domanda a parole, con i numeri che sostengono la risposta.

Questo capitolo riguarda i primi due passi. Il Capitolo 2 rappresenta i dati con i grafici, e i Capitoli da 3 a 5 li descrivono con pochi numeri.

## Buone opzioni di risposta

In un'indagine spesso diamo noi le opzioni di risposta, così è facile contare. Le buone opzioni hanno due proprietà. Non si sovrappongono, quindi nessuna risposta rientra in due opzioni insieme. E coprono tutti i casi, quindi ogni risposta rientra in un'opzione. Allora ogni risposta sta in esattamente un'opzione e vale la @prop:ask-total: la somma delle frequenze è il numero di persone.

::: example ex:ask-options (Opzioni per i minuti per arrivare a scuola)
Sam chiede: «Quanti minuti ti servono per arrivare a scuola?», con le opzioni «meno di 10», «da 10 a 19», «da 20 a 29» e «30 o più». Ogni numero intero di minuti rientra in esattamente un'opzione. Le opzioni non si sovrappongono e l'ultima opzione raccoglie tutti i tempi lunghi.
:::

::: example ex:ask-bad-options (Un controesempio: opzioni che si sovrappongono)
Ben dà le opzioni «da 0 a 10 minuti», «da 10 a 20 minuti» e «da 20 a 30 minuti». Un alunno che impiega 10 minuti rientra in due opzioni, e un alunno che ne impiega 35 non rientra in nessuna. Quindi alcuni alunni segnano due caselle e altri nessuna, e il totale della tabella di Ben non è il numero degli alunni.
:::

Anche le parole di una domanda contano. «Non trovi che la giornata scolastica sia troppo lunga?» spinge le persone verso «sì». Una domanda imparziale non suggerisce la risposta: «La giornata scolastica è troppo lunga, troppo corta o giusta?». Una domanda deve anche avere un solo significato. «Ti alleni spesso?» significa cose diverse per persone diverse. «Quante ore ti sei allenato la settimana scorsa?» ha un solo significato.

## Confrontare gruppi di dimensioni diverse

Torniamo a Mai e alla preside. Nella @fig:ask-two-classes, i conteggi in (a) dicono che nella classe A vengono a piedi più alunni. Le percentuali in (b) dicono che una frazione più grande della classe B viene a piedi. Entrambi sono veri. I conteggi rispondono a «quanti», le percentuali rispondono a «che frazione». Quando due gruppi hanno dimensioni diverse, la domanda «dove è più comune andare a piedi?» richiede le frazioni.

::: figure fig:ask-two-classes {fig=s13-ask-two-classes width=0.95}
Due classi di dimensioni diverse. (a) I conteggi: 12 dei 30 alunni della classe A vengono a piedi, e 10 dei 20 alunni della classe B. (b) Le percentuali: il 40% della classe A e il 50% della classe B vengono a piedi.
:::

Per confrontare due frazioni, possiamo scriverle entrambe in percentuale, oppure usare una regola solo con numeri interi.

::: proposition prop:ask-compare (Confrontare due frazioni)
Supponiamo che $a$ membri su $m$ di un gruppo e $b$ membri su $n$ di un altro gruppo diano una certa risposta, con $m$ e $n$ maggiori di 0. Allora $\tfrac{a}{m} < \tfrac{b}{n}$ esattamente quando $a \times n < b \times m$.
:::

::: proof
Scriviamo le due frazioni con denominatore comune $m \times n$: $\tfrac{a}{m} = \tfrac{a \times n}{m \times n}$ e $\tfrac{b}{n} = \tfrac{b \times m}{m \times n}$. Due frazioni con lo stesso denominatore positivo si confrontano guardando i numeratori. Quindi $\tfrac{a}{m} < \tfrac{b}{n}$ esattamente quando $a \times n < b \times m$.
:::

Per le due classi, $a = 12$, $m = 30$, $b = 10$ e $n = 20$. Allora $a \times n = 240$ e $b \times m = 300$. Poiché $240 < 300$, la frazione della classe A che viene a piedi è minore.

::: example ex:ask-compare (Due club)
Nel club di scacchi 9 membri su 24 sono ragazze. Nel club di musica 13 membri su 32 sono ragazze. Quale club ha la frazione maggiore di ragazze?

Passo 1. Indica i numeri: $a = 9$, $m = 24$, $b = 13$, $n = 32$.

Passo 2. Moltiplica in croce: $a \times n = 9 \times 32 = 288$ e $b \times m = 13 \times 24 = 312$.

Passo 3. Poiché $288 < 312$, la @prop:ask-compare dà $\tfrac{9}{24} < \tfrac{13}{32}$. Il club di musica ha la frazione maggiore di ragazze.

Passo 4. Controlla con le percentuali: $\tfrac{9}{24} = 37.5\%$ e $\tfrac{13}{32}$ è circa il 40.6%.
:::

::: pitfall pit:ask-counts (Conteggi di gruppi di dimensioni diverse)
Kim legge: «La città A ha avuto 300 incidenti stradali l'anno scorso e la città B 150. Quindi le strade della città A sono più pericolose.» Ma la città A ha il quadruplo degli abitanti e delle automobili della città B. Con il quadruplo del traffico, strade come quelle di B avrebbero avuto circa 600 incidenti. Prima di confrontare i conteggi, chiedi: «Su quanti?».
:::

::: check chk:ask-plan
1. Indica i quattro passi di un'indagine.
2. Che cosa c'è di sbagliato nelle opzioni «1 o 2 animali», «2 o 3 animali» e «più di 3 animali»? Scrivi opzioni migliori.
3. Riscrivi la domanda «Non trovi che il cibo della mensa sia cattivo?» come domanda imparziale.
4. Nella classe C, 7 alunni su 25 portano gli occhiali. Nella classe D, 8 alunni su 30 portano gli occhiali. Quale classe ha la frazione maggiore di alunni con gli occhiali?
:::
