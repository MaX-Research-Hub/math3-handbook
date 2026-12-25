---
title: L'enunciato
source: content/F2-logic/07-first-order-completeness/01-henk-statement.md
source_hash: "8c7839e4"
translator: agent
reviewed_by: ""
---

Questa sezione enuncia il teorema in due forme, dimostra che le forme sono equivalenti e dà il piano della dimostrazione. Fino alla @sec:henk-completeness il linguaggio $\mathcal{L}$ è numerabile: il suo insieme di simboli di costante, di funzione e di relazione è numerabile. La @sec:henk-uncountable elimina questa condizione.

## Due forme del teorema

Sia $T$ una teoria in $\mathcal{L}$ (@def:fnd-consistent-theory) e $\sigma$ un enunciato di $\mathcal{L}$. Ricorda che $T \models \sigma$ significa che ogni modello di $T$ è un modello di $\sigma$ (@def:fol-consequence), e che $T \vdash \sigma$ significa che una derivazione del primo ordine di $\sigma$ ha tutte le sue ipotesi aperte in $T$ (@def:fnd-derivable). La correttezza (@thm:fnd-soundness) afferma che $T \vdash \sigma$ implica $T \models \sigma$. Il teorema di questo capitolo è il viceversa, in una di due forme:

- (A) per ogni teoria $T$ e ogni enunciato $\sigma$: se $T \models \sigma$, allora $T \vdash \sigma$;
- (B) ogni teoria coerente ha un modello.

Le due forme dicono la stessa cosa. Supponi (B) e sia $T \models \sigma$. Se $T \nvdash \sigma$, allora $T \cup \{\neg \sigma\}$ è coerente, per i fatti della @prop:psc-consistent-iff che valgono per le teorie come la @sec:fnd-theories ha mostrato. Per (B) questa teoria ha un modello $\mathfrak{A}$. Allora $\mathfrak{A} \models T$ e $\mathfrak{A} \models \neg \sigma$, contro $T \models \sigma$. Quindi $T \vdash \sigma$. Viceversa, supponi (A) e sia $T$ priva di modelli. Allora ogni modello di $T$ è un modello di $\bot$, poiché non ce ne sono, e così $T \models \bot$. Per (A), $T \vdash \bot$, e $T$ è incoerente. Questa è (B) nella forma del suo contronominale.

La forma (A) copre anche le formule con variabili libere. Se $\varphi$ ha variabili libere $x_1, \dots, x_n$, allora $T \models \varphi$ esattamente quando $T \models \forall x_1 \cdots \forall x_n \, \varphi$, poiché gli assiomi sono enunciati e la clausola per $\forall$ varia su tutti i valori. E $T \vdash \varphi$ esattamente quando $T \vdash \forall x_1 \cdots \forall x_n \, \varphi$, per $n$ applicazioni della @prop:fnd-closure. Dunque (A) per gli enunciati dà (A) per le formule.

La forma (A) è il teorema di completezza di Gödel come lui lo enunciò nel 1930, per un sistema di assiomi e regole del suo tempo [@godel1930]. La forma (B) è il teorema di esistenza di un modello, ed è la forma che dimostriamo noi. Con la correttezza, le due direzioni dicono che $\vdash$ e $\models$ sono la stessa relazione, come mostra la @fig:henk-two-directions.

::: figure fig:henk-two-directions {fig=f2-henk-two-directions width=0.85}
Le relazioni $T \vdash \sigma$ (derivazioni, alberi finiti) e $T \models \sigma$ (verità in tutti i modelli). La correttezza va da sinistra a destra (Capitolo 6) e la completezza da destra a sinistra (questo capitolo). La riga inferiore è la forma (B) e il suo inverso: una teoria è coerente esattamente quando ha un modello. Lì la completezza va da sinistra a destra e la correttezza da destra a sinistra.
:::

## Il piano della dimostrazione

La dimostrazione del teorema proposizionale nel Capitolo 4 aveva tre passi. Un insieme coerente veniva esteso a un insieme coerente massimale, un'assegnazione si leggeva dalle variabili di quell'insieme e il lemma di verità mostrava che l'assegnazione rende vero tutto l'insieme. Nella logica del primo ordine il terzo passo presenta un problema nuovo: una struttura deve assegnare a ogni enunciato $\exists$ della teoria un elemento che lo renda vero. La dimostrazione qui sotto ha quattro passi, mostrati nella @fig:henk-plan.

::: figure fig:henk-plan {fig=f2-henk-plan width=0.95}
I quattro passi della dimostrazione. Una teoria coerente $T$ in $\mathcal{L}$ riceve gli assiomi dei testimoni $W$ in un linguaggio più grande $\mathcal{L}^{+}$ (@sec:henk-witnesses). La teoria $T \cup W$ viene estesa a una teoria coerente massimale $T^{*}$ (@sec:henk-maximal). Il modello dei termini di $T^{*}$ si costruisce dai termini chiusi di $\mathcal{L}^{+}$ (@sec:henk-term-model). Il lemma di verità mostra che questa struttura è un modello di $T^{*}$, e dunque di $T$ (@sec:henk-completeness).
:::

1. Testimoni. Per ogni enunciato $\exists x \, \varphi$, aggiungi una nuova costante $c$ e l'assioma $\exists x \, \varphi \to \varphi[c/x]$. La nuova teoria resta coerente.
2. Teoria massimale. Estendi la teoria a una teoria coerente che contenga $\sigma$ o $\neg \sigma$ per ogni enunciato $\sigma$ del linguaggio più grande, con la dimostrazione del lemma di Lindenbaum.
3. Modello dei termini. Sia l'universo l'insieme dei termini chiusi, identificando due termini quando la teoria contiene la loro uguaglianza. Interpreta ogni simbolo secondo la teoria.
4. Lemma di verità. Dimostra che il modello dei termini soddisfa esattamente gli enunciati della teoria massimale, per induzione sugli enunciati. I testimoni danno il caso di $\exists$.

I passi 2 e 4 ripetono il Capitolo 4. I passi 1 e 3 sono nuovi, ed è lì che entrano le regole per $\exists$ e per $=$ del Capitolo 6. Il passo 1 usa ${\exists}\mathrm{E}$ e la condizione sulla variabile propria, e il passo 3 usa le regole per l'uguaglianza per rendere ben definito il quoziente.

La dimostrazione non ci dice come trovare una derivazione di una data conseguenza. Mostra che se nessuna derivazione esiste, allora esiste un contromodello, come faceva la dimostrazione del Capitolo 4. La @sec:henk-consequences torna su questo punto: il teorema dà una ricerca di derivazioni che riesce quando una derivazione esiste, e nessuna ricerca può riconoscere anche i casi in cui non esiste.

::: check chk:henk-statement
1. Usa la forma (B) per dimostrare che la teoria $\{\forall x \, P(x), \exists x \, \neg P(x)\}$ è incoerente, senza dare una derivazione.
2. Una teoria $T$ ha un modello con due elementi e un modello con tre elementi. La teoria $T$ può derivare $\forall x \, \forall y \, (x = y)$? Può derivarne la negazione?
3. Quale passo del piano fallirebbe per la teoria $\{\exists x \, P(x)\} \cup \{\neg P(t) : t \text{ un termine chiuso}\}$ nel linguaggio con una costante $c$, un simbolo di funzione unario $f$ e un simbolo di relazione unario $P$, se saltassimo il passo 1?
:::
