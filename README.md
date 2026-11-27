<p align="center">
  <img src="docs/logo.png" alt="Ícone do Faxineiro: uma mão limpando uma pasta" width="140">
</p>

<h1 align="center">Faxineiro</h1>

<p align="center">
  <b>Organiza as suas pastas no Windows: Downloads, Documentos, Imagens e pastas de fotos.</b><br>
  Ele lê o que tem dentro, reconhece viagens e temas das fotos, acha arquivos repetidos<br>
  e mostra como vai ficar antes de mexer. Nada sai do lugar sem a sua aprovação.
</p>

<p align="center">
  <a href="https://github.com/pedrotofo/faxineiro/releases/latest"><img src="https://img.shields.io/github/v/release/pedrotofo/faxineiro?label=vers%C3%A3o&color=CFE6F8&labelColor=1c1c1a&style=for-the-badge" alt="Versão mais recente"></a>
  <img src="https://img.shields.io/badge/para-Windows-2F6A9E?labelColor=1c1c1a&style=for-the-badge" alt="Para Windows">
</p>

<p align="center">
  <a href="https://github.com/pedrotofo/faxineiro/releases/latest"><b>Baixar o instalador</b></a>
  &nbsp;·&nbsp;
  <a href="#como-funciona">Como funciona</a>
  &nbsp;·&nbsp;
  <a href="#como-instalar">Como instalar</a>
  &nbsp;·&nbsp;
  <a href="#seus-arquivos">Seus arquivos</a>
</p>

<br>

## Como funciona

Cinco passos, da pasta bagunçada até a pasta organizada. **Nada é movido até você clicar em Organizar.**

<table>
  <tr>
    <td width="38%" valign="top">
      <h3>1. Escolha a pasta</h3>
      <p>Arraste uma pasta para a janela ou use os atalhos de Downloads, Documentos, Imagens e Área de Trabalho.
      O Faxineiro organiza os arquivos soltos da pasta; as subpastas que já existem ficam como estão.</p>
    </td>
    <td width="62%"><img src="docs/tela-pasta.png" alt="Tela para escolher a pasta"></td>
  </tr>
  <tr>
    <td valign="top">
      <h3>2. Ele mostra o que achou</h3>
      <p>Quantas fotos RAW e JPG, vídeos, documentos e instaladores. E, principalmente:</p>
      <ul>
        <li><b>Viagens:</b> fotos e vídeos feitos longe de casa, com o nome da cidade e o mês. A casa é descoberta
        sozinha, pela cidade onde está a maioria das suas fotos com localização. Fotos de câmera sem GPS entram pela data.</li>
        <li><b>Temas:</b> imagens que chegaram juntas (por exemplo, fotos que um cliente mandou) ganham um tema:
        produto, moda, comida, retratos, prints de tela e outros.</li>
        <li><b>Repetidos:</b> o mesmo arquivo com nomes diferentes.</li>
        <li><b>Premiere:</b> avisa quando um arquivo é usado num projeto do Premiere, para não quebrar o projeto.</li>
      </ul>
      <p>Errou? Clique e corrija: mude o nome, diga que não é viagem ou escolha outra cidade como casa.</p>
    </td>
    <td><img src="docs/tela-analise.png" alt="O que o Faxineiro encontrou na pasta"></td>
  </tr>
  <tr>
    <td valign="top">
      <h3>3. Escolha como organizar</h3>
      <p>Por tipo, por data, por viagem e tema ou por câmera. Ajustes: separar RAW e JPG da mesma foto,
      renomear, mandar repetidos para a Lixeira, juntar instaladores.</p>
    </td>
    <td><img src="docs/tela-como-organizar.png" alt="Opções de organização"></td>
  </tr>
  <tr>
    <td valign="top">
      <h3>4. Veja antes de mexer</h3>
      <p>Antes e depois lado a lado, com o número de arquivos de cada pasta. Os nomes novos aparecem por grupo,
      com um exemplo, e cada grupo pode ser ligado ou desligado. O nome da viagem dá para editar ali mesmo.</p>
    </td>
    <td><img src="docs/tela-previa.png" alt="Prévia: antes, depois e nomes novos"></td>
  </tr>
  <tr>
    <td valign="top">
      <h3>5. Pronto, e dá para desfazer</h3>
      <p>Cada mudança fica registrada. Dá para desfazer uma linha ou tudo, inclusive tirando os repetidos
      de volta da Lixeira. A última organização também pode ser desfeita depois, ao abrir o programa de novo.</p>
    </td>
    <td><img src="docs/tela-pronto.png" alt="Tela final com o registro e os botões de desfazer"></td>
  </tr>
</table>

## Como instalar

1. Baixe o `Faxineiro-…-setup.exe` na [página da versão mais recente](https://github.com/pedrotofo/faxineiro/releases/latest).
2. Abra o arquivo. O Windows pode mostrar um aviso azul (“O Windows protegeu o computador”), porque o programa
   ainda não tem assinatura digital. Clique em **Mais informações** e depois em **Executar assim mesmo**.
3. Aceite os termos de uso e pronto. Não pede senha de administrador e instala só para o seu usuário.

Precisa do Windows 10 ou 11. Para conferir que o arquivo baixado é o original, compare o resumo SHA-256 com o
arquivo `.sha256` da mesma versão: `Get-FileHash Faxineiro-…-setup.exe`.

## Seus arquivos

- **Nada é apagado sem você pedir.** Repetidos vão para a Lixeira do Windows. Apagar de vez é um botão separado,
  que só apaga esses repetidos e pede confirmação.
- **Tudo pode ser desfeito.** O registro de cada organização fica em `%APPDATA%\Faxineiro\historico`.
- **Nada sai do seu computador.** O reconhecimento de temas e a localização das viagens funcionam sem internet.
  O Faxineiro não envia fotos, nomes de arquivos nem dados de uso para lugar nenhum.
- **Pastas do sistema ficam de fora.** Windows, Arquivos de Programas e AppData são recusadas.

## Direitos

O Faxineiro é gratuito para usar, mas não pode ser copiado, vendido, modificado, descompilado nem publicado em
outros sites sem autorização por escrito do autor (Lei 9.609/98 e Lei 9.610/98). Os termos completos e as licenças
dos componentes de terceiros aparecem no instalador.

Lista de cidades: [GeoNames](https://www.geonames.org) (CC BY 4.0). Reconhecimento de imagens: CLIP, da OpenAI (MIT).

© 2026 Pedro Tofo / Caravela Studio. Todos os direitos reservados.
