# RAC V1.0

وصف مختصر في سطر أو اتنين عن المشروع وهدفه.

## ✨ المميزات

-  تحميل الملفات / رفع الملفات.
- اخذ لقطة شاشة / مشاركة الشاشة مباشر.
- الأتصال بأكثر من ضحية فى نفس الوقت.
- الأتصال عن طريق بروتوكول TCP.
- تحديد الـ IP / Port اثناء تنفيذ تحويل الملف الى ⁨.EXE
-  إعادة الأتصال تلقائي فى حالة توقف الأتصال.
- التحكم الكامل فى power shell / bash.


## 🛠️ التقنيات المستخدمة
- python3
- المكتبات المستخدمة:
	- vidstrem 
	- sounddevice 
	- pyautogui 
	- scipy 

## 📂 هيكل المشروع
​``` 

  RAC_V1.0/
    ├── Target/

      ├── Builder.py 

      ├── hidin-import.txt 

      ├── icon.ico 

      ├── target.py 

    ├── requirements.txt 

    ├── rmc.py 
  
    └── README.md 

​```

## 🚀 طريقة التشغيل

### المتطلبات
- python3
- Kali Linux or any  Linux  distribution 

### تحميل الـمشروع من github 
​```bash
git clone https://github.com/Dragon2029/RAC_V1.0.git
cd RAC_V1.0

​```
### تثبيت البيئة

```bash
python3 -m venv .env
source .env/bin/activate
pip install -r requirements.txt
```
### تحويل ملف الـ Target الى Exe

​```bash
cd Target
python3 Builder.py # type an (IP address or domain) and Port number
​```
#### أو بأستخدام auto-py-to-exe 
```bash
pip install auto-py-to-exe 
auto-py-to-exe 
```
### تشغيل الخادم
```bash
python3 rmc.py 
```

## 📖 الاستخدام 

1- اولاً: تأكد من تعديل الـ IP و الـ Port فى الخادم.  
2- ثانياً: نقل ملف target.exe الى جهاز الويندوز. 
3- ثالثاً: تشغيل الخادم لإستقبال الإتصال من target.exe.
4- رابعاً: تشغيل الـ target.exe فى الويندوز. 


## 👤 المطوّر
[Dragon2029](https://github.com/Dragon2029) 

Eng. Fouad Mohamed
