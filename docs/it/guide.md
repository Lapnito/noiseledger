# NoiseLedger: Spectrum Analyzer - guida

Gestito dallo sviluppatore (lapnito.cz s.r.o.). Verificato sugli store il 2026-11-27.

Questa guida spiega come misurare un livello sonoro, registrare di notte ed esportare un report con NoiseLedger.

## Cosa mi serve per usare NoiseLedger?

Ti serve un iPhone o un telefono Android con NoiseLedger installato. L'app usa il microfono integrato del telefono, quindi ha bisogno dell'accesso al microfono. Non ti servono un account, un abbonamento o una connessione a internet.

## Come misuro quanto è rumorosa una stanza?

1. Installa NoiseLedger dallo store del tuo telefono. Vedi [Disponibilità](availability.md).
2. Apri l'app e consenti l'accesso al microfono.
3. Scegli la ponderazione in frequenza: A, C o Z. Il README dello sviluppatore consiglia la ponderazione A per reclami per rumore, rumore sul lavoro e domande sul sonno.
4. Scegli la risposta: FAST per rumori improvvisi, SLOW per suoni costanti come la ventilazione o il traffico lontano.
5. Leggi il valore in dB in tempo reale insieme a MIN, Leq e MAX.
6. Se compare l'avviso di saturazione, il microfono ha raggiunto il suo limite.

## Come rendo le letture più vicine a quelle di un vero fonometro?

1. Avvia la procedura guidata di calibrazione.
2. Regola finché la lettura non coincide con quella di un fonometro di riferimento.

Su iPhone, la descrizione dell'App Store indica profili di correzione integrati per circa 30 modelli di iPhone.

## Come registro il rumore durante la notte?

1. Avvia una registrazione notturna. La scheda di Google Play cita un preset per notti tranquille.
2. Imposta il timer di arresto automatico se vuoi che la registrazione si fermi da sola.
3. Dopo, trovi la registrazione nella cronologia del registro del rumore.

## Come esporto un report da usare come prova?

1. Apri la misurazione nella cronologia del registro del rumore.
2. Aggiungi tag, note o marcatori così la registrazione resta chiara anche dopo.
3. Esporta il report PDF di più pagine con il grafico, le statistiche e la tabella dei superamenti della soglia.
4. Oppure esporta CSV o PNG dal menu di condivisione standard del sistema.

## Come controllo l'esposizione al rumore sul lavoro?

1. Apri il dosimetro di rumore.
2. Scegli lo standard: NIOSH (85 dB, fattore di scambio di 3 dB) o OSHA (90 dB, 5 dB).
3. Leggi la dose in tempo reale in %, il TWA e il tempo stimato fino al limite giornaliero.

È un controllo informale, non una misurazione di conformità. Vedi [Limiti](limitations.md).

## Come elimino i miei dati?

Puoi cancellare tutti i dati in qualsiasi momento dalle Impostazioni, come indica la scheda di Google Play.

## Come misuro il rumore senza l'app?

Usa un fonometro tarato di Classe 1 o Classe 2. La scheda di Google Play lo consiglia per misurazioni con valore legale, di conformità sul lavoro o critiche per la sicurezza.
