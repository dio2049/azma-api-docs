# 📋 API Документация - Проверка Статуса Самозанятого

## 🔍 Общая информация

**Base URL**: `https://ya.azma.uz`  
**Версия API**: v0.1.0  
**Формат данных**: JSON  
**Кодировка**: UTF-8  

---

## 🔐 Аутентификация

Все запросы требуют авторизации через **Bearer Token** в заголовке:

```http
Authorization: Bearer ВАШ_ТОКЕН_ЗДЕСЬ
```

**Получение токена**: Обратитесь к администратору для получения токена доступа.

---

## 📊 Проверка Статуса Самозанятого

### **Endpoint**
```
GET /driver/status/{pinfl}
```

### **Описание**
Проверяет статус самозанятого физического лица в государственном реестре по ПИНФЛ и паспортным данным.

### **Параметры**

#### **Path Parameters**
| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| `pinfl` | string | ✅ Да | ПИНФЛ (14 цифр) |

#### **Query Parameters**  
| Параметр | Тип | Обязательный | Описание | Пример |
|----------|-----|--------------|----------|---------|
| `passport_series` | string | ✅ Да | Серия паспорта (2 буквы) | `AA` |
| `passport_number` | string | ✅ Да | Номер паспорта (только цифры) | `1234567` |

### **Пример запроса**

```bash
curl -X GET "https://ya.azma.uz/driver/status/12345678901234?passport_series=AA&passport_number=1234567" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

```javascript
// JavaScript/Node.js
const response = await fetch('https://ya.azma.uz/driver/status/12345678901234?passport_series=AA&passport_number=1234567', {
  method: 'GET',
  headers: {
    'Authorization': 'Bearer ВАШ_ТОКЕН_ЗДЕСЬ',
    'Content-Type': 'application/json'
  }
});

const data = await response.json();
console.log(data);
```

```python
# Python
import requests

url = "https://ya.azma.uz/driver/status/12345678901234"
headers = {
    "Authorization": "Bearer ВАШ_ТОКЕН_ЗДЕСЬ"
}
params = {
    "passport_series": "AA",
    "passport_number": "1234567"
}

response = requests.get(url, headers=headers, params=params)
data = response.json()
print(data)
```

### **Успешный ответ**

**HTTP Status**: `200 OK`

```json
{
  "name": "Иванов Иван Иванович",
  "pinfl": "12345678901234",
  "registered_at": "2023-01-15",
  "unregistered_at": null,
  "selfemployment_status": 1
}
```

#### **Описание полей ответа**

| Поле | Тип | Описание |
|------|-----|----------|
| `name` | string | Полное ФИО самозанятого |
| `pinfl` | string | ПИНФЛ (повторяет переданный в запросе) |
| `registered_at` | string\|null | Дата регистрации как самозанятый (YYYY-MM-DD) |
| `unregistered_at` | string\|null | Дата снятия с учета (YYYY-MM-DD) или `null` если активен |
| `selfemployment_status` | integer | **1** - активный самозанятый, **0** - не активный |

### **Примеры ответов**

#### ✅ **Активный самозанятый**
```json
{
  "name": "Петров Петр Петрович",
  "pinfl": "98765432109876",
  "registered_at": "2023-03-20",
  "unregistered_at": null,
  "selfemployment_status": 1
}
```

#### ❌ **Неактивный самозанятый** 
```json
{
  "name": "Сидоров Сидор Сидорович",
  "pinfl": "11111111111111",
  "registered_at": "2022-05-10",
  "unregistered_at": "2023-08-15",
  "selfemployment_status": 0
}
```

---

## ⚠️ Обработка ошибок

### **Ошибки валидации**

#### **Неверный формат ПИНФЛ**
**HTTP Status**: `400 Bad Request`
```json
{
  "detail": "Invalid PINFL format. Must be 14 digits."
}
```

#### **Неверная серия паспорта**
**HTTP Status**: `400 Bad Request`
```json
{
  "detail": "Invalid passport series. Must be 2 letters."
}
```

#### **Неверный номер паспорта**
**HTTP Status**: `400 Bad Request`
```json
{
  "detail": "Invalid passport number. Must contain only digits."
}
```

### **Ошибки авторизации**

#### **Отсутствует токен**
**HTTP Status**: `401 Unauthorized`
```json
{
  "detail": "Not authenticated"
}
```

#### **Неверный токен**
**HTTP Status**: `401 Unauthorized`
```json
{
  "detail": "Invalid authentication token"
}
```

#### **Недостаточно прав**
**HTTP Status**: `403 Forbidden`
```json
{
  "detail": "Not enough permissions"
}
```

### **Ошибки данных**

#### **Лицо не найдено**
**HTTP Status**: `404 Not Found`
```json
{
  "detail": "Driver not found in government registry"
}
```

#### **Проблемы с государственным сервисом**
**HTTP Status**: `503 Service Unavailable`
```json
{
  "detail": "Government service error. Please try again later."
}
```

### **Лимиты запросов**

#### **Превышен лимит**
**HTTP Status**: `429 Too Many Requests`
```json
{
  "detail": "Rate limit exceeded: 30 per 1 second"
}
```

---

## 📝 Rate Limiting

**Лимит**: 30 запросов в секунду на IP-адрес

При превышении лимита сервер вернет ошибку `429 Too Many Requests`. Рекомендуется добавить задержки между запросами.

---

## 🔍 Коды статусов

| HTTP Code | Описание |
|-----------|----------|
| `200` | ✅ Успешный запрос |
| `400` | ❌ Ошибка в параметрах запроса |
| `401` | ❌ Ошибка авторизации |
| `403` | ❌ Недостаточно прав доступа |
| `404` | ❌ Данные не найдены |
| `429` | ❌ Превышен лимит запросов |
| `503` | ❌ Сервис временно недоступен |

---

## 💡 Рекомендации по интеграции

### **1. Обработка ошибок**
Всегда проверяйте HTTP статус код и обрабатывайте ошибки:

```javascript
if (response.status === 200) {
  // Успешный ответ
  const data = await response.json();
} else if (response.status === 404) {
  // Лицо не найдено в реестре
  console.log("Самозанятый не найден");
} else if (response.status === 503) {
  // Временная проблема - повторить позже
  console.log("Сервис временно недоступен");
}
```

### **2. Retry логика**
При ошибках `503` рекомендуется повторить запрос через некоторое время:

```python
import time
import requests

def check_driver_status(pinfl, passport_series, passport_number, max_retries=3):
    for attempt in range(max_retries):
        try:
            response = requests.get(url, headers=headers, params=params)
            if response.status_code == 503:
                time.sleep(2 ** attempt)  # Экспоненциальная задержка
                continue
            return response.json()
        except requests.RequestException:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)
```

### **3. Валидация данных**
Проверяйте входные данные перед отправкой запроса:

```python
def validate_pinfl(pinfl):
    return pinfl.isdigit() and len(pinfl) == 14

def validate_passport_series(series):
    return len(series) == 2 and series.isalpha()

def validate_passport_number(number):
    return number.isdigit()
```

---

## 🚀 Быстрый старт

### **Шаг 1**: Получите токен доступа у администратора

### **Шаг 2**: Сделайте тестовый запрос
```bash
curl -X GET "https://ya.azma.uz/driver/status/12345678901234?passport_series=AA&passport_number=1234567" \
  -H "Authorization: Bearer ВАШ_ТОКЕН"
```

### **Шаг 3**: Интегрируйте в свое приложение

---

## 📞 Поддержка

По вопросам интеграции и техническим проблемам обращайтесь:
- **Email**: khakimovdiyor12@gmail.com
- **Telegram**: @khakimovdiyor
- **Телефон**: +998 (20) 004-20-49

---

## 📄 Changelog

### v0.1.0 (текущая версия)
- ✅ Базовая проверка статуса самозанятого
- ✅ JWT авторизация  
- ✅ Rate limiting
- ✅ Валидация входных данных
