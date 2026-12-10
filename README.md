Google `repo` manifests for the fabric stack. Each variant checks out a different set of repos.

| variant | `-m` file | repos |
|---|---|---|
| Steam Deck (default) | `default.xml` | backend, steamos |
| Steam Deck | `steamos.xml` | backend, steamos |
| Steam Frame | `frame.xml` | backend, steamos (aarch64 needs FEX, untested) |
| Mac | `mac.xml` | backend, the win64 Mac host harness |
| container | `container.xml` | backend, runtime (the bootc host repo joins once it is renamed) |

    repo init -u https://github.com/V-Sekai-fire/contract-manifest-fabric -m container.xml
    repo sync --current-branch main 

Rows follow branches (`main`), not SHA pins.

One exception: `4-entities/zone` (`V-Sekai-fire/entities-zone`) stays on its tag,
because that repo's `main` is a separate two-commit upload history, not the engine code.
