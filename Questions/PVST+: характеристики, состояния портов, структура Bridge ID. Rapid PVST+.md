Отлично. PVST+ и Rapid PVST+ — это ключевые Cisco-специфичные протоколы, которые инженер встречает в 80% корпоративных сетей на оборудовании Cisco. Разберем их на уровне деталей, которые важны для проектирования и troubleshooting.

## **1. PVST+ (Per-VLAN Spanning Tree Plus)**

### **Суть и назначение**
**PVST+ — это проприетарное расширение Cisco классического 802.1D STP.**  
Основная идея: **Запустить отдельный экземпляр STP для каждого VLAN** в сети. Это позволяет:
- Управлять topologically отдельно для каждого VLAN
- Осуществлять **балансировку нагрузки (load balancing)** трафика между разными физическими путями на основе VLAN
- Изолировать проблемы STP в рамках одного VLAN

### **Ключевые характеристики**

| Аспект | Характеристика PVST+ |
|--------|----------------------|
| **Основа** | 802.1D STP (медленный, с таймерами) |
| **Деревьев** | Одно на каждый VLAN (до 4094) |
| **Сходимость** | Медленная (30-50 секунд на VLAN) |
| **BPDU** | **Отдельный BPDU для каждого VLAN** |
| **Мультикаст-адрес** | Cisco-специфичный: `01-00-0C-CC-CC-CD` |
| **Совместимость** | Может работать с обычным 802.1D через общий VLAN (обычно VLAN 1) |

### **Структура Bridge ID в PVST+**

**Это критически важное отличие от стандартного STP!**

В стандартном 802.1D Bridge ID имеет размер **8 байт**:
- **2 байта**: Приоритет (0-65535, шаг 4096)
- **6 байт**: MAC-адрес коммутатора

**В PVST+ Bridge ID расширен до 8 байт, но используется по-особому:**

```
Bridge ID в PVST+ = [Приоритет (4 бита) + Extended System ID (12 бит)] + [MAC-адрес (6 байт)]
```

**Extended System ID — это и есть номер VLAN (1-4094)!**

**Пример:**
- VLAN 10: Extended System ID = 10 (в шестнадцатеричном 0x000A)
- Приоритет по умолчанию: 32768 (0x8000)
- MAC-адрес: aaaa.bbbb.cccc

**Итоговый Bridge ID для VLAN 10:**
```
Приоритет + VLAN: 32768 + 10 = 32778 (0x800A)
Полный Bridge ID: 32778.aaaa.bbbb.cccc
```

**Почему это важно:**
1. Каждый VLAN имеет **разный Bridge ID** даже на одном коммутаторе
2. Это позволяет коммутатору быть **Root Bridge для одних VLAN и не-Root для других**
3. Возможность тонкой настройки балансировки:
```bash
! Делаем SW1 Root Bridge для VLAN 10, но не для VLAN 20
Switch(config)# spanning-tree vlan 10 priority 24576
Switch(config)# spanning-tree vlan 20 priority 28676
```

### **Состояния портов в PVST+**

**Такие же, как в классическом 802.1D, но для каждого VLAN отдельно:**

| Состояние | Время | Что происходит | Назначение |
|-----------|-------|----------------|------------|
| **Blocking** | До 20 сек | Порт только слушает BPDU. Не учит MAC, не пересылает данные. | Ожидание стабилизации топологии |
| **Listening** | 15 сек | Определяет свою роль (RP/DP/Alt). Отправляет/получает BPDU. | Участие в выборах, но без данных |
| **Learning** | 15 сек | Заполняет MAC-таблицу. Все еще не пересылает данные. | Подготовка к пересылке без флудинга |
| **Forwarding** | - | Полная работоспособность | Для Root Port и Designated Port |
| **Disabled** | - | Выключен административно | - |

**Важно:** Порты могут находиться в **разных состояниях для разных VLAN**! Например:
- Порт может быть **Forwarding для VLAN 10** (Designated Port)
- И одновременно **Blocking для VLAN 20** (Alternate Port)

**Проверить можно командой:**
```bash
Switch# show spanning-tree interface Gig1/0/1 detail
! Покажет состояния порта для каждого VLAN
```

### **Трафик BPDU в PVST+**

**Это основной недостаток PVST+ — высокий overhead:**

1. **Каждый VLAN отправляет свои собственные BPDU**
2. **BPDU идут в Native VLAN (по умолчанию VLAN 1)** для совместимости с обычным STP
3. **Мультикаст-адрес:** `01-00-0C-CC-CC-CD` (Cisco PVST+)
4. **Если на транке 100 VLAN, то каждые 2 секунды отправляется 100 BPDU!**

**Формат BPDU PVST+:**
- Заголовок LLC: DSAP 0xAA, SSAP 0xAA, Control 0x03 (SNAP)
- OUI Cisco: 0x00000C
- Тип: 0x010B (PVST+)
- Данные: VLAN ID, Bridge ID, Root Path Cost и т.д.

---

## **2. Rapid PVST+ (Rapid Per-VLAN Spanning Tree Plus)**

### **Суть и эволюция**
**Rapid PVST+ — это PVST+, но на основе 802.1w RSTP вместо 802.1D.**  
По сути, это **быстрая версия PVST+** со всеми преимуществами RSTP.

### **Ключевые улучшения по сравнению с PVST+**

| Аспект | PVST+ (на основе 802.1D) | Rapid PVST+ (на основе 802.1w) |
|--------|---------------------------|--------------------------------|
| **Основа** | Медленный 802.1D | Быстрый 802.1w RSTP |
| **Время сходимости** | 30-50 секунд | **1-2 секунды** |
| **Состояния портов** | 5 (Blocking, Listening, Learning, Forwarding, Disabled) | **3 (Discarding, Learning, Forwarding)** |
| **Роли портов** | Root, Designated, Blocking | **Root, Designated, Alternate, Backup** |
| **BPDU Generation** | Только Root Bridge | **Любой коммутатор** (если не получает BPDU) |
| **Edge Ports** | PortFast (отдельная настройка) | **Edge Port (встроено в стандарт)** |
| **Механизмы** | Только таймеры | **Proposal/Agreement, Link Type** |

### **Структура Bridge ID в Rapid PVST+**

**Абсолютно идентична PVST+!**  
Тот же формат: [Приоритет + VLAN ID] + MAC-адрес

```
Bridge ID = (Приоритет + VLAN ID) + MAC
```

**Пример конфигурации для балансировки:**
```bash
! Включение Rapid PVST+
Switch(config)# spanning-tree mode rapid-pvst

! Настройка балансировки
Switch(config)# spanning-tree vlan 10 root primary    ! Для VLAN 10 - Root
Switch(config)# spanning-tree vlan 20 root secondary  ! Для VLAN 20 - Backup Root
! или точная настройка приоритетов
Switch(config)# spanning-tree vlan 10 priority 24576
Switch(config)# spanning-tree vlan 20 priority 28672
```

### **Состояния портов в Rapid PVST+**

**Упрощенная модель (как в RSTP):**

| Состояние | Аналог в 802.1D | Что делает | Для каких ролей |
|-----------|-----------------|------------|-----------------|
| **Discarding** | Blocking + Listening | Не пересылает данные, только BPDU | Alternate, Backup, Disabled |
| **Learning** | Learning | Учит MAC-адреса | Переходное состояние |
| **Forwarding** | Forwarding | Полная работоспособность | Root Port, Designated Port |

**Ключевое отличие:** Нет отдельных состояний Blocking и Listening — все объединено в Discarding.

### **Роли портов в Rapid PVST+ (дополненные)**

1. **Root Port** — лучший путь к Root Bridge (как обычно)
2. **Designated Port** — пересылает трафик в сегменте
3. **Alternate Port** — резервный путь к Root Bridge (блокирован)
4. **Backup Port** — резервный порт на том же коммутаторе (редко)
5. **Edge Port** — порт к конечному устройству (аналог PortFast)

### **Процесс Proposal/Agreement в Rapid PVST+**

**Это "секретный соус" быстрой сходимости:**

1. Когда линк поднимается, оба порта начинают в **Discarding**.
2. Один коммутатор отправляет **BPDU с флагом Proposal** (P).
3. Если сосед согласен (у него этот порт будет Root Port), он:
   - **Блокирует все не-Edge порты**
   - Отправляет **BPDU с флагом Agreement** (A)
4. Инициатор сразу переходит в **Forwarding**.
5. Сосед затем восстанавливает свои порты через тот же процесс.

**Результат:** Вся цепочка линков может перейти в Forwarding за **миллисекунды**, а не за 30 секунд.

### **Настройка и Best Practices**

```bash
! 1. Включение Rapid PVST+
Switch(config)# spanning-tree mode rapid-pvst

! 2. Назначение Root Bridge для VLAN
Switch(config)# spanning-tree vlan 1-100 root primary
Switch(config)# spanning-tree vlan 101-200 root secondary

! 3. Настройка Edge Port (бывший PortFast)
Switch(config)# interface range Gig1/0/1-24
Switch(config-if)# spanning-tree portfast
! или для всех access портов глобально
Switch(config)# spanning-tree portfast default

! 4. Защита (Hardening)
Switch(config-if)# spanning-tree bpduguard enable  ! Отключит порт при получении BPDU
Switch(config-if)# spanning-tree guard root        ! Защита Root Bridge

! 5. Оптимизация таймеров (опционально, осторожно!)
Switch(config)# spanning-tree vlan 1 hello-time 1
Switch(config)# spanning-tree vlan 1 forward-time 4
Switch(config)# spanning-tree vlan 1 max-age 6
```

### **Преимущества и недостатки Rapid PVST+**

**Плюсы:**
- Быстрая сходимость (1-2 сек vs 50 сек)
- Балансировка нагрузки по VLAN
- Интеграция с Cisco-экосистемой
- Более предсказуемое поведение, чем MSTP

**Минусы:**
- **Проприетарный Cisco** (нет в других вендорах)
- **Высокий overhead BPDU** (особенно с большим количеством VLAN)
- **Масштабируемость хуже, чем у MSTP**
- Требует больше CPU при большом количестве VLAN

### **Когда использовать Rapid PVST+?**

1. **Сети среднего размера** (до 100 коммутаторов)
2. **Однородная Cisco-среда**
3. **Когда нужна простая балансировка** "один VLAN — один путь"
4. **Когда нет ресурсов или навыков для MSTP**
5. **Временное решение** перед миграцией на MSTP

### **Диагностические команды**

```bash
! Основная информация по VLAN
Switch# show spanning-tree vlan 10

! Детали по интерфейсу
Switch# show spanning-tree interface Gig1/0/1 detail

! Корневой мост для VLAN
Switch# show spanning-tree root

! Статистика BPDU
Switch# show spanning-tree summary
Switch# show spanning-tree bridge

! Отладка (осторожно!)
Switch# debug spanning-tree events
Switch# debug spanning-tree bpdu
```

### **Проблемы и решения**

**Проблема 1: Высокая загрузка CPU при многих VLAN**
- **Решение:** Уменьшить количество VLAN с STP, перейти на MSTP

**Проблема 2: Непредсказуемый Root Bridge**
- **Решение:** Всегда назначать Root Bridge вручную
```bash
Switch(config)# spanning-tree vlan 1-4094 root primary
```

**Проблема 3: Петели при подключении сторонних коммутаторов**
- **Решение:** BPDU Guard на всех access-портах
```bash
Switch(config-if)# spanning-tree bpduguard enable
```

---

## **3. Сравнение PVST+ и Rapid PVST+**

| Критерий | **PVST+** | **Rapid PVST+** | **Рекомендация** |
|----------|-----------|-----------------|------------------|
| **Скорость сходимости** | 30-50 сек | **1-2 сек** | Rapid PVST+ всегда лучше |
| **Стандарт** | Cisco | Cisco | Оба проприетарные |
| **Основа** | 802.1D | 802.1w | Rapid PVST+ современнее |
| **Балансировка** | Да | Да | Одинаково |
| **CPU Нагрузка** | Высокая | Высокая | Одинаково (много BPDU) |
| **Практическое применение** | **Устарел, не использовать** | **Текущий стандарт для Cisco** | Использовать Rapid PVST+ |

## **Вывод для инженера**

**Rapid PVST+ — это "рабочая лошадка" в Cisco-сетях среднего размера.**  
Он дает хороший баланс между функциональностью (балансировка по VLAN) и простотой настройки.

**Однако помните о недостатках:**
1. Не масштабируется на тысячи VLAN
2. Проприетарный (проблемы в mixed-vendor средах)
3. Overhead BPDU трафика

**Моя рекомендация:**
- Для сетей до **50 коммутаторов и 200 VLAN** — **Rapid PVST+** отличный выбор
- Для сетей большего масштаба — планируйте миграцию на **MSTP (802.1s)**
- Всегда используйте **BPDU Guard, Root Guard, Loop Guard** для защиты
- Всегда **вручную назначайте Root Bridge**!

**Финальная команда для проверки:**
```bash
Switch# show spanning-tree summary
Switch is in rapid-pvst mode
Root bridge for: VLAN0010, VLAN0020
Extended system ID           is enabled
PortFast Default             is disabled
PortFast BPDU Guard Default  is disabled
PortFast BPDU Filter Default is disabled
Loopguard Default            is disabled
...
```