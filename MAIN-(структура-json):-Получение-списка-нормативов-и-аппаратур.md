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

---

```javascript
{
      isAdmin: true,
      equipments: [
        {
          id: 1,
          name: "П-302-О",
          name_eng: "P-302-O",
          description:
            "Аппаратура для уплотнения кабеля дальней связи П-296 и радиорелейных линий двенадцатью телефонными каналами.",
          normatives: [
            {
              id: 11,
              name: "Приведение в первоначальное состояние",
              status: true,
            },
            {
              id: 12,
              name: "Настройка",
              status: true,
            },
            {
              id: 21,
              name: "Настройка на себя",
              status: true,
            },
          ],
        },
      ],
    };
```