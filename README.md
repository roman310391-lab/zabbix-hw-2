# Домашнее задание к занятию «Система мониторинга Zabbix. Часть 2»

**Студент:** Роман Кузнецов

---

## Задание 1. Создание шаблона `Zadanie_1`

В веб-интерфейсе Zabbix Server в разделе **Data collection → Templates** создан собственный шаблон **`Zadanie_1`** с двумя элементами данных (`Items`):
- **`CPU utilization`** — ключ `system.cpu.util[,user,avg1]`, тип `Numeric (float)`, единицы `%`, интервал `30s`.
- **`Memory utilization`** — ключ `vm.memory.size[pused]`, тип `Numeric (float)`, единицы `%`, интервал `30s`.

![Шаблон Zadanie_1](Screenshot_7.1.png)

---

## Задание 2 и 3. Хосты и привязка шаблона `Zadanie_1`

Добавлены и настроены два хоста с установленным Zabbix Agent:
- **`kuznetsovr-1`** (`127.0.0.1:10050`, Debian 13, Zabbix Server + Agent)
- **`kuznetsovr-2`** (`192.168.56.20:10050`, Ubuntu 24.04 Noble, `roman-mail`)

К обоим хостам привязан созданный шаблон **`Zadanie_1`**. Статус подключения у обоих хостов — **Enabled**, доступность — зелёный значок **`ZBX`**.

![Хосты с привязанным шаблоном Zadanie_1](Screenshot_8.png)

### Проверка поступления данных (`Monitoring → Latest data`)

![Последние данные — фильтр](Screenshot_6.png)

![Последние данные — значения CPU и Memory](Screenshot_7.png)

---

## Задание 4. Кастомный дашборд «Задание 4»

В разделе **Dashboards** создан дашборд **`Задание 4`** с двумя графиками для хостов `kuznetsovr-1` и `kuznetsovr-2`:
- **`CPU utilization (%)`**
- **`Memory utilization (%)`**

![Дашборд Задание 4](Screenshot_7.2.png)

