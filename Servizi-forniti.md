I servizi forniti dall'applicazione sono:
* API per la segnalazione di un oggetto trovato
* API per la ricerca di un oggetto smarrito

# Data Types
## Issue: JSON
* description
  * Tipo: String
  * Descrizione testuale della issue.
* type
  * Tipo: enum {'searching'|'found'}
  * Rappresentano il tipo di segnalazione: 'searching' per la segnalazione di un oggetto smarrito, 'found' per un oggetto trovato.
* room
  * Tipo: String | null
  * Aula nella quale l'oggetto è stato smarrito/ritrovato
* time
  * Tipo: Date | null
  * Data dello smarrimento/ritrovamento.
* inserted
  * Tipo: Date
  * Data dell'inserimento nel sistema.
* author
  * Tipo: User (vedi sotto)
  * Autore della segnalazione
## User: JSON
To be defined.. Waiting for Dalla

# API per la segnalazione di un oggetto trovato o smarrito
## POST /issues
* descrizione
  * Tipo: String
  * Descrizione testuale dell'oggetto smarrito o trovato.
* tipo
  * Tipo: enum {'searching'|'found'}
  * Rappresentano il tipo di segnalazione: 'searching' per la segnalazione di un oggetto smarrito, 'found' per un oggetto trovato.
* aula (facoltativo)
  * Tipo: String
  * Aula nella quale l'oggetto è stato smarrito/ritrovato
* data (facoltativo)
  * Tipo: Date
  * Data dello smarrimento/ritrovamento.
## Risultato
JSON {<br/>
 _error_: true|false,<br/>
 _issues_: [Issue]<br/>
}
* _error_ indica se l'inserimento è avvenuto con successo 
* _issues_ è l'array di issue che più corrispondono alla segnalazione appena effettuata. Può essere vuoto.

# API per la ricerca di un oggetto smarrito
## GET /issues
* descrizione
  * Tipo: String
  * Descrizione testuale dell'oggetto smarrito o trovato.
* aula (facoltativo)
  * Tipo: String
  * Aula nella quale l'oggetto è stato smarrito/ritrovato
* data (facoltativo)
  * Tipo: Date
  * Data dello smarrimento/ritrovamento.
## Risultato
JSON {<br/>
 _error_: true|false,<br/>
 _issues_: [Issue]<br/>
}
* _error_ indica se l'inserimento è avvenuto con successo 
* _issues_ è l'array di issue che più corrispondono alla ricerca appena effettuata. Può essere vuoto.