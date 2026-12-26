# Krishi Kaushal: crop disease help for farmers

Take a photo of a sick plant. The app tells you which crop it is, what is wrong, and what to do, in words a farmer can use, and in **English, Hindi or Gujarati**.

![Krishi Kaushal start page](public/Screenshot%202024-08-10%20211105.png)

## What it does

| Page | Function |
|---|---|
| **Plant analysis** | Sends a photo to Google Gemini and gets back crop, disease and treatment |
| **Crop prediction** | Suggests from soil, climate and last yield |
| **Farmer guide** | Short guides |
| **Voice** | Speak in place of typing |

## Run it

```bash
npm install && npm start            # the website, port 3000

cd server
npm install && node server.js       # the API, needs API_KEY=<your Gemini key> in .env
```

There is also a `Dockerfile`, and a slide deck: [`Krishi Kaushal PPT.pdf`](Krishi%20Kaushal%20PPT.pdf).

An AI can be wrong about a plant. Ask a local expert before you spray anything.

## Team

The code is by [Krish Panchani](https://github.com/Krish-Panchani). This is my copy of it.

---

Copy kept by [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
