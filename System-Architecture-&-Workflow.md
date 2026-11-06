# 🏗️ System Architecture & Workflow (ស្ថាបត្យកម្ម និងដំណើរការប្រព័ន្ធ)

ប្រព័ន្ធ **Scoring Assistant** ត្រូវបានរចនាឡើងតាមស្ថាបត្យកម្មកម្រិតសហគ្រាស (Enterprise-grade Architecture) ដោយបែងចែកជា ៣ ផ្នែកសំខាន់ៗ ដែលធ្វើការទាក់ទងគ្នាទៅវិញទៅមកយ៉ាងរលូន៖

---

## ១. ស្ថាបត្យកម្មប្រព័ន្ធ (Tech Stack Architecture)

*   **🎨 Frontend (User Interface):** 
    *   បង្កើតឡើងដោយប្រើប្រាស់ **React v19**, **Vite**, **TypeScript**, និង **Tailwind CSS**។
    *   បំពេញតួនាទីជាកន្លែងឱ្យលោកគ្រូ-អ្នកគ្រូ Upload រូបភាពក្រដាសប្រឡង និងមើលលទ្ធផលពិន្ទុ (Host លើ **Vercel**)[cite: 1]。
*   **⚙️ Backend (API & AI Processing):** 
    *   បង្កើតឡើងដោយប្រើប្រាស់ **NestJS** (Modular Architecture) និង **TypeScript**។
    *   ប្រើប្រាស់ **Tesseract.js** រួមជាមួយ **Sharp/Jimp** សម្រាប់ធ្វើ Image Preprocessing និង AI OCR អានអត្តលេខសិស្ស (Student ID) និងពិន្ទុ (Score) (Host លើ **Render**)[cite: 1]。
*   **🗄️ Database (Data Storage):** 
    *   ប្រើប្រាស់ **PostgreSQL** គ្រប់គ្រងដោយ **Prisma ORM**។
    *   ដំណើរការលើ Cloud ដោយផ្ទាល់តាមរយៈ **Supabase** សម្រាប់រក្សាទុកទិន្នន័យសិស្ស មុខវិជ្ជា ការប្រឡង និងពិន្ទុ[cite: 1]。

---

## ២. ដំណើរការប្រព័ន្ធពីដើមដល់ចប់ (End-to-End Workflow)

ដំណើរការអានពិន្ទុស្វ័យប្រវត្តិពីក្រដាសប្រឡងរហូតដល់ការបញ្ចូលក្នុងប្រព័ន្ធ មានលំដាប់លំដោយដូចខាងក្រោម៖

1.  **Teacher Action (Frontend):** 
    *   លោកគ្រូ-អ្នកគ្រូធ្វើការ Scan ឬថតរូបក្រដាសប្រឡងរបស់សិស្ស ហើយ Upload រូបភាពនោះចូលទៅកាន់ Web App[cite: 1]。
2.  **Image Processing & AI OCR (Backend):** 
    *   Backend ទទួលយករូបភាពតាមរយៈ Multer middleware[cite: 1]។ 
    *   កွဲច្នៃរូបភាព (Increase Contrast / Resize) ដោយប្រើ **Sharp/Jimp** ដើម្បីបង្កើនភាពច្បាស់[cite: 1]。
    *    **Tesseract.js** ធ្វើការអានអត្ថបទ (OCR) ដើម្បីទាញយក **Student ID** និង **Score**[cite: 1]。
3.  **Database Matching & Validation (Backend & Supabase):** 
    *   ប្រព័ន្ធធ្វើការផ្ទៀងផ្ទាត់ Student ID ជាមួយទិន្នន័យដែលមានស្រាប់ក្នុង **Supabase Database** ຜ່ານ **Prisma ORM** ដើម្បីស្វែងរកឈ្មោះ និងព័ត៌មានសិស្សពិតប្រាកដ[cite: 1]。
    *   ធ្វើការ Validation ពិន្ទុដែលបានអានដើម្បីធានាភាពត្រឹមត្រូវ[cite: 1]。
4.  **Auto-Fill & Results Display (Frontend):** 
    *   ទិន្នន័យពិន្ទុដែលបានផ្ទៀងផ្ទាត់រួច ត្រូវបានបង្ហាញនៅលើหน้าจอ Frontend ឱ្យលោកគ្រូ-អ្នកគ្រូពិនិត្យឡើងវិញ (Verify) មុនពេលរក្សាទុកចូលក្នុងប្រព័ន្ធទិន្នន័យជាផ្លូវការ[cite: 1]。