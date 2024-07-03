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