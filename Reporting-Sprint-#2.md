# **Sprint #2**
LINE CHAT BOT DEMO : 
    
![image](https://user-images.githubusercontent.com/123440496/229601136-1c12a3ec-1a93-4df1-a3eb-f73afe36d283.png) &nbsp;
![image](https://user-images.githubusercontent.com/123440496/229522524-dd5868e5-c3b6-41b4-9697-d9abd5a0f57f.png)




## 2022/03/07: ประชุม
คุยกันเรื่องแก้ไขเพิ่มเติมส่วนที่ได้รับ comment มาจากการ present ปิด sprint 1
- ดูเรื่องข้อจำกัด execution time ของ Lambda ดูว่า support file audio ไหม (ดูการเรียกใช้ model) 
- เพิ่มใน diagram ให้เห็นส่วนที่ส่งต่อ ✓ 
- ตั้งชื่อ lambda ให้เห็นว่าฟังก์ชันที่มีต่างกันยังไง ✓
- ลองหา model ใน github ที่ process เสียง (sound classification) ลอง execute ดู
- list requirement เป็นตารางแล้วเปรียบเทียบตัวที่จะเลือก ให้เห็นภาพชัดขึ้น ✓
- เพิ่มการประเมินของแต่ละคน (man hour)

## 2022/03/17: ประชุม
ประชุมเรื่องความเหมาะสมในการเพิ่ม VPC หากเพิ่มจะต้องทำอะไรเพิ่มบ้าง
ได้ข้อสรุปว่าหลังจาก sprint 2 เรียบร้อย จะได้มาคุยกันอีกครั้ง 
มีการพูดคุยกันว่า project จะไปยังไงกันต่อดี

## 2022/03/26: ประชุม
คุยกันว่า Sprint 2 จะต้องได้อะไรบ้าง
อัพเดทงานปัจจุบันว่าแต่ละคนจะเริ่มต้นการทำงานอย่างไร และนัดวันประชุมเพื่ออัพเดทงานอีกครั้ง

## 2022/03/30: ประชุม
สร้าง IAM รวมทุกคนใน Project คุยเรื่องเพิ่ม VPC ใน Architecture สำหรับ Sprint นี้
เชื่อมต่อไลน์กับ AWS ได้แล้ว ได้ link ที่เก็บ content แล้วแต่ยังไม่สามารถเพิ่ม authorization ยังไม่สามารถเช็คได้ว่า content ที่ได้มาเป็นอะไร
![image](https://user-images.githubusercontent.com/98828377/228848441-59daeabc-f406-4520-87c0-9fecc4d67e88.png)
ได้ลองทำส่งไฟล์ Audio จาก Django Framework ของ Python ส่งไปเก็บที่ S3 สำเร็จ นัดอีกครั้งเพื่อคุยกันก่อน present ใน Sprint

## 2022/04/02: ประชุม
สรุป Sprint 2
อัพเดทความคืบหน้าจากการทำงาน 
- เพิ่มการออกแบบ Security (VPC) ลงไปใน Architecture overview ของ project 
![image](https://user-images.githubusercontent.com/101278766/229684789-e85b36a0-1daa-44cd-bedb-f9801fbefd0e.png)

## 2022/04/03: ประชุม
สรุป Sprint 2
Goal มี 2 ข้อ 1.สร้างให้ได้สำเร็จ 1 function/ 2.เพิ่มConecept ของเรื่อง Security ใน Architecture ของ Project
(ซึ่งเราได้ทำสำเร็จตามเป้าหมาย)

สิ่งที่เราได้ทำไปใน Sprint นี้
- Set up LineChatBot ให้มีความเข้าใจง่ายในการใช้งาน และมีการตอบกลับผู้ใช้
- ทำให้ Line เชื่อมต่อกับ Lamda Function ได้ (Web Hook)
- ทำให้เมื่อผู้ใช้ส่งไฟล์เสียงเข้ามา ไฟล์เสียงจะถูกเก็บเข้าไปใน S3 (ในรูปแบบ JSON file)
![image](https://user-images.githubusercontent.com/123440496/229604678-88610d5c-179f-4cda-bd69-c03777b0ac30.png)

สิ่งที่ได้พูดคุยกันในการประชุม
- คุยกันถึงเนื้อหาที่จะรายงานภายในห้องเรียน
- ได้มีการกำหนดขอบเขคที่คาดหวังใน sprint 3

