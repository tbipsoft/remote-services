<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/tbip-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/tbip-dark.svg">
    <img alt="Tbip" src="docs/tbip-dark.svg" width="120">
  </picture>
</p>

<p align="left"><strong>Turning Bits Into Products</strong></p>

# Remote Services

Liga e desliga, com um botão, o **acesso remoto** ao aparelho: SSH, compartilhamento de arquivos pela
rede (Samba) e o gerenciador de arquivos pelo navegador. Ótimo para copiar ROMs e saves pelo Wi-Fi,
sem tirar o cartão. Substitui os itens `Enable Remote Services` e `Disable Remote Services` do menu Tools.

| R36S | RG52 Mini |
|---|---|
| <img src="docs/previews/R36s-remote.png" alt="Remote Services no R36S" height="240"> | <img src="docs/previews/rg52-mini-remote.png" alt="Remote Services no RG52 Mini" height="240"> |

## 🎮 Aparelhos

Funciona em **qualquer aparelho com dArkOS**, e a tela se adapta ao formato de cada um. Fora do
dArkOS o app mostra **DEVICE INCOMPATIBLE** e não faz nada.

## 📥 Como instalar

1. Abra a página da [última versão](https://github.com/tbipsoft/remote-services/releases/latest)
   (no GitHub, é o link **Releases** na coluna da direita).
2. Em **Assets**, baixe o arquivo `remote-services.tar.gz` e extraia. Dentro estão:
   - `remote-services`: o programa;
   - `Remote Services.sh`: o script que abre o programa pelo menu;
   - `LICENSE` e `OFL-*.txt`: as licenças do app e das fontes (não precisam ir para o cartão).
3. Coloque o cartão microSD no computador. Na raiz dele, abra a pasta `roms/tools`, crie
   dentro dela uma pasta `Tbip` (se ainda não existir) e copie o programa e o script para lá.
4. Devolva o cartão ao aparelho e ligue. Abra o menu do sistema (geralmente pelo botão
   **Start**) e vá em **Options → Tools**. Se deu tudo certo, aparece a pasta **Tbip** com o
   **Remote Services** dentro.

## 🕹️ Como usar

| Botão | O que faz |
|---|---|
| **A** (ou toque no interruptor) | liga os serviços se estiverem desligados; desliga se estiverem ligados |
| **B** ou **Start** | sai (espere a ação terminar) |

A tela mostra o interruptor grande (**ON**, **OFF** ou **PARTIAL**, quando só parte dos serviços
está ligada), o estado de cada serviço e o endereço IP do aparelho. Para ligar, o aparelho precisa
estar conectado ao **Wi-Fi**.

Com os serviços ligados, no computador (na mesma rede Wi-Fi):

- **Navegador:** abra `http://IP` para ver e copiar arquivos;
- **Pasta de rede:** `smb://IP` (Mac/Linux) ou `\\IP` (Windows);
- **SSH:** `ssh ark@IP`.

Troque `IP` pelo endereço mostrado na tela. Os serviços ficam ligados até você desligar pelo app ou
reiniciar o aparelho.

> [!WARNING]
> Com os serviços ligados, o aparelho fica **visível e acessível para qualquer pessoa na mesma rede
> local**. O gerenciador de arquivos pelo navegador dá acesso a todos os arquivos do aparelho e, se a
> senha padrão do dArkOS não foi trocada, qualquer um entra pelo SSH. Esse é o comportamento do próprio dArkOS: o app
> liga os mesmos serviços, do mesmo jeito, que os itens `Enable Remote Services` e
> `Disable Remote Services` do menu Tools. Use em redes de confiança (como a Wi-Fi de casa) e
> **desligue os serviços quando terminar**, principalmente em redes públicas.

🔔 Com o aparelho conectado à internet, o app avisa quando houver uma **versão nova**. Por enquanto a
atualização é manual: baixe a versão nova e substitua os arquivos na pasta `Tbip`, como em
[Como instalar](#-como-instalar).

## 💬 Encontrou um problema ou tem uma sugestão?

Se algo não funcionou no seu aparelho ou você tem uma ideia para melhorar o app,
[abra uma issue](https://github.com/tbipsoft/remote-services/issues) ou mande um e-mail para
[tbipsoft@gmail.com](mailto:tbipsoft@gmail.com). Ao relatar uma falha, diga o
modelo do aparelho, a versão do app e, se possível, o que aparece em `/tmp/remote-services.log`.

Também aceitamos sugestões de **novos apps**: conte o que você gostaria de ter no seu aparelho.

---

Ferramentas open source para consoles portáteis com dArkOS

A **Tbip** (*Turning Bits Into Products*, ou "transformando bits em produtos") desenvolve ferramentas **open source** para o [dArkOS](https://github.com/christianhaitian/dArkOS), sistema usado em consoles portáteis de jogos. Nosso objetivo é substituir telas de terminal e scripts por interfaces gráficas claras, feitas para usar com os botões do próprio aparelho.

Todas as ferramentas são escritas em **Rust** e usam **SDL2**. Elas identificam o aparelho automaticamente, mostram apenas o que ele possui e adaptam o layout à tela.

## 🔓 Open source

Nossos projetos são distribuídos sob a **licença MIT**. Você pode usar, estudar, modificar e redistribuir o código, inclusive em outros projetos, desde que mantenha o aviso de copyright e a licença.

🛠️ Quer compilar, testar ou fazer um fork? O [guia de desenvolvimento](docs/desenvolvimento.md) explica como o app funciona por dentro.
