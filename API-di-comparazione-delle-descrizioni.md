Le API di comparazione delle descrizioni sono:
* API per la segnalazione di un oggetto trovato
* API per la ricerca di un oggetto smarrito

# API per la segnalazione di un oggetto trovato
## Input
* Descrizione
* Aula (facoltativo)
* Data (facoltativo)
## Risultato
`JSON {
 _error_: true|false
 _users_: [User]
}`
* _error_ indica se l'inserimento è avvenuto con successo 
* _users_ è l'array di utenti che hanno superato il controllo sulla comparazione delle segnalazioni

# API per la ricerca di un oggetto smarrito
## Input
* Descrizione
* Aula (facoltativo)
* Data (facoltativo)
## Risultato
`JSON {
 _error_: true|false
 _user_: User
}`
* _error_ indica se l'inserimento è avvenuto con successo 
* _users_ è l'utente che ha segnalato di aver trovato l'oggetto cercato