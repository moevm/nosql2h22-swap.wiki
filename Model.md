### Сущности: пользователь, товар, предложение

### Модель NoSQL
```
offers:
{
	_id: ObjectId,
	product: {
		weight: int,
		size: int,
		category: string,
		state: string,
		photo: string,
		description: string
	},
	create_date: date,
	edit_date: date,
	status: string,
	city: string,
	delivery_city: string,
	price: int,
	views: int, 
	likes: int,
	owner_id: ObjectId
	purchaser_id: ObjectId
}

users:
{
	email: string,
	password: string,
	full_name: string
}
```
### Объем:

Учитывая, что размер ObjectId = 12 байт, int = 4 байт, date - 8 байт, string = средняя длина поля*4 байт
Примерный расчет средней длины строковых полей коллекций:
```

offers.product.category - 8
offers.product.state - 8
offers.product.photo - 30 (url)
offers.product.description - 150

offers.status - 8
offers.city - 12
offers.delivery_city - 12

users.email - 14
users.password - 10
users.full_name - 30

Vo = (8 + 8 + 30 + 150 + 8 + 12 + 12)*4 + 5*4 + 3*12 + 3*8 = 992 байт
Vu = (14 + 10 + 30)*4 = 216
```

Предположим, что каждый пользователь делает 0.2 предложения. Тогда, если количество пользователей n будет 5000, то объем данных будет

```V = n*Vu + 0.2*n*Vo = n*216 + 0.2*n*992 = 5000*216 + 0.2*5000*992 = 2072000 байт = 2023,4375 кбайт```

Коллекция offers избыточна засчет дублирования product. Если заменить это поле на id, то размер каждого документа коллекции offers будет 212

Коллекция users не избыточна

Тогда(n - количество пользователей = 5000, каждый пользователь условно делает 0.2 предложения) 
```
Vclean = n*216 + 0.2*n*212 = 5000*216 + 0.2*5000*212 = 1292000 байт
V/Vclean = 1,60371517
```
### Примеры данных NoSQL
![image](https://user-images.githubusercontent.com/54910797/204149977-7820e517-f3fd-4082-950e-8c6d5f3fdccf.png)

### Запросы:
Аутентификация пользователя:
Предположим, что был введен email test@gmail.com и пароль pass123
```
db.users.find({email: "test@gmail.com", password: "pass123"})
```

Создание предложения об обмене:
Пусть его создает пользователь с id 1
```
db.offers.insertOne(
	{
		product: {
			weight: 3,
			size: 2,
			category: "Одежда",
			state: "Новое",
			photo: "https://swapdomain.com/photos/product1.png",
			description: "Отдается новая кофта, почти не ношенная. Не подошла по размеру"
		},
		create_date: ISODate("2022-08-05T14:10:30.000Z"),
		edit_date: ISODate("2022-08-05T14:10:30.000Z"),
		status: "Опубликован",
		city: "Москва",
		delivery_city: "Санкт-Петербург",
		price: 300,
		views: 10, 
		likes: 2,
		owner_id: 1,
		purchaser_id: null
	}
)
```
Посмотреть предложения с товарами, категория, которых - одежда
```
db.offers.find({"product.category": "Одежда"})
```

Осуществить покупку какого-то товара через предложение:
Пусть id предложения - 50, id - пользователя, совершающего покупку - 2
```
db.offers.updateOne({_id: 50}, {$set: {purchaser_id: 2}})
```
Так как при просмотре владельца каждого товара, который еще не купили (purchaser_id = null) необходимо делать запрос так же к коллекции users, то количество запросов будет n*2, где n - количество совершенных предложений. Условно n = 1000, тогда количество запросов = 2000

Отфильтровать товары по размеру и весу, например вес от 5 до 20 кг, размер от 3х метров

```
db.offers.find({"product.weight": {$gte: 5, $lte: 20}, "product.size": {$gte: 3}})
```

### Реляционная модель:
![sql](https://user-images.githubusercontent.com/54910797/203839980-bc8524cd-a4da-465a-b719-9437b4446cb3.png)

### Объем
V = Vp + Vo + Vu
Пусть каждое строковое поле будет varchar(m), где m - средняя длина поля * 2, а каждое поле id - serial
```
Vp = 4*3 + (8 + 8 + 30 + 150)*2 = 404
Vo = 3*4 + 2*4 + (8 + 12 + 12)*2 + 3 * 4 = 96
Vu = (14 + 10 + 30)*2 = 108
```
Пусть также количество пользователей n = 5000 и каждый пользователь сделал 0.2 предложения
```
V = (Vp + Vo)*n*0.2 + n*Vu = 500*n*0.2 + n*108 = 1040000 байт
```
Чистый объем можно посчитать, убрав связывающие ключи из таблиц
```
Vp_clean = 2*4 + (8 + 8 + 30 + 150)*2 = 400
Vo_clean = 2*4 + (8 + 12 + 12)*2 + 3 * 4 = 84
Vu_clean = (14 + 10 + 30)*2 = 108
V = (Vp_clean + Vo_clean)*n*0.2 + n*Vu_clean = 484*n*0.2 + n*108 = 1024000 байт
V/Vclean = 1,015625
```

### Запросы:

Аутентификация
```
SELECT * FROM users WHERE
email = "test@gmail.com" AND
password = "pass123"
````

Создание предложения об обмене
```
INSERT INTO product
VALUES (3, 2,"Одежда","Новое","https://swapdomain.com/photos/product1.png", "Отдается новая кофта, почти не ношенная. Не подошла по размеру");
INSERT INTO offer
VALUES  (1, 1, NULL, 06.06.2022, 06.06.2022, "Опубликован","Москва","Санкт-Петербург", 300, 10, 2);
```

Как видно для создания одного предложения об обмене необходимо 2 запроса к БД, в то время как в неряляционной модели можно было ограничиться 1м запросом.

Посмотреть предложения с товарами, категория, которых - одежда
```
SELECT * FROM offer JOIN product ON offer.product_id = product.id
WHERE category = "Одежда"
```
Осуществить покупку какого-то товара через предложение:
Пусть id предложения - 50, id - пользователя, совершающего покупку - 2
```
UPDATE offer
SET purchaser_id = 2
WHERE id = 50
```
Отфильтровать товары по размеру и весу, например вес от 5 до 20 кг, размер от 3х метров
```
SELECT * FROM offer JOIN product ON offer.product_id = product.id
WHERE weight >= 5 AND weight <= 20
AND size >= 3
```
### Выводы
Модель NoSQL занимает больше памяти чем модель в SQL. Некоторые запросы в NoSQL более быстрые, чем в SQL, однако некоторые нет 


