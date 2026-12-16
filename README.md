# Лабораторная работа № 5. Виртуализация и контейнеризация

Внутренний сервис хранения заметок (Python, Flask, SQLite), развёрнутый в
виртуальной машине Ubuntu Server с помощью Docker Engine.

Репозиторий: <https://github.com/abrakovv/virtualization-lab>

## Состав команды и вклад участников

Работа выполнена индивидуально: Абраков А.И., группа ИТ-5. Все операции
(настройка ВМ, установка Docker, сборка образов, запуск контейнера, проверка
обновления и перезагрузки) выполнены автором.

## Параметры виртуальной машины

| Параметр | Значение |
| --- | --- |
| Гипервизор | VMware Workstation, сеть NAT (vmnet8) |
| ВМ | `lab-server` |
| Гостевая ОС | Ubuntu Server 24.04.5 LTS |
| vCPU | 2 |
| RAM | 4 ГиБ (4096 МБ) |
| Диск | 24 ГиБ (корневой раздел 22 ГиБ) |
| Адрес ВМ | 192.168.129.128 (NAT DHCP) |
| Порт SSH | 22 |
| Порт HTTP | 8080 (проброс 8080:8000 в контейнер) |

## Подключение по SSH

Ключ создаётся на физическом компьютере, на сервер копируется только
публичная часть (в `~/.ssh/authorized_keys`):

```bash
ssh-keygen -t ed25519 -C "lab5"
ssh-copy-id -i ~/.ssh/id_ed25519.pub <user>@192.168.129.128
ssh -o PreferredAuthentications=publickey <user>@192.168.129.128
```

## Установка Docker Engine (Ubuntu)

```bash
sudo apt update
sudo apt install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run --rm hello-world
```

## Сборка и запуск (версия 1.0)

```bash
cd ~/virtualization-lab
sudo docker build -t notes-app:v1 .
sudo docker volume create notes-data
sudo docker run -d --name notes-app \
  --publish 8080:8000 \
  --volume notes-data:/app/data \
  --env APP_NAME="Notes Lab" \
  --cpus=0.5 --memory=256m \
  --restart=unless-stopped \
  notes-app:v1
curl -i http://127.0.0.1:8080/health
```

Веб-интерфейс: `http://192.168.129.128:8080`.

## Обновление до версии 2.0 и сохранность данных

```bash
cd ~/virtualization-lab
git add . && git commit -m "v1.0: initial notes app" && git tag v1.0

sed -i 's/APP_VERSION = "1.0"/APP_VERSION = "2.0"/' app/app.py
sudo docker build -t notes-app:v2 .
git add app/app.py && git commit -m "Bump APP_VERSION to 2.0"
git tag v2.0

sudo docker stop notes-app
sudo docker rm notes-app
sudo docker volume ls                     # том notes-data остаётся
sudo docker run -d --name notes-app \
  --publish 8080:8000 \
  --volume notes-data:/app/data \
  --env APP_NAME="Notes Lab" \
  --cpus=0.5 --memory=256m \
  --restart=unless-stopped \
  notes-app:v2
```

## Проверка состояния

```bash
sudo docker ps
sudo docker logs notes-app
sudo docker exec notes-app id
sudo docker inspect --format 'NanoCpus={{.HostConfig.NanoCpus}} Memory={{.HostConfig.Memory}} Restart={{.HostConfig.RestartPolicy.Name}}' notes-app
sudo docker inspect --format '{{range .Mounts}}{{.Type}} {{.Name}} -> {{.Destination}} (rw={{.RW}}){{end}}' notes-app
sudo docker stats --no-stream notes-app
curl -i http://127.0.0.1:8080/health
```

Сравнение с ВМ:

```bash
uname -r; hostname; ps -p 1 -o comm=
sudo docker exec notes-app uname -r
sudo docker exec notes-app hostname
sudo docker exec notes-app cat /proc/1/comm
```

## Проверка после перезагрузки ВМ

```bash
sudo reboot
# после загрузки:
ssh <user>@192.168.129.128
uptime -s
systemctl is-active docker
systemctl is-enabled docker
sudo docker ps
curl -i http://127.0.0.1:8080/health
```

Контейнер восстанавливается автоматически благодаря политике
`--restart=unless-stopped` и включённому автозапуску Docker, данные остаются
в именованном томе `notes-data`.
