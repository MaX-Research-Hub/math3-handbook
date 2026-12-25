---
title: Il linguaggio della teoria degli insiemi
source: content/F3-set-theory/01-paradoxes-axioms/02-zfc-language.md
source_hash: "db08d8e8"
translator: agent
reviewed_by: ""
---

La regola di separazione della Sezione 1.1 ritaglia da un insieme $A$ l'insieme $\{x \in A : P(x)\}$. Quali proprietà $P$ può usare? La proprietà «$x$ è un insieme che qualcuno in questa stanza sa descrivere in dieci parole» non è una buona proprietà, perché il suo significato non è fisso. Zermelo chiese proprietà «definite» senza dire esattamente che cosa fossero. La risposta che la teoria degli insiemi usa oggi è precisa: una proprietà è una formula di un piccolo linguaggio. Questa sezione dà il linguaggio.

## Formule

Il linguaggio ha variabili $x$, $y$, $z$, $a$, $b$, $A$, $B$, e così via, che stanno per insiemi. Ha due simboli tra variabili, $\in$ e $=$, e i simboli logici di F1.

::: definition def:zfc-formula (Formula della teoria degli insiemi)
Le *formule della teoria degli insiemi* sono costruite con queste regole.

1. Per variabili $x$ e $y$, le stringhe $x \in y$ e $x = y$ sono formule. Sono le formule atomiche.
2. Se $\varphi$ e $\psi$ sono formule, allora anche $\neg \varphi$, $(\varphi \wedge \psi)$, $(\varphi \vee \psi)$, $(\varphi \to \psi)$ e $(\varphi \leftrightarrow \psi)$ lo sono.
3. Se $\varphi$ è una formula e $x$ è una variabile, allora $\forall x \, \varphi$ e $\exists x \, \varphi$ sono formule.
:::

::: lean def:zfc-formula
:::

Una variabile è *libera* in una formula quando ha un'occorrenza che nessun quantificatore lega, come in F1, Sezione 2.2. Scriviamo $\varphi(x)$ per una formula in cui $x$ può essere libera, e $\varphi(x, p_1, \dots, p_k)$ quando vogliamo nominare le altre variabili libere, i *parametri*. F2 studia queste formule come oggetti. Qui le usiamo come forma precisa di «proprietà» e le leggiamo con la logica di F1.

Tutti gli altri simboli di questo libro sono abbreviazioni. Ognuno sta per una formula in $\in$ e $=$.

::: example ex:zfc-abbreviations (Abbreviazioni)
1. $x \subseteq y$ sta per $\forall z \, (z \in x \to z \in y)$.
2. $x = \emptyset$ sta per $\forall z \, \neg (z \in x)$, cioè $x$ non ha elementi.
3. $z = \{x, y\}$ sta per $\forall w \, (w \in z \leftrightarrow (w = x \vee w = y))$.
4. $z = \bigcup x$ sta per $\forall w \, (w \in z \leftrightarrow \exists y \, (y \in x \wedge w \in y))$.
5. $z = \mathcal{P}(x)$ sta per $\forall w \, (w \in z \leftrightarrow w \subseteq x)$, dove $w \subseteq x$ si sviluppa con il punto 1.
6. $\forall y \in x \; \varphi$ sta per $\forall y \, (y \in x \to \varphi)$, e $\exists y \in x \; \varphi$ per $\exists y \, (y \in x \wedge \varphi)$.
:::

La formula del punto 3 non dice che $\{x, y\}$ esiste. Dice che cosa significa per un insieme $z$ essere $\{x, y\}$. L'assioma della coppia dice poi che un tale $z$ esiste. Allo stesso modo, ogni simbolo come $\bigcup$ o $\mathcal{P}$ riceve il suo significato in due passi. Una formula dice quando $z$ è l'insieme, e un assioma o un teorema dice che esattamente un tale $z$ esiste.

Il linguaggio è piccolo, ma basta per tutta la matematica di F1. Il resto di questo capitolo e il Capitolo 2 mostrano come dire in esso «$f$ è una funzione da $A$ a $B$» e «$n$ è un numero naturale». Ogni nuova parola è un'abbreviazione di una formula, e la formula è lunga, ma non hai mai bisogno di scriverla per esteso.

## Classi

Una formula $\varphi(x)$ con una variabile libera individua gli insiemi $x$ per i quali è vera. A volte questi insiemi formano un insieme, a volte no.

::: definition def:zfc-class (Classe)
Una **classe** è una raccolta della forma $\{x : \varphi(x, p_1, \dots, p_k)\}$, dove $\varphi$ è una formula e $p_1, \dots, p_k$ sono insiemi fissi. L'enunciato $a \in \{x : \varphi(x)\}$ è un'abbreviazione di $\varphi(a)$. Una classe $C$ *è un insieme* quando esiste un insieme $c$ con $\forall x \, (x \in c \leftrightarrow x \in C)$. Una classe che non è un insieme è una **classe propria**.
:::

::: lean def:zfc-class
:::

Una classe è un modo di parlare. Quando diciamo «$a$ sta nella classe $C$», intendiamo che $a$ soddisfa la formula di $C$. Le classi non sono oggetti della teoria, e nessuna variabile le percorre. Ogni insieme $c$ è una classe, data dalla formula $x \in c$.

::: example ex:zfc-classes (Classi)
1. La classe $\mathbf{V} = \{x : x = x\}$ di tutti gli insiemi.
2. La classe di Russell $\{x : x \notin x\}$.
3. La classe $\{x : x = \{y, z\}$ per certi $y$ e $z\}$ di tutti gli insiemi con uno o due elementi.
4. Per un insieme $A$, la classe $\{x : x \in A \wedge x \notin x\}$. È un insieme, per l'assioma di separazione della Sezione 1.3.
:::

Le prime due classi sono proprie. Per la classe di Russell, è il paradosso di Russell. Per $\mathbf{V}$, è il @thm:zfc-no-universal-set qui sotto. La terza classe è propria anch'essa (@exr:zfc-singletons-proper). Quindi una classe è un insieme solo quando gli assiomi danno un insieme con gli stessi elementi.

Scriviamo le classi in grassetto, come $\mathbf{V}$. Le operazioni di F1 si estendono alle classi. Per classi $C$ e $D$, $C \subseteq D$ significa che ogni insieme in $C$ sta in $D$, e $C \cap D$ è la classe data dalla formula «$\varphi_C(x) \wedge \varphi_D(x)$». Una funzione su una classe, come $x \mapsto \{x\}$ su $\mathbf{V}$, è una *funzione di classe*. È data da una formula $\psi(x, y)$ tale che per ogni $x$ nella classe esiste esattamente un $y$ con $\psi(x, y)$. L'assioma di rimpiazzamento della Sezione 1.5 usa funzioni di classe.

::: pitfall
Attenzione: non quantificare su classi. «Per ogni classe $C$» non è un enunciato del linguaggio, perché una variabile può stare solo per un insieme. Quando un teorema riguarda tutte le classi, è un elenco di teoremi, uno per ogni formula, chiamato uno *schema*. Gli assiomi di separazione e di rimpiazzamento sono schemi in questo senso.
:::

## Gli assiomi

La teoria ZFC è un elenco di enunciati in questo linguaggio. Ogni enunciato è chiamato un assioma, e i teoremi della teoria degli insiemi sono gli enunciati che seguono dagli assiomi per la logica di F1. Le prossime quattro sezioni danno gli assiomi in questo ordine:

1. estensionalità e separazione (Sezione 1.3);
2. coppia, unione e insieme delle parti (Sezione 1.4);
3. infinito e rimpiazzamento (Sezione 1.5);
4. fondazione e scelta (Sezione 1.6).

Gli oggetti della teoria sono insiemi e nient'altro. Non ci sono numeri, punti o funzioni che non siano insiemi. Il Capitolo 2 costruisce anche questi oggetti come insiemi. Questo rende la teoria piccola, e rende ogni oggetto di F1 un insieme i cui elementi sono insiemi, i cui elementi sono insiemi, e così via fino a $\emptyset$.

::: check chk:zfc-language
1. Scrivi $x \cap y = \emptyset$ come formula in $\in$ e $=$.
2. Scrivi «$x$ ha esattamente un elemento» come formula.
3. È $\{x : x \in x\}$ una classe? È un insieme? Dai un motivo per ogni risposta, usando l'assioma di fondazione della Sezione 1.6 per la seconda.
:::
