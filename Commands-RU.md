# Комманды Oxygen: Daily Rewards
Команды модулей регистрируются как аргументы команд Core: "/oxygenc", "/oxygens" and "/oxygenop".

### Сервер - Операторы

**Перезагрузить ежедневные награды:** "/oxygenop dailyrewards -reload-rewards"

**Сброс статуса "получено" для последней полученной награды:** "/oxygenop dailyrewards -reset-latest-reward {target}"

**Установка количества полученных наград (дней, за которые полученны награды):** "/oxygenop dailyrewards -set-days-rewarded {target} {value}"

### Сервер - Игроки

**Получить ежедневную награду:** "/oxygens dailyrewards -claim"

Команда может быть использована для получения награды без использования меню.
 
### Клиент

**Открыть меню ежедневных наград:** "/oxygenc dailyrewards"