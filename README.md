# Josué Freitas (`FreitasDev`)

**Engenharia de Software • Arquitetura Backend & Sistemas Distribuídos • IoT**  
📍 Manaus, AM — Brasil | 🎓 Técnico em Informática (Fundação Matias Machline)

Focado em construir software resiliente, escalável e orientado a impacto real de negócio. Minha atuação conecta hardware embarcado e tempo real a backends críticos de alta concorrência, sempre traduzindo complexidade técnica em valor tangível para o produto e para a equipe.

---

### 🚀 Projetos em Destaque

#### 🏦 [Delta Bank Backend](https://github.com) — *Fintech & Alta Concorrência*
API RESTful para operações bancárias digitais (contas, autenticação, PIX, depósitos e saques) desenhada para integridade financeira e produção.
* **Arquitetura:** Clean Architecture estrita com injeção de dependência via interfaces, isolamento total de domínio e verificação em compile-time.
* **Engenharia & Dados:** Valores armazenados em centavos (`INTEGER`) para evitar erros de ponto flutuante, transações atômicas (`ExecTx`) contra inconsistência de saldo e pool de conexões com `pgxpool`.
* **Observabilidade:** Logs estruturados em JSON (`log/slog`), rastreamento via `X-Request-ID`, *graceful shutdown* e middlewares de proteção (`Recovery`, `Timeout`, `MaxBodyBytes`).
* **Stack:** `Go 1.22+` • `PostgreSQL` • `Gorilla Mux` • `Railway` ([API Live](https://railway.app))

#### 📡 [TALON — Tracking And Location Observation Network](https://github.com) — *IoT, Hardware & Tempo Real*
Sistema completo de rastreamento de fauna em tempo real, integrando hardware de campo, nuvem e plataforma web com geofencing e alertas automáticos.
* **Hardware & Firmware:** Placa LilyGo T-SIM7000G (ESP32 + modem celular + GPS) com conectividade híbrida tolerante a falhas (fallback automático Wi-Fi → GPRS/LTE) e configuração remota de intervalo de transmissão.
* **Arquitetura Event-Driven:** Desacoplamento total entre dispositivo e interface usando Firebase RTDB como ponte em tempo real, aliado a banco relacional para histórico e cercas virtuais.
* **Stack:** `C++ (Arduino)` • `TypeScript` • `Next.js` • `Firebase RTDB` • `Prisma` • `Leaflet` ([Demo Live](https://vercel.app))

---

### 🛠️ Stack Principal & Competências

| Domínio | Tecnologias & Conceitos |
| :--- | :--- |
| **Backend & Sistemas** | `Go (Golang)`, `Node.js`, `TypeScript`, `REST APIs`, `Clean Architecture`, `Transações ACID` |
| **Frontend & Mobile** | `React`, `Next.js`, `Tailwind CSS`, `Mapas & Geometria Espacial (Leaflet / Geolib)` |
| **Dados & Cloud** | `PostgreSQL`, `SQLite`, `Prisma ORM`, `Firebase (Auth & RTDB)`, `Railway`, `Vercel` |
| **Embarcados & IoT** | `ESP32`, `C++`, `Comunicação Serial (UART/AT)`, `GPS/GNSS`, `Redes Celulares (LTE/GPRS)` |

---

### 🎯 Foco Atual
* Aprofundamento em **arquitetura de sistemas distribuídos**, **bancos de dados orientados a grafos (Neo4j/Cypher)** e **engenharia de produto**.
* Transição para a graduação em **Engenharia de Software**, consolidando experiência prática em liderança técnica e gestão de projetos.
