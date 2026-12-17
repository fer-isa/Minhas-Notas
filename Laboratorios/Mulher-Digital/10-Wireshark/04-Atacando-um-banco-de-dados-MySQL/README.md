<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=Ataque%20SQL%20Injection%20no%20Wireshark&fontSize=40&fontColor=FFFFFF&fontAlignY=35&desc=An%C3%A1lise%20Forense%20de%20PCAP%2C%20Extra%C3%A7%C3%A3o%20e%20Quebra%20de%20Hashes%20%7C%20SOC%20N1&descAlignY=55&descSize=16&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Wireshark-2D1B2E?style=for-the-badge&logo=wireshark&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Cisco_NetAcad-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/PCAP_Analysis-2D1B2E?style=for-the-badge&logo=wireshark&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/SQL_Injection-2D1B2E?style=for-the-badge&logo=mysql&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/CrackStation-2D1B2E?style=for-the-badge&logo=keycdn&logoColor=E8B4A0" />

</div>

<br>

## 🎯 O Objetivo
Investigar uma captura de tráfego de rede (`SQL_Lab.pcap`) no **Wireshark** para reconstruir as fases de um ataque real de Injeção de SQL (*SQLi*) contra um banco de dados MySQL. Em vez de realizar o ataque, o papel desempenhado foi o de analista de SOC: inspecionar o fluxo HTTP pacote a pacote, identificar os vetores de exploração, analisar os dados exfiltrados da tabela de usuários e realizar a quebra dos hashes de senha obtidos.

> **🛡️ Visão de Segurança (SOC):**  
> Um ataque de SQL Injection raramente acontece em um único disparo. Ele segue uma sequência lógica de reconhecimento: teste de vulnerabilidade (`1=1`), coleta de metadados (versão e usuário do banco de dados), enumeração do esquema (`information_schema`) e extração de credenciais. Identificar essa cadência nos fluxos TCP/HTTP é fundamental para determinar o impacto e a gravidade de um incidente de segurança.

---

## 🧯 Investigação Passo a Passo (Análise do PCAP)

<details open>
<summary><b>🌐 1. Identificação dos Endereços IP Envolvidos (Clique para recolher)</b></summary>

- **Arquivo analisado:** `/home/analyst/lab.support.files/SQL_Lab.pcap` (duração de 441 segundos de ataque).
- **Endereço IP de Origem (Atacante):** `10.0.2.4`.
- **Endereço IP de Destino (Servidor Web / BD):** `10.0.2.15`.

</details>

<br>

<details open>
<summary><b>🔍 2. Reconhecimento e Mapeamento do Banco de Dados (Clique para recolher)</b></summary>

- **Pacote 13 (Teste de Injeção):** O invasor inseriu a condição booleana `1=1` em uma requisição `HTTP GET`. Como o servidor retornou registros válidos em vez de erro de sintaxe, a vulnerabilidade ficou confirmada.
- **Pacote 19 (Usuário e Banco):** Execução de `1' or 1=1 union select database(), user() #` revelando o banco de dados `dvwa` sob a conta `root@localhost`.
- **Pacote 22 (Identificação do SGBD):** Execução de `1' or 1=1 union select null, version() #`. Identificada a versão **MySQL 5.7.12** (`5.7.12-0ubuntu1.1`).
- **Pacote 25 (Enumeração de Tabelas):** O atacante consultou o `INFORMATION_SCHEMA.tables` e filtrou especificamente por `WHERE table_name='users'` para obter apenas as colunas da tabela de credenciais.

</details>

<br>

<details open>
<summary><b>🔑 3. Exfiltração e Quebra de Credenciais (Pacote 28) (Clique para recolher)</b></summary>

No **Pacote 28**, ao seguir o fluxo HTTP (*Follow - HTTP Stream*), o comando `1' or 1=1 union select user, password from users#` despejou usuários e hashes MD5 de senhas:

- **Registro Localizado:** `First name: 1337 | Surname: 8d3533d75ae2c3966d7e0d4fcc69216b`.
- **Usuário associado ao hash:** `1337`.
- **Quebra do Hash (CrackStation):** A submissão do hash MD5 revelou a senha em texto claro: **`charley`**.

</details>

---

## 💡 O Que Aprendi na Prática (Conceitos Técnicos)
- **Reconstrução Forense com Wireshark:** O recurso *Follow HTTP Stream* é essencial para analisar o payload da camada de aplicação exatamente como o servidor web e o usuário visualizaram.
- **Risco de Funções de Resumo Fracas:** O banco de dados armazenava senhas com hash MD5 simples e sem *salt*, permitindo a recuperação rápida da senha através de tabelas arco-íris (*rainbow tables*).
- **Mitigação e Defesa em Profundidade:**
  1. Utilização de **consultas parametrizadas** (*Prepared Statements* / *Stored Procedures*), separando instruções de código dos dados de entrada.
  2. Implementação de validação rigorosa de entradas (*Input Validation*) associada a um Firewall de Aplicações Web (**WAF**) e aplicação do princípio do menor privilégio no banco de dados.

---

## 🗺️ Evidências da Investigação

<details open>
<summary><b>📸 Captura do Fluxo HTTP no Pacote 28 (Clique para recolher)</b></summary>

Visualização das credenciais exfiltradas via `UNION SELECT` com o hash MD5 identificado na mesma linha do usuário correspondente:

![Evidência Wireshark - Exfiltração do hash do usuário 1337](https://github.com/user-attachments/assets/b4bbfdf8-12ae-4713-9762-b72c1171def7)

*Janela do Wireshark exibindo a resposta do servidor com o usuário `1337` e o hash `8d3533d75ae2c3966d7e0d4fcc69216b`.*

</details>

---

## 📚 Referência Técnica: Roteiro Oficial do Laboratório (Cisco NetAcad)
> ℹ️ Esta seção resume o guia oficial "Laboratório - Atacando um banco de dados MySQL" e serve como **referência técnica**, não como relato do que foi executado.

<details>
<summary><b>📋 Resumo do Roteiro Oficial (Clique para expandir)</b></summary>

- **Parte 1:** Carregamento do arquivo `SQL_Lab.pcap` e mapeamento inicial dos IPs `10.0.2.4` e `10.0.2.15`.
- **Parte 2:** Análise da requisição `HTTP GET` na linha 13 contendo o teste booleano `1=1`.
- **Parte 3 e 4:** Inspeção dos pacotes 19 e 22 para obtenção do usuário ativo e versão do MySQL (5.7.12).
- **Parte 5 e 6:** Mapeamento estrutural das tabelas e extração dos registros de senhas criptografadas.

</details>

<br>

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Laboratorios/Mulher-Digital">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_Laboratórios_Mulher_Digital-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=120&section=footer&animation=fadeIn" width="100%" />

</div>
