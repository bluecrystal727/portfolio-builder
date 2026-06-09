<a href="https://www.portfolio-builder">
  <img alt="portfolio-builder Banner" src="./public/og.png" width="100%">
</a>

<h1 align="center">portfolio-builder</h1>
<p align="center">
  Open-source personal site builder. Turn your LinkedIn or PDF resume into a dynamic website. Powered by Together.ai.
</p>

---

## 🛠 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,ts,vercel,aws,redis,clerk" alt="Tech Icons"/>
</p>

- **AI / LLM:** Together.ai, Vercel AI SDK  
- **Frontend:** Next.js App Router  
- **Authentication:** Clerk  
- **Database:** Upstash Redis  
- **Storage:** AWS S3 (PDFs)  
- **Observability:** Helicone  
- **Hosting:** Vercel

---

## ⚡ How it Works

1. Create an account via **Clerk**.  
2. Upload a PDF or LinkedIn export — files are stored in **S3** with a safety check via **Llama Guard**.  
3. PDF is sent to **Qwen3 Coder Next** for structured data extraction (JSON).  
4. A dynamic route is generated for your personal website, ready to view or publish.

---

## 🚀 Features Added

- Converts PDF resumes or LinkedIn profiles into personal websites  
- Fully dynamic routing for generated sites  
- Secure authentication & user management via **Clerk**  
- Cloud storage with S3 + safety checks  
- Observability with **Helicone**  
- Simple, production-ready deployment with Vercel  

---

## 🚀 Getting Started

```bash
# Clone repository
git clone https://github.com/bluecrystal727/portfolio-builder.git
cd portfolio-builder

# Install dependencies
pnpm install

# Run locally
pnpm run dev
```

---

## 🎯 Future Tasks

- Add comprehensive error logging
- Enable preview page for existing sites 
- Allow editing links and sections
- Add toggleable themes (start with Ghibli)
- Delete previously uploaded resumes when uploading a new one

---

## 📫 Contact
- GitHub: https://github.com/bluecrystal727/portfolio-builder
- Email: bluecrystal727@outlook.com