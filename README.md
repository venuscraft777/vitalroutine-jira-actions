# Sincronización GitHub Actions + Jira

Este repositorio incluye un pipeline en `.github/workflows/jira-sync.yml` que se ejecuta automáticamente en cada `push`.

## ¿Qué hace el pipeline?
1. Detecta la clave de un ticket de Jira (por ejemplo, `PV-6`) en el nombre de la rama o en el mensaje del commit.
2. Si no encuentra ninguna clave, finaliza correctamente sin modificar Jira.
3. Si encuentra una clave válida:
   - Agrega un comentario en el ticket con el autor, la rama, el mensaje y el enlace del commit.
   - Mueve el ticket al estado **Code Review**.
   - Asigna el campo **Code Reviewer** al revisor configurado.

## Secrets requeridos en GitHub
Configurar en **Settings → Secrets and variables → Actions**:
- `JIRA_BASE_URL`
- `JIRA_EMAIL`
- `JIRA_API_TOKEN`
- `JIRA_REVIEWER_FIELD_ID`
- `JIRA_REVIEWER_ACCOUNT_ID`
