# Домашнее задание: Запуск приложений в K8S

## Окружение

- **Kubernetes**: Kind v0.33.0, кластер `homework` (Kubernetes v1.37.0)
- **kubectl**: v1.37.4
- **Docker**: 29.4.0 (Docker Desktop 4.62.0)
- **ОС**: macOS (Apple Silicon, arm64)

## Структура репозитория

```
.
├── README.md
└── manifests/
    ├── deployment-multitool.yaml
    ├── service-multitool.yaml
    ├── multitool-check-pod.yaml
    ├── deployment-nginx-init.yaml
    └── service-nginx.yaml
```

---

## Задание 1. Deployment из двух контейнеров и доступ к репликам

### Манифесты

- [Deployment nginx + multitool](manifests/deployment-multitool.yaml)
- [Service](manifests/service-multitool.yaml)
- [Проверочный Pod](manifests/multitool-check-pod.yaml)

### Возникшая ошибка и её решение

Оба контейнера (`nginx` и `wbitt/network-multitool`) по умолчанию слушают порт 80. В одном Pod'е контейнеры делят сетевую namespace, поэтому второй контейнер не может занять тот же порт. В итоге `multitool` падает с ошибкой, Pod переходит в `CrashLoopBackOff`.

**Лог ошибки:**

```
[emerg] bind() to 0.0.0.0:80 failed (98: Address in use)
nginx: [emerg] still could not bind()
```

**Решение:** для контейнера `multitool` задана переменная окружения `HTTP_PORT=8080` и `containerPort: 8080`. Nginx остаётся на порту 80. Конфликт устранён.

### Масштабирование до 2 реплик

**Состояние ДО масштабирования (1 реплика):**

```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-multitool-5b6b99bbc5-7jmbk   2/2     Running   0          63s
```

**Команда масштабирования:**

```bash
kubectl scale deployment nginx-multitool --replicas=2
```

**Состояние ПОСЛЕ масштабирования (2 реплики):**

```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-multitool-5b6b99bbc5-7jmbk   2/2     Running   0          2m26s
nginx-multitool-5b6b99bbc5-vclkb   2/2     Running   0          19s
```

Проверка Deployment:

```bash
kubectl get deployment nginx-multitool
# NAME              READY   UP-TO-DATE   AVAILABLE   AGE
# nginx-multitool   2/2     2            2           2m
```

### Service и проверка доступа из отдельного Pod'а

Service `nginx-multitool-svc` (ClusterIP) балансирует трафик между репликами и публикует оба порта — 80 (nginx) и 8080 (multitool):

```bash
kubectl apply -f manifests/service-multitool.yaml
kubectl get svc nginx-multitool-svc
kubectl get endpoints nginx-multitool-svc
```

```
NAME                  TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)           AGE
nginx-multitool-svc   ClusterIP   10.96.22.125   <none>        80/TCP,8080/TCP   0s

NAME                  ENDPOINTS                                                      AGE
nginx-multitool-svc   10.244.0.10:8080,10.244.0.11:8080,10.244.0.10:80 + 1 more...   0s
```

В `endpoints` — два IP-адреса (по одному на реплику), Service балансирует трафик.

Проверочный Pod с `wbitt/network-multitool`:

```bash
kubectl apply -f manifests/multitool-check-pod.yaml
kubectl wait --for=condition=Ready pod/multitool-check --timeout=60s
```

**Проверка доступа к nginx (порт 80 сервиса):**

```bash
kubectl exec -it multitool-check -- curl -s http://nginx-multitool-svc:80 | head -10
```

```
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
```

**Проверка доступа к multitool (порт 8080 сервиса):**

```bash
kubectl exec -it multitool-check -- curl -s http://nginx-multitool-svc:8080 | head -10
```

```
WBITT Network MultiTool (with NGINX) - nginx-multitool-5b6b99bbc5-vclkb - 10.244.0.11 - HTTP: 8080 , HTTPS: 443 . (Formerly praqma/network-multitool)
```

---

## Задание 2. Init-контейнер, ожидающий появления Service

### Манифесты

- [Deployment с init-контейнером](manifests/deployment-nginx-init.yaml)
- [Service](manifests/service-nginx.yaml)

### Логика работы

Init-контейнер `busybox` в цикле выполняет `nslookup nginx-svc`. Пока Service `nginx-svc` не создан, DNS-запись не существует, и init-контейнер не завершается. Основной контейнер `nginx` не запускается до успешного завершения init-контейнера.

```bash
kubectl apply -f manifests/deployment-nginx-init.yaml
```

### Состояние ДО создания Service

Под находится в статусе `Init:0/1` — init-контейнер выполняется, но не завершён, основной контейнер `nginx` не запущен:

```
NAME                                  READY   STATUS     RESTARTS   AGE
nginx-wait-service-5f8b6d9b44-2znsw   0/1     Init:0/1   0          45s
```

Логи init-контейнера:

```bash
kubectl logs -l app=nginx-wait-service -c wait-for-service
```

```
nslookup: can't resolve 'nginx-svc'
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

waiting for nginx-svc...
```

### Состояние ПОСЛЕ создания Service

```bash
kubectl apply -f manifests/service-nginx.yaml
sleep 15
kubectl get pods -l app=nginx-wait-service
```

Под переходит в `1/1 Running` — init-контейнер успешно разрешил DNS-имя `nginx-svc`, завершился, и nginx запустился:

```
NAME                                  READY   STATUS    RESTARTS   AGE
nginx-wait-service-5f8b6d9b44-2znsw   1/1     Running   0          88s
```

---

## Финальное состояние кластера

```bash
kubectl get pods
kubectl get svc
kubectl get deployments
```

```
NAME                                  READY   STATUS    RESTARTS   AGE
multitool-check                       1/1     Running   0          9m41s
nginx-multitool-5b6b99bbc5-7jmbk      2/2     Running   0          13m
nginx-multitool-5b6b99bbc5-vclkb      2/2     Running   0          11m
nginx-wait-service-5f8b6d9b44-2znsw   1/1     Running   0          108s

NAME                  TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)           AGE
kubernetes            ClusterIP   10.96.0.1      <none>        443/TCP           35m
nginx-multitool-svc   ClusterIP   10.96.22.125   <none>        80/TCP,8080/TCP   10m
nginx-svc             ClusterIP   10.96.8.67     <none>        80/TCP            40s

NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
nginx-multitool      2/2     2            2           13m
nginx-wait-service   1/1     1            1           8m20s
```

![](https://github.com/user-attachments/assets/3cedc17c-e4f3-426d-9848-49c929fef378)
![](https://github.com/user-attachments/assets/301833d9-bf44-4393-b898-6f8bb100be0b)
![](https://github.com/user-attachments/assets/b58d37cb-0d80-4241-b239-80fa85b920a7)
![](https://github.com/user-attachments/assets/13dfe6f8-33a3-4497-8dce-51fc07b9e961)
![](https://github.com/user-attachments/assets/db94e261-25e2-47c8-8da4-edb7cea2a0c5)
![](https://github.com/user-attachments/assets/fe43490c-ad51-43fa-b2c8-659e9d3358f5)
![](https://github.com/user-attachments/assets/b5a35919-33c8-408a-9dd2-8fb684a1fb6b)
![](https://github.com/user-attachments/assets/cd1afeeb-3c45-430a-baec-a52c52c4f47b)
![](https://github.com/user-attachments/assets/8788bd0a-2601-415e-b66f-31545b67ad0a)
![](https://github.com/user-attachments/assets/934ef83a-e514-45c8-9d0d-63a5c17e73aa)
![](https://github.com/user-attachments/assets/767c548c-a7c2-4527-976f-0e9e6994edb1)

