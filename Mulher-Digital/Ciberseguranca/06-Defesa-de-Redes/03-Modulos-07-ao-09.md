<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Defesa%20de%20Rede&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulos%207%20ao%209%20%7C%20Nuvem%2C%20Criptografia%20e%20Monitoramento&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Nuvem_e_Criptografia-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
Como proteger dados na nuvem, validar integridade com criptografia e hash, blindar senhas contra força bruta e manter a visibilidade da rede com a dupla inseparável **Syslog** e **NTP**.

---

## 📝 A "Rede de Papel" (Entendendo a Lógica)

### 1. Segurança em Nuvem: Responsabilidade Compartilhada
A divisão entre o que o provedor (**CSP**) cuida e o que o **cliente** precisa proteger muda conforme o modelo:

| Modelo | O que o Provedor (CSP) gerencia | O que o Cliente gerencia |
| :--- | :--- | :--- |
| **No Local (*On-Premises*)** | Nada (infraestrutura própria). | **Tudo** (físico e lógico). |
| **IaaS** *(Infraestrutura)* | Hardware físico. | Sistema Operacional, redes virtuais e dados. |
| **PaaS** *(Plataforma)* | Hardware, rede e SO. | Código da aplicação e dados. |
| **SaaS** *(Software)* | Aplicativo pronto, código, rede, SO e hardware. | **Apenas os seus dados.** |

### 2. Os 3 Estados dos Dados
- 💾 **Em Repouso (*Data at Rest*):** Guardado em HDs/SSDs (local ou nuvem). *Proteção principal:* criptografia de disco.
- 🌐 **Em Trânsito (*Data in Transit*):** Trafegando pelos cabos, Wi-Fi e links. *Proteção principal:* HTTPS e VPNs.
- ⚙️ **Em Processamento (*Data in Process*):** Ativo na memória RAM e CPU naquele instante. *Proteção principal:* isolamento de processos do SO.

> **Codificação Segura:** Como o código da aplicação é sempre responsabilidade do cliente, técnicas como **Stored Procedures** (contra SQL Injection), **Ofuscação** (embaralhar o código) e **Reutilização de SDKs confiáveis** ajudam a fechar brechas na origem.

---

## ⚙️ A Prática (Criptografia, Hashes e Monitoramento)

### 1. Criptografia (Mão Dupla) vs. Hash (Mão Única)
- 🔐 **Criptografia (Confidencialidade):** Exige chave para cifrar e decifrar.
  - *Simétrica:* mesma chave para trancar e destravar.
  - *Assimétrica:* chave pública para trancar e chave privada para destravar.
- 🧾 **Hash (Integridade):** Gera um "PIN" matemático único para comprovar que o dado não foi alterado.
  - `MD5` (128 bits) — antigo e inseguro (sofre colisões).
  - `SHA-1` (160 bits) — obsoleto e quebrado.
  - `SHA-2 / SHA-256` (256+ bits) — **padrão atual seguro**.

### 2. Defesa de Senhas no Sistema Operacional
- 🧂 **Salting (CSPRNG):** Mistura caracteres aleatórios à senha antes de gerar o hash. Assim, senhas iguais geram hashes completamente diferentes.
- ⏳ **Key Stretching (Alongamento de Chave):** Loop matemático que deixa o cálculo de login alguns milissegundos mais lento — imperceptível para o usuário, mas suficiente para travar ataques de força bruta.

### 3. Syslog & NTP: A Dupla Inseparável

| Protocolo | Porta Oficial | Função Prática | Principal Risco |
| :--- | :---: | :--- | :--- |
| **Syslog** *(O Diário de Bordo)* | **UDP 514** | Centraliza logs, erros e alertas de roteadores, switches e firewalls em um único servidor. | Invasores tentam apagá-lo para ocultar rastros. *(Evolução segura: `syslog-ng` com criptografia).* |
| **NTP** *(O Relógio Oficial)* | **UDP 123** | Sincroniza data e hora exatas de todos os ativos via fonte confiável (*Stratum*). | Adulteração para DDoS ou bagunçar a linha do tempo na auditoria. |

> **Por que não vivem um sem o outro?** O **Syslog** registra *o que* aconteceu; o **NTP** garante *quando* aconteceu. Sem relógios sincronizados, correlacionar incidentes em uma investigação vira um quebra-cabeça sem ordem.

---

## 💡 Minha Visão (Resumo NOC)

> Juntar **Responsabilidade Compartilhada**, **Criptografia vs. Hash** e a dupla **Syslog + NTP** fecha uma base essencial para quem acompanha a operação no dia a dia. Na rotina do NOC, confiar na linha do tempo dos logs (NTP) e saber que os eventos estão centralizados (Syslog) é o que permite diagnosticar falhas e responder a incidentes com velocidade e precisão.
>
> E entender na prática por que `SHA-256`, **Salting** e **Key Stretching** existem tira aquele ar misterioso da criptografia e mostra como o próprio sistema operacional protege credenciais por padrão.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
