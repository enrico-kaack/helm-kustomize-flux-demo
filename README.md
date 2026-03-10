# Kubernetes Demo Repository (Kustomize, Helm & Flux)

Dieses Repository dient als Demonstration für die Verwendung moderner Kubernetes-Deployment-Tools: **Kustomize**, **Helm** und **Flux CD**. Es ist vollständig vorkonfiguriert, um in einer Devcontainer-Umgebung (wie GitHub Codespaces) sofort ausgeführt werden zu können.

## Enthaltene Tools

1. **Kustomize**: Ein Tool zur Anpassung von Kubernetes-Konfigurationen ohne Templates. Es ermöglicht es, eine Basis-Konfiguration (`base`) zu erstellen und diese für verschiedene Umgebungen (z.B. `dev`, `prod`) über sogenannte `overlays` anzupassen. Die Kustomize-Beispiele findest du im Ordner `kustomize/`.
2. **Helm**: Ein Paketmanager für Kubernetes. Helm verwendet Charts (Pakete), um komplexe Kubernetes-Anwendungen zu definieren, zu installieren und zu aktualisieren. Ein Beispiel-Chart wurde im Ordner `helm/` erstellt.
3. **Flux CD**: Ein Tool für GitOps in Kubernetes. Flux stellt sicher, dass der Zustand deines Kubernetes-Clusters mit der Konfiguration in einem Git-Repository übereinstimmt. Die Konfigurationsdateien für Flux befinden sich im Ordner `flux/`.

## Devcontainer / GitHub Codespaces

Dieses Projekt enthält eine Konfiguration (`.devcontainer/devcontainer.json`), die sicherstellt, dass alle benötigten Tools (kubectl, helm, kustomize, flux CLI) automatisch installiert werden.

### Wie man startet:

1. **GitHub Codespaces**: Klicke einfach auf den "Code" Button in GitHub, wechsle zum Tab "Codespaces" und erstelle einen neuen Codespace für dieses Repository. Nach wenigen Minuten hast du eine fertige Entwicklungsumgebung im Browser.
2. **VS Code Remote - Containers**: Wenn du lokal arbeitest, öffne das Projekt in VS Code. Wenn du die Erweiterung "Dev Containers" installiert hast, wird VS Code dich fragen, ob du das Projekt im Container öffnen möchtest.

## Instalaltion

Für Flux müssen die entsprechenden Flux Controller noch auf dem Cluster installiert sein. Dazu folgt man der Anleitung https://fluxcd.io/flux/installation/#dev-install:
```
flux install
```

## Verzeichnisstruktur

- `.devcontainer/`: Konfiguration für die Entwicklungsumgebung.
- `helm/`: Ein einfaches Helm-Chart als Beispiel.
- `kustomize/`: Eine Kustomize-Struktur mit Basis-Konfiguration und Overlays für Dev und Prod.
- `flux/`: Flux CD Manifeste, die zeigen, wie man Kustomize- und Helm-Deployments über GitOps steuert.

## Nächste Schritte

Sobald du den Devcontainer gestartet hast, kannst du die Tools ausprobieren:

- **Kustomize testen**: Führe `kustomize build kustomize/overlays/dev` aus, um zu sehen, wie die Konfiguration generiert wird.
- **Helm testen**: Führe `helm lint helm/demo-app` aus, um das Beispiel-Chart zu validieren.
- **Flux erkunden**: Schau dir die Dateien in `flux/` an, um zu verstehen, wie Flux Kustomizations und HelmReleases automatisiert anwendet.