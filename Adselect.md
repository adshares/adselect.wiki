1) Zapytanie o campanie:
    Request
     [
        {
            'request_id':'id'
            'filters':{
                'required':[{
                    'banner_keyword':'',
                    'banner_filter':''
                },],
                'excluded':[{
                    'banner_keyword':'',
                    'banner_filter':''
                },]
            },
            'userid':'',
            'impression_keywords':[]
        },
    ]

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
    {
        'campaign_id':'',
        'filters':{
            'required': [{
                'impression_keyword':'',
                'impression_filter':''
            }],
            'excluded':[{
                'impression_keyword':'',
                'impression_filter':''
            }],
        }
        banners:[
            {
                'id':'',
                'banner_keyword':{},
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