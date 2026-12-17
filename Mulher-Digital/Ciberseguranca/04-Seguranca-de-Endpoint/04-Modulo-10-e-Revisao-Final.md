<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Seguran%C3%A7a%20de%20Endpoint&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulo%2010%20e%20Final%20%7C%20Revis%C3%A3o%2C%20Hardening%20e%20Incidentes&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Revis%C3%A3o_e_Hardening-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
O fechamento de **Segurança de Endpoint**! Aqui consolidamos os conceitos de redes, protocolos e ameaças em cenários práticos de diagnóstico (IP Privado vs. Público, Broadcast, Gateway, VLANs, TCP vs. UDP, DDoS/SYN Flood, UDP Flood e Ransomware LockBit), além de um complemento prático de *Hardening*, Linux básico e avaliação de vulnerabilidades.

---

## 📝 A "Rede de Papel" (Revisão por Cenários)

| Tema do Cenário | A Lógica Prática |
| :--- | :--- |
| **IP Privado vs. Público** | A faixa `192.168.0.0/16` (RFC 1918) é **privada** e não roteável na internet. Sem **NAT** no roteador, o pacote é descartado na saída. |
| **Broadcast da Sub-rede** | Em `172.16.0.0/16` (máscara `255.255.0.0`), o último IP (`172.16.255.255`) é **Broadcast**. O MAC `FF-FF-FF-FF-FF-FF` e o IP `255.255.255.255` são encaminhados pelo **Switch** para todas as portas ativas, mas **bloqueados pelo Roteador**. |
| **Gateway Padrão** | Sem o IP do Gateway preenchido, o PC fala com vizinhos da mesma LAN, mas fica isolado sem conseguir sair para outras redes ou para a internet (ex: `8.8.8.8`). |
| **LAN vs. VLAN** | **LAN** é a rede física (cabos/switches). **VLAN** é a separação lógica dentro do mesmo switch — para faixas diferentes se comunicarem, é necessário um dispositivo de Camada 3 (**Roteamento Inter-VLAN**). |
| **TCP vs. UDP** | **TCP** é confiável e orientado à conexão (ideal para downloads e web). **UDP** é sem conexão e mais rápido (ideal para voz/jogos), mas facilita ataques de inundação (**UDP Flood**) por não exigir *handshake*. |
| **SYN Flood (DDoS)** | Uma *botnet* envia milhões de pacotes `TCP SYN` simultâneos. O servidor esgota a memória aguardando o *Three-Way Handshake* e sai do ar. |
| **Ransomware (LockBit)** | Opera no modelo **RaaS** (*Ransomware-as-a-Service*) com **dupla extorsão**: criptografa os dados exigindo resgate e ameaça vazar informações sigilosas. |

---

## ⚙️ Extra / Complemento CCST (Prática no Endpoint)

### 1. Hardening de Endpoint (Fechando as Portas)
- **Windows:** Ativar **Windows Defender / Firewall local**, manter **UAC** (*Controle de Conta de Usuário*), criptografar o disco com **BitLocker**, remover privilégios de administrador local e aplicar **patches/atualizações** regularmente.
- **Superfície de ataque:** Desativar serviços, portas e aplicativos desnecessários para diminuir o que pode ser explorado.

### 2. Linux Básico para Segurança e Monitoramento
Comandos essenciais na rotina de investigação e verificação do host:
- `ls -la` — Lista arquivos (incluindo ocultos) e mostra permissões.
- `chmod` / `chown` — Ajusta permissões de acesso e dono dos arquivos.
- `ps` — Exibe os processos ativos rodando na máquina.
- `/var/log/` — Diretório padrão onde ficam os logs do sistema (ex: tentativas de login em `auth.log`).

### 3. Avaliação de Vulnerabilidades
- Processo contínuo de **identificar, classificar e priorizar** falhas antes que sejam exploradas, combinando varreduras periódicas com controle de configuração (*baseline*).

---

## 💡 Minha Visão (Resumo NOC)

> Essa revisão final em formato de cenários juntou todas as peças: desde um erro simples de **Gateway Padrão em branco** até um incidente grave de **DDoS (SYN Flood / UDP Flood)** ou **Ransomware (LockBit)**. Na rotina de operação e monitoramento, é exatamente assim que os problemas chegam — nunca como uma pergunta isolada, mas como um sintoma na rede ou no endpoint que exige ler logs, checar rotas/VLANs e isolar a causa raiz.
>
> Fechar essa trilha com a visão prática de **Hardening** e **Linux básico** deixa a base muito mais sólida para proteger os dispositivos finais e apoiar a continuidade da operação.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
