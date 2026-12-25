---
title: Partecipare a un progetto
source: content/F4-formal-mathematics/10-large-projects/06-blue-contribute.md
source_hash: "1270f7f8"
translator: agent
reviewed_by: ""
---

I progetti di questo capitolo hanno richiesto il lavoro di persone che si avvicinavano per la prima volta a Lean. Un blueprint rende questo possibile: suddivide il lavoro in nodi che un principiante può affrontare uno alla volta. Questa sezione mostra il percorso di un nodo, da quando lo prendi a quando viene integrato. La @fig:blue-contribute mostra il percorso.

## Da un nodo alla sua integrazione

Leggi prima il blueprint, non il codice Lean. Trova un nodo che sia pronto e su cui nessuno stia lavorando. Leggi il suo enunciato, i nodi che utilizza e la sua dimostrazione su carta. Se non capisci la dimostrazione su carta, non la capirai in Lean, quindi scegli un altro nodo o chiedi.

Poi prenota il nodo. Ogni progetto indica dove: sul suo flusso Zulip, in una *issue* del suo repository, o in una lista di attività. Una prenotazione dice agli altri che stai lavorando sul nodo, così che due persone non facciano lo stesso lavoro. Molti progetti annullano una prenotazione dopo alcune settimane senza notizie.

::: figure fig:blue-contribute {fig=f4-blue-contribute width=1.0}
Il percorso di un nodo dalla prenotazione all'integrazione. I passaggi in blu sono i tuoi. I passaggi in grigio sono eseguiti da altri: i manutentori del progetto e i suoi controlli automatici. Una freccia che torna indietro dalla revisione significa che modifichi il codice ed esegui di nuovo il push.
:::

Ora lavora su un ramo della tua copia del repository:

1. Esegui il fork del repository, clona il tuo fork e crea un ramo per il nodo.
2. Ottieni Mathlib già compilata con `lake exe cache get`, come nel Capitolo 1, così non devi compilare Mathlib tu.
3. Trova l'enunciato del nodo. Nella maggior parte dei progetti è già in Lean, con `sorry` come dimostrazione. Se non lo è, scrivi prima l'enunciato.
4. Sostituisci il `sorry` con una dimostrazione. Usa i nomi che il blueprint assegna ai nodi che utilizzi.
5. Esegui `lake build`. Non deve produrre errori né avvisi che una dichiarazione usi `sorry` nel tuo nodo. Controlla il tuo nodo con `#print axioms`, come nella @def:ide-sorry: `sorryAx` non deve comparire nella lista.
6. Esegui il push del ramo e apri una pull request. Indica quale nodo dimostra.

Il progetto esegue quindi i suoi controlli sulla tua pull request e un manutentore la legge. La revisione spesso richiede modifiche: un nome migliore, una dimostrazione più breve, o un lemma che dovrebbe stare in Mathlib. Apporta le modifiche ed esegui di nuovo il push. Quando la pull request viene integrata, il blueprint riceve il segno `\leanok` nella dimostrazione del tuo nodo. Alcuni progetti aggiungono il segno manualmente, altri lo fanno automaticamente.

## Come lavorare con gli altri

Un progetto di molte persone funziona solo se ognuno rende più facile il lavoro degli altri. Alcune regole aiutano.

- Affronta un nodo alla volta. Prenota il successivo quando il primo è stato integrato.
- Se ti fermi, dillo e annulla la tua prenotazione. Esegui il push del lavoro che hai fatto, perché una parte di una dimostrazione può essere utile alla persona successiva.
- Non modificare un enunciato usato da altri senza chiedere prima. Un enunciato modificato può rompere le dimostrazioni di tutti i nodi che lo usano.
- Mantieni ogni pull request piccola. Un nodo, o qualche piccolo lemma per un nodo, è facile da revisionare. Una pull request grande attende a lungo.
- Segui i nomi e lo stile di Mathlib. La maggior parte dei progetti vuole che i suoi lemmi alla fine entrino in Mathlib.
- Se un passaggio della dimostrazione su carta è errato o troppo grande, dillo sul flusso Zulip. Il blueprint viene modificato. Nel progetto PFR, il lavoro in Lean ha scoperto così un errore di segno nell'articolo.

Anche Mathlib funziona nello stesso modo, senza un blueprint. I suoi manutentori revisionano ogni pull request e le sue regole per nomi e stile sono documentate. Un primo contributo a un progetto è un buon modo per imparare queste regole prima di contribuire a Mathlib.

::: check chk:blue-contribute
1. Perché dovresti leggere il blueprint prima del codice Lean?
2. Il tuo nodo compila senza errori, ma `lake build` segnala che usa `sorry`. Che cosa controlli dopo?
3. Perché è meglio aprire due pull request piccole che una grande?
:::
