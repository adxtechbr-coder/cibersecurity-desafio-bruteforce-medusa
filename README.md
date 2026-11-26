# Simulando um Ataque de Força Bruta com Medusa e Kali Linux

Desafio prático da DIO — trilha de Cybersecurity. Este projeto demonstra, em ambiente controlado, a execução de ataques de força bruta e password spraying em serviços SMB utilizando o Kali Linux e a ferramenta Medusa contra uma máquina vulnerável (Metasploitable 2).

## 🎯 Objetivos de Aprendizagem
- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB);
- Utilizar o Kali Linux e o Medusa para auditoria de segurança;
- Documentar processos técnicos de forma clara e estruturada;
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação;
- Desenvolver uma visão crítica sobre a segurança na era da IA e do MFA.

## ⚙️ Configuração do Ambiente
- **Atacante:** Kali Linux (VM no VirtualBox)
- **Alvo:** Metasploitable 2 (VM no VirtualBox)
- **Rede:** Configurada como "Host-Only" ou "Internal Network" no VirtualBox para garantir isolamento total.
- **Ferramentas:** `nmap` (enumeração), `medusa` (ataque), `smbclient` (validação).

## 🛠️ Passo a Passo do Ataque (SMB)

### 1. Enumeração e Descoberta
Primeiro, identifiquei o IP do Metasploitable 2 e verifiquei se a porta 445 (SMB) estava aberta:
```bash
nmap -p 445 <IP_DO_METASPLOITABLE>
```

### 2. Criação das Wordlists
Criei listas simples de usuários e senhas (disponíveis na pasta wordlists/ deste repositório) para simular um ataque de dicionário básico.

### 3. Executando o Medusa (Força Bruta SMB)
Utilizei o Medusa para automatizar as tentativas de login no SMB, limitando a 4 threads para não sobrecarregar o serviço:
```bash
medusa -h <IP_DO_METASPLOITABLE> -U wordlists/users.txt -P wordlists/passwords.txt -M smbnt -t 4
```

### 4. Validação do Acesso
Após o Medusa encontrar credenciais válidas (ex: msfadmin:msfadmin), validei o acesso listando os compartilhamentos do sistema:
```bash
smbclient -L //<IP_DO_METASPLOITABLE> -U msfadmin%msfadmin
```

## 🛡️ Medidas de Mitigação (Como se Defender)
Este laboratório prova por que senhas fracas são um risco crítico. Para mitigar:

- **Política de Senhas Fortes:** Exigir complexidade e rotação periódica.
- **Account Lockout:** Bloquear a conta após um número X de tentativas falhas (ex: 5 tentativas).
- **MFA (Autenticação Multifator):** Mesmo que a senha vaze, o atacante não consegue logar sem o segundo fator.
- **Monitoramento e IDS/IPS:** Detectar e bloquear múltiplas requisições de login no mesmo IP em curto espaço de tempo.

## 🧠 Visão Crítica: Medusa vs. IA e MFA
Ferramentas clássicas como o Medusa continuam sendo excelentes pontos de partida para auditorias, pois são baseadas na abordagem clássica de "tentativa e erro". No entanto, em ambientes modernos com MFA, elas se tornam limitadas. É aí que entram as técnicas mais sofisticadas com IA e o Password Spraying (testar uma senha comum em vários usuários para evitar bloqueios). Além disso, um desafio técnico comum é lidar com falsos-positivos em interfaces web modernas, exigindo que o auditor valide manualmente o acesso.

## 📂 Estrutura do Repositório
- `README.md`: Documentação completa.
- `wordlists/`: Listas de usuários e senhas utilizadas nos testes.
- `images/`: Capturas de tela do laboratório (a serem adicionadas).

## 🔗 Referências
- Curso DIO - Simulando um Ataque de Brute Force
- Medusa Documentation
- Kali Linux