---
title: Note
source: content/F3-set-theory/01-paradoxes-axioms/notes.md
source_hash: "5dbba6ae"
translator: agent
reviewed_by: ""
---

## Storia

Russell inviò il suo paradosso a Frege in una lettera di giugno 1902. La risposta di Frege ammette che il paradosso mina le fondamenta della sua aritmetica. Entrambe le lettere sono tradotte nella raccolta di fonti di van Heijenoort [@vanheijenoort1967]. Il libro contiene anche la lettera di Cantor a Dedekind del 1899. Lì Cantor distingue le molteplicità «coerenti», che sono insiemi, da quelle «incoerenti», i cui elementi non possono essere raccolti in un unico oggetto senza contraddizione. La risposta di Russell fu la teoria dei tipi del 1908 [@russell1908], antenata della teoria dei tipi di Lean.

Zermelo diede l'altra risposta. Nel 1904 dimostrò che ogni insieme può essere ben ordinato, con un esplicito ricorso all'assioma della scelta [@zermelo1904]. La dimostrazione suscitò critiche, e nel 1908 rispose con una lista di assiomi [@zermelo1908; @kanamori2012]: estensionalità, insiemi elementari, separazione, insieme delle parti, unione, scelta e infinito. Il suo assioma di separazione usava proprietà «definite», una nozione che non rese precisa. Nel 1922 Skolem propose di interpretarle come formule della logica del primo ordine, che è la forma della @def:zfc-separation [@kanamori2012].

Nel 1921 Fraenkel notò che gli assiomi di Zermelo non danno l'insieme $\{Z_0, \mathcal{P}(Z_0), \mathcal{P}(\mathcal{P}(Z_0)), \dots\}$, dove $Z_0$ è l'insieme infinito dell'assioma dell'infinito. Nel suo articolo del 1922 propose l'assioma di rimpiazzamento [@fraenkel1922]. Skolem segnalò la stessa lacuna nel 1922. Kanamori ricostruisce questa storia, e le lettere tra Fraenkel e Zermelo, nella sua rassegna sul rimpiazzamento [@kanamori2012]. L'@exr:zfc-fraenkel costruisce un modello degli assiomi di Zermelo in cui l'insieme manca.

Nel 1917 Mirimanoff chiamò un insieme ordinario quando ogni discesa lungo $\in$ è finita. Dimostrò che un insieme di insiemi ordinari è ordinario, e concluse che gli insiemi ordinari non formano un insieme [@mirimanoff1917] (@exr:zfc-mirimanoff). Descrisse anche quella che oggi chiamiamo la gerarchia cumulativa del Capitolo 10 [@kanamori2012]. Gli assiomi di Zermelo del 1930 furono i primi a includere sia il rimpiazzamento sia la fondazione, quindi la lista di ZFC nella @def:zfc-zfc è già riconoscibile lì [@zermelo1930; @kanamori2012].

La codifica di Ackermann degli insiemi ereditariamente finiti mediante numeri naturali proviene dal suo articolo del 1937 sulla coerenza della teoria degli insiemi [@ackermann1937].

## Dove porta questo capitolo

Il Capitolo 2 costruisce coppie ordinate, relazioni, funzioni e numeri naturali a partire dagli assiomi di questo capitolo, e dimostra che $\omega$ soddisfa l'induzione. I Capitoli da 3 a 5 usano il rimpiazzamento per costruire gli ordinali, e il Capitolo 4 trasforma la fondazione nel principio di induzione su $\in$. Il Capitolo 7 confronta l'assioma della scelta con i suoi equivalenti. Il Capitolo 10 costruisce la gerarchia cumulativa $V_\alpha$, di cui $\mathrm{HF}$ è lo stadio $V_\omega$, e mostra che ogni insieme ha un rango. Il Capitolo 11 ritorna a `ZFSet` e alla teoria dei tipi di Lean.

## Altri libri

*Naive Set Theory* di P. Halmos [@halmos1960] introduce gli assiomi uno alla volta nei primi capitoli, in uno stile informale. *Elements of Set Theory* di H. Enderton [@enderton1977] tratta gli stessi assiomi allo stesso livello di questo capitolo. *Set Theory* di K. Kunen [@kunen2011] presenta gli assiomi come formule della logica del primo ordine e prosegue con i loro modelli.
