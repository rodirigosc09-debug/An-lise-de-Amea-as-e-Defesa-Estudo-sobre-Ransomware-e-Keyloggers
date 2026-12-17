# 🛡️ Análise de Ameaças e Defesa: Estudo sobre Ransomware e Keyloggers

> **⚠️ Aviso Legal (Disclaimer):** Este repositório tem fins estritamente educacionais e de pesquisa em cibersegurança. Todo o conteúdo aqui documentado baseia-se em estudos teóricos e análises conceituais em ambiente controlado e isolado, com o objetivo exclusivo de compreender vetores de ataque para fortalecer estratégias de defesa, detecção e mitigação.

## 📋 Sobre o Projeto

Este projeto documenta os aprendizados sobre o funcionamento teórico de duas ameaças cibernéticas comuns — **Ransomware** e **Keylogger** — e as respectivas contramedidas utilizadas no mundo real para proteger sistemas e usuários.

### 🎯 Objetivos de Aprendizagem
* Compreender o ciclo de vida e os mecanismos de ação de ransomwares e keyloggers.
* Identificar vulnerabilidades técnicas e falhas humanas (engenharia social) exploradas por essas ameaças.
* Analisar estratégias de defesa em profundidade, detecção e resposta a incidentes.
* Consolidar o portfólio técnico documentando boas práticas de segurança da informação.

---

## 🏗️ Ambiente de Laboratório (Sandbox)

Para garantir a segurança e o isolamento total durante os estudos, a análise foi estruturada considerando as seguintes boas práticas de virtualização:

* **Sistema Operacional Host:** [Ex: Windows 11 / Linux]
* **Virtualizador:** [Ex: VirtualBox / VMware]
* **Máquina Virtual (Alvo):** [Ex: Kali Linux / Windows 10 VM]
* **Configuração de Rede:** Rede isolada (*Host-Only* ou *Internal Network*), sem acesso à rede local doméstica ou à internet.
* **Snapshots:** Ponto de restauração limpo criado antes do início de qualquer experimento.

---

## 🔍 Análise Conceitual das Ameaças

### 1. Ransomware
* **Definição:** Tipo de malware que restringe o acesso ao sistema ou aos arquivos da vítima, geralmente por meio de criptografia, exigindo o pagamento de um resgate para liberar a chave de descriptografia.
* **Fluxo de Funcionamento Teórico:**
  1. **Vetor de Entrada:** Phishing, anexos maliciosos ou exploração de serviços expostos (como RDP).
  2. **Descoberta e Enumeração:** Busca por diretórios e extensões de arquivos específicos (`.docx`, `.pdf`, `.jpg`, etc.).
  3. **Criptografia:** Uso de algoritmos simétricos (ex: AES) para cifrar os arquivos rapidamente, frequentemente combinados com criptografia assimétrica (ex: RSA) para proteger a chave.
  4. **Extorsão:** Criação de uma nota de resgate (`README_DECRYPT.txt`) com instruções para a vítima.

### 2. Keylogger
* **Definição:** Ferramenta ou malware projetado para monitorar e registrar silenciosamente as teclas digitadas pelo usuário, visando capturar credenciais, dados bancários e informações confidenciais.
* **Fluxo de Funcionamento Teórico:**
  1. **Captura (Hooking):** Interceptação de eventos de teclado em nível de sistema operacional (APIs do sistema) ou driver.
  2. **Armazenamento Local:** Registro das entradas em arquivos ocultos ou temporários (`.txt` ou `.log`).
  3. **Exfiltração:** Envio periódico dos dados coletados para um servidor remoto, via requisições HTTP, FTP ou protocolos de e-mail (SMTP).

---

## 🛡️ Estratégias de Defesa, Prevenção e Mitigação

Abaixo estão as principais camadas de proteção recomendadas para mitigar os riscos associados a essas ameaças:

| Camada de Defesa | Medidas Técnicas e Administrativas |
| :--- | :--- |
| **Prevenção de Execução** | Uso de soluções **Antivírus e EDR** (Endpoint Detection and Response) com análise comportamental e heurística para bloquear ações suspeitas (como alteração em massa de arquivos). |
| **Segurança de Rede** | Configuração de **Firewalls** e sistemas **IDS/IPS** para monitorar e bloquear tráfego de saída anômalo (ex: tentativas não autorizadas de envio via SMTP ou conexões C2). |
| **Isolamento** | Utilização de **Sandboxing** para abrir anexos e executar arquivos desconhecidos em um ambiente restrito antes de liberá-los na rede. |
| **Recuperação (Backup)** | Implementação da regra de backup **3-2-1** (3 cópias dos dados, em 2 mídias diferentes, sendo 1 offline/imutável) para restaurar sistemas afetados por ransomware sem pagar resgate. |
| **Controle de Acesso** | Aplicação do **Princípio do Menor Privilégio (PoLP)** para evitar que processos executados pelo usuário tenham permissão administrativa no sistema. |
| **Fator Humano** | **Conscientização e treinamento contínuo** dos usuários para identificar e-mails de phishing, links suspeitos e engenharia social. |

---

## 📂 Estrutura do Repositório

```text
├── docs/               # Anotações detalhadas e resumos teóricos
└── README.md           # Documentação principal do projeto
```

---

## 📚 Referências e Leituras Complementares
* [OWASP Foundation](https://owasp.org) — Boas práticas de segurança de aplicações.
* [MITRE ATT&CK Framework](https://mitre.org) — Base de conhecimento sobre táticas e técnicas de adversários (T1486 - Data Encrypted for Impact; T1056.001 - Keylogging).
* [CISA - Stop Ransomware](https://cisa.gov) — Guias oficiais de prevenção e resposta a incidentes.
