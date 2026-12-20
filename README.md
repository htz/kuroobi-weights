# KUROOBI weights

Network weights for [KUROOBI](https://github.com/htz/kuroobi), a reversi
(Othello) engine. Each release holds the evaluation network, the endgame
network and a `manifest.json` with their sizes and SHA-256.

The app downloads them itself (Settings → Engine). To use them by hand,
put both files in one folder as `eval.zst` and `endgame.zst` and choose
that folder there.

Versions are `<format>.<release>`: a build reads one format and takes the
newest release of it.
