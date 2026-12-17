<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Seguran%C3%A7a%20de%20Endpoint&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulos%204%20ao%206%20%7C%20Vulnerabilidades%20e%20Protocolos&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/TCP_UDP_IPv4-2D1B2E?style=for-the-badge&logo=wireshark&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
Um mergulho por baixo dos panos na comunicação de rede: como os dados são encapsulados nas camadas, onde a rede mora dentro do sistema operacional (o Kernel), a anatomia dos cabeçalhos TCP, UDP e IPv4 no Wireshark e as principais vulnerabilidades e ataques explorados nesses protocolos.

---

## 📝 A "Rede de Papel" (Entendendo a Lógica)

### 1. Encapsulamento e o Kernel
- **Encapsulamento (Envio):** Os dados descem pelas camadas ganhando cabeçalhos: *Dados* ➔ **Segmento** (Transporte) ➔ **Pacote** (Rede/Internet) ➔ **Quadro** (Enlace/Acesso à Rede) ➔ **Bits** (Física). No recebimento ocorre o **Desencapsulamento** (caminho inverso).
- **Onde a rede mora:** As camadas de baixo (1 a 4) rodam direto no **Kernel** (o coração do sistema operacional). A camada de Aplicação fica fora dele, nos programas que usamos (navegadores, apps).

### 2. ICMP e o Ping na Prática
O **ICMP** mora na Camada 3 (colado no IP) e serve para diagnóstico e avisos de erro.
- **Dinâmica:** O `Echo Request` sai da origem; o Kernel do destino processa e devolve um `Echo Reply`.
- **Diagnóstico:** Ping dentro da LAN testa cabos, placas e switches. Se o interno funciona e o externo falha, o problema costuma estar na saída para a operadora ou no destino.

### 3. Anatomia dos Cabeçalhos (Visão Wireshark)
Todas as estruturas (IPv4, TCP e UDP) seguem linhas de **32 bits de largura**, mas têm "pesos" diferentes:

| Protocolo | Tamanho do Cabeçalho | Campos Principais |
| :--- | :--- | :--- |
| **Segmento TCP** | Mínimo **20 bytes** | Porta Origem/Destino, Número de Sequência, ACK, Comprimento, **Flags** (SYN, ACK, FIN, RST), Janela, Checksum e Urgente. |
| **Datagrama UDP** | Fixo **8 bytes** | Porta Origem/Destino, Comprimento e Checksum (leve e direto, sem controle de fluxo). |
| **Cabeçalho IPv4** | Mínimo **20 bytes** | Versão, IHL, Serviços Diferenciados (QoS/DSCP/ECN), Tamanho Total, Identificação, Flag, Fragment Offset, **TTL** (limite de saltos), Protocolo, Checksum e IPs Origem/Destino. |

---

## ⚙️ A Prática (Vulnerabilidades e Ataques)

### 1. Vulnerabilidades do IPv4
O IPv4 **não valida** se o cabeçalho é verdadeiro e transmite sem criptografia nativa (por isso usamos **IPsec** ou túneis **VPN**).
- **Spoofing:** Falsificação do IP de origem para esconder a identidade real.
- **Ataques ICMP:** Uso de *ping*, *ICMP inacessível* ou descoberta de rotas para mapear a rede ou gerar negação de serviço. *Mitigação:* filtragem com ACLs na borda e monitoramento em firewall/IDS.
- **DoS / DDoS e MitM:** Sobrecarga para derrubar serviços ou interceptação no meio do caminho (*Man-in-the-Middle*).

### 2. Ataques no TCP
- **Varredura de Portas (*Port Scanning*):** Descobrir quais portas e serviços estão ativos no alvo.
- **Inundação SYN (*SYN Flood*):** Explora o *Three-Way Handshake*. O invasor manda vários pacotes `SYN` com IPs falsos; o servidor reserva memória esperando uma resposta que nunca chega e cai.
- **Redefinição TCP (*TCP Reset*):** Envio de pacote falsificado com a flag `RST` para derrubar abruptamente uma conexão ativa.
- **Sequestro de Sessão (*Session Hijacking*):** O invasor falsifica o IP, prevê os números de sequência e injeta pacotes em uma sessão já autenticada.

### 3. Ataques no UDP
- **Sem criptografia nativa:** Dados podem ser vistos ou alterados no caminho (incluindo o checksum).
- **Inundação UDP (*UDP Flood*):** O atacante envia um volume gigante de pacotes UDP para portas fechadas. O servidor varre as portas e responde com mensagens ICMP de porta inacessível, consumindo a banda e causando DoS.

---

## 💡 Minha Visão (Resumo NOC)

> Ver os campos do cabeçalho **IPv4, TCP e UDP** lado a lado e depois abrir um pacote real no **Wireshark** fez toda a teoria se encaixar. Quando você entende que o `TTL` evita loops infinitos, que as `Flags` do TCP controlam a conversa e que o UDP não tem handshake, fica muito mais fácil olhar para um alerta de *SYN Flood* ou *UDP Flood* e entender exatamente o que está esgotando a memória ou a banda do servidor.
>
> Na rotina de operação e monitoramento, esse conhecimento ajuda a ir além do sintoma ("a rede caiu") e diagnosticar rapidamente a causa real — seja um bloqueio de saída, uma tentativa de varredura de portas ou um ataque de negação de serviço.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
