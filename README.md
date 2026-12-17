# ДЗ «Запуск приложений в K8S»

## Задание 1. Deployment с двумя контейнерами

Манифест: [task1-deployment.yaml](task1-deployment.yaml)

1. Применил Deployment (nginx + multitool).
2. Ошибка: без переменной `HTTP_PORT` multitool занимает порт 80, как и nginx.
   Решение: `HTTP_PORT=8080`.

### Поды до масштабирования

![poods](docker_version.png)

### Поды после масштабирования до 2 реплик

![poods](docker_version.png)

### Service

Манифест: [task1-service.yaml](task1-service.yaml)

![скриншот kubectl get svc](docker_version.png)

### Проверка curl из отдельного пода

Манифест: [task1-test-pod.yaml](task1-test-pod.yaml)

![скриншот curl](docker_version.png)

## Задание 2. Deployment с Init-контейнером

Манифест: [task2-deployment.yaml](task2-deployment.yaml)

### Под до запуска Service

![скриншот Init:0/1, логи init-контейнера](docker_version.png)

### Service

Манифест: [task2-service.yaml](task2-service.yaml)

### Под после запуска Service

![скриншот Running 1/1, логи init-контейнера](docker_version.png)

