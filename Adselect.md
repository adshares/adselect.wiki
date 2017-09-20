1) Zapytanie o campanie:
```
Request
    [
        {
            'request_id':'id'
            'banner_filters':{
                'require':[{
                    'keyword':'',
                    'filter':''
                },],
                'exclude':[{
                    'keyword':'',
                    'filter':''
                },]
            },
            'userid':'',
            'impression_keywords':[]
        },
    ]
```

    Response
    1) Wybieram takie banery, na ktorych mozna najwiecej zatobic
    2) Nie mozna brac najlepszych reklam za kazdym razem (troche stochastyki tam dodac)
    3) Wrzucam losowe nowe kampanie, zeby zobczyc czy da sie na nich zarobic
    4) Dany uzytkownik nie powinien dostawac tej samej reklamy kilka razy

    [
        {
            'request_id':,
            'banner_id':
        },
    ]


2) Update danych:
    1) Campania update danych:
```
    {
        'campaign_id':'',
        'impression_filters':{
            'require': [{
                'keyword':'',
                'filter':''
            }],
            'exclude':[{
                'keyword':'',
                'filter':''
            }],
        }
        'campaign_keywords': {}
        banners:[
            {
                'id':'',
                'banner_keywords':{},
            },
        ]
    ]

    2) Update banerow za ktore zostalo zaplacone lub nie

    [
            {
                'banner_id':'',
                'impression_keywords':{},
                'paid_amount':''
                'userid':''
            }
    ]

3) Format filtrow
    Filters:
    {
        'type':'and':
        'args':[]
    }

    {
        'type':'or':
        'args':[]
    }

    {
        'type':"="
        'args':''
    }

    {
        'type':">="
        'args':''
    }

    {
        'type':"<="
        'args':''
    }

    {
        'type':"<"
        'args':''
    }

    {
        'type':">"
        'args':''
    }

4) Format keyword:
Delimiter : _ - zagniezdzenie. Brak list.