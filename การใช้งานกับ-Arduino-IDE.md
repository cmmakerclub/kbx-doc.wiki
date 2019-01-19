# Arduino IDE for ESP32
การติดตั้งโปรแกรมเพื่อใช้ในการเขียนโปรแกรมให้กับบอร์ด ESP32 หรือบอร์ดอื่น ๆ ผ่านทาง Arduino IDE โดยใช้ภาษา C++ ที่ครอบด้วยรูปแบบการเขียนโปรแกรมของ Arduino IDE เพื่อให้สามารถเขียนโปรแกรมได้ง่ายมากยิ่งขึ้น โดยการติดตั้งสามารถดาวน์โหลด IDE เวอร์ชั่น 1.8.5 หรือใหม่กว่าได้จากเว็บไซต์ arduino.cc

## ขั้นตอนการติดตั้ง Arduino IDE สำหรับใช้งาน ESP32
1. ดาวน์โหลด Arduino IDE ตาม OS ของเครื่อง หากใช้ Windows สามารถดาวน์โหลด Windows Installer
2. กดเลือก Just Download หรือกด Contribute & Download เพื่อสนับสนุนเว็บไซต์
3. ดาวน์โหลด Arduino Windows Installer
4. Double-click ที่โปรแกรม Windows Install
5. กด Yes เพื่ออนุญาตให้ติดตั้ง Arduino IDE
6. กด I Agree เพื่อยอมรับ License ของ arduino
7. กด Next > เพื่อติดตั้ง
8. เลือกตำแหน่งที่จะติดตั้งโปรแกรม (ค่าเริ่มต้นจะติดตั้งที่ไดร์ C/Program Files)
9. รอ Arduino ทำการติดตั้ง
10. เมื่อติดตั้งเสร็จ กด Close
11. แสดงโปรแกรมในหน้า Desktop
12. หน้าโปรแกรม Arduino IDE
13. เปิดเว็บไซต์ github.com/espressif/arduino-esp32 แล้วเลือกหัวข้อ Instructions for Boards Manager
14. คัดลอกลิ้ง URLs สำหรับเพิ่มลงในช่อง Additional Board Manager URLs
15. เปิดโปรแกรม Arduino IDE แล้วเลือก File --> Preferences
16. วางลิ้งค์ที่คัดลอกในช่อง Additional Board Manager URLs
17. ทำการเพิ่มบอร์ดโดบเข้า Tools --> Board: --> Boards Manager
18. กดเลือก esp32 by Espressif Systems จากนั้นกด Install
19. เมื่อติดตั้งเสร็จ จะแสดงบอร์ด ESP32 รุ่นต่าง ๆ
