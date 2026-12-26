---
title: Note
source: content/N10-dynamical-systems/08-symbolic-dynamics/notes.md
source_hash: "d341db37"
translator: agent
reviewed_by: ""
---

## Storia

Hadamard studiò le geodetiche delle superfici di curvatura negativa nel 1898 [@hadamard1898]. Tagliò una superficie di questo tipo in pezzi e descrisse una geodetica con l'elenco dei pezzi che attraversa. Geodetiche diverse hanno elenchi diversi, e poche regole sui simboli vicini descrivono gli elenchi possibili. Questa è la prima codifica di un sistema dinamico con successioni.

Morse e Hedlund trasformarono il metodo in una disciplina e le diedero il suo nome [@morse1938]. Il loro articolo del 1938 studia successioni di simboli per se stesse: successioni ricorrenti, la successione di Morse e il numero di blocchi di lunghezza $n$ che una successione contiene. L'articolo di Hedlund del 1969 [@hedlund1969] descrive le applicazioni continue di $\Sigma_N$ che commutano con lo shift. Ognuna è un codice a blocchi scorrevole, che calcola ogni simbolo dell'immagine a partire da una finestra limitata di simboli. Parry trovò la misura di entropia massima su uno shift di tipo finito, la misura che ora porta il suo nome [@parry1964].

Artin e Mazur definirono la funzione zeta di un'applicazione nel 1965 [@artin1965]. Dimostrarono che per un insieme denso di diffeomorfismi di una varietà compatta i numeri $N_n$ crescono al più in modo esponenziale. Perciò la serie dell'@eq:symb-zeta ha un raggio di convergenza positivo, e si chiese quando la funzione è razionale. Bowen e Lanford dimostrarono che è razionale per gli shift di tipo finito e non per tutti gli shift [@bowen1970].

Adler e Weiss trovarono le partizioni di Markov delle applicazioni del gatto [@adler1970]. Le usarono per dimostrare che due applicazioni di questo tipo del toro con la stessa entropia sono isomorfe come applicazioni che conservano la misura. Sinai e Bowen costruirono poi partizioni di Markov per ampie classi di applicazioni iperboliche, e gli shift di tipo finito ne divennero i modelli. Il libro di Lind e Marcus [@lind1995] tratta la teoria degli shift e il suo impiego nella codifica dei dati.

## Dove porta

Il Capitolo 9 trova lo shift a due lati dentro il ferro di cavallo di Smale e nell'applicazione di Hénon, con una codifica del tipo usato nella @sec:symb-logistic in due direzioni. Il Capitolo 10 definisce il caos con le proprietà dello shift dimostrate nel @thm:symb-shift, e chiama $\log \lambda$ del @thm:symb-growth l'entropia topologica. Le successioni di kneading del Capitolo 7 sono itinerari del punto critico dell'applicazione logistica, per $\mu \le 4$, dove nessun punto fugge.

## Altri libri

[@lind1995, Capitoli 1-4] tratta gli spazi shift, gli shift di tipo finito e i loro grafi, il teorema di Perron e Frobenius e l'entropia al livello di questo capitolo. I suoi capitoli successivi trattano la classificazione degli shift e la funzione zeta. [@devaney2003, Capitolo 1] presenta lo shift, la codifica della famiglia quadratica oltre $4$ e gli shift di tipo finito, con molti esercizi.

Mathlib ha una teoria generale degli shift [@mathlib2026]. In `SymbolicDynamics.FullShift`, una configurazione è un'applicazione `G → A` da un monoide a un alfabeto, e `shift g x` è la configurazione `fun h => x (g + h)`. Con `G = ℕ` questa è $\sigma^g$ sulle successioni a un lato, e con `G = ℤ` è lo shift a due lati. L'insieme `cylinder U x` fissa i valori su un insieme finito `U`, con `isOpen_cylinder` e `isClosed_cylinder` come nella @prop:symb-cylinders. Un `Subshift A G` è un insieme chiuso invariante per tutti gli shift. L'insieme `forbidden F` contiene le configurazioni che evitano un insieme di blocchi. Il costruttore `Subshift.ofForbidden` dà lo shift $X_F$ della @def:symb-sft. `AddAction.IsTopologicallyTransitive` è la transitività della @def:symb-transitive per un'azione. `cantorSet` è l'insieme di Cantor dei terzi centrali, con `isClosed_cantorSet` e `isCompact_cantorSet`. L'@exr:symb-lean usa `Matrix.trace`.
