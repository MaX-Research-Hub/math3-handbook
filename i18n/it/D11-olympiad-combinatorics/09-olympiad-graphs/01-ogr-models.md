---
title: "Costruire il modello: un grafo"
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/01-ogr-models.md
source_hash: "ce36d944"
translator: agent
reviewed_by: ""
---

Un problema olimpico sui grafi raramente dice «grafo». Parla di persone che si conoscono, città con voli, giocatori che si incontrano o commissioni che condividono membri. Il primo passo è una scelta: quali oggetti sono i vertici e quale relazione dà gli archi. Una buona scelta trasforma il problema in una domanda sui gradi, sui cammini o sui cicli, e D1 ha gli strumenti per questi. Una scelta sbagliata nasconde la struttura. Questa sezione mostra questo passo su quattro problemi.

## Vertici, archi e gradi

Un [[simple-graph|grafo]] ha un insieme di vertici e un insieme di archi, e ogni arco unisce due vertici distinti. Il [[vertex-degree|grado]] $\deg(v)$ di un vertice $v$ è il numero di archi in $v$. Il lemma delle strette di mano (@thm:handshake) conta in due modi le coppie formate da un vertice e da un arco che vi arriva:
$$ \sum_{v} \deg(v) = 2e , $$ {#eq:ogr-handshake}
dove $e$ è il numero di archi. Quindi la somma dei gradi è pari, e il numero di vertici di grado dispari è pari (@thm:odd-degree-even). Questa parità è spesso tutta la soluzione.

::: example ex:ogr-nine-people (Nove persone, tre amici ciascuna)
A una festa di nove persone, ognuna può conoscere esattamente tre delle altre? Prendi le persone come vertici e unisci due persone che si conoscono. Ogni grado sarebbe 3, e la somma dei gradi sarebbe $9 \cdot 3 = 27$. Questa somma è dispari, quindi l'@eq:ogr-handshake lo esclude. Invece ognuna delle nove può conoscerne esattamente quattro: falle sedere attorno a un tavolo rotondo, e ciascuna conosca le due persone più vicine da ogni parte.
:::

I vertici non devono per forza essere le persone. A volte le persone sono gli archi.

::: example ex:ogr-committees (Commissioni che condividono un membro)
Un club ha cinque commissioni. Due commissioni qualsiasi hanno esattamente un membro in comune, e ogni membro appartiene a esattamente due commissioni. Quanti membri ha il club? Prendi le commissioni come vertici e disegna un arco per ogni membro, tra le due commissioni di quel membro. Due commissioni condividono esattamente un membro, quindi due vertici qualsiasi sono uniti da esattamente un arco. Il grafo è il [[complete-graph|grafo completo]] $K_5$, e il club ha $\binom{5}{2} = 10$ membri. Ogni commissione ha $\deg(v) = 4$ membri. Con $k$ commissioni lo stesso modello dà $\binom{k}{2}$ membri e $k - 1$ membri in ogni commissione.
:::

Con i membri come vertici, la seconda condizione dice solo che ogni membro appartiene a due dei cinque insiemi, e il conteggio è più difficile da vedere. Nel modello con le commissioni come vertici, ogni condizione del problema è una proprietà del grafo.

## I quattro cavalli

Il prossimo rompicapo ha alcuni secoli. Le sue mosse sembrano aggrovigliate sulla scacchiera, e un grafo le sbroglia.

::: example ex:ogr-knights (Quattro cavalli su una piccola scacchiera)
Su una scacchiera di tre per tre caselle, due cavalli bianchi stanno negli angoli in alto e due cavalli neri negli angoli in basso, come nel primo riquadro della @fig:ogr-model. A ogni mossa un cavallo si sposta, con il salto del cavallo, su una casella vuota. Quante mosse servono per scambiare i cavalli bianchi e neri?
:::

Prendi le nove caselle come vertici e unisci due caselle che distano una mossa di cavallo. Un cavallo sulla casella centrale $(1, 1)$ non ha nessuna mossa che resti sulla scacchiera, quindi il centro è un vertice senza archi. Ognuna delle otto caselle esterne ha esattamente due mosse di cavallo, e le mosse formano un unico ciclo:
$$ (0, 0) \to (1, 2) \to (2, 0) \to (0, 1) \to (2, 2) \to (1, 0) \to (0, 2) \to (2, 1) \to (0, 0) . $$
Il secondo riquadro della @fig:ogr-model disegna questo ciclo come un ottagono regolare. Numera le sue caselle $0, 1, \dots, 7$ in questo ordine. I cavalli neri stanno in $0$ e $2$, e i cavalli bianchi in $4$ e $6$.

::: figure fig:ogr-model {fig=d11-ogr-model}
Primo riquadro: la scacchiera con i cavalli bianchi (vuoti) negli angoli in alto e i cavalli neri (pieni) negli angoli in basso. Le linee uniscono i centri delle caselle che distano una mossa di cavallo. Secondo riquadro: lo stesso grafo disegnato come un ciclo di otto caselle. I cavalli stanno su una casella sì e una no, nell'ordine nero, nero, bianco, bianco.
:::

Sul ciclo, una mossa porta un cavallo su una casella adiacente, e solo se quella casella è vuota. Quindi due cavalli non si scavalcano mai, e l'ordine dei quattro cavalli attorno al ciclo non cambia mai. Chiama i cavalli $k_1, k_2, k_3, k_4$, sulle caselle $0, 2, 4, 6$. Alla fine i cavalli neri $k_1$ e $k_2$ stanno sulle caselle $4$ e $6$. L'ordine attorno al ciclo resta $k_1, k_2, k_3, k_4$, quindi $k_1$ finisce in $4$, $k_2$ in $6$, $k_3$ in $0$ e $k_4$ in $2$. Ogni cavallo percorre quattro caselle attorno al ciclo, la distanza massima su un ciclo di lunghezza 8. Quindi servono almeno $4 \cdot 4 = 16$ mosse.

Sedici mosse bastano. Muovi $k_4$ di una casella in avanti, da $6$ a $7$, poi $k_3$ da $4$ a $5$, poi $k_2$ e infine $k_1$. Ogni cavallo si sposta su una casella che il cavallo davanti ha lasciato una mossa prima. Quattro di questi giri fanno avanzare ogni cavallo di quattro caselle. Il programma dietro la @fig:ogr-model conferma entrambe le stime con una visita in ampiezza. Delle 420 posizioni di due cavalli bianchi e due neri sulle caselle esterne, 280 sono raggiungibili, e lo scambio richiede 16 mosse.

## Due passi bastano

L'ultimo modello di questa sezione ha un sapore estremale. Scrivi $\delta(G)$ per il grado minimo di un grafo $G$.

::: proposition prop:ogr-close (Un cambio di scali)
Un paese ha $n \ge 2$ città. Ogni città ha voli diretti, in entrambe le direzioni, verso almeno $(n - 1)/2$ altre città. Allora due città qualsiasi sono unite da un volo diretto o da una rotta con esattamente un cambio.
:::

::: proof
Prendi le città come vertici e i voli diretti come archi, quindi $\delta(G) \ge (n - 1)/2$. Siano $u$ e $v$ due città senza volo diretto. I vicini di $u$ e i vicini di $v$ stanno tra le altre $n - 2$ città, poiché $u$ e $v$ non sono vicini tra loro. Insieme sono almeno $(n - 1)/2 + (n - 1)/2 = n - 1 > n - 2$. Per il principio dei cassetti, qualche città $w$ è vicina di entrambi. La rotta $u \to w \to v$ ha un cambio.
:::

::: lean prop:ogr-close
:::

La stima non si può abbassare molto. Per $n$ pari, dividi le città in due gruppi di $n/2$, con voli diretti tra due città qualsiasi dello stesso gruppo e nessuno tra i gruppi. Ogni città ha $n/2 - 1$ voli, e nessuna rotta unisce i due gruppi. Nel linguaggio di D1, la @prop:ogr-close dice che il grafo è [[connected-graph|connesso]] e che due vertici qualsiasi sono a distanza al più 2.

Lo stesso tipo di conteggio dimostra un fatto di D1: in ogni grafo su $n \ge 2$ vertici, due vertici hanno lo stesso grado (@exr:graph-same-degree). Entrambe le dimostrazioni confrontano il numero di valori possibili con il numero di oggetti che devono assumerli.

::: check chk:ogr-models
1. Tra sette persone, ognuna può conoscerne esattamente tre? E tra otto?
2. Nell'@ex:ogr-committees con sei commissioni, quanti membri ha il club e quanti membri ha ogni commissione?
3. Nell'@ex:ogr-knights, quali due caselle sono adiacenti alla casella $(0, 0)$ sul ciclo? Perché nessun cavallo sta mai sulla casella centrale?
4. Il ciclo $C_6$ ha sei vertici, ciascuno di grado 2. Trova due vertici a distanza 3. Perché questo non contraddice la @prop:ogr-close?
:::
