# DevOps зертханалық жұмыс 6

Орындаушы: Шарибов Акмади. Нұсқа: 27.

Бұл жоба k3s ішінде Flask қолданбасын бақылауды, Prometheus алерттерін және Vagrant PostgreSQL backup/recovery тәжірибесін көрсетеді.

## Жеке параметрлер

- Namespace және Helm release: `lab6-27`
- Қолданба көшірмелері: 3; сәлемдесу: Salem
- Қолданба: 30080; Prometheus: 30090; Grafana: 30300
- Vagrant web: 8727; контейнерлер: web-27 және db-27
- Желі: devnet-27; volume: pgdata-27

## Дайындық

Docker, k3s, Helm, Prometheus, Loki, Promtail, Grafana және Vagrant алдын ала орнатылады. Дерекқор құпиясөзін өз ортаңызда енгізіңіз:

```bash
export LAB6_DB_PASSWORD='your-local-lab-password'
docker build -t lab5-27:1.0 app/
docker save lab5-27:1.0 | sudo k3s ctr images import -
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
helm install lab6-27 ./chart -f values-lab6.yaml --set-string db.password="$LAB6_DB_PASSWORD" -n lab6-27 --create-namespace --wait
```

## Мониторинг

`alerts-27.yaml` ішінде AppDown және AppUnavailableReplicas ережелері бар. Оларды Prometheus-тің қолданыстағы values файлымен бірге қолданыңыз. `dashboard-27.json` — Grafana API арқылы экспортталған төрт панельді Lab6-27 дашборды. Grafana импортында JSON ішіндегі dashboard объектісін пайдаланыңыз.

## Vagrant ортасы

```bash
docker network create --label codex.lab=lab6-27 devnet-27
docker volume create --label codex.lab=lab6-27 pgdata-27
cd vagrant-27
vagrant up --provider=docker
curl localhost:8727
curl localhost:8727/visits
```

## Backup және recovery

`incident-27.md` дерекқордың тоқтауын бес қадаммен талдайды. `backups/appdb-27.sql` — тек оқу тәжірибесінің visits кестесі бар pg_dump көшірмесі; нақты пайдаланушылардың деректері жоқ.

```bash
docker exec -i db-27 psql -v ON_ERROR_STOP=1 -U appuser -d appdb < backups/appdb-27.sql
docker exec db-27 psql -U appuser -d appdb -c 'SELECT count(*) FROM visits;'
```

Бұрыннан бар дерекқор мен volume-ді жоймаңыз. Жою тәжірибесі тек осы жұмысқа бөлек жасалған pgdata-27 томында, backup тексерілгеннен кейін орындалды. Қорғауға дейін жұмыс ортасы сақталады.

## Тексерілген нәтиже

Backup: 5 жазба; restore: 5 жазба; келесі /visits: 6. Git chart commit: bf878a93a917ad184249ff701a4269af49a157b0. Helm time real: 95.153 секунд; команданың толық өлшенген RTO аралығы: 95.42 секунд. Қолданба үш web Pod арқылы қайта дайын болды.
