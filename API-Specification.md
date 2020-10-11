# **Customer** 
**คำอธิบาย**: สำหรับเพิ่มข้อมูลลูกค้า
<br> URL: `/api/v1/customers`
<br> METHOD: `POST`
<br> 
<br> **Request**
<br> Header
```json
{
   "Content-Type": "application/json"
}
```

<br> Body
```json
{
   "first_name": "วรพรต",
   "last_name": "เอิบโชคชัย",
   "status": 1
}
```
<br> **Response**
<br> Header
```json
{
   "Content-Type": "application/json"
}
```

<br> Body
<br> Success
```json
{
  "status": "success",
  "data": {
    "customer" : { "id": 1, "first_name": "วรพรต", "last_name": "เอิบโชคชัย", "status": 1 }
  }
}
```
<br> Fail
```json
{
  "status": "fail",
  "data": "วรพรต เอิบโชคชัย มีอยู่ในระบบแล้ว."
}
```
***

# **Product**
**คำอธิบาย**: สำหรับเพิ่มข้อมูลสินค้า
<br> URL: `/api/v1/products`
<br> METHOD: `POST`
<br> 
<br> **Request**
<br> Header
```json
{
   "Content-Type": "application/json"
}
```

<br> Body
```json
{
   "name": "ชานม",
   "price": 50.00,
   "status": 1
}
```
<br> **Response**
<br> Header
```json
{
   "Content-Type": "application/json"
}
```

<br> Body
<br> Success
```json
{
  "status": "success",
  "data": {
    "product" : { "id": 1, "name": "ชานม", "price": "50.00", "status": 1 }
  }
}
```

<br> Fail
```json
{
  "status": "fail",
  "data": "ชานม มีอยู่ในระบบแล้ว."
}
```
***
# **Order**
**คำอธิบาย**: สำหรับเพิ่มข้อมูลรายการขาย
<br> URL: `/api/v1/orders`
<br> METHOD: `POST`
<br> 
<br> **Request**
<br> Header
```json
{
   "Content-Type": "application/json"
}
```

<br> Body
```json
{
   "customer_id": 1,
   "items": [
      {
        "product_id": 1,
        "quantity": 1
      },
      {
        "product_id": 2,
        "quantity": 2
      }
   ]
}
```
<br> **Response**
<br> Header
```json
{
   "Content-Type": "application/json"
}
```

<br> Body
<br> Success
```json
{
  "status": "success",
  "data": {
    "order" : { 
      "id": 1, 
      "customer" : { "id": 1 },
      "items":[
        { "product_id": 1, "product_name": "ชานม", "price": "50.00",  "quantity": 1, "total": 50.00 },
        { "product_id": 2, "product_name": "คาปูชิโน่", "price": "50.00", "quantity": 2, "total": 100.00 }
      ],
      "grand_otal": 150.00
    }
  }
}
```
<br> Fail
```json
{
  "status": "fail",
  "data": "กรุณาตรวจสอบข้อมูลลูกค้า เนื่องจากไม่พบข้อมูลลูกค้า ID ที่ 99"
}
```


***
