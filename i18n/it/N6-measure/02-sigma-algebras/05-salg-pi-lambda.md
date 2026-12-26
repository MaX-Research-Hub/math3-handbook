---
title: π-sistemi e sistemi di Dynkin
source: content/N6-measure/02-sigma-algebras/05-salg-pi-lambda.md
source_hash: "9962a478"
translator: agent
reviewed_by: ""
---

Spesso conosciamo una misura solo su pochi insiemi, come gli intervalli, e vogliamo dimostrare che due misure sono uguali su tutto $\sigma(\mathcal{C})$. La famiglia degli insiemi dove due misure coincidono è chiusa rispetto ai complementari e alle unioni disgiunte, ma non sempre rispetto alle intersezioni. Questa sezione studia famiglie con queste regole di chiusura, prima su un insieme di quattro punti, e dimostra il teorema π-λ, il strumento principale per questioni di questo tipo.

## Un caso svolto

Sia $X = \{1, 2, 3, 4\}$ e $\mu = \delta_1 + \delta_3$, $\nu = \delta_2 + \delta_4$. Ogni misura assegna massa $1$ a ciascuno degli insiemi $\{1, 2\}$ e $\{2, 3\}$, e massa $2$ a $X$. Che cos'altro segue? Se due misure coincidono su un insieme $E$ e su $X$, con valori finiti, coincidono su $E^c$, poiché $\mu(E^c) = \mu(X) - \mu(E)$. Se coincidono su insiemi disgiunti $E$ e $F$, coincidono su $E \cup F$. Partendo da $\{1, 2\}$ e $\{2, 3\}$, queste due regole danno la famiglia
$$ \mathcal{D}_0 = \{\emptyset, \ X, \ \{1, 2\}, \ \{3, 4\}, \ \{2, 3\}, \ \{1, 4\}\} . $$
Le regole non producono altro: le uniche coppie disgiunte in $\mathcal{D}_0$ sono complementari a vicenda, con unione $X$, oppure contengono $\emptyset$. E $\mu$ e $\nu$ effettivamente coincidono su tutti e sei gli insiemi. Ma $\mu(\{1\}) = 1$ e $\nu(\{1\}) = 0$, quindi differiscono su $\sigma(\{1, 2\}, \{2, 3\})$, che è l'intero insieme delle parti, poiché gli atomi sono i quattro punti. La famiglia $\mathcal{D}_0$ non contiene l'intersezione $\{1, 2\} \cap \{2, 3\} = \{2\}$.

Aggiungi $\{2\}$ agli insiemi iniziali. Ora le misure devono coincidere anche su $\{2\}$, e poi su $\{1\} = \{1, 2\} \setminus \{2\}$, su $\{3\}$ e su $\{4\} = X \setminus \{1, 2, 3\}$, cioè su tutti gli insiemi. Con una famiglia chiusa rispetto alle intersezioni, le due regole raggiungono tutta la σ-algebra generata. Il resto di questa sezione dimostra che ciò accade sempre.

## Le due specie di famiglie

::: definition def:salg-pi-system (π-sistema)
Una famiglia $\mathcal{P}$ di sottoinsiemi di $X$ è un **π-sistema** se $A \cap B \in \mathcal{P}$ ogni volta che $A, B \in \mathcal{P}$.
:::

::: definition def:salg-dynkin (Sistema di Dynkin)
Una famiglia $\mathcal{D}$ di sottoinsiemi di $X$ è un **sistema di Dynkin** su $X$, chiamato anche λ-sistema, se

1. $X \in \mathcal{D}$;
2. $E^c \in \mathcal{D}$ ogni volta che $E \in \mathcal{D}$;
3. $\bigcup_{n=1}^\infty E_n \in \mathcal{D}$ ogni volta che $E_1, E_2, \dots \in \mathcal{D}$ sono disgiunti.
:::

Gli intervalli $(a, b]$ di $\mathbb{R}$ con l'insieme vuoto formano un π-sistema, e lo fanno anche le semirette $(-\infty, x]$. La famiglia $\mathcal{D}_0$ qui sopra è un sistema di Dynkin ma non un π-sistema. Ogni σ-algebra è entrambe le cose. Un sistema di Dynkin è chiuso rispetto alle differenze proprie: se $A \subseteq B$ sono in $\mathcal{D}$, allora $B^c$ e $A$ sono disgiunti, quindi $B^c \cup A \in \mathcal{D}$, e $B \setminus A = (B^c \cup A)^c \in \mathcal{D}$.

::: lemma lem:salg-pi-dynkin (Un sistema di Dynkin che è un π-sistema)
Un sistema di Dynkin che è un π-sistema è una σ-algebra.
:::

::: proof
Sia $\mathcal{D}$ entrambe le cose, e siano $E_1, E_2, \dots \in \mathcal{D}$. Gli insiemi $F_1 = E_1$ e $F_n = E_n \cap E_1^c \cap \dots \cap E_{n-1}^c$ appartengono a $\mathcal{D}$, per complementari e intersezioni. Sono disgiunti e hanno la stessa unione degli $E_n$, come nella dimostrazione della @prop:salg-subadditive. Quindi $\bigcup_n E_n = \bigcup_n F_n \in \mathcal{D}$.
:::

L'intersezione di sistemi di Dynkin è un sistema di Dynkin, per la dimostrazione del @lem:salg-intersection. Quindi ogni famiglia $\mathcal{C}$ è contenuta in un sistema di Dynkin minimo $d(\mathcal{C})$, l'intersezione di tutti i sistemi di Dynkin che la contengono. Nel caso svolto, $d(\{\{1, 2\}, \{2, 3\}\}) = \mathcal{D}_0$.

## Il teorema π-λ

::: theorem thm:salg-pi-lambda (Teorema π-λ)
Sia $\mathcal{P}$ un π-sistema e $\mathcal{D}$ un sistema di Dynkin su $X$ con $\mathcal{P} \subseteq \mathcal{D}$. Allora $\sigma(\mathcal{P}) \subseteq \mathcal{D}$. In particolare $d(\mathcal{P}) = \sigma(\mathcal{P})$.
:::

La dimostrazione mostra che $d(\mathcal{P})$ è un π-sistema, in due passaggi, come nella @fig:salg-pi-lambda. Allora $d(\mathcal{P})$ è una σ-algebra per il @lem:salg-pi-dynkin.

::: figure fig:salg-pi-lambda {fig=n6-salg-pi-lambda width=0.95}
Le famiglie nella dimostrazione del teorema π-λ. Il π-sistema $\mathcal{P}$ è contenuto nel sistema di Dynkin minimo $d(\mathcal{P})$, che è contenuto in ogni sistema di Dynkin $\mathcal{D}$ che contiene $\mathcal{P}$. Due passaggi mostrano che $d(\mathcal{P})$ è chiuso rispetto alle intersezioni, quindi è una σ-algebra, e allora coincide con $\sigma(\mathcal{P})$.
:::

::: proof
Scrivi $d = d(\mathcal{P})$.

Passo 1. Fissa $B \in \mathcal{P}$ e sia $\mathcal{D}_B$ la famiglia degli insiemi $A$ tali che $A \cap B \in d$. Contiene $\mathcal{P}$, poiché $\mathcal{P}$ è un π-sistema. È un sistema di Dynkin. Intanto, $X \cap B = B \in d$. Poi, se $A \in \mathcal{D}_B$, allora $A^c \cap B = B \setminus (A \cap B)$ è una differenza propria di due elementi di $d$, quindi appartiene a $d$. Infine, se gli $A_n \in \mathcal{D}_B$ sono disgiunti, allora $\left(\bigcup_n A_n\right) \cap B = \bigcup_n (A_n \cap B)$ è un'unione disgiunta di elementi di $d$. Poiché $d$ è il sistema di Dynkin minimo che contiene $\mathcal{P}$, si ottiene $d \subseteq \mathcal{D}_B$. Quindi $A \cap B \in d$ per ogni $A \in d$ e $B \in \mathcal{P}$.

Passo 2. Fissa $A \in d$ e sia $\mathcal{D}^A$ la famiglia degli insiemi $C$ tali che $C \cap A \in d$. Per il passo 1 contiene $\mathcal{P}$. Il ragionamento del passo 1, con $A$ al posto di $B$, mostra che è un sistema di Dynkin. Quindi $d \subseteq \mathcal{D}^A$, cioè $C \cap A \in d$ per ogni $A, C \in d$.

Dunque $d$ è un π-sistema, e una σ-algebra per il @lem:salg-pi-dynkin. Contiene $\mathcal{P}$, quindi $\sigma(\mathcal{P}) \subseteq d \subseteq \mathcal{D}$. Poiché $\sigma(\mathcal{P})$ è a sua volta un sistema di Dynkin che contiene $\mathcal{P}$, vale anche $d \subseteq \sigma(\mathcal{P})$.
:::

Il **teorema π-λ** viene usato secondo uno schema. Per dimostrare che tutti gli insiemi di $\sigma(\mathcal{P})$ hanno una certa proprietà, mostra che gli insiemi con quella proprietà formano un sistema di Dynkin e che gli insiemi di un π-sistema $\mathcal{P}$ la possiedono. La prima parte è di solito facile, poiché i complementari e le unioni disgiunte si comportano bene rispetto alle misure. La sezione seguente usa questo schema per l'unicità delle misure, e capitoli successivi, come il Capitolo 7 sui prodotti, lo riprendono.

## Controllare una famiglia finita

Su un insieme finito, le unioni disgiunte numerabili sono unioni finite, e un'unione finita di insiemi disgiunti si può costruire due insiemi alla volta. Quindi una famiglia su un insieme finito che contiene $X$ ed è chiusa rispetto ai complementari è un sistema di Dynkin quando è chiusa rispetto alle unioni di due elementi disgiunti. È un'algebra, e quindi una σ-algebra, quando è chiusa rispetto alle unioni di due elementi qualsiasi.

::: algorithm alg:salg-classify (Quali regole di chiusura soddisfa una famiglia finita)
1. data una famiglia $\mathcal{F}$ di sottoinsiemi di un insieme finito $X$
2. per ogni coppia $A, B$ in $\mathcal{F}$, verifica se $A^c$, $A \cap B$ e $A \cup B$ appartengono a $\mathcal{F}$
3. $\mathcal{F}$ è un π-sistema se passano tutte le intersezioni
4. $\mathcal{F}$ è un sistema di Dynkin se $X \in \mathcal{F}$ e passano tutti i complementari, e passano tutte le unioni con $A \cap B = \emptyset$
5. $\mathcal{F}$ è una σ-algebra se $X \in \mathcal{F}$ e passano tutti i complementari e tutte le unioni
:::

```go file=examples/N6/sigma/sigma.go region=classify
pi, compl, disj, union := true, true, true, true
for a := range in {
    if !in[full&^a] {
        compl = false
    }
    for b := range in {
        if !in[a&b] {
            pi = false
        }
        if !in[a|b] {
            union = false
            if a&b == 0 {
                disj = false
            }
        }
    }
}
dynkin := in[full] && compl && disj
algebra := in[full] && compl && union
```

Il test del pacchetto verifica che $\mathcal{D}_0$ è un sistema di Dynkin e non un π-sistema, e che $\sigma(\{1, 2\}, \{2, 3\})$ ha $16$ elementi. Con $m$ elementi il test costa $m^2$ ricerche.

::: check chk:salg-pi-lambda
1. La famiglia degli intervalli $[a, b]$ di $\mathbb{R}$ con $a \le b$ è un π-sistema? Aggiungi un insieme per renderlo tale.
2. Sia $X = \{1, 2, 3, 4\}$. Trova $d(\{\{1, 2\}, \{1, 3\}\})$ e verifica che non è una σ-algebra.
3. Dimostra che un sistema di Dynkin chiuso rispetto alle unioni di due elementi è una σ-algebra.
:::
