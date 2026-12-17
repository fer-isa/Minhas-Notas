
<div align="center">

<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Leitura%20de%20Servidor%20de%20Logs&fontSize=42&fontColor=FFFFFF&fontAlignY=35&desc=Inspe%C3%A7%C3%A3o%20via%20CLI%2C%20Monitoramento%20em%20Tempo%20Real%20e%20Journalctl%20%7C%20Linux%20e%20Redes&descAlignY=55&descSize=16&descColor=E8B4A0&animation=fadeIn](https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Leitura%20de%20Servidor%20de%20Logs&fontSize=42&fontColor=FFFFFF&fontAlignY=35&desc=Inspe%C3%A7%C3%A3o%20via%20CLI%2C%20Monitoramento%20em%20Tempo%20Real%20e%20Journalctl%20%7C%20Linux%20e%20Redes&descAlignY=55&descSize=16&descColor=E8B4A0&animation=fadeIn)" width="100%" />

<img src="[https://img.shields.io/badge/Linux_Terminal-2D1B2E?style=for-the-badge&logo=gnubash&logoColor=E8B4A0](https://img.shields.io/badge/Linux_Terminal-2D1B2E?style=for-the-badge&logo=gnubash&logoColor=E8B4A0)" />
<img src="[https://img.shields.io/badge/Cisco_NetAcad-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0](https://img.shields.io/badge/Cisco_NetAcad-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0)" />
<img src="[https://img.shields.io/badge/Log_Analysis-2D1B2E?style=for-the-badge&logo=elasticstack&logoColor=E8B4A0](https://img.shields.io/badge/Log_Analysis-2D1B2E?style=for-the-badge&logo=elasticstack&logoColor=E8B4A0)" />
<img src="[https://img.shields.io/badge/Systemd_Journalctl-2D1B2E?style=for-the-badge&logo=linux&logoColor=E8B4A0](https://img.shields.io/badge/Systemd_Journalctl-2D1B2E?style=for-the-badge&logo=linux&logoColor=E8B4A0)" />
<img src="[https://img.shields.io/badge/Troubleshooting_Linux-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0](https://img.shields.io/badge/Troubleshooting_Linux-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0)" />

</div>

<br>

## 🎯 O Objetivo
Dominar as ferramentas fundamentais de linha de comando Linux (`cat`, `more`, `less`, `tail`, `syslog` e `journalctl`) utilizadas na rotina de monitoramento e operações para inspecionar, auditar e acompanhar arquivos de log em tempo real. O laboratório também envolveu a resolução prática de problemas de permissões de usuários em sistemas Linux.

> **🛡️ Visão de Operações e Segurança:**  
> Arquivos de log (*registros*) são a principal fonte de evidências na triagem de falhas e incidentes. Compreender a diferença entre ferramentas estáticas e dinâmicas (como o `tail -f`), bem como navegar na estrutura binária indexada do `journald`, permite identificar anomalias no sistema sem sobrecarregar a memória do servidor.

---

## 🧯 O Desafio: Resolução de Permissões no Ambiente Linux

<details open>
  <summary><b>❌ 1. Conflito de Usuários na VM (Clique para recolher)</b></summary>
  <br>
  <ul>
    <li><b>Cenário:</b> A máquina virtual unificada iniciou com a sessão do usuário <code>cisco</code>.</li>
    <li><b>O problema:</b> Ao tentar acessar <code>/home/analyst/lab.support.files/logstash-tutorial.log</code>, o sistema devolveu o erro <code>Permission denied</code>, pois a pasta pertencia exclusivamente ao usuário <code>analyst</code>.</li>
    <li><b>Tentativa com gravação:</b> O comando <code>echo "..." >> ...</code> exigia permissões de escrita tanto no arquivo quanto no diretório.</li>
  </ul>
</details>

<details open>
  <summary><b>🛠️ 2. Solução e Normalização do Acesso (Clique para recolher)</b></summary>
  <br>
  <p>Alternância para o usuário proprietário do ambiente de análise:</p>

```bash
su analyst
Password: cyberops
