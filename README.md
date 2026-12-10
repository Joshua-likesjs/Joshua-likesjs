# Josué Freitas (`developer-freitas`)

**Engenharia de Software • Arquitetura Backend & Sistemas Distribuídos • IoT**  
📍 Manaus, AM — Brasil | 🎓 Técnico em Informática (Fundação Matias Machline)

Focado em construir software resiliente, escalável e orientado a impacto real de negócio. Minha atuação conecta hardware embarcado e tempo real a backends críticos de alta concorrência e plataformas full-stack, sempre traduzindo complexidade técnica em valor tangível para o produto e para a equipe.

---

### 🚀 Projetos em Destaque

#### 🎯 Edge Plan — *EdTech & Simulador Adaptativo de Alta Performance*
Plataforma digital de preparação estratégica para processos seletivos não-tradicionais (como **Inteli**, Insper, Link School e FGV), com motor de simulados adaptativos no padrão real e diagnóstico granular de domínio.
* **Arquitetura & Dados:** Modelagem relacional no **PostgreSQL (Supabase)** com RLS, pipeline em Python para extração, deduplicação e filtragem textual de provas oficiais e geradores dinâmicos de simulados (`24 questões · 4 blocos`).
* **Motor de Avaliação:** Cálculo de **Nota Honesta ("Anti-Chute") vs. Nota Bruta**, protocolo de descarte tático obrigatório (`1 X` por bloco) e rastreamento de superação por consistência + agilidade (`mastery_streak 0/3 → 3/3`).
* **Stack:** `TypeScript` • `Next.js 15` • `PostgreSQL (Supabase)` • `Python` • `Tailwind CSS` • `KaTeX`

#### 🏦 Delta Bank Backend — *Fintech & Alta Concorrência*
API RESTful para operações bancárias digitais (contas, autenticação, PIX, depósitos e saques) desenhada para integridade financeira e produção.
* **Arquitetura:** Clean Architecture estrita com injeção de dependência via interfaces, isolamento total de domínio e verificação em compile-time.
* **Engenharia & Dados:** Valores armazenados em centavos (`INTEGER`) para evitar erros de ponto flutuante, transações atômicas (`ExecTx`) contra inconsistência de saldo e pool de conexões com `pgxpool`.
* **Observabilidade:** Logs estruturados em JSON (`log/slog`), rastreamento via `X-Request-ID`, *graceful shutdown* e middlewares de proteção (`Recovery`, `Timeout`, `MaxBodyBytes`).
* **Stack:** `Go 1.22+` • `PostgreSQL` • `Gorilla Mux` • `Railway`

#### 📡 TALON — Tracking And Location Observation Network — *IoT, Hardware & Tempo Real*
Sistema completo de rastreamento de fauna em tempo real, integrando hardware de campo, nuvem e plataforma web com geofencing e alertas automáticos.
* **Hardware & Firmware:** Placa LilyGo T-SIM7000G (ESP32 + modem celular + GPS) com conectividade híbrida tolerante a falhas (fallback automático Wi-Fi → GPRS/LTE) e configuração remota de intervalo de transmissão.
* **Arquitetura Event-Driven:** Desacoplamento total entre dispositivo e interface usando Firebase RTDB como ponte em tempo real, aliado a banco relacional para histórico e cercas virtuais.
* **Stack:** `C++ (Arduino)` • `TypeScript` • `Next.js` • `Firebase RTDB` • `Prisma` • `Leaflet`

---

### 🛠️ Stack Principal & Competências

| Domínio | Tecnologias & Conceitos |
| :--- | :--- |
| **Backend & Sistemas** | `Go (Golang)`, `Node.js`, `TypeScript`, `Python`, `REST APIs`, `Clean Architecture`, `Transações ACID` |
| **Frontend & Mobile** | `React`, `Next.js`, `Tailwind CSS`, `KaTeX`, `Mapas & Geometria Espacial (Leaflet / Geolib)` |
| **Dados & Cloud** | `PostgreSQL`, `Supabase`, `SQLite`, `Prisma ORM`, `Firebase (Auth & RTDB)`, `Railway`, `Vercel` |
| **Embarcados & IoT** | `ESP32`, `C++`, `Comunicação Serial (UART/AT)`, `GPS/GNSS`, `Redes Celulares (LTE/GPRS)` |

---

### 🎯 Foco Atual
* Aprofundamento em **arquitetura de sistemas distribuídos**, **bancos de dados orientados a grafos (Neo4j/Cypher)** e **engenharia de produto**.
* Transição para a graduação em **Engenharia de Software**, consolidando experiência prática em liderança técnica e gestão de projetos.
