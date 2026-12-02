<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1F33,100:1B4F72&height=180&section=header&text=Dhanush%20Mathivanan&fontSize=42&fontColor=ffffff&fontAlignY=36&desc=Data%20Science%20%C2%B7%20AI%2FML%20%C2%B7%20Big%20Data%20%C2%B7%20AWS%20Cloud%20%C2%B7%20Grounded%20LLMs&descSize=14&descAlignY=58" alt="Dhanush Mathivanan" />
</p>

<p align="center">
  <a href="https://dhanushgwu1995.github.io/dhanush-mathivanan-portfolio/">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=1B4F72&center=true&vCenter=true&width=760&lines=AWS+certified+cloud+and+AI/ML+engineer%2C+9.8%2B+years;Serverless+platforms%2C+PySpark%2C+and+AWS+EMR;Grounded+LLM+systems+that+cite+or+withhold." alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://dhanushgwu1995.github.io/dhanush-mathivanan-portfolio/"><img src="https://img.shields.io/badge/Portfolio-0B1F33?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/dhanush-mathivanan-a65202120/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://techwithdhanush.blogspot.com/"><img src="https://img.shields.io/badge/Tech%20blog-1B4F72?style=flat-square&logo=blogger&logoColor=white" alt="Tech blog" /></a>
  <a href="mailto:dhanush.mathivanan@gwu.edu"><img src="https://img.shields.io/badge/Email-2D6A5F?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Arlington%2C%20VA-4A5568?style=flat-square" alt="Arlington, VA" />
  <img src="https://img.shields.io/badge/AWS-SAA--C03-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Solutions Architect Associate" />
  <img src="https://img.shields.io/badge/AWS-DVA--C02-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Developer Associate" />
</p>

---

### Hi, I'm Dhanush

Data Science M.S. student at The George Washington University (coursework includes Big Data Analytics and Data Warehousing). AWS certified engineer with **9.8+ years** building distributed microservices, event-driven systems, and serverless data platforms for global enterprises, plus full-stack applications in Python, TypeScript, Node.js, JavaScript, SQL, and Angular. Big-data stack includes PySpark and AWS EMR.

---

### How a grounded answer is built

```mermaid
flowchart LR
    Q([Question]) --> H[Hybrid search<br/>BM25 + BGE]
    H --> D[Qwen2.5 draft]
    D --> E{DeBERTa<br/>entailment}
    E -- supported --> A([Cited answer])
    E -- unsupported --> W([Withhold])
```

---

### Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/DhanushGWU1995/torque-diagnostics">Torque Diagnostics</a></h4>
      Technician assistant for ABB drive manuals. Manual text lands in S3, then Polars and DuckDB prepare passages for hybrid BM25 + BGE retrieval, a Qwen2.5 draft, and a DeBERTa gate that cites indexed pages or withholds a procedure the manual does not support. Streamlit chat UI on EC2.
      <br/><br/>
      <img src="https://img.shields.io/badge/RAG-1B4F72?style=flat-square" /> <img src="https://img.shields.io/badge/Qwen2.5-0B1F33?style=flat-square" /> <img src="https://img.shields.io/badge/Polars-E5E5E5?style=flat-square&logo=polars&logoColor=black" /> <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" /> <img src="https://img.shields.io/badge/EC2-232F3E?style=flat-square&logo=amazonec2&logoColor=white" /> <img src="https://img.shields.io/badge/S3-569A31?style=flat-square&logo=amazons3&logoColor=white" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/DhanushGWU1995/FinalProject-Group1">US SMS spam guidance system</a></h4>
      ScamShield classifiers for SMS spam and consumer-fraud guidance awareness system. TF-IDF logistic regression, DistilBERT, hybrid BM25 + FAISS retrieval, LIME explanations, FastAPI, and Angular.
      <br/><br/>
      <img src="https://img.shields.io/badge/DistilBERT-FFD21E?style=flat-square&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/LIME-4A5568?style=flat-square" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/Qwen2.5-0B1F33?style=flat-square" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/RAG-1B4F72?style=flat-square" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://course-creator-626594108279.us-central1.run.app/">AI Course Creator</a></h4>
      Multi-agent system on Google Cloud Run. Researcher, fact-checker, and writer agents turn a topic into a course.
      <br/><br/>
      <img src="https://img.shields.io/badge/Multi--agent-2D6A5F?style=flat-square" /> <img src="https://img.shields.io/badge/Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/DhanushGWU1995/6202-machine-learning-project">ECRIS</a></h4>
      Complaint intelligence on U.S. consumer-finance data. An LSTM scores customer tone and urgency so complaints can be prioritized. <a href="https://huggingface.co/spaces/DhanushGWU1995/ECRIS">Live Space</a>
      <br/><br/>
      <img src="https://img.shields.io/badge/LSTM-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
    </td>
  </tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

- **[PartSelect assistant](https://github.com/DhanushGWU1995/sample-chat-bot)**: appliance-parts chat with a swappable DeepSeek or OpenAI backend.
- **[Health status predictor](https://github.com/DhanushGWU1995/6103-data-mining-project)**: CatBoost model on CDC BRFSS responses, with an Angular and Flask app.
- **[Heart disease predictor](https://github.com/DhanushGWU1995/6101-mid-term-project)**: CDC survey model. [Scoring app](https://dhanushgwu1995.github.io/6101-mid-term-project/predict)
- **[US unemployment vs job postings](https://github.com/DhanushGWU1995/6401-data-visualization-project)**: Tableau dashboard comparing U.S. unemployment with job postings across five economic sectors.
- **[Role Matrix](https://github.com/DhanushGWU1995/role-matrix)**: resume screening that scores skills and projects, not keywords.

</details>

---

### Experience

<details open>
<summary><b>Technical AWS Support Assistant</b> · The George Washington University (DC, US) · <i>Aug 2026 – Present</i></summary>
<br/>

- Built an AWS Connect, Lex, and Lambda contact center with intent-based self-service, cutting estimated tier-1 manual escalations by 42%.
- Built an EventBridge, S3, Bedrock, and Amazon Q pipeline that publishes knowledge updates every 15 minutes.
- Own reliability for 10,000+ users and 5,000+ network endpoints, with incident logs in Splunk Cloud.

</details>

<details>
<summary><b>Data Science Intern</b> · Probability Solutions LLC (VA, US) · <i>Jun 2026 – Aug 2026</i></summary>
<br/>

- Studied binary search tree algorithms and how they apply to modern database engines.
- Built prototypes and measured tree-based algorithms on large inputs.
- Compared search, insert, delete, and update cost across search-tree implementations.

</details>

<details>
<summary><b>Technical Project Specialist / Lead Engineer</b> · Bosch · Client MHP Porsche (Audi AG, Germany) · <i>Mar 2024 – Aug 2025</i></summary>
<br/>

- Shipped the Porsche workforce-planning platform on AWS serverless: CDKTF, Lambda, API Gateway, DynamoDB, and Cognito.
- Built event-driven HR ingestion with JSON schema validation, S3-triggered Lambda, and API Gateway.
- Synchronized legacy enterprise systems through SNS, SQS, and Lambda.

</details>

<details>
<summary><b>Custom Software Engineering Team Lead</b> · Accenture · Client Educational Testing Service (NJ, US) · <i>Sep 2021 – Mar 2024</i></summary>
<br/>

- Cut ETS exam-result processing time by 50% with Lambda, DynamoDB, SNS/SQS, and CloudFormation.
- Validated candidate score events with AJV and processed them through SQS-triggered Lambda workflows.
- Automated DynamoDB maintenance in Node.js and Python and shipped reusable TypeScript service components.

</details>

<details>
<summary><b>Lead Engineer, Full Stack Cloud Engineering</b> · HCL · Client Roche (Switzerland) · <i>Nov 2020 – Sep 2021</i></summary>
<br/>

- Cut Roche diagnostic reporting time by 40% with Node.js, Express, Angular, and MySQL.
- Automated PDF and Excel report generation and reduced manual reporting across laboratory workflows.
- Secured clinical integrations with OAuth and JWT APIs and AWS S3 storage.

</details>

<details>
<summary><b>Software Engineer, Full Stack</b> · Object Frontier Software · Client IFF (NY, US) · <i>Aug 2018 – Nov 2020</i></summary>
<br/>

- Built an offline-first Electron desktop app with an embedded Node.js server and SQLite/MySQL sync for manufacturing and supply-chain work.
- Implemented Angular NgRx state management, including undo and redo across enterprise transactions.
- Connected Node.js microservices to MySQL with Sequelize and added structured logging with Winston.

</details>

<details>
<summary><b>Software Engineer, Full Stack</b> · V2Soft · Client Fiat Chrysler Automotives (MI, US) · <i>Oct 2016 – Aug 2018</i></summary>
<br/>

- Built automotive HMI dashboards with Angular, HTML5, and Bootstrap for infotainment and diagnostics.
- Processed vehicle telemetry with MongoDB batch jobs and Node.js APIs.
- Connected dashboard modules to Node.js services with Socket.IO for live operational data.

</details>

---

### Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=python,ts,js,linux,tensorflow,sklearn,pandas,spark,docker,aws,githubactions,nodejs,angular,fastapi,redis,mysql,mongodb&perline=8" alt="Core stack" />
</p>

| | |
| --- | --- |
| **LLMs and NLP** | Retrieval-augmented generation · Amazon Bedrock · Amazon Q · Amazon Lex · Qwen2.5 · BGE embeddings · BM25 · DeBERTa · Hugging Face · DistilBERT · LSTM |
| **Machine learning** | TensorFlow · scikit-learn · Pandas · Matplotlib · Seaborn |
| **Big data** | PySpark · AWS EMR · Kafka · Polars · DuckDB · Tableau · data warehousing |
| **Cloud** | EC2 · CDKTF · Lambda · AWS Connect · AWS Lex · EventBridge · CDK · S3 · API Gateway · IAM · CloudFormation · Cognito · SQS/SNS · AWS EMR · Cloud Watch · Splunk · Docker · Terraform · Jenkins · GitHub Actions |
| **Application stack** | Python · TypeScript · JavaScript · SQL · R · Node.js · Express · Angular · FastAPI · Streamlit · Redis |
| **Data stores** | DynamoDB · MySQL · MongoDB · SQLite · DuckDB |

---

### Recognition and education

- **M.S. Data Science**, The George Washington University · Aug 2025 – May 2027. Coursework: Big Data Analytics, Cloud Computing, Machine Learning, Deep Learning, NLP, Data Warehousing.
- **B.E. Computer Science**, Anna University BIT Campus · Aug 2012 – April 2016. Coursework: Data Structures, Computer Programming, Software Engineering, Web Application Development, Algorithm Design.
- Phi Delta Gamma Fellowship, George Washington University (2026)
- Global Leaders Fellowship, George Washington University (2025)
- Introduction to R, DataCamp (2025)
- AWS Certified Solutions Architect – Associate, SAA-C03 (2024)
- AWS Certified Developer – Associate, DVA-C02 (2023)
- Client Value Creation Award and Best People Award, Accenture (2022)

---

### GitHub stats

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=DhanushGWU1995&show_icons=true&theme=default" alt="Dhanush's GitHub stats" height="165" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=DhanushGWU1995&layout=compact&theme=default" alt="Top Languages" height="165" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=DhanushGWU1995&theme=default" alt="GitHub Streak" height="165" />
</p>
