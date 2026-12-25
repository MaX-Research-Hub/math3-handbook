---
title: Domande con molte risposte
source: content/S13-data-and-chance/01-asking-questions/01-ask-questions.md
source_hash: "4b435049"
translator: agent
reviewed_by: ""
---

Leo fa due domande a ciascuno dei 20 alunni della sua classe. La prima domanda è «Quanti giorni ci sono in una settimana?». La seconda è «Quanti minuti hai letto ieri?». La @fig:ask-vary mostra le risposte. Tutti gli alunni danno la stessa risposta alla prima domanda, così Leo non impara nulla di nuovo dalle altre 19 risposte. Le risposte alla seconda domanda sono sparse lungo tutta la scala, da 0 a 90 minuti. Per descriverle, a Leo non basta un numero.

::: figure fig:ask-vary {fig=s13-ask-vary width=1}
Le risposte degli stessi 20 alunni a due domande, un punto per ogni alunno. (a) «Quanti giorni ci sono in una settimana?» Ogni risposta è 7. (b) «Quanti minuti hai letto ieri?» Le risposte vanno da 0 a 90.
:::

## Domande statistiche

Le risposte alla seconda domanda di Leo variano: cambiano da un alunno all'altro. Le domande di questo tipo sono l'oggetto della prima metà di questo libro.

::: definition def:ask-statistical (Domanda statistica) {lean="none: the school name for a question that is answered by collecting many answers that are expected to differ"}
Una **domanda statistica** è una domanda a cui si risponde raccogliendo molte risposte, chiamate dati, e in cui ci si aspetta che le risposte siano diverse tra loro. Ogni risposta è un dato.
:::

«Quanto sono alti gli alunni della mia classe?» è una domanda statistica. Le altezze variano e rispondiamo alla domanda con le altezze di tutti gli alunni. «Quanto è alta Mai?» non è una domanda statistica. Ha una sola risposta, e basta una misura per trovarla.

Una domanda statistica riguarda un gruppo: gli alunni di una classe, gli alberi di un parco o i giorni di un mese. La sua risposta è una descrizione del gruppo, non un solo numero. Per i minuti di lettura, Leo può dire: «La maggior parte degli alunni ha letto tra 10 e 30 minuti. Due alunni non hanno letto affatto e un alunno ha letto per un'ora e mezza». Nei Capitoli 3 e 4 impariamo a dirlo con pochi numeri.

::: example ex:ask-sort (Classificare le domande)
Quali di queste domande sono domande statistiche?

1. Quanti animali domestici hanno le famiglie della mia strada?
2. Quante zampe ha un ragno?
3. Quanto durano le batterie di questa marca?
4. A che ora parte lo scuolabus la mattina?

Le domande 1 e 3 sono domande statistiche. Le famiglie hanno un numero diverso di animali domestici e due batterie della stessa marca non durano lo stesso tempo. La domanda 2 ha una sola risposta, 8. Anche la domanda 4 ha una sola risposta: l'ora indicata nell'orario.
:::

::: example ex:ask-one-answer (Un controesempio: una persona, molti momenti)
«Quante ore ha dormito Leo la notte scorsa?» ha una sola risposta, quindi non è una domanda statistica. Ma «Quante ore dorme Leo ogni notte?» lo è. Leo non dorme ogni notte lo stesso tempo, quindi rispondiamo con i dati di molte notti. Una domanda statistica può riguardare una sola persona, quando riguarda molti momenti diversi.
:::

## Rendere statistica una domanda

Spesso la domanda a cui vogliamo rispondere è troppo vaga. In «Agli alunni della mia scuola piace lo sport?» non è chiaro quale sia il dato. «Piacere» significa «praticarlo una volta a settimana» o «guardarlo in televisione»? Trasformiamo una domanda così in una domanda statistica, che indica il gruppo e il dato di ogni membro del gruppo.

::: example ex:ask-make (Una domanda sul sonno)
Kim vuole sapere: «Gli alunni della mia scuola dormono abbastanza?». Trasforma la sua domanda in una domanda statistica.

Passo 1. Indica il gruppo: gli alunni della scuola di Kim.

Passo 2. Indica il dato di ogni membro: il numero di ore che l'alunno ha dormito la notte scorsa, arrotondato alla mezz'ora più vicina.

Passo 3. Scrivi la domanda: «Quante ore hanno dormito gli alunni della mia scuola la notte scorsa?».

Passo 4. Controlla che le risposte siano diverse tra loro. Sì: alcuni alunni vanno a letto presto e altri tardi. Quindi questa è una domanda statistica. La sua risposta può dire a Kim quanti alunni hanno dormito meno di 9 ore.
:::

Una buona domanda statistica dice anche quando e come misuriamo. «La notte scorsa» è meglio di «di solito», perché un alunno se la ricorda. «Arrotondato alla mezz'ora più vicina» dice a ogni alunno quanto dev'essere precisa la risposta.

::: pitfall pit:ask-one (Una domanda con una sola risposta)
Ben vuole raccogliere dati sulla sua classe. Chiede a ogni alunno: «Quanti alunni ci sono nella nostra classe?». Tutti gli alunni dicono 28, tranne uno, che dimentica di contare sé stesso e dice 27. Ben ha 28 risposte, ma la domanda ha una sola risposta corretta, che Ben potrebbe trovare contando da solo. Una domanda statistica prevede risposte diverse, tutte corrette.
:::

::: check chk:ask-questions
1. «Quanti anni ha l'albero più antico del parco?» è una domanda statistica? E «Quanti anni hanno gli alberi del parco?»?
2. Leo chiede: «Qual è la capitale della Francia?». Perché non è una domanda statistica?
3. Trasforma «Le banane sono costose?» in una domanda statistica sui negozi della tua città.
4. Scrivi una domanda statistica su una sola persona.
:::
