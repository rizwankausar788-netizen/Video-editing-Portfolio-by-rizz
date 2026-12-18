# Cinematic Portfolio — Edit + Vercel Guide

Ye folder Vercel-ready hai. Isme hai:

- `index.html` — poori website (edit sirf iske andar wale CONFIG me karna hai)
- `videos/` — saare videos (`hero.mp4` = background video, `star-reel.mp4` = reel)
- `images/` — video posters (thumbnail)

## ✏️ Edit kaise karein (sabse easy tareeka)

`index.html` kholo, neeche scroll karke **CONFIG** wala hissa dhoondo.
Sirf wahi edit karo, baaki code chhune ki zaroorat nahi:

| Kya change karna hai | CONFIG me kya badlein |
|---|---|
| Naam | `name: "[His Name]"` me asli naam likho |
| Bada title | `title: "Video Editor"` |
| Title ke neeche caption/tagline | `tagline: "..."` |
| Background video | `videos/hero.mp4` ko naye video se replace karo (naam same rakho), ya naya video `videos/` me daal ke `heroVideo:` me uska path likho |
| Section ka title/caption | `workTitle:` aur `workCaption:` |
| Kisi video ka title/caption | `works:` list me us video ke block me `title:` / `caption:` |
| WhatsApp button | `whatsapp: "919876543210"` (country code ke saath, `+` ke bina) |
| Instagram button | `instagram: "username"` (`@` ke bina) |

### Naya video add karna

1. Video file ko `videos/` folder me daalo, jaise `videos/new-edit.mp4`
   (file naam me space mat rakho, `-` use karo)
2. `index.html` ke CONFIG me `works:` list me ek block copy-paste karo:

```js
,{
  title: "Naye Video Ka Title",
  caption: "Is video ke baare me ek line.",
  video: "videos/new-edit.mp4",
  poster: "",
  vertical: true   // reel (9:16) hai toh true, landscape hai toh false
}
```

Bas — video apne aap Selected Work me aa jayega.

> 💡 Video size chhota rakho (har video 10 MB se kam best hai), warna page slow khulega.
> Bade video ko pehle compress kar lo.

## 🚀 Vercel par deploy

### Tareeka 1 — GitHub + Vercel (RECOMMENDED, edit sabse easy)

1. GitHub par ek naya repository banao aur ye poora folder waha upload karo
2. [vercel.com](https://vercel.com) par jao → **Add New → Project** → wo GitHub repo select karo → **Deploy**
3. Ab jab bhi edit karna ho:
   - GitHub par repo kholo → `index.html` → pencil (✏️) icon → CONFIG badlo → **Commit changes**
   - Naya video add karna ho toh GitHub par `videos/` folder me **Add file → Upload files**
   - Commit karte hi Vercel **apne aap** site update kar dega (1 minute ke andar). Kuch aur karne ki zaroorat nahi.

### Tareeka 2 — Seedha Vercel par folder upload

1. Vercel dashboard me **Add New → Project** → folder drag-and-drop karo → Deploy
2. Lekin is tareeke me har edit ke baad poora folder **dobara upload** karna padega.
   Isiliye Tareeka 1 (GitHub) better hai.

## 🤖 Sabse easy: Muse se edit karwao

Kuch bhi change karna ho toh bas Muse ko yaha bol do, jaise:
*"Portfolio me naam Rahul kar do, title 'Cinematic Editor' kar do, aur ye naya video add kar do"*
Updated file mil jayegi — use GitHub par commit kar do, Vercel khud deploy kar dega.
