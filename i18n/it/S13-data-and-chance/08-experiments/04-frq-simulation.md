---
title: Simulazione
source: content/S13-data-and-chance/08-experiments/04-frq-simulation.md
source_hash: "24a4921c"
translator: agent
reviewed_by: ""
---

Leo segna un rigore con probabilità 0.7. Quante volte, in partite con tre rigori, li segna tutti e tre? Non può tirare migliaia di rigori per scoprirlo. Ma un dado, una ruota o un elenco di cifre casuali possono fare l'esperimento per lui, molto più in fretta.

## Esperimenti con cifre e dadi

::: definition def:frq-simulation (Simulazione) {lean="none: the school name for a model experiment with dice or random digits that has the same probabilities as the real experiment"}
Una **simulazione** di un esperimento è un secondo esperimento, con dadi, monete, ruote o cifre casuali, che ha le stesse probabilità del primo. Eseguiamo molte prove della simulazione e usiamo le loro frequenze relative come probabilità sperimentali del primo esperimento.
:::

Le cifre casuali sono cifre da 0 a 9, tutte equiprobabili, e ogni cifra è scelta senza tener conto delle altre. Le può generare un computer o una calcolatrice, o anche una ruota con 10 parti uguali.

::: proposition prop:frq-digits (Cifre per una probabilità)
Scegli $k$ delle dieci cifre. Allora una cifra casuale è una di queste con probabilità $\tfrac{k}{10}$. Allo stesso modo, scelte $k$ coppie di cifre tra 00 e 99, una coppia casuale è una di queste con probabilità $\tfrac{k}{100}$.
:::

::: proof
Una cifra casuale ha dieci esiti equiprobabili: 0, 1, ..., 9. L'evento «una delle $k$ cifre scelte» ne contiene $k$, quindi la sua probabilità è $\tfrac{k}{10}$, per la definizione della @sec:prb-ratio. Una coppia di cifre casuali ha cento esiti equiprobabili: 00, 01, ..., 99, e lo stesso ragionamento dà $\tfrac{k}{100}$.
:::

Quindi le cifre da 0 a 6, sette cifre su dieci, danno un gol con probabilità 0.7. La @fig:frq-sim mostra 20 prove dei tre rigori di Leo.

::: figure fig:frq-sim {fig=s13-frq-sim width=0.95}
Venti blocchi di tre cifre casuali, un blocco per ogni partita di tre rigori. Le cifre da 0 a 6 rappresentano un gol, da 7 a 9 un errore. I sette blocchi colorati hanno tre gol.
:::

::: example ex:frq-penalties (Tre gol di fila)
Stima la probabilità che Leo segni tutti e tre i rigori.

Passo 1. Scegli un modello: una cifra casuale per ogni rigore, con le cifre da 0 a 6 per un gol e da 7 a 9 per un errore. Per la @prop:frq-digits, un gol ha probabilità 0.7.

Passo 2. Scegli una prova: un blocco di tre cifre è una partita.

Passo 3. Esegui le prove. La @fig:frq-sim ha 20 blocchi. Un blocco dà tre gol quando non contiene né 7, né 8, né 9. Sono 420, 135, 062, 644, 032, 535 e 363: sette blocchi.

Passo 4. La probabilità sperimentale è $\tfrac{7}{20} = 0.35$. Il Capitolo 9 conta gli esiti e trova il valore esatto 0.343.
:::

Un dado ha sei esiti equiprobabili, quindi può simulare probabilità in sesti. L'esempio successivo mostra anche che una simulazione può rispondere a domande su quanto bisogna aspettare.

::: example ex:frq-cards (Raccogliere tre figurine)
Ogni scatola di cereali contiene una di tre figurine, A, B e C, tutte equiprobabili. In media, quante scatole deve comprare Mai per averle tutte e tre?

Passo 1. Modello: lancia un dado per ogni scatola. Le facce 1 e 2 danno la figurina A, 3 e 4 la figurina B, 5 e 6 la figurina C.

Passo 2. Prova: lancia finché non sono uscite tutte e tre le figurine, e conta i lanci.

Passo 3. Mai esegue cinque prove. I lanci 1, 4, 2, 6 richiedono 4 scatole, e i lanci 3, 3, 5, 4, 1 ne richiedono 5. Poi 6, 2, 3 richiedono 3 scatole, 2, 1, 2, 5, 6, 4 ne richiedono 6, e 4, 5, 3, 3, 1 ne richiedono 5.

Passo 4. La media dei cinque risultati è $\tfrac{4 + 5 + 3 + 6 + 5}{5} = \tfrac{23}{5} = 4.6$ scatole. Con più prove la media si stabilizza; un volume successivo mostra che si stabilizza intorno a 5.5 scatole.
:::

::: example ex:frq-coin-model (Un controesempio: una moneta per i rigori)
Mai vuole simulare i rigori di Leo con una moneta: testa è un gol, croce è un errore. Questa non è una simulazione dei rigori di Leo, perché la testa ha probabilità 0.5 e un gol 0.7. Il modello deve avere le stesse probabilità dell'esperimento reale.
:::

::: pitfall pit:frq-few-trials (Venti prove sono un inizio, non una risposta)
Venti blocchi hanno dato 0.35, vicino a 0.343. Altri 20 blocchi potrebbero dare 0.2 o 0.5. Una simulazione costa poca fatica, quindi esegui molte prove, oppure riunisci le prove di tutta la classe, come nella @sec:frq-estimate.
:::

::: check chk:frq-simulation
1. Quali cifre possono simulare un evento con probabilità 0.4?
2. Come può un dado simulare una ruota con probabilità $\tfrac{1}{3}$ di rosso?
3. Come possono coppie di cifre simulare un evento con probabilità 0.35?
4. Nella @fig:frq-sim, in quanti blocchi Leo ha sbagliato tutti e tre i rigori? Qual è la probabilità sperimentale di questo evento?
:::
