# Lane Rush — istruzioni permanenti per Codex

## Baseline V1.0 (riferimento congelato)

- Repository di lavoro: https://github.com/pincopallo1004/lane-clash-game
- Upstream: https://github.com/kinglew/lane-clash-game
- Sorgenti originali: commit `6dbeea570a4c083d461018c9228418eeb6c6b284`, ramo `baseline-original`.
- Baseline Android: ramo `baseline-android-v1.0`.
- Ramo di sviluppo: `development`. Ogni nuova attività deve partire da questo ramo o da un suo ramo dedicato.
- Motore: Phaser 3.88.2; esbuild 0.25.9; JavaScript; Capacitor 7.6.9 per Android.
- Nessuna conversione Godot o sostituzione di asset senza richiesta esplicita.

## Evidenze della baseline

- Build APK: https://github.com/pincopallo1004/lane-clash-game/actions/runs/47458846423
  - commit del workflow: `129de0b3c40011a395e0ee8e4fa3e84a6a404fa6`
  - job apk: riuscito; 37 test passati, 0 falliti; firma APK v2, manifest e integrità ZIP verificati.
  - job screenshots: fallito per incompatibilità Playwright/Ubuntu 26.04, non per il gioco.
  - APK: `LaneRush_Phaser_Original.apk`; ID Android `com.pincopallo.lanerush.phaser`.
  - Artifact ZIP SHA-256: `86c7c78d3c497a855b5fbc3d434691c89cfe86deb4c081e4242722be2c04aa0d`.
  - Artifact temporaneo: scadenza 2026-12-06 01:05:32 UTC.
- Screenshot autentici: https://github.com/pincopallo1004/lane-clash-game/actions/runs/47459394806
  - workflow corretto su Ubuntu 24.04, job riuscito; artifact ID 15906682778.
  - Artifact ZIP SHA-256: `c1d71a3d3883612e0cb19451a87dd10bf82b99b71cd1c982f4d108d77a772c52`.
  - Scadenza 2026-12-06 01:09:49 UTC.
- Il render illustrativo IA non è evidenza della grafica reale.
- Installazione e gameplay sullo smartphone non ancora confermati.
- Licenza del gioco e dei suoi asset non dichiarata/verificata: non distribuire o commercializzare il gioco e non procedere con derivazioni per cui mancano i diritti, prima di chiarire l'autorizzazione. La licenza MIT di Phaser non copre il gioco.

## Regole di sviluppo

1. Non modificare, riscrivere, cancellare o spostare i rami `baseline-original` e `baseline-android-v1.0`. Non usare force push. Non modificare main senza autorizzazione.
2. Lavorare per revisioni separate; prima di una modifica definire obiettivo, criteri di accettazione, impatto e rollback. Conservare il diff e il commit.
3. Applicare le Master Skill pertinenti (Aziendale, JavaScript/Web, Android, Game Development, Game Design, asset, audio, bilanciamento, performance, QA, CI/CD, ambiente e validazione), usando i documenti originali forniti quando disponibili. Non ricostruire o dichiarare acquisite skill non effettivamente disponibili.
4. Preservare per default i sei livelli, gate, diramazioni, boss, touch, progressione, asset originali e funzionamento offline. Modificare soltanto ciò che è richiesto. Obiettivo futuro: zombie e mech futuristici, qualità grafica almeno 8/10.
5. Eseguire `npm ci`, `npm test`, `npm run build` prima e dopo le modifiche; aggiungere test per le nuove funzionalità. Conservare evidenze delle regressioni, test visuali con schermate reali e verifica di avvio Android.
6. I workflow originali fissano il checkout allo SHA upstream per riprodurre la baseline. Per le revisioni creare un workflow separato che compili ESATTAMENTE lo SHA della nuova revisione; non presentare una build del vecchio SHA come nuova versione.
7. Pipeline esclusivamente cloud (Codex + GitHub Actions); niente PC locale. Verificare manifest, firma, integrità e asset inclusi; consegnare APK e SHA-256 con versione e commit. La chiave debug generata dal runner non è una firma di rilascio persistente: per aggiornamenti installabili senza disinstallazione predisporre una firma stabile gestita con segreti, mai in chiaro nel repository.
8. Sigillare una nuova revisione soltanto dopo esito positivo dei controlli pertinenti e approvazione utente; riportare con precisione eventuali test non eseguiti. Non inventare esecuzioni o risultati.
