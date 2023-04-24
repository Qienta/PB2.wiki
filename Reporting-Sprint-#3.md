# Sprint 3 
## 10/04/2023
**สรุปประชม**
## 17/04/2023
ในส่วนของ create audio file ติดปัญหาที่ ไม่สามารถสร้าง file ขึ้นมาใหม่ได้ <br>ทำให้เปิด file เพื่อเขียน content ที่ได้จาก Line ไม่ได้ *แก้ได้แล้ว<br>
สามารถ upload file จาก test และ line โดยตรงได้ แต่ content ข้างในเป็น error <br>
![image](https://user-images.githubusercontent.com/101278766/232523041-bdb24428-1e55-4d8f-a231-38c1066ac74e.png)
![image](https://user-images.githubusercontent.com/101278766/232523139-882bc327-79fc-4e1b-ab13-9b58d31e45d8.png)

บลู
ไปป์ 
ทำส่วนต่อ Lambda ทั้งหมด 

ได้อะไรบ้างใน7 วันนี้

## 24/04/2023
คุยกันได้แต่ละส่วนแล้ว ขาดส่วน Classification ASDFGH

Lambda function for DynamoDB

import json
import boto3

def lambda_handler(event, context):
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('sound')
    
    if 'id' not in event:
        return {
            'statusCode': 400,
            'body': json.dumps({'error': 'Missing id value in the request'})
        }
    

    response = table.put_item(
        Item={
            'id': event['id']
        }
    )
    
    return {
        'statusCode': 200,
        'body': json.dumps({'message': 'Data stored successfully'})
    }









