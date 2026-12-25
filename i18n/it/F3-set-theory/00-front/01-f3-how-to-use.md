---
title: Come usare questo libro
source: content/F3-set-theory/00-front/01-f3-how-to-use.md
source_hash: "e34abcd8"
translator: agent
reviewed_by: ""
---

In F1 hai usato gli insiemi come linguaggio della matematica: una funzione è un insieme di coppie, una relazione è un sottoinsieme di un prodotto e i numeri reali formano un insieme. F1 ha dato per scontati gli insiemi e ha incontrato i primi segni di difficoltà nel paradosso di Russell e nel teorema di Cantor, secondo cui nessun insieme è grande quanto il suo insieme delle parti. Questo libro fa degli insiemi stessi l'oggetto di studio. Parte da un breve elenco di assiomi, gli assiomi della teoria degli insiemi di Zermelo-Fraenkel con la scelta (ZFC), e costruisce dentro di essi tutti i numeri di F1. Poi misura l'infinito con due tipi di numeri. Gli ordinali contano i passi di un processo che prosegue oltre ogni numero naturale, e i cardinali misurano la grandezza di un insieme. Il libro si conclude con l'aritmetica dei cardinali infiniti: $\kappa \cdot \kappa = \kappa$ per ogni cardinale infinito $\kappa$, e il teorema di König, che mostra che il continuo $2^{\aleph_0}$ non è $\aleph_\omega$. La @fig:f3-chapter-graph mostra le quattro parti del libro e come dipendono l'una dall'altra.

::: figure fig:f3-chapter-graph {fig=f3-front-chapter-graph width=0.95}
Gli undici capitoli di questo libro in quattro parti, con titoli brevi. Ogni parte usa la Parte I, per cui la Parte I è disegnata come una striscia sotto le altre. Una freccia da una parte a un'altra dice che un capitolo della seconda parte usa un capitolo della prima. Ogni parte usa tutte le parti che la precedono.
:::

## Perché leggerlo

La teoria degli insiemi è il pavimento su cui poggia il resto della matematica. Un analista che prende un ideale massimale usa l'assioma della scelta. Lo fa anche un algebrista che prende una base di uno spazio vettoriale di dimensione infinita, e un topologo che prende un prodotto di infiniti spazi compatti. In ogni caso la dimostrazione usa la forma della scelta detta lemma di Zorn, che il Capitolo 7 dimostra. Quando una dimostrazione prosegue «e così via» oltre i numeri naturali, usa la ricorsione transfinita del Capitolo 4. Una libreria di matematica formale come Mathlib definisce ordinali e cardinali come in questo libro, e l'ultima sezione di ogni capitolo le mostra. I libri successivi su forcing, teoria dei modelli e fondamenti della matematica partono da qui.

Quando avrai finito il libro potrai:

- esporre gli assiomi di ZFC, dire perché ciascuno c'è, e costruire coppie, funzioni e i sistemi numerici $\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$ e $\mathbb{R}$ come insiemi;
- dimostrare che ogni insieme ben ordinato è isomorfo a un unico ordinale, e distinguere gli ordinali successori dagli ordinali limite;
- dimostrare enunciati per induzione transfinita, e definire funzioni per ricorsione transfinita;
- sommare, moltiplicare ed elevare a potenza gli ordinali, scrivere un ordinale minore di $\varepsilon_0$ in forma normale di Cantor e dimostrare il teorema di Goodstein;
- definire i cardinali come ordinali iniziali e dimostrare $\kappa \cdot \kappa = \kappa$ per ogni cardinale infinito $\kappa$;
- dimostrare che l'assioma della scelta, il teorema del buon ordinamento e il lemma di Zorn sono equivalenti, e usare il lemma di Zorn in algebra e in analisi;
- calcolare le cofinalità, distinguere i cardinali regolari da quelli singolari, dimostrare il teorema di König e dedurne $2^{\aleph_0} \ne \aleph_\omega$;
- lavorare con filtri e ultrafiltri su un insieme, e con gli club e stazionari, e dimostrare il lemma di Fodor;
- descrivere la gerarchia cumulativa $V_\alpha$ e il rango di un insieme, e dimostrare il principio di riflessione;
- leggere e scrivere in Lean, con i tipi `Set`, `Ordinal`, `Cardinal` e `ZFSet` di Mathlib, gli enunciati di questo libro.

## A chi è destinato questo libro

Il libro è per studenti del secondo anno universitario che hanno finito F1, *Dimostrazioni*. È anche per adulti che studiano da soli e vogliono sapere di che cosa sono fatti gli insiemi infiniti della matematica. F9, *Forcing*, e i libri successivi sulla teoria degli insiemi partono da qui, e molti altri libri ne citano il Capitolo 7 per il lemma di Zorn.

Ti serve tutto F1. Questo libro usa soprattutto sei dei suoi capitoli: il Capitolo 4 sugli insiemi, i Capitoli 5 e 6 su funzioni e relazioni, il Capitolo 7 su induzione e ricorsione, il Capitolo 10 sulla cardinalità e il Capitolo 11 sul sistema di Peano. Le sezioni su Lean usano il Capitolo 12. Molti lettori hanno inoltre letto F2, *Logica*, A2, *Algebra lineare avanzata*, e F4, *Matematica formale*. Questo libro non li richiede, ma indica i punti di contatto. Prima fai il test nella @sec:f3-are-you-ready. Ci vogliono circa 40 minuti. Ogni risposta indica la sezione di F1 che insegna quell'abilità, così una risposta sbagliata ti dice che cosa leggere prima di iniziare.

## Come è fatto un capitolo

Ogni capitolo ha le stesse parti.

1. Una figura, e un problema che il capitolo risolve.
2. Obiettivi: che cosa potrai fare dopo il capitolo.
3. Prerequisiti: i capitoli di questo libro e di F1 che il capitolo usa.
4. Le sezioni. Ogni sezione comincia con un piccolo esempio che puoi controllare a mano o con un programma: un insieme di tre elementi disegnato come un albero, un buon ordinamento di cinque punti, un ordinale minore di $\omega^2$. Poi dà definizioni, teoremi con dimostrazioni complete e altri esempi. Un riquadro con il titolo «Attenzione» segnala un errore facile da commettere.
5. Algoritmi. Alcune sezioni danno un algoritmo, con un programma nel linguaggio Go. I programmi stanno nella cartella `examples/F3` del sorgente del libro, con dei test che li controllano. Codificano gli insiemi ereditariamente finiti con i numeri naturali, controllano i buoni ordinamenti e calcolano con ordinali in forma normale di Cantor. Eseguono anche le successioni di Goodstein, elencano coppie con la funzione di accoppiamento del Capitolo 6 e provano filtri e club su casi piccoli.
6. «Verifica se hai capito» alla fine di ogni sezione: domande brevi, con le risposte alla fine del capitolo.
7. Una sezione su Lean alla fine del capitolo. Mostra come Mathlib enuncia i risultati del capitolo, e il testo spiega ogni riga. Puoi leggerla senza eseguire Lean e puoi saltarla senza perdere nulla per il resto del libro. Ogni elenco di codice è stato controllato con Lean 4 e Mathlib.
8. Note: la storia delle idee, dove conducono nella matematica successiva e altri libri.
9. Un riepilogo.
10. Esercizi su una scala di quattro gradini. Una stella (★) è un uso diretto di una sezione. Due stelle (★★) richiedono una scelta del metodo, o due sezioni insieme. Tre stelle (★★★) richiedono un'idea, e alcune hanno un suggerimento. Quattro stelle (★★★★) sono problemi più difficili, alcuni tratti da articoli di ricerca e da libri classici. Ogni esercizio ha una soluzione o un suggerimento alla fine del suo capitolo.

## Come leggere

Le dimostrazioni sono il contenuto principale di questo libro. Molte sono dimostrazioni per induzione transfinita, e molte costruiscono un oggetto a stadi, uno stadio per ogni ordinale. Leggi ogni dimostrazione con una matita in mano. Prima di leggerla, prova a trovare l'idea per qualche minuto da solo. Dopo averla letta, chiudi il libro e riscrivi la dimostrazione con parole tue.

Metti alla prova ogni definizione su casi piccoli. Gli insiemi finiti $0 = \emptyset$, $1 = \{0\}$, $2 = \{0, 1\}$ e i primi ordinali infiniti $\omega$, $\omega + 1$, $\omega \cdot 2$ e $\omega^2$ mostrano la maggior parte delle idee del libro. Disegnali come alberi o come file di punti, e controlla su di essi ogni nuovo teorema prima di leggerne la dimostrazione. I programmi in Go del libro controllano i casi più grandi.

Tieni distinte due domande: che cosa dimostrano gli assiomi, e che cosa è vero degli insiemi che immagini. Alcuni enunciati, come l'ipotesi del continuo, non si possono decidere a partire dagli assiomi di ZFC. Il libro dice dove compare un enunciato di questo genere, e F9, *Forcing*, dimostra che non si può decidere.

## Notazione

Gli insiemi si scrivono $a$, $b$, $x$, $y$, $A$ e $B$. Le classi, come la classe $\mathbf{V}$ di tutti gli insiemi e la classe $\mathbf{Ord}$ di tutti gli ordinali, si scrivono in grassetto. I simboli $\in$ e $=$ sono gli unici simboli del linguaggio della teoria degli insiemi. I simboli $\subseteq$, $\emptyset$, $\{x, y\}$, $\bigcup x$ e $\mathcal{P}(x)$ sono abbreviazioni, e il Capitolo 1 le definisce.

Gli ordinali sono $\alpha$, $\beta$, $\gamma$ e $\delta$, con $\lambda$ per un ordinale limite. L'ordinale infinito minimo è $\omega$, e il Capitolo 2 mostra che è l'insieme $\mathbb{N}$ di F1. Il successore di un ordinale $\alpha$ è $\alpha + 1 = \alpha \cup \{\alpha\}$. I cardinali sono $\kappa$, $\lambda$ e $\mu$, e il testo dice quando $\lambda$ è un cardinale e non un ordinale limite. Il cardinale successore di $\kappa$ è $\kappa^+$. $|A|$ è il cardinale di $A$, e i simboli $A \preceq B$ e $A \approx B$ di F1 conservano il loro significato. L'aritmetica degli ordinali e l'aritmetica dei cardinali usano gli stessi simboli. Dal Capitolo 6 in poi, ogni formula che contiene entrambi i tipi dice quale aritmetica usa, e le potenze degli ordinali si scrivono $\omega^\alpha$ e quelle dei cardinali $\kappa^\lambda$.

$\operatorname{cf} \alpha$ è la cofinalità di $\alpha$. Gli aleph $\aleph_\alpha$ sono i cardinali infiniti in ordine, e $\omega_\alpha$ è $\aleph_\alpha$ visto come ordinale. I numeri beth sono $\beth_\alpha$, e $\mathfrak{c} = 2^{\aleph_0}$ è il cardinale di $\mathbb{R}$. $V_\alpha$ è uno stadio della gerarchia cumulativa e $\operatorname{rank}(x)$ è il rango dell'insieme $x$. Mathlib scrive `#α` per il cardinale di un tipo, e `ℵ_ o`, `ω_ o`, `ℶ_ o` e `𝔠` per gli aleph, gli ordinali iniziali, i numeri beth e il continuo; le sezioni su Lean lo dicono. Un riferimento come «F1, Sezione 10.6» indica una sezione di F1.

## Le quattro parti

La Parte I, Capitoli 1 e 2, dà gli assiomi. Parte dai paradossi della teoria ingenua degli insiemi ed enuncia gli assiomi di ZFC uno alla volta, con gli insiemi che ciascuno di essi permette di costruire. Poi costruisce coppie ordinate, funzioni e numeri naturali come insiemi. La Parte II, Capitoli 3-5, studia gli ordinali: i buoni ordinamenti e i loro tipi d'ordine, l'induzione e la ricorsione transfinita, e l'aritmetica degli ordinali con la forma normale di Cantor e il teorema di Goodstein. La Parte III, Capitoli 6-8, studia i cardinali: gli aleph, l'equazione $\kappa \cdot \kappa = \kappa$, l'assioma della scelta con le sue forme equivalenti, la cofinalità e il teorema di König. La Parte IV, Capitoli 9-11, va oltre i cardinali. Studia i filtri, gli club e gli insiemi stazionari, poi la gerarchia cumulativa con il rango di un insieme e il principio di riflessione, e infine gli insiemi di Lean e Mathlib.

## Percorsi di lettura

Puoi leggere il libro in ordine. I percorsi qui sotto sono più brevi, e ciascuno porta a un gruppo di libri successivi.

- Il percorso essenziale, per un semestre: Capitoli 1-3, Sezioni 4.1-4.4 e 5.1-5.5, Capitoli 6 e 7, e Sezioni 8.1-8.4.
- Il percorso verso il traguardo, $\kappa \cdot \kappa = \kappa$ e il teorema di König. Sezioni 1.1-1.6 e 2.4-2.6, e Capitolo 3. Poi Sezioni 4.1-4.4, 6.1-6.4, 7.1-7.4 e 8.1-8.4.
- Il percorso per analisi e algebra, con l'assioma della scelta e il lemma di Zorn. Sezione 1.6, Sezioni 3.1-3.4 e 4.1-4.3, Capitolo 7, e Sezioni 9.1-9.3.
- Il percorso verso F9, *Forcing*: Capitoli 1-4, Sezioni 6.1-6.4, Capitolo 8, Sezioni 9.4-9.6 e Capitolo 10.
- Il percorso su Lean: Sezioni 1.8, 2.8, 3.8, 5.8, 6.8, 7.7 e 8.7, e Capitolo 11, dopo F1, Capitolo 12.
