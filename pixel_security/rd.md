# 🔒 Архитектура аппаратной и программной безопасности Google Pixel: Глубокий анализ Titan M2 и Trusty OS

> **Исследовательский отчет по аппаратно-изолированным средам выполнения (TEE, Secure Element, RISC-V OpenTitan)**

---

## 1. Введение: Эволюция мобильной безопасности и парадигма Zero Trust

Эволюция мобильных устройств от простых средств связи до универсальных вычислительных платформ, выступающих в роли первичных аутентификаторов (включая стандарты **FIDO2** и **Passkeys**), криптографических токенов, хранилищ корпоративных данных и цифровых ключей, радикально изменила модель угроз для конечных точек. 

В условиях, когда компрометация мобильного терминала может привести к несанкционированному доступу в критические инфраструктуры корпоративных и государственных сетей, архитектура безопасности требует перехода от исключительно программных методов защиты к аппаратно-изолированным средам.

> [!WARNING]
> **Единая точка отказа монолитных ОС:**  
> Традиционные операционные системы, полагающиеся исключительно на монолитное ядро (например, ядро Linux в Android), имеют критическую уязвимость: получение злоумышленником прав суперпользователя (**Root**) или эксплуатация уязвимости нулевого дня в ядре предоставляет полный доступ ко всем криптографическим ключам и данным в оперативной памяти.

Для нейтрализации этого масштабного класса угроз современные архитектуры внедряют принципы **Zero Trust (Нулевого доверия)** непосредственно на физическом, аппаратном уровне. 

Центральными элементами этой архитектуры в смартфонах Google Pixel (начиная с Pixel 6 и заканчивая современными моделями) выступают:
1. Выделенный криптографический сопроцессор **Titan M2** (Secure Element).
2. Доверенная среда выполнения (**Trusted Execution Environment — TEE**) на базе **Trusty OS**.

Взаимодействие этих компонентов формирует многоуровневый эшелон защиты, устойчивый как к логическим атакам на программное обеспечение, так и к физическому вмешательству (Fault Injection, Side-Channel Analysis).

---

## 2. Аппаратный базис: Микроархитектура криптопроцессора Titan M2

Фундаментальной проблемой большинства мобильных чипсетов (System-on-Chip, SoC) является совместное использование вычислительных и микроархитектурных ресурсов. 

> [!NOTE]
> **Ограничения ARM TrustZone:**  
> Даже при использовании логической изоляции ARM TrustZone, доверенная и недоверенная среды вынуждены делить общий кристалл ЦПУ, общие кэши (L1, L2, L3) и домены питания. Это создает вектор для микроархитектурных атак через сбои напряжения (**Plundervolt**) или анализ задержек кэша (**Cache Timing Attacks**).

```mermaid
flowchart TD
    subgraph SoC ["Основной SoC Google Tensor"]
        CPU[Ядра ARM Cortex] <--> L3[Общий кэш L3]
        L3 <--> RAM[Общая RAM LPDDR5]
    end
    
    subgraph AirGap ["Физическая изоляция (Air-Gapped)"]
        direction TB
        Bus[Изолированная система шин]
    end

    subgraph SE ["Secure Element: Titan M2"]
        RISCV[Ядро RISC-V OpenTitan] <--> CryptoHW[Аппаратные ускорители AES/ECDSA/SHA]
        RISCV <--> SecureRAM[Изолированная SRAM]
        RISCV <--> OTP[Лазерная OTP Память]
        RISCV <--> Sensors[Сетка Active Shield & Датчики]
    end

    SoC <== "SPI / I2C / Hardware Reset Line" ==> SE
```

### 2.1. Внутренняя компонентная база Titan M2
Сопроцессор **Titan M2** представляет собой физически обособленный микроконтроллер на базе открытой архитектуры **RISC-V** (проект **OpenTitan**). Открытость RTL-кода позволяет независимо верифицировать чип на отсутствие аппаратных закладок.

* **SRAM (Статическая память)**: Используется для хранения промежуточных вычислений и эфемерных ключей. Контроллер автоматически зануляет содержимое при отклонениях в питании или программном сбросе.
* **ROM (ПЗУ)**: Содержит неизменяемый заводской загрузочный код (**Boot ROM**), служащий абсолютным аппаратным корнем доверия (*Hardware Root of Trust*).
* **Защищенная Flash-память**: Хранит секреты пользователей, счетчики неудачных попыток аутентификации и бинарные файлы доверенных апплетов.
* **OTP (One-Time-Programmable)**: Память однократной записи, где лазером выжжены уникальные идентификаторы чипа и корневые ключи аттестации (**Hardware Bound Keys — HBK**).
* **TRNG (True Random Number Generator)**: Аппаратный генератор истинно случайных чисел на основе аналоговых физических шумов кристалла.

---

### 2.2. Аппаратное посредничество при загрузке (Secure Boot Interposition)

Titan M2 выполняет активную роль в обеспечении процесса безопасной загрузки основного процессора Google Tensor.

```mermaid
sequenceDiagram
    autonumber
    participant Power as Подача питания
    participant Titan as Titan M2 (Secure Element)
    participant Flash as Flash-память Прошивки
    participant Tensor as Google Tensor (Main AP)

    Power->>Titan: Инициализация Titan M2
    Titan->>Tensor: Принудительное удержание линии Reset (LOW)
    Titan->>Flash: Побайтовое чтение прошивки Bootloader AP
    Titan->>Titan: Математическая проверка подписи (Public Key Google)
    
    alt Подпись Валидна
        Titan->>Tensor: Снятие блокировки линии Reset (HIGH)
        Tensor->>Tensor: Старт загрузки ядра Linux / Android
    else Подпись Недействительна / Rollback Detected
        Titan->>Titan: Переход в режим Паники (Chip Panic)
        Titan->>Tensor: Линия Reset остается заблокированной (Устройство не загружается)
    end
```

> [!IMPORTANT]
> **Аппаратная защита от откатов версий (Anti-Rollback):**  
> Titan M2 сверяет **Security Version Number (SVN)** прошивки с перманентно записанным значением в защищенной памяти. Запуск прошивки с меньшим SVN аппаратно блокируется, предотвращая эксплуатацию исправленных уязвимостей (N-day exploits).

---

### 2.3. Физическая защита (Anti-Tampering) и Сертификация

Для противодействия инвазивным атакам (декапсуляция, зондирование микроконтактов FIB, лазерные инъекции ошибок Fault Injection) чип оснащен микроскопической сеткой токопроводящих дорожек **Active Shield**.

> [!IMPORTANT]
> **Международная сертификация Common Criteria:**  
> Titan M2 прошел деструктивные и логические испытания в лаборатории SGS Brightsight и получил сертификат **Common Criteria PP0084 (AVA_VAN.5)** — высший уровень устойчивости к атакам.  
> В рамках соглашения **CCRA** данный сертификат признается государственными органами (включая **ДССЗЗІ** в Украине), что позволяет использовать устройства Pixel в защищенных правительственных и корпоративных сетях без повторной локальной сертификации.

#### Сравнение компонентов системы Pixel:

| Характеристика | Google Tensor (Основной SoC) | Titan M2 (Secure Element) |
| :--- | :--- | :--- |
| **Базовая архитектура** | ARM Cortex (Многоядерная) | Открытая спецификация RISC-V (OpenTitan) |
| **Память** | Общая LPDDR5 | Изолированная SRAM, ROM, Flash, OTP |
| **Домен питания** | Динамический | Изолированный, под защитой Active Shield |
| **Уровень исполнения** | Android OS (Ядро Linux) | Изолированные микропрограммы (Applets) |
| **Основная функция** | Приложения, ИИ, Графика | Криптография, Secure Boot, API Weaver |

---

## 3. Программная изоляция процессов: Архитектура Trusty OS

### 3.1. Разделение миров в ARM TrustZone

Технология ARM TrustZone физически разделяет вычислительные мощности и оперативную память процессора Google Tensor на два домена:

```mermaid
graph TB
    subgraph NonSecure ["Non-Secure World (Normal World)"]
        AndroidApp[Приложения Android] --> HAL[Android HAL Services]
        HAL --> LinuxKernel[Ядро Linux / Драйвер /dev/trusty-ipc-dev0]
    end

    subgraph HardwareBarrier ["Аппаратный барьер TrustZone (SMC Instruction)"]
        SecureMonitor[Secure Monitor Firmware]
    end

    subgraph SecureWorld ["Secure World (Trusted Execution Environment)"]
        TrustyKernel[Микроядро Trusty OS]
        TrustyKernel --> Gatekeeper[Gatekeeper TA]
        TrustyKernel --> KeyMint[KeyMint / Keymaster TA]
        TrustyKernel --> Biometrics[Biometrics TA]
    end

    LinuxKernel == "Инструкция SMC (Secure Monitor Call)" ==> SecureMonitor
    SecureMonitor ==> TrustyKernel
```

---

### 3.2. Механизм аппаратного переключения контекста (SMC IPC)

Обмен данными между ядром Linux и Trusty OS происходит через строго регламентированный механизм:

```mermaid
sequenceDiagram
    autonumber
    participant App as Android HAL
    participant Driver as Linux Driver (/dev/trusty-ipc-dev0)
    participant Monitor as Secure Monitor
    participant Trusty as Trusty OS (Secure World)
    participant Titan as Titan M2 (SE)

    App->>Driver: Запись структуры запроса (Payload)
    Driver->>Monitor: Вызов инструкции SMC (Приостановка ядра Linux)
    Monitor->>Trusty: Передача контекста микроядру Trusty
    Trusty->>Trusty: Валидация структуры и размера запроса
    Trusty->>Titan: Безопасное обращение к криптомодулю
    Titan-->>Trusty: Возврат криптографического ответа
    Trusty->>Monitor: Передача результата в защищенный буфер
    Monitor->>Driver: Возобновление работы ядра Linux
    Driver-->>App: Возврат ответа приложения HAL
```

> [!NOTE]
> **Изоляция биометрических данных:**  
> Сканер отпечатка пальца или лица передает сырые данные напрямую в Trusty OS по изолированному каналу SPI. В Android возвращается только булев результат: `TRUE` (разрешено) или `FALSE` (отказано).

---

## 4. Механизмы защиты данных и пофайловое шифрование (FBE)

В Android используется пофайловое шифрование (**File-Based Encryption — FBE**) на базе подсистемы `fscrypt`.

### Классы хранилища:
1. **Device Encrypted (DE) storage**: Зашифровано ключом устройства (**HBK**). Доступно сразу после включения устройства до ввода пароля (**Direct Boot**).
2. **Credential Encrypted (CE) storage**: Зашифровано ключом на основе учетных данных пользователя. Данные (почта, мессенджеры, файлы) расшифровываются только после первого ввода PIN/пароля.

---

### 4.1. Конвейер вывода ключа CE и API Weaver

```mermaid
flowchart TD
    PIN["Сырой PIN / Пароль пользователя"] --> Scrypt["Функция KDF scrypt (Memory-Hard)"]
    Scrypt --> Gatekeeper["Gatekeeper в Trusty OS (HMAC Check)"]
    Scrypt --> Weaver["Titan M2 Weaver API (Protected Slot)"]
    
    Gatekeeper -- "Auth Token" --> Combine["Формирование applicationId"]
    Weaver -- "16-byte Weaver Secret" --> Combine
    
    Combine --> DecryptSP["Двойная расшифровка Synthetic Password (AES-GCM)"]
    DecryptSP --> ICE["Inline Crypto Engine (Hardware Register)"]
    ICE -- "AES-256-XTS" --> UFS["Расшифровка UFS Накопителя"]
```

> [!IMPORTANT]
> **Hardware-Wrapped Keys (Аппаратно обернутые ключи):**  
> Мастер-ключ CE передается в ядро Linux в виде обернутого блоба. Модуль **Inline Crypto Engine (ICE)** распаковывает его внутри собственных изолированных регистров. Чистый ключ **никогда не попадает в ОЗУ**, защищая систему от атак класса **Cold Boot**.

---

## 5. Устойчивость к перебору (Bruteforce) и Криминалистическая Форензика

### 5.1. Аппаратное дросселирование попыток ввода (Android 16 QPR2)

Защитный секрет **Weaver** заперт внутри Titan M2. Это делает офлайн-перебор на серверах математически невозможным. Атакующий вынужден проводить подбор только онлайн на устройстве под контролем аппаратного таймера Titan M2.

| Количество неверных попыток | Задержка перед следующей попыткой |
| :--- | :--- |
| **Попытки 1 — 4** | `0 секунд` (Мгновенный ответ) |
| **Попытка 5** | `60 секунд` (Обновлено с 30 сек в Android 16) |
| **Попытка 10** | `4 часа` |
| **Попытки 12 — 19** | Экспоненциальная задержка (дни и годы) |
| **Попытка 20** | **Перманентная аппаратная блокировка чипа** |

> [!TIP]
> **Duplicate Guess Detection:**  
> Повторный ввод одного и того же ошибочного PIN-кода не увеличивает счетчик ошибок Titan M2. Сбросить счетчик извне невозможно.

---

### 5.2. Состояния BFU и AFU в мобильной криминалистике

```mermaid
stateDiagram-v2
    [*] --> BFU: Включение / Перезагрузка
    note right of BFU
        Before First Unlock:
        - Ключи CE отсутствуют в RAM и ICE
        - Извлечение данных невозможно (Cellebrite FFS Not Supported)
        - Максимальный уровень защиты
    end note
    
    BFU --> AFU: Ввод верного PIN / Пароля
    note left of AFU
        After First Unlock:
        - Ключи CE загружены в ICE
        - Графический экран блокировки (UI Overlay)
        - Риск атак через USB-стек / RCE
    end note
    
    AFU --> BFU: Inactivity Reboot (Автоперезагрузка через 18 часов)
```

---

## 6. Оценка уязвимостей и красное тестирование (Red Teaming)

На конференции BlackHat USA 2022 команда **Android Red Team** (Фарзан Карими) продемонстрировала цепочку уязвимостей для побега из песочницы Titan M2:

```mermaid
flowchart LR
    Step1[1. OOB Write в задаче Identity через CBOR] --> Step2[2. Переполнение eicCborAppendString]
    Step2 --> Step3[3. ROP-цепочка на RISC-V]
    Step3 --> Step4[4. Выполнение кода в Identity Task]
    Step4 --> Step5[5. Обход ACL через flash_map_page]
    Step5 --> Step6[6. Дамп флеш-страниц Weaver]
    
    style Step1 fill:#f8d7da,stroke:#dc3545
    style Step6 fill:#f8d7da,stroke:#dc3545
```

> [!NOTE]
> **Оперативное устранение:**  
> Компания Google исправила уязвимость проверки CBOR-буфера и политики ACL в микрокоде Titan M2 еще до публичного доклада. Кейс показал, что даже при наличии RCE и Root в Android, атакующему требуется отдельная цепь эксплойтов для TEE и третья — для самого Titan M2.

---

## 7. Интеллектуальная защита от краж (Theft Detection Lock)

В Android 15+ внедрен алгоритм защиты от рывка смартфона из рук при помощи **Tensor Processing Unit (TPU)**:

```mermaid
flowchart TD
    Sensors[Акселерометр + Гироскоп] --> PCC[Private Compute Core / ASI]
    PCC --> TPU[ML-модель кинематики на TPU]
    TPU -- "Детектирование рывка и бега вора" --> Lock[Мгновенная блокировка экрана & Сброс сессий]
    
    style PCC fill:#e2e3e5,stroke:#383d41
    style Lock fill:#f8d7da,stroke:#dc3545
```

> [!IMPORTANT]
> **Изоляция Private Compute Core (PCC):**  
> Среда PCC полностью отрезана от сетевого стека Android. Сенсорные данные и работы ML-моделей обрабатываются **100% локально** и не передаются в облако.

---

## 8. Сравнительный анализ архитектур аппаратной безопасности

```mermaid
graph TD
    subgraph ArchitectureComparison ["Сравнение реализаций Secure Element"]
        Pixel["Google Pixel: Titan M2 (Отдельный RISC-V чип + Active Shield)"]
        Apple["Apple iPhone: Secure Enclave (SoC Integrated ARM)"]
        Samsung["Samsung: Knox Vault (SoC Subsystem)"]
    end
```

| Критерий оценки | Google Pixel (Titan M2) | Apple iPhone (Secure Enclave) | Samsung (Knox Vault) |
| :--- | :--- | :--- | :--- |
| **Архитектура ЦПУ** | Открытая RISC-V (OpenTitan) | Проприетарная ARM | Семейство ARM Cortex-M |
| **Изоляция** | Физически отдельный чип | Выделенный блок на главном SoC | Логически изолированный блок |
| **Операционная система** | Trusty OS (Open-Source) | L4-microkernel derivative | Teegris / Secure OS |
| **Физическая защита** | Active Shield + Датчики | Датчики напряжения/температуры | Мониторы напряжения |
| **Сертификация** | **Common Criteria AVA_VAN.5** | FIPS 140-3 Level 3 / CC | Common Criteria |
| **Верификация Boot** | Аппаратный перехват линии Reset | Boot ROM + SEP | Knox Verified Boot |

---

## 9. Заключение

Аппаратная архитектура Google Pixel, реализованная через тесную интеграцию криптопроцессора **Titan M2** и микроядерной системы **Trusty OS**, формирует эталонную модель **Zero Trust** для мобильных устройств.

Вынос критических функций (деривация ключей FBE, ограничение подбора API Weaver, контроллер Secure Boot) на отдельный RISC-V сопроцессор полностью нивелирует угрозы компрометации ядра Android. А наличие сертификата **Common Criteria PP0084 (AVA_VAN.5)** гарантирует устойчивость системы к физическому взлому, открывая широкие возможности использования устройств Pixel в защищенных корпоративных и государственных инфраструктурах.
