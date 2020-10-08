**Table: customer**


| Fields    |     Type      |Unique Key| Description | Example
|---------- |:------------- |:----:|:-----------:|:-----------:| 
| id (PK)   |  int (auto)   || รหัสลูกค้า | 1
| first_name|  nvarchar(255)|true| ชื่อลูกค้า | วรพรต
| last_name |  nvarchar(255)|true| นามสกุลลูกค้า| เอิบโชคชัย
| status    |  smallint     || สถานะลูกค้า | 1 (active), 0 (inactive)

**Table: product**


| Fields    |     Type      |Unique Key| Description | Example
|---------- |:------------- |:--:|:-----------:|:-----------:| 
| id (PK)   |  int (auto)   || รหัสสินค้า | 1
| name      |  nvarchar(255)|true| ชื่อสินค้า | ชมนม
| price     |  double       || ราคาสินค้า | 50.00
| status    |  smallint     || สถานะสินค้า | 1 (active), 0 (inactive)

**Table: order**


| Fields    |     Type      | Description | Example
|---------- |:------------- |:-----------:|:-----------:| 
| id (PK)   |  int (auto)   | รหัสรายการขาย | 1
| customer_id (FK) |  int | รหัสลูกค้า | 1
| grand_total    |  double | จำนวน | 50.00

**Table: order_detail**


| Fields    |     Type      | Description | Example
|---------- |:------------- |:-----------:|:-----------:| 
| id (PK)   |  int (auto)   | รหัสรายการสินค้าของการขาย | 1
| order_id (PK)   |  int (auto)   | รหัสรายการขาย | 1
| product_id (FK) |  int | รหัสสินค้า | 1
| quantity |  int | จำนวนที่ขาย| 1
| total    |  double | จำนวน | 50.00