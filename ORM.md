# Выборка данных 
<pre>
 BookTable::getList(array(
       'select' => array(
       'runtime' => array(
            new ORM\Fields\ExpressionField('MAX_AGE', 'MAX(%s)', array('AGE_DAYS'))
        )
  ));
  // SELECT MAX(DATEDIFF(NOW(), PUBLISH_DATE)) AS MAX_AGE FROM my_book
</pre>
В секции runtime можно регистрировать не только Expression поля, но и поля любых других типов. Механизм runtime работает таким образом, что к сущности добавляется новое поле, будто оно было описано в ней изначально в методе getMap. Но такое поле находится в зоне видимости только в рамках одного запроса - в следующем вызове getList такое поле уже будет недоступно, потребуется заново его зарегистрировать.

<pre>
$arBaseGroup = \E24\Module\Entity\BaseUserTarifTable::getList([
	'filter' => [
		
	],
	'select' =>[
		'*',
		'TARIF_GROUP2_' => 'TARIF_GROUP2',
		'GROUP_ID2',
	],
	'runtime' => [
		new \Bitrix\Main\Entity\ReferenceField(
			'TARIF_GROUP2',
			\E24\Module\Entity\TarifGroupTable::class,
			['=this.TARIF_GROUP_ID' => 'ref.ID',]
		),
		new \Bitrix\Main\Entity\IntegerField('GROUP_ID2',[ //TODO Это строка в БД, поставить ли поле в IntegerField?
			'column_name' => 'UF_GROUP_ID',
			'title' => 'Номер Договора (Группы)',
			'required' => true,
			'fetch_data_modification' => function () {
				return [
						function ($value) {
							return "Номер договора: ".IntVal($value); // Несмотря на то что описано как число, в БД это строка, приводим к числу
						}
					];
				},

			
]),
	],
	'limit' => 1,
])->fetchAll();
</pre>
## Фильтр Query
<pre>
$QueryFilter =  Query::filter()
				->where('TYPE',null)
				->whereIn('GROUP_ID',$arGroups)
				->whereColumn("ID","BASE_ID");
$arBase = \E24\Module\Entity\BaseUserAllTable::getList([
	'filter'=>$QueryFilter,
	'select' => ['*',"TF_" => 'TF'],
	'limit' => 1000,
])->fetchAll();
</pre>