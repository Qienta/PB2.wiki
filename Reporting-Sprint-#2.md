# **Sprint #2**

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

Code ของ Lambda function "API_callLD"
`
import json
import os


from linebot import (
    LineBotApi, WebhookHandler
)
from linebot.models import (
    MessageEvent, TextMessage, TextSendMessage,AudioMessage,AudioSendMessage,
)

def lambda_handler(event, context):
    line_bot_api = LineBotApi(os.environ['YOUR_CHANNEL_ACCESS_TOKEN'])
    handler = WebhookHandler(os.environ['YOUR_CHANNEL_SECRET'])

    msg = json.loads(event['body'])
    
    #checking message type
    if msg['events'][0]['message']['type'] == "audio":
        
        #get audio file path
        message_id = msg['events'][0]['message']['id']
        message_content = line_bot_api.get_message_content(message_id).content
        file_path = "https://api-data.line.me/v2/bot/message/"+message_id+"/content"
        
        #copy file from the path
        with open(file_path, 'wb') as fd:
            for chunk in message_content.iter_content():
                fd.write(chunk)

        line_bot_api.reply_message(
            msg['events'][0]['replyToken'],
            AudioSendMessage(original_content_url=file_path, duration=int(msg['events'][0]['message']['duration']))
        )
        
    else:
        line_bot_api.reply_message(
            msg['events'][0]['replyToken'],
            TextSendMessage(text="N other")
        )
    

    return {
        "statusCode": 200,
        "body": json.dumps({"message": 'ok'})
    }`


## 2022/03/30: ประชุม
สร้าง IAM รวมทุกคนใน Project คุยเรื่องเพิ่ม VPC ใน Architecture สำหรับ Sprint นี้
เชื่อมต่อไลน์กับ AWS ได้แล้ว ได้ link ที่เก็บ content แล้วแต่ยังไม่สามารถเพิ่ม authorization ยังไม่สามารถเช็คได้ว่า content ที่ได้มาเป็นอะไร
![image](https://user-images.githubusercontent.com/98828377/228848441-59daeabc-f406-4520-87c0-9fecc4d67e88.png)
ได้ลองทำส่งไฟล์ Audio จาก Django Framework ของ Python ส่งไปเก็บที่ S3 สำเร็จ นัดอีกครั้งเพื่อคุยกันก่อน present ใน Sprint
