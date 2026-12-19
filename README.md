# Statistiche Calcio · pagina web

Spazio web in sola lettura per le statistiche pubblicate dall'app Android **Statistiche Calcio**.

- `index.html` è la pagina che mostra le statistiche.
- La cartella `dati/` contiene un file per ogni squadra pubblicata, **cifrato** (AES-GCM a 256 bit).
  La chiave per leggerlo sta solo nel link condiviso dall'app, dopo il simbolo `#`, e non arriva mai a GitHub:
  senza il link i file non si possono leggere.
- I file vengono scritti dall'app (Stampa ed esporta › Pagina web) con un codice di accesso personale
  limitato a questo repository. Non vanno modificati a mano.

La pagina è servita da GitHub Pages (ramo `main`, cartella principale).
