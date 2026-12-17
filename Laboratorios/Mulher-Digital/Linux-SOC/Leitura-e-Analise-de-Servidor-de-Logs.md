<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=An%C3%A1lise%20de%20Logs%20no%20Linux&fontSize=42&fontColor=FFFFFF&fontAlignY=35&desc=Auditoria%20do%20Syslog%2C%20Journalctl%20e%20Monitoramento%20em%20Tempo%20Real%20%7C%20NOC%20e%20SOC&&descAlignY=55&descSize=16&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Linux-2D1B2E?style=for-the-badge&logo=linux&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Cisco_NetAcad-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Syslog_Audit-2D1B2E?style=for-the-badge&logo=gnubash&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Journalctl-2D1B2E?style=for-the-badge&logo=redhat&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/SOC_Fundamentals-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />

</div>

<br>

## 🎯 O Objetivo
Compreender a estrutura, os métodos de inspeção e o monitoramento operacional de arquivos de log (*registros*) em ambientes Linux orientados a operações de Segurança da Informação. O laboratório abrange o uso de utilitários clássicos de linha de comando (`cat`, `more`, `less`, `tail`), a compreensão do ciclo de rotação do serviço `syslog` e a filtragem granular de eventos indexados no subsistema `systemd-journald` através do utilitário `journalctl`.

> **🛡️ Visão de Segurança (SOC):**  
> Arquivos de log constituem a principal fonte de evidências para análise forense, detecção de anomalias e resposta a incidentes. A habilidade de realizar triagens rápidas sem carregar arquivos extensos na memória, monitorar registros em tempo real contra ataques ativos (ex.: tentativas contínuas de autenticação via SSH) e correlacionar eventos temporais com carimbos cronológicos sincronizados (NTP/UTC) é um requisito essencial para analistas de SOC Tier 1 e Tier 2.

---

## 🧯 O Desafio: Sobrecarga Visual em Arquivos Extensos e Limitações Estruturais

<details open>
  <summary><b>❌ 1. Ineficiência do Despejo Contínuo via cat (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Cenário:</b> Leitura de arquivos de log volumosos contendo milhares de linhas operacionais acumuladas.</li>
    <li><b>O problema:</b> A execução de <code>cat</code> despeja todo o fluxo de texto diretamente no terminal sem suporte a paginação ou interrupção. O início do registro se perde devido ao buffer de rolagem da tela, gerando fadiga visual e ocultando vetores iniciais de intrusão.</li>
    <li><b>Resolução prática:</b> Adoção de paginadores interativos (<code>less</code>) para navegação bidirecional e pesquisas por palavras-chave com expressões regulares, reservando o <code>cat</code> apenas para inspeção rápida de arquivos curtos de configuração.</li>
  </ul>
</details>

<details open>
  <summary><b>🛠️ 2. Restrições de Privilégios e Formato Binário do Journald (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Controle de Acesso ao Syslog:</b> O diretório <code>/var/log</code> e arquivos críticos de auditoria pertencem exclusivamente ao usuário <code>root</code> para impedir que agentes não autorizados apaguem rastros de atividade ilícita, exigindo privilégios elevados via <code>sudo</code>.</li>
    <li><b>Leitura de Registros Binários:</b> Diferente do Syslog (texto plano desestruturado), os registros do <code>journald</code> são armazenados em formato binário indexado. A extração exige o uso do <code>journalctl</code>, que viabiliza filtros avançados por serviço, mensagens exclusivas do kernel ou apenas a sessão de inicialização (<i>boot</i>) atual.</li>
  </ul>
</details>

---

## 🔎 Execução Prática e Análise Técnica

<details open>
  <summary><b>📄 1. Avaliação Comparativa de Utilitários de Leitura (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>cat:</b> Execução de <code>cat logstash-tutorial.log</code> comprovando a incapacidade de analisar eventos extensos devido ao despejo imediato de todo o conteúdo.</li>
    <li><b>more:</b> Teste de paginação com <code>more</code>, permitindo avanço por tela (Barra de Espaço) e linha a linha (Enter), porém evidenciando a limitação estrutural de não permitir retorno suave a páginas anteriores.</li>
    <li><b>less:</b> Validação do utilitário ideal para investigação forense estática. Permite rolagem bidirecional fluida através das setas direcionais, navegação por blocos e busca de termos arbitrários através da sintaxe <code>/termo</code>.</li>
    <li><b>tail:</b> Inspeção dos 10 registros finais com <code>tail logstash-tutorial.log</code> para triagem rápida de ocorrências recentes.</li>
  </ul>
</details>

<details open>
  <summary><b>📡 2. Monitoramento em Tempo Real de Eventos Ativos (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Execução em Background:</b> Utilização do parâmetro de rastreamento contínuo no primeiro terminal:</li>
  </ul>
  <pre><code>sudo tail -f /var/log/syslog</code></pre>
  <ul>
    <li><b>Simulação de Incidente:</b> Em um segundo terminal simultâneo, realizou-se a injeção manual de um alerta no subsistema de registro:</li>
  </ul>
  <pre><code>logger "ALERTA SOC: TENTATIVA DE INVASAO DETECTADA!"</code></pre>
  <ul>
    <li><b>Confirmação Operacional:</b> A entrada foi imediatamente projetada na janela de escuta sem necessidade de atualização manual da tela, demonstrando o fluxo aplicado em centrais de monitoramento contra ataques de força bruta ou queda de serviços.</li>
  </ul>
</details>

<details open>
  <summary><b>📊 3. Inspeção do Syslog e Filtragem Cirúrgica com Journalctl (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Auditoria de Syslog Rotacionado:</b> Inspeção de arquivos arquivados através de <code>sudo cat /var/log/syslog.1</code>, validando a preservação do histórico operacional após procedimentos automáticos de limpeza e rotação de disco.</li>
    <li><b>Filtros Avançados via journalctl:</b>
      <ul>
        <li><code>journalctl -k</code>: Triagem de anomalias e erros emitidos unicamente pelo kernel.</li>
        <li><code>journalctl -b</code>: Segmentação de registros gerados exclusivamente durante a sessão de inicialização ativa.</li>
        <li><code>journalctl -u nginx.service --since today</code>: Consulta direcionada aos eventos de um serviço específico dentro de uma janela temporal definida.</li>
        <li><code>journalctl --utc</code>: Padronização da marcação temporal para o horário universal coordenado, garantindo correlação confiável entre diferentes ativos de rede.</li>
      </ul>
    </li>
  </ul>
</details>

---

## 💡 O Que Aprendi na Prática (Conceitos Técnicos)
- **Sincronização Cronológica Obrigatória:** O alinhamento rigoroso de data e hora (via protocolo NTP) em todos os endpoints e servidores é indispensável. Registros com carimbos divergentes inviabilizam a reconstituição da linha do tempo de ataques complexos e a correlação em soluções SIEM.
- **Vigilância Ativa de Ameaças:** O parâmetro `-f` (follow) em comandos de inspeção transforma o terminal em um console de telemetria em tempo real, permitindo a observação imediata de atividades maliciosas no instante em que ocorrem.
- **Syslog vs. Journald:** O Syslog destaca-se pela interoperabilidade em rede e formato legível por humanos, enquanto o Journald oferece integridade de dados e indexação de metadados binários que conferem alta velocidade a investigações forenses.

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
