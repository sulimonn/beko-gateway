# BekoGateway (HTTP JSON -> App2App Intent -> JSON)

Это каркас Gateway-APK для BEKO 400 TR (Android 7.1 / API 25).

## Что умеет
- Поднимает локальный HTTP сервер (NanoHTTPD) на порту 8080 (настраивается).
- Принимает JSON-запросы:
  - POST /api/payment/sale
  - POST /api/payment/refund
  - POST /api/payment/reversal
  - POST /api/batch/close
  - POST /api/payment/cancel
  - POST /api/receipt/print
  - GET  /api/status
  - GET  /api/ping
- Преобразует JSON в App2App Intent (extras), запускает платежное приложение и ждёт результат.
- Возвращает стандартный JSON-ответ.

## ВАЖНО (что нужно заполнить)
В Settings (в приложении) укажи:
- Payment App package name (например com.sitech.paymentapp)
- Action для каждой операции (SALE/REFUND/REVERSAL/BATCH_CLOSE/CANCEL/PRINT)

## Сборка APK
Открыть проект в Android Studio → Build > Build APK(s)
или CLI:
./gradlew :app:assembleDebug

APK будет в: app/build/outputs/apk/debug/app-debug.apk
