# setup-stapel

GitHub Action: ставит CLI платформы [Stapel](https://stapel.sh) и добавляет
команду `stapel` в `PATH`. Работает на раннерах Linux и macOS.

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write   # CLI входит на платформу по токену запуска GitHub
    steps:
      - uses: actions/checkout@v7
      - uses: TraumTech/setup-stapel@v1
      - run: stapel builds publish --branch "${{ github.ref_name }}" --image "$IMAGE" "${{ github.sha }}"
```

Ставится версия CLI, которую отдаёт установщик платформы
(`https://api.stapel.sh/cli/install.sh`), — та же, что при ручной установке.

## Параметры

| Параметр | По умолчанию | Назначение |
|---|---|---|
| `api-url` | `https://api.stapel.sh` | адрес API платформы, с которого берётся установщик |

## Версии

Workflow ссылаются на подвижный тег `v1`. После изменения action тег
переносит на текущий `main` ручной запуск workflow `release`
(Actions → release → Run workflow).
