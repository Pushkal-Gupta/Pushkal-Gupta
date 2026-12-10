# Pushkal Gupta

**Edge AI & on-device intelligence** &nbsp;·&nbsp; **Firmware × ML** &nbsp;·&nbsp; **Inference-server internals** &nbsp;·&nbsp; **Agentic systems & Observability** &nbsp;·&nbsp; **Differential & mutation testing**

> I build things from scratch to understand them - autograd from the chain rule up, vision operator by operator,
> ML that runs on real silicon. Write the naive version, prove it with tests, _then_ reach for the library.

[![pgremlin](https://img.shields.io/badge/pgremlin-2E7D3A?style=for-the-badge&logoColor=white)](https://pgremlin.com/) [![PGHub](https://img.shields.io/badge/PGHub-0F9B8E?style=for-the-badge&logoColor=white)](https://thepghub.com/) [![Portfolio](https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logoColor=white)](https://portfolio.pushkalgupta.com/) [![Blog](https://img.shields.io/badge/Blog-EA580C?style=for-the-badge&logoColor=white)](https://blog.pushkalgupta.com/) [![Website](https://img.shields.io/badge/Website-1F6FEB?style=for-the-badge&logoColor=white)](https://www.pushkalgupta.com/)

[![Profile views](https://komarev.com/ghpvc/?username=Pushkal-Gupta&label=Profile%20views&color=1F6FEB&style=flat-square)](https://github.com/Pushkal-Gupta)

## Experience

**Optum (UnitedHealth Group)** - Technology Development Program Intern

- Built an agentic pipeline that patches security vulnerabilities and CI failures unattended, then proves each fix against a baseline in a sandbox before it is allowed to merge - orchestrated on Azure Durable Functions, Service Bus, and Cosmos DB.
- Delivered end-to-end observability for a .NET platform - distributed tracing, KQL workbooks provisioned in Terraform, and a React dashboard for API health, errors, and dependency flow.

**Ultrahuman** - Firmware & AI/ML Developer

- Step-counting on raw accelerometer data (~95%) and a TFLite walk vs. non-walk classifier to kill false positives.
- Integrated into Zephyr RTOS firmware and shipped to production wearables over OTA.

## Open Source

Patches for tools I use myself, reviewed by the people who maintain them.

- **[vLLM](https://github.com/vllm-project/vllm/pulls?q=is%3Apr+author%3APushkal-Gupta+is%3Amerged)** - inference server for open models. Work in the Rust frontend, bringing it back in line with the Python path: batched completion prompts capped the way Python caps them, dotted Kimi K2 tool names kept whole, `max_output_tokens` above `max_model_len` rejected. **In vLLM v0.35.0.**
- **[Apache Airflow](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3APushkal-Gupta+is%3Amerged)** - the scheduler a lot of data teams run on. Tightened validation on the REST API, fixed an API reference that listed endpoints which no longer exist, and cleaned up the UI: dead sort options, labels showing raw translation keys, icon-only buttons with nothing for a screen reader to read out. **In Airflow 3.4.0 and the FAB provider releases.**
- **[n8n](https://github.com/n8n-io/n8n/pulls?q=is%3Apr+author%3APushkal-Gupta+is%3Amerged)** - workflow automation. Took the editor from partly translated to translated: placeholders, toasts, tooltips, table headers, the source control modals, the AI builder, the Assistant. Also fixed a PagerDuty paging bug that kept returning the same records and left the rest unreachable. **Shipped from 2.37 through 3.0 and into 3.3.**
- **[lichess](https://github.com/lichess-org/lila/pulls?q=is%3Apr+author%3APushkal-Gupta+is%3Amerged)** - free online chess. Fixed Chess960 castling and Atomic promotion edge cases, and sorted out the board editor, keyboard entry, and coordinate settings. **Live on lichess.org.**

## Projects

- **[pgremlin](https://pgremlin.com/)** *(v0.9.0)* - give it a GitHub issue and it hands back a tested draft PR in your own fork. It reproduces the bug as a test that fails on today's code, writes the fix in a sandboxed worktree, then checks the new test passes and the project's own tests and linters still do. A second agent reviews the diff blind, without ever seeing the author's reasoning. Only a patch that clears every gate becomes a draft, and it never merges or opens anything upstream; you raise it yourself. Model routing and spend caps per stage in `goblin.toml`, Seatbelt and bubblewrap sandboxes, and PGdaedalus to watch a run as a graph. Its first merged commits are lichess-org/lila [#22697](https://github.com/lichess-org/lila/pull/22697) and [#22698](https://github.com/lichess-org/lila/pull/22698). On a replay of 17 langflow bugs, 16 cleared every gate at $0.91 of agent cost each; the maintainers' own hidden test passed on 7 of those 16. Source-available under FSL-1.1-ALv2.
- **[PGchangeling](https://changeling.pgremlin.com/)** - proves a port behaves like the original instead of trusting that it does. It records real calls to a Python library, replays each one against the port, compares value, type and error name, then mutates the port's code to find what the recordings never exercise. Five ports so far: semver in TypeScript, humanize and pytimeparse in Go, inflection and packaging's version handling in Rust. 214,081 recorded calls, all matching, including 80,094 held back and never used to fix a port. Mutation scores run 75.5% to 87.4%. Published on npm, crates.io, pkg.go.dev and PyPI; the [checker](https://github.com/Pushkal-Gupta/pgchangeling) is Apache-2.0 and the recordings are public, so anyone can rerun the whole thing.
- **[PG.Hub](https://thepghub.com/)** - free DSA roadmap and practice site. The roadmap unlocks in order, from arrays and hashmaps through the linear structures to the pattern work (two pointers, binary search, sliding window), each topic gated on the ones before it and tracking what you have solved. Thousands of problems ship with their test cases and are graded by a real judge in Python, JavaScript, Java and C++. No paywall and no trial.
- **[PG Suite](https://pushkalgupta.com)** - the rest of it: PG.Chess, PG.Play, and the blog.
- **[micrograd](https://github.com/Pushkal-Gupta/micrograd)** - scalar autograd engine built from scratch; the chain rule walked backwards over a DAG.
- **[NumPy-only Neural Net](https://github.com/Pushkal-Gupta/Numpy-only-Neural-Net)** - nets in pure NumPy, hand-derived gradients, no framework; ends on ECG transfer learning.
- **[ImageLab](https://github.com/Pushkal-Gupta/Julia)** *(Julia)* - classical computer vision from scratch, operator by operator, each one tested against a reference.
- **[EnergyMem](https://github.com/Pushkal-Gupta/EnergyMem-An-Energy-Based-Associative-Memory-Architecture-for-Autonomous-Agents)** - how an agent should retrieve its own long-term memory: recall as convergence in an energy landscape instead of top-k embedding search. Dense retrieval turns out to be the degenerate case, and what actually earns its keep is a model of what follows what.
- **[Sensor Drift & Data Poisoning](https://github.com/Pushkal-Gupta/Sensor-Drift-and-Data-Poisoning-in-IoT-Sensor-Networks)** - fog layer telling benign drift from adversarial injection.
- **[IMU Assistance-Dog Alert](https://github.com/Pushkal-Gupta/IMU-Based-Assistance-Dog-Alert-Verification-and-Emergency-Escalation-System)** - collar that verifies a seizure-alert and escalates it.
- **[Fog-Based Vehicle Monitoring](https://github.com/Pushkal-Gupta/Fog-Based-Vehicle-Monitoring)** - edge-fog-cloud health; millisecond decisions stay local.
- **[Graph-Based Location Privacy](https://github.com/Pushkal-Gupta/Graph-based_Location-Privacy-IoT)** - five privacy algorithms on GeoLife GPS traces.
- **[Semiconductor Yield & Defect](https://github.com/Pushkal-Gupta/Semiconductor-Data-Analysis)** - SECOM failure prediction, WM-811K defect-map CNN.
- **[AI Web Scraper](https://github.com/Pushkal-Gupta/Web-Scraper-AI)** - prompt-driven extraction on a local Llama 3.1.

## Research

- **[Ageing or Attack: Cause-Aware Learning for Safe Self-Calibration Under Disguised Sensor Poisoning](https://doi.org/10.1016/j.array.2026.101613)** - first author, Elsevier *Array*, December 2026, article 101613, open access. Telling genuine sensor ageing apart from poisoning dressed up to look like drift, so a device recalibrates when it should and holds off when it should not. [Code and experiments](https://github.com/Pushkal-Gupta/Sensor-Drift-and-Data-Poisoning-in-IoT-Sensor-Networks).

## GitHub Activity

![GitHub Contribution Graph](https://gitlyy.vercel.app/api/contribution?username=Pushkal-Gupta&hide_border=true)

## Writing

First-principles essays on AI, intelligence, power, and work.

[![Medium](https://img.shields.io/badge/-Medium-000000?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@pushkalgupta) [![Substack](https://img.shields.io/badge/-Substack-FF6719?style=flat-square&logo=substack&logoColor=white)](https://substack.com/@pushkalgupta) [![Blog](https://img.shields.io/badge/-Blog-0E7490?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAzNiAzMiI%2BPGcgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjMuNCIgZmlsbD0ibm9uZSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMyA0IEwzIDI4IE0zIDQgTDEwLjUgNCBRMTUuNSA0IDE1LjUgMTAgUTE1LjUgMTYgMTAuNSAxNiBMMyAxNiIvPjxwYXRoIGQ9Ik0zMyA5LjUgUTMzIDQgMjcgNCBRMjAuNSA0IDIwLjUgMTEuNSBMMjAuNSAyMC41IFEyMC41IDI4IDI3IDI4IFEzMyAyOCAzMyAyMi41IEwzMyAxOC41IEwyNy41IDE4LjUiLz48L2c%2BPC9zdmc%2BCg%3D%3D)](https://blog.pushkalgupta.com/)

## Connect

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pushkal-gupta/) [![X](https://img.shields.io/badge/-X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/PushkalGupta_) [![Email](https://img.shields.io/badge/-pushkalgupta2005@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:pushkalgupta2005@gmail.com) [![LeetCode](https://img.shields.io/badge/-LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/Pushkal-Gupta/) [![Kaggle](https://img.shields.io/badge/-Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/pushkalg)

## Stack

[![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)](#) [![C](https://img.shields.io/badge/-C-00599C?style=flat-square&logo=c&logoColor=white)](#) [![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)](#) [![C#](https://img.shields.io/badge/-C%23-239120?style=flat-square&logo=csharp&logoColor=white)](#) [![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white)](#) [![Julia](https://img.shields.io/badge/-Julia-9558B2?style=flat-square&logo=julia&logoColor=white)](#) [![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white)](#) [![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#) [![R](https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white)](#) [![HTML5](https://img.shields.io/badge/-HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](#) [![CSS3](https://img.shields.io/badge/-CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](#) [![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](#) [![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](#)

[![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](#) [![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)](#) [![Keras](https://img.shields.io/badge/-Keras-D00000?style=flat-square&logo=keras&logoColor=white)](#) [![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](#) [![XGBoost](https://img.shields.io/badge/-XGBoost-337AB7?style=flat-square&logoColor=white)](#) [![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white)](#) [![SciPy](https://img.shields.io/badge/-SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](#) [![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)](#) [![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C?style=flat-square&logoColor=white)](#) [![Seaborn](https://img.shields.io/badge/-Seaborn-4C72B0?style=flat-square&logoColor=white)](#) [![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)](#) [![Ollama](https://img.shields.io/badge/-Ollama-000000?style=flat-square&logo=ollama&logoColor=white)](#) [![Selenium](https://img.shields.io/badge/-Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)](#) [![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](#)

[![Zephyr RTOS](https://img.shields.io/badge/-Zephyr_RTOS-7929D2?style=flat-square&logo=zephyrproject&logoColor=white)](#) [![FreeRTOS](https://img.shields.io/badge/-FreeRTOS-008000?style=flat-square&logo=freertos&logoColor=white)](#) [![Nordic nRF](https://img.shields.io/badge/-Nordic_nRF-00A9CE?style=flat-square&logoColor=white)](#) [![ESP32](https://img.shields.io/badge/-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)](#) [![TFLite Micro](https://img.shields.io/badge/-TFLite_Micro-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)](#) [![MQTT](https://img.shields.io/badge/-MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)](#) [![Memfault](https://img.shields.io/badge/-Memfault-5C45FF?style=flat-square&logoColor=white)](#)

[![.NET](https://img.shields.io/badge/-.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)](#) [![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](#) [![Flask](https://img.shields.io/badge/-Flask-000000?style=flat-square&logo=flask&logoColor=white)](#) [![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](#) [![React](https://img.shields.io/badge/-React-20232A?style=flat-square&logo=react&logoColor=61DAFB)](#) [![Vite](https://img.shields.io/badge/-Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](#) [![Three.js](https://img.shields.io/badge/-Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)](#) [![Supabase](https://img.shields.io/badge/-Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)](#) [![Azure](https://img.shields.io/badge/-Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](#) [![Durable Functions](https://img.shields.io/badge/-Durable_Functions-0062AD?style=flat-square&logo=azurefunctions&logoColor=white)](#) [![Service Bus](https://img.shields.io/badge/-Service_Bus-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](#) [![Cosmos DB](https://img.shields.io/badge/-Cosmos_DB-245BC1?style=flat-square&logo=microsoftazure&logoColor=white)](#) [![App Insights](https://img.shields.io/badge/-App_Insights-6E39A4?style=flat-square&logo=microsoftazure&logoColor=white)](#) [![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)](#) [![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)](#) [![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](#) [![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](#) [![Datadog](https://img.shields.io/badge/-Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white)](#)

[![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)](#) [![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](#) [![Anaconda](https://img.shields.io/badge/-Anaconda-44A833?style=flat-square&logo=anaconda&logoColor=white)](#) [![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)](#) [![Tableau](https://img.shields.io/badge/-Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)](#) [![VS Code](https://img.shields.io/badge/-VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)](#) [![Excel](https://img.shields.io/badge/-Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](#)

---

B.Tech CS (IoT) @ VIT Vellore · CGPA 9.93/10 · University Rank 1, all three years.

*Understanding systems from first principles. Building to understand.*

*Carpe Noctem.*
