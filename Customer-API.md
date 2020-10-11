[POST: /api/v1/customers](#post) - สำหรับเพิ่มข้อมูลลูกค้า

***
<a name="post"></a>
## คำอธิบาย: สำหรับเพิ่มข้อมูลลูกค้า
## URL: `/api/v1/customers`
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
   "first_name": "วรพรต",
   "last_name": "เอิบโชคชัย",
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
    "customer" : { "id": 1, "first_name": "วรพรต", "last_name": "เอิบโชคชัย", "status": 1 }
  }
}
```
Body _Fail_
```json
{
  "status": "fail",
  "data": "วรพรต เอิบโชคชัย มีอยู่ในระบบแล้ว."
}
```
***