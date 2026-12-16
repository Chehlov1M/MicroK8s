# ДЗ «Запуск приложений в K8S»

## Задание 1. Deployment с двумя контейнерами

Манифест: [manifests/task1-deployment.yaml](manifests/task1-deployment.yaml)

1. Применил Deployment (nginx + multitool).
2. Ошибка: без переменной `HTTP_PORT` multitool занимает порт 80, как и nginx.
   Решение: `HTTP_PORT=8080`.

### Поды до масштабирования
(скриншот)

### Поды после масштабирования до 2 реплик
(скриншот)

### Service
Манифест: [manifests/task1-service.yaml](manifests/task1-service.yaml)
(скриншот kubectl get svc)

### Проверка curl из отдельного пода
Манифест: [manifests/task1-test-pod.yaml](manifests/task1-test-pod.yaml)
(скриншоты curl)

## Задание 2. Deployment с Init-контейнером

Манифест: [manifests/task2-deployment.yaml](manifests/task2-deployment.yaml)

### Под до запуска Service
(скриншот Init:0/1, логи init-контейнера)

### Service
Манифест: [manifests/task2-service.yaml](manifests/task2-service.yaml)

### Под после запуска Service
(скриншот Running 1/1, логи init-контейнера)
