# Sprint 3 
## 10/04/2023
**สรุปประชุม**
แจกแจงงานใน sprint 3

lambda -> (audio object file ) -> S3

lambda (compute) -> object end point + result -> dynamo db

(option) add VPC (edited)

แบมดูเรื่องไฟล์เสียง ไปป์ดูเรื่อง S3 บลูดูเรื่อง DynamoDB
## 17/04/2023
ในส่วนของ create audio file ติดปัญหาที่ ไม่สามารถสร้าง file ขึ้นมาใหม่ได้ <br>ทำให้เปิด file เพื่อเขียน content ที่ได้จาก Line ไม่ได้ *แก้ได้แล้ว<br>
สามารถ upload file จาก test และ line โดยตรงได้ แต่ content ข้างในเป็น error <br>
![image](https://user-images.githubusercontent.com/101278766/232523041-bdb24428-1e55-4d8f-a231-38c1066ac74e.png)
![image](https://user-images.githubusercontent.com/101278766/232523139-882bc327-79fc-4e1b-ab13-9b58d31e45d8.png)

ในส่วนของ Lamda ที่เป็นส่วนต่อ ที่ดึงไฟล์จาก S3 bucket มาประมวลผลนั้นสามารถ Getค่าจากS3 และส่งผลลัพธ์กลับไปที่ผู้ใช้ได้แล้ว

## 24/04/2023
คุยกันได้แต่ละส่วนแล้ว ขาดส่วน Classification 

Lambda function for DynamoDB

![image](https://user-images.githubusercontent.com/98828377/234109465-6295c06f-6d23-4a8d-82f5-220b673260f2.png)


## 27/04/2023
พูดคุยกับอาจารย์เจ้าของ model 
- ขอ document รออาจารย์ค้นหาให้
- ให้อาจารย์อธิบาย model คร่าวๆ 
- ปรึกษาว่า input/output ควรเป็นอะไร audio file -> สุก/ดิบ
- มีส่วนไหนที่ควรระวังเป็นพิเศษ
- มีข้อจำกัดอะไรบ้าง


## 01/05/2023
อัพเดทงาน 
- ได้รับ Model
- แก้ไข Architecture เปลี่ยนจาก Line เชื่อม Lambda โดยตรงให้เป็น Line -> API gateway -> Lambda <br>เพื่อให้ Lambda สามารถทำงานตามลำดับกันได้ + Line สามารถเชื่อม Webhook ได้แค่ 1 Endpoint ทำให้ถ้าหากใช้ Lambda ตัวเดิมเพื่อตอบกลับ จะต้อง compile ตั้งแต่ต้น เราจึงตัดสินใจให้ API Gateway เป็นตัวเชื่อม Webhook แทน
![image](https://cdn.discordapp.com/attachments/1067307695469768736/1103371232788889640/Untitled-3.jpg)

## สรุปสิ่งที่ได้ทำใน Sprint 3 
![a](https://cdn.discordapp.com/attachments/965395490600521741/1103363233877860482/229684789-e85b36a0-1daa-44cd-bedb-f9801fbefd0e.jpg)
- Lambda APIcall_LD สามารถส่งไฟล์เสียง.wav เข้าสู่S3 bucket ได้แล้ว 
- Lambda Get_ValueFromS3 สามารถ Detect และ Get ไฟล์เสียงที่ถูกส่งเข้ามาใน S3 bucket ได้แล้ว 
- Lambda ส่วนที่ส่งต่อ ไปที่ DynamoDB สามารถส่งรายละเอียดของไฟล์เสียงไปที่ฐานข้อมูลได้แล้ว
![a](https://cdn.discordapp.com/attachments/690151693220053029/1103404004723150848/sds.png)
- ได้รับ Model analyze audio แล้ว
- หลังจากที่เชื่อม API gateway กับ line แทน Lambda เชื่อม line โดยตรงแล้วพบว่า webhook ต้องเชื่อมไปที่ path ของ lambda นั้นถึงจะทำงาน แต่เป้าหมายคืออยากให้ส่งไปที่ lambda 2 ตัวพร้อมกัน ติดที่ path ใส่ได้แค่ที่เดียว
## สิ่งที่คาดหวังใน Sprint 4
- สามารถแก้ไขปัญหาเรื่อง Lambda ไม่สามารถเชื่อมกับ Webhook ได้ทุกตัว

- Implement ส่วน compute เสียงทุเรียน ได้สำเร็จ
- ระบบมีความปลอดภัย (Security) พิ้นฐานตาม AWS Well Architected Framework
