# Working on AttestationIntegrity

Keep integrity checks in `RepoIntegrity` and CLI behaviour in `RepoIntegrity.App`. Add regression cases in `RepoIntegrity.Test`.

Run these checks from the repository root.

```sh
nix develop -c dotnet build
nix develop -c dotnet test
```
