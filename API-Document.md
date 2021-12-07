### Swagger url
http://49.50.165.172/api/

<br>

### POST `/users`
```ts
/* Request Body 예제 */
{ "id": "candycandy", "password": "ASdfdsf3232@" }
```

### POST `/tires`
```ts
/* Request Body 예제 */
{"data": [
  {
    "id": "candycandy",
    "trimId": 5000
  },
  {
    "id": "mylovewolkswagen",
    "trimId": 9000
  },
  {
    "id": "bmwwow",
    "trimId": 11000
  },
  {
    "id": "dreamcar",
    "trimId": 15000
  }
]}
```

### GET `/tires/<id:string>`
```
{}
```



