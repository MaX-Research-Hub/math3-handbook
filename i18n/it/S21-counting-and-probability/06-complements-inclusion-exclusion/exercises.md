---
title: Esercizi
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/exercises.md
source_hash: "a00f145f"
translator: agent
reviewed_by: ""
---

::: exercise exr:inx-codes {level=1}
Un codice ha 5 cifre, da 00000 a 99999. Quanti codici (a) contengono almeno uno 0, (b) contengono almeno una cifra pari, (c) non hanno tutte e cinque le cifre uguali?
:::

::: exercise exr:inx-committee {level=1}
Un club ha 8 donne e 6 uomini. Si sceglie un comitato di 5 membri. Quanti comitati (a) hanno almeno una donna, (b) hanno almeno una donna e almeno un uomo?
:::

::: exercise exr:inx-venn-fill {level=1}
Su 100 studenti, 45 studiano biologia, 38 studiano fisica e 15 studiano entrambe. Disegna il diagramma di Venn con il numero di studenti in ogni regione. Quanti studenti non studiano nessuna delle due materie? Quanti studiano fisica e non biologia?
:::

::: exercise exr:inx-divisible {level=1}
Quanti dei numeri da 1 a 500 sono divisibili per 3 o per 7? Quanti non sono divisibili né per 3 né per 7?
:::

::: exercise exr:inx-three-sets {level=1}
Gli insiemi $A$, $B$ e $C$ hanno $|A| = 20$, $|B| = 15$ e $|C| = 12$. Inoltre $|A \cap B| = 6$, $|A \cap C| = 5$, $|B \cap C| = 4$ e $|A \cap B \cap C| = 2$. Trova $|A \cup B \cup C|$.
:::

::: exercise exr:inx-d7 {level=1}
Usa il @thm:inx-derange per trovare $D_7$. Quale frazione delle permutazioni di 7 oggetti è formata da dismutazioni? Confronta il risultato con $\frac{1}{e}$.
:::

::: exercise exr:inx-lan {level=2}
Nel @pit:inx-double Lan ha trovato 999 600 mani, mentre il conteggio corretto è 886 656. Dimostra che il metodo di Lan conta ogni mano con esattamente $k$ assi $k$ volte. Usa la tabella della @sec:inx-complement per spiegare la differenza di 112 944.
:::

::: exercise exr:inx-dice {level=2}
Si lanciano tre dadi, rosso, bianco e blu. Dei $6^3 = 216$ esiti, quanti mostrano (a) almeno un 6, (b) almeno un 6 e almeno un 1?
:::

::: exercise exr:inx-row {level=2}
Sei persone, tra cui Anna e Bao, sono sedute in fila su 6 sedie. In quanti modi (a) Anna e Bao non sono sedute vicine, (b) Anna non è sulla prima sedia e Bao non è sull'ultima?
:::

::: exercise exr:inx-bits {level=2}
Una stringa di 8 bit è una stringa di 8 cifre, ciascuna 0 o 1. Quante stringhe di 8 bit contengono almeno due cifre pari a 1?
:::

::: exercise exr:inx-coprime {level=2}
Il numero 210 è $2 \cdot 3 \cdot 5 \cdot 7$. Quanti dei numeri da 1 a 210 non sono divisibili per nessuno tra 2, 3, 5 e 7? Usa il principio di inclusione-esclusione per quattro insiemi.
:::

::: exercise exr:inx-toys {level=2}
Si distribuiscono sei giocattoli diversi a 3 bambini, e ogni bambino può ricevere un numero qualsiasi di giocattoli. In quanti modi ogni bambino riceve almeno un giocattolo?
:::

::: exercise exr:inx-six-friends {level=2}
Sei amici giocano a Babbo Natale segreto. In quanti sorteggi esattamente 2 amici pescano il proprio nome? In quanti almeno un amico pesca il proprio nome?
:::

::: exercise exr:inx-recurrence {level=3}
Dimostra con un conteggio che $D_n = (n - 1)(D_{n-1} + D_{n-2})$ per $n \ge 3$. Verifica la regola con la tabella della @sec:inx-derange.
:::

::: exercise exr:inx-exactly-one {level=3}
Dimostra che il numero di elementi che appartengono a uno solo degli insiemi $A$, $B$ e $C$ è
$$ |A| + |B| + |C| - 2\left(|A \cap B| + |A \cap C| + |B \cap C|\right) + 3|A \cap B \cap C|. $$
:::

::: exercise exr:inx-squares-cubes {level=3}
Quanti dei numeri da 1 a 1000 non sono né un quadrato né un cubo di un numero intero?
:::

::: exercise exr:inx-couples {level=4}
Quattro coppie di coniugi si siedono in fila su 8 sedie. In quanti modi possono farlo senza che nessun marito sia seduto accanto alla propria moglie?
:::

::: exercise exr:inx-parity {level=4}
(a) Usa il @thm:inx-derange per dimostrare che $D_n = n D_{n-1} + (-1)^n$ per $n \ge 2$.

(b) Dimostra che $D_n$ è pari quando $n$ è dispari, e dispari quando $n$ è pari.
:::

## Parliamone

1. Il metodo di Lan nel @pit:inx-double sembra naturale, e molti commettono lo stesso errore. Perché «scegliere prima un asso» sembra sicuro? Come si può verificare un metodo di conteggio prima di fidarsene?
2. Quando il conteggio con il complementare è più facile di un conteggio diretto? Trova un problema in cui non lo è.
3. Nella dimostrazione del @thm:inx-three, contiamo quante volte viene contato ogni elemento. Spiega questa idea a un amico con i numeri da 1 a 30 e gli insiemi dei multipli di 2, 3 e 5.
4. Progetto. Gioca a Babbo Natale segreto con 5 carte più volte, oppure chiedi a ognuno, in una classe di 30, di mescolare 5 carte numerate e distribuirle in fila. Registra se qualche carta finisce al proprio posto. Confronta la frazione di distribuzioni in cui nessuna carta finisce al proprio posto con $\frac{44}{120} \approx 0.37$. Poi ripeti con 10 carte. La frazione cambia?
