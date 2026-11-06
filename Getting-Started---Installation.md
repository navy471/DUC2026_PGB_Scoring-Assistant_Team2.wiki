<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🚀 ការដំឡើង និងដំណើរការប្រព័ន្ធ (Getting Started / Installation)</span></h1><p><span>ដើម្បីដំឡើង និងដំណើរការប្រព័ន្ធ </span><strong><span>Scoring Assistant</span></strong><span> នៅលើកុំព្យូទ័រផ្ទាល់ខ្លួន (Local Machine) សម្រាប់ការអភិវឌ្ឍន៍ ឬការធ្វើតេស្ត សូមអនុវត្តតាមជំហានខាងក្រោម៖</span></p><h2><span>១. តម្រូវការជាមុន (Prerequisites)</span></h2><p><span>មុននឹងចាប់ផ្តើម សូមប្រាកដថាកុំព្យូទ័ររបស់អ្នកបានដំឡើងកម្មវិធីដូចខាងក្រោម៖</span></p><ul><li><p><strong><span>Node.js</span></strong><span> (Version 18 ឬ 20+)</span></p></li><li><p><strong><span>Supabase Account</span></strong><span> សម្រាប់ភ្ជាប់ទៅកាន់ Database។</span></p></li><li><p><span>មិនចាំបាច់ប្រើប្រាស់ Docker ឡើយ។</span></p></li></ul><div><hr></div><h2><span>២. ដំណើរការប្រព័ន្ធដោយស្វ័យប្រវត្តិ (Quick Start)</span></h2><p><span>ដើម្បីឱ្យការដំណើរការប្រព័ន្ធកាន់តែងាយស្រួល និងរហ័ស ក្រុមការងារបានរៀបចំ Script ស្វ័យប្រវត្តិរួចជាស្រេច។</span></p><p><strong><span>ជំហានអនុវត្ត៖</span></strong></p><ol start="1"><li><p><span>បើកកម្មវិធី </span><strong><span>PowerShell</span></strong><span> នៅក្នុង Folder គម្រោង។</span></p></li><li><p><span>វាយបញ្ចូល Command ខាងក្រោម៖</span></p></li></ol><pre><code><span>.\run-all.ps1</span></code></pre><ol start="3"><li><p><span>រង់ចាំរហូតដល់ប្រព័ន្ធដំណើរការរួចរាល់។</span></p></li></ol><div><hr></div><h2><span>៣. ព័ត៌មានគណនីសម្រាប់ចូលប្រើប្រាស់ (Default Login Credentials)</span></h2><p><span>បន្ទាប់ពីប្រព័ន្ធបើកដំណើរការជោគជ័យ អ្នកអាចចូលទៅកាន់ Website និងប្រើប្រាស់គណនីខាងក្រោមតាមតួនាទីនីមួយៗ ដើម្បីធ្វើតេស្តប្រព័ន្ធ។</span></p><p><strong><span>🌐 Website URL:</span></strong><span> </span><a href="http://localhost:5173/login"><span>http://localhost:5173/login</span></a></p><h3><span>គណនីសម្រាប់ធ្វើតេស្ត (Test Accounts)</span></h3>
តួនាទី (Role) | អ៊ីមែល (Email) | ពាក្យសម្ងាត់ (Password) | សិទ្ធិអំណាច និងមុខងារ (Permissions & Access)
-- | -- | -- | --
Administrator / Teacher | teacher@example.com | password123 | មានសិទ្ធិពេញលេញក្នុងការគ្រប់គ្រងទិន្នន័យសិស្ស មុខវិជ្ជា ការស្កេនក្រដាសពិន្ទុ (OCR) និងកែប្រែ ឬបញ្ជាក់ពិន្ទុទាំងអស់ក្នុងប្រព័ន្ធ។
Student / Viewer | student@example.com | password123 | អាចមើលលទ្ធផលពិន្ទុផ្ទាល់ខ្លួន និងតាមដានសកម្មភាពសិក្សា។

<blockquote><p><span>📌 </span><strong><span>ចំណាំ៖</span></strong><span> គណនីទាំងនេះត្រូវបានបង្កើតឡើងរួចជាស្រេចនៅក្នុង Database សម្រាប់ការធ្វើតេស្តក្នុងម៉ាស៊ីនផ្ទាល់ខ្លួន (Local Development)។</span></p></blockquote><div><hr></div><p><strong><span>សូមអរគុណ!</span></strong><span> 🚀</span></p></body></html><!--EndFragment-->
</body>
</html># 🚀 ការដំឡើង និងដំណើរការប្រព័ន្ធ (Getting Started / Installation)

ដើម្បីដំឡើង និងដំណើរការប្រព័ន្ធ **Scoring Assistant** នៅលើកុំព្យូទ័រផ្ទាល់ខ្លួន (Local Machine) សម្រាប់ការអភិវឌ្ឍន៍ ឬការធ្វើតេស្ត សូមអនុវត្តតាមជំហានខាងក្រោម៖

## ១. តម្រូវការជាមុន (Prerequisites)

មុននឹងចាប់ផ្តើម សូមប្រាកដថាកុំព្យូទ័ររបស់អ្នកបានដំឡើងកម្មវិធីដូចខាងក្រោម៖

- **Node.js** (Version 18 ឬ 20+)
- **Supabase Account** សម្រាប់ភ្ជាប់ទៅកាន់ Database។
- មិនចាំបាច់ប្រើប្រាស់ Docker ឡើយ។

---

## ២. ដំណើរការប្រព័ន្ធដោយស្វ័យប្រវត្តិ (Quick Start)

ដើម្បីឱ្យការដំណើរការប្រព័ន្ធកាន់តែងាយស្រួល និងរហ័ស ក្រុមការងារបានរៀបចំ Script ស្វ័យប្រវត្តិរួចជាស្រេច។

**ជំហានអនុវត្ត៖**

1. បើកកម្មវិធី **PowerShell** នៅក្នុង Folder គម្រោង។
2. វាយបញ្ចូល Command ខាងក្រោម៖

```powershell
.\run-all.ps1
```

3. រង់ចាំរហូតដល់ប្រព័ន្ធដំណើរការរួចរាល់។

---

## ៣. ព័ត៌មានគណនីសម្រាប់ចូលប្រើប្រាស់ (Default Login Credentials)

បន្ទាប់ពីប្រព័ន្ធបើកដំណើរការជោគជ័យ អ្នកអាចចូលទៅកាន់ Website និងប្រើប្រាស់គណនីខាងក្រោមតាមតួនាទីនីមួយៗ ដើម្បីធ្វើតេស្តប្រព័ន្ធ។

**🌐 Website URL:** http://localhost:5173/login

### គណនីសម្រាប់ធ្វើតេស្ត (Test Accounts)

| តួនាទី (Role) | អ៊ីមែល (Email) | ពាក្យសម្ងាត់ (Password) | សិទ្ធិអំណាច និងមុខងារ (Permissions & Access) |
|---|---|---|---|
| Administrator / Teacher | [teacher@example.com](mailto:teacher@example.com) | password123 | មានសិទ្ធិពេញលេញក្នុងការគ្រប់គ្រងទិន្នន័យសិស្ស មុខវិជ្ជា ការស្កេនក្រដាសពិន្ទុ (OCR) និងកែប្រែ ឬបញ្ជាក់ពិន្ទុទាំងអស់ក្នុងប្រព័ន្ធ។ |
| Student / Viewer | [student@example.com](mailto:student@example.com) | password123 | អាចមើលលទ្ធផលពិន្ទុផ្ទាល់ខ្លួន និងតាមដានសកម្មភាពសិក្សា។ |

> 📌 **ចំណាំ៖** គណនីទាំងនេះត្រូវបានបង្កើតឡើងរួចជាស្រេចនៅក្នុង Database សម្រាប់ការធ្វើតេស្តក្នុងម៉ាស៊ីនផ្ទាល់ខ្លួន (Local Development)។

---

**សូមអរគុណ!** 🚀