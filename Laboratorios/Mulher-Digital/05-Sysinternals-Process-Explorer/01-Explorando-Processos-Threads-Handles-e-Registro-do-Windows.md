<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Processos%2C%20Threads%20e%20Registro&fontSize=40&fontColor=FFFFFF&fontAlignY=35&desc=Sysinternals%20Suite%2C%20Process%20Explorer%2C%20Handles%20e%20Regedit%20%7C%20NOC%20e%20SOC&descAlignY=55&descSize=16&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Windows_11-2D1B2E?style=for-the-badge&logo=windows11&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Cisco_NetAcad-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Sysinternals_Suite-2D1B2E?style=for-the-badge&logo=microsoft&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/VirusTotal_API-2D1B2E?style=for-the-badge&logo=virustotal&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/NOC_e_SOC-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />

</div>

<br>

## 🎯 O Objetivo
Explorar a arquitetura interna do sistema operacional Windows utilizando ferramentas analíticas avançadas da suite Microsoft Sysinternals (`procexp.exe`) e o editor de registro nativo (`regedit.exe`). O laboratório foca na identificação de árvores de processos (relação pai-filho), inspeção de métricas de desempenho e permissões de segurança, rastreamento de descritores de sistema (*handles*) e auditoria de configurações persistentes do usuário.

> **🛡️ Visão de Segurança (SOC) e Monitoramento (NOC):**  
> O monitoramento de processos em endpoints baseia-se na observação contínua de desvios no comportamento padrão. Analistas de SOC e NOC utilizam árvores de processos para detectar injeções de código (*Process Hollowing/Injection*), privilégios de execução anômalos (*Token Impersonation*), chaves de persistência no Registro (*Run Keys*) e consumo excessivo de recursos. A integração direta com o VirusTotal acelera a validação de binários legítimos contra assinaturas maliciosas.

---

## 🧯 O Desafio: Rastreamento de Processos e Validação de Reputação

<details open>
  <summary><b>❌ 1. Identificação Visual e Associação de Janelas (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Cenário:</b> Identificar quais processos ativos no modo de usuário correspondiam às janelas visíveis na tela.</li>
    <li><b>O problema:</b> A ferramenta da mira de arrasto (<i>Find Window's Process</i>) pode sofrer restrições de foco ou permissões quando direcionada a navegadores modernos com múltiplos processos em sandbox.</li>
    <li><b>Resolução prática:</b> Utilização do filtro contextual <code>&lt;Filter by name&gt;</code> no Process Explorer para isolar a árvore hierárquica completa do navegador (processo principal de renderização e filhos dedicados a abas/extensões).</li>
  </ul>
</details>

<details open>
  <summary><b>🛠️ 2. Integração e Verificação no VirusTotal (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li>Durante a inspeção do processo de sistema <code>conhost.exe</code> (Console Window Host), utilizou-se a funcionalidade nativa do Process Explorer para submissão direta do hash do binário à base de inteligência do VirusTotal.</li>
    <li>Após aceitação dos Termos de Serviço da API, o Process Explorer retornou com sucesso a pontuação de reputação (<code>0/76</code>), atestando a integridade e autenticidade da imagem de sistema da Microsoft.</li>
  </ul>
</details>

---

## 🔎 Execução Prática e Análise Técnica

<details open>
  <summary><b>🌳 1. Árvore de Processos e Encerramento em Cascata (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Processos Pai vs. Filho:</b> Ao executar o Prompt de Comando (<code>cmd.exe</code>), este opera como processo filho do <code>explorer.exe</code>. Quando um comando como <code>ping -t 8.8.8.8</code> é iniciado, o <code>cmd.exe</code> gera dinamicamente um novo processo filho temporário denominado <code>PING.EXE</code>.</li>
    <li><b>Destruição de Sessão:</b> O encerramento forçado (<code>Kill Process</code>) aplicado ao processo pai encerra imediatamente todas as dependências e processos filhos associados (como o fechamento imediato da janela do navegador ou a terminação em cascata do <code>conhost.exe</code>).</li>
  </ul>
</details>

<details open>
  <summary><b>🧵 2. Auditoria de Desempenho, Permissões e Handles (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Propriedades de Execução (Performance):</b> Monitoramento detalhado de ciclos de clock, tempo de execução em modo Kernel vs. Modo Usuário, alocação de memória virtual e paginação (*Page Faults*).</li>
    <li><b>Identidade e Privilégios (Security):</b> Inspeção dos identificadores de segurança (SID), grupos de pertencimento do usuário e privilégios do token (como <code>SeChangeNotifyPrivilege</code>), essenciais para validar o nível de integridade do processo.</li>
    <li><b>Handles (Descritores de Kernel):</b> Acessados através do modo <i>Lower Pane View</i> (<code>Ctrl + H</code>). Como as aplicações em modo de usuário não podem acessar diretamente os recursos de baixo nível, o Windows fornece <i>handles</i> que atuam como ponteiros seguros para arquivos no disco (<code>File</code>), chaves do registro (<code>Key</code>), seções de memória (<code>Section</code>) e portas de comunicação assíncronas (<code>ALPC Port</code>).</li>
  </ul>
</details>

<details open>
  <summary><b>🗄️ 3. Estrutura e Modificação do Registro do Windows (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Navegação Estrutural:</b> Acesso à chave de configuração da área de trabalho:</li>
  </ul>
  <pre><code>HKEY_CURRENT_USER\Control Panel\Desktop</code></pre>
  <ul>
    <li><b>Alteração de Parâmetro:</b> Modificação do valor <code>CursorBlinkRate</code> (tipo <code>REG_SZ</code>) do padrão de <code>530</code> milissegundos para <code>200</code> milissegundos para ajuste manual da taxa de intermitência do cursor.</li>
    <li><b>Segregação de Privilégios:</b> Confirmação prática de que alterações no ramo <code>HKEY_CURRENT_USER</code> (HKCU) isolam-se estritamente ao usuário com sessão iniciada, enquanto diretivas globais de sistema residem sob <code>HKEY_LOCAL_MACHINE</code> (HKLM).</li>
  </ul>
</details>

---

## 💡 O Que Aprendi na Prática (Conceitos Técnicos)
- **Isolamento de Memória (User Mode vs. Kernel Mode):** A razão pela qual os processos dependem de *handles* é a proteção do sistema operacional. Um processo comum nunca toca o hardware diretamente; ele solicita ao kernel permissão para ler um objeto, e o kernel devolve um identificador controlado.
- **Detecção de Anomalias em Monitoramento:** A hierarquia de processos é uma das primeiras fontes de análise contra ameaças e falhas. Se um processo de sistema como <code>svchost.exe</code> ou <code>conhost.exe</code> surgir fora da sua árvore legítima (ou for iniciado por um processo não usual), trata-se de um forte indício de execução maliciosa ou anômala.
- **Reputação Automatizada via EDR/Sysinternals:** A capacidade de cruzar hashes de binários em execução com o VirusTotal diretamente da ferramenta de triagem reduz drasticamente o tempo de contenção de ameaças (*Mean Time to Respond*).

---

## 🗺️ Evidências da Execução no Sistema

<details open>
  <summary><b>1. Inicialização do Process Explorer e Mapeamento de Processos (Clique para recolher)</b></summary>
  <br>
  <div align="center">
    <img width="750" alt="Evidência 1 - Interface Inicial do Process Explorer" src="https://github.com/user-attachments/assets/df0cbc74-f133-4998-893b-aca4f511228a" />
    <p><i>Execução do <code>procexp.exe</code> exibindo a árvore de processos do Windows, colunas de monitorização e divisão por cores.</i></p>
  </div>
</details>

<details open>
  <summary><b>2. Filtragem e Análise de Processos em Sandbox do Navegador (Clique para recolher)</b></summary>
  <br>
  <div align="center">
    <img width="750" alt="Evidência 2 - Isolamento de Processos do Chrome via Filtro" src="https://github.com/user-attachments/assets/80a9d21e-b7cb-4597-bde8-ecb597fcd0d9" />
    <p><i>Utilização do filtro contextual para isolar o processo pai e subprocessos do <code>chrome.exe</code> antes do encerramento forçado.</i></p>
  </div>
</details>

<details open>
  <summary><b>3. Rastreio da Árvore de Linha de Comandos (cmd.exe) (Clique para recolher)</b></summary>
  <br>
  <div align="center">
    <img width="750" alt="Evidência 3 - Identificação do cmd.exe no Process Explorer" src="https://github.com/user-attachments/assets/6c24311e-9346-405e-bd2b-7b78d5ce3c83" />
    <p><i>Localização do processador de comandos <code>cmd.exe</code> com seu PID e propriedades de consumo de memória.</i></p>
  </div>
</details>

<details open>
  <summary><b>4. Consulta ao VirusTotal e Inspeção de Handles do Kernel (Clique para recolher)</b></summary>
  <br>
  <div align="center">
    <img width="750" alt="Evidência 4 - Verificação VirusTotal e Painel Inferior de Handles" src="https://github.com/user-attachments/assets/5b80a1e7-6b7f-493e-867d-6f5fa4d86823" />
    <p><i>Verificação com pontuação <code>0/76</code> no VirusTotal para o <code>conhost.exe</code> e inspeção de arquivos, portas e chaves de registro abertas via painel de Handles.</i></p>
  </div>
</details>

<details open>
  <summary><b>5. Auditoria de Propriedades de Execução (Performance e Segurança) (Clique para recolher)</b></summary>
  <br>
  <div align="center">
    <img width="480" alt="Evidência 5 - Propriedades de Performance do conhost.exe" src="https://github.com/user-attachments/assets/12838cda-ce63-4c12-88fa-ba96930e05d5" />
    <p><i>Janela de propriedades do <code>conhost.exe</code> exibindo métricas de performance e uso de memória física/virtual.</i></p>
  </div>
</details>

<details open>
  <summary><b>6. Navegação e Modificação no Editor do Registro (regedit.exe) (Clique para recolher)</b></summary>
  <br>
  <div align="center">
    <img width="750" alt="Evidência 6A - Navegação na chave HKCU Control Panel Desktop" src="https://github.com/user-attachments/assets/04a0a2c5-899b-4adc-95f6-e8627e66bd52" />
    <br><br>
    <img width="500" alt="Evidência 6B - Alteração do valor CursorBlinkRate para 200" src="https://github.com/user-attachments/assets/124a7e2a-f85a-4f48-9c42-cff16e4f297e" />
    <p><i>Acesso ao hive <code>HKEY_CURRENT_USER\Control Panel\Desktop</code> e modificação manual do parâmetro <code>CursorBlinkRate</code> para 200 ms.</i></p>
  </div>
</details>

---

## 📚 Referência Técnica: Roteiro Oficial do Laboratório (Cisco NetAcad)
> ℹ️ Esta seção resume o roteiro oficial "Laboratório - Explorando Processos, Threads, Handles e Registro do Windows" e serve como **referência técnica**, não como relato do que foi executado.

<details>
  <summary><b>📋 Resumo do Roteiro Oficial (Clique para expandir)</b></summary>
  <br>
  <ul>
    <li><b>Parte 1: Explorando Processos:</b> Download da suite Sysinternals, identificação de processos com a ferramenta de mira, terminação forçada de processos e observação da criação de subprocessos (<code>cmd.exe</code> gerando <code>PING.EXE</code>).</li>
    <li><b>Parte 2: Explorando Threads e Handles:</b> Consulta das propriedades de execução de tópicos (<i>Threads</i>), submissão de binários ao VirusTotal e visualização em painel duplo de descritores de sistema (<i>Handles</i>) associados a arquivos e memória.</li>
    <li><b>Parte 3: Explorando o Registro do Windows:</b> Navegação estrutural nas seções do Registro (<i>Hives</i>) com o <code>regedit.exe</code> e modificação manual do valor de intermitência do cursor em <code>HKEY_CURRENT_USER</code>.</li>
  </ul>
</details>

---

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Laboratorios/Mulher-Digital/01-Cybersecurity-LabVM-Workstation">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_LabVM_Workstation-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=120&section=footer&animation=fadeIn" width="100%" />

</div>
