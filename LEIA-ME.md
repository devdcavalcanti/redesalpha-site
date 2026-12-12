# Site Redes Alpha: versão final

## O que tem na pasta
- `index.html`: o site.
- `f/`: as 160 imagens da cena de abertura (80 para computador, 80 para celular). Não apague.
- `og.jpg`: a imagem que aparece quando o link é compartilhado no WhatsApp.
- `fotos/`: está vazia. É aqui que entram as fotos do cliente.

## Como colocar as fotos (quando o cliente mandar)
Salve como **.jpg** e com **estes nomes exatos**, tudo em minúsculo:

| Arquivo | Onde aparece |
|---|---|
| `fotos/obra-01.jpg` até `fotos/obra-12.jpg` | Galeria "Obras entregues" (fotos em pé, 4:5, ficam melhor) |
| `fotos/quadra-society.jpg` | Card "Quadra de society" |
| `fotos/quadra-areia.jpg` | Card "Quadra de areia" |
| `fotos/condominio.jpg` | Card "Áreas de condomínio" |

- O site mostra **só as fotos que existirem**. Se não houver nenhuma `obra-XX.jpg`, a seção "Obras" some sozinha, sem deixar buraco.
- As legendas das obras 1 a 6 estão no `index.html`, na linha que começa com `const legendas=`. Troque o texto ou deixe `''` para ficar sem legenda.
- Diminua as fotos antes de subir: o lado maior com até 1600 px e o arquivo com menos de 400 KB. O site fica rápido no 4G.

## Antes de publicar
1. Defina o domínio e troque `DOMINIO` no `index.html` (linha do `canonical`).
2. Coloque `og.jpg` com o endereço completo, por exemplo `https://www.SEUDOMINIO.com.br/og.jpg`.

## O que ainda falta confirmar com o cliente
- Depoimento: foi retirado porque não temos autorização. Se ele conseguir a autorização por escrito, dá para colocar de volta.
- Endereço físico e horário (opcional): se ele tiver loja, isso ajuda no Google.
