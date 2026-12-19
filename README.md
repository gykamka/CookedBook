# CookedBook · 灶记

**A picture-book cookbook of the dishes you have actually cooked.**

Live: **https://cookedbook.vercel.app** · English | [中文](#中文)

CookedBook (Chinese name 灶记, "stove notes") is not a pile of saved tutorials. It is the book of recipes that already worked in your kitchen: what you used, how you cooked it, and what you changed. When you want to make a dish again, you open the book instead of searching for the original post.

## Why it exists

Saved posts and screenshots make a bad cookbook:

- Your save list is mixed with things that are not recipes
- The author may delete the tutorial later
- Next time you cook, you have to hunt for the same post again

CookedBook keeps **your working version** of each dish, and it stays even if the original post disappears.

## What you can do now

- Flip through your dishes as a book: a cover with your menu's name, a contents page, a chapter for each category, and one page per dish
- Add a dish by typing it, or upload recipe screenshots and let AI fill in the ingredients and steps for you to check
- Add several photos per dish, crop them, rotate them, and pick a cover
- Rate dishes, add cooking time, difficulty, tags, and private tips
- Search by dish name, ingredient, or tag
- Switch between Simplified Chinese and English

It is mobile first and drawn in a Japanese picture-book style: thick ink outlines, flat colors, and hand-drawn food illustrations.

## Coming next: sharing

Sharing is not a restaurant and it is not checkout. You share a menu of dishes you can make with people you know, for example a friend coming over or a partner still at work.

- A share link anyone can open without logging in
- Private notes (like "I always under-salt this") stay hidden on the shared menu
- They tap "I want this" on a dish and leave a message, and you see the requests in the app. Nobody pays.

## Later

- Food journal (a meal with several dishes)
- Shopping list and scaling servings
- Export the menu as a PDF or image
- Custom menu themes

## Tech stack

- Next.js (App Router) + TypeScript + Tailwind CSS
- Supabase: Postgres database, Storage for photos, Auth for accounts
- AI: a vision model behind a server-side API route (currently Gemini). Only logged-in users can call it.
- Deployed on Vercel. Every merge into `main` redeploys the site.

## Run it locally

1. Create `.env.local` in the project folder:

   ```text
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   GEMINI_API_KEY=...
   GEMINI_MODEL=gemini-2.5-flash
   ```

2. Install and start:

   ```bash
   npm install
   npm run dev
   ```

3. Open http://localhost:3000. To try it on a phone on the same Wi-Fi, open the `Network:` address that `npm run dev` prints.

## Project structure

```text
src/
├── app/          pages: login, menu (the book), add-dish, dish/[id] (editor), api/extract-recipe
├── components/   Book, DishPageContent, ImageUploader, ImageCropper, Gallery, Illustrations, ...
├── lib/          book.ts (page order), i18n.tsx (zh/en text), supabase.ts
└── types/        Dish, DishImage, ExtractedRecipe
```

---

<a id="中文"></a>

# 灶记 · CookedBook

**一本绘本风的菜谱本，只记你真正做过的菜。**

网站：**https://cookedbook.vercel.app** · [English](#cookedbook--灶记) | 中文

灶记（英文名 CookedBook）不是收藏夹，而是一本在你厨房里已经做成功过的菜谱：用了什么、怎么做的、你改了哪里。下次想再做这道菜，翻开本子就行，不用再去找原来的帖子。

## 为什么要做这个

收藏的帖子和截图当菜谱并不好用：

- 收藏夹里混着很多不是菜谱的东西
- 作者可能哪天就把教程删了
- 每次做饭都要重新翻找同一篇帖子

灶记保存的是**你自己做成功的版本**，原帖没了，它也还在。

## 现在能做什么

- 像翻书一样看你的菜：封面上写着菜单名字，有目录，每个分类一章，每道菜一页
- 手动写菜谱，或者上传菜谱截图，让 AI 帮你填食材和步骤，你检查后再保存
- 每道菜可以传多张照片，能裁剪、旋转、设为封面
- 给菜打分，写上时间、难度、标签和自己的小贴士
- 按菜名、食材或标签搜索
- 简体中文和英文随时切换

手机优先，日系绘本风格：粗墨线、平涂色块、手绘食物插画。

## 下一步：分享

分享不是开饭店，也不用付钱。你把自己会做、愿意做的菜单分享给熟人，比如要来家里的朋友，或者还在加班的另一半。

- 一个分享链接，对方不用登录就能翻你的菜谱本
- 私人备注（比如"我总是盐放少"）在分享出去的菜单里不显示
- 对方在想吃的菜上点"我想吃这个"并留一句话，你在 app 里就能看到谁想吃什么

## 以后再做

- 饮食日记（一顿饭记几道菜）
- 购物清单、按人数调整分量
- 把菜单导出成 PDF 或图片
- 自定义菜单主题

## 技术

- Next.js（App Router）+ TypeScript + Tailwind CSS
- Supabase：Postgres 数据库，Storage 存照片，Auth 管账号
- AI：服务器端接口调用视觉模型（目前用 Gemini），只有登录的用户能用
- 部署在 Vercel，每次合并到 `main` 网站会自动更新

## 在自己电脑上运行

1. 在项目文件夹里建一个 `.env.local`：

   ```text
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   GEMINI_API_KEY=...
   GEMINI_MODEL=gemini-2.5-flash
   ```

2. 安装并启动：

   ```bash
   npm install
   npm run dev
   ```

3. 打开 http://localhost:3000。想用同一个 Wi-Fi 下的手机打开，就用 `npm run dev` 打印出来的 `Network:` 地址。

## 项目结构

```text
src/
├── app/          页面：login 登录、menu 菜谱本、add-dish 添菜、dish/[id] 编辑、api/extract-recipe AI 识别
├── components/   Book 书本、DishPageContent 菜的那一页、ImageUploader 上传、ImageCropper 裁剪、Gallery 相册、Illustrations 插画 ……
├── lib/          book.ts 页码顺序、i18n.tsx 中英文文字、supabase.ts
└── types/        Dish、DishImage、ExtractedRecipe
```
