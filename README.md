# Shaik Sameer Roshan | Portfolio

Personal portfolio for my work in **data science, AI/ML engineering, and software development**. The site brings together my experience, skills, selected projects, and contact information in a responsive, interactive showcase.

## Table of Contents

- [About](#about)
- [Portfolio Features](#portfolio-features)
- [Projects](#projects)
- [Technology](#technology)
- [Run Locally](#run-locally)
- [Customization](#customization)
- [Contact Form Setup](#contact-form-setup)
- [Project Structure](#project-structure)
- [Contact](#contact)

## About

I build practical software and AI solutions for real-world problems, with experience spanning document-grounded AI, time-series forecasting, computer vision, biomedical signal analysis, and full-stack development.

The portfolio also presents my AI/ML internship and team-lead experience at TechQRT, including my work on an AI Knowledge Base Bot for Vidyashilp University and TechQRT.

## Portfolio Features

- Responsive single-page portfolio with sections for introduction, about, services, experience, projects, skills, and contact.
- Interactive project explorer with previews and detailed project information.
- Project screenshots, technology lists, feature descriptions, and links where available.
- Animated visual design, section transitions, and a custom cursor on supported devices.
- Reduced-motion support for visitors who prefer fewer animations.
- Contact form with selectable topics and email-app fallback.

## Projects

| Project | Overview | Technologies |
|---|---|---|
| **GDP Nowcasting & Forecasting with TFT** | Ongoing exploration of early GDP estimates using historical GDP data and higher-frequency economic indicators. | Python, time-series analysis, TFT, statistical and machine-learning models |
| **AWS-Based IoT Communication and Streaming System** | Edge-to-cloud communication and media workflow experiments with Raspberry Pi devices and AWS. | AWS EC2, Ubuntu, Raspberry Pi, MQTT, MediaMTX, FFmpeg, RTSP, RTMP, HLS, WebRTC |
| **AI Knowledge Base Bot (AIKB)** | Deployed PDF question-answering application with document-grounded responses and page-level citations. | Next.js, React, TypeScript, Supabase, PostgreSQL/pgvector, Ollama, Llama 3 |
| **Cricket Bowling Biomechanical Analysis** | CNN+LSTM project for classifying bowling phases and evaluating delivery legality from video frames. | Python, TensorFlow, Keras, CNN+LSTM, computer vision |
| **EEG-Based Alzheimer's Disease Classification System** | EEG signal analysis and classification application with interactive visualizations and downloadable reports. | Python, Streamlit, MNE-Python, LightGBM, XGBoost, SHAP |
| **FinSight AI - Financial Chatbot** | Finance-focused chatbot concept for news retrieval, document analysis, summarization, and sentiment analysis. | Java, Java Swing, Python, MongoDB, MySQL, NewsAPI |

Open a project in the portfolio for its full description, features, technical highlights, screenshots, and available links.

## Technology

### Portfolio

- HTML, CSS, and vanilla JavaScript
- Three.js and GSAP, loaded from CDNs
- Google Fonts

### Project experience

Project technologies vary and include Python, TensorFlow, PyTorch, Streamlit, React, Supabase, PostgreSQL/pgvector, Ollama, AWS, and Java.

## Run Locally

This is a static website; no package installation or build step is required.

### Using Python

From the portfolio folder, start a local server:

```powershell
py -m http.server 8000
```

Visit [http://localhost:8000](http://localhost:8000) in your browser.

### Using VS Code

Open the folder in VS Code and preview `index.html` with a local static-server extension such as Live Server. Serving the folder locally is recommended so images and other assets load consistently.

## Customization

Most site content is defined in the `D` object near the beginning of the main script in `index.html`. This includes:

- Name, roles, headline, and introduction.
- Email, LinkedIn and GitHub URLs, and resume filename.
- About text, stats, experience, services, skills, and contact topics.
- Project descriptions, technologies, features, screenshots, and links.

Theme colors and typography are controlled by CSS custom properties near the beginning of `index.html`. When changing asset paths, keep them aligned with the files in this folder.

## Contact Form Setup

By default, `formEndpoint` is empty. Submitting the form opens the visitor's email application with a prefilled message addressed to the configured portfolio email.

To submit messages to a hosted form service, set `formEndpoint` in the `D` object to a configured Formspree endpoint. The form sends the name, email, message, and selected topics to that endpoint.

## Project Structure

```text
PORTFOLIO/
|-- index.html
|-- README.md
|-- RESUMEE.pdf
|-- data-ai-photo.png
|-- Tony Stark Trailer GIF.gif
`-- assets/
    |-- aikb/       # AI Knowledge Base Bot screenshots
    `-- eeg/        # EEG project screenshots
```

- `index.html` contains the portfolio layout, styles, interactions, and content.
- `RESUMEE.pdf` is the resume linked from the site.
- `data-ai-photo.png` is used in the home section.
- `assets/aikb/` and `assets/eeg/` contain project screenshots used in project details.

## Contact

- **Email:** [shaiksameerroshan88@gmail.com](mailto:shaiksameerroshan88@gmail.com)
- **LinkedIn:** [linkedin.com/in/shaik-sameer-roshan](https://www.linkedin.com/in/shaik-sameer-roshan/)
- **GitHub:** [github.com/sameerroshan88](https://github.com/sameerroshan88)
