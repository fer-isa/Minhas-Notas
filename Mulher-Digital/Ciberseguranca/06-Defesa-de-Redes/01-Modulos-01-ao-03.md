<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Defesa%20de%20Rede&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulos%201%20ao%203%20%7C%20Defesa%20em%20Profundidade%20e%20Controle%20de%20Acesso&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Defesa_e_AAA-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
A base estratégica de como defender uma rede corporativa: da identificação de ativos e vulnerabilidades às estratégias de defesa em profundidade (**Cebola** vs. **Alcachofra**), segurança física, integridade com *Checksum/Hash*, segmentação com **VLANs e DMZ**, **Zero Trust** e a arquitetura **AAA**.

---

## 📝 A "Rede de Papel" (Entendendo a Lógica)

### 1. Tríade Fundamental e Ciclo de Vida dos Ativos
- **Ativo (Valor):** Tudo o que precisa de proteção (servidores, roteadores, computadores, dados e usuários).
- **Vulnerabilidade (Fraqueza):** Brecha no sistema, código ou arquitetura.
- **Ameaça (Perigo):** Quem ou o que pode causar dano (atacante, malware, erro operacional ou desastre físico).
- **Exploit:** A ferramenta ou código usado para explorar uma vulnerabilidade ativa.
- **5 Fases do Ciclo de Vida do Ativo:** `1. Aquisição` ➔ `2. Implantação` ➔ `3. Utilização` ➔ `4. Manutenção` ➔ `5. Eliminação` (descarte seguro).
- **Padronização e Baseline:** Definir hardware/software suportados reduz custos e agiliza reposições; a **Linha de Base (*Baseline*)** é o modelo padrão e seguro replicado nos equipamentos.

### 2. Duas Analogias de Defesa
- 🧅 **A Cebola de Segurança (Defesa em Profundidade):** Foco no perímetro tradicional. O invasor precisa atravessar barreiras em camadas de fora para dentro:
  `Firewall` ➔ `IPS` ➔ `Filtragem de Conteúdo` ➔ `Autenticação / AAA` ➔ `Hardening (Dispositivos Endurecidos)`.
- 🌿 **A Alcachofra de Segurança (Ataque Moderno):** Em ambientes com nuvem e mobilidade, o atacante não descasca tudo — ele remove "folhas" expostas (apps Web, senhas fracas, bancos de dados ou saturação de buffer) para chegar direto aos dados.

### 3. Os 5 Pilares da Defesa
`Sobreposição` (múltiplas barreiras) · `Limitação` (controle de acesso) · `Diversidade` (tecnologias diferentes) · `Ofuscação` (esconder pontos críticos) · `Simplicidade` (facilitar a administração).

---

## ⚙️ A Prática (Blindagem e Controle de Acesso)

### 1. Segurança Física, Integridade e Acesso Remoto
- **Segurança Física e Racks:** Controle rigoroso de acesso à sala de servidores/racks metálicos para mitigar água, poeira, superaquecimento, fogo e quedas de energia.
- **Checksum vs. Hash:**
  - *Checksum:* Soma simples de bits (hardware/cabos/Wi-Fi) para detectar erros **acidentais** de transmissão.
  - *Hash:* Algoritmo complexo de via única (downloads, assinaturas digitais, senhas) para detectar alterações **maliciosas**.
- **Telnet vs. SSH/SCP:**
  - `Telnet (TCP 23)`: Inseguro, envia tudo em texto claro.
  - `SSH (TCP 22)`: Acesso remoto seguro e criptografado.
  - `SCP`: Transferência segura de arquivos "pegando carona" no SSH.
- **Segmentação e Redundância:** **VLANs** isolam departamentos (ex: RH) logicamente; a **DMZ** isola servidores públicos (Web/E-mail) da rede interna; **Replicação Síncrona** (tempo real), **Assíncrona** (agendada) e **Point-in-time** (foto histórica) garantem recuperação.

### 2. Zero Trust e Modelos de Controle de Acesso
- **Zero Trust (Confiança Zero):** *"Nunca confie, sempre verifique"* — controle contínuo focado em 3 pilares: força de trabalho, cargas de trabalho e local de trabalho.
- **Privilégio Mínimo:** Dar apenas o acesso estritamente necessário para a função, evitando **Escalação de Privilégios**.

| Modelo | Quem manda? | Exemplo Prático |
| :--- | :--- | :--- |
| **DAC** *(Discricionário)* | O dono do arquivo | Você cria uma pasta e escolhe quem pode ler ou editar. |
| **MAC** *(Obrigatório)* | O nível de sigilo | Sem classificação "secreta", o sistema bloqueia o acesso. |
| **RBAC** *(Funções/Papéis)* | O cargo/departamento | RH acessa salários; Marketing não. |
| **ABAC** *(Atributos)* | O contexto atual | Liberar só se estiver no notebook corporativo e no Wi-Fi interno. |
| **Rule-BAC** *(Regras)* | Filtros do Firewall | Regra rígida bloqueando redes sociais no expediente. |
| **TAC** *(Tempo)* | A janela de horário | Crachá/login ativo só de segunda a sexta, das 08h às 18h. |

### 3. A Arquitetura AAA (Espinha Dorsal do Acesso)
- **A — Autenticação (*Authentication*):** *Quem é você?* (login/senha, biometria).
- **A — Autorização (*Authorization*):** *O que você pode fazer?* (ler, editar, excluir).
- **A — Contabilização (*Accounting*):** *O que você fez?* (logs de auditoria da sessão do início ao fim).

---

## 💡 Minha Visão (Resumo NOC)

> As analogias da **Cebola** e da **Alcachofra** deixam muito claro como a segurança mudou: não basta mais trancar só a porta da frente (o firewall de borda), porque dispositivos remotos e aplicações Web criam atalhos diretos para dentro da rede.
>
> Na rotina de operação e monitoramento, entender o **ciclo de vida dos ativos**, a **segmentação por VLAN/DMZ** e a tríade **AAA** faz toda a diferença — principalmente quando precisamos rastrear nos logs de *Accounting* quem acessou o quê, quando e a partir de onde, mantendo o ambiente estável e seguro.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
