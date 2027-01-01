---
title: Misurare un classificatore
source: content/C5-data-analysis/05-classification/07-clf-roc.md
source_hash: "dfa5eab2"
translator: agent
reviewed_by: ""
---

Il tasso di errore conta entrambi i tipi di errore allo stesso modo e dipende da una soglia. La maggior parte dei nostri classificatori assegna un punteggio $s(x)$ e sceglie la classe 1 quando $s(x) > c$: la legge a posteriori dell'LDA, il predittore lineare $x^T \hat\beta$, la frazione di vicini maligni. Questa sezione misura i punteggi stessi.

## Sensibilità, specificità e curva ROC

Chiama positivi i tumori maligni. Per una soglia $c$, la [[test-sensitivity|sensibilità]] è la frazione di positivi con $s > c$, e la [[test-specificity|specificità]] è la frazione di negativi con $s \le c$. Una $c$ più bassa aumenta la sensibilità e diminuisce la specificità. La curva ROC mostra tutte le soglie in una volta.

::: definition def:clf-roc (Curva ROC)
Siano $s_1, \dots, s_n$ i punteggi di punti con classi $y_i \in \{0, 1\}$, con $n_1 \ge 1$ punti di classe 1 e $n_0 \ge 1$ di classe 0. Per una soglia $c$, poni
$$ F(c) = \frac{\#\{i : y_i = 0, \ s_i > c\}}{n_0} , \qquad T(c) = \frac{\#\{i : y_i = 1, \ s_i > c\}}{n_1} . $$
La **curva ROC** è la spezzata che passa per i punti $(F(c), T(c))$ nell'ordine di $c$ decrescente, da $(0, 0)$ a $(1, 1)$. Un gruppo di punteggi uguali dà un solo segmento. L'**area sotto la curva ROC** (**AUC**) è l'area fra questa linea e l'asse orizzontale.
:::

::: lean def:clf-roc
:::

$F(c)$ è uno meno la specificità, il tasso di [[false-positive|falsi positivi]], e $T(c)$ è la sensibilità. Il nome viene dal radar, dove descriveva la caratteristica operativa del ricevitore (*receiver operating characteristic*).

::: algorithm alg:clf-roc (Curva ROC e AUC)
Input: punteggi $s_i$ con classi $y_i \in \{0, 1\}$, entrambe le classi presenti.
1. Ordina gli indici per punteggio decrescente.
2. poni $(x, y) = (0, 0)$ e $A = 0$.
3. Per ogni gruppo di punteggi uguali, nell'ordine trovato, sia $a$ il numero di punti di classe 1 e $b$ il numero di punti di classe 0. Aggiungi $\frac{b}{n_0} \big( y + \frac{a}{2 n_1} \big)$ ad $A$, poi passa a $(x + b / n_0, \, y + a / n_1)$ e registra il punto.
4. Restituisci i punti registrati e $A$.
:::

Il costo è $O(n \log n)$, per l'ordinamento. Le funzioni `ROC` e `Trapezoid` del pacchetto `classify` seguono questi passi.

## L'area come probabilità

::: theorem thm:clf-auc (L'AUC conta le coppie)
L'AUC è uguale a
$$ \frac{1}{n_0 n_1} \sum_{i : y_i = 1} \ \sum_{j : y_j = 0} \Big( \mathbf{1}\{s_i > s_j\} + \tfrac12 \mathbf{1}\{s_i = s_j\} \Big) . $$ {#eq:clf-auc}
Quindi è la probabilità che un positivo casuale abbia un punteggio superiore a quello di un negativo casuale, con i pari contati come metà.
:::

::: proof
Numera i gruppi di punteggi uguali $g = 1, 2, \dots$ nell'ordine di punteggio decrescente, e sia il gruppo $g$ composto da $a_g$ positivi e $b_g$ negativi. Sia $P_g$ il numero di positivi nei gruppi precedenti a $g$. Il segmento del gruppo $g$ inizia all'altezza $P_g / n_1$ e termina a $(P_g + a_g) / n_1$, su una larghezza $b_g / n_0$. L'area sotto di esso è un trapezio,
$$ \frac{b_g}{n_0} \cdot \frac{P_g + a_g / 2}{n_1} = \frac{1}{n_0 n_1} \Big( b_g P_g + \tfrac12 a_g b_g \Big) . $$
Qui $b_g P_g$ è il numero di coppie formate da un negativo nel gruppo $g$ e un positivo con punteggio superiore. Inoltre, $a_g b_g$ è il numero di coppie formate da un negativo e un positivo entrambi nel gruppo $g$. Ogni coppia di un positivo e un negativo è contata una volta, nel gruppo del suo negativo. Sommando su $g$ si ottiene l'@eq:clf-auc.
:::

::: lean thm:clf-auc
:::

La somma nell'@eq:clf-auc è la statistica di Mann-Whitney divisa per $n_0 n_1$. Un'AUC pari a 1 significa che ogni positivo ha un punteggio superiore a ogni negativo, e 1/2 è il valore di un punteggio privo di informazione. L'AUC non cambia quando si applica una funzione strettamente crescente ai punteggi, quindi misura l'ordinamento e non le probabilità.

## Quattro classificatori sui tumori di prova

Adattiamo LDA, QDA, il modello logistico e il 15-NN sulle 10 misurazioni medie dei 400 tumori di addestramento, e valutiamo i 169 tumori di prova, 59 maligni e 110 benigni. I punteggi sono la legge a posteriori $\hat p(x)$ per LDA e QDA, il predittore lineare per il modello logistico e la frazione maligna per il 15-NN. Ogni regola usa la soglia $1/2$ sulla propria probabilità. La tabella dà gli errori a quella soglia, e la @fig:clf-roc disegna tutte le soglie.

| Classificatore | Errori | Sensibilità | Specificità | AUC |
|---|---|---|---|---|
| LDA | 9 | 0.898 | 0.973 | 0.9844 |
| QDA | 10 | 0.915 | 0.955 | 0.9895 |
| logistico | 12 | 0.949 | 0.918 | 0.9881 |
| 15-NN | 10 | 0.949 | 0.936 | 0.9865 |

::: figure fig:clf-roc {fig=c5-clf-roc width=0.95}
Le curve ROC di LDA, QDA, del modello logistico e del 15-NN sui 169 tumori di prova, 59 maligni e 110 benigni, con le 10 misurazioni medie. È disegnata solo la parte con un tasso di falsi positivi fino a 0.4 e una sensibilità da 0.6. I punti contrassegnano le soglie della tabella. Le AUC sono 0.9844, 0.9895, 0.9881 e 0.9865.
:::

L'LDA commette il minor numero di errori e la QDA ha l'AUC più elevata. Le differenze sono di un tumore o due. Con un tasso di errore vicino a 0.06 su 169 tumori, l'errore standard del tasso è circa $\sqrt{0.06 \cdot 0.94 / 169} = 0.018$, cioè tre tumori. L'insieme di prova non può stabilire una gerarchia fra questi quattro classificatori.

Le curve rispondono a due domande di screening. Per trovare tutti i 59 tumori maligni di prova, LDA e il modello logistico devono segnalare anche 31 dei 110 benigni, QDA 28 e il 15-NN 48. Se si possono segnalare al massimo 5 tumori benigni, LDA e QDA ne trovano 56 dei 59 maligni, il modello logistico 55 e il 15-NN 53. Queste soglie sono lette dall'insieme di prova, quindi i conteggi sono ottimistici, come la scelta di $k$ nella @sec:clf-knn.

Per lo screening, un medico si muoverebbe lungo la curva verso una sensibilità più elevata, come afferma la @prop:clf-cost-threshold per costi non uniformi. Quella proposizione richiede buone probabilità, non solo un buon ordinamento. Un classificatore è calibrato se, fra i punti ai quali assegna la probabilità $0.8$, circa 80 per cento sono positivi. L'AUC non vede la calibrazione, e il 15-NN, le cui probabilità assumono solo 16 valori, è una misura grossolana di probabilità.

## Cosa non abbiamo trattato

Gli alberi di decisione, le foreste casuali e il boosting dividono lo spazio in rettangoli e votano. Le reti neurali apprendono caratteristiche e terminano con la softmax della @def:clf-softmax. Le macchine a vettori di supporto, l'altro classificatore lineare principale, sono nel Capitolo 11 (@sec:krn-svm). Il classificatore di Bayes ingenuo (*naive Bayes*) stima ogni $f_k$ come un prodotto di densità unidimensionali. La teoria che maggiora l'errore di prova con l'errore di addestramento appartiene a C12 Matematica dell'apprendimento automatico. I libri nelle note trattano tutto questo.

::: check chk:clf-roc
1. Qual è la curva ROC e l'AUC di un classificatore i cui punteggi pongono ogni positivo sopra ogni negativo?
2. Perché sostituire $s$ con $e^s$ non cambia la curva ROC?
3. Se la soglia $c$ è inferiore a ogni punteggio, quali sono la sensibilità e la specificità?
:::
