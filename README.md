# 🛡️ High Availability Web Gateway

[← Back to Area57 Homelab](https://github.com/Paul-Kurenkov/area57-homelab)

Отказоустойчивый веб-шлюз для балансировки нагрузки и обеспечения непрерывной доступности веб-сервисов в лаборатории **Area57**.

## 🏗️ Архитектура

Система состоит из двух узлов, которые совместно владеют виртуальным IP-адресом (VIP). Если основной узел выходит из строя, резервный забирает VIP на себя, и трафик продолжает идти.

| Узел | IP-адрес | Роль | Приоритет VRRP |
|------|----------|------|----------------|
| **london** | `192.168.15.220` | MASTER | 150 |
| **berlin** | `192.168.15.221` | BACKUP | 100 |
| **VIP** | `192.168.15.100` | Виртуальный IP | — |

### Как это работает

1. **Keepalived** (VRRP) обменивается объявлениями по выделенному каналу (`10.10.10.0/30`).
2. В штатном режиме VIP `192.168.15.100` находится на **london**.
3. Если **london** падает (или служба HAProxy на нем останавливается), **berlin** замечает это, переходит в состояние `MASTER` и забирает VIP.
4. **HAProxy** на обоих узлах балансирует трафик на backend-серверы (`tokyo:80`, `rome:80` и т.д.).

### Схема потоков

```mermaid
graph LR
    Client[Клиент] -->|HTTP/HTTPS| VIP[VIP 192.168.15.100]
    
    subgraph "HA Кластер"
        VIP -->|Если london жив| L[london<br>HAProxy]
        VIP -->|Если london упал| B[berlin<br>HAProxy]
    end
    
    L --> T[tokyo:80]
    L --> R[rome:80]
    B --> T
    B --> R
```

## 🚀 Развертывание

### 1. Установка пакетов

На **обоих** узлах (london и berlin):

```bash
sudo apt update
sudo apt install keepalived haproxy rsyslog -y
```

### 2. Настройка Keepalived

#### На london (MASTER)

```bash
sudo cp keepalived/keepalived-london.conf /etc/keepalived/keepalived.conf
sudo systemctl enable --now keepalived
```

#### На berlin (BACKUP)

```bash
sudo cp keepalived/keepalived-berlin.conf /etc/keepalived/keepalived.conf
sudo systemctl enable --now keepalived
```

### 3. Настройка HAProxy

На обоих узлах:

```bash
sudo cp haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg
sudo systemctl enable --now haproxy
```

### 4. Проверка

Проверить, что VIP находится на london:

```bash
# На london
ip -br addr show enp0s8 | grep 192.168.15.100
```

Проверить, что VIP отсутствует на berlin:

```bash
# На berlin
ip -br addr show eth1 | grep 192.168.15.100
```

Проверить отказоустойчивость:

```bash
# На london
sudo systemctl stop keepalived

# На berlin (в другом окне) - VIP должен появиться через 1-2 секунды
ip -br addr show eth1 | grep 192.168.15.100

# Вернуть обратно на london
sudo systemctl start keepalived
```

## 🔧 Troubleshooting

### Split-brain (VIP на обоих узлах)

Если VIP виден на обоих узлах одновременно, это **split-brain**. Проверь:

1. VRRP-трафик (IP-протокол 112) проходит по выделенному каналу (`10.10.10.0/30`).
2. `interface` в `keepalived.conf` указывает на выделенный канал (`enp0s9` / `eth2`), а VIP размещается на LAN-интерфейсе (`dev enp0s8` / `dev eth1`).
3. `virtual_router_id` и `auth_pass` совпадают на обоих узлах.

### `Restart=always` в HAProxy ломает тесты

Если HAProxy настроен с `Restart=always`, то `systemctl stop haproxy` может привести к автоматическому перезапуску. Это ломает тест Keepalived. Для тестов используй `systemctl stop keepalived` вместо остановки HAProxy.

### Логи

```bash
sudo journalctl -u keepalived -n 50 --no-pager
sudo journalctl -u haproxy -n 50 --no-pager
```

## 📁 Структура репозитория

```
.
├── README.md
├── keepalived/
│   ├── keepalived-london.conf
│   └── keepalived-berlin.conf
├── haproxy/
│   └── haproxy.cfg
└── scripts/
    └── check-haproxy.sh
```

## 📄 Лицензия

MIT
