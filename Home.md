## Списки товаров

На каждой странице категорий товаров или странице с результатами поиска необходимо передавать информацию о товарах, просматриваемых сейчас пользователем.

Формат передаваемой информации на примере кода:
`var dataLayer dataLayer = = window window..dataLayer dataLayer || || [
	[]
];;
dataLayer dataLayer..push push(({
	{
		'event'
		'event': : 'ecommerceGeneral'
		'ecommerceGeneral', , 'eventAction'
		'eventAction': : 'impressions'
		'impressions', , 'ecommerce'
		'ecommerce': : {
			{
				'currencyCode'
				'currencyCode': : 'RUB'
				'RUB', , 'impressions'
				'impressions': : [
					[{
						{
							'id'
							'id': : '12345'
							'12345'
							'name'
							'name': : 'Товар 1'
							'Товар 1', , 'brand'
							'brand': : 'Бренд товара'
							'Бренд товара', , 'category'
							'category': : 'Название категории'
							'Название категории', , 'position'
							'position': : 1 1, , 'price'
							'price': : '12.34'
							'12.34'
						}
					}, , {
						{
							'id'
							'id': : '67890'
							'67890'
							'name'
							'name': : 'Товар 2'
							'Товар 2', , 'brand'
							'brand': : 'Бренд товара'
							'Бренд товара', , 'category'
							'category': : 'Название категории'
							'Название категории', , 'position'
							'position': : 2 2, , 'price'
							'price': : '56.78'
							'56.78'
						}
					}]
				]
			}
		}
	}
}));`