# Arduino IDE for ESP32
การติดตั้งโปรแกรมเพื่อใช้ในการเขียนโปรแกรมให้กับบอร์ด ESP32 หรือบอร์ดอื่น ๆ ผ่านทาง Arduino IDE โดยใช้ภาษา C++ ที่ครอบด้วยรูปแบบการเขียนโปรแกรมของ Arduino IDE เพื่อให้สามารถเขียนโปรแกรมได้ง่ายมากยิ่งขึ้น โดยการติดตั้งสามารถดาวน์โหลด IDE เวอร์ชั่น 1.8.5 หรือใหม่กว่าได้จากเว็บไซต์ arduino.cc

## ขั้นตอนการติดตั้ง Arduino IDE สำหรับใช้งาน ESP32
1. ดาวน์โหลด Arduino IDE ตาม OS ของเครื่อง หากใช้ Windows สามารถดาวน์โหลด Windows Installer<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino1.PNG)
2. กดเลือก Just Download หรือกด Contribute & Download เพื่อสนับสนุนเว็บไซต์<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino2.PNG)
3. ดาวน์โหลด Arduino Windows Installer<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino3.PNG)
4. Double-click ที่โปรแกรม Windows Install<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino4.PNG)
5. กด Yes เพื่ออนุญาตให้ติดตั้ง Arduino IDE<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino5.PNG)
6. กด I Agree เพื่อยอมรับ License ของ arduino<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino6.PNG)
7. กด Next > เพื่อติดตั้ง<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino7.PNG)
8. เลือกตำแหน่งที่จะติดตั้งโปรแกรม (ค่าเริ่มต้นจะติดตั้งที่ไดร์ C/Program Files)<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino8.PNG)
9. รอ Arduino ทำการติดตั้ง<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino9.PNG)
10. เมื่อติดตั้งเสร็จ กด Close<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino10.PNG)
11. แสดงโปรแกรมในหน้า Desktop<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino11.PNG)
12. หน้าโปรแกรม Arduino IDE<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino12.PNG)
13. เปิดเว็บไซต์ github.com/espressif/arduino-esp32 แล้วเลือกหัวข้อ Instructions for Boards Manager<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino13.PNG)
14. คัดลอกลิ้ง URLs สำหรับเพิ่มลงในช่อง Additional Board Manager URLs<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino14.PNG)
15. เปิดโปรแกรม Arduino IDE แล้วเลือก File --> Preferences<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino15.PNG)
16. วางลิ้งค์ที่คัดลอกในช่อง Additional Board Manager URLs<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino16.PNG)
17. ทำการเพิ่มบอร์ดโดบเข้า Tools --> Board: --> Boards Manager<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino17.PNG)
18. กดเลือก esp32 by Espressif Systems จากนั้นกด Install<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino18.PNG)
19. เมื่อติดตั้งเสร็จ จะแสดงบอร์ด ESP32 รุ่นต่าง ๆ<br />
![](https://github.com/cmmakerclub/kbx-doc/blob/master/images/installarduino19.PNG)
