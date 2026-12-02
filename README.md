# Urna Eletrônica para Grêmio Estudantil

![Urna eletrônica e painel do mesário](banner.svg)

Sistema de votação para **grêmios estudantis e simulações**, que roda direto no navegador e é publicado de graça no **GitHub Pages**. Um celular faz o papel de **painel do mesário** e controla até **10 urnas**, sem precisar de servidor próprio.

## Recursos

- **Urna no estilo clássico**, com display, foto da chapa, teclado, BRANCO, CORRIGE e CONFIRMA, além de sons.
- **Painel do mesário para celular**: pareia as urnas por código, libera **um voto por vez** e acompanha o status de cada urna.
- **Urna sempre bloqueada** até o mesário liberar. Depois de cada voto, ela bloqueia sozinha (ou após 2 minutos sem voto).
- **Sigilo do voto**: o painel nunca recebe o voto individual, só contagens.
- **Apuração por urna e geral**, com barras, percentuais e imagem do resultado para baixar.
- **Encerramento mesmo com urnas offline**: o resultado fica marcado como *parcial* até todas entregarem o arquivo final.
- **Proteção contra perda de dados**: duas cópias locais em cada urna, backup do painel e arquivo final com hash de integridade.
- **Identificação de cada urna** por ID, com bloqueio de urnas duplicadas.
- **Reconexão automática** e verificação periódica das conexões.
- **Tela cheia** e layout que se adapta a celular, tablet e computador, sem rolagem na urna.

## Como funciona

```mermaid
flowchart LR
  P["📟 Painel do mesário"] <-->|"WebRTC · código de 6 letras"| U1["🗳️ Urna 1"]
  P <--> U2["🗳️ Urna 2"]
  P <--> U10["🗳️ ... até 10 urnas"]
```

1. Cada urna mostra um **código de 6 letras**.
2. O mesário digita o código no painel e as urnas se conectam diretamente entre os navegadores (WebRTC, via [PeerJS](https://peerjs.com)).
3. As chapas e as fotos são enviadas pelo painel para as urnas.
4. O mesário toca em **Liberar voto**, o eleitor vota e a urna bloqueia sozinha.
5. Ao encerrar, cada urna envia seu resultado ao painel. Se estiver offline, ela gera um arquivo `urna-XX.json` para importar depois.

## Publicar no GitHub Pages

1. Crie um repositório e envie estes arquivos para a **raiz**: `index.html`, `urna.html`, `painel.html`, `tutorial.html`, `comum.js` e `banner.svg`.
2. No repositório, abra **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e salve.
4. Em alguns minutos o site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

> Depois de atualizar arquivos, o navegador pode levar até uns 10 minutos para carregar a versão nova. Abrir `painel.html?r=1` força a atualização.

## 📱 Como usar (resumo)

1. Abra `painel.html` no celular do mesário, cadastre as chapas, crie um **PIN** e toque em **Criar eleição**.
2. Abra `urna.html` em cada aparelho e toque em ⛶ para a tela cheia.
3. No painel, digite o código de cada urna e toque em **Parear**.
4. Para cada eleitor, toque em **Liberar voto**.
5. No fim, abra **Apuração** → **Encerrar votação**.

O passo a passo completo, com imagens e solução de problemas, está no [tutorial](tutorial.html) (`tutorial.html` no site publicado).

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | Página inicial com os atalhos |
| `urna.html` | Urna do eleitor |
| `painel.html` | Painel do mesário e central de apuração |
| `tutorial.html` | Manual rápido para o professor |
| `comum.js` | Funções compartilhadas (hash, armazenamento, conexão) |
| `banner.svg` | Imagem deste README |

## Segurança e limitações

- O PIN é definido na tela do painel e guardado apenas como hash. **Nenhuma senha fica no código público.**
- Tudo roda no navegador. Quem tiver conhecimento técnico pode adulterar o sistema, então ele serve para **grêmios, simulações e atividades escolares**, **não para eleições oficiais**.
- Com a **apuração ao vivo** ligada, quem vê o painel pode deduzir o último voto comparando as contagens. Desligada, o resultado só aparece ao encerrar.
- Não limpe os dados do navegador nas urnas durante a votação.

## Redes com firewall

O PeerJS usa um servidor público só para o primeiro contato entre os aparelhos, e algumas redes (escolas, órgãos públicos) bloqueiam esse tipo de conexão. Se isso acontecer:

- use o **hotspot do celular** do professor;
- configure um servidor **TURN em TCP/443** na constante `TURN_EXTRA` do `comum.js`;
- ou use a contingência por arquivo (`urna-XX.json`), que não depende de internet.

Teste sempre a rede no local antes do dia da votação.

## Autoria e licença

Desenvolvido por **Guilherme Henrique Santos da Costa**.
Contato para licenciamento comercial: [guilherme.santos.costa@alumni.usp.br](mailto:guilherme.santos.costa@alumni.usp.br)

Licença: **MIT com cláusula de autorização comercial**. Uso comercial depende de autorização por escrito.
© 2026 – Todos os direitos reservados.
