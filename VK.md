## Доступные методы для обращения к API ВКонтакте.

### _string_ SendRequest(method, version, Data, proxy)
Тип | Аргумент | Описание
--- | --- | --- 
string | method | Метод VK API
string | version | Версия API для запроса
string | Data | Аргументы в формате (arg1&arg2...&arg100)
string | proxy | Прокси в формате ip:port

Возвращает ответ сервера на запрос к указанному методу VKAPI, используя указанные параметры, прокси сервер.
```lua
response = VK:SendRequest('utils.resolveScreenName', '5.124', 'screen_name=durov', '127.0.0.1:8080')
```