# LeonidasMap

🇧🇷 **Português (Brasil)** | 🇺🇸 [English](README.md)

O **LeonidasMap** é um payload homebrew (`.elf`) para PS5 desbloqueado que sobe um servidor HTTP local direto no console e serve um mapa interativo para **Leonida**, conectado em tempo real ao jogo.

Marque qualquer ponto pelo navegador do PS5, celular ou PC na mesma rede local para criar blips direto no jogo, acompanhar sua posição ao vivo e controlar colecionáveis — tudo offline na sua rede local.

> **Use apenas no modo história.** Não utilize este payload online. O LeonidasMap não possui nenhuma função voltada para modo online.

---

## Demonstração

### Navegador do PS5 e Marcadores no Jogo
![LeonidasMap — Navegador do PS5 e Marcadores no Jogo](media/leonidasmap-show.gif)

[Assistir ao vídeo completo (MP4)](media/leonidasmap-show.mp4)

### Celular (Sincronização em Tempo Real)
![LeonidasMap — Celular em Tempo Real](media/leonidasmap-mobile.gif)

[Assistir ao vídeo completo (MP4)](media/leonidasmap-mobile.mp4)

### Novos Ícones Adicionados
![LeonidasMap — Novos Ícones Adicionados](media/leonidasmap-icons.jpg)

---

## Recursos

- **Posição do jogador em tempo real**: mostra sua localização e direção ao vivo no mapa.
- **Marcação direto no jogo com ícones e cores por categoria**: clique/selecione qualquer ponto no mapa para fixar um marcador (blip) com ícone e cor próprios de cada categoria direto no mapa do jogo, com descrição do item no idioma ativo (**PT-BR** / **EN**) e switch opcional **Ícones + cores | Padrão** no rodapé do painel.
- **Item não coletado mais próximo**: localize, dê zoom e fixe rapidamente o item pendente mais perto da sua posição atual na categoria aberta ou nos filtros ativos (botão ou tecla `N`).
- **Remoção rápida no jogo (`R1 + Baixo`)**: segure **R1** e aperte **Direcional para Baixo** durante o jogo para apagar o marcador fixado mais próximo em um raio de **10 m** e marcá-lo como coletado.
- **Interface adaptada para DualSense**: atalhos pensados para ficar parecidos com o mapa do próprio jogo no navegador do PS5, além de funcionar por toque (celular) e mouse/teclado (PC).
- **Bilíngue (PT-BR / EN)**: alterne o idioma na interface (`PT | EN`); tanto o mapa quanto as notificações do sistema do PS5 mudam e ficam salvos automaticamente.
- **Interface web embutida no `.elf`**: HTML, CSS, JavaScript e ícones já vão dentro do `leonidasmap.elf` — apenas os dados do mapa (`config.json`, `markers.json`, `tiles/`) ficam em `/data/leonidasmap`.
- **Atalho na aba Mídia do PS5**: cria opcionalmente o atalho `LeonidasMap` na aba de Mídia do console.

---

## Requisitos

- PS5 desbloqueado com ELF loader (ex.: `elfldr` na porta `9021`).
- Testado em **`PPSA38500` (`01.002.001`)** (apenas modo história).
- Pacote de dados do mapa (`leonidasmap-data.zip` em [Releases](../../releases)).

---

## Instalação

1. **Baixe a versão mais recente** na aba [Releases](../../releases):
   - `leonidasmap.elf`
   - `leonidasmap-data.zip`
2. **Copie os dados do mapa para o PS5** (via FTP ou USB) em:
   ```text
   /data/leonidasmap/
   ├── config.json
   ├── markers.json
   ├── LICENSE-DATA.txt
   └── tiles/
   ```
3. **Envie o payload** para o ELF loader do PS5 (substitua `<IP-DO-PS5>` pelo IP do seu console):
   ```bash
   nc -N <IP-DO-PS5> 9021 < leonidasmap.elf
   ```
4. Ao iniciar, uma notificação do PS5 exibirá o endereço do mapa:
   ```text
   http://<IP-DO-PS5>:9793
   ```
   Abra pelo navegador do PS5 (ou pelo ícone `LeonidasMap` na aba Mídia), pelo celular ou pelo PC.

> **Dica:** você pode alterar a porta (padrão `9793`) ou ativar/desativar o ícone na aba Mídia em `/data/leonidasmap/config.json`.

---

## Controles

### Dentro do Jogo (DualSense)

| Atalho | Ação |
|---|---|
| **Segurar `R1` + `Direcional ↓`** | Apaga o marcador fixado mais próximo (até 10 m) e marca como coletado |

### No Mapa Web (Navegador do PS5 / DualSense)

| Comando | Ação |
|---|---|
| **Analógico Esquerdo** | Mover o mapa |
| **`L2` / `R2`** | Diminuir / Aumentar zoom |
| **`L3` ou `△`** | Centralizar no jogador |
| **`□`** | Abrir / fechar legenda e filtros |
| **`Direcional ↑ / ↓`** | Navegar pelos itens da legenda |
| **`Direcional ← / →` ou `L1 / R1`** | Alternar / avançar categorias |
| **`✕`** | Selecionar item / fixar marcador no jogo |
| **`○`** | Voltar / fechar painel |

---

## Solução de Problemas e Bugs

Se algo não funcionar como esperado, abra o log diretamente no navegador:

- Execução atual: `http://<IP-DO-PS5>:9793/api/log`
- Execução anterior: `http://<IP-DO-PS5>:9793/api/log?old=1`

Abra uma [Issue no GitHub](../../issues) informando o firmware do PS5, o Title ID/versão do jogo e o conteúdo do log.

---

## Segurança e Transparência

O payload compilado para PS5 (`leonidasmap.elf`) é distribuído em formato binário para proteger o código interno de integração com o jogo contra redistribuição não autorizada, mantendo total transparência sobre o comportamento do software:

- **100% offline / apenas rede local**: o payload **não faz nenhuma conexão de saída para a internet**. Ele apenas abre um servidor HTTP local na porta `9793` (configurável).
- **Interface web aberta**: todo o código do frontend servido pelo payload (`index.html`, `app.js`, `style.css`, Leaflet) está publicado em [`web/`](web/) — sem analytics, sem trackers e sem requisições externas.
- **Acesso a disco restrito**: lê/grava apenas dentro de `/data/leonidasmap/` (`config.json`, `markers.json`, `collected.json`, `lang.txt`, `leonidasmap.log`) e opcionalmente cria o atalho na aba Mídia do PS5 (pode ser desativado com `"mediaTile": { "enabled": false }` no `config.json`).
- **Restrito ao `PPSA38500`**: só interage com o processo `eboot.bin` do `PPSA38500` quando o jogo está aberto.
- **Log auditável em tempo real**: acompanhe tudo o que o payload executa acessando `http://<IP-DO-PS5>:9793/api/log`.
- **Verificação de integridade (SHA-256)**: confira o arquivo baixado usando [`SHA256SUMS.txt`](SHA256SUMS.txt):
  ```bash
  shasum -a 256 -c SHA256SUMS.txt
  ```

---

## Roadmap (v2)

- **Marcadores personalizados e notas**: criar e salvar seus próprios pontos no mapa (com título e anotação) direto no console.
- **Sincronização de progresso e backup**: manter os coletados sincronizados entre o navegador do PS5, celular e PC, com opção de exportar/importar backup.
- **Maior resiliência a futuras atualizações do jogo**: adaptação automática aprimorada para futuros patches com menos necessidade de reconfiguração.
- **Fauna e áreas de spawn de animais**: suporte aos heatmaps em `.bin` / `.pbf` para exibir áreas de concentração e habitats de animais no mapa (além dos pontos de caça já incluídos).

---

## Créditos e Licenças dos Dados

- **Tiles do mapa (`tiles/`)**: [gtadb.org](https://map.gtadb.org) e colaboradores — sob licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Marcadores (`markers.json`)**: [fbritoferreira](https://github.com/fbritoferreira/gta6) (dados do mapa comunitário) — sob licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (convertidos para o formato do LeonidasMap).
- Veja [LICENSE-DATA.txt](LICENSE-DATA.txt) e [LICENSE](LICENSE) para mais detalhes.
