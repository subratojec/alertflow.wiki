Our goal is to keep AlertFlow lightweight, focused, and easy to run. Here are the core features we are currently planning:

- [x] **Shareable Config Links:** Ability to generate a shareable URL that encodes your current YAML configuration. This allows you to easily share complex routing trees with teammates over Slack or attach them to GitHub issues for debugging. *(Completed in v0.1.0)*
- [x] **Export Tree to Image:** Add a simple "Download" button to the UI that exports the visual routing tree as a PNG, making it easy to share alert logic in documentation. *(Completed in v0.1.0)*
- [ ] **Mermaid.js Diagram Export:** Export routing trees directly as Mermaid Markdown format (`flowchart TD`). This allows teams to embed live, native routing diagrams into GitHub/GitLab pull requests, runbooks, and RFCs without needing to host or upload static image files.
- [ ] **Official GitHub Action:** We already have a CLI! The next step is wrapping it into a native GitHub Action (e.g., `uses: subratojec/alertflow-action@v1`) so teams can add routing regression tests to their CI pipelines with just two lines of code.
- [ ] **Kubernetes Config Support (Step 1, single config):** Right now we support standard `alertmanager.yml` files. We plan to add native parsing for a single Kubernetes `AlertmanagerConfig` Custom Resource, so a team can paste in just their own config and see their routes rendered as a tree. This shows that team's rules only, not the final merged result a whole cluster would produce.
- [ ] **Kubernetes Config Support (Step 2, full cluster merge):** A harder follow-up. Reconstructing the real final routing tree by combining every team's `AlertmanagerConfig` with the shared base config, the way the Prometheus Operator actually does it. Likely needs a live connection to the cluster, since no single file has the whole picture.

*Have a feature request or an idea? Please open an issue and let us know!*
