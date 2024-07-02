Для получения такого json нужно отправить json {"operation": "getListApparatsNormatives"}

```javascript
apparats: [
        {
          id: Integer,
          name: String,
          description: String,
          normatives: [
            {
                id: Integer,
                name: String,
            },
          ]
        },
      ]
```