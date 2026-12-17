<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Defesa%20de%20Rede&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulos%2010%20e%2011%20%7C%20Monitoramento%20NSM%2C%20SIEM%20e%20Snort&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Security_Onion_e_Snort-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
O fechamento da trilha de **Defesa de Rede**: como coletar e interpretar os diferentes tipos de dados de monitoramento (**Alerta, Sessão, Transação, PCAP e Estatísticos**), como centralizar logs de hosts e servidores (**Event Viewer, Syslog, Apache/IIS e SIEM**), o papel do **Security Onion** (Sguil, Zeek, Kibana) e a anatomia de uma regra do **Snort**.

---

## 📝 A "Rede de Papel" (Os 5 Tipos de Dados NSM)

| Tipo de Dado | O que é? | Ferramenta / Exemplo |
| :--- | :--- | :--- |
| **Dados de Alerta** | Mensagens curtas geradas quando o tráfego quebra uma regra ou bate com uma assinatura de ataque conhecido. | **Snort / Suricata (NIDS)** e **OSSEC (HIDS)** exibidos no **Sguil**. |
| **Dados de Sessão** | Resumo da conversa de rede (metadados em 5 tuplas: IPs, portas, protocolo, bytes e duração). Não salva o conteúdo. | **Zeek** (logs cronológicos estruturados com 13 campos). |
| **Dados de Transação** | Logs em texto dos comandos reais trocados (pedidos e respostas) dentro de uma sessão. | Requisição `GET /home/index.html` e resposta `200 OK`. |
| **Capturas Completas (PCAP)** | O nível mais profundo: grava o conteúdo bruto e integral de tudo que passou pelo cabo. | **Wireshark** e **tcpdump** (usa `libpcap` na Camada 2). |
| **Dados Estatísticos** | Análise matemática do comportamento normal (*baseline*) para detectar desvios e anomalias. | **NetFlow** (Cisco) / **IPFIX** e **Kibana** (gráficos/picos). |

---

## ⚙️ A Prática (Logs, Borda, Security Onion e Snort)

### 1. Logs de Hosts, Servidores e SIEM
- **HIDS (Agente/Manager):** Sensores instalados nos hosts (Windows/Linux) que monitoram integridade de arquivos vitais e registros.
- **Windows Event Viewer (`eventvwr.msc`):** Organiza logs em **Aplicativos, Sistema, Instalação, Segurança e Linha de Comando**. Severidades: *Erro, Aviso, Informações, Sucesso na Auditoria e Falha na Auditoria*.
- **Syslog (RFC 5424):** Mensagens curtas (< 1 KB) via `UDP 514` (ou `TCP 5000`). Anatomia do pacote:
  - `PRI` (Prioridade: Facilidade + Gravidade de 0 a 7) · `HEADER` (Data/hora e IP origem; pontos/asteriscos indicam falha de NTP) · `MSG` (Texto do evento).
- **Servidores Web:** **Apache (Linux)** registra em linha única de texto; **IIS (Windows Server)** organiza em colunas separadas por vírgula.
- **SIEM (+ SOAR):** Centraliza a inteligência da empresa com 6 funções: **Coleta, Normalização, Correlação, Agregação, Relatórios e Conformidade**.

### 2. Visibilidade e Segurança de Borda
- **Cisco AVC (no roteador de borda):** Inspeção profunda (Camadas 3 a 7) com **NBAR2** para monitorar latência/jitter e aplicar QoS (ex: priorizar Webex e bloquear Torrent).
- **Cisco ESA e WSA (appliances dedicados):** Ficam ao lado do roteador para não sobrecarregá-lo — o **ESA** filtra e-mails (antispam/phishing) e o **WSA** atua como proxy web.

### 3. Security Onion e Sguil
Plataforma *open-source* de **NSM** dividida em 3 níveis:
1. **Dados (Base):** Armazena registros brutos (`PCAPs`, `syslog`).
2. **Detecção (Meio):** Motores automáticos (**Snort, Zeek, Suricata, Wazuh**).
3. **Análise (Topo):** Telas visuais (**Sguil** para triagem em tempo real e **Kibana** para dashboards/picos).
- **No Sguil:** A coluna **`ST`** mostra status/severidade por cor; a coluna **`CNT`** agrupa ataques repetidos em uma única linha para evitar fadiga de alertas.

### 4. O Motor Snort e Anatomia da Regra
- **Categorias de Regras:** **VRT** (Cisco Talos), **ET** (Emerging Threats) e **GPL** (comunidade *open-source*), baixadas pelo utilitário **Pulled Pork**.
- **Estrutura em 2 partes:**
  - **Cabeçalho (Filtro rápido — L3/L4):** `alert tcp any any -> 192.168.1.5 80` (ação, protocolo, IPs e portas).
  - **Opções (Inspeção profunda — entre parênteses):** `(msg:"..."; content:"..."; sid:...; rev:...;)`.

---

## 💡 Minha Visão (Resumo NOC)

> Fechar **Defesa de Rede** com **NSM, Security Onion, SIEM e Snort** conectou toda a trilha na prática! Antes os logs pareciam arquivos soltos; agora faz todo sentido entender como o **PCAP**, os **dados de sessão do Zeek**, o **Event Viewer** e o **Syslog** se complementam dentro de uma operação real.
>
> O detalhe que mais gostei foi a coluna **`CNT` do Sguil** e a divisão da regra do **Snort** entre *cabeçalho* (filtro rápido) e *opções* (busca profunda): isso mostra como ferramentas de monitoramento são pensadas para dar velocidade e clareza a quem está na linha de frente analisando alertas.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
