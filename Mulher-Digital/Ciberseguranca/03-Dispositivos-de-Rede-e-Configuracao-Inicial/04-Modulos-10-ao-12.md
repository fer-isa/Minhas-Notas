<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Comunica%C3%A7%C3%A3o%20e%20Portas&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulos%2010%20ao%2012%20%7C%20Dispositivos%20de%20Rede&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Transporte_e_Portas-2D1B2E?style=for-the-badge&logo=sitemap&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
Neste módulo, respondemos à pergunta clássica: "Como o computador sabe para qual aplicativo enviar a informação?". Exploramos os protocolos da Camada de Transporte, o mapa das portas essenciais para o exame CCST e como monitorar o tráfego usando o Wireshark.

---

## 📝 A "Rede de Papel" (Entendendo a Lógica)

### 1. TCP vs. UDP (Os Entregadores)
Eles moram na Camada de Transporte, mas trabalham de formas opostas:
- 🤝 **TCP (A Entrega Registrada):** É confiável, garante a ordem dos pacotes e retransmite o que for perdido. Ele usa o processo de três etapas (*Three-Way Handshake*: SYN ➔ SYN+ACK ➔ ACK) para estabelecer conexão antes de enviar os dados. **Atenção:** TCP traz confiabilidade, mas não traz criptografia (segurança é com o HTTPS/TLS)!
- 🚀 **UDP (O Megafone):** Não exige conexão, não confirma recebimento e não retransmite nada. É muito mais rápido e leve (menor overhead), ideal para chamadas de vídeo, jogos e streaming.

### 2. Portas e Sockets (A Porta da Casa)
- **A Lógica:** O IP encontra o computador na rede; a Porta encontra qual aplicação/serviço deve receber os dados dentro daquele computador.
- **O Socket:** É a junção do IP com a Porta (Ex: `192.168.1.10:443`).
- **Portas Temporárias:** O computador usa portas altas e temporárias (ex: `52134`) para diferenciar várias conexões acontecendo ao mesmo tempo (como múltiplas abas do navegador abertas).

---

## ⚙️ A Prática (O que importa)

### 📋 Tabela de Portas Essenciais (Foco CCST)
As portas de 0 a 1023 são conhecidas e reservadas para serviços padrão.

| Porta | Protocolo | Transporte | O que faz na prática? |
| :--- | :--- | :--- | :--- |
| **20/21** | FTP | TCP | Transferência de arquivos. |
| **22** | SSH | TCP | Acesso remoto seguro (criptografado). |
| **23** | Telnet | TCP | Acesso remoto SEM segurança. |
| **25** | SMTP | TCP | Envio de e-mails. |
| **53** | DNS | UDP/TCP | Traduz nomes (URLs) para endereços IP. |
| **67/68** | DHCP | UDP | Entrega endereços IP automaticamente aos dispositivos. |
| **80** | HTTP | TCP | Navegação em sites sem criptografia. |
| **443** | HTTPS | TCP | Navegação em sites COM criptografia. |
| **110 / 143** | POP3 / IMAP | TCP | Recebimento e leitura de e-mails. |
| **161/162** | SNMP | UDP | Monitoramento de equipamentos de rede. |
| **3389** | RDP | TCP/UDP | Acesso remoto à tela do Windows. |

<br>

### 🦈 Wireshark (O Microscópio da Rede)
- É uma ferramenta que captura os dados (pacotes) passando pela rede local.
- Permite ver tudo o que entra e sai da máquina.
- Usa **Filtros** para isolar protocolos (TCP, UDP) ou portas específicas, facilitando a investigação.

---

## 💡 Minha Visão (Resumo NOC)

> Memorizar as portas lógicas é vital para o exame CCST, mas o seu verdadeiro poder brilha na rotina do NOC!
>
> Se eu abro o **Wireshark** e filtro o tráfego identificando uma comunicação saindo pela **Porta 23 (Telnet)**, eu imediatamente ligo um alerta vermelho: alguém está acessando equipamentos remotamente sem criptografia, e qualquer atacante interceptando a rede poderia ler as senhas em texto puro. Entender a diferença entre a entrega garantida do TCP e a velocidade sem checagem do UDP também me ajuda a monitorar anomalias e perfilar ataques, como os de negação de serviço (DDoS).

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
