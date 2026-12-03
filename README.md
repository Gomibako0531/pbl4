# UniTime (Automated Schedule Planner)

**立命館大学生向けに、希望の授業時間帯・試験日程・全休（空き曜日）・授業形態・担当教員などの条件をもとに最適な週間時間割を自動生成するWebアプリケーションです。**

*A web application that helps Ritsumeikan University students automatically generate optimized weekly schedules based on individual preferences such as class times, exam schedules, free days, course formats, and professors.*

---

## ドキュメント / Documentation

システムの要件定義・UML設計（ユースケース図、ER図、クラス図、シーケンス図）・評価テストの詳細については、最終報告書PDFにまとめています。

Details on system requirements, UML design (use case, ER, class, and sequence diagrams), and evaluation testing are compiled in the final report PDF.

[PBL4FinalReport_GroupB.pdf](https://github.com/user-attachments/files/35786669/PBL4FinalReport_GroupB.pdf)



---

## 概要 / Overview

**日本語：**
大学のPBL（PBL 4: Team-based Creative Design）の授業にて、5名チーム（Group B）で開発したフルスタックの週間時間割自動生成Webアプリケーションです。学生一人ひとりの履修条件や学習スタイル（希望時間帯、試験スケジュール、空き曜日、授業形式、教員、学習時間や優先度など）を入力するだけで、時間重複のない最適な週間時間割を自動生成し、保存・再生成・各種フォーマットでの出力まで一貫して行えます。

**English:**
A full-stack automated weekly schedule planner developed by a five-member team (Group B) in a university Project-Based Learning course (*PBL 4: Team-based Creative Design*). Designed for Ritsumeikan University students, UniTime takes individual preferences—including preferred class times, exam schedules, free days, course types, professors, study hours, and priorities—to automatically generate conflict-free weekly timetables with full support for saving, regenerating, and multi-format exporting.

---

## 課題 / Problem Statement

**日本語：**
- Google CalendarやNotionなどの汎用スケジュールツールは学習・履修計画に特化しておらず、初期設定や手動での時間割調整に多くの手間と時間がかかる。
- 講義時間帯・試験日程・空き曜日の確保・授業形態など複数の制約条件を同時に満たす時間割を自力で組むのは負担が大きく、非効率な計画や学習ストレスにつながりやすい。
- 作成した時間割の比較・再調整や、画像・PDF・CSV形式での共有・印刷を一元管理できる仕組みが不足している。

**English:**
- **Lack of study-focused automation:** General-purpose tools like Google Calendar and Notion are not tailored for academic course planning and require significant manual setup.
- **High cognitive load in course selection:** Balancing multiple constraints simultaneously—such as preferred time slots, exam dates, free days, and course formats—makes manual scheduling time-consuming and stressful.
- **Fragmented management and sharing:** Students need a unified platform to save, compare, regenerate, print, and export timetables across multiple file formats.

---

## 主な機能 / Key Features

**日本語：**
- **条件ベースの週間時間割自動生成**
  - 希望時間帯・試験日程・全休（空き曜日）・授業形態・担当教員などの優先条件を設定し、時間重複のない最適な週間時間割を自動生成。条件を変更して何度でも再生成可能。
- **時間割の保存・管理・マルチフォーマット出力**
  - 生成した複数の時間割をアカウントごとにデータベースへ保存・閲覧・削除でき、PNG・JPG・PDF・CSV形式でのエクスポートおよび直接印刷に対応。
- **ユーザー認証・学期別コース管理**
  - 学生アカウントの新規登録・ログイン・プロフィール更新機能に加え、学期（Term）ごとの開講科目データおよびユーザー設定の永続化を実現。

**English:**
- **Preference-Driven Automated Schedule Generation**
  - Generates conflict-free weekly timetables based on customizable criteria (class times, exams, free days, course format, professors) with one-click regeneration.
- **Schedule Management & Multi-Format Export**
  - Save, view, modify, and delete multiple timetables per user account, and export or print schedules directly in **PNG, JPG, PDF, and CSV** formats.
- **Account Authentication & Term-Based Data Persistence**
  - Secure user registration, login, and profile management backed by a relational database organizing academic terms, course offerings, preferences, and saved schedules.

---

## 使用技術 / Tech Stack

- **Frontend:** React 19, Vite 7, `html2canvas`, `jsPDF`, ESLint
- **Backend:** Python, FastAPI, Uvicorn, Pydantic (RESTful JSON API)
- **Database:** MySQL, SQLAlchemy (ORM), PyMySQL
- **Architecture & Tools:** 3-Tier Client–Server Architecture, Git / GitHub


* This project does **not include the `node_modules` folder**.  
  `node_modules` contains all the dependencies downloaded via npm, and it's intentionally excluded to keep the repository small and clean.

## Setting up a React Development Environment with Vite (Mac OS)

### What I did to setup:  

1. Create the Vite project:
   ```bash
   npm create vite@latest schedule_planner
   
2. Select:
  Framework: React
  Variant: JavaScript

3. Navigate to the project folder:
   ```bash
   cd planner
   
4. Install dependencies:
  npm install

  *This will create the node_modules folder locally in the planner folder. It will not be          uploaded to GitHub.

5. Start the development server:
   ```bash
   npm run dev

After this, you will see the local host (e.g., http://localhost:0000/).
Click the link, and you can edit the code while viewing the live changes in your browser.
