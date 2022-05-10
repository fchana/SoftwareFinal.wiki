# Feater: ลงทะเบียนจอง Vaccine
feature ที่ user ใช้ลงทะเบียนเพื่อจองวัคซีน

# User Flow
![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/56545080/167569464-4705a888-4c40-4bc6-b4bf-d4b985160b65.png)
* Signup page เป็นหน้าที่ไว้ให้ user กรอกบัตรประจำตัวประชาชนเพื่อค้นหาข้อมูล
* ShowInfo page เป็นหน้าที่แสดงข้อมูลประวัติของ user เพื่อทำการลงทะเบียนวัคซีน
* Finish page เป็นหน้าที่ยืนยันการลงทะเบียนสำเร็จ

# Technical
> Frontend

![Untitled Diagram drawio (2)](https://user-images.githubusercontent.com/56545080/167576533-6ba0cf76-b55c-4032-bc74-b932e2272ac8.png)

> Backend

![Untitled Diagram drawio (5)](https://user-images.githubusercontent.com/56545080/167578270-ddc6e00b-4d6f-46be-9eae-cadfcb50275b.png)
* [Mockup api with postman](https://1e18ef0e-9020-4c00-92ee-707fde8b3c0b.mock.pstmn.io/)
> Api design
```
request
endpoint : user/signup
body{
"uid" : 124xxxxxxxx00
}

Response Status 200 :
[
{
"uid": "124xxxxxxxx00",
"name": "นาย ชนาธิป อมรชีวศิลปกุล",
"vaccine" : "2",
"birthday" : "11-19-2000"
},
...
]
```

> Database

![Untitled Diagram drawio (6)](https://user-images.githubusercontent.com/56545080/167578294-ec59ee3b-44ec-4148-9254-b92a55f61bd2.png)


# Project management tool
[Trello](https://trello.com/b/DdoijDj4/project-management)

# Acceptance test
[Acceptance test](https://docs.google.com/spreadsheets/d/1YvjNlfqSXdotqoXTz3-LIyVIaWpMlM00-mIvulNiH9Q/edit?usp=sharing)
