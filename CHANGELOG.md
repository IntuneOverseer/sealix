# Changelog / Notas de versão

## v0.2.10 — 2026-12-10

**PT-BR**
- Novo **relatório de atualizações de segurança** no modelo de relatório de equipe Linux: capa em laranja, visão geral com resultado, tabela de pacotes corrigidos (USN, componente, versão aplicada, CVEs), Ubuntu Pro/ESM, pendentes de terceiros, validação pós-aplicação e próximos passos, mais um anexo com as execuções.
- Os números vêm das execuções marcadas; capa, pendentes de terceiros e próximos passos são campos que você preenche e ficam salvos. Campo vazio não vira texto inventado.
- Saída em PDF pelo navegador. O Sealix usa o laranja da Canonical e um símbolo próprio; não tem vínculo com a Canonical, e o rodapé do relatório diz isso.

**English**
- New **security updates report** in the Linux team report layout: orange cover, overview with result box, fixed-packages table (USN, component, applied version, CVEs), Ubuntu Pro/ESM, third-party pending items, post-apply validation and next steps, plus an appendix with the runs.
- Numbers come from the selected runs; the cover, third-party pending items and next steps are fields you fill in and they are remembered. Empty fields never become made-up text.
- PDF output through the browser. Sealix uses Canonical's orange and its own symbol; it is not affiliated with Canonical, and the report footer says so.

## v0.2.9 — 2026-12-10

**PT-BR**
- Radar: a contagem de cada departamento agora tem cor por status (ok verde, falha vermelho, aguardando âmbar; contagem zero fica cinza). Antes a linha inteira saía vermelha e parecia que tudo tinha falhado. O Histórico segue a mesma regra.
- Nova aba **Alterações**: máquinas que ficaram fora do ar, voltaram a responder, tiveram divergência de pacote depois de aplicar ou apareceram sem constar nas planilhas. Filtros, busca, exportação CSV e "Tratar" (registrado na auditoria). No simulador os eventos nascem das simulações; com servidor virão do inventário e do Ansible.
- Planilhas robustas no Excel: modelo sem acentos, CSV com BOM UTF-8, separador `;` em português e `,` em inglês. A importação aceita vírgula ou ponto e vírgula e lê UTF-8 ou ANSI (Windows-1252).
- "Plano vazio": Simular e Aplicar ficam desativados enquanto não há plano, com aviso e botão direto para Importar CSV.
- Roadmap atualizado: detecção de mudanças com dados reais, detecção de invasão, MFA e outras distribuições Linux.

**English**
- Radar: each department count now uses status colors (ok green, failed red, pending amber; zero counts are gray). Before, the whole line was red and looked like everything had failed. History follows the same rule.
- New **Changes** page: machines that went offline, came back, showed a package mismatch after applying, or appeared without being in any spreadsheet. Filters, search, CSV export and "Handle" (recorded in the audit log). In the simulator events come from simulations; with a server they will come from inventory and Ansible.
- Excel-safe spreadsheets: accent-free template, UTF-8 CSV with BOM, `;` separator in Portuguese and `,` in English. Import accepts comma or semicolon and reads UTF-8 or ANSI (Windows-1252).
- "Empty plan": Simulate and Apply are disabled while there is no plan, with a notice and a direct button to Import CSV.
- Roadmap updated: change detection with real data, intrusion detection, MFA and other Linux distributions.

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
