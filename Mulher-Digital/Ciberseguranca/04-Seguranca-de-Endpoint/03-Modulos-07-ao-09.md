<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Seguran%C3%A7a%20de%20Endpoint&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulos%207%20ao%209%20%7C%20Firewalls%2C%20IDS%2FIPS%20e%20Sistemas&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Firewall_IDS_IPS-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
Como dividir a proteção corporativa entre **Endpoints** e **Infraestrutura de Rede**, o papel do Firewall como primeira linha de defesa (e seus 4 tipos no Modelo OSI), a diferença prática entre **IDS** e **IPS** e um comparativo direto entre **Windows Server** e **Linux Server** na rotina de segurança.

---

## 📝 A "Rede de Papel" (Entendendo a Lógica)

### 1. Endpoint vs. Infraestrutura de Rede
- 💻 **Endpoint:** É a ponta — quem gera ou recebe a comunicação (notebooks, desktops, servidores, impressoras, smartphones, tablets e dispositivos IoT).
- 🌐 **Infraestrutura de Rede:** É o meio do caminho — quem transporta e protege os dados (roteadores, switches e firewalls).

### 2. O Firewall como Primeira Linha de Defesa
É a "portaria" da rede: pode rodar como **software no host**, dentro de **roteadores físicos** ou na **nuvem**.
- **Propriedades comuns:** Resistência a ataques, ponto único de trânsito (todo o tráfego passa por ele) e aplicação ativa das políticas de controle de acesso.
- **Benefícios:** Protege ativos internos, sanitiza protocolos, bloqueia payloads maliciosos e centraliza o controle de acesso.
- **Limitações:** Pode virar ponto único de falha (sem redundância), gerar incompatibilidade com algumas aplicações, sofrer impacto no desempenho pela inspeção, ser contornado por usuários internos e deixar passar tráfego oculto/encapsulado.

### 3. Os 4 Tipos de Firewall no Modelo OSI

| Tipo de Firewall | Camadas OSI | Como funciona na prática? |
| :--- | :--- | :--- |
| **Filtragem de Pacotes (*Stateless*)** | **3 e 4** | Sem estado. Olha pacotes isolados por IP de origem/destino, portas, protocolo e `SYN` em uma tabela fixa. |
| **Monitoração de Estado (*Stateful*)** | **3, 4 e 5** | Com estado. Mantém uma tabela de estado das sessões ativas e libera automaticamente o retorno legítimo. |
| **Gateway de Aplicativo (*Proxy*)** | **3, 4, 5 e 7** | Atua como intermediário: faz a requisição pelo cliente, esconde o endpoint interno e inspeciona até a Camada de Aplicação. |
| **Próxima Geração (*NGFW*)** | **3 a 7** | Une firewall *stateful*, **IPS integrado**, controle granular de aplicações (L7) e feeds de inteligência de ameaças em tempo real. |

---

## ⚙️ A Prática (IDS vs. IPS e Servidores)

### 1. IDS vs. IPS (Arquitetura Combinada)

| Recurso | Modo de Operação | Vantagem | Desvantagem |
| :--- | :--- | :--- | :--- |
| **IDS** *(Detecção)* | **Off-line (Passivo)** | Não impacta a rede nem gera latência; se falhar, a rede continua no ar. | Não bloqueia pacotes no ato; menos eficaz contra ataques rápidos (ex: worms). |
| **IPS** *(Prevenção)* | **In-line (Ativo)** | Interrompe e bloqueia a ameaça em tempo real na entrada. | Se falhar ou sobrecarregar, pode gerar latência (*jitter*) ou derrubar a conexão. |

> **Uso conjunto:** O **IDS** traz visibilidade e histórico de anomalias; o **IPS** aplica o bloqueio ativo. Mesmo com custo maior de licenças e infraestrutura, juntos formam uma defesa em profundidade muito mais completa.

### 2. Windows Server vs. Linux Server

| Critério | Windows Server | Linux Server |
| :--- | :--- | :--- |
| **Onde dominam** | Estações de trabalho, desktops e gestão de identidades (**Active Directory / GPOs**). | Infraestrutura de rede, servidores web, nuvem (AWS, Azure, GCP) e grandes bancos de dados. |
| **Custo de licença** | Alto (por servidor e usuário conectado). | Baixo/Zero (*Open Source*). |
| **Custo de equipe** | Médio (profissionais mais comuns no mercado). | Alto (sêniores/DevOps mais escassos). |
| **Facilidade de uso** | Alta (interface gráfica habitual). | Média/Baixa (foco em linha de comando / Shell). |
| **Segurança e Mitigação** | Maior superfície de ataque pela popularidade; exige antivírus, *hardening*, **UAC**, **BitLocker** e patches contínuos. | Estrutura enxuta, permissões rígidas, isolamento nativo, **SSH** e **iptables**. |

---

## 💡 Minha Visão (Resumo NOC)

> Entender onde cada firewall atua no **Modelo OSI** e a diferença entre o modo **passivo (IDS)** e **em linha (IPS)** é essencial para quem monitora a rede no dia a dia. Se um alerta de latência aparece depois de uma mudança de segurança, saber que um IPS em linha pode estar sobrecarregado ajuda a diagnosticar o problema muito mais rápido.
>
> Além disso, comparar **Windows Server** e **Linux Server** deixa claro por que a estratégia de monitoramento e *hardening* muda conforme o ambiente: no Windows o foco costuma estar em identidades (AD/GPOs) e atualizações; no Linux, em serviços enxutos, permissões e controle de acesso via SSH.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
