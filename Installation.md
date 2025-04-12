## Prérequis

- [Rust](https://www.rust-lang.org/tools/install) (édition 2024)
- [Cargo](https://doc.rust-lang.org/cargo/getting-started/installation.html)

## Compilation et exécution

Je vous recommande vivement de compiler le projet en mode release, sans quoi le framerate sera très mauvais.

```bash
# Cloner le dépôt
git clone https://github.com/votre-utilisateur/mars-mechanica.git
cd mars-mechanica

# Compiler et exécuter en mode développement
cargo run

# Compiler en mode release pour de meilleures performances
cargo build --release
./target/release/mars-mechanica
```