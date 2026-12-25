---
title: "Esperimenti controllati randomizzati"
source: content/S22-statistics/01-studies-experiments/05-sty-experiments.md
source_hash: "ff1f3a26"
translator: agent
reviewed_by: ""
---

All'inizio degli anni cinquanta la polio era una delle malattie più temute negli Stati Uniti. Colpiva duramente i bambini piccoli e ne lasciava molti paralizzati. Nel 1954 un vaccino di Jonas Salk fu provato su più di un milione di bambini [@meier1972]. La polio era rara, circa 50 casi ogni 100 000 abitanti in un anno medio degli anni cinquanta, e il suo tasso variava molto da luogo a luogo e da un anno all'altro [@meier1972]. Perciò un calo del tasso dopo il vaccino non avrebbe provato nulla. La prova richiedeva un gruppo di controllo, e il modo in cui tale gruppo veniva scelto determinava se la risposta fosse affidabile.

## L'esperimento

::: definition def:sty-rce (Esperimento controllato randomizzato)
Un **esperimento** è uno studio in cui i ricercatori decidono chi riceve il trattamento. È un **esperimento controllato randomizzato** quando un metodo casuale assegna i soggetti al gruppo di trattamento e al gruppo di controllo. Per esempio, il gruppo di trattamento può essere un campione casuale semplice dei soggetti.
:::

::: definition def:sty-placebo (Placebo e doppio cieco)
Un **placebo** è un trattamento fittizio che sembra quello reale ma non contiene la parte attiva, come un'iniezione di acqua salata. Un esperimento è **in doppio cieco** quando né i soggetti né chi misura la risposta sanno chi appartiene a quale gruppo.
:::

La @fig:sty-design mostra il piano. Il placebo è necessario perché le persone reagiscono all'idea di un trattamento: i pazienti spesso si sentono meglio dopo qualsiasi pillola. Con un placebo, entrambi i gruppi ricevono «un trattamento» e solo la parte attiva differisce. Anche i medici non devono sapere, perché molte diagnosi richiedono un giudizio. Un medico che sa che un bambino ha ricevuto il vaccino potrebbe, senza volerlo, classificare un caso dubbio come qualcosa che non è polio [@meier1972].

::: figure fig:sty-design {fig=s22-sty-design width=1}
Il piano di un esperimento controllato randomizzato. Solo il caso decide quale volontario sta in quale gruppo.
:::

## La prova sulla polio del 1954

La prova in realtà ebbe due disegni, usati in aree diverse [@meier1972]. In alcune aree il vaccino fu offerto a tutti i bambini della seconda classe elementare, e i bambini della prima e della terza fecero da gruppo di controllo. Si parla di controlli osservati. Nelle altre aree, i bambini i cui genitori acconsentirono furono suddivisi a caso in un gruppo vaccinato e un gruppo placebo, e la prova fu in doppio cieco. La @fig:sty-salk mostra i tassi di polio, in casi ogni 100 000 bambini.

::: figure fig:sty-salk {fig=s22-sty-salk width=1}
Casi di polio ogni 100 000 bambini nella prova del 1954 [@meier1972]. (a) Le aree randomizzate in doppio cieco. (b) Le aree con controlli osservati.
:::

Nelle aree randomizzate, 57 dei 200 745 bambini vaccinati ebbero la polio e 142 dei 201 229 bambini con il placebo ebbero la polio. I tassi sono
$$ \frac{57}{200745} \cdot 100000 \approx 28 \quad\text{e}\quad \frac{142}{201229} \cdot 100000 \approx 71 . $$
Il vaccino ridusse il tasso a meno della metà. Il Capitolo 10 mostra che una differenza di questa dimensione tra gruppi di 200 000 unità è troppo grande per essere opera del caso.

Ora guarda i bambini senza consenso. In entrambi i disegni ebbero un tasso inferiore rispetto ai bambini i cui genitori avevano acconsentito: 46 contro 71 nelle aree randomizzate. Le famiglie che si offrirono volontarie tendevano a essere più istruite e più benestanti [@meier1972]. I bambini di tali famiglie avevano maggiore probabilità di ammalarsi di polio. Freedman e i suoi coautori spiegano questo con l'igiene: i bambini in ambienti meno puliti incontrano spesso il virus presto, mentre gli anticorpi materni li proteggono ancora [@freedman2007, Capitolo 1]. Perciò il consenso è una variabile confondente.

Il disegno osservazionale confronta i bambini vaccinati, tutti con il consenso dei genitori, con tutti i bambini della prima e della terza classe, con e senza consenso. Il gruppo di controllo mescola bambini con un tasso alto e bambini con un tasso basso, quindi il suo tasso, 54, è troppo basso. Il disegno fa sembrare il vaccino più debole di quanto non sia: 25 contro 54, mentre il disegno randomizzato dà 28 contro 71. Le classi differiscono anche per età, e i medici sapevano quali bambini erano nella seconda classe.

## Perché il caso è imparziale

Perché i ricercatori non scelgono da sé i gruppi, in modo che siano simili? Possono equilibrare le variabili che conoscono, come l'età. Ma non possono equilibrare ciò che non sanno, e le loro stesse scelte potrebbero favorire un gruppo senza che se ne accorgano. Un metodo casuale equilibra tutte le variabili in una volta, quelle note e quelle sconosciute, in media. La proposizione seguente lo dice in modo preciso.

::: proposition prop:sty-balance (L'assegnazione casuale equilibra ogni caratteristica)
Ci sono $2m$ soggetti e $k$ di essi hanno una certa caratteristica. Un campione casuale semplice di $m$ soggetti forma il gruppo di trattamento, e gli altri $m$ formano il gruppo di controllo. Allora il numero atteso di soggetti con la caratteristica nel gruppo di trattamento è $\frac{k}{2}$, e lo stesso vale per il gruppo di controllo.
:::

::: proof
Numera i soggetti con la caratteristica da 1 a $k$. Sia $X_i = 1$ se il soggetto $i$ è nel gruppo di trattamento e $X_i = 0$ altrimenti. Per la @prop:sty-srs-chance con $n = m$ e $N = 2m$, il soggetto $i$ è nel gruppo di trattamento con probabilità $\frac{m}{2m} = \frac12$. Quindi il valore atteso di $X_i$ è $1 \cdot \frac12 + 0 \cdot \frac12 = \frac12$. Il numero di soggetti con la caratteristica nel gruppo di trattamento è $X_1 + \cdots + X_k$. Per la linearità del valore atteso, il suo valore atteso è $\frac12 + \cdots + \frac12 = \frac{k}{2}$. Il gruppo di controllo contiene gli altri soggetti con la caratteristica, quindi lì il numero atteso è $k - \frac{k}{2} = \frac{k}{2}$.
:::

La proposizione vale per ogni caratteristica in una volta sola, anche per un gene che nessuno ha ancora scoperto. In un singolo esperimento i due gruppi non sono esattamente uguali, ma per gruppi grandi le differenze dovute al caso sono piccole, e il Capitolo 10 le misura. Perciò se i due gruppi differiscono nella risposta molto più di quanto il caso possa spiegare, la sola causa rimasta è il trattamento. Questo è il motivo per cui un esperimento controllato randomizzato può dimostrare che una cosa ne causa un'altra e uno studio osservazionale no.

::: pitfall pit:sty-volunteers (I volontari non sono un gruppo di controllo)
Confrontare chi ha scelto un trattamento con chi non l'ha fatto è uno studio osservazionale, anche se i ricercatori somministrano il trattamento. Nella prova sulla polio i bambini senza consenso avevano un tasso inferiore rispetto al gruppo placebo. Uno studio che avesse confrontato i bambini vaccinati con loro avrebbe sottovalutato il vaccino. Assegna i gruppi a caso tra i volontari e confronta solo i volontari tra loro.
:::

Gli esperimenti hanno i loro limiti. Alcuni trattamenti non si possono provare sulle persone per motivi etici, e alcuni richiedono decenni per fare effetto. Allora dobbiamo usare studi osservazionali e giudicarli in base alla cura con cui trattano le variabili confondenti.

::: check chk:sty-experiments
1. Una scuola vuole verificare se un nuovo programma di lettura aiuta. Descrivi un esperimento controllato randomizzato con 60 studenti. Che cosa fa da placebo?
2. Nella @prop:sty-balance, prendi 100 soggetti di cui 30 hanno più di 60 anni. Qual è il numero atteso di questi 30 nel gruppo di trattamento?
3. Perché il tasso di polio tra i bambini senza consenso era inferiore rispetto al gruppo placebo?
:::
