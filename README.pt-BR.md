# PTZ Control Web

**Controle gratuito de câmeras PTZ pelo navegador.** Feito pelo [Culto em Off](https://www.cultoemoff.com.br) para igrejas, transmissões e produções ao vivo.

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

**[⬇️ Baixar para Windows e macOS](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest)**

![PTZ Control Web no layout horizontal: câmeras, controles PTZ e presets](https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/horizontal-pt.webp)

## Onde usar

- **OBS Studio** — como doca (*Docks → Custom Browser Docks*) com o endereço `http://127.0.0.1:8765/obs`.
- **Direto no navegador** — abra o mesmo endereço.
- **Outros softwares** compatíveis com fonte de navegador.

## Recursos

- **Pan, Tilt, Zoom, Foco e Home**, com velocidade ajustável e foco automático ligado por padrão.
- **Presets com nome** — clique para chamar, botão direito para salvar, teclas 1–0 como atalho; o último chamado fica em destaque até a câmera ser movida.
- **Até 8 câmeras**, com indicador de câmera respondendo.
- **Protocolos:** VISCA over IP (UDP/TCP), VISCA Serial, ONVIF e **USB (UVC)** — OBSBOT Tiny 2 e outras webcams PTZ.
- **Busca de câmeras** na rede (ONVIF).
- **Rastreio automático (beta):** o programa encontra a pessoa na imagem do OBS e move a câmera para mantê-la no quadro, com qualquer câmera. Um clique na pessoa escolhe quem seguir; tecla T ou L3 do controle liga e desliga.
- **Controle de videogame USB** para mover, dar zoom, focar, chamar presets e trocar de câmera; um ícone no topo mostra quando ele está conectado.
- **OBS Studio:** teclas de atalho com o nome de cada câmera e de cada preset, troca automática de câmera conforme a cena (no Modo Estúdio, a câmera da Prévia, mesmo que ela esteja no ar) e indicação PGM/PVW.
- **Plugins para Elgato Stream Deck e Ulanzi Deck (D200)**, instalados com um clique nas Configurações: presets com nome, movimento, zoom, foco, home e troca de câmera.
- **Controle pelo celular**, na mesma rede: leia o QR Code em Configurações → Geral → Acesso pelo celular e use joystick, zoom, presets e troca de câmera. Senha opcional; desligado por padrão.
- **Bitfocus Companion** via HTTP.
- **Backup** de câmeras, presets e configurações num arquivo salvo onde você escolher, e restauração pelo mesmo caminho.
- **Atualização pelo próprio programa** (Sobre → Procurar atualizações).
- Português, inglês, espanhol, francês e alemão · tema claro e escuro · layout horizontal ou vertical · modo compacto automático dentro do OBS.

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/gamepad-obsbot.webp" width="330" alt="Controle de videogame USB movendo uma OBSBOT Tiny 2">
  &nbsp;
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/vertical-pt.webp" width="290" alt="Layout vertical no tema claro">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/cameras-pt.webp" width="640" alt="Cadastro de câmeras com busca na rede">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/tracking-panel-pt.webp" width="420" alt="Quadro de rastreio: a moldura verde mostra a pessoa que a câmera está seguindo">
  &nbsp;
  <img src="https://raw.githubusercontent.com/CultoemOff/PTZ-Control-Web/main/docs/screenshots/remote-phone-frame-pt.webp" width="210" alt="Controle pelo celular: joystick, zoom, presets e troca de câmera">
</p>

## Compatibilidade

| | |
|---|---|
| **Windows** | 10 e 11 (64 bits) |
| **macOS** | 13.5 ou superior, Apple Silicon e Intel |
| **OBS Studio** | 33 ou superior (doca e plugin de atalhos) |
| **Elgato Stream Deck** | app 6.5 ou superior; todos os modelos com teclas (Mini, MK.2, XL, Neo, +) |
| **Ulanzi Deck** | D200, com Ulanzi Studio 3.0.11 ou superior |
| **Câmeras** | VISCA over IP (UDP/TCP), VISCA Serial (RS-232/RS-422 ou adaptador USB, até 7 câmeras em cadeia), ONVIF e USB (UVC) |

Os plugins do Stream Deck e da Ulanzi são instalados em **Configurações → Stream Deck e Ulanzi** e usam as câmeras cadastradas no PTZ Control Web.

## Instalação no Windows

1. Baixe e execute o `PTZ-Control-Web-Setup.exe` da [página de downloads](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest). O Windows pede permissão de administrador.
2. Confirme a pasta de plugins do OBS (a sugerida serve para a maioria das instalações).
3. Pronto: o PTZ Control Web inicia com o Windows e o atalho na área de trabalho abre o painel.

O programa fica em `C:\Program Files\Culto em Off\PTZ Control Web`. Cada usuário do Windows tem as suas próprias câmeras, presets e configurações: um não altera o que é do outro.

## Instalação no macOS

1. Baixe o `PTZ-Control-Web-macOS.pkg` da [página de downloads](https://github.com/CultoemOff/PTZ-Control-Web-Releases/releases/latest) (o mesmo arquivo serve para Mac com Apple Silicon ou Intel).
2. Abra o arquivo. Na primeira vez, o macOS avisa que não conseguiu verificar o desenvolvedor: abra **Ajustes do Sistema → Privacidade e Segurança**, clique em **Abrir Mesmo Assim** e abra o arquivo de novo.
3. Siga o instalador (ele pede a senha de administrador). O PTZ Control Web passa a iniciar com o Mac, e o app **PTZ Control Web**, na pasta Aplicativos, abre o painel. Reinicie o OBS para carregar as teclas de atalho.

Para remover: `sudo "/Applications/PTZ Control Web.app/Contents/Resources/uninstall.sh"` no Terminal. As câmeras e os presets ficam guardados em `~/Library/Application Support/PTZ Control Web`.

Tudo roda no próprio computador: não é preciso internet para controlar câmeras da rede local.

## Bitfocus Companion (HTTP)

```text
POST http://127.0.0.1:8765/api/companion/camera/1/preset/1/recall
POST http://127.0.0.1:8765/api/companion/camera/1/move/up?speed=8
POST http://127.0.0.1:8765/api/companion/camera/1/move/stop
```

A câmera pode ser indicada pelo número, pelo nome, pelo ID ou por `active` (a câmera selecionada).

## Desenvolvimento

Requer Node.js 22 ou mais recente.

```bash
npm install
npm run dev     # http://127.0.0.1:8765/obs
npm test
npm run build:integrations   # plugins do Stream Deck e da Ulanzi
```

## Licença

O PTZ Control Web é software livre: pode ser redistribuído e modificado nos termos da [GNU General Public License](LICENSE), versão 2 ou (à sua escolha) qualquer versão posterior. Copyright © 2026 Jonas Silva e Daniel Frizzatti. Os componentes de terceiros mantêm as suas próprias licenças (veja `models/NOTICE.txt`).

O PTZ Control Web é um projeto independente, sem vínculo com o OBS Project.

## Sobre

Projeto do **Culto em Off**, criado por **Jonas Silva** (criador do Culto em Off) e **Daniel Frizzatti** (design e desenvolvimento), para compartilhar ferramentas de áudio, vídeo e transmissão para igrejas.

[cultoemoff.com.br](https://www.cultoemoff.com.br) · [Curso de OBS Studio](https://cultoemoff.com.br/formacoes/culto-ao-vivo-com-excelencia) · [YouTube](https://www.youtube.com/@CultoemOff) · [Instagram](https://www.instagram.com/cultoemoff/)
