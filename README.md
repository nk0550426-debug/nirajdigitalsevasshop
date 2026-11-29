# Digital Seva Manager

CSC / Cyber Café / Digital Seva Centre के लिए पूरा हिसाब-किताब सॉफ़्टवेयर।
Default business: **Niraj Digital Seva**, Takipur, Near Post Office, Maharajganj, Siwan, Bihar – 841244 • 7061157036

## कैसे चलाएँ (How to run)
1. फ़ोल्डर `DigitalSevaManager` को VS Code में खोलें।
2. `index.html` को Chrome में खोलें (या VS Code में *Live Server* से)।
3. पहली बार मोबाइल नंबर + 4–6 अंक का PIN बनाएँ।

कोई इंस्टॉलेशन या इंटरनेट ज़रूरी नहीं। सारा डेटा इसी ब्राउज़र में सेव रहता है — **हर हफ़्ते Backup ज़रूर लें।**

## Folder structure
```
DigitalSevaManager/
├── index.html
├── css/        style.css, responsive.css
├── js/
│   ├── utils.js       helpers, modal, toast, CSV, date ranges   (load first)
│   ├── database.js    central data layer + statistics
│   ├── auth.js        local login (mobile + PIN)
│   ├── customers.js   ग्राहक
│   ├── services.js    सेवाएँ
│   ├── billing.js     नया बिल
│   ├── invoices.js    बिल / रसीद (A4 print, share, WhatsApp)
│   ├── finance.js     आमदनी + खर्च
│   ├── reports.js     रिपोर्ट + CSV
│   ├── calendar.js    कैलेंडर
│   ├── whatsapp.js    WhatsApp संदेश
│   ├── backup.js      बैकअप / रिस्टोर / CSV
│   ├── settings.js    सेटिंग
│   ├── help.js        मदद
│   ├── dashboard.js   डैशबोर्ड
│   └── app.js         router, menu, global search (load last)
└── assets/     logo.png, icons/
```

## Data safety
* सारा डेटा `database.js` से ही पढ़ा/लिखा जाता है (`saveData / loadData / updateData / deleteData / backupData / restoreData`)।
* हर बदलाव atomic है: सेव न हो सके (storage full) तो बदलाव वापस हो जाता है, पुराना डेटा नहीं बिगड़ता।
* डेटा खराब हो जाए तो एप क्रैश नहीं होता — recovery स्क्रीन दिखती है (कॉपी डाउनलोड / बैकअप से रिस्टोर / नया शुरू)।
* Restore से पहले फ़ाइल जाँची जाती है, पुष्टि माँगी जाती है और मौजूदा डेटा की कॉपी अपने-आप डाउनलोड होती है।

## Security notes
* PIN सादे रूप में सेव नहीं होता (salted SHA-256 hash)।
* **OTP का नकली दिखावा नहीं है।** असली OTP/Google login के लिए Firebase Authentication जोड़ना होगा — सिर्फ़ `js/auth.js` बदलना होगा।
* पूरा आधार नंबर सेव नहीं होता, सिर्फ़ आख़िरी 4 अंक (वैकल्पिक)।
* सारा यूज़र टेक्स्ट HTML में डालने से पहले escape होता है; CSV में formula-injection रोका गया है।
* लोकल मोड का PIN इस डिवाइस के लिए सुविधा है, बैंक जैसी सुरक्षा नहीं — डिवाइस सुरक्षित रखें।

## Firebase / backend में कैसे ले जाएँ
`js/database.js` के methods (`all, get, add, update, remove, settings, updateSettings, exportBackup, restore`) ही अकेली जगह हैं जहाँ स्टोरेज छुआ जाता है। इन्हें Firestore calls (async) से बदलें और पेज-फ़ाइलों में `await` जोड़ें। लॉगिन के लिए `js/auth.js` को Firebase Auth से बदलें।

## Notes
* सेवाओं के चार्ज सिर्फ़ शुरुआती मान हैं (सरकारी शुल्क के बिना) — **Services** पेज से अपने हिसाब से बदलें।
* हिसाब: Due = Grand Total − Paid • Profit (सेवा) = Charge − Cost • Net Profit = कुल आमदनी − कुल खर्च।
* "Download PDF" ब्राउज़र की प्रिंट विंडो खोलता है — वहाँ *Save as PDF* चुनें (कोई बाहरी लाइब्रेरी नहीं)।
