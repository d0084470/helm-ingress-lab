# Helm & Ingress Lab (`helm-ingress-lab`)

Упаковка микросервисного приложения (**Python Flask + PostgreSQL**) в собственный **Helm-чарт** и настройка маршрутизации входящего HTTP-трафика через **NGINX Ingress Controller** в Kubernetes.

## Стек и компоненты
* **Helm v3** — шаблонизация манифестов (`Deployment`, `Service`, `Secret`, `PVC`, `Ingress`) через `values.yaml`.
* **NGINX Ingress Controller** — маршрутизация запросов с локального домена `flask.local` на сервис `flask-service`.
* **GitHub Actions CI** — автоматический линтинг чарта (`helm lint`) и строгая валидация рендера манифестов (`kubeconform`).

## Основные команды
```bash
# Проверка синтаксиса чарта
helm lint ./flask-app

# Установка релиза
helm install my-flask ./flask-app

# Обновление параметров на лету (масштабирование реплик)
helm upgrade my-flask ./flask-app --set flask.replicaCount=3

# Откат на первую ревизию
helm rollback my-flask 1
```
