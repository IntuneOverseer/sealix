# Changelog / Notas de versão

## v0.2.8 — 2026-12-09

**PT-BR**
- Multi-idioma: português (BR) e inglês. O Sealix detecta o idioma do navegador (pt abre em português, qualquer outro em inglês). Seletor PT/EN no login, no menu lateral e em Meu perfil; a escolha fica salva e vale na hora, sem recarregar.
- Tudo que o usuário lê foi traduzido: menus, telas, avisos, radar, Meu perfil, guia animado e Documentação. Scripts gerados, dados de demonstração e eventos já gravados na auditoria continuam em português.
- Princípio de projeto reforçado: um dispositivo por vez. O Sealix envia o pacote, espera concluir e só então segue para o próximo, nunca em paralelo nem em massa. O aviso de "modo massivo" virou "lote grande: log resumido, execução continua um alvo por vez". Entrou no Roadmap: pausa, retomada e janela de execução.
- Datas e números seguem o idioma escolhido.

**English**
- Multi-language: Portuguese (BR) and English. Sealix detects the browser language (Portuguese opens in Portuguese, anything else in English). PT/EN switch on the login, in the sidebar and in My profile; the choice is saved and applies instantly, no reload.
- Everything the user reads is translated: menus, screens, notices, radar, My profile, animated guide and Documentation. Generated scripts, demo data and events already recorded in the audit log stay in Portuguese.
- Design principle reinforced: one device at a time. Sealix sends the package, waits for it to finish and only then moves to the next one, never in parallel or in bulk. The "bulk mode" notice became "large batch: summarized log, execution stays one target at a time". Roadmap now lists pause, resume and execution window.
- Dates and numbers follow the selected language.

## v0.2.7 — 2026-12-09

**PT-BR**
- Crédito "Desenvolvido por William Santos (KaLeK)" fixo no menu lateral, na Documentação e no rodapé.
- Licença passa a ser MIT com cláusula de atribuição (arquivo `LICENSE`); textos do sistema atualizados.
- Primeira publicação no GitHub, com simulador online (GitHub Pages) e imagens.

**English**
- "Desenvolvido por William Santos (KaLeK)" credit pinned in the sidebar, the Documentation page and the footer.
- License is now MIT with an attribution clause (`LICENSE` file); in-app texts updated.
- First GitHub release, with the online simulator (GitHub Pages) and screenshots.

## v0.2.6
- Radar: visão por IP (padrão) ou por departamento, busca por IP/nome, exportação CSV, atalho "Importar IPs dos alvos".
- Guia animado (21 passos) que pode ser ligado/desligado no perfil.
- Temas "Vermelho e branco" e "Vermelho e grafite", avatares em SVG (astronauta como padrão do admin), animações de interface.
- Radar view by IP (default) or by department, IP/name search, CSV export, "Import target IPs" shortcut.
- Animated guided tour (21 steps), switchable in the profile. Red/white and red/graphite themes, SVG avatars, UI animations.

## v0.2.5
- Radar animado da rede: servidor, firewall/proxy, Canonical, Defender e máquinas por departamento.
- Animated network radar: server, firewall/proxy, Canonical, Defender and hosts by department.

## v0.1.0 – v0.2.4
- Importação de CSV de CVEs, cruzamento com Canonical, anéis, simulação/aplicação, reversão, scripts, auditoria encadeada por SHA-256, perfis e permissões, calendário e notas.
- CVE CSV import, Canonical cross-check, rings, simulate/apply, rollback, scripts, SHA-256 hash-chained audit, profiles and permissions, calendar and notes.
