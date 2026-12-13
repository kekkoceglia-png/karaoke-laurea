# Karaoke di laurea: come metterlo online

La pagina è un unico file, `index.html`. Servono due cose: un database gratuito che condivida le prenotazioni tra i telefoni (Firebase) e un indirizzo web dove ospitare il file (GitHub Pages). Poi si genera il QR.

## 1. Crea il database (circa 5 minuti)
1. Vai su https://console.firebase.google.com e accedi con un account Google.
2. "Crea un progetto", nome ad esempio `karaoke-laurea`. Google Analytics non serve.
3. Nel menu a sinistra: Build → Realtime Database → Crea database. Posizione: Belgio (europe-west1). Scegli "Avvia in modalità bloccata".
4. Nella scheda "Regole" incolla queste e premi Pubblica:

```json
{
  "rules": {
    "karaoke": {
      ".read": true,
      "settings": { ".write": true },
      "items": {
        "$id": {
          ".write": true,
          ".validate": "!newData.exists() || (newData.child('name').isString() && newData.child('name').val().length <= 40 && newData.child('song').isString() && newData.child('song').val().length <= 80)"
        }
      },
      "comments": {
        ".write": true,
        "$cid": {
          ".validate": "newData.child('name').isString() && newData.child('name').val().length <= 40 && newData.child('text').isString() && newData.child('text').val().length <= 140"
        }
      }
    }
  }
}
```

5. Ingranaggio in alto → Impostazioni progetto → "Le tue app" → icona web `</>` → registra l'app (hosting non serve).
6. Copia il blocco `firebaseConfig` (apiKey, authDomain, databaseURL, ...) e mandalo a Claude, oppure incollalo in `index.html` al posto di `const FIREBASE_CONFIG = null;`.
   Questi valori non sono segreti: sono pensati per stare nelle pagine web.

## 2. Pubblica la pagina
Con GitHub collegato, Claude crea il repository e attiva GitHub Pages: l'indirizzo sarà tipo `https://<utente>.github.io/karaoke-laurea/`.

## 3. QR code
Claude genera il QR in PNG da stampare. Dalla pagina, nel pannello organizzatore, c'è anche "Mostra QR" e la "Modalità schermo" per la TV (scaletta grande + QR).

## Uso alla festa
- Invitati: inquadrano il QR, scrivono nome e canzone. Al massimo 2 prenotazioni in attesa per telefono. Possono annullare le proprie.
- Organizzatore: apri l'indirizzo con `#admin` in fondo, PIN di prova `2112`. Puoi spostare su/giù, mettere in cima, segnare "ha cantato", rimuovere, rimettere in coda, chiudere le prenotazioni.
- TV/proiettore: indirizzo con `#schermo` in fondo.

## Limiti da sapere
Il PIN protegge i pulsanti, non il database: un invitato esperto di informatica potrebbe in teoria modificare la scaletta. Per una festa va bene; se serve, si può aggiungere un login vero per l'organizzatore.
