<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Gerenciamento%20de%20Amea%C3%A7as&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=Cyber%20Threat%20Management%20%7C%20Cisco%20Networking%20Academy&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Governan%C3%A7a_e_Incidentes-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
Fechamento da trilha de Cibersegurança (*Cyber Threat Management*). O foco sai apenas da configuração técnica e entra na gestão: **Governança e Conformidade**, **Avaliação de Vulnerabilidades**, **Inteligência de Ameaças**, **Resposta a Incidentes** e **Análise Forense Digital**.

---

## 📝 A "Rede de Papel" (Governança, Riscos e Vulnerabilidades)

### 1. Governança e Conformidade (*GRC*)
- **Política de Segurança:** O "manual de regras" da empresa (uso aceitável, senhas, acesso remoto e resposta a incidentes).
- **Conformidade (*Compliance*):** Seguir leis, normas e padrões do setor — como **LGPD** (proteção de dados no Brasil), **GDPR**, **ISO 27001** e **PCI-DSS** (cartões de crédito).
- **Gestão de Riscos:** Identificar ameaças e decidir como tratar cada risco: *Mitigar* (reduzir), *Aceitar*, *Transferir* (ex: seguro) ou *Evitar*.

### 2. Avaliação de Vulnerabilidades e CVSS
- **Varredura de Vulnerabilidades (*Scanning*):** Identificar falhas conhecidas automaticamente antes que sejam exploradas (diferente do *Pentest*, que simula o ataque na prática).
- **CVSS (*Common Vulnerability Scoring System*):** Pontuação de **0.0 a 10.0** que mede a gravidade de uma vulnerabilidade para ajudar a priorizar o que corrigir primeiro:
  - `0.1 – 3.9`: Baixa · `4.0 – 6.9`: Média · `7.0 – 8.9`: Alta · `9.0 – 10.0`: **Crítica**.

### 3. Inteligência de Ameaças (*Threat Intelligence*)
- **IoCs (*Indicadores de Comprometimento*):** Pistas técnicas de um ataque já ocorrido (IP malicioso, hash de malware, domínio suspeito).
- **Frameworks de Referência:** **Cyber Kill Chain** (etapas de um ataque) e **MITRE ATT&CK** (táticas e técnicas usadas por atacantes).

---

## ⚙️ A Prática (Resposta a Incidentes e Forense Digital)

### 1. Ciclo de Resposta a Incidentes (NIST)
As 4 fases para agir com calma e padrão quando um incidente acontece:

| Fase | O que acontece na prática? |
| :--- | :--- |
| **1. Preparação** | Definir equipe, ferramentas, **playbooks** e canais de comunicação *antes* do incidente. |
| **2. Detecção e Análise** | Monitorar alertas, validar se é falso positivo e entender o escopo do problema. |
| **3. Contenção, Erradicação e Recuperação** | Isolar o host afetado (contenção), remover a causa/malware (erradicação) e restaurar os sistemas com segurança (recuperação). |
| **4. Atividades Pós-Incidente** | Reunião de *lições aprendidas* para atualizar regras e evitar que aconteça de novo. |

### 2. Análise Forense Digital e Cadeia de Custódia
- **Cadeia de Custódia:** Registro rigoroso de quem coletou, transportou, analisou e armazenou cada evidência — garante que ela não foi alterada e tem validade jurídica.
- **Ordem de Volatilidade:** Coletar primeiro o que some mais rápido se o computador desligar:
  `Memória RAM / Cache` ➔ `Conexões e Processos Ativos` ➔ `Arquivos no HD/SSD` ➔ `Logs Remotos e Backups`.

---

## 💡 Minha Visão (Resumo NOC)

> Fechar a trilha com **Gerenciamento de Ameaças Cibernéticas** juntou a parte técnica com o lado estratégico da operação. Entender como priorizar uma falha pelo **CVSS**, seguir um **playbook de resposta a incidentes** e preservar a **ordem de volatilidade** em uma coleta mostra que segurança não é só bloquear tráfego — é processo, documentação e trabalho em equipe.
>
> No dia a dia do NOC, essa visão ajuda a escalar alertas com mais contexto (IPs, hashes, horário exato via NTP) e apoiar a recuperação dos serviços com rapidez e organização.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
