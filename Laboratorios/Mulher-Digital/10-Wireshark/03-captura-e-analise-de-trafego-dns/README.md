<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=An%C3%A1lise%20de%20Tr%C3%A1fego%20DNS&fontSize=46&fontColor=FFFFFF&fontAlignY=35&desc=Resolu%C3%A7%C3%A3o%20de%20Nomes,%20UDP%20Port%2053%20e%20Registros%20%7C%20NOC%20e%20SOC&descAlignY=55&descSize=18&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Wireshark-2D1B2E?style=for-the-badge&logo=wireshark&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Networking_CCST-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/DNS_&_UDP_53-2D1B2E?style=for-the-badge&logo=internetexplorer&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/NOC_%26_SOC-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />

</div>

<br>

## 🎯 O Objetivo
O foco deste laboratório prático foi capturar e dissecar pacotes do protocolo **DNS (Domain Name System)** em tempo real através do **Wireshark**. O exercício explorou o fluxo completo de resolução de nomes iniciado pelo utilitário `nslookup`, analisando desde o encapsulamento em **UDP (porta 53)** e cabeçalhos de Camada 2/3 até a estrutura das mensagens de consulta (*Standard query*) e resposta (*Standard query response*), inspecionando registros **A** e apontamentos canônicos **CNAME**.

> **🌐 Visão de Redes e Monitoramento (NOC):**  
> Validar o fluxo DNS na porta UDP 53 com `nslookup` e `ipconfig /flushdns` é rotina direta em atendimento de incidentes de conectividade: ajuda a diferenciar uma queda real de servidor de uma simples falha de resolução de nomes ou cache desatualizado.
>
> **🛡️ Visão de Segurança (SOC):**  
> O tráfego DNS não criptografado (porta UDP 53) é um dos vetores mais visados em ataques cibernéticos e um canal indispensável de auditoria em operações de SOC. Através da análise profunda dos pacotes DNS, um analista consegue detectar atividades de **Comando e Controle (C2 / Botnets)** que utilizam algoritmos de geração de domínio (DGA), tentativas de **DNS Tunneling** (onde dados confidenciais são fragmentados e exfiltrados por meio de subdomínios ou registros TXT) e ataques de **DNS Spoofing / Poisoning**, nos quais respostas forjadas redirecionam tráfego legítimo para servidores controlados por agentes maliciosos.

---

## 🗺️ O Ambiente e Testes de Resolução
O procedimento iniciou com a limpeza da memória temporária do sistema operacional (`ipconfig /flushdns`) para forçar o computador a consultar a rede. Em seguida, foi executado o diagnóstico interativo via `nslookup`:

![Evidência 1 - Execução do nslookup no Terminal](https://github.com/user-attachments/assets/1f27e016-58d2-4a26-8ab4-6bb99a63fb26)

*Inicialização do utilitário nslookup identificando o gateway local (fe80::4689:6dff:fe7a:ed70) como o servidor DNS recursivo padrão.*

![Evidência 2 - Resposta Textual do Domínio www.cisco.com](https://github.com/user-attachments/assets/7d84ffcb-8d25-4c9b-a65b-c370b0f827d0)

*Saída do terminal: resolução não autoritativa exibindo os aliases CNAME (akadns, edgekey, akamaiedge), endereços IPv6 e o endereço IPv4 público final 2.17.128.103.*

---

## 💡 O Que Aprendi na Prática (Conceitos Técnicos)
- **Operação sobre UDP:** Consultas rotineiras de DNS operam na Camada de Transporte através de **UDP** na porta padrão **53**, priorizando a baixa sobrecarga e velocidade sem necessidade de estabelecer handshake prévio.
- **Portas Efêmeras de Origem:** Enquanto o servidor aguarda na porta de serviço fixa `53`, o sistema operacional cliente aloca dinamicamente uma porta alta e temporária (no caso capturado, a porta `65186`) para receber o retorno dos dados.
- **Cadeia de Aliases CNAME:** Um único domínio pode apontar para múltiplos nomes canônicos intermediários até alcançar o servidor de destino, estratégia amplamente empregada por redes de distribuição de conteúdo (CDN da Akamai) para balanceamento de carga e redução de latência.
- **Recursividade e Flags:** O cabeçalho DNS traz parâmetros de controle específicos, como o bit `RD` (*Recursion Desired*), onde a estação solicita formalmente que o servidor resolva todo o caminho hierárquico na Internet em seu nome.

---
<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Laboratorios/Mulher-Digital">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_Laboratórios_Mulher_Digital-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=120&section=footer&animation=fadeIn" width="100%" />

</div>
