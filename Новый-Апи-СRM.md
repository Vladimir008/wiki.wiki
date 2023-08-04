# Новый АПИ СRM
## Контайнер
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