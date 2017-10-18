## Creazione di un sistema a livello universitario per la segnalazione e la ricerca di oggetti smarriti.
Il sistema consente agli utenti (importati dal database universitario o registrati direttamente dal sito?) di segnalare il ritrovamento di un oggetto smarrito, o di ricercare un proprio oggetto smarrito.
Verrà utilizzato da studenti, docenti, ricercatori e dipendenti dell'università, i quali, anzichè appoggiarsi alla classica "portineria", possono usufruire di questo sistema per ricercare/segnalare un oggetto smarrito, e successivamente per mettersi in contatto con chi l'ha ritrovato.

### Mockup 
https://drive.google.com/file/d/0B7oJsdQbXM-oS1RiSmJzcER0SWc/view?usp=sharing

### Organizzazione
Gruppo di 4 persone:
* Nicolò Pomini (Matricola 180058) - Backend developer
* Ivan Martini (Matricola 180087) - Frontend developer
* Damiano Clementel (Matricola 178708) - Backend developer
* Damiano Dallapiccola (Matricola 178307) - Frontend developer  

**Release e stories**  
Programma di 2 release, la prima con le funzionalità di base (login, segnalazione di un oggetto smarrito e ricerca), la seconda con funzionalità avanzate (ricerca tramite immagine, chat tra utenti per mettere in contatto chi ricerca con chi segnala, bot con servizi di messaggistica, come Telegram o Messenger). Per ulteriori informazioni sulle storie vedere Waffle (https://waffle.io/nicolopomini/Lost-Found).  

**Comunicazione**  
Utilizzo di un gruppo Telegram per la comunicazione tra i componenti del gruppo.  

**Branching strategy**  
* Branch master che conterrà le due release del software.
* Branch sviluppo, sul quale verranno effettuati i merge tra i brach periferici e sul quale testeremo i moduli del software
* Branch frontend 
* Branch backend


### Componenti / Architettura
Il sistema utilizzerà i seguenti servizi:
* API universitarie(?) per la gestione degli utenti. 
* API di analisi di linguaggio naturale (es. Google Cloud Natural Language)
* API di confronto di immagini
* API di servizi di messaggistica (es. Telegram)

Il sistema fornirà i seguenti servizi:
* API per segnalare un oggetto smarrito
* API per ricercare un oggetto smarrito

Utilizzo di un database relazionale per il salvataggio delle segnalazioni e delle ricerche
