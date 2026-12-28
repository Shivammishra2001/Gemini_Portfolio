# 🚀 AI-Powered Portfolio – Effortless, Customizable, Professional

**Create a powerful, modern developer portfolio in minutes — fully customizable through a single JSON file and enhanced by AI.**  
No coding knowledge required. Just configure, deploy, and showcase your best self.

![Portfolio Preview](https://raw.githubusercontent.com/shivammishra/ai-portfolio-system-landing-page/refs/heads/main/assets/portfolio.png)

<p align="center">
  <a href="https://shivammishra.tech/"><img src="https://img.shields.io/badge/Demo-Live%20Site-brightgreen" alt="Live Demo"></a>
  <a href="docs/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-100%25-blue" alt="TypeScript"></a>
  <a href="docs/CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg" alt="Contributions Welcome"></a>
  <a href="https://github.com/shivammishra/portfolio/issues"><img src="https://img.shields.io/github/issues/shivammishra/portfolio" alt="GitHub Issues"></a>
  <a href="https://github.com/shivammishra/portfolio/stargazers"><img src="https://img.shields.io/github/stars/shivammishra/portfolio" alt="GitHub Stars"></a>
</p>

> 🌟 **NEW**: Looking for the marketing landing page? Check out our [dedicated landing page repository](https://github.com/shivammishra/portfolio-builder-landing) with SEO-optimized content designed to showcase this portfolio builder to the world!

---

## ✨ Why Choose This Portfolio?

| Traditional Portfolios              | **This Portfolio**                                   |
|-------------------------------------|-----------------------------------------------------|
| Tedious manual edits                | **Edit 1 JSON file — instant updates**              |
| Risk of breaking code               | **Zero coding required**                            |
| Complex, hard-to-customize codebase | **Intuitive configuration, AI-powered assistance**  |
| Outdated design                     | **Modern, responsive layout**                       |

---

## 🚦 Quick Start (5 Minutes)

<details>
<summary><strong>Step-by-step Setup</strong></summary>

1. **Fork & Clone**
    ```bash
    git clone [https://github.com/shivammishra/portfolio.git](https://github.com/shivammishra/portfolio.git)
    cd portfolio
    ```

2. **Install Dependencies**
    ```bash
    npm install
    # or
    pnpm install
    # or
    yarn install
    ```

3. **Get a Google Gemini API Key**
- Visit [Google AI Studio](https://aistudio.google.com/)
  - Sign in, create an API key, and copy it.

4. **Configure Environment**
- Copy `.env.example` to `.env.local`
  - Add your API key:
      ```
      GOOGLE_GENERATIVE_AI_API_KEY=your_google_ai_api_key_here
      ```

5. **Edit Your Info**
- Fill `portfolio-config.json` with your information (see below).

6. **Add Images**
- Replace images in `/public/` as needed (profile, projects, etc).

7. **Run Locally**
    ```bash
    npm run dev
    ```
- Visit [http://localhost:3000](http://localhost:3000)

8. **Deploy**
    ```bash
    npm run build
    ```
- Deploy to Vercel, Netlify, or any platform.

</details>

---

## 🤖 AI-Driven Configuration

**Let AI build your portfolio configuration for you!**

- Upload your resume (PDF/DOC) and the sample `portfolio-config.json` to ChatGPT or Claude.
- Use this prompt:
    ```
    Please generate a portfolio-config.json using my resume and this template. Include my experience, skills, projects, and suggested images.
    ```
- Alternatively, manually edit `portfolio-config.json` to customize your info, skills, and projects.

---

## 🗂️ Project Structure

<details>
<summary><strong>View File Structure</strong></summary>
