---
title: Esercizi
source: content/D11-olympiad-combinatorics/03-monovariants/exercises.md
source_hash: "8b433a7b"
translator: agent
reviewed_by: ""
---

::: exercise exr:mono-ht {level=1}
Una fila di monete mostra H e T. Una mossa sceglie due monete vicine che mostrano H poi T, da sinistra a destra, e le gira entrambe, così che HT diventa TH. Dimostra che il processo si ferma e che il numero di mosse non dipende dalle scelte.
:::

::: exercise exr:mono-signs-run {level=1}
Esegui il processo dei segni della Sezione 1 sulla tabella con le righe $2, -3, 1$ e $-1, -1, 1$. Scegli una riga con somma negativa quando ce n'è una, altrimenti una colonna. Scrivi il totale dopo ogni mossa e confronta il numero di mosse con la stima della @prop:mono-signs.
:::

::: exercise exr:mono-pentagon-run {level=1}
Esegui il processo del pentagono da $-1, 0, 0, 2, 0$, scegliendo sempre il primo numero negativo. Scrivi $f$ dopo ogni passo e verifica che ogni passo lo riduce di $2 \lvert y \rvert S$.
:::

::: exercise exr:mono-bag-which {level=1}
Nel sacco della Sezione 4, quali di queste quantità non crescono mai: il numero di palline, la somma delle etichette, il numero di palline con etichetta 3, la lista $(c_3, c_2, c_1)$ nell'ordine lessicografico? Quali di esse diminuiscono a ogni mossa?
:::

::: exercise exr:mono-conway-rows {level=1}
Calcola il peso del semipiano sotto la linea quando il bersaglio si trova nella riga 4, nella riga 3, nella riga 2 e nella riga 1. Spiega perché la dimostrazione della @prop:mono-conway non dice niente su queste righe.
:::

::: exercise exr:mono-parliament {level=2}
In un parlamento ogni membro ha al massimo tre nemici, e l'ostilità è reciproca. Dimostra che i membri possono essere divisi in due assemblee in modo che ogni membro abbia al massimo un nemico nella stessa assemblea. (Conta le coppie di nemici nella stessa assemblea.)
:::

::: exercise exr:mono-sort-any {level=2}
Una fila contiene i numeri $1, \dots, n$ in un certo ordine. Una mossa sceglie due posizioni qualsiasi $i < j$, non necessariamente vicine, con il numero maggiore in $i$, e scambia i due numeri. Dimostra che ogni mossa riduce il numero di inversioni e che quindi il processo si ferma.
:::

::: exercise exr:mono-gcd-lcm {level=2}
Una lavagna contiene un numero finito di interi positivi. Una mossa sceglie due numeri $a$ e $b$ sulla lavagna, nessuno dei quali divide l'altro, li cancella e scrive $\gcd(a, b)$ e $\operatorname{lcm}(a, b)$. Dimostra che il processo si ferma. (Guarda la somma dei numeri e il minimo comune multiplo dei numeri iniziali.)
:::

::: exercise exr:mono-lex-words {level=2}
Confronta le parole nelle lettere a e b prima per lunghezza, e parole della stessa lunghezza in ordine lessicografico. Dimostra che non esiste una catena infinita decrescente di parole in questo ordine. Poi dimostra che il processo «sostituisci un ba con ab» si ferma, partendo da ogni parola.
:::

::: exercise exr:mono-oslo-small {level=2}
Prendi $n = 2$ nel problema della Banca di Oslo. Elenca le sei file iniziali e per ogni $k$ da 1 a 4 stabilisci se ogni fila raggiunge due monete dello stesso tipo a sinistra. Confronta con la @prop:mono-oslo.
:::

::: exercise exr:mono-process-code {level=2 compute=true}
Modifica il programma examples/D11/process in modo che trovi, per ogni $n$ fino a 12, il valore massimo di $L$ e ogni configurazione iniziale che lo raggiunge. Poi esegui il processo del pentagono da ogni configurazione iniziale con elementi da $-4$ a $4$ e somma positiva, e trova la successione più lunga e le configurazioni iniziali che la producono.
:::

::: exercise exr:mono-lean {level=2 lean=true}
In Lean 4 con Mathlib, enuncia il @thm:mono-stops per una relazione `step` su un tipo di stati e una funzione `f` nei numeri naturali con `f t < f s` quando vale `step s t`. Dimostra che non esiste una funzione `s : ℕ → σ` con `step (s n) (s (n + 1))` per ogni `n`. Poi trova in Mathlib l'enunciato che afferma che l'ordine lessicografico sulle coppie di numeri naturali è ben fondato.
:::

::: exercise exr:mono-ngon {level=3}
Disponi interi con somma positiva $S$ sui vertici di un poligono con $m \ge 3$ vertici, e usa i passi del problema del pentagono. Un arco è una successione da $1$ a $m - 1$ vertici vicini. Sia $g$ la somma, su tutti gli archi, del valore assoluto della somma dei numeri sull'arco. Dimostra che un passo in un $y < 0$ riduce $g$ di $(S - y) - \lvert S + y \rvert \ge 2$, e concludi che il processo si ferma per ogni $m$.
:::

::: exercise exr:mono-ducci {level=3}
Quattro interi $a, b, c, d$ sono disposti lungo una circonferenza. Un passo li sostituisce con $\lvert a - b \rvert$, $\lvert b - c \rvert$, $\lvert c - d \rvert$, $\lvert d - a \rvert$. Dimostra che dopo un numero finito di passi tutti e quattro i numeri sono 0. (Dimostra che il numero massimo non aumenta mai e che dopo quattro passi tutti e quattro i numeri sono pari.)
:::

::: exercise exr:mono-bath-max {level=3}
Nel problema delle monete delle Olimpiadi Internazionali di Matematica 2019, dimostra che il valore massimo di $L(C)$ sulle configurazioni iniziali con $n$ monete è $n(n + 1)/2$, e che esattamente una configurazione iniziale lo raggiunge. Trova questa configurazione per $n = 5$ e $n = 6$.
:::

::: exercise exr:mono-signs-real {level=3}
Dimostra che il processo dei segni della Sezione 1 si ferma per ogni tabella di numeri reali. Concludi che per ogni tabella di numeri reali possiamo cambiare i segni di alcune righe e di alcune colonne in modo che ogni somma di riga e ogni somma di colonna sia almeno 0.
:::

::: exercise exr:mono-bulgarian {level=4 source=brandt1982}
Un mazzo di $n = 1 + 2 + \dots + k$ carte è suddiviso in mucchi. Una mossa prende una carta da ogni mucchio e mette queste carte insieme come un nuovo mucchio. Lo stato è la [[integer-partition|partizione]] di $n$ data dalle dimensioni dei mucchi. Dimostra che partendo da ogni configurazione iniziale, il processo raggiunge la partizione $k, k - 1, \dots, 1$ e vi resta.
:::

## Approfondimento

- Un invariante dice «mai», un monovariante dice «non per sempre». Prendi tre processi di questo capitolo e del Capitolo 2 e discuti con un amico quale tipo di quantità ciascuno richiedeva e perché.
- Il peso dei soldati di Conway è nato dal chiedere a una mossa di mantenere il peso fisso. Discuti altri problemi in cui la quantità giusta nasce dal chiedere a una singola mossa di mantenerla fissa.
- Insegna il pentagono a un amico che non l'ha visto. Fagli eseguire prima il processo da alcune configurazioni iniziali e chiedigli di indovinare una quantità che diminuisce. Poi mostra come la somma dei quadrati delle differenze emerge dal provare alcune congetture.
- Un piccolo progetto: scrivi un programma per il solitario bulgaro. Per ogni $n$ fino a 30, trova i cicli che il processo raggiunge e le loro lunghezze, e osserva che cosa succede quando $n$ non è della forma $1 + 2 + \dots + k$.
