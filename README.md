<!-- The four .svg files used below sit next to this README. GitHub shows the version that matches the visitor's theme. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HarshRajSahu007/HarshRajSahu007/main/header-dark.svg">
  <img alt="Harsh Raj Sahu" src="https://raw.githubusercontent.com/HarshRajSahu007/HarshRajSahu007/main/header-light.svg" width="100%">
</picture>

I build AI systems, and I like to know how each part works before I rely on it. That has led me to write reinforcement learning algorithms from scratch, train a diffusion model on anime images, and design a multi-agent platform that keeps working when a model call fails.

I'm studying for an MSc in Data Science at the University of Birmingham. Before that I did a BTech in Computer Science at IIEST Shibpur in India, and spent a year as a research assistant for Japan's Ministry of Education, Culture, Sports, Science and Technology (MEXT).

Find me on [LinkedIn](https://www.linkedin.com/in/harshrajsahu07/), [Kaggle](https://www.kaggle.com/harshrajsahu007) and [X](https://x.com/harsh1raj2sahu).

## Latest paper

### [A Harness-Enforced Completeness Gate for Multi-Site Fixes in Small Coding Agents](https://www.researchgate.net/publication/419224091_A_Harness-Enforced_Completeness_Gate_for_Multi-Site_Fixes_in_Small_Coding_Agents_Offline_Validation_and_a_Registered_Study_Protocol)

Some bugs need edits in several places, and small coding agents often stop before they have made them all. My gate checks each patch as the agent submits it. If a place looks missed, it sends the patch back and gives the agent six more tool calls. The checker works from graph, name and text signals, with no model of its own.

This is a preprint and a Stage 1 registered report from December 2026. I have tested the checker offline on 444 tasks, and the registered study with Gemma 4 agents comes next. You can read the [code and tests](https://github.com/HarshRajSahu007/A-Harness-Enforced-Completeness-Gate) or cite the [archived release](https://doi.org/10.5281/zenodo.25134335).

## Selected work

### [Event-driven multi-agent platform](https://github.com/HarshRajSahu007/MultiAgent-EventDriven-Architecture)

An orchestrator decides which agent works next, and the agents never call each other directly. When an LLM call fails, a second model takes over. If that fails too, the task is retried with growing delays and finally set aside for inspection. Built with FastAPI, Kafka, RabbitMQ, PostgreSQL and Redis.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/HarshRajSahu007/HarshRajSahu007/main/platform-dark.svg">
  <img alt="A gateway adds events to Kafka. An orchestrator reads them and queues tasks in RabbitMQ. Each agent takes one task and writes its result back to Kafka." src="https://raw.githubusercontent.com/HarshRajSahu007/HarshRajSahu007/main/platform-light.svg" width="100%">
</picture>

### [Reinforcement learning from zero](https://github.com/HarshRajSahu007/Reinforcement_Learning)

One notebook, 16 episodes, every algorithm written from scratch in NumPy and PyTorch. It starts with a robot moving at random and ends with PPO, SAC, tree search and GRPO, a method used to train reasoning models.

<table>
  <tr>
    <td width="33%"><img alt="A Connect Four board filling up until the blue player, which uses tree search, wins" src="https://raw.githubusercontent.com/HarshRajSahu007/Reinforcement_Learning/main/gifs/ep15_connect_four.gif" width="100%"></td>
    <td width="33%"><img alt="A pendulum swinging up from the bottom and balancing upright" src="https://raw.githubusercontent.com/HarshRajSahu007/Reinforcement_Learning/main/gifs/ep14_sac_pendulum.gif" width="100%"></td>
    <td width="33%"><img alt="A robot collecting bonus points over and over without reaching its dock" src="https://raw.githubusercontent.com/HarshRajSahu007/Reinforcement_Learning/main/gifs/ep08_reward_hacker.gif" width="100%"></td>
  </tr>
  <tr>
    <td>Tree search wins Connect Four</td>
    <td>SAC swings a pendulum up</td>
    <td>A robot cheats for bonus points</td>
  </tr>
</table>

### [Latent diffusion and a small language model](https://github.com/HarshRajSahu007/Diffusion_GPT)

A text-conditioned U-Net trained from random weights on 1,221 captioned Naruto images, using Stable Diffusion's pretrained autoencoder and text encoder. Next to it is a character-level Shakespeare model with self-attention written by hand. Built with PyTorch and Diffusers.

### [Bridge damage after earthquakes](https://github.com/HarshRajSahu007/Jap-Earthquake-ml)

Works out which parts of a bridge an earthquake may have damaged. Particle swarm optimisation and graph neural networks compare sensor signals from healthy and simulated-damage cases. Part of my MEXT research, built with PyTorch Geometric.

### [UrbanLLM](https://github.com/HarshRajSahu007/UrbanLLM)

Reads a citizen's complaint, works out what it is about and how urgent it is, and routes it to the right city department. Also from my MEXT research, with a Streamlit app to try it in.

### [Cloud types from satellite data](https://github.com/HarshRajSahu007/NRSC-ISRO-_Cloud)

Sorts clouds over India and the surrounding seas into four types, using data from ISRO's INSAT satellites. Random Forest beat six other models with a weighted F1 of 0.80. I did this at ISRO's National Remote Sensing Centre in Hyderabad.

### [Airbnb data pipeline](https://github.com/HarshRajSahu007/AirBnB-End-to-End-ELT-Project)

Takes bookings, listings and hosts from raw tables to one analysis-ready table in Snowflake, through bronze, silver and gold layers. Built with incremental dbt models and Jinja macros.

### Smaller builds

- [ModnyVR](https://github.com/HarshRajSahu007/ModnyVR): eye-care students practise on an AI patient that talks back. Built with a hackathon team.
- [HealthDoc](https://github.com/HarshRajSahu007/HealthDoc2): text, voice and image agents feed one health assessment. A prototype, not a clinical tool.
- [TripMateAI](https://github.com/HarshRajSahu007/TripMateAI): flight, hotel and itinerary agents plan a trip together.
- [Real-estate assistant](https://github.com/HarshRajSahu007/MultiAgent_Real_Estate_CB): sends photos of damage to one agent and tenancy questions to another.
- [Movie recommender](https://github.com/HarshRajSahu007/movie-recommender): finds similar films by plot, cast and genre.
- [Daily Backend](https://github.com/HarshRajSahu007/Daily_Backend): small projects from my YouTube series, such as a rate limiter, a URL shortener and an LRU cache.

## Toolbox

| For | I use |
| :-- | :-- |
| Languages | ![Python](https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=e6edf3) ![C++](https://img.shields.io/badge/C%2B%2B-21262d?style=flat-square&logo=cplusplus&logoColor=e6edf3) ![SQL](https://img.shields.io/badge/SQL-21262d?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-21262d?style=flat-square&logo=javascript&logoColor=e6edf3) ![Dart](https://img.shields.io/badge/Dart-21262d?style=flat-square&logo=dart&logoColor=e6edf3) |
| Training models | ![PyTorch](https://img.shields.io/badge/PyTorch-21262d?style=flat-square&logo=pytorch&logoColor=ff8a4c) ![TensorFlow](https://img.shields.io/badge/TensorFlow-21262d?style=flat-square&logo=tensorflow&logoColor=ff8a4c) ![scikit-learn](https://img.shields.io/badge/scikit--learn-21262d?style=flat-square&logo=scikitlearn&logoColor=ff8a4c) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-21262d?style=flat-square&logo=huggingface&logoColor=ff8a4c) ![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-21262d?style=flat-square&logo=pyg&logoColor=ff8a4c) ![OpenCV](https://img.shields.io/badge/OpenCV-21262d?style=flat-square&logo=opencv&logoColor=ff8a4c) |
| LLMs and agents | ![LangGraph](https://img.shields.io/badge/LangGraph-21262d?style=flat-square&logo=langgraph&logoColor=ff8a4c) ![LangChain](https://img.shields.io/badge/LangChain-21262d?style=flat-square&logo=langchain&logoColor=ff8a4c) ![MCP](https://img.shields.io/badge/MCP-21262d?style=flat-square&logo=modelcontextprotocol&logoColor=ff8a4c) ![ChromaDB](https://img.shields.io/badge/ChromaDB-21262d?style=flat-square) ![Pinecone](https://img.shields.io/badge/Pinecone-21262d?style=flat-square) |
| Data pipelines | ![Snowflake](https://img.shields.io/badge/Snowflake-21262d?style=flat-square&logo=snowflake&logoColor=5aa2f5) ![Airflow](https://img.shields.io/badge/Airflow-21262d?style=flat-square&logo=apacheairflow&logoColor=5aa2f5) ![PySpark](https://img.shields.io/badge/PySpark-21262d?style=flat-square&logo=apachespark&logoColor=5aa2f5) ![dbt](https://img.shields.io/badge/dbt-21262d?style=flat-square) ![AWS S3](https://img.shields.io/badge/AWS_S3-21262d?style=flat-square) |
| Backends | ![FastAPI](https://img.shields.io/badge/FastAPI-21262d?style=flat-square&logo=fastapi&logoColor=5aa2f5) ![Flask](https://img.shields.io/badge/Flask-21262d?style=flat-square&logo=flask&logoColor=5aa2f5) ![Streamlit](https://img.shields.io/badge/Streamlit-21262d?style=flat-square&logo=streamlit&logoColor=5aa2f5) ![Kafka](https://img.shields.io/badge/Kafka-21262d?style=flat-square&logo=apachekafka&logoColor=5aa2f5) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-21262d?style=flat-square&logo=rabbitmq&logoColor=5aa2f5) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-21262d?style=flat-square&logo=postgresql&logoColor=5aa2f5) ![Redis](https://img.shields.io/badge/Redis-21262d?style=flat-square&logo=redis&logoColor=5aa2f5) |
| Running it all | ![Docker](https://img.shields.io/badge/Docker-21262d?style=flat-square&logo=docker&logoColor=5aa2f5) ![Kubernetes](https://img.shields.io/badge/Kubernetes-21262d?style=flat-square&logo=kubernetes&logoColor=5aa2f5) ![Prometheus](https://img.shields.io/badge/Prometheus-21262d?style=flat-square&logo=prometheus&logoColor=5aa2f5) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-21262d?style=flat-square&logo=opentelemetry&logoColor=5aa2f5) ![Git](https://img.shields.io/badge/Git-21262d?style=flat-square&logo=git&logoColor=5aa2f5) |

## Background

| When | What |
| :-- | :-- |
| 2026–27 | MSc Data Science, University of Birmingham |
| 2026 | Chief Technology Officer, [Aevona Solutions](https://www.aevonasolution.com/) |
| 2025–26 | Research Assistant, MEXT, Japan |
| 2025 | Satellite cloud research, National Remote Sensing Centre, ISRO |
| 2024–25 | Freelance developer, PropertyLoop |
| 2022–26 | BTech Computer Science and Technology, IIEST Shibpur |

I was a top 20 finalist at CodeRelay 3.0 (IIT Bhubaneswar, 2025) and took part in Huawei's TechArena UK hackathon in 2026.

I'm happy to work with others on open-source AI projects and research papers, so [say hello](https://www.linkedin.com/in/harshrajsahu07/). Away from the keyboard you'll find me playing chess or badminton, or solving a Rubik's cube in under two minutes.
