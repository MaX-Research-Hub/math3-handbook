---
title: Il teorema di Sard
source: content/G9-differential-topology/01-sard-theorem/index.md
source_hash: "23d4048a"
translator: agent
reviewed_by: ""
---

Una funzione può crescere se la sua derivata è zero? Su un intervallo non può. Ma supponi che la derivata sia zero solo nei punti di un insieme $A$ pieno di buchi. La funzione della @fig:msrd-opening sale da $0$ a $1$. La sua derivata è continua ed è $0$ in ogni punto dell'insieme $C$ sotto il grafico. Su $C$ la funzione assume un numero non numerabile di valori.

::: figure fig:msrd-opening {fig=g9-msrd-opening width=0.95}
Una funzione $g$ di classe $C^1$ e un insieme $C$ di lunghezza $0$. La derivata $g'$ è $0$ in ogni punto di $C$, e $g$ cresce nei buchi di $C$. I valori di $g$ su $C$ formano l'insieme di Cantor dei terzi medi $K$ sull'asse verticale.
:::

Quanto può essere grande l'insieme di questi valori? Sulla retta ha lunghezza $0$. Sul piano esiste una funzione di classe $C^1$ la cui derivata è $0$ su un insieme con un intero intervallo di valori. Una funzione di classe $C^2$ non può farlo.

G4 ha dimostrato il teorema di Sard per applicazioni lisce. Questo capitolo determina il numero esatto di derivate necessarie al teorema. Poi usa la versione liscia del teorema in due modi. La controimmagine di un valore regolare è una varietà con bordo quando il dominio ha un bordo. E ogni varietà, compatta o meno, è un sottoinsieme chiuso di uno spazio euclideo. Il resto del libro usa tutti e due i risultati.

## Obiettivi

Dopo questo capitolo potrai:

- trovare i punti critici e i valori critici di un'applicazione, a mano e con un calcolatore;
- dire quante derivate richiede il teorema di Sard per un'applicazione da dimensione $m$ a dimensione $n$, e dimostrarlo;
- decomporre un insieme in pezzi lungo i quali tutte le funzioni che vi si annullano sono piatte;
- costruire una funzione di classe $C^1$ i cui valori critici contengano un intervallo;
- decidere quando un insieme di livello o di sottolivello è una varietà con bordo;
- trovare per una varietà non compatta un embedding in $\mathbb{R}^{2n+1}$ con immagine chiusa.

## Prerequisiti

Da G4 servono i valori regolari e gli insiemi di livello (@def:sie-regular-value, @thm:sie-regular-level-set), le varietà con bordo (@def:smf-manifold-with-boundary) e il Capitolo 4: misura nulla, [[sard-theorem|teorema di Sard]] per applicazioni lisce, [[bump-function|funzioni a gobba]] e [[exhaustion-function|funzioni di esaurimento]]. Da N2 servono il teorema della funzione inversa e il teorema della funzione implicita per applicazioni di classe $C^k$ (@thm:inverse-function, @rem:inv-ck, @thm:implicit-function). L'[[cantor-set|insieme di Cantor]] dei terzi medi è in N3, Sezione 4.7. Puoi leggere la @sec:msrd-boundary e la @sec:msrd-whitney senza quelle che vanno dalla @sec:msrd-small-sets alla @sec:msrd-sharp.
