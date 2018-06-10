## Даданне тавару
1. [Дадаць старонку тавару](#page)
1. [Дадаць блок з таварам у спіс тавараў на галоўнаю старонку](#index)
1. [Дадаць апісанне тавару ў items.json](#json)

## <a name="page"></a> Разметка тавару на старонцы тавару
Блок тавару пачанаецца адразу апасля навiгацыi.
```
<!-- Page Content -->
    <div class="container">
        <!-- Portfolio Item Heading -->
        {Загаловак тавару}
        <!-- /.row -->
        <!-- Portfolio Item Row -->
        <div class="row">
            <div class="col-md-8">
               {Выявы тавару}
            </div>
            <div class="col-md-4 product-info">
                {Апісанне тавара}
		<p>* Замовіць тавар можна праз кантактную форму </p>		
		<a href="contact.html" class="btn btn-lg btn-default hide-desktop">Замовіць тавар</a>
            </div>
        </div>
        <!-- /.row -->
    </div>
    <!-- /.container -->
```
### Загаловак тавару
```
        <div class="row sticky-caption">
            <div class="col-sm-8">
                <h1 class="caption-product page-header">
                    {Назва}
                    <small>{Тлумачэнне}</small>
                </h1>
                <h1 class="caption-price">{Кошт}</h1>
            </div>
            <div class="col-sm-4 caption-button">
                <a href="contact.html" class="btn btn-lg btn-default page-header">Замовіць тавар</a>
            </div>
        </div>
```
## <a name="index"></a> Разметка тавару ў спісе тавараў
```
            <div class="col-md-4 portfolio-item">
		<div class="caption">
                    <h3 class="pull-right">{Кошт}</h3>
                    <h3>
                        <a href="product-22.html">{Назва}</a>
                    </h3>
                </div>                
                <div class="img-prod-container">
                    <a href="product-{Нумар тавару}.html">
                        <img class="img-responsive" src="images/products/{Шлях да preview}" alt="">
                    </a>
	            <div class="text1"><p>{Кошт}</p></div>
                </div>

            </div>
```
Маркера DIY .diy-icon дадаецца да классу .img-prod-container аўтаматычна на аснове [items.json](#json).

## <a name="json"></a> Items.json - апісанне значкоў і зніжак на старонцы тавару
На старонцы тавару значкі і зніжкі ўсталёўваюцца аўтаматычна з json файла items.json.
Інфармацыя аб таварах знаходзіцца ў секцыі product.
```
{
  "product": [
    { палi тавару }
  ]
}
```

Структура палёў тавару
```
    {
      "id": "Нумар тавару",
      "short_title": "Кароткая назва",
      "title": "Назва",
      "description": "Тлумачэнне",
      "price": "Кошт",
      "discounted_price": "Памер знiжкi",
      "discount": "Кошт з знiжкай",
      "status": "на сайце",
      "icon": "Тып маркеру",
      "preview": "Шлях да preview"
    },
```
Зараз выкарыстоўваюцца палi: 
* id
* discounted_price
* discount
* icon - можа прымать толькi значэнне DIY

Астатнiя палi будуць выкарыстаны пазней.