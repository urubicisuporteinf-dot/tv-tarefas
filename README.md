# TV Tarefas

Painel web (GitHub Pages) para gerenciar as tarefas diárias exibidas na TV Samsung via **Free My TV** e acompanhar o que já foi concluído hoje pelo celular.

## Como colocar no ar (1 vez)

1. Crie um repositório chamado **`tv-tarefas`** na sua conta GitHub (`urubicisuporteinf-dot`), preferencialmente **Público** (para o GitHub Pages gratuito funcionar sem plano pago; o repositório guarda apenas nomes simples e títulos de tarefas — nenhum token vai para o GitHub).
2. Envie os arquivos desta pasta (`index.html`, `data.json`, `status.json`, `README.md`) para a branch `main`.
3. No GitHub, abra **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
4. Em cerca de 1 minuto seu painel estará no ar em:
   `https://urubicisuporteinf-dot.github.io/tv-tarefas/`
5. Crie um **Fine-grained Personal Access Token** em GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**:
   - **Repository access:** *Only select repositories* → `tv-tarefas`
   - **Permissions → Repository permissions → Contents:** **Read and write**
6. Cole esse token na aba **Configurar** do site no seu celular/PC (fica salvo só no navegador) e também em `tasks_token=` no `config.properties` da pasta `free-my-tv` para que a TV envie o progresso de volta.
