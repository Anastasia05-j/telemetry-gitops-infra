# telemetry-gitops-infra

Инфраструктурный репозиторий постепенного выпуска (canary) сервиса телеметрии «СмартДом».
Код приложения и конвейер находятся в репозитории
[telemetry-gitops](https://github.com/Anastasia05-j/telemetry-gitops).

| Файл | Содержимое |
| --- | --- |
| `canary/rollout.yaml` | `Rollout`: 10 % трафика, пауза 3 мин, 100 % |
| `canary/services.yaml` | стабильный и canary-сервисы |
| `canary/ingress.yaml` | Ingress, веса которого изменяет Argo Rollouts |

Порядок изменения:

1. Конвейер репозитория кода открывает Pull Request с новым тегом образа (токен `INFRA_REPO_TOKEN`).
2. Проверка `verify` применяет к манифестам правила conftest.
3. Pull Request сливается вручную.
4. Argo CD синхронизирует `canary/`, Argo Rollouts проводит постепенный выпуск.
