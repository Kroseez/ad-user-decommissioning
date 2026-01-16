# 🧨 AD User Decommissioning Automation

Набор из **трёх PowerShell-скриптов** для корректного и последовательного удаления уволенных пользователей из инфраструктуры Active Directory и Exchange.

Проект предназначен для системных администраторов, которым надо **делать это регулярно, предсказуемо и без ручного ада**.

---

## 🎯 Назначение проекта

Процесс увольнения пользователя разбит на логические этапы:

1. **Отключение учетной записи и фиксация даты**
2. **Очистка членства в группах**
3. **Обработка почтовых ящиков Exchange**

Каждый этап вынесен в отдельный скрипт, чтобы:

* минимизировать ошибки
* упростить аудит
* дать возможность запускать шаги независимо

---

## 🗂 Структура репозитория

```
ad-user-decommissioning/
├── 01_Disable-ADUsers.ps1
├── 02_Cleanup-ADGroups.ps1
├── 03_Exchange-MailboxCleanup.ps1
├── README.md
└── LICENSE
```

Рекомендуется **строго соблюдать порядок выполнения скриптов**.

---

## 1️⃣ Script 1: Disable AD Users & Set Disable Date

### 📌 Описание (RU)

Скрипт:

* находит **активные учетные записи** в указанной OU
* отключает их (`Disable-ADAccount`)
* записывает **дату отключения** в поле `Description`
* корректирует описание, если дата указана в неверном формате
* ведет подробный лог выполнения

Используется как **первый и обязательный этап** процесса увольнения.

### 🔧 Требования

* PowerShell 5.1+
* Модуль `ActiveDirectory`
* Права администратора AD

### ▶️ Запуск

```powershell
.\01_Disable-ADUsers.ps1
```

---

## 2️⃣ Script 2: Cleanup AD Group Memberships

### 📌 Описание (RU)

Скрипт:

* обрабатывает **отключенных пользователей** в указанной OU
* удаляет их **из всех групп**, кроме `Domain Users`
* поддерживает **параллельную обработку** (runspaces)
* сохраняет:

  * основной лог
  * CSV-файл ошибок с детализацией

Подходит для сред с большим количеством групп и пользователей.

### 🔧 Требования

* PowerShell 5.1+
* Модуль `ActiveDirectory`
* Права администратора AD

### ▶️ Запуск

```powershell
.\02_Cleanup-ADGroups.ps1
```

---

## 3️⃣ Script 3: Exchange Mailbox Decommissioning

### 📌 Описание (RU)

Скрипт:

* находит почтовые ящики пользователей в указанной OU
* инициирует перенос ящиков в базу данных уволенных сотрудников
* отключает:

  * Exchange ActiveSync
  * Outlook Web App
* скрывает пользователей из адресной книги (GAL)
* отправляет email-уведомления о миграции
* ведет детальный лог операций

### 🔧 Требования

* PowerShell 5.1+
* Модули `ActiveDirectory` и Exchange
* Права администратора AD и Exchange
* Доступ к Exchange Management Shell

### ▶️ Запуск

```powershell
.\03_Exchange-MailboxCleanup.ps1
```

---

## ⚠️ ВАЖНО

* Все скрипты **изменяют продуктивные объекты AD и Exchange**
* Перед использованием:

  * протестируйте в test OU
  * убедитесь в наличии резервных копий
* Рекомендуется запускать от **служебной учетной записи администратора**

---

## 🌍 English Summary

This repository contains **three PowerShell scripts** that automate the safe decommissioning of Active Directory users and their Exchange mailboxes.

### Workflow:

1. Disable user accounts and store the disable date
2. Remove users from all AD groups except `Domain Users`
3. Migrate and restrict Exchange mailboxes

Each script is independent but designed to be executed **in strict order**.

---

## 📄 License

MIT License. Use, modify, automate, and break responsibly.

---

## 👤 Author

**Kroseez**
System Administrator / PowerShell Enthusiast
