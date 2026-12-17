<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2D1B2E,50:4A2C4A,100:6B4263&height=220&section=header&text=ARP%20no%20Wireshark&fontSize=50&fontColor=FFFFFF&fontAlignY=35&desc=An%C3%A1lise%20de%20Tr%C3%A1fego%20e%20Protocolo%20ARP%20%7C%20NOC%20e%20SOC&descAlignY=55&descSize=18&descColor=E8B4A0&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Wireshark-2D1B2E?style=for-the-badge&logo=wireshark&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/ARP-2D1B2E?style=for-the-badge&logo=cisco&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/Network_Analysis-2D1B2E?style=for-the-badge&logo=wireshark&logoColor=E8B4A0" />
<img src="https://img.shields.io/badge/NOC_%26_SOC-2D1B2E?style=for-the-badge&logo=shield&logoColor=E8B4A0" />

</div>

<br>

## 🎯 O Objetivo

Neste laboratório, explorei o Wireshark para observar o tráfego da minha própria rede Wi-Fi.

O foco foi utilizar o filtro `arp` para visualizar mensagens do protocolo ARP e entender melhor a relação entre endereços IP e MAC.

> **🌐 Visão de Redes e Monitoramento (NOC):**  
> Entender como o protocolo ARP funciona na prática ajuda a diagnosticar falhas de conectividade na rede local, identificar conflitos de IP e validar a tabela `arp -a` quando um host não consegue se comunicar com o gateway ou com outros dispositivos da LAN.
>
> **🛡️ Visão de Segurança (SOC):**  
> Usar filtros como `arp` no Wireshark ajuda a encontrar informações específicas em meio a um grande volume de tráfego — base essencial para investigar anomalias na rede local, como tentativas de *ARP Spoofing* (envenenamento de ARP).

---

## 🔍 Analisando o Tráfego ARP

Após iniciar a captura no Wireshark, uma grande quantidade de pacotes começou a aparecer.

Para visualizar apenas o tráfego relacionado ao protocolo que estava estudando, utilizei o filtro:

<pre><code>arp</code></pre>

![Captura realizada na interface Wi-Fi com o filtro ARP aplicado](https://github.com/user-attachments/assets/f6c77dde-ac3a-4f5b-bab6-4ff699f5b5ca)

*Captura realizada na interface Wi-Fi com o filtro ARP aplicado.*

Na captura, pude observar mensagens como:

<pre><code>Who has 192.168.15.11? Tell 192.168.15.1</code></pre>

---

## 💡 O Que Aprendi na Prática

- **ARP:** Comecei a entender que o protocolo ajuda a relacionar um endereço IP com um endereço físico (MAC) dentro da rede local.
- **Broadcast:** Observei solicitações ARP sendo enviadas para Broadcast enquanto um dispositivo procurava descobrir o endereço MAC relacionado a um IP.
- **Filtros:** Utilizar `arp` me ajudou a reduzir a quantidade de informações exibidas e focar apenas no tráfego que estava estudando.
- **Wireshark:** Por ser uma interface nova para mim, precisei explorar a ferramenta e entender melhor como selecionar a interface de rede e iniciar uma captura.

---

## ⚙️ Comandos e Ferramentas Utilizados

<details open>
<summary><b>🦈 1. Capturando o Tráfego no Wireshark</b></summary>

Meu computador já estava conectado automaticamente ao Wi-Fi, então inicialmente tive dificuldade para entender como utilizar essa conexão dentro do Wireshark.

Durante a prática, comecei a entender que preciso selecionar a interface de rede para observar o tráfego que está passando por ela.

Também utilizei o botão da barbatana de tubarão para iniciar a captura de pacotes.

</details>

<br>

<details open>
<summary><b>🔍 2. Analisando os Pacotes ARP</b></summary>

Ao selecionar um pacote, comecei a explorar informações como:

- Frame
- Ethernet
- Address Resolution Protocol

![Detalhes observados durante a captura no Wireshark](https://github.com/user-attachments/assets/d0971aeb-fa6b-4dca-a406-ac36b18b8d36)

*Detalhes observados durante a captura no Wireshark.*

</details>

<br>

<details open>
<summary><b>💻 3. Verificando a Tabela ARP</b></summary>

Também utilizei o Prompt de Comando para visualizar a tabela ARP com o comando:

<pre><code>arp -a</code></pre>

![Resultado do comando arp -a mostrando endereços IP e MAC](https://github.com/user-attachments/assets/ea3d1e28-a7c6-4482-b84c-1fd1efe9e9e3)

*Resultado do comando `arp -a`, mostrando endereços IP, endereços físicos (MAC) e o tipo de entrada.*

</details>

---

## 🚨 Dificuldades Durante o Laboratório

Durante a prática, minha principal dificuldade foi utilizar uma ferramenta completamente nova.

Como meu Wi-Fi já conecta automaticamente, inicialmente fiquei confusa sobre como o Wireshark utilizaria essa conexão. Também precisei me familiarizar com a interface e entender melhor a função dos botões.

Outra dificuldade foi a quantidade de informações exibidas durante a captura.

O filtro `arp` foi importante porque me ajudou a perceber que não preciso tentar entender tudo ao mesmo tempo. Posso primeiro definir o que estou procurando e utilizar filtros para facilitar a análise.

> **💡 Principal aprendizado:** Achei muito interessante conseguir visualizar o tráfego da rede acontecendo e perceber como um filtro pode ajudar a destacar informações específicas em meio a muitos pacotes.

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
