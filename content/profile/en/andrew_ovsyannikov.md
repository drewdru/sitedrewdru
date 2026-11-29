::CvAboutCard
---
about: |
  I specialize in designing project architecture and building scalable, high-performance systems using TypeScript(Node.js, NestJS, Express), Python(FastAPI, Django), and modern frontend frameworks (Vue/Nuxt, React/Next, Angular).
  I'm also proficient in PostgreSQL, MongoDB, Docker, Nginx, Redis, RabbitMQ, and Kafka.
  I'm experienced in leading projects, machine learning integration, and performance optimization.
---
::

::CvExperienceCard
---
items:
  - label: '05/2025 to date - layer3.press - Full-stack Developer'
    content: |
      **Site:** [layer3.press](https://layer3.press)
      <br><br>
      **Skills:** JS/TS(Bun, Elysia, Drizzle, React, Remix, Zustand), PostgreSQL, Docker, Kubernetes, Helm, AWS (ECR, EKS), werf, GitHub Actions, Kafka, Redis, Nostr, LLMs(ChatGPT, Gemini).
      <br><br>
      **Overview:**
        - Developed layer3.press, a multi-tenant blogging platform with email and Nostr subscriptions, decentralized publishing, monetization, and AI content proccessing workflows.
        - Designed and implemented architecture, including backend APIs, frontend applications, authentication systems, event-driven services, and scheduled workflows.
        - Configured deployment infrastructure and developed scalable content processing and publishing pipelines.
    details: |
      **Nostr:**
        - Designed and implemented a Nostr client using NIPs and an event-driven architecture for content publishing (notes and articles), direct messages, social features (pins, profile search, comments, reactions), and monetization via Zaps (Bitcoin Lightning).
        - Built authentication with email OTP and browser extensions for Nostr secrets.
        - Developed services for multi-relay event publishing, Nostr event indexing and caching, profile synchronization, and automated content publishing workflows.
      <br>
      **Content Management & Creation:**
        - Developed WYSIWYG content editors using Lexical for MJML email templates and articles.
        - Built a Lexical plugins for images, YouTube embeds, Nostr integration, and paywall functionality, including article preview support.
        - Implemented a Markdown-to-HTML pipelines.
      <br>
      **Subscriptions & Monetization:**
        - Implemented subscription and monetization features including Stripe Connect integration, paid blog subscriptions, paywalled content access, and configurable subscription plans.
        - Developed gamified onboarding flows for configuring monetization, RSS/HTML sources with an opposing viewpoint, and piplines for content generation.
        - Added publisher membership management.
      <br>
      **AI Features:**
        - Developed AI content processing and generation features, including:
          - summarization;
          - content translation;
          - image generation;
          - analysis of opposing views on the same topic;
          - generation of new articles with choosen view based on analysis, crawled data, and summary.
        - Built piplines for live news story generation.
        - Implemented articles re-ranking.
      <br>
      **Infrastructure and Integrations:**
        - Implemented RSS and HTML crawling pipelines, including RSS URL normalization
        - Developed high-load background job processing with SSE notifications and reactive UI updates.
        - Built pipelines for article creation, signing, and publishing.
        - Integrated AWS KMS for secure key management.
        - Implemented X (Twitter) profile synchronization with Nostr blog.
        - Integrated hCaptcha.
  - label: '09/2023 to 04/2025 - EURO ATLANTIC SMART TECHNOLOGY LTD (SP. Z O.O) - Tech Lead / ML Engineer / Full-stack Developer'
    content: |
      **Site:** [EURO ATLANTIC SMART TECHNOLOGY LTD](https://euro-atlantic.pl/)
      <br><br>
      **Skills:** JS/TS(Node, NestJS, Prisma, React, Next), Python(FastAPI, PyTorch, nltk), Azure (OpenAI, Storage, AI AzureSpeach, Custom question answering), LLM(Anthropic, ChatGPT, Gemini, phi3, Llama, LlamaIndex), LangChain, ChromaDb, PostgreSQL, Docker, Kubernetes, AWS(S3, transcribe, EC2), RabbitMQ, Redis, Firebase, Ansible.
      <br><br>
      **Overview:**
        - Led development of AI Q&A chat system.
        - Designed and implemented architecture including scalable backend services, real-time communication, AI workflows, RAG, and data processing pipelines.
        - Improved AI response quality.
    details: |
      **AI Q&A Platform:**
        - Developed chat with REST API and SSE streaming.
        - Built knowledge base management workflows with document processing, OCR, audio transcription, and data preprocessing for RAG.
        - Integrated external knowledge sources and enterprise platforms including LMS Docebo, Google Drive, and AWS services.
      <br>
      **RAG & AI Optimization:**
        - Improved retrieval quality using RAGAS evaluation metrics, Optuna parameter tuning, and Cohere re-ranking.
        - Systematically analyzed and optimized document preprocessing, contextual enrichment, retrieval and query optimization, entity and relationship extraction, NER using BERT and domain specific Hugging Face models, hybrid search, conversation context, and context compression.
        - Investigated and implemented emerging RAG approaches, including Graph RAG, Corrective RAG, Self-Reflective RAG, and HyDE.
        - Led integration of LangChain and Langflow to improve AI workflow development and orchestration.
  - label: '11/2022 to 09/2023 - UDev - Full-stack Developer'
    content: |
      **Site:** [UDev](https://udev.dev/)
      <br><br>
      **Skills:** JS/TS(Node.js, Nest.js, Prisma, React.js, Next.js), Python(FastAPI, Django), SocketIO, PostgreSQL, Docker, Kubernetes, Kafka, MongoDB, GCP.
      <br><br>
      **Overview:**
        - Redesign project architecture, migration legacy code from Python to NestJS.
        - Improved API response times by 30x through SQL query optimization and backend performance improvements.
        - Developed voice assistant and smart speaker integrations using NLP command processing.
        - Implemented ML solutions for text-to-speech, voice cloning, lip-syncing, and computer vision.
    details: |
      **Tumeke Platform:**
        - Migrated the [Tumeke](https://www.tumeke.io/) project from Python to NestJS and redesigned the architecture for improved performance and maintainability.
        - Developed an algorithm for calculating and visualizing Ergonomic Posture Risk Assessment.
        - Optimized raw SQL queries and improved API response times by 30x.
      <br>
      **Smart Speaker Integration:**
        - Developed smart speaker skills with authentication APIs to play background music using NLP command processing and smart speaker API.
      <br>
      **Machine Learning & Computer Vision:**
        - Fine-tuned Hugging Face models for text-to-speech and voice cloning using small datasets.
        - Implemented lip-syncing for video streams.
        - Built a basketball tracking system using YOLOv8 to detect and track the ball in full-court video streams and dynamically adjusting the camera view to follow its movement.
  - label: '03/2022 to 11/2022 - Freelance (Upwork) - Full-stack Developer'
    content: |
      **Site:** [Upwork Profile](https://www.upwork.com/freelancers/~01e59297900f2b4845/)
      <br><br>
      **Skills:** JS/TS(NodeJS, Express, NestJS, Vue, Nuxt.js, ReactJS, NextJS), Python(Flask, Tornado), GraphQL, RabbitMQ, Docker, PostgreSQL.
      <br><br>
      **Overview:**
        - Developed gamified assessment system.
        - Built video surveillance platform.
        - Designed scalable backend architectures, complex business logic, and configuration-driven frontend system.
        - Implemented chat, video streaming, and data processing pipelines.
    details: |
      **Gamified Assessment Platform [Cibirlan](https://cibirlan.com/):**
        - Developed a game tournament scheduling system.
        - Implemented team creation algorithms with role assignment logic.
        - Built real-time chat using Socket.IO.
      <br>
      **Video Surveillance Platform:**
        - Implemented WebRTC video streaming pipelines for real-time surveillance processing, enabling integration of computer vision algorithms including object tracking, image enhancement, and stream analysis.
        - Designed a configuration-driven frontend architecture for an administration panel, controlling the UI components, layouts, and behavior through configurations provided by the backend.
  - label: '07/2021 to 03/2022 - Altermeliora - Full-stack Developer'
    content: |
      **Site:** [Altermeliora](https://altermeliora.com/)
      <br><br>
      **Skills:** JS/TS(Node, Nest, React), Python(Django),  GCP, PostgreSQL, Redis, Docker, MongoDB.
      <br><br>
      **Overview:**
        - Developed a payment platform for selling digital courses and physical products.
        - Designed and implemented workflows for product management, checkout processes, payments, invoicing, taxation, and sales analytics.
        - Integrated external services for payments, delivery, email notifications, and third-party course platforms.
    details: |
      **E-commerce Payment Platform:**
        - Developed product management features including product forms and category hierarchy builders.
        - Implemented invoice generation workflows with payment configuration, discounts, promo codes, and seller tax calculation.
        - Built customizable checkout flows with automated registration on third-party services.
        - Developed sales reporting and analytics functionality.
      <br>
      **External Integrations:**
        - Integrated delivery services including Shiptor and ChinaDivision.
        - Integrated payment providers including Bluesnap, Fondy, PayPal, YooMoney, and Stripe.
        - Implemented email delivery workflows using SendGrid.
        - Integrated external course selling platforms.
      <br>
      **Additional Features:**
        - Developed calorie calculation functionality.
        - Implemented cross-platform synchronization.
        - Built multilingual interfaces.
  - label: '10/2020 to 06/2021 - Freelance (Upwork) - Full-stack Developer'
    content: |
      **Site:** [Upwork Profile](https://www.upwork.com/freelancers/~01e59297900f2b4845)
      <br><br>
      **Skills:** JS/TS, Node(Nest.js, Angular), AWS(Amplify/Lambda/DynamoDB/Cognito), RabbitMQ, Docker, PostgreSQL, MongoDB.
      <br><br>
      **Overview:**
        - Developed platforms for logistics, SaaS, and website security analysis.
    details: |
      **Freight Transportation Platform:**
        - Developed an administrative panel for configuring logistics routes
        - Implemented Cognito authentication, geocoding, and data visualization using [HERE Maps](https://here.com) services.
      <br>
      **SaaS Platform [I-EXP](https://www.linkedin.com/company/viartech/about/):**
        - Designed and implemented scalable architecture for white-label licensing.
        - Developed a Telegram bot, neural network training data generation tools, image similarity vector search, and authentication workflows.
      <br>
      **Website Security Analysis Platform:**
        - Developed a system for automated website security analysis and assessment.
  - label: '08/2018 to 10/2020 - YLab - Lead Full-stack Developer'
    content: |
      **Site:** [YLab](https://ylab.io/)
      <br><br>
      **Skills:** Python(FastAPI,Django/DRF,Flask), SqlAlchemy, TensorFlow, TypeScript, Angular.JS, VueJS, Go, PostgreSQL, Redis, Celery, Docker, Minio, S3, scrapy/selenium, Clickhouse, MSSql.
      <br><br>
      **Overview:**
        - Led development teams of up to 10 engineers while designing and implementing fintech products.
        - Collaborated directly with customers to translate business requirements into scalable technical solutions, planned development roadmaps, managed sprint execution, and coordinated feature delivery.
        - Mentored and onboarded new developers, enabling rapid project setup and efficient integration into complex codebases.
    details: |
      **[onfin.io (ECN.Broker)](https://onfin.io/):**
        - Led development of a fintech trading platform including an administration panel, user accounts, trader training pages, landing pages, email templates, authentication, and customer interfaces.
        - Developed a MetaTrader 4 integration microservice, Telegram bot, referral program, and Forex calculation tools.
        - Integrated RBK.money, AccentPay, Interkassa, and SorexPay payment providers.
        - Integrated RAMM copy trading, Bpilot contract specifications, IndigoSoft services, Google Charts, Quill WYSIWYG editor, Claws&Horns, and SendGrid email delivery.
      <br>
      **[B2B-export Platform](https://www.b2b-sn.com/):**
        - Developed administration panel, user account pages, email templates, category hierarchy management, and bulk product import.
        - Integrated ABBYY translation services for automated product localization.
      <br>
      **[Carreta](https://carreta.ru/):**
        - Developed product price crawling and bulk price import functionality.
      <br>
      **Internal Products:**
        - Developed internal tools including a CSV/XLS reporting aggregator, user testing platform, and OCR processing system.
  - label: '09/2016 to 02/2018 - Aigeo - Full-stack Developer'
    content: |
      **Site:** [Aigeo](https://aigeo.ru/)
      <br><br>
      **Skills:** Python(Django/SQLAlchemy), TypeScript, AngularJS, OpenLayers 3, PostgreSQL, PostGIS.
      <br><br>
      **Overview:**
        - Developed geospatial applications and mapping tools for the Yenisei GIS platform.
        - Designed GIS solutions combining interactive map interfaces with spatial data processing pipelines.
        - Built medical GIS features and geospatial data normalization tools to improve the accuracy and quality of spatial analysis.
    details: |
      **Yenisei GIS Platform:**
        - Developed geospatial applications and interactive mapping tools using OpenLayers 3.
        - Implemented backend services for processing and managing spatial data with Python, PostgreSQL, and PostGIS.
        - Developed [medical GIS functionality](https://med-monitor.ru/) for visualization and analysis of healthcare related geospatial data.
      <br>
      **Geospatial Data Processing:**
        - Implemented [Aigeo References](http://references.aigeo.ru), a comprehensive geospatial reference management system.
        - Developed [geospatial data normalization tools](https://api.aigeo.ru/pages/normalizer) for addresses, coordinates, and administrative locations to improve the accuracy of spatial matching and mapping algorithms.
---
::

::MotionMarkdownCard
---
content: |
  ### Degree
  - Artificial intelligence - Master of Computer Science (MCS) - 2018 - SibSAU.
  - Software engineering - Bachelor of Computer Science (BCompSc) - 2016 - SibSAU.
---
::


::MotionMarkdownCard
---
content: |
  ### Personal Projects
  <br>

  Beyond my commercial experience, I continuously build personal projects to experiment with new technologies, explore architectural ideas, and develop production quality systems from scratch.
  Visit [dev.drewdru.com](https://dev.drewdru.com) to explore interactive demos and detailed project pages. If you'd like to dive into the implementation details, my [GitHub](https://github.com/drewdru) contains the source code for these and other projects.
  <br><br>
  #### Featured Project
  <br>

  **Site:** [ManeTalk](https://manetalk.com/en)

  **Skills:** NestJS, Vue.js, Nuxt, Electron, RabbitMQ, Kafka, Docker, Godot, PostgreSQL, MinIO.

  **Overview:** Developed the ManeTalk website with SSO authentication and a microservices for game modules. Designed scalable REST and event-driven APIs for managing profile data, character textures, inventories, and real-time chat integrated with the Godot Engine. Implemented advanced anti-abuse systems including per endpoint rate limiting, gibberish and Detoxify message classification, and multi account spam and flood detection using Longest Common Subsequence analysis. Built a Telegram bot for administration and moderation, along with a desktop game launcher featuring an integrated anti-cheat system.
---
::