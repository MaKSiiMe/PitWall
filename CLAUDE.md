# PitWall : règles pour Claude Code

Contrôleur Rust du serveur dédié Trackmania 2020. Architecture : `docs/ARCHITECTURE.md` ;
guide : `docs/GUIDE.fr.md`.

## Livraison
- Une branche par phase ou par correctif, petits commits atomiques, PR ouverte avec `gh`.
- Avant chaque push : `cargo fmt --check`,
  `cargo clippy --workspace --all-targets --all-features -- -D warnings`,
  `cargo test --workspace --all-features`.
- Attendre la CI avec `gh pr checks <n> --watch` (`--json` ne renvoie rien ici), puis
  fusionner en **merge commit** (garde les commits atomiques), et suivre la release et
  la mise à jour de la branche `deploy`.
- Fusionner sur `main` redéploie le serveur : jamais pendant une cup ; dire à l'avance
  quand la fusion recrée un conteneur. `[skip deploy]` dans le message du commit de
  tête (sujet du merge commit compris) laisse le serveur tranquille.
- Brief en plusieurs phases : s'arrêter à la fin de chaque phase avec un résumé (ce qui
  a changé, comment tester, risques).

## Code
- Ne jamais supposer le protocole Nadeo de mémoire : vérifier la doc en ligne et
  signaler les incertitudes.
- Erreurs typées (`thiserror`), pas d'`unwrap` hors des tests, logs avec `tracing`,
  aucun identifiant en dur.
- Pas de dépendance lourde sans justification. Ne jamais retirer une fonction : la
  désactiver par configuration.
- Documentation en français.
- En jeu, seuls l'ASCII, les lettres latines et `●○▲▼«»·…—` s'affichent (pas `✕ ▶ ▾ ▸`).

## Secrets
- Le `.env` local référence `${TM_MASTERSERVER_*}` pour les `PITWALL_NADEO__*` : les
  déplier au chargement dans un script, et n'en afficher jamais les lignes.
