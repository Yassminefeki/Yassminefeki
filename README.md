<!-- ═══════════════════════════════  BANNER  ═══════════════════════════════ -->
<p align="center">
  <img src="./assets/banner.png" width="100%" alt="Yassmine Feki — Data Engineering Student"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=600&size=22&pause=1100&color=C9D3B8&center=true&vCenter=true&width=720&lines=Cloud+%E2%9C%B3+DevOps+%E2%9C%B3+Distributed+Systems;I+turn+YAML+into+running+infrastructure;Terraform+%C2%B7+Pulumi+%C2%B7+Ansible+%C2%B7+Docker+%C2%B7+K8s;Kafka+pipelines+that+survive+failure;1st+place+%E2%80%94+CSTAM+FelCloud+Challenge;Open+to+Cloud+%2F+DevOps+internships" alt="typing"/>
</p>

<p align="center">
  <a href="https://github.com/Yassminefeki"><img src="https://img.shields.io/badge/Github-Yassminefeki-111111?style=for-the-badge&logo=github&logoColor=111111&labelColor=EEF0E6"/></a>
  <a href="https://www.linkedin.com/in/yassmine-feki-b719a8287"><img src="https://img.shields.io/badge/LinkedIn-yassmine--feki-111111?style=for-the-badge&logo=linkedin&logoColor=111111&labelColor=EEF0E6"/></a>
  <a href="https://www.behance.net/yesminefeki"><img src="https://img.shields.io/badge/Behance-yesminefeki-111111?style=for-the-badge&logo=behance&logoColor=111111&labelColor=EEF0E6"/></a>
  <a href="mailto:yesminefk@gmail.com"><img src="https://img.shields.io/badge/Gmail-yesminefk@gmail.com-111111?style=for-the-badge&logo=gmail&logoColor=111111&labelColor=EEF0E6"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F4F3EC,50:B9C6A4,100:F4F3EC&height=3" width="100%"/>

<!-- ═══════════════════════════════  ABOUT  ═══════════════════════════════ -->
<h2>✳︎ About me</h2>

<p align="center">
  <img src="./assets/about.svg" width="100%" alt="About me: I build the part of software nobody sees, the servers, networks and pipelines underneath. Principles: automate, fail gracefully, trust nothing. Journey: Data Engineering at FSS, Cloud/DevOps intern at KPIT, software engineering intern at NovaGate, software development intern at Djagora. Based in Sfax, Tunisia, looking for a Cloud/DevOps internship."/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Certified-5×_Oracle_Cloud-111111?style=for-the-badge&logo=oracle&logoColor=111111&labelColor=EEF0E6"/>
  <img src="https://img.shields.io/badge/✳_1st_place-CSTAM_FelCloud_·_Ecowave_2-111111?style=for-the-badge&labelColor=C9D3B8"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F4F3EC,50:B9C6A4,100:F4F3EC&height=3" width="100%"/>

<!-- ═══════════════════════════════  PROJECTS  ═══════════════════════════════ -->
<h2>✳︎ Featured work</h2>

### [FelCloud — Resilient IP Gateway](https://github.com/Yassminefeki/Resilient-IP-Gateway-and-Multi-Tenant-Routing)
<img src="https://img.shields.io/badge/✳_1st_place-CSTAM_FelCloud_challenge-111111?style=for-the-badge&labelColor=C9D3B8"/>

Two gateways sharing a **Keepalived virtual IP**, **HAProxy** host-based routing to isolated tenant sandboxes, three segregated networks. A **Go control plane** manages IPs (allocate → release → quarantine → reclaim), runs health checks and ships validated config generations with **automatic rollback**.

*Go ✳︎ Pulumi ✳︎ Ansible ✳︎ HAProxy ✳︎ Keepalived ✳︎ OpenStack*

### [ZeroTrust Cloud](https://github.com/Yassminefeki/zerotrust-cloud)
<img src="https://img.shields.io/badge/✳-a_zero--trust_cloud_on_one_laptop-111111?style=for-the-badge&labelColor=C9D3B8"/>

**6 KVM VMs** (gateway, frontend, 2 services, PostgreSQL, CA) generated from a **single policy.yaml**. Default-drop nftables, **SPIFFE identities**, mTLS on every hop, live certificate revocation, plus an attack catalogue and audit trail.

*KVM ✳︎ Terraform ✳︎ Ansible ✳︎ WireGuard ✳︎ nftables ✳︎ step-ca*

### [DataBot — Fault-Tolerant Voice Pipeline](https://github.com/Yassminefeki/event-driven-voice-pipeline)
<img src="https://img.shields.io/badge/✳-zero_lost_messages-111111?style=for-the-badge&labelColor=C9D3B8"/>

**3-broker Kafka KRaft** cluster with Kafka Connect (S3 + Elasticsearch sinks), retries, exponential backoff, manual offsets and **DLQ** handling. The message ID is both the Kafka key and the Elasticsearch document ID, giving per-message ordering and **idempotent upserts**. Deployed across VMs with Ansible and systemd.

*Kafka ✳︎ MinIO ✳︎ Elasticsearch ✳︎ Whisper ✳︎ Docker ✳︎ Ansible*

### [Sentinel — Polyglot NoSQL Observability](https://github.com/Yassminefeki/sentinel-observability)
<img src="https://img.shields.io/badge/✳-telemetry_in,_incidents_out-111111?style=for-the-badge&labelColor=C9D3B8"/>

**OpenTelemetry** traces streamed through Kafka into MongoDB, Redis, Neo4j and Elasticsearch, load-tested with **k6**. Z-score anomaly detection, AI-assisted incident reports, and a comparative study of NoSQL data models.

*OpenTelemetry ✳︎ Kafka ✳︎ MongoDB ✳︎ Redis ✳︎ Neo4j ✳︎ k6*

### [Brain Tumor MLOps](https://github.com/Yassminefeki/brain-tumor-mlops)
<img src="https://img.shields.io/badge/✳-from_notebook_to_deployed_API-111111?style=for-the-badge&labelColor=C9D3B8"/>

Multiclass MRI classification (meningioma, glioma, pituitary) built as a full **MLOps workflow**: patient-level splits to avoid data leakage, **MLflow** experiment tracking, explainability, and a **containerised FastAPI** service for inference.

*PyTorch ✳︎ MLflow ✳︎ FastAPI ✳︎ Docker*

### KPIT Command Center
<img src="https://img.shields.io/badge/✳-native_engine,_automated_pipeline-111111?style=for-the-badge&labelColor=C9D3B8"/>

Hybrid Android app with a **C++ engine over JNI** and a full **CI/CD pipeline**: build, tests, coverage, static analysis, security scanning and Docker packaging on every push.

*C++ ✳︎ Kotlin ✳︎ Gradle ✳︎ CMake ✳︎ GitHub Actions ✳︎ Clang-Tidy*

### Distributed Infrastructure Lab
<img src="https://img.shields.io/badge/✳-two_datacenters,_one_swarm-111111?style=for-the-badge&labelColor=C9D3B8"/>

Static IPs with netplan, **Tailscale** cross-site routing, dnsmasq DNS, a **Docker Swarm** stack (MySQL, phpMyAdmin, Apache) behind an **Nginx** reverse proxy.

*Docker Swarm ✳︎ Ansible ✳︎ Nginx ✳︎ Tailscale ✳︎ dnsmasq*

<details>
<summary><b>✳︎ More builds</b></summary>
<br/>

- **Bloom** · REST habit-tracking service with OpenAPI and pytest, containerised and deployed to **AKS**
- **NetGraph** · dependency mapping and impact analysis with idempotent ingestion (Neo4j, MongoDB, FastAPI, React)
- **WaterTN** · national water-management platform on Azure · ✳︎ **1st place, Ecowave 2 Hackathon**
- **Zituni Smart Irrigation** · LSTM forecasting switches saline/fresh water to protect the soil · ✳︎ **2nd place, IAS Challenge TSYP 11**
- **[Education DWH & ETL](https://github.com/Yassminefeki/Education_ETL_Pipeline)** · World Bank API, scraping and Kaggle into a star-schema warehouse
- **[MAAK](https://github.com/Yassminefeki/Maak-App)** · on-device AI accessibility platform: AR navigation, OCR form automation

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F4F3EC,50:B9C6A4,100:F4F3EC&height=3" width="100%"/>

<!-- ═══════════════════════════════  TOOLBOX  ═══════════════════════════════ -->
<h2>✳︎ Toolbox</h2>

<p align="center"><b>Infra · IaC · CI/CD</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,bash,docker,kubernetes,terraform,ansible,githubactions,nginx,azure,git&theme=light" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Pulumi-EEF0E6?style=for-the-badge&logo=pulumi&logoColor=111111"/>
  <img src="https://img.shields.io/badge/OpenStack-EEF0E6?style=for-the-badge&logo=openstack&logoColor=111111"/>
  <img src="https://img.shields.io/badge/Oracle_Cloud-EEF0E6?style=for-the-badge&logo=oracle&logoColor=111111"/>
  <img src="https://img.shields.io/badge/KVM-EEF0E6?style=for-the-badge&logo=linux&logoColor=111111"/>
  <img src="https://img.shields.io/badge/HAProxy-EEF0E6?style=for-the-badge&logo=haproxy&logoColor=111111"/>
  <img src="https://img.shields.io/badge/Keepalived-EEF0E6?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/WireGuard-EEF0E6?style=for-the-badge&logo=wireguard&logoColor=111111"/>
  <img src="https://img.shields.io/badge/Tailscale-EEF0E6?style=for-the-badge&logo=tailscale&logoColor=111111"/>
  <img src="https://img.shields.io/badge/nftables-EEF0E6?style=for-the-badge"/>
</p>

<p align="center"><b>Data · Streaming · Storage</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=kafka,elasticsearch,mongodb,redis,postgres,mysql,sqlite&theme=light" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/MinIO-C9D3B8?style=for-the-badge&logo=minio&logoColor=111111"/>
  <img src="https://img.shields.io/badge/Neo4j-C9D3B8?style=for-the-badge&logo=neo4j&logoColor=111111"/>
  <img src="https://img.shields.io/badge/OpenTelemetry-C9D3B8?style=for-the-badge&logo=opentelemetry&logoColor=111111"/>
  <img src="https://img.shields.io/badge/Kibana-C9D3B8?style=for-the-badge&logo=kibana&logoColor=111111"/>
</p>

<p align="center"><b>Code</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=go,python,cpp,kotlin,java,js,fastapi,flask,nestjs,angular,react,pytorch&theme=light" />
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F4F3EC,50:B9C6A4,100:F4F3EC&height=3" width="100%"/>

<!-- ═══════════════════════════════  CERTS & AWARDS  ═══════════════════════════════ -->
<h2>✳︎ Certifications</h2>

<p align="center">
  <img src="https://img.shields.io/badge/OCI_2025-Foundations_Associate-111111?style=for-the-badge&logo=oracle&logoColor=111111&labelColor=EEF0E6"/>
  <img src="https://img.shields.io/badge/OCI_2025-Data_Science_Professional-111111?style=for-the-badge&logo=oracle&logoColor=111111&labelColor=EEF0E6"/>
  <img src="https://img.shields.io/badge/Oracle-AI_Vector_Search_Professional-111111?style=for-the-badge&logo=oracle&logoColor=111111&labelColor=EEF0E6"/>
  <img src="https://img.shields.io/badge/Oracle-Data_Platform_2025_Foundations-111111?style=for-the-badge&logo=oracle&logoColor=111111&labelColor=EEF0E6"/>
  <img src="https://img.shields.io/badge/OCI_2025-AI_Foundations_Associate-111111?style=for-the-badge&logo=oracle&logoColor=111111&labelColor=EEF0E6"/>
</p>

<h2>✳︎ Awards & community</h2>

<p align="center">
  <img src="https://img.shields.io/badge/1st-CSTAM_FelCloud_challenge-111111?style=for-the-badge&labelColor=C9D3B8"/>
  <img src="https://img.shields.io/badge/1st-Ecowave_2_Hackathon-111111?style=for-the-badge&labelColor=C9D3B8"/>
  <img src="https://img.shields.io/badge/2nd-IAS_Challenge,_TSYP_11-111111?style=for-the-badge&labelColor=C9D3B8"/>
  <img src="https://img.shields.io/badge/3rd-CS_Challenge,_TSYP_13-111111?style=for-the-badge&labelColor=C9D3B8"/>
</p>

<p align="center">
  IEEE FSS Webmaster ✳︎ CAS Vice-Chair ✳︎ Judge, WRO Tunisia 2025 ✳︎ COST Action CA23108 MEDUSSE, Working Group
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:F4F3EC,50:B9C6A4,100:F4F3EC&height=3" width="100%"/>

<!-- ═══════════════════════════════  STREAK  ═══════════════════════════════ -->
<h2>✳︎ Activity</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Yassminefeki&hide_border=true&border_radius=24&background=F4F3EC&ring=111111&fire=7C8B6A&currStreakLabel=111111&sideLabels=111111&dates=7C8B6A&currStreakNum=111111&sideNums=111111&stroke=C9D3B8"/>
</p>

<!-- ═══════════════════════════════  FOOTER  ═══════════════════════════════ -->
<h2 align="center">✳︎ Let's build something resilient</h2>

<p align="center">
  Open to <b>Cloud · DevOps · SRE · Platform Engineering</b> internships.<br/>
  Arabic (native) · English (fluent) · French (fluent, TCF B2)<br/><br/>
  <a href="mailto:yesminefk@gmail.com"><img src="https://img.shields.io/badge/✳-Say_hello-111111?style=for-the-badge&labelColor=C9D3B8"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:F4F3EC,50:C9D3B8,100:F4F3EC&height=120&section=footer" width="100%"/>
</p>
