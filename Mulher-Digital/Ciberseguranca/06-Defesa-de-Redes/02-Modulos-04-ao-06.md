<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Defesa%20de%20Rede&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulos%204%20ao%206%20%7C%20ACLs%2C%20Firewalls%20e%20ZPF&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/ACLs_e_ZPF-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
Como controlar quem entra e quem sai da rede na prática: a lógica das **ACLs** (*Access Control Lists*) e da **Máscara Curinga**, os **4 tipos de Firewall** aplicados em estudos de caso reais e a arquitetura moderna de **ZPF** (*Zone-Based Policy Firewall*) no Cisco IOS.

---

## 📝 A "Rede de Papel" (Entendendo a Lógica)

### 1. O que é uma ACL (*Access Control List*)?
É uma lista sequencial de regras (`permit` ou `deny`) aplicada em uma interface do roteador para filtrar pacotes nas Camadas **3 (Rede)** e **4 (Transporte)**. Por padrão, um roteador não vem com nenhuma ACL configurada — ele encaminha tudo conforme as rotas.

| Tipo | O que analisa? | Faixas / Identificação | Exemplo |
| :--- | :--- | :--- | :--- |
| **ACL Padrão** | Apenas o **IPv4 de origem** (Camada 3). | `1–99` ou `1300–1999` | `access-list 10 deny 192.168.1.0 0.0.0.255` |
| **ACL Estendida** | **Origem, destino, protocolo e portas** (Camadas 3 e 4). | `100–199` | `access-list 110 permit tcp 192.168.1.0 0.0.0.255 any eq 80` |
| **ACL Nomeada** | Não é um 3º tipo — é uma forma mais organizada de identificar uma ACL Padrão ou Estendida por **nome**. | `ip access-list standard/extended NOME` | Facilita leitura e manutenção por outros analistas. |

> **Regra de Ouro:** O tipo (Padrão ou Estendida) é definido na criação. Se mudar o requisito, apague a ACL antiga (`no access-list ...`) e crie uma nova.

### 2. Máscara Curinga (*Wildcard Mask*)
É o "espelho invertido" da máscara de sub-rede. Ela diz ao roteador quais bits ele precisa conferir e quais pode ignorar:
- **`0` (bits `00000000`):** **Confere** exatamente igual (trava a rede).
- **`255` (bits `11111111`):** **Ignora** (deixa a faixa de hosts livre).
- **Atalhos úteis:**
  - Classe A: `0.255.255.255` · Classe B: `0.0.255.255` · Classe C: `0.0.0.255`

---

## ⚙️ A Prática (Estudos de Caso de Firewall e ZPF)

### 1. Os 4 Tipos de Firewall em Cenários Reais

| Cenário / Estudo de Caso | Tipo de Firewall | Por quê? |
| :--- | :--- | :--- |
| **IP Spoofing** (pacote forjado passou) | **Filtragem de Pacotes (*Stateless*)** | Analisa cada pacote isoladamente sem guardar tabela de estado das conexões ativas. |
| **Segurança invisível** (sem mudar IPs) | **Firewall Transparente (*Bridge*)** | Filtra na Camada 2 entre interfaces em ponte, sem exigir alteração nos IPs da rede. |
| **Inspeção web** (escondendo o IP interno) | **Gateway de Aplicativo (*Proxy*)** | Atua como intermediário: faz a requisição pelo cliente e inspeciona até a Camada 7. |
| **Defesa combinada** (velocidade + profundidade) | **NGFW** (*Próxima Geração*) | Une *stateful*, controle granular de aplicações (L7), **IPS** e inspeção profunda (DPI). |

### 2. ZPF (*Zone-Based Policy Firewall*)
O modelo moderno do Cisco IOS: em vez de aplicar regras em cada interface física, agrupamos interfaces em **zonas de segurança** (ex: **Privada**, **Pública** e **DMZ**).
- **Postura padrão:** Bloqueia tudo (`Drop`), a menos que exista um **par de zonas (*zone-pair*)** com política liberando o tráfego. *Exceção:* a **Zona Self** (tráfego direto para/do roteador) é permitida por padrão.
- **As 3 ações do ZPF:**
  - `Inspect` — Inspeciona com estado e libera automaticamente o retorno.
  - `Drop` — Descarta/bloqueia o tráfego (equivalente ao `deny`, com opção de `log`).
  - `Pass` — Deixa passar, mas **não** rastreia o estado da conexão.

| Critério | ACL Clássica (por Sub-rede) | ZPF (por Zona) |
| :--- | :--- | :--- |
| **Onde aplica?** | Em cada interface física. | No fluxo entre zonas (`zone-pair`). |
| **Gerenciamento** | Complexo em redes grandes. | Simples e centralizado por zona. |
| **Desempenho** | Menor (lê linha por linha). | Maior (valida por grupos de funções). |
| **Foco** | IPs de origem/destino específicos. | Isolar departamentos por níveis de confiança. |

---

## 💡 Minha Visão (Resumo NOC)

> Entender a lógica da **Máscara Curinga** e a diferença entre **ACL Clássica** e **ZPF** tirou de vez o peso de decorar comandos soltos. Quando você enxerga que o ZPF agrupa a rede por **níveis de confiança** (Privada, DMZ, Pública) e bloqueia tudo por padrão, a leitura de políticas e o diagnóstico de tráfego travado ficam muito mais claros.
>
> E os estudos de caso de **Firewall** (especialmente ver por que um *Stateless* cai em *IP Spoofing* e como o *Transparente* entra na rede sem trocar um único IP) conectam direto a teoria com as decisões reais de operação e monitoramento no dia a dia.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
