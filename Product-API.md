[POST: /api/v1/products](#post) - สำหรับเพิ่มข้อมูลสินค้า

***
<a name="post"></a>
## คำอธิบาย: สำหรับเพิ่มข้อมูลสินค้า
## URL: `/api/v1/products`
## METHOD: `POST`
### Request
Header
```json
{
   "Content-Type": "application/json"
}
```

Body
```json
{
   "name": "ชานม",
   "price": 50.00,
   "status": 1
}
```
### Response
Header
```json
{
   "Content-Type": "application/json"
}
```

Body _Success_
```json
{
  "status": "success",
  "data": {
    "product" : { "id": 1, "name": "ชานม", "price": "50.00", "status": 1 }
  }
}
```
Body _Fail_
```json
{
  "status": "fail",
  "data": "ชานม มีอยู่ในระบบแล้ว."
}
```