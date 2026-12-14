# APATA — Site da ONG

Site da **APATA (Associação Protetora dos Animais para Tratamento e Adoção)**, uma ONG de Canápolis que cuida de cães e gatos em situação de rua. Fiz o site para apresentar o trabalho da associação, mostrar alguns dos animais atendidos e deixar as pessoas ajudarem com uma doação.

## O que tem no site

- **Topo** com a logo e o lema da ONG: "Transformando a dor do abandono em recomeços".
- **Sobre** com um resumo da história da APATA e números que sobem até o valor final quando a seção aparece na tela.
- **Carrossel de animais** com fotos em círculo. Ele roda sozinho, pausa quando o mouse passa por cima e vira rolagem manual para quem desativa animações no sistema.
- **Formulário de doação** com valores prontos (R$20, R$50, R$100) ou outro valor a partir de R$5, nas opções única ou mensal, via PIX.
- Layout responsivo, que funciona no celular e no computador.

## Tecnologias

- HTML5
- CSS3 (variáveis, grid, flexbox e animações)
- JavaScript puro, sem frameworks nem bibliotecas
- Fontes Fraunces e Inter, pelo Google Fonts

## Como rodar

Não precisa instalar nada. Baixe o repositório e abra o `index.html` no navegador.

## O que falta

- **Pagamento por PIX.** O formulário de doação já guarda o valor e a frequência escolhidos, mas ainda não gera o QR Code nem o código "copia e cola". Falta fazer o backend e ligar a um gateway de pagamento. O ponto de conexão no código é a função `window.

