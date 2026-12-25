---
title: La macchina
source: content/F5-computability/02-turing-machines/02-turm-machine.md
source_hash: "edf39ff2"
translator: agent
reviewed_by: ""
---

Questa sezione trasforma la macchina della @fig:turm-machine in una definizione. Definisce le configurazioni e le esecuzioni, come il Capitolo 1 ha fatto per le macchine a registri, e stabilisce quando una macchina calcola una funzione parziale. Alla fine confronta la macchina con quella di D12.

## Nastri, stati e transizioni

::: definition def:turm-machine (Macchina di Turing)
Una **macchina di Turing** $M$ è data da

1. un insieme finito $\Gamma$, l'alfabeto del nastro, che contiene un simbolo $\sqcup$, il simbolo vuoto;
2. un insieme finito $Q$ di stati, con uno stato iniziale $q_0 \in Q$;
3. una funzione parziale $\delta \colon Q \times \Gamma \rightharpoonup \Gamma \times \{ \mathrm{L}, \mathrm{R} \} \times Q$, la funzione di transizione.

L'alfabeto di ingresso è un insieme $\Sigma \subseteq \Gamma \setminus \{ \sqcup \}$. La macchina ha un nastro di celle numerate dagli interi, ciascuna contenente un simbolo di $\Gamma$, e una testina su una cella. Se $\delta(q, a) = (b, D, p)$, allora nello stato $q$ con $a$ sotto la testina, la macchina scrive $b$ in quella cella, sposta la testina di una cella a sinistra ($D = \mathrm{L}$) o a destra ($D = \mathrm{R}$) ed entra nello stato $p$. Dove $\delta(q, a)$ non è definita, la macchina si ferma.
:::

::: lean def:turm-machine
:::

Scriviamo una transizione $\delta(q, a) = (b, D, p)$ come una riga $q, a \mapsto b, D, p$, e la tabella di una macchina è l'elenco delle sue righe. La maggior parte delle macchine ha uno stato $h$ senza alcuna riga. Entrare in $h$ arresta la macchina, qualunque sia il simbolo sotto la testina, quindi $h$ funge da stato di arresto. Una macchina con $n$ stati e $m$ simboli ha al massimo $nm$ righe, quindi una macchina è un oggetto finito, come un programma a registri.

Il nastro non ha fine in nessuna delle due direzioni, ma a ogni istante solo un numero finito di celle contiene un simbolo diverso da $\sqcup$. Questa è la memoria illimitata che una macchina a registri ha nei suoi registri. Qui la memoria è una fila di celle con simboli di un insieme finito fisso, non poche celle con numeri di qualsiasi dimensione.

## Configurazioni ed esecuzioni

Un nastro è una funzione $\tau \colon \mathbb{Z} \to \Gamma$ con $\tau(i) = \sqcup$ per tutti gli $i$ tranne un numero finito.

::: definition def:turm-configuration (Configurazione, passo, esecuzione)
Sia $M$ una macchina di Turing.

1. Una **configurazione di una macchina di Turing** è una terna $(q, \tau, i)$: lo stato $q$, il nastro $\tau$ e la cella $i$ sotto la testina.
2. La configurazione è *in arresto* se $\delta(q, \tau(i))$ non è definita. Altrimenti, con $\delta(q, \tau(i)) = (b, D, p)$, un *passo* porta a $(p, \tau', i \pm 1)$, dove $\tau'$ è $\tau$ con $b$ nella cella $i$, e il segno è $-$ per $\mathrm{L}$ e $+$ per $\mathrm{R}$.
3. L'*esecuzione* di $M$ la parola $w = a_0 a_1 \cdots a_{n - 1}$ su $\Sigma \cup \{ \sqcup \}$ parte da $(q_0, \tau_w, 0)$, dove $\tau_w(j) = a_j$ per $0 \le j < n$ e $\tau_w(j) = \sqcup$ altrove. Essa compie passi finché può, e si ferma dopo $t$ passi se la configurazione dopo $t$ passi è in arresto. L'elenco delle sue configurazioni è la sua traccia.
:::

::: lean def:turm-configuration
:::

Una configurazione si scrive come una parola $u\,q\,v$. Qui $q$ è lo stato, e $v$ è il contenuto del nastro dalla testina fino all'ultima cella che non è vuota. La parola $u$ è il contenuto dalla prima cella non vuota alla cella a sinistra della testina. Quindi l'inizio su $1011$ è $q_0\,1011$, e $10\,q\,11$ dice che la testina è sul terzo simbolo. La parola $v$ inizia con il simbolo sotto la testina, anche quando quel simbolo è vuoto. Una configurazione è determinata dalla sua parola a meno di una traslazione del nastro, che non cambia nulla nell'esecuzione.

Come per l'esecuzione di un programma a registri, un'esecuzione è determinata dalla macchina e dall'ingresso, e può durare per sempre. Una macchina che torna a una configurazione non si ferma mai, per il ragionamento della @sec:rgm-machines. L'esecuzione è un algoritmo sulle configurazioni, realizzato dal pacchetto Go `examples/F5/tm`.

::: algorithm alg:turm-run (Eseguire una macchina di Turing)
1. ingresso: una macchina $M$, una parola $w$ e un limite $N$ sul numero di passi
2. $c \leftarrow (q_0, \tau_w, 0)$, $t \leftarrow 0$
3. finché $c$ non è in arresto: se $t = N$, fermarsi e segnalare che l'esecuzione non si è fermata dopo $N$ passi; altrimenti compiere un passo su $c$ e porre $t \leftarrow t + 1$
4. restituire $t$ e $c$
:::

Il pacchetto mantiene il nastro come una slice che cresce in entrambe le direzioni, e la sua funzione `Step` compie una transizione sul posto:

```go file=examples/F5/tm/tm.go region=step
a, ok := m.Delta[Key{c.State, c.Tape.Get(c.Head)}]
if !ok {
    return false
}
c.Tape.Set(c.Head, a.Write)
c.Head += int(a.Move)
c.State = a.Next
return true
```

## Una macchina che somma

La macchina Add ha alfabeto di ingresso $\{ 1 \}$ e alfabeto del nastro $\{ 1, \sqcup \}$. Sull'ingresso $1^x \sqcup 1^y$, due blocchi di $1$ con un simbolo vuoto tra loro, riempie il vuoto con un $1$, cammina fino alla fine, cancella l'ultimo $1$ e torna indietro. La sua tabella e la sua esecuzione su $11 \sqcup 1$ sono nella @fig:turm-trace. L'esecuzione passa sugli $x + y + 1$ simboli due volte e compie qualche passo per invertire la marcia, in tutto $2x + 2y + 4$ passi. L'@exr:turm-add-proof chiede la dimostrazione per conteggio.

::: figure fig:turm-trace {fig=f5-turm-trace width=1.0}
La macchina Add e la sua esecuzione su $11 \sqcup 1$, l'ingresso $2, 1$ in unario. A sinistra, le sette righe della sua tabella. A destra, le configurazioni $u\,q\,v$ dopo $0, 1, \dots, 10$ passi, con lo stato in grassetto immediatamente a sinistra del simbolo sotto la testina. L'esecuzione si ferma in $h$ dopo $10 = 2 \cdot 2 + 2 \cdot 1 + 4$ passi, con la testina sul primo simbolo di $111$.
:::

## Calcolare una funzione

Una macchina di Turing legge e scrive parole. Per calcolare una funzione su numeri deve scrivere i numeri come parole, e il modo più semplice è l'unario: il numero $x$ è la parola $1^x$ di $x$ uni.

::: definition def:turm-computable (Funzione calcolabile da macchina di Turing)
Sia $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ una funzione parziale. Una macchina di Turing $M$ con $1 \in \Sigma$ *calcola* $f$ se per ogni $x_1, \dots, x_k$, l'esecuzione di $M$ sulla parola $1^{x_1} \sqcup 1^{x_2} \sqcup \cdots \sqcup 1^{x_k}$

1. si ferma esattamente quando $f(x_1, \dots, x_k) \downarrow$, e
2. in quel caso si ferma con $1^{f(x_1, \dots, x_k)}$ sul nastro dalla testina al primo simbolo vuoto alla sua destra, e con ogni altra cella vuota.

La funzione $f$ è **calcolabile da macchina di Turing** se qualche macchina di Turing la calcola. Allo stesso modo $M$ calcola una funzione parziale $g \colon \Sigma^* \rightharpoonup \Sigma^*$ se la sua esecuzione su $w$ si ferma esattamente quando $g(w) \downarrow$, e in quel caso con $g(w)$ dalla testina al primo simbolo vuoto e ogni altra cella vuota.
:::

::: lean def:turm-computable
:::

Quindi Add calcola la funzione $(x, y) \mapsto x + y$, ed è calcolabile da macchina di Turing. La condizione che ogni altra cella sia vuota impedisce a una macchina di lasciare lavoro provvisorio accanto alla risposta. Rende le macchine più facili da combinare: una macchina che calcola $g$ può essere avviata sull'uscita di una macchina che calcola $f$, e le due insieme calcolano $g \circ f$. La condizione costa poco, poiché una macchina può contrassegnare le celle che ha usato e cancellarle prima di fermarsi. Il pacchetto la verifica nella funzione `Output`.

I numeri possono anche essere scritti in binario, come parole su $\{ 0, 1 \}$, e la @sec:turm-examples lo fa. Se una funzione su $\mathbb{N}$ è calcolabile non dipende dalla scelta: una macchina converte dall'unario al binario e viceversa (@exr:turm-unary-binary). La scelta cambia il numero di passi, ed è il motivo per cui il Capitolo 14 usa il binario.

## La macchina di D12

D12 definisce una macchina di Turing per contare i passi (@def:npc-turing-machine), e differisce da quella qui in tre dettagli. Il suo nastro ha un estremo sinistro, la cella $0$, e un movimento a sinistra sulla cella $0$ mantiene la testina lì. La sua funzione di transizione è totale, e si ferma entrando in uno dei due stati $q_{\mathrm{acc}}$ e $q_{\mathrm{rej}}$, che danno la risposta sì o no. Essa decide insiemi di parole, mentre la macchina qui calcola funzioni. Nessuno di questi dettagli cambia ciò che è calcolabile. Una macchina con $\delta$ parziale diventa una con $\delta$ totale inviando ogni coppia mancante a uno stato di arresto. Le risposte sono parole $1$ e $0$ sul nastro. Il @thm:turm-one-way mostra che ogni tipo di nastro simula l'altro.

::: check chk:turm-machine
1. Scrivi le configurazioni dell'esecuzione di Add su $1 \sqcup$, l'ingresso $1, 0$. Quanti passi servono, e il conteggio è $2x + 2y + 4$?
2. Una macchina ha l'unica riga $q_0, \sqcup \mapsto \sqcup, \mathrm{R}, q_0$. Che cosa fa sulla parola vuota, e sulla parola $1$? Quale funzione di un argomento calcola?
3. Scrivi la configurazione in cui il nastro contiene $\sqcup 0 1 \sqcup \sqcup$ nelle celle $-1, \dots, 3$, la testina è sulla cella $2$ e lo stato è $q$.
:::
