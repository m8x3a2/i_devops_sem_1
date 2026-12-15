# Мониторинг Docker на devops-vm

Стек предназначен для выделенной учебной VM с Linux, rootful Docker в /var/lib/docker и Docker Compose 2.15+. cAdvisor работает с расширенными привилегиями и получает доступ к сокету Docker. Запускайте только на учебной машине. Все четыре HTTP-службы слушают loopback VM.

## Запуск в каталоге monitoring на VM

```bash
sudo docker compose config -q
sudo docker compose pull
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
curl -fsS http://127.0.0.1:9090/-/ready
```

## Доступ с управляющего узла

Для настроенного SSH-профиля devops выполните команду ниже. При прямом доступе замените devops на devops@<адрес-VM> и укажите свой ключ.

```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:19090:127.0.0.1:9090 -L 127.0.0.1:13000:127.0.0.1:3000 devops
```

В [Prometheus Targets](http://127.0.0.1:19090/targets) дождитесь UP для prometheus, node и cadvisor. В [Grafana](http://127.0.0.1:13000) при первом входе смените начальный пароль. Источник prometheus-lab создаётся автоматически. На чистом экземпляре импортируйте dashboard.json через Dashboards → New → Import. При повторном запуске с прежним томом используйте сохранённый дашборд.

Панели показывают CPU и RAM машины, CPU и рабочий набор памяти контейнеров, а также up по источникам. Для rate нужно несколько замеров. Интервал опроса составляет 15 секунд.

## Остановка

В каталоге проекта выполните sudo docker compose down без флага -v. Закройте туннель сочетанием Ctrl+C. Именованные тома сохраняют метрики и базу Grafana. Экспорт JSON содержит настройки панелей и запросы, а история измерений остаётся на VM.
