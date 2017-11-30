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

# API per la segnalazione di un oggetto trovato
## POST /issues/found
* descrizione
  * Tipo: String
  * Descrizione testuale dell'oggetto trovato.
* aula (facoltativo)
  * Tipo: String
  * Aula nella quale l'oggetto è stato ritrovato
* data (facoltativo)
  * Tipo: Date
  * Data dello ritrovamento.
## Risultato
JSON {<br/>
 _error_: true|false,<br/>
 _issue_: issueid<br/>
}
* _error_ indica se l'inserimento è avvenuto con successo 
* _issue_ è l'id della issue appena inserita

# API per la segnalazione di un oggetto smarrito
## POST /issues/search
* descrizione
  * Tipo: String
  * Descrizione testuale dell'oggetto smarrito.
* aula (facoltativo)
  * Tipo: String
  * Aula nella quale l'oggetto è stato smarrito
* data (facoltativo)
  * Tipo: Date
  * Data dello smarrimento.
## Risultato
JSON {<br/>
 _error_: true|false,<br/>
 _issue_: issueid<br/>
}
* _error_ indica se l'inserimento è avvenuto con successo 
* _issue_ è l'id della issue appena inserita

# API per la ricerca di segnalazioni corrispondenti alla issue appena inserita
## GET /issues/:issueid
* issueid
  * Tipo: Object_id
  * Id della issue appena inserita, della quale voglio trovare risultati simili
## Risultato
JSON {<br/>
 _error_: true|false,<br/>
 _issues_: [Issue]<br/>
}
* _error_ indica se l'inserimento è avvenuto con successo 
* _issues_ è l'array di issue che più corrispondono alla ricerca appena effettuata. Può essere vuoto.