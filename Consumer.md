Небольшие примеры файла expectations
![image](https://user-images.githubusercontent.com/120566121/230769769-21b6afb8-6776-4277-98d0-45cc06bc4335.png)
![image](https://user-images.githubusercontent.com/120566121/230770220-a90ea0c9-c441-4ea8-84d2-6b45c53b73cd.png)
![image](https://user-images.githubusercontent.com/120566121/230770297-83a27076-9f11-4d27-8ac9-3497c51e3d2c.png)
![image](https://user-images.githubusercontent.com/120566121/230770485-b5967c7b-19d4-44cb-a7c0-8ce000b49b9e.png)
![image](https://user-images.githubusercontent.com/120566121/230770767-c86679c9-f7a1-4064-bba3-88d6da21a449.png)
![image](https://user-images.githubusercontent.com/120566121/230831837-e328fefc-2e0d-41a9-9ee3-a0edbd701b49.png)
```
{
  "serviceName": "jlogic",
  "expectations": [{
    "expectedRequest": {
      "method": "GET",
      "path": "subscription/unsubscribe_link/1/applicant_digest",
      "body": null,
      "headers": {},
      "queryParams": {}        
    },
    "expectedResponse": {
      "status": 200,
      "headers": {
        "Content-Type": ["application/json"]
      },
      "responseBody": {
        "id": 1,
        "unsubscribeUrl": "/unsubscribe"
      }
    },
    "producerName": "subscriptions"
  },
  {
    "expectedRequest": {
      "method": "POST",
      "path": "/subscription/externalemail/"
      "body": null,
      "headers": {},
      "queryParams": {}
    },
    "expectedResponse": { "status":200, "headers": {}, "responseBody": null },
    "producerName": "subscriptions" 
  }]
}
```


