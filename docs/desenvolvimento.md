# remote-services: desenvolvimento

Guia para quem quer compilar, testar, estudar ou fazer um fork do remote-services. Para instalar e
usar o app, veja o [README](../README.md).

## Detecção do aparelho

O app funciona em **qualquer aparelho com dArkOS**, inclusive modelos ainda sem perfil. Fora do
dArkOS ele mostra **DEVICE INCOMPATIBLE** e não executa nenhum `sudo systemctl`. A tela se adapta a
16:9, 4:3 e 3:2.

O aparelho é identificado por `--device`, `/home/ark/.config/.DEVICE`, hostname e chip, nesta ordem.
Os perfis ficam em `src/devices/`, pasta idêntica em led-rgb, remote-services e system-info. Use
`--device ID` (`rg52mini`, `rg43`, `r36s`, `rgb10`, `a10mini`, `rk3566`, `generic`) ou
`DEVICE_PROFILE=ID` no script para forçar um perfil.

## O que cada ação faz (igual aos scripts originais)

**Ligar:** `systemctl enable/start NetworkManager-wait-online`, `timedatectl set-ntp 1`,
`start smbd`, `start nmbd`, `start ssh.service` e
`filebrowser -a 0.0.0.0 -p 80 -d /home/ark/.config/filebrowser.db -r /` em segundo plano.

**Desligar:** `pkill filebrowser`, `stop ssh.service`, `stop smbd`, `stop nmbd`,
`timedatectl set-ntp 0` e `disable/stop NetworkManager-wait-online`.

Tudo roda com `sudo -n` (sem pedir senha; o usuário `ark` já tem sudo livre). Os efeitos
duram até o próximo boot, como nos scripts originais (os `enable` dos serviços continuam
comentados). Passos obrigatórios que falham param a ação e mostram o erro; os opcionais
(NTP, wait-online) só viram aviso.

O estado vem de `/proc` (processos `sshd`, `smbd`, `filebrowser`), sem root.

## Compilar

```bash
sudo apt install cargo libsdl2-dev pkg-config
cargo build --release          # binário: target/release/remote-services
```

## Instalar a partir do código (menu Tools)

1. Compile no aparelho (seção acima).
2. Copie `target/release/remote-services` para uma pasta `remote-services/` ao lado do script
   `scripts/Remote Services.sh` no menu Tools (ou direto ao lado do script, ou
   `/opt/remote-services/remote-services`).
3. `chmod +x "Remote Services.sh"`. Para trocar o destaque: `ACCENT=teal`.

## Linha de comando

```
remote-services --status       # imprime on / partial / off (código 0 se algum serviço roda)
remote-services --enable       # liga sem abrir a tela
remote-services --disable      # desliga sem abrir a tela
remote-services --dry-run      # simula tudo, não executa nada (para testar no PC)
remote-services --dry-run --no-network
```

Outras opções: `--device ID`, `--fullscreen`, `--no-gamepad`, `--accent COR` e
`--screenshot PPM` (desenha um quadro 1280x720 sem janela). `--help` lista tudo.

## Ícone na barra de cima (Wi-Fi / energia / bateria)

Quem desenha esses ícones é o **EmulationStation**, não os scripts: ele os pinta como
bitmaps 32x16 no `swapBuffers` do `Renderer_GLES10.cpp`. Por isso o ícone exige um patch
pequeno no ES (pasta `es-patch/`):

* o app mantém o arquivo `/tmp/remote-services.on` (existe quando algum serviço está rodando;
  atualizado ao abrir o app, a cada ação e em `--status`). `/tmp` é limpo no boot e os
  serviços também voltam desligados, então os dois nunca ficam fora de sincronia depois
  de um reinício;
* o patch (`es-patch/remote-service-indicator.patch`) adiciona `RemoteIcon.h` (ícone de
  terminal `>_`) e um bloco que o desenha no slot livre `w - 135`, à esquerda do Wi-Fi
  (`w - 100`), da energia (`w - 65`) e da bateria (`w - 32`); sem o arquivo, o slot fica
  em branco, ou seja, nada aparece.

> **Atenção:** o patch ainda procura `/tmp/remote-service.on` (nome antigo, sem o "s"), mas o app
> grava `/tmp/remote-services.on`. Ajuste o caminho no patch antes de aplicar.

Aplicar: `git apply es-patch/remote-service-indicator.patch` na raiz do código do ES e
recompilar. Se alguém ligar os serviços pelos scripts antigos, o arquivo só é atualizado
na próxima vez que o app (ou `remote-services --status`) rodar.

## Aviso de versão nova

Ao abrir, o app lê em segundo plano o `version.txt` da branch `main` deste repositório com o `curl` do sistema, limitado a 6 s. Se a versão de lá for
mais nova que a do binário (`CARGO_PKG_VERSION`, comparada como semver, inclusive `-alpha`/`-beta`),
mostra um aviso por cima da tela pedindo para baixar a versão nova e trocar os arquivos manualmente.
A, B, Start, Enter, Esc ou um toque fecham o aviso sem sair do app; enquanto ele está aberto, os
botões não chegam ao app. Sem rede, sem `curl` ou com resposta inválida, nada aparece.

Como o aviso compara com o `version.txt` da `main`, suba a versão nesse arquivo **só junto com a
release**; se subir antes, o aviso aparece e a página de releases ainda mostra a versão antiga.

- `--no-update-check` desliga a verificação.
- `--update-preview 9.9.9` mostra o aviso sem consultar a rede (também com `--screenshot`).
- Código: `src/update.rs`, **idêntico em todos os apps** (como o `header.rs`): busca, comparação de
  versões e desenho do aviso, com testes. O `main.rs` de cada app inicia a busca, desenha o aviso
  por cima do quadro e trata a entrada enquanto ele está aberto.

## Verificado e não verificado

* 27 testes automáticos (estado por `/proc` falso, rota padrão, planos de comandos,
  ligar/desligar/falhas na simulação, arquivo de estado, desenho da tela e clique).
* O patch do ES foi checado com `git apply --check` no código do fork
  `christianhaitian/EmulationStation-fcamod`, **mas não foi compilado**, e esse fork é o
  da linha Odroid Go (go2/DRM). Não confirmei que o ES do dArkOS usa o
  mesmo `Renderer_GLES10.cpp` e as mesmas posições.
* Não testado no aparelho: os comandos reais com `sudo -n`, a tela no KMSDRM e o
  launcher dentro do EmulationStation.
