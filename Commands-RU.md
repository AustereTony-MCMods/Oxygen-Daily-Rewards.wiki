# Комманды Oxygen: Daily Rewards
Команды модулей регистрируются как аргументы команд Core: "/oxygenc", "/oxygens" and "/oxygenop".

### Сервер - Операторы

**Сериализовать данные предмета:** "/oxygenop dailyrewards -write-stack {file name}"

Эта команда позволит вам записать данные предмета в json файл, эти данные могут быть использованы для файлов конфигурации наград. Команда позволит корректно записать NBT данные и данные Forge Capabilities предмета. Файл с указанным именем будет создан в папке "./minecraft/config/oxygen/data/server/daily rewards/itemstack/".

**Перезагрузить ежедневные награды:** "/oxygenop dailyrewards -reload-rewards"

### Сервер - Игроки

**Получить ежедневную награду:** "/oxygens dailyrewards -claim"

Команда может быть использована для получения награды без использования меню.
 
### Клиент

**Открыть меню ежедневных наград:** "/oxygenc dailyrewards"