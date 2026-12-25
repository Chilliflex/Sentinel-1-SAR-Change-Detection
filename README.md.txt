<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shivanshu Pandey - AI/ML Engineer & Data Scientist</title>
    <meta name="description" content="Portfolio of Shivanshu Pandey - Results-oriented Data Scientist and AI/ML Engineer with advanced skills in machine learning, MLOps, and cloud deployment. Passionate about building scalable models and translating innovative ideas into real-world solutions.">

    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }
        .container { max-width: 1200px; margin: 0 auto; padding: 20px; }
        header {
            background: rgba(255,255,255,0.95);
            border-radius: 20px;
            padding: 40px;
            margin-bottom: 30px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.08);
            text-align: center;
            backdrop-filter: blur(10px);
        }
        .profile-img {
            width: 140px; height: 140px;
            border-radius: 50%;
            background: linear-gradient(45deg, #667eea, #764ba2);
            display: flex; align-items: center; justify-content: center;
            margin: 0 auto 18px;
            font-size: 56px; color: white;
            box-shadow: 0 10px 25px rgba(0,0,0,0.17);
        }
        h1 {
            font-size: 2.5rem; font-weight: 700; margin-bottom: 10px;
            background: linear-gradient(45deg, #667eea, #764ba2);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
        }
        .subtitle { font-size: 1.15rem; color: #666; margin-bottom: 15px; }
        .contact-info {
            display: flex; justify-content: center; gap: 32px; flex-wrap: wrap;
            margin-top: 18px;
        }
        .contact-item {
            display: flex; align-items: center; gap: 8px; color: #5a5a5a; text-decoration: none;
            transition: color 0.3s ease;
        }
        .contact-item:hover { color: #667eea; }
        .section {
            background: rgba(255,255,255,0.97);
            border-radius: 20px; padding: 40px; margin-bottom: 32px; box-shadow: 0 20px 40px rgba(0,0,0,0.07);
            backdrop-filter: blur(5px);
        }
        h2 {
            font-size: 2rem; font-weight: 600; color: #333; margin-bottom: 18px;
            border-bottom: 3px solid #667eea; padding-bottom: 8px;
        }
        .about-text {
            font-size: 1.08rem;
            line-height: 1.7;
            color: #555;
            margin-bottom: 14px;
        }
        .highlight {
            background: linear-gradient(120deg, #a8edea 0%, #fed6e3 100%);
            padding: 2px 8px;
            border-radius: 6px;
            font-weight: 500;
        }
        .education-details, .certification-item { margin-bottom: 22px; }
        .education-details strong { font-size: 1.08rem; }
        .certifications-list { margin-top: 10px; }
        .certification-item strong { font-size: 1.08rem; display: block; margin-bottom: 6px; }
        .certification-item ul { list-style: disc inside; margin-left: 12px; margin-bottom: 0; }
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px,1fr));
            gap: 28px;
            margin-top: 16px;
        }
        .skill-category {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            border-radius: 15px; padding: 22px; color: white;
        }
        .skill-category h4 { font-size: 1.08rem; margin-bottom: 15px; font-weight: 600; }
        .skill-list { list-style: none; }
        .skill-list li { margin-bottom: 8px; position: relative; padding-left: 20px;}
        .skill-list li::before { content: '▶'; position: absolute; left: 0; color: rgba(255,255,255,0.8);}
        .experience-item {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white; border-radius: 15px; padding: 25px; margin-bottom: 20px;
        }
        .experience-title { font-size: 1.17rem; font-weight: 600; margin-bottom: 2px; }
        .experience-company { font-size: 1.08rem; margin-bottom: 3px; opacity: 0.9; }
        .experience-duration { font-size: 0.98rem; opacity: 0.84; margin-bottom: 10px; }
        .achievement-item {
            background: rgba(255,255,255,0.25);
            border-radius: 8px;
            padding: 13px; margin-bottom: 10px; color: #222; backdrop-filter: blur(8px);
        }
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px,1fr));
            gap: 25px; margin-top: 18px;
        }
        .project-card {
            background: #fff;
            border-radius: 15px;
            padding: 24px;
            box-shadow: 0 10px 28px rgba(0,0,0,0.11);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            border-left: 5px solid #667eea;
        }
        .project-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 18px 32px rgba(0,0,0,0.13);
        }
        .project-title { font-size: 1.22rem; font-weight: 600; color: #333; margin-bottom: 10px; }
        .project-tech {
            background: linear-gradient(45deg,#667eea,#764ba2); color: white;
            padding: 6px 14px; border-radius: 16px; font-size: 0.95rem;
            display: inline-block; margin-bottom: 15px;
        }
        .project-description { color: #666; line-height: 1.55; margin-bottom: 11px;}
        .project-features { list-style: none; margin-bottom: 13px;}
        .project-features li {
            color: #555; margin-bottom: 4px; position: relative; padding-left: 21px;
        }
        .project-features li::before {
            content: '✓'; position: absolute; left: 0; color: #4caf50; font-weight: bold;
        }
        .project-link { color: #667eea; text-decoration: none; font-weight: 500; transition: color 0.3s ease; }
        .project-link:hover { color: #764ba2; }
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px,1fr));
            gap: 16px; margin-top: 16px;
        }
        .stat-card {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white; text-align: center; padding: 28px 13px;
            border-radius: 15px; box-shadow: 0 10px 28px rgba(0,0,0,0.09);
        }
        .stat-number { font-size: 2.2rem; font-weight: 700; margin-bottom: 4px; }
        .stat-label { font-size: 0.97rem; opacity: 0.88; }
        .cta-section {
            text-align: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-radius: 20px;
            padding: 50px 37px;
        }
        .cta-title { font-size: 1.75rem; margin-bottom: 13px;}
        .cta-text { font-size: 1.08rem; opacity: 0.92; margin-bottom: 27px;}
        .btn-primary {
            background: white; color: #667eea; padding: 15px 30px;
            border-radius: 50px; text-decoration: none; font-weight: 600;
            transition: transform 0.3s, box-shadow 0.3s;
            display: inline-block;
        }
        .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 10px 28px rgba(0,0,0,0.18);}
        footer { text-align: center; padding: 24px; color: white; opacity: 0.82; font-size: 0.95rem;}
        @media (max-width: 768px) {
            .container { padding: 10px; }
            header, .section { padding: 18px; }
            h1 { font-size: 2rem; }
            .contact-info { flex-direction: column; align-items: center; gap: 12px;}
            .skills-grid, .projects-grid, .stats-grid { grid-template-columns: 1fr; }
        }
        .scroll-to-top {
            position: fixed; bottom: 30px; right: 30px; width: 52px; height: 52px;
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white; border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            font-size: 22px; text-decoration: none; opacity: 0;
            transition: opacity 0.3s ease; box-shadow: 0 5px 16px rgba(0,0,0,0.16);
        }
        .scroll-to-top.visible { opacity: 1; }
        .scroll-to-top:hover { transform: translateY(-2px); box-shadow: 0 10px 26px rgba(0,0,0,0.27);}
    </style>
</head>
<body>
    <div class="container">
        <header id="home">
            <div class="profile-img"><i class="fas fa-user"></i></div>
            <h1>Shivanshu Pandey</h1>
            <p class="subtitle">AI/ML Engineer & Data Scientist</p>
            <div class="contact-info">
                <a href="mailto:shivanshu135.work@gmail.com" class="contact-item"><i class="fas fa-envelope"></i> shivanshu135.work@gmail.com</a>
                <a href="https://github.com/Chilliflex" class="contact-item" target="_blank"><i class="fab fa-github"></i> GitHub</a>
            </div>
        </header>

        <section class="section">
            <h2><i class="fas fa-user-circle"></i> About Me</h2>
            <p class="about-text">
                Driven and detail-oriented Data Science and AI/ML Engineering student seeking opportunities to contribute innovative solutions within dynamic organizations. With hands-on experience in developing and optimizing machine learning models—including NLP and computer vision—and a strong foundation in scalable ML pipelines, I am committed to delivering robust, real-world AI applications. 
            </p>
            <p class="about-text">
                Eager to learn emerging technologies, I demonstrate strong analytical abilities and adaptability, thriving in collaborative, fast-paced settings. Equipped with excellent communication and teamwork skills, I am well-positioned for tackling complex challenges and supporting team-driven environments.
            </p>
        </section>


        <section class="section">
            <h2><i class="fas fa-graduation-cap"></i> Education</h2>
            <div class="education-details">
                <strong>Bachelor of Technology</strong><br>
                Vidyalankar Institute of Technology, Mumbai<br>
                2022 - 2026<br>
                CGPA: 9.20
            </div>
        </section>

        <section class="section">
            <h2><i class="fas fa-certificate"></i> Certifications</h2>
            <div class="certifications-list">

                <div class="certification-item">
                    <strong>Complete MLOps Bootcamp With 10+ End To End ML Projects (Krish Naik)</strong>
                    <ul>
                        <li>Python for Data Science & ML pipelines</li>
                        <li>Version Control: Git & GitHub</li>
                        <li>Containerization: Docker</li>
                        <li>Experiment Tracking: MLflow, AWS integration</li>
                        <li>Data Versioning: DVC & DagsHub</li>
                        <li>Workflow Automation: Apache Airflow & Astro</li>
                        <li>CI/CD: GitHub Actions</li>
                        <li>ETL Pipeline Implementation: Airflow</li>
                        <li>End-to-End ML & NLP Project Delivery</li>
                        <li>Deployment, Scaling, and Monitoring: AWS SageMaker, Grafana & PostgreSQL</li>
                        <li>Gen AI with AWS Cloud</li>
                    </ul>
                    <a href="https://github.com/Chilliflex/Chilliflex.github.io/blob/82e73f95d02344a72fcffc8913ba6ff0a863e89c/UC-ef6c5fbe-4d5b-44dd-a58c-9c21f94ccfb4.pdf" class="btn-primary" target="_blank">
                        <i class="fas fa-external-link-alt"></i> View Certificate
                    </a>
                </div>

                <div class="certification-item">
                    <strong>Complete Generative AI Course With Langchain and Huggingface (Ongoing)</strong>
                    <ul>
                        <li>Generative AI fundamentals and applications</li>
                        <li>Langchain tool integration and workflow</li>
                        <li>Huggingface model customization and deployment</li>
                        <li>Building real-world generative AI applications</li>
                        <li>Retrieval-Augmented Generation (RAG) pipelines</li>
                        <li>Deployment strategies for scalability</li>
                    </ul>
                </div>

                <div class="certification-item">
                    <strong>Complete Agentic AI Bootcamp With LangGraph and Langchain (Ongoing)</strong>
                    <ul>
                        <li>Designing intelligent, autonomous agents</li>
                        <li>Building workflows and managing agent state with LangGraph</li>
                        <li>Developing multi-agent collaborative systems</li>
                        <li>Deploying agentic applications for real-world tasks</li>
                    </ul>
                </div>
            </div>
        </section>

        <section class="section">
            <h2><i class="fas fa-cogs"></i> Technical Skills</h2>
            <div class="skills-grid">
                <div class="skill-category">
                    <h4><i class="fas fa-code"></i> Programming Languages</h4>
                    <ul class="skill-list">
                        <li><strong>Python</strong> - Advanced proficiency in data science and ML</li>
                        <li><strong>C++</strong> - Object-oriented programming</li>
                        <li><strong>SQL</strong> - Database management and queries</li>
                    </ul>
                </div>
                
                <div class="skill-category">
                    <h4><i class="fas fa-brain"></i> Machine Learning & AI</h4>
                    <ul class="skill-list">
                        <li>Scikit-learn, PyTorch, Hugging Face</li>
                        <li>XGBoost, Knowledge Distillation</li>
                        <li>YOLOv8, NLP, CE-BERT, OCR (Tesseract)</li>
                    </ul>
                </div>
                
                <div class="skill-category">
                    <h4><i class="fas fa-cloud"></i> MLOps & Deployment</h4>
                    <ul class="skill-list">
                        <li>Flask, FastAPI</li>
                        <li>Docker, Nginx</li>
                        <li>GitHub Actions, MLflow</li>
                        <li>AWS Cloud Platforms</li>
                    </ul>
                </div>
                
                <div class="skill-category">
                    <h4><i class="fas fa-database"></i> Tools & Technologies</h4>
                    <ul class="skill-list">
                        <li>MongoDB, Git/GitHub</li>
                        <li>Postman, Google Colab</li>
                        <li>VS Code, Jupyter Notebooks</li>
                        <li>CUDA for GPU acceleration</li>
                    </ul>
                </div>
            </div>
        </section>

        <section class="section">
            <h2><i class="fas fa-briefcase"></i> Professional Experience</h2>
            <div class="experience-item">
                <div class="experience-title">Machine Learning Intern</div>
                <div class="experience-company">Suvidha Foundation</div>
                <div class="experience-duration">April 1, 2025 - May 31, 2025</div>
                <h4 style="margin-bottom: 12px;">Key Achievement: CE-BERT Lite Development</h4>
                <div class="achievement-item">
                    <strong>3.6× Faster Inference:</strong> Optimized transformer model for superior performance
                </div>
                <div class="achievement-item">
                    <strong>75% Smaller Model Size:</strong> Reduced from 420MB to 25MB using advanced compression
                </div>
                <div class="achievement-item">
                    <strong>75% Lower Energy Consumption:</strong> Sustainable AI deployment optimization
                </div>
                <div class="achievement-item">
                    <strong>Only 1.3% Accuracy Trade-off:</strong> Maintained high performance standards
                </div>
            </div>
        </section>

        <section class="section">
            <h2><i class="fas fa-project-diagram"></i> Featured Projects</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <div class="project-title">Phishing Website Detection</div>
                    <div class="project-tech">MLOps • FastAPI • Docker • AWS • CI/CD</div>
                    <p class="project-description">
                        Complete end-to-end ML pipeline for cybersecurity applications with production-ready deployment.
                    </p>
                    <ul class="project-features">
                        <li>Automated data ingestion and preprocessing</li>
                        <li>Model drift detection and monitoring</li>
                        <li>FastAPI REST API for real-time predictions</li>
                        <li>Docker containerization and AWS deployment</li>
                        <li>CI/CD with GitHub Actions and MLflow tracking</li>
                    </ul>
                    <a href="https://github.com/Chilliflex/networksecurity" class="project-link" target="_blank">
                        <i class="fab fa-github"></i> View on GitHub
                    </a>
                </div>
                <div class="project-card">
                    <div class="project-title">Number Plate Detection System</div>
                    <div class="project-tech">YOLOv8 • PyTorch • CUDA • OCR</div>
                    <p class="project-description">
                        Real-time vehicle identification system with advanced computer vision capabilities.
                    </p>
                    <ul class="project-features">
                        <li>YOLOv8-based object detection</li>
                        <li>OCR integration for text extraction</li>
                        <li>CUDA acceleration for speed</li>
                        <li>Real-time inference</li>
                    </ul>
                    <a href="https://github.com/Chilliflex/NumberPlateDetection" class="project-link" target="_blank">
                        <i class="fab fa-github"></i> View on GitHub
                    </a>
                </div>
                <div class="project-card">
                    <div class="project-title">Student Performance Prediction</div>
                    <div class="project-tech">
                        Machine Learning • Data Analysis • Python • Statistical Modeling
                    </div>
                    <p class="project-description">
                        Developed a predictive machine learning model to forecast student academic performance by leveraging demographic and educational data. The solution aims to identify at-risk students early to enable timely interventions.
                    </p>
                    <ul class="project-features">
                        <li>Implemented extensive data preprocessing and feature engineering to extract meaningful patterns</li>
                        <li>Evaluated multiple algorithms including Linear Regression, Random Forest, and XGBoost for optimal predictive accuracy</li>
                        <li>Conducted thorough performance analysis using cross-validation and interpretability techniques</li>
                    </ul>
                    <a href="https://github.com/Chilliflex/Student-Performance-Prediction" class="project-link" target="_blank"><i class="fab fa-github"></i> View on GitHub</a>
                </div>
                <div class="project-card">
                    <div class="project-title">Document Translator</div>
                    <div class="project-tech">Python • NLP • Document Processing</div>
                    <p class="project-description">
                        Intelligent document translation system for multilingual document processing with advanced NLP capabilities.
                    </p>
                    <a href="https://github.com/Chilliflex/Document-Translator" class="project-link" target="_blank"><i class="fab fa-github"></i> View on GitHub</a>
                </div>
                <div class="project-card">
                    <div class="project-title">Sentinel-1 SAR Change Detection</div>
                    <div class="project-tech">Remote Sensing • Google Earth Engine • Environmental Monitoring</div>
                    <p class="project-description">
                        Designed an automated change detection system utilizing satellite radar imagery to monitor urban growth and environmental shifts. This solution supports data-driven decision-making for sustainable land use and management.
                    </p>
                    <ul class="project-features">
                        <li>Applied advanced satellite image processing techniques on Google Earth Engine platform</li>
                        <li>Developed algorithms to detect and quantify spatial changes in land cover and water bodies</li>
                        <li>Generated actionable insights to support environmental conservation and urban planning efforts</li>
                    </ul>
                <a href="https://github.com/Chilliflex/Sentinel-1-SAR-Change-Detection" class="project-link" target="_blank"><i class="fab fa-github"></i> View on GitHub</a>
                </div>
                <div class="project-card">
                    <div class="project-title">House Price Prediction</div>
                    <div class="project-tech">Flask • Full-Stack • Linear Regression</div>
                    <p class="project-description">
                        Full-stack web application for Bangalore house price prediction with interactive frontend.
                    </p>
                    <ul class="project-features">
                        <li>Extensive data cleaning and feature engineering</li>
                        <li>RESTful API with Flask backend</li>
                        <li>Interactive user interface</li>
                        <li>End-to-end full-stack development</li>
                    </ul>
                    <a href="https://github.com/Chilliflex/Bangalore-House-Price-Prediction" class="project-link" target="_blank"><i class="fab fa-github"></i> View on GitHub</a>
                </div>
                <div class="project-card">
                    <div class="project-title">Dementia Prediction Model</div>
                    <div class="project-tech">Healthcare AI • Machine Learning • Python</div>
                    <p class="project-description">
                        Healthcare-focused machine learning model for early dementia detection, contributing to better patient outcomes.
                    </p>
                    <a href="https://github.com/Chilliflex/Dementia-Model" class="project-link" target="_blank"><i class="fab fa-github"></i> View on GitHub</a>
                </div>
            

            <div class="project-card">
                <div class="project-title">Pose Detection Using MediaPipe</div>
                <div class="project-tech">Python • OpenCV • MediaPipe • Real-time Landmark Detection</div>
                <p class="project-description">
                    Developed a real-time 3D pose, hand, and face landmark detection system using MediaPipe and OpenCV. The system captures webcam feed, visualizes key landmarks, and exports structured JSON data compatible with 3D animation software like Blender.
                </p>
                <ul class="project-features">
                    <li>Real-time full-body pose, hands, and facial landmark tracking</li>
                    <li>Exports frame-by-frame landmark coordinates for 3D rendering</li>
                    <li>Integration capability with Blender for animation and rigging workflows</li>
                    <li>Lightweight and efficient pipeline using open-source libraries</li>
                </ul>
                <a href="https://github.com/Chilliflex/Pose_detection" class="project-link" target="_blank">
                    <i class="fab fa-github"></i> View on GitHub
                </a>
            </div>
        </div>
        </section>

                


        <section class="section">
            <h2><i class="fas fa-chart-line"></i> GitHub Statistics</h2>
            <div class="stats-grid">
                <div class="stat-card"><div class="stat-number">18+</div><div class="stat-label">Active Projects</div></div>
                <div class="stat-card"><div class="stat-number">145+</div><div class="stat-label">Contributions (Last Year)</div></div>
                <div class="stat-card"><div class="stat-number">5+</div><div class="stat-label">Programming Languages</div></div>
                <div class="stat-card"><div class="stat-number">10+</div><div class="stat-label">ML/AI Technologies</div></div>
            </div>
        </section>

        <section class="section cta-section">
            <h2 class="cta-title">Let's Collaborate!</h2>
            <p class="cta-text">I'm always interested in collaborating on exciting AI/ML projects, contributing to open-source initiatives, and exploring new opportunities in data science and artificial intelligence.</p>
            <a href="mailto:pandeyshivanshu1029@gmail.com" class="btn-primary"><i class="fas fa-envelope"></i> Get In Touch</a>
        </section>
    </div>

    <footer>
        <p>&copy; 2025 Shivanshu Pandey. Built with passion for AI and Machine Learning.</p>
    </footer>

    <a href="#home" class="scroll-to-top" id="scrollToTop"><i class="fas fa-arrow-up"></i></a>
    <script>
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
            });
        });
        window.addEventListener('scroll', function() {
            const scrollToTop = document.getElementById('scrollToTop');
            if (window.pageYOffset > 300) { scrollToTop.classList.add('visible'); } else { scrollToTop.classList.remove('visible'); }
        });
        const observerOptions = { threshold: 0.1, rootMargin: '0px 0px -50px 0px' };
        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);
        document.querySelectorAll('.section, .project-card').forEach(section => {
            section.style.opacity = '0';
            section.style.transform = 'translateY(20px)';
            section.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(section);
        });
    </script>
</body>
</html>