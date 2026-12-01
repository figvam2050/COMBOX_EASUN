# COMBOX_EASUN

Прошивка та інструментарій для **COM-Box (GD32F305RC)**, призначений для інтеграції гібридного інвертора **Easun ISolar-SMG-III-6.2KW-Wifi** з батарейним банком **Vision V-LFP48100** (15S LiFePO4).

---

## Основні можливості

- **Зв'язок з батареями Vision V-LFP48100** по шині RS485 (моніторинг напруги кожної комірки, струмів, температур, SOC, тривог BMS).
- **Взаємодія з інвертором Easun ISolar-SMG-III-6.2KW-Wifi** по **RS485** (протокол `LI2` / Pylon US2000 9600 bps або `LI4`) та **RS232** (Modbus RTU).
- **Апаратний захист LiFePO4:**
  - Контроль комірок: Cell OVP (**3.65 В**), Cell UVP (**2.50 В**).
  - Температурний захист від заряду на морозі (**< +2 °C**).
  - Автоматичне балансування та керування лімітами струму заряду/розряду.

---

## Документація проєкту

- [EASUN_SMG_III_PROTOCOL.md](EASUN_SMG_III_PROTOCOL.md) — розпіновка портів інвертора, налаштування `Program 05/25/41–45`, карти регістрів Modbus RTU, коди помилок і попереджень.
- [ISolar-SMG-III-6.2KW -Wifi.pdf](ISolar-SMG-III-6.2KW%20-Wifi.pdf) — офіційний мануал інвертора (`371-00010-05`).
- [PORT_MAPPING.md](PORT_MAPPING.md) — розпіновка COM-Box (GD32F305RC) та комунікаційних кабелів.
- [SAFETY_AND_ALARMS.md](SAFETY_AND_ALARMS.md) — пороги безпеки LiFePO4, аварійні режими та захисні алгоритми.
- [BALANCE_AUTO.md](BALANCE_AUTO.md) — логіка автоматичного балансування батарей.
- [USER_MANUAL.md](USER_MANUAL.md) — детальна інструкція користувача.
- [AGENTS.md](AGENTS.md) — інженерні правила та стандарти розробки в репозиторії.

---

## Збірка проєкту (PlatformIO)

```bash
# Збірка прошивки
pio run

# Очистка збірки
pio run -t clean
```

---

## Репозиторій

- GitHub: [figvam2050/COMBOX_EASUN](https://github.com/figvam2050/COMBOX_EASUN)
