<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=WLAN%20Security%20Hardening&fontSize=44&fontColor=FFFFFF&fontAlignY=35&desc=Configura%C3%A7%C3%A3o%20de%20WPA2-Personal%20%7C%20SOC%20e%20Packet%20Tracer&descAlignY=55&descSize=18&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Cisco_Packet_Tracer-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/WPA2--Personal-2D1B2E?style=for-the-badge&logo=wi-fi&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Wireless_Security-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/SOC_Fundamentals-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />

</div>

<br>

## 🎯 O Objetivo
Proteger o tráfego e o acesso a uma rede sem fio corporativa em uma pequena empresa utilizando **WPA2 Personal com criptografia AES**, eliminando o perfil de rede aberta. O processo exigiu autenticação inicial no roteador sem fio via navegador, implementação de cifras robustas e reconfiguração do perfil de conexão cliente no laptop.

> **🛡️ Visão de Segurança (SOC):**  
> Redes sem fio sem autenticação ou com protocolos obsoletos (como WEP ou autenticação aberta) permitem interceptação passiva de pacotes de dados e ataques *Man-in-the-Middle* (MitM) sem que o invasor precise de acesso físico às instalações. O *hardening* da WLAN assegura confidencialidade e controle de admissão à rede local.

---

## 🔍 A Metodologia de Troubleshooting Aplicada

Para evitar diagnósticos precipitados, o problema foi abordado em 4 etapas analíticas baseadas no modelo em camadas:

```text
[1. Delimitar Escopo]     --> Falha local no host ou na rede inteira?
[2. Camada Física/Enlace] --> O rádio/Wi-Fi está associado? Há sinal?
[3. Camada de Rede]       --> O IP é válido? Há conflito com o Gateway?
[4. Camada de Aplicação]  --> A resolução DNS e o HTTP respondem?

````

---

## 💡 O Que Aprendi na Prática (Conceitos de Troubleshooting)
- **Ping vs. Tracert no Diagnóstico:** O `ping` é o teste primário de acessibilidade fim a fim (valida se o host responde); o `tracert` detalha salto a salto onde a rota é interrompida.
- **Perigo de IPs Estáticos não Documentados:** Configurar manualmente o mesmo IP do Gateway Padrão paralisa a máquina local e gera riscos de instabilidade na tabela ARP do roteador.
- **Dependência do DNS:** O erro "Host Name Unresolved" em navegadores não significa necessariamente queda do site; na maioria das vezes, indica ausência de conectividade L3 com o resolvedor DNS.
- **Segurança de Gateways:** Manter as credenciais de fábrica (`admin`/`admin`) permite que qualquer estação cabeada altere regras de segurança do roteador, tornando o *hardening* de senhas uma prioridade básica.

---

## 🗺️ Evidências: Validação do Acesso Seguro

<details open>
  <summary><b>✅ 5. Teste final de navegação (Clique para recolher)</b></summary>
  <br>
  <p>Com a associação restabelecida sob cifra WPA2, o <b>Web Browser</b> do laptop foi reaberto com a requisição a <code>www.cisco.pka</code>, obtendo resposta bem-sucedida e validando a comunicação completa fim a fim.</p>
  <div align="center">
    <img src="https://github.com/user-attachments/assets/6148a5b0-4da4-4af3-9fc9-67bf5287e17b" width="800" alt="Evidência do teste final carregando a página www.cisco.pka" />
    <p><i>Acesso autenticado ao servidor Web corporativo após associação sem fio via WPA2-Personal.</i></p>
  </div>
</details>

---

<div align="center">
  <a href="https://github.com/fer-isa/Minhas-Notas/tree/main/Laboratorios/Mulher-Digital">
    <img src="https://img.shields.io/badge/⬅_Voltar_para_Laboratórios_Mulher_Digital-2D1B2E?style=for-the-badge&logo=github&logoColor=E8B4A0" />
  </a>
</div>

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6B4263,50:4A2C4A,100:2D1B2E&height=120&section=footer&animation=fadeIn" width="100%" />

</div>
