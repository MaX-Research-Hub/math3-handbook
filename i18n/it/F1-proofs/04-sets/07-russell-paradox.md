---
title: Il paradosso di Russell
source: content/F1-proofs/04-sets/07-russell-paradox.md
source_hash: "3c32fc30"
translator: agent
reviewed_by: ""
---

In questo capitolo abbiamo formato insiemi della forma $\{x \in A \mid P(x)\}$, sempre all'interno di un insieme $A$ che avevamo già. Perché non eliminare $A$ e formare $\{x \mid P(x)\}$, l'insieme di tutti gli oggetti con la proprietà $P$? Gottlob Frege costruì i suoi fondamenti della matematica su questa regola. Nel 1901 Bertrand Russell scoprì che la regola porta a una contraddizione e lo comunicò a Frege in una lettera del giugno 1902.

## Il ragionamento

Quasi tutti gli insiemi non sono elementi di sé stessi. L'insieme $\{1, 2\}$ non è un elemento di $\{1, 2\}$, poiché i suoi elementi sono numeri. Ma se ogni raccolta fosse un insieme, ci sarebbe un insieme di tutti gli insiemi, che sarebbe un elemento di sé stesso. Quindi la proprietà «$x \notin x$» ha senso, e Russell si chiese che cosa succede con la raccolta degli insiemi con questa proprietà:
$$ R = \{x \mid x \notin x\} . $$
$R$ è un elemento di $R$? Se $R \in R$, allora $R$ ha la proprietà degli elementi di $R$, quindi $R \notin R$. Se $R \notin R$, allora $R$ ha la proprietà, quindi $R \in R$. Entrambe le risposte conducono alla propria negazione.

::: theorem thm:russell (Il paradosso di Russell)
Non esiste un insieme $R$ tale che, per ogni insieme $x$, $x \in R$ se e solo se $x \notin x$.
:::

::: proof
Supponiamo che esista un tale insieme $R$. La proprietà vale per ogni insieme $x$, quindi vale per $x = R$: $R \in R$ se e solo se $R \notin R$. Un enunciato della forma «$P$ se e solo se non $P$» è falso sia quando $P$ è vero sia quando è falso. Questa è una contraddizione, quindi un tale insieme non esiste.
:::

::: lean thm:russell
:::

Il paradosso nasce solo dall'aspettativa che ogni proprietà definisca un insieme. Il teorema dice che la proprietà «$x \notin x$» non lo definisce.

C'è un racconto con la stessa logica. Un villaggio ha un barbiere che rade esattamente gli uomini del villaggio che non si radono da soli. Il barbiere si rade da solo? Se lo fa, non dovrebbe farlo, e se non lo fa, dovrebbe. La via d'uscita è la stessa: nessun villaggio ha un barbiere del genere.

## La diagonale

La @fig:russell-table mostra il ragionamento sotto forma di tabella. Prendi alcuni insiemi $s_1, s_2, s_3, \dots$ e scrivi un 1 nella riga $i$ e colonna $j$ quando $s_i \in s_j$, e uno 0 quando non è così. La colonna $j$ elenca allora gli elementi di $s_j$. La diagonale, dove riga e colonna hanno lo stesso numero, indica quali insiemi sono elementi di sé stessi. La raccolta $R$ avrebbe la colonna che si ottiene scambiando 0 e 1 su tutta la diagonale. Questa colonna differisce dalla colonna $j$ nella riga $j$, per ogni $j$. Quindi $R$ non è nessuno degli insiemi nella tabella, e ciò vale per ogni tabella di insiemi.

::: figure fig:russell-table {fig=f1-russell-table width=0.6}
Una tabella di appartenenza: il numero nella riga $s_i$ e colonna $s_j$ è 1 quando $s_i \in s_j$. La diagonale (in colore) dice quali insiemi sono elementi di sé stessi. La colonna $R$ è la diagonale con 0 e 1 scambiati, quindi differisce da ogni colonna $s_j$ nella riga $s_j$.
:::

La stessa idea della diagonale riappare nel Capitolo 10. Lì il teorema di Cantor mostra che non esiste una funzione da un insieme $A$ su $\mathcal{P}(A)$, e la dimostrazione scambia 0 e 1 su una diagonale nello stesso modo.

## Come la matematica evita il paradosso

Due risposte al paradosso di Russell sono in uso, e le trovi entrambe in questo libro.

La prima risposta è quella di Ernst Zermelo, nel 1908. I suoi assiomi permettono $\{x \in A \mid P(x)\}$ per un insieme $A$ che abbiamo già, ma non $\{x \mid P(x)\}$. Questa regola è l'assioma di separazione: una proprietà può scegliere elementi da un insieme, ma non può raccogliere oggetti dal nulla. Altri assiomi dicono poi quali insiemi esistono: l'insieme vuoto, $\mathbb{N}$, l'unione e l'insieme delle parti di un insieme, e così via. Con la separazione, il ragionamento di Russell dimostra qualcosa di utile: per ogni insieme $A$, l'insieme $\{x \in A \mid x \notin x\}$ non è un elemento di $A$. Quindi nessun insieme contiene tutti gli insiemi (@exr:sets-no-universal-set).

La seconda risposta è la teoria dei tipi, che lo stesso Russell propose nel 1908. Ogni oggetto ha un tipo, come «numero naturale», «numero reale» o «insieme di numeri naturali», e un insieme di tipo «insieme di $T$» contiene solo oggetti di tipo $T$. Allora $x \in x$ non è un enunciato falso ma un enunciato che non si può scrivere, poiché il tipo di $x$ non può essere sia $T$ sia «insieme di $T$». Lean, l'assistente di dimostrazione di questo libro, lavora in una teoria dei tipi. Lì un insieme di numeri naturali ha tipo `Set ℕ`, ed è la stessa cosa di una proprietà dei numeri naturali.

Nella pratica le due risposte coincidono con l'abitudine di questo capitolo. Ogni insieme che costruiamo vive dentro un insieme che avevamo già: un insieme di numeri dentro $\mathbb{R}$, un insieme di coppie dentro $A \times B$, un insieme di sottoinsiemi dentro $\mathcal{P}(A)$. Quindi nessun paradosso può sorgere.

::: check chk:sets-russell
1. Nella tabella della @fig:russell-table, vale $s_2 \in s_2$? $s_2$ è un elemento della raccolta $R$?
2. Sia $A = \{\varnothing, \{\varnothing\}\}$. Trova $\{x \in A \mid x \notin x\}$ e verifica che non è un elemento di $A$.
3. Supponiamo che il barbiere del racconto sia una donna e che la regola riguardi solo gli uomini del villaggio. Perché ora non c'è contraddizione?
:::
