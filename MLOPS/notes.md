Step 1: Create virtual environment
python -m venv kiet-cse

Step 2: Activate virtual environment
kiet-cse\scripts\activate

Step 3: Create project strcutres
mkdir mlops-first-pipeline
cd malops-first-pipeline

Step 4: Install required packages
 pip install -r requirements.txt

 Step 5: Train and save model
 python train.py

Step 6: Create and start fast api
uvicorn main:app --reload

-----------------------------------
Phase -2: Dockerize ML Application
-----------------------------------
Traditional ML flow:
Dataset->Train->Model Evalutation-> Prediction

Production Ready ML Application
Saved Model -> Python App -> REST API -> Automated Test -> Docker Container -> CI/CD
Can be tested, deployed, accessed by clients and maintained consistently

why do we need docker??
- Imagine right now ML application is working on your mackbook, but fails on another engineer laptop that run it on a linux/windows server

Possiible reasons of failure
-Diffrent Python Versions
-Diffrent versions of scikit learn/fast api/any other packages
-Missing packages of python
-Diffrent Os dependencies

Docker helps packages your application code,runtime,dependencies, and startup instructions into a standardized image

4 major requirements
-Docker file -> Instrutctions for packaaging the ML applications
-Image -> Packaged reusable application artifacts
-Container -> Running instaces of that images
-Port Mapping -> Makes the api inside the container accessible from your system

Commands for docker
1. docker ps = print all running commands
2. docker ps -a = print all active/non-acctive containers
3. docker build -t cse-mlops .
= build docker image
-t = tag = name of the image
4. docker images = List locally avaialable docker images
5. Start the container:
    docker run -d --name iris-ml-api -p 8000:8000 cse-mlops


------------------------------------------------------------------
Phase -3 : Automated Testing and CI/CD pipeline and Github actions
------------------------------------------------------------------

what's our Goal?
Developer pushes cpde to github
Github actions start the workflow
Triggered by a push or pull request

Run tests:
Validate model API behavior
Build image
Verify Docker Packaging

What is CI/CD?
    - CI - Continuous Integration: Automatically validates code changes through tests and build checks
    - CD - Continuous Delivery: Keeps changes ready for release, with production release potentially requiring approval
    - CD - Continuous Deployement: AUtomatically release changes to production when all required checks pass

Automated Testing
    -Automated testing catches issues before a changes move to production
    -pytest + fastapi test client + github actions

Update the project structure
 -mlops-first-pipeline
 ------tests
 -----------test_api.py
 ------.github
 -----------workflows
 ----------------ci.yml

Now install 2 new pacakges:
-httpx: fast api test client uses HTTPx tosimulate http request to your application
-pytest: it discovers and run automated tests, report failures, and returns non zero exit status when test fails

pip install httpx pytest

Run test Locally:
    python -m pytest -v


Now Create a github action workflow

   push the project to the Github
   Commands:- 
   git init
   git add .
   git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/Xxierrr/mlops-first-pipeline.git
   git push -u origin main

   Progress so far :
   Train model and create Fast API application - Done 
   Conatinerize the application with Docker - Done 
   Automated tests with Github CI - Done 
   Experiment tracking and model registery with MLFlow - Next Step 
   Container registery and cloud deployment
   Production monitoring and drift detection
   Automated traning and model prediction

=========================================================
PHASE 4: MLFlow - Experiment Tracking and Model Registery 
=========================================================
why do we need MLFlow?
- Imagine you train a model multiple times, changing the parameters or data version
- Without experiment tracking you might end up with files like model_v1.joblib, model_v2.joblib, model_final.joblib
- MLFlow helps us maintain that record

Training experiments
-Model paramenters, dataset details and evalutation result

MLFlow Tracking
-Records parameters, metrics, run information and model artifacts

MLFlow Model Registry
-Organize model versions, metadata and lifecycle management

Deployment pipeline
-Select , validate and deploy approved model version

4 major concepts:
-Experiment -> collection of related training runs
-Run -> one execution of training with specific parameters and results
-Artifacts -> saved file produced by a run, such as trained model or evaluation report
-Model Registry -> maanged catalog

Install mflow
-pip install mlflow

Evaluate and promote model versions
-We will add a validation gate that check model quality before allowing a model version to be considered for deployement 

Promote a validated model using champion alias
-OUr fastapi application loads a model from a local file
-this works for demo purpose but becomes harder to manage when you have a multiple model versions

-Instead of hardcoding a file path or version, we can assign the alias champion to the model version we want out application to use


docker network connection
docker container

FastAPI -> Load iris-classification@champion
Prediction API

Make mlflow accessible to docker

Restart mlflow with IP - 0.0.0.0
mlflow server --backend-store-uri sqlite:///mlflow.db --host 0.0.0.0  --port 7001 --allowed-hosts "host.docker.internal,host.docker.internal:7001"

Build docker image again
docker build -t iris-ml-api:v2 .

Start the container and test api
docker run -d --name iris-ml-api-container -p 8000:8000 -e MLFLOW_TRACKING_URI=http://host.docker.internal:7001 iris-ml-api:v2

9ed2eec014957fc053a5270eb3efb3b134ffe61c9b213354fea7241d9d481232


mlflow server --host 0.0.0.0 --port 7001 --allowed-hosts "localhost,localhost:7001,127.0.0.1,127.0.0.1:7001,host.docker.internal,host.docker.internal:7001"

http://127.0.0.1:8000/
mlflow ui

Automatically build and publish Docker images using GHCR
GHCR - Github Container Registry

Github event:
Pull request to main - Test run + Image build
Push to main - Image publish + Test run + Image build


Apache Airflow
-workflow orchestration platform
-Helps you define a series of tasks, specify how they depend on each other and control when and how they execute

Lets take an example
-A company recives customers transaction data every day

Company needs to:
-download the transaction data from a source
-validate the incoming records
-clean and transform the data
-load and preprocess data into a database
-genrate a report after processing finishes

Suppose we have a Python script that perform all these steps
-But what if scripts fails halfway ?
-How do you schedule it to run every day ?
-How do you retry a failed task without repeating all the previous steps ?
-How do you monitor hunderes of workflows?

Solution is Airflow

WIth Airflow we can:
-Define schedule centrally
-Define dependecies in a DAG
-Configure a task retries
-View task logs and execution status centrally
-Monitor workflows through the UI

Airflow Architectre
-DAG Files: Python workflow definitions
-DAG Processor: Parses DAG files and discovers workflows
-Scheduler: Determine which tasks are ready to run
-Executor and Task Workers: Execute task using configure execution environment
-External Systems: Python, jobs, datasets, Spark, AWS, APIs
-Metadata DB: Stores workflow definitions, metadata, task states, run info, scheduling info
-API Server and Web UI: Lets user view workflows, trigger runs, inspect task...

==================================
Airflow setup
==================================
1.
docker --version
docker compose version

2.
cd "D:\New folder\mlops-first-pipeline"

New-Item -ItemType Directory -Force airflow

cd airflow

3.
Invoke-WebRequest `
    -Uri "https://airflow.apache.org/docs/apache-airflow/3.4.0/docker-compose.yaml" `
    -OutFile "docker-compose.yaml"

4.
New-Item -ItemType Directory -Force dags, logs, plugins, config

5.
Set-Content -Path ".env" -Value "AIRFLOW_UID=50000"

6.
docker compose up airflow-init

7.
docker compose up -d

8.
docker compose ps

---------------------------------------------
from datetime import datetime, timezone

from airflow.sdk import dag, task


@dag(
    dag_id="hello_airflow",
    schedule=None,  # Trigger manually for now
    start_date=datetime(2026, 1, 1, tzinfo=timezone.utc),
    catchup=False,
    tags=["learning"],
)
def hello_airflow():

    @task
    def say_hello():
        print("Hello from Apache Airflow!")

    say_hello()


hello_airflow()



export AIRFLOW__CORE__DAGS_FOLDER="$PWD/dags"

airflow standalone


===================================================
LLMOPS
===================================================
-engineering duscipline of building, deploying,monitoring,evalutation and continuously improving applications powered by LLMs.

MLOps- focuses on managing machine learning lifecycle,
LLMOps- extends that lifecycle to application involving LLMs, prompts, RAG, agents, embeddings, model APIs

Expectation from LLMops:
- Build production-ready LLM applications using APIs, open soruce models, RAG
- Version and manage prompts, dataset, models,
- Evaluate LLM outputs for correctness, relebance, hallucination and safetu
- Deploy LLM applications isof Docker, AWS, Kubernets
- Monitor latency, token usage, costs, error and user feedback
- Secutity controls, guardrails, data privacy protection 
- Automate evaluation, deployment and model or prompt through CI/CD
- Build and Operate LLM Powered agents and muti step workflows

-------------------------------
LLMOPS PRODUCTION ARCHITECTURE
-------------------------------

Frontend/CLient(React,Nextjs) -> Application API(FastAPI, Auth, Rate Limits) -> LLM WorkFLow (RAG, Prompts,Agents) -> Data Layer(Documents, Vector DB, Cache) ->Model Layer(Gemini API, Amazon Bedrock, Open-source models)

LLMOps lifecycle and architecture

1. Build - Data, prompts, Models, rag , agents
2. Test and evaluate - Datasets, Quality metrics, Safety, Regression test
3. Deploy - CI/CD, Docker, Cloud, Kubernetes, API gateway
4. Monitor and Improve- Traces, Quality, Latency, costs
5. Continuous Improvement- Fix Failures, Re-evaluate, Imporve prompts

Tools to work:
1. Python, FastAPI, Pydantic, Gemini API, LangChain, LangGraph
2. Evaluation and Testing: DeepEvals, Ragas, promptfoo, pytest
3. Tracing and Observability: Langfuse, Langsmith, MLFlow, Prometheus, Grafana
4. Data and RAG: PostgreSQL, pgvector, Qdrant, Redis, S3
5. Deployment: Docker, GitHub Actions, AWS, ECR, ECS, EC2, Terraform
6. Security and Governance: AWS IAM, PII, Guardrails

Projects:
Beginner:
Production ready LLM API:
-Build a FastAPI application that uses LLM to summarise docs, classify request and generate structured responses
SKills: Pydantic, API validation, retries, rate limiting, token usuage logging, Docker

Intermediate:
Enterprise RAG knowledge assistant
- Creata a chatbot that answers a question from company docs with citations and source refrences
Skills: ingestion pipeline, chunking , embeddings, vector db , retirueval evaluation, access control

LLM evaluation and Observabilty Platfrom
-Build evaluation pipline that compares model and prompt version , track failures and produce quality and cost reports
SKIll: langfuse, ragas, mlflow, ragas, evaluation dataset, trackers, token counting

Advanced:
Agentic Customer Support Copilot:
-Build an agent that seraches a knowdlege base, check order info, prepares a response and escalte complecx cases for human approval
Skills:langraph toolcalling state management, retires, human-in-loop, agent tracing and tool failure recovery

Prodcution:
LLMOps Pltform on AWS
-Deplot an LLM application with automated evaluation , staged relases, monitoring, Security controls and roolback
SKills: AWS ECS, EKS, ECR,S3, CI/CD, terraform, promethues, grafana

=============================================

AI SUpport Copilot
-User asks a question about a product or services and the application retireves relevant information from a knowledge base and genrates an answer with citations
-We will integrate LLMops capablites: evaluation, tracing, prompt versioning, cost tracing, testing and deployment

Tech Stack:
Programming- Python
UI- Streamlit
LLM- Gemini API
RAG Gramework- LangChain
Vector Database- FAISS
Evaluation- Ragas + Pytest
Observability- Docker
Version Control- Github

1.Basic Setup - Done
2.Gemini API Integration
3.Show output on streamlit UI
4.Create a small knowledge base with product and return policy docs
5.Load the documetns and split them into chunks
6.Generate embeddings and create a FAISS vector index.
7.Retrive relavant documents for each customer question
8.Pass the retrived context to gemini and genrate answer with citations

How do we ensure the model answer based on reliable information rather than its general knowledge ?

Build the knowledge base:
1.Document ingestion
2.Text chunking
3.Embeddings
4.Vector similarity search

FAISS- Facebook AI Similarity search
- Build by meta for fast similarity seach and clustering of dense vectors

How it works?
- Vector Indexing- FAISS organizes high- dimensional eembeddings into specialized index strucutre.


commands
To run streamlit app
- python -m streamlit run app.py
To perform testing from pytest
- python -m pytest -v
Generate an XML test report:
-python -m pytest --junitxml=pytest-results.xml
Run RAGAS evaluation
- python -m evaluation.run_ragas