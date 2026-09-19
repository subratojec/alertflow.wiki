# AlertFlow Roadmap

Our goal is to keep AlertFlow lightweight, focused, and easy to run. Here are the core features we are currently planning:

- [ ] **Shareable Config Links:** Ability to generate a shareable URL that encodes your current YAML configuration. This allows you to easily share complex routing trees with teammates over Slack or attach them to GitHub issues for debugging.
- [ ] **Official GitHub Action:** We already have a CLI! The next step is wrapping it into a native GitHub Action (e.g., `uses: subratojec/alertflow-action@v1`) so teams can add routing regression tests to their CI pipelines with just two lines of code.
- [ ] **Prometheus Operator CRD Support:** Right now we support standard `alertmanager.yml` files. We plan to add native parsing for Kubernetes `AlertmanagerConfig` Custom Resources to support modern cloud-native environments.
- [ ] **Export Tree to Image:** Adding a simple "Download" button to the UI that exports the visual routing tree as a PNG, making it easy to share alert logic in documentation.
- [ ] **Dark Mode / Theming:** Expanding our glassmorphism UI with a native dark mode toggle for a better developer experience during late-night debugging sessions.

*Have a feature request or an idea? Please open an issue and let us know!*
