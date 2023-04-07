```
{
    "stend": {
    "id": 1,
    "name": "stend1",    
    "link": "http://stend1:2"  
    "services": [
      {"id" : 1,
      "name": "service1",
      "version": "stendVersion",        
      "jiraLink": 2345,        
      "type": "release"/"stend"(2 типа),
      "isConsumer": true,
      "expectations": 
        {"link": "http://service1expectation:10",
         "isValid": true,
         "count": 2
        },  
      "expectatuibsPublishDate": 01/02/2023,  
      "isProducer": true,
      "scheme": {
        "link": "http://schema1:8080",
        "isValid": true,
        "count": 3(нужно ли?)
      },
      "schemePablishDate": 02/02/2023,
      "warnings": [
        {"type": "warning1",         
         "count": 2}
      ]  
      }
    ],
    "verificationHistory": [
      {"id": 1,
       "date": 01/01/2023, 
       "status": "failed", 
       "errorCount": 4},
      {"type": "warning1",         
         "count": 2}

    ]  
  }
} 
```

