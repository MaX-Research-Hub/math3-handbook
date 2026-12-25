---
title: Infinito e rimpiazzamento
source: content/F3-set-theory/01-paradoxes-axioms/05-zfc-infinity-replacement.md
source_hash: "7d1cc682"
translator: agent
reviewed_by: ""
---

Ogni insieme che gli assiomi delle Sezioni 1.3 e 1.4 producono da $\emptyset$ è finito. La coppia, l'unione e l'insieme delle parti portano insiemi finiti a insiemi finiti, e la separazione rende gli insiemi più piccoli. Quindi nessuno di questi assiomi produce un insieme infinito, e la Sezione 1.7 mostra che non possono farlo. Questa sezione aggiunge due assiomi. L'assioma dell'infinito ne produce uno infinito. L'assioma di rimpiazzamento produce l'immagine di un insieme mediante una qualsiasi funzione definita da una formula.

## Insiemi induttivi e infinito

Per un insieme $x$, sia $S(x) = x \cup \{x\}$, il *successore* di $x$. È un insieme per la coppia e l'unione. Da $\emptyset$ il successore genera
$$ \emptyset, \quad S(\emptyset) = \{\emptyset\}, \quad S(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}, \quad \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}, \quad \dots $$
Questi insiemi hanno $0, 1, 2, 3, \dots$ elementi. Il Capitolo 2 li identifica con i numeri naturali $0, 1, 2, 3, \dots$, con $n + 1 = S(n)$.

::: definition def:zfc-inductive (Insieme induttivo)
Un insieme $I$ è un **insieme induttivo** se $\emptyset \in I$ e $S(x) \in I$ per ogni $x \in I$.
:::

::: lean def:zfc-inductive
:::

Un insieme induttivo contiene $\emptyset$, $S(\emptyset)$, $S(S(\emptyset))$, e così via. Questi insiemi sono tutti diversi (@exr:zfc-successors-differ), quindi un insieme induttivo è infinito. Nessuno degli assiomi visti finora dice che ne esiste uno.

::: definition def:zfc-infinity (Assioma dell'infinito)
L'**assioma dell'infinito** afferma che esiste un insieme induttivo:
$$ \exists I \, \bigl( \emptyset \in I \wedge \forall x \, (x \in I \to S(x) \in I) \bigr) . $$
:::

::: lean def:zfc-infinity
:::

Nella formula, $\emptyset \in I$ sta per $\exists e \, (e \in I \wedge \forall z \, \neg (z \in e))$, e $S(x) \in I$ per una formula dello stesso tipo. Un insieme induttivo può avere più elementi degli insiemi $\emptyset, S(\emptyset), \dots$. L'insieme induttivo minimo non ne ha altri. È l'intersezione di tutti gli insiemi induttivi, che è un insieme per la @prop:zfc-intersection-set: scegli un insieme induttivo $I$, e sia
$$ \omega = \{x \in I : x \in J \text{ per ogni insieme induttivo } J\} . $$
Il Capitolo 2 dimostra che $\omega$ è induttivo, che è contenuto in ogni insieme induttivo e che è l'insieme $\mathbb{N}$ di F1, con il suo principio di induzione. Qui ci serve solo la sua esistenza.

## Rimpiazzamento

Sia $A$ un insieme e $F$ una funzione di classe, data da una formula $\psi(x, y)$ tale che per ogni $x \in A$ esista esattamente un $y$ con $\psi(x, y)$. Scriviamo $F(x)$ per questo $y$. L'immagine $F[A] = \{F(x) : x \in A\}$ è un insieme? Gli assiomi visti finora non lo dicono. La separazione richiede un insieme che contenga tutti i valori $F(x)$, e nulla ne produce uno.

::: definition def:zfc-replacement (Schema di assiomi di rimpiazzamento)
Lo **schema di assiomi di rimpiazzamento** ha un assioma per ogni formula $\psi(x, y, p_1, \dots, p_k)$ in cui $B$ non è libera. Esso afferma: per ogni $p_1, \dots, p_k$ e $A$, se ogni $x \in A$ ha esattamente un $y$ con $\psi(x, y, p_1, \dots, p_k)$, allora esiste un insieme $B$ che contiene questo $y$ per ogni $x \in A$.
:::

::: lean def:zfc-replacement
:::

Con la separazione, $B$ dà l'immagine $F[A] = \{y \in B : \exists x \in A \; \psi(x, y)\}$. Quindi il rimpiazzamento dice: l'immagine di un insieme tramite una funzione di classe è un insieme. Sostituisci ogni elemento $x$ di $A$ con $F(x)$ e il risultato è di nuovo un insieme. La @fig:zfc-replacement mostra lo schema.

::: figure fig:zfc-replacement {fig=f3-zfc-replacement width=0.9}
Rimpiazzamento. Una funzione di classe $F$, data da una formula, manda ogni elemento dell'insieme $A$, a sinistra, in un elemento della classe $\mathbf{V}$ a destra. I valori formano l'insieme $F[A]$, disegnato con un bordo. Due elementi di $A$ possono avere lo stesso valore, quindi $F[A]$ può avere meno elementi di $A$, ma mai più.
:::

::: example ex:zfc-replacement-tower (Un insieme che richiede il rimpiazzamento)
Sia $F(0) = \omega$ e $F(n + 1) = \mathcal{P}(F(n))$ per ogni $n \in \omega$. Per rimpiazzamento, l'immagine $\{\omega, \mathcal{P}(\omega), \mathcal{P}(\mathcal{P}(\omega)), \dots\}$ è un insieme, e la sua unione è un insieme più grande di ogni $\mathcal{P}^n(\omega)$. Per usare il rimpiazzamento serve una formula $\psi(n, y)$ che dica «$y = F(n)$». Il Capitolo 2 la scrive con il teorema di ricorsione: $y = F(n)$ quando esiste una funzione $f$ con dominio $S(n)$, $f(0) = \omega$, $f(k + 1) = \mathcal{P}(f(k))$ per ogni $k < n$, e $f(n) = y$. Senza rimpiazzamento, gli assiomi di Zermelo non dimostrano che questo insieme esista (@exr:zfc-fraenkel).
:::

Il rimpiazzamento è l'assioma a cui si riferisce la lettera F di ZFC. Contiene anche due assiomi precedenti.

::: proposition prop:zfc-replacement-separation (Separazione dal rimpiazzamento)
Ogni assioma di separazione segue dagli assiomi di rimpiazzamento e dall'esistenza di $\emptyset$.
:::

::: proof
Sia $A$ un insieme e $\varphi(x)$ una formula. Se nessun $x \in A$ soddisfa $\varphi$, allora $\{x \in A : \varphi(x)\} = \emptyset$. Altrimenti, fissa $a \in A$ con $\varphi(a)$, e sia
$$ \psi(x, y) \;=\; (\varphi(x) \wedge y = x) \vee (\neg \varphi(x) \wedge y = a) . $$
Per ogni $x \in A$ esiste esattamente un tale $y$: l'insieme $x$ stesso se $\varphi(x)$, e $a$ altrimenti. Quindi $\psi$ definisce una funzione di classe $F$ su $A$. La sua immagine $F[A]$ contiene ogni $x \in A$ con $\varphi(x)$, e il valore $a$, che soddisfa anch'esso $\varphi$. Non contiene nient'altro. Quindi $F[A] = \{x \in A : \varphi(x)\}$, e questo è un insieme per rimpiazzamento.
:::

::: lean prop:zfc-replacement-separation
:::

::: proposition prop:zfc-pairing-from-replacement (Coppia dal rimpiazzamento)
L'assioma della coppia segue dagli assiomi di rimpiazzamento e dell'insieme delle parti e dall'esistenza di $\emptyset$.
:::

::: proof
L'insieme $\mathcal{P}(\mathcal{P}(\emptyset)) = \{\emptyset, \{\emptyset\}\}$ ha due elementi. Siano $a$ e $b$ degli insiemi, e sia $\psi(x, y)$ la formula $(x = \emptyset \wedge y = a) \vee (x \ne \emptyset \wedge y = b)$. Definisce una funzione di classe su $\{\emptyset, \{\emptyset\}\}$ con valori $a$ e $b$, quindi per rimpiazzamento $\{a, b\}$ è un insieme.
:::

::: lean prop:zfc-pairing-from-replacement
:::

Quindi separazione e coppia non sono necessarie come assiomi una volta che si ha il rimpiazzamento. La maggior parte dei testi li mantiene, perché sono facili da usare e perché mostrano che cosa fa ogni parte della teoria. La @fig:zfc-axiom-map mostra quali assiomi dimostrano quali.

::: figure fig:zfc-axiom-map {fig=f3-zfc-axiom-map width=0.9}
Quali assiomi dimostrano quali. Una freccia da un gruppo di assiomi a un assioma indica che il gruppo lo dimostra. Il rimpiazzamento insieme all'insieme vuoto dimostra la separazione, e il rimpiazzamento insieme all'insieme delle parti dimostra la coppia. La separazione e un qualsiasi insieme dimostrano l'insieme vuoto. Infinito e unione non seguono dagli altri.
:::

::: check chk:zfc-infinity-replacement
1. Scrivi esplicitamente $S(S(S(\emptyset)))$ e conta i suoi elementi.
2. L'insieme $\{\emptyset, \{\emptyset\}\}$ è induttivo? Indica un motivo.
3. Sia $F(x) = \{x\}$. Quanto vale $F[\{\emptyset, \{\emptyset\}\}]$? Serve l'assioma di rimpiazzamento, o bastano gli assiomi della coppia e dell'unione?
:::
