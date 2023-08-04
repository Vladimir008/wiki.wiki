# Новый АПИ СRM
## Контайнер|Container
Контейнер сервисов является источником инстансов сервисов в [новом API CRM](https://dev.1c-bitrix.ru/api_d7/bitrix/crm/crm_new_api.php).<br/>
Описание методов: https://dev.1c-bitrix.ru/api_d7/bitrix/crm/service/container.php<br/>
Пример
<pre>
<code>
use Bitrix\Crm\Service;
$container = Service\Container::getInstance ();
$router = $container->getRouter();
// идентично
// $router = DI\ServiceLocator::getInstance()->get('crm.service.router');
$entityTypeId = \CCrmOwnerType::Deal;
$factory = $container->getFactory($entityTypeId );
if (!$factory)
{
    echo 'factory not found' ;
}
</code>
</pre>
## Фабрика | Factory
Абстрактный класс фабрики. Воспроизводит паттерн проектирования "Абстрактная фабрика", где для каждого типа сущности есть своя фабрика.<br/>

Реализация фабрики для каждого типа возвращает набор классов, специфичных именно для этого типа.<br/>

Сервис фабрики является входной точкой всегда, когда необходимо работать с данными, специфичными для конкретного типа сущности.<br/>

Инстанс фабрики получается из [контейнера сервисов](https://dev.1c-bitrix.ru/api_d7/bitrix/crm/service/container.php).<br/>
Описание методов https://dev.1c-bitrix.ru/api_d7/bitrix/crm/service/factory.php
### Примеры
<pre>
<code>
use Bitrix\Crm\Service;
$factory = Service\Container::getInstance()->getFactory(\CCrmOwnerType::Quote);
if ($factory->isStagesEnabled ())
{
    $stages = $factory->getStages();
}
// все элементы без учета прав доступа
$allItems = $factory->getItems([]);
// элементы с учетом прав доступа на чтение для текущего пользователя
$items = $factory->getItemsFilteredByPermissions([]);
</code>
</pre>