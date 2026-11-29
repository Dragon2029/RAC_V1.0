# RAC V1.0

وصف مختصر في سطر أو اتنين عن المشروع وهدفه.

## ✨ المميزات
- Reverse Shell on TCP/IP
- Screen Shot / Screen share live
- Record (seconds)
- Download Files / Upload Files
- Connect with many target on server 
- Full control on Powershell / Bash

## 🛠️ التقنيات المستخدمة
- Python3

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
- المتطلب 1 (مثلاً Python 3.10+ أو Node.js 18+)

### التثبيت
​```bash
git clone https://github.com/Dragon2029/RAC_V1.0.git
cd RAC_V1.0
# أوامر التثبيت
​```

### التشغيل
​```bash
# أمر التشغيل
#create new enviroment folder

python3 -m venv .env

#activate enviroment

source .env/bin/activate

#install libraries
pip install -r requirements.txt

#run remote access control
python3 rmc.py

​```
### تحويل الملف لى EXE  :
```bash
cd Target
python3 Builder.py
```
## 📖 الاستخدام
اولاً : هيطلب منك تدخل IP / Port قبل عمل ملف EXE هتكتبه و بعد كده هتعدل ملف الاستماع
ثانيا: بعد تحويل الملف لـ EXE :
1 - هتاخد الملف و هضيفة فى الويندوز و هتشغله باستخدام double click
2 - هتشغل الـ rac.py هتنتظر الاتصال الى جاي من الـ Target




## 👤 المطوّر
[Dragon2029](https://github.com/Dragon2029)
Eng.Fouad Mohamed