# devops-diplom-yandexcloud


## Создание облачной инфраструктуры и Kubernetes кластера

Скачайте следующий репозиторий с необходимой инфраструктурой в terraform:
[terraform-diplom](https://github.com/sergey-prokofev/terraform-diplom).

Перейдите в директорию terraform_bucket, создайте сервисный аккаунт и S3 bucket который в дальнейшем будет использоваться как бекенд для хранения стейт файла

```
terraform init
terraform apply
```
 
Для отображения access_key и secret_key (эти данный понадобятся для дальнейшей конфигурации, например сохраните их в фале backend.hcl, добавьте его в .gitignore):

```
terraform output -json
```

---

Пперейдите в директорию terraform

Отредактируйте файл backend.tf
```
bucket     = "<имя бакета созданного на предыдущем шаге>" 
```

Отредактируйте файл personal.auto.tfvars
```
cloud_id = "<...>"

folder_id = "<...>"

service_account_id = "<...>"
```

Инициализируйте Terraform с указанием файла конфигурации (предварительно записав в него access_key и secret_key полученный на предыдущем шаге)

```
terraform init -backend-config=backend.hcl
```
 
Создайте ресурсы

```
terraform apply
```

---

Добавьте адреса кластера в inventory файл kubespray/inventory/mycluster/inventory.ini (для работы с kubespray воспользуйтесь памяткой в фале kubespray.txt)

```
[kube_control_plane]
node1 ansible_host=<адрес мастера> ansible_user=<username>

[etcd:children]
kube_control_plane

[kube_node]
node2 ansible_host=<адрес воркер ноды> ansible_user=<username>
node3 ansible_host=<адрес воркер ноды> ansible_user=<username>
```

Перейдите в директорию kubespray и выполните следующие команды для установки и настройки кластера Kubernetes
```
sudo apt install python3.12-venv

python3.12 -m venv venv

source venv/bin/activate

pip install -U -r requirements.txt

cp -rfp inventory/sample inventory/mycluster

ansible-playbook -i inventory/mycluster/inventory.ini cluster.yml -b -v

#выполните на мастер ноде:
mkdir -p $HOME/.kube 
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

После установки инастройки k8s перенесите конфиг в $HOME/.kube/config и для подключения используйте ssh-тунель
```
ssh -L 6443:localhost:6443 <имя пользователя>@<адрес мастера> - Этот туннель перенаправит локальный порт 6443 на порт 6443 master-ноды
```

Ожидаемые результаты:
1. Terraform сконфигурирован и создание инфраструктуры посредством Terraform возможно без дополнительных ручных действий, стейт основной конфигурации сохраняется в бакете или Terraform Cloud
2. Работоспособный Kubernetes кластер.
3. В файле `~/.kube/config` находятся данные для доступа к кластеру.
4. Команда `kubectl get pods --all-namespaces` отрабатывает без ошибок.


## Создание тестового приложения

Скачайте следующий репозиторий с необходимой инфраструктурой в terraform:
[web-diplom](https://github.com/sergey-prokofev/web-diplom).

подготовьте образ и загрузите его в DockerHub
```
docker build -t <ваш_логин>/<имя образа>:<тег> .

docker push <ваш_логин>/<имя образа>:<тег>
```

Ожидаемый результат:

1. Git репозиторий с тестовым приложением и Dockerfile.
2. Регистри с собранным docker image. В качестве регистри DockerHub - [registry](https://hub.docker.com/repository/docker/sergey282/test_web_application/gen).


## Подготовка cистемы мониторинга и деплой приложения

### cистема мониторинга

Клонируйте репозиторий с kube-prometheus:
```
git clone https://github.com/prometheus-operator/kube-prometheus.git
cd kube-prometheus
```

Примените манифесты из директории setup для создания CRD и Namespace:
```
kubectl apply --server-side -f manifests/setup
kubectl wait \
    --for condition=Established \
    --all CustomResourceDefinition \
    --namespace=monitoring
```

Возможно вам придется дополнить конфигурацию grafana-deployment.yaml, добавив строки в readinessProbe чтобы не возникало ошибок:
```
    initialDelaySeconds: 300  # даем время на запуск
    periodSeconds: 10
    timeoutSeconds: 5
    failureThreshold: 5
    successThreshold: 1
```

Установите основные компоненты стека мониторинга, дождитесь развертывания всех подов:
```
kubectl apply -f manifests/
kubectl get pods -n monitoring --watch
```

Для доступа к ресурсам Prometheus, Grafana и Alertmanage воспользуйтесь одним из следующих вариантов:
    
1. Самый быстрый (для разового доступа), при помощи kubectl port-forward:

```
kubectl -n monitoring port-forward svc/prometheus-k8s 9090

kubectl -n monitoring port-forward svc/grafana 3000

kubectl -n monitoring port-forward svc/alertmanager-main 9093
```

2. Для доступа к ресурсам извне кластера можно изменить тип службы на NodePort:

```
kubectl patch svc prometheus-k8s -n monitoring -p '{"spec": {"type": "NodePort"}}'

kubectl patch svc alertmanager-main -n monitoring -p '{"spec": {"type": "NodePort"}}'

kubectl patch svc grafana -n monitoring -p '{"spec": {"type": "NodePort"}}'

kubectl get svc -n monitoring | grep -E '(NAME|prometheus-k8s|alertmanager-main|grafana)'
```

3. Настройка Ingress-контроллера (рекомендуется):

если Helm не установлен то установите его
```
wget https://get.helm.sh/helm-v3.16.2-linux-amd64.tar.gz
tar -zxvf helm-v3.16.2-linux-amd64.tar.gz
sudo mv linux-amd64/helm /usr/local/bin/helm
```

установите ingress-контроллер (например nginx):
```
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
    --namespace ingress-nginx \
    --create-namespace

kubectl get ingressclasses.networking.k8s.io
```

добавьте ingress:
``` 
kubectl apply -f grafana-ingress.yaml
``` 

для работы Ingress-контроллера необходимо изменить NetworkPolicy и разрешить трафик из namespace ingress-nginx:
```
kubectl apply -f grafana-networkpolicy-fixed.yaml
```

явно укажите externalIPs в сервисе Ingress-контроллера, если он не был назначен провайдером (находится в состоянии "pending"), так же укажите NodePort:30340
```
kubectl get svc -A | grep -E "(NAME|ingress|nginx|controller)"

kubectl edit svc -n ingress-nginx ingress-nginx-controller

/*
...
externalIPs:
- 158.160.191.127
...
NodePort:30340
*/
```

Перейдите по вашему домену и авторизуйтесь в grafana (логин:admin, пароль:admin). Импортируйте готовый дашборд для вашего кластера (18283) или создайте свой.

---

### деплой приложения

```
kubectl create namespace web
kubectl apply -f deployment.yaml -n web
kubectl apply -f service.yaml -n web
kubectl apply -f web-ingress.yaml -n web
```

---

### задеплойте и настройте в кластере atlantis 

Создайте отдельное пространство имен для Atlantis:
```
kubectl create namespace atlantis
```

```
helm repo add runatlantis https://runatlantis.github.io/helm-charts
helm repo update
```

Создайте файл values.yaml для настройки параметров:
```
github:
  user: "<ваш_github>" 
  token: "<ваш_token>"
  secret: "<ваш_webhook-secret>"

orgAllowlist: "github.com/<ваш_репозиторий>/*"

# Настройки сервиса
service:
  type: LoadBalancer  # Для доступа извне Yandex Cloud
  port: 80

# Настройки ингресса
ingress:
  enabled: true
  hosts:
    - host: atlantis.your-domain.com
      paths:
        - path: /
          pathType: ImplementationSpecific
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: "letsencrypt-prod"

# Ресурсы
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"

# Постоянное хранилище для данных Atlantis (планов)
volumeClaim:
  enabled: true
  # -- Disk space available to check out repositories.
  dataStorage: 5Gi
  # -- Storage class name (if possible, use a resizable one).
  storageClassName: ""
  accessModes: ["ReadWriteOnce"]
```

создайте PersistentVolume для atlantis:
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  #storageClassName: local-storage
  local:
    path: /mnt/local-storage/pv1
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - node2
```

дождитесь установки и запуска atlantis:
```
helm install atlantis runatlantis/atlantis -n atlantis -f values.yaml
```


Настройте вебхук для того чтобы Atlantis реагировал на события в репозитории (для GitHub):

Перейдите в настройки репозитория > "Webhooks" > "Add webhook".
```
Payload URL: http://<your-atlantis-external-ip>/events.

Content type: application/json.

Secret: укажите ваш webhook-secret.

Let me select individual events: выберите "Pull request reviews", "Pushes", "Issue comments" и "Pull requests". 
```


Ожидаемый результат:
1. Git репозиторий с конфигурационными файлами для настройки Kubernetes. - [terraform-diplom](https://github.com/sergey-prokofev/terraform-diplom)
2. Http доступ на 80 порту к web интерфейсу grafana. - [grafana](http://grafana.test-prokofev.ru)
3. Дашборды в grafana отображающие состояние Kubernetes кластера. - [Dashboard](http://grafana.test-prokofev.ru/d/e1RXnCbVz/kubernetes-dashboard?orgId=1&from=now-6h&to=now&timezone=Asia%2FYangon&var-namespace=$__all&var-pod=$__all&var-datasource=P1809F7CD0C75ACF3&var-netface=$__all&refresh=5m)
4. Http доступ на 80 порту к тестовому приложению. - [web](http://web.test-prokofev.ru)
5. Atlantis или terraform cloud или ci/cd-terraform - [atlantis](http://atlantis.test-prokofev.ru)


## Установка и настройка CI/CD

В репозитории с приложением создайте директорию .github/workflows и добавьте в неё файл ci-cd-pipeline.yml
```
name: Pipeline

on:
  push:
    branches: [ main ]
    tags: [ '*.*.*' ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Extract metadata for Docker
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: sergey282/test_web_application
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

  deploy:
    needs: build-and-push
    if: startsWith(github.ref, 'refs/tags/')
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Deploy to Kubernetes
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.K8S_MASTER_HOST }}
          username: ${{ secrets.K8S_MASTER_USER }}
          key: ${{ secrets.K8S_MASTER_SSH_KEY }}
          script: |
            kubectl set image deployment/nginx-deployment nginx=sergey282/test_web_application:${{ github.ref_name }} -n web
            kubectl rollout status deployment/nginx-deployment -n web
```

В настройках репозитория добавьте секреты (в репозитории на GitHub откройте вкладку Settings > Secrets and variables > Actions, нажмите New repository secret для создания секрета):

```
DOCKERHUB_USERNAME - имя пользователя
DOCKERHUB_TOKEN - токен доступа docker hub
K8S_MASTER_HOST - адрес мастер ноды Kubernetes кластера
K8S_MASTER_USER - пользователь для подключения
K8S_MASTER_SSH_KEY - приватный SSH ключ
```


Ожидаемый результат:

1. Интерфейс ci/cd сервиса доступен по http. - [actions](https://github.com/sergey-prokofev/web-diplom/actions)
2. При любом коммите в репозиторие с тестовым приложением происходит сборка и отправка в регистр Docker образа.
3. При создании тега (формата: 1.0.0) происходит сборка и отправка с соответствующим label в регистри, а также деплой соответствующего Docker образа в кластер Kubernetes.


---


## Результат

1. Репозиторий с конфигурационными файлами Terraform. 
- [terraform-diplom](https://github.com/sergey-prokofev/terraform-diplom)
2. Пример pull request с комментариями созданными atlantis'ом.
- [atlantis](http://atlantis.test-prokofev.ru)
3. Репозиторий с конфигурацией ansible.
- [kubespray](https://github.com/sergey-prokofev/terraform-diplom/tree/main/kubespray)
4. Репозиторий с Dockerfile тестового приложения и ссылка на собранный docker image.
- [web-diplom](https://github.com/sergey-prokofev/web-diplom)
- [docker image](https://hub.docker.com/repository/docker/sergey282/test_web_application/general)
5. Репозиторий с конфигурацией Kubernetes кластера.
- [terraform-diplom](https://github.com/sergey-prokofev/terraform-diplom)
6. Ссылка на тестовое приложение и веб интерфейс Grafana с данными доступа
- [web](http://web.test-prokofev.ru)
- [grafana](http://grafana.test-prokofev.ru), login: admin, password: netology
