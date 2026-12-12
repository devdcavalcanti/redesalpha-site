# Site Redes Alpha: versão final

## O que tem na pasta
- `index.html`: o site.
- `f/`: as 160 imagens da cena de abertura (80 para computador, 80 para celular). Não apague.
- `og.jpg`: a imagem que aparece quando o link é compartilhado no WhatsApp.
- `cine/`: cenas da seção cinematográfica (`cena1.webp` a `cena5.webp`) e quadros das transições (`t1/` = corda → varanda). Para incluir as transições 2→3, 3→4 e 4→5, extraia os quadros do vídeo para `cine/t2/`, `t3/`, `t4/` e troque o 0 pelo número de quadros em `const TR=[96,0,0,0]` no `index.html`. Comando: `ffmpeg -i video.mp4 -vf "fps=12,scale=1120:630" -c:v libwebp -quality 60 cine/t2/%03d.webp`.
- `midia/`: vídeo do gato da seção Pets (`gato.mp4`) e a imagem de capa (`gato.jpg`).
- `fotos/`: hoje tem 3 imagens **ilustrativas** de IA nas quadras (`quadra-society.jpg`, `quadra-areia.jpg`, `condominio.jpg`). Quando o cliente mandar as fotos reais, substitua com os mesmos nomes e apague a linha "Imagens ilustrativas." da seção Quadras no `index.html`.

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
