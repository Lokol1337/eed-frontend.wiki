FRONT -> BACK

```javascript
{
    "operation": "getListApparatsNormatives"
}
```

---

BACK -> FRONT

```javascript
{
    isAdmin: Boolean,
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
}
```