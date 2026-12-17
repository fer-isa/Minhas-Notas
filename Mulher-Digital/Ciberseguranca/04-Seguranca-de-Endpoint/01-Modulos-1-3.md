<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Seguran%C3%A7a%20de%20Endpoint&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=M%C3%B3dulos%201%20ao%203%20%7C%20Forma%C3%A7%C3%A3o%20Mulher%20Digital&descAlignY=55&descSize=20&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Academy-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Amea%C3%A7as_e_Portas-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Trilha_Mulher_Digital-2D1B2E?style=for-the-badge&logo=gitbook&logoColor=E8B4A0" />

</div>

<br>

## 📌 Visão Geral
Um guia direto sobre como identificar ameaças que miram os dispositivos finais (endpoints) e os próprios usuários, além de entender a lógica real por trás das portas TCP/UDP em serviços essenciais como FTP, DHCP e DNS.

---

## 📝 A "Rede de Papel" (Entendendo a Lógica)

### 1. Ameaças e Perfis de Ataque
- 🧑‍💼 **Ameaça Interna (*Insider Threat*):** Parte de quem já tem acesso legítimo. Pode ser **Malicioso** (rouba/sabota de propósito), **Negligente** (erra por descuido, como clicar em phishing) ou **Infiltrado** (teve a conta roubada por um invasor).
- 👀 **Shoulder Surfing (Surf de Ombro):** Espiar a tela ou o teclado de alguém em local público. Mitigado com filtro de privacidade, conscientização e MFA.
- 🎭 **Falsificação de Identidade (*Impersonation*):** Criar um perfil falso (ex: recrutadora no LinkedIn) para ganhar confiança e aplicar golpes.
- 🐋 **Whaling:** Uma forma de *phishing* altamente direcionada a alvos de alto valor (executivos, diretores ou financeiro).

### 2. Extra / Complemento CCST: Atores de Ameaça e Defesa de Endpoint
- **Atores de Ameaça:** Além de ameaças internas, há os **Script Kiddies** (usam ferramentas prontas sem conhecimento profundo), **Cibercriminosos** (foco financeiro), **Hacktivistas** (motivação política/social) e **Estados-Nação** (espionagem ou sabotagem patrocinada).
- **Antivírus Tradicional vs. EDR:** O antivírus comum busca assinaturas conhecidas. O **EDR** (*Endpoint Detection and Response*) monitora o comportamento em tempo real para detectar e responder a ameaças mais silenciosas.

### 3. Por que o Endpoint Vira Porta de Entrada?
Quando um usuário instala um programa qualquer com conta de administrador, um malware (como Cavalo de Troia ou Spyware) pode entrar na rede de forma silenciosa.
- **3 controles básicos:** Remover direitos de administrador local, usar lista de permissões de aplicativos (*allowlisting*) e implantar EDR.
- **Segmentação salva o dia:** Em uma rede hierárquica com VLANs, o ataque entra na **Camada de Acesso**, mas é bloqueado na **Camada de Distribuição** antes de atingir o núcleo (*Core*).

---

## ⚙️ A Prática (Portas e Leitura de Cenários)

Não basta decorar o número da porta — é preciso entender **o que está acontecendo** na comunicação:

| Serviço | Portas / Transporte | A Lógica Prática |
| :--- | :--- | :--- |
| **FTP** | `20` e `21` (**TCP**) | **Duas portas, duas funções:** Porta `21` (controle/comandos/login) e Porta `20` (transferência dos dados). Usa TCP para não corromper arquivos. |
| **DHCP** | `67` e `68` (**UDP**) | **Duas portas, dois participantes:** Porta `67` (servidor recebe pedidos) e Porta `68` (cliente recebe respostas). Segue o processo **D.O.R.A.** (*Discover, Offer, Request, Acknowledge*). |
| **DNS** | `53` (**UDP** ou **TCP**) | **Uma porta, dois transportes:** Usa **UDP 53** para consultas rápidas no dia a dia e **TCP 53** em tarefas pesadas (sincronização/cópia de tabelas entre servidores DNS). |

---

## 💡 Minha Visão (Resumo NOC)

> O grande "clique" desse módulo foi parar de decorar portas como uma lista solta e passar a ler o **contexto da comunicação**. Saber que o DHCP usa UDP nas portas 67/68 em broadcast porque a máquina ainda não tem IP — e que o DNS troca de UDP para TCP quando precisa sincronizar tabelas — deixa o monitoramento e o *troubleshooting* muito mais lógicos.
>
> Além disso, entender que uma falha no endpoint (como privilégio de administrador desnecessário) pode virar ponto de entrada para um incidente inteiro mostra na prática por que **Privilégio Mínimo**, **segmentação por VLANs** e **EDR** trabalham juntos para manter a operação segura e disponível.

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Mulher-Digital/Ciberseguranca">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_%C3%8Dndice_de_Ciberseguran%C3%A7a-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=100&section=footer" width="100%" />
