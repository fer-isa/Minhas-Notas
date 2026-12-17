<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Laborat%C3%B3rios%20Pr%C3%A1ticos&fontSize=46&fontColor=FFFFFF&fontAlignY=35&desc=Redes,%20An%C3%A1lise%20de%20Tr%C3%A1fego%20e%20Ciberseguran%C3%A7a%20%7C%20NOC%20e%20SOC&descAlignY=55&descSize=18&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Wireshark-2D1B2E?style=for-the-badge&logo=wireshark&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Cisco_Packet_Tracer-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/SOC_&_NOC-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Mulher_Digital-2D1B2E?style=for-the-badge&logo=linux&logoColor=E8B4A0" />

</div>

<br>

## 🎯 Sobre Esta Pasta
Aqui reúno meus laboratórios práticos de **redes de computadores, monitoramento e cibersegurança** desenvolvidos durante os estudos do programa **Mulher Digital** e da trilha **Cisco Networking Academy**.

Cada relatório documenta o que foi realmente executado, com capturas de tela, raciocínio técnico, desafios encontrados na prática e a conexão do conceito com a rotina real de **SOC (Security Operations Center)** e **NOC (Network Operations Center)**.

---

## 🔍 Análise de Tráfego, Protocolos e Forense (Wireshark)

Laboratórios focados em captura e dissecação de pacotes, inspeção de cabeçalhos e investigação de incidentes:

| Laboratório | Ferramentas / Protocolos | Foco | O que foi praticado |
| :--- | :--- | :---: | :--- |
| **Análise IPv6 vs IPv4** | Wireshark, ICMPv6, NDP, ARP | `NOC & SOC` | Comparação de cabeçalhos dual-stack, `TTL`/`Hop Limit` e resolução de endereços |
| **Análise de Tráfego DNS** | Wireshark, `nslookup`, UDP 53 | `NOC & SOC` | Fluxo *query/response*, `ipconfig /flushdns`, registros `A`, `AAAA` e cadeia `CNAME` |
| **ARP no Wireshark** | Wireshark, ARP, L2/L3 | `NOC & SOC` | Mapeamento IP → MAC na rede local e inspeção de quadros Ethernet |
| **Ataque SQL Injection no Wireshark** | Wireshark, HTTP, SQLi, MD5 | `SOC N1` | Análise forense de `SQL_Lab.pcap`, *Follow HTTP Stream*, extração e quebra de hash |

---

## 🌐 Redes, Infraestrutura e Hardening (Cisco Packet Tracer)

Topologias práticas e configurações de serviços em rede simulada:

| Laboratório | Caminho / Conteúdo | Foco | O que foi praticado |
| :--- | :--- | :---: | :--- |
| **Servidor DHCP Roteado** | [`09-Packet-Tracer/01-Configuracao-Servidor-DHCP-Roteado-Packet-Tracer`](./09-Packet-Tracer/01-Configuracao-Servidor-DHCP-Roteado-Packet-Tracer) | `NOC & Redes` | Configuração de servidor DHCP e arquivo `.pkt` completo |
| **Serviços HTTP e DNS** | [`09-Packet-Tracer/02-Servicos-HTTP-DNS-Packet-Tracer`](./09-Packet-Tracer/02-Servicos-HTTP-DNS-Packet-Tracer) | `NOC & Redes` | Topologia cliente-servidor HTTP/DNS, testes de `ping`, capturas e arquivo `.pkt` |
| **ACL Traffic Filtering** | Packet Tracer, ACLs | `NOC & SOC` | Controle e filtragem de tráfego com Listas de Controle de Acesso |
| **WLAN Security Hardening** | Packet Tracer, Wi-Fi | `NOC & SOC` | Endurecimento e boas práticas de segurança em redes sem fio |

---

## 🛠️ Ferramentas Utilizadas
- **Cisco Packet Tracer** — Simulação de topologias, roteamento, serviços de rede e hardening.
- **Wireshark** — Captura, filtragem e análise profunda de pacotes (`.pcap`).
- **Terminal / Prompt de Comando** — Diagnósticos com `ping`, `ipconfig /all`, `ipconfig /flushdns` e `nslookup`.

---

## 🚀 Objetivo Profissional
Construir uma base sólida em redes, análise de tráfego e investigação de incidentes para atuar na área de **Cibersegurança / SOC**, mantendo documentação clara, honesta e reproduzível do meu aprendizado.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_Minhas_Notas-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=120&section=footer&animation=fadeIn" width="100%" />

</div>
