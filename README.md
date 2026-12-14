<div align="center">

# 🛡️ Sealix

**Correção de vulnerabilidades em Linux por anéis — CSV de CVEs × Canonical, com radar da rede em tempo real.**
*Ring-based Linux vulnerability remediation — CVE CSV × Canonical, with a live network radar.*

## 👉 [ABRIR O SIMULADOR ONLINE / OPEN THE LIVE SIMULATOR](https://intuneoverseer.github.io/sealix/) 👈

`https://intuneoverseer.github.io/sealix/`

Roda inteiro no navegador, sem instalar nada, com dados fictícios. · *Runs entirely in your browser, nothing to install, fictional data.*

![Radar da rede](docs/img/03-radar-ip.png)

</div>

---

## Português (BR)

### O que é

O Sealix pega o CSV de vulnerabilidades que a sua ferramenta de segurança exporta (exemplo: Microsoft Defender), cruza as CVEs com os avisos de segurança da Canonical (Ubuntu), monta um plano de correção e aplica por **anéis** (lote 1, lote 2, produção…), do grupo piloto até o parque inteiro. Tudo fica registrado numa trilha de auditoria.

**Exclusivo para Ubuntu**, mas as correções são aplicadas por script. Isso permite adaptar o mesmo fluxo para outra distribuição trocando o script da plataforma (veja o [roadmap](#roadmap)).

> Esta versão (v0.3.0) é o **simulador**: roda em um único arquivo `index.html`. Os dados são fictícios (CVE-2099-*, IPs da faixa de documentação RFC 5737, e-mails @example.com). A versão com servidor, executando Ansible de verdade, ainda é um plano (veja o roadmap).

### Imagens

| | |
|---|---|
| ![Login](docs/img/01-login.png) **Login com perfis** | ![Painel](docs/img/02-painel.png) **Painel** |
| ![Radar](docs/img/03-radar-ip.png) **Radar na visão por IP** | ![Zoom](docs/img/04-radar-zoom-ip.png) **Zoom em um departamento** |
| ![Tema vermelho e branco](docs/img/05-radar-vermelho-branco.png) **Tema vermelho e branco** | ![Painel em inglês](docs/img/06-painel-en.png) **Painel em inglês (idioma automático)** |
| ![Radar com cores por status](docs/img/07-radar-cores-status.png) **Radar com cores por status** | ![Aba Alterações](docs/img/08-alteracoes.png) **Aba Alterações** |
| ![Capa do relatório](docs/img/09-relatorio-capa.png) **Relatório: capa** | ![Relatório: pacotes](docs/img/10-relatorio-pacotes.png) **Relatório: pacotes corrigidos** |
| ![MFA](docs/img/11-mfa.png) **MFA com QR Code (TOTP)** | ![Onboard Defender](docs/img/12-onboard-defender.png) **Onboard Defender** |
| ![Sistemas detectados](docs/img/13-sistemas-detectados.png) **Sistemas detectados nos alvos** | ![Relatório com versões do Linux](docs/img/14-relatorio-versao-linux.png) **Relatório com as versões do Linux** |

### Recursos

- **Importar CSV** de CVEs e dos **IPs das máquinas alvo**, com departamento opcional.
- **Cruzamento com a Canonical** e plano de correção.
- **Anéis e alvos**: cada anel tem seus IPs; simular e aplicar por anel; reverter.
- **Radar da rede** animado: servidor Sealix no centro, firewall/proxy (se cadastrado), Canonical, Defender e as máquinas por departamento. Visão **por IP** (mostra o IP da máquina que acabou de receber o pacote) ou **por departamento**. Busca por IP ou nome, zoom, tela cheia, exportação CSV.
- **Scripts de correção** e kit de implantação.
- **Alterações**: aba com máquinas fora do ar, que voltaram, com divergência de pacote ou novas (no simulador, eventos simulados).
- **Planilhas seguras para o Excel**: modelo sem acentos, CSV com BOM, `;` em português e `,` em inglês.
- **Relatório de atualizações** no modelo de equipe Linux: capa laranja, pacotes corrigidos, Ubuntu Pro/ESM, pendentes de terceiros, validação e próximos passos (PDF pelo navegador).
- **MFA (TOTP)** no login: QR Code para Microsoft Authenticator, Google Authenticator e similares, opcional por usuário; o Admin Global pode exigir de todos e redefinir. No simulador o segredo fica só no navegador.
- **Onboard Defender**: aplica (ou remove) o pacote de onboarding nos anéis, um alvo por vez. O Sealix guarda só nome, tamanho e SHA-256 do arquivo, nunca o conteúdo. Modelos `.sh` genéricos para baixar.
- **Distribuição e versão do Linux** de cada alvo (detectadas ou informadas na planilha) e **campo de versão no relatório**: detecta e lista as versões com contagem, aceita texto livre ou só "Linux".
- **Auditoria** com cadeia de hashes SHA-256 (detecta evento removido ou alterado).
- **Perfis e permissões**: global, admin, operador e auditor, com bloqueios por ação.
- **Guia animado** (21 passos) que pode ser ligado ou desligado.
- **Dois idiomas (PT-BR e EN)**: o Sealix detecta o idioma do navegador (português abre em português, qualquer outro abre em inglês) e há um seletor PT/EN no login, no menu lateral e em Meu perfil. A escolha fica salva.
- **Um dispositivo por vez**: a aplicação sempre envia o pacote a uma máquina, espera concluir e só então segue para a próxima. Nunca em paralelo nem em massa, para não sobrecarregar a rede.
- Calendário com notas e lembretes, relatório executivo, 8 temas (claro por padrão), avatares.

### Como usar

1. Abra o [simulador online](https://intuneoverseer.github.io/sealix/), ou baixe o `index.html` e abra no navegador.
2. Entre com um nome e escolha um perfil (o simulador não tem senha real).
3. Siga o **Guia animado** no menu Ajuda.

### Uso por qualquer empresa e créditos

Qualquer empresa pode usar, alterar e redistribuir o Sealix, inclusive comercialmente, sob a licença **MIT com cláusula de atribuição** (arquivo [`LICENSE`](LICENSE)):

- Mantenha o aviso de copyright e o texto da licença.
- Mantenha o crédito **"Desenvolvido por William Santos (KaLeK)"** visível dentro do sistema (menu lateral, login ou Documentação).
- Você **pode** trocar o nome do produto, o logo e as cores, e **pode acrescentar** os seus próprios créditos e o nome da sua empresa ao lado.

A cláusula de atribuição é uma condição adicional à MIT original, então o GitHub pode não classificar a licença como "MIT" pura.

### Roadmap

Itens abaixo são **ideias possíveis e planejadas. Nada disto existe ainda no código**:

- **Detecção de mudanças com dados reais**: a aba Alterações já existe no simulador, com eventos simulados; na versão com servidor virá do inventário e dos eventos do Ansible.
- **Versão com servidor e Ansible reais**, validada em ambiente de homologação: playbooks reais, auditoria em arquivo e eventos reais alimentando o radar.
- **Outras distribuições**: Debian, família Red Hat (RHEL, AlmaLinux, Rocky), SUSE e uma opção de "outra distribuição". Windows e macOS ficam fora deste sistema.
- **Detecção de comportamento anormal ou invasão**: por exemplo, máquina que muda de padrão depois do pacote, novos processos ou portas, falhas repetidas, alterações fora da janela de manutenção.
- **Atualização da parte de segurança do sistema**: autenticação no servidor, endurecimento e revisão.
- **Execução serial com controle**: pausa, retomada e janela de execução, mantendo sempre um dispositivo por vez.
- **Mais idiomas** (por exemplo, espanhol).

### Estrutura do repositório

```
index.html        simulador (arquivo único)
LICENSE           MIT com cláusula de atribuição
CHANGELOG.md      notas de versão (pt-BR e inglês)
docs/img/         imagens
```

---

## English

### What it is

Sealix takes the vulnerability CSV exported by your security tooling (for example Microsoft Defender), cross-checks the CVEs against Canonical's Ubuntu security notices, builds a remediation plan and applies it by **rings** (pilot first, then wider groups, then everything), with a full audit trail.

**Ubuntu only**, but fixes are applied through scripts, so the same flow can be adapted to other distributions by swapping the platform script (see the [roadmap](#roadmap-1)).

> This version (v0.3.0) is the **simulator**: a single `index.html` file. All data is fictional (CVE-2099-*, RFC 5737 documentation IPs, @example.com). The server version that runs real Ansible is a plan, not yet built.

### Features

- CSV import for CVEs and **target machine IPs**, with optional department.
- Canonical cross-check and a correction plan.
- Rings and targets: simulate, apply and roll back per ring.
- **Live network radar**: Sealix server in the center, firewall/proxy, Canonical, Defender and hosts by department. **IP view** (shows the IP of the machine that just received the package) or **department view**. Search, zoom, fullscreen, CSV export.
- Correction scripts and a deployment kit.
- **Changes** page: machines offline, back online, with package mismatch or new (simulated events in the simulator).
- **Excel-safe spreadsheets**: accent-free template, BOM CSV, `;` in Portuguese and `,` in English.
- **Updates report** in the Linux team layout: orange cover, fixed packages, Ubuntu Pro/ESM, third-party pending items, validation and next steps (PDF through the browser).
- **MFA (TOTP)** at login: QR code for Microsoft Authenticator, Google Authenticator and similar, optional per user; the Global Admin can require it for everyone and reset it. In the simulator the secret stays only in the browser.
- **Defender onboarding**: applies (or removes) the onboarding package by ring, one target at a time. Sealix keeps only the file's name, size and SHA-256, never its content. Generic `.sh` templates to download.
- **Linux distribution and version** of each target (detected or given in the spreadsheet) and a **version field in the report**: it detects and lists the versions with counts, and accepts free text or just "Linux".
- Audit log with a SHA-256 hash chain (detects removed or altered events).
- Profiles and permissions: global, admin, operator, auditor.
- **Two languages (PT-BR and EN)**: Sealix detects the browser language (Portuguese opens in Portuguese, anything else opens in English) and has a PT/EN switch on the login, in the sidebar and in My profile. The choice is saved.
- **One device at a time**: applying always sends the package to one machine, waits for it to finish and only then moves to the next. Never in parallel or in bulk, so the network is not overloaded.
- Animated guided tour (21 steps, can be turned off), calendar with notes, executive report, 8 themes, avatars.

### Use by any company, and credits

Any company may use, modify and redistribute Sealix, commercially included, under the **MIT license with an attribution clause** (see [`LICENSE`](LICENSE)):

- Keep the copyright notice and the license text.
- Keep the credit **"Desenvolvido por William Santos (KaLeK)"** visible inside the app.
- You **may** change the product name, logo and colors, and **add** your own credits and company name next to it.

### Roadmap

These are **possible, planned ideas. None of this exists in the code yet**:

- **Change detection with real data**: the Changes page already exists in the simulator, with simulated events; the server version will use inventory and Ansible events.
- **Server version with real Ansible**, validated in a staging environment: real playbooks, file-based audit log, real events feeding the radar.
- **Other distributions**: Debian, Red Hat family (RHEL, AlmaLinux, Rocky), SUSE and an "other distribution" option. Windows and macOS are outside this system.
- **Abnormal-behavior and intrusion detection**: for example a host that changes behavior after a package, new processes or ports, repeated failures, changes outside the maintenance window.
- **Security update of the system itself**: server-side authentication, hardening and review.
- **Controlled serial execution**: pause, resume and execution window, always one device at a time.
- **More languages** (for example, Spanish).

---

**Desenvolvido por William Santos (KaLeK)** · © 2026
