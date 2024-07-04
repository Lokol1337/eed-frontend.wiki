FRONT -> BACK

```javascript
{
    "operation": "getListEquipmentsNormatives"
}
```

---

BACK -> FRONT

```javascript
{
    isAdmin: Boolean,
    equipments: [
        {
          id: Integer,
          name: String,
          name_eng: String,
          description: String,
          normatives: [
            {
                id: Integer,
                name: String,
            },
          ]
        },
      ]
}
```