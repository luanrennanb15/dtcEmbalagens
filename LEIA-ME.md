# Site DTC Embalagens

Site institucional estático. Sem build, sem dependência, sem custo de servidor.
Para ver: abra o `index.html` no navegador (duplo clique).

## Identidade visual

Tudo foi extraído do cartão de visita que está em `imagens/`.

A marca é monocromática azul, sem nenhuma cor quente. As cores estão no topo de
`assets/css/style.css`, no bloco `:root`, e foram amostradas da arte digital
oficial da DTC (o guia de tamanhos) — não estimadas da foto do cartão, que
saíram bem mais claras por causa da iluminação. Os valores reais são `#0050b3`
para o azul da marca e `#002d7e` para o navy institucional.

A logo em `assets/img/logo.svg` é o cubo isométrico refeito com essa cor. O logo
real é de uma cor só, com as faces separadas apenas por vãos brancos — a versão
anterior tinha três tons de azul, o que estava errado. O nome segue o cartão:
"DTC" em cinza-escuro e "EMBALAGENS" em azul, com espaçamento largo.

### Sobre o verde do WhatsApp

Existem dois verdes no `:root`, e a diferença é proposital. O verde oficial do
WhatsApp (`#25d366`) é claro demais para receber texto branco em cima: dá
1,98:1 de contraste, quando o mínimo legível é 4,5:1. Então `--cor-whatsapp`
é uma versão escurecida (`#0a8339`, 4,86:1) usada nos botões com texto, e
`--cor-whatsapp-oficial` só aparece no botão flutuante, que no celular é apenas
o ícone — reconhecível pela forma e pela cor, sem texto para ler.

Escurecer o verde criou um segundo problema: no hero navy ele deixa de se
destacar do fundo. As duas exigências se excluem matematicamente (uma pede
luminância abaixo de 0,183, a outra acima de 0,202). A saída foi dar ao botão
um contorno claro por dentro, que separa do fundo sem clarear o preenchimento.

Todas as combinações de cor do site foram medidas e passam no mínimo de
contraste da WCAG.

## Como editar

Praticamente tudo que muda no dia a dia está em **um único arquivo**:
`assets/js/config.js`. Consultores, produtos, categorias, diferenciais e
segmentos saem de lá. Tudo que ainda precisa ser confirmado com o cliente está
marcado com `// TODO`.

Os dois números do cartão já estão configurados: Douglas (15) 98838-6382 e
Tainá (15) 98810-7191. O primeiro da lista é o contato padrão do botão
flutuante. O Instagram `@dtc_embalagem` também já está ligado.

Campos vazios no config simplesmente não aparecem no site. Isso é de propósito:
é melhor a seção sumir do que exibir um endereço ou CNPJ inventado.

## Responsividade

O layout tem cinco faixas, definidas no fim do `style.css`: 1200px (notebook
pequeno), 1024px (tablet deitado — hero e conteúdo empilham, diferenciais viram
2x2), 900px (tablet em pé — o menu vira hambúrguer), 560px (celular — tudo em
uma coluna, botões de largura total) e 380px (celular pequeno — reduz respiros).

Há mais duas regras de contexto. Uma para telas de toque, que aumenta os alvos
de clique, desliga os efeitos de hover (em toque eles ficam "grudados" depois do
clique) e força 16px nos campos do formulário, senão o iPhone dá zoom sozinho ao
focar num campo. Outra para celular deitado, que reduz as alturas para o
conteúdo não ficar espremido.

A altura do cabeçalho é a variável `--altura-cabecalho`. Ela é usada em três
lugares que precisam bater entre si: a altura da barra, a posição do topo do
menu mobile e o `scroll-padding` das âncoras. Se for mexer na altura do
cabeçalho, mexa só na variável.

Vale abrir no celular de verdade antes de publicar. O modo responsivo do
navegador (F12) acerta o layout, mas não reproduz teclado virtual, rolagem por
toque nem a barra do navegador aparecendo e sumindo.

## Preços

O site não mostra preço em lugar nenhum, e o `config.js` também não tem preço
dentro. Isso é intencional: o `config.js` é baixado pelo navegador de qualquer
visitante, então qualquer concorrente conseguiria abrir e ler a tabela inteira.

A tabela real está em `TABELA-PRECOS-INTERNA.md`, que é só referência e não é
lido pelo site. Ele já está no `.gitignore`, então nunca vai para o GitHub. Mas
atenção: se você publicar arrastando a pasta inteira para o Netlify, o arquivo
vai junto. Apague antes de fazer upload manual.

## O que ainda falta

As medidas do catálogo já são as reais, passadas pelo Douglas. Falta confirmar
duas coisas que ficaram ambíguas na lista dele, ambas anotadas no arquivo de
preços: se os sacos de lixo reforçados custam mesmo o mesmo valor nos quatro
tamanhos, e quantos copos vêm em cada caixa. Garrafas aparecem no cartão de
visita mas não vieram com medida nem preço, então estão no site como "sob
consulta".

Pegar também CNPJ, e-mail, cidade/região de atendimento e horário, e revisar a
lista de promessas na seção "A empresa" — há um comentário no `index.html`
marcando exatamente onde.

## Guia de tamanhos

A arte `assets/img/guia-tamanhos.jpg` ganhou seção própria entre o catálogo e
"A empresa". No desktop ela fica ao lado do texto; no celular vai abaixo, com
largura limitada para não virar uma parede. Clicar abre a imagem em tamanho
real, o que no celular aciona o visualizador nativo com zoom — sem precisar de
biblioteca de lightbox.

**Atenção:** a arte lista sete medidas (25x35, 30x40, 35x45, 38x48, 40x50, 45x60
e 70x90), mas a lista de preços do Douglas só cobre quatro delas. Ou o catálogo
está incompleto, ou a arte anuncia medidas que ele não tem. Vale alinhar antes
de publicar.

## Fotos dos produtos

Todos os produtos do catálogo têm foto, em `assets/img/produtos/`. Elas carregam
sob demanda, então não pesam na abertura da página.

Garrafas plásticas estão fora do ar por enquanto — o produto está comentado no
`config.js` e o texto do site não menciona mais garrafas, para não prometer o
que o catálogo não mostra. A foto continua salva. Para reativar, apague as
linhas de comentário em volta do bloco no `config.js` e recoloque a palavra nos
textos (descrição da home, intro do catálogo, rodapé e meta tags).

As fotos foram padronizadas antes de entrar no site: recortadas na borda do
produto, redimensionadas para o produto ocupar 92% do quadro e coladas numa tela
branca de 900x675 (proporção 4:3, a mesma da moldura do card). É por isso que os
cards ficam idênticos mesmo os originais tendo tamanhos bem diferentes, de
491x419 a 1536x1024.

A de "Embalagens em Geral" exigiu um passo a mais: a faixa de produtos era muito
larga (2,9:1) e, espremida no card, os itens ficariam pequenos demais para
reconhecer. Em vez de encolher tudo, recortei um trecho de 4:3 com potes,
frascos e sacos zip — variedade suficiente para a mensagem do card, com os itens
em tamanho legível e nenhum cortado pela borda.

Cinco dos originais vieram com título e descrição escritos dentro da imagem.
Esse texto foi apagado no tratamento, de propósito: ele repetiria o que o card
já escreve logo abaixo, ficaria ilegível no tamanho real de exibição, não é lido
pelo Google e não funciona em leitor de tela. Texto é papel do HTML; a imagem
mostra o produto.

Para adicionar uma foto nova, o caminho seguro é repetir esse padrão: fundo
branco, produto centralizado, arquivo salvo em 900x675. Depois é só apontar o
campo `imagem` do produto no `config.js` para `assets/img/produtos/arquivo.jpg`.

Se a foto vier em outra proporção o site não quebra — o CSS usa `object-fit:
contain`, que reduz a imagem até caber inteira e nunca corta. Só vai sobrar
faixa branca dos lados, e o card ficará visualmente diferente dos outros.

Guarde os originais em `imagens/produtos/`, que está no `.gitignore` e não vai
para o site. Só as versões tratadas dentro de `assets/` são publicadas.

## Formulário de orçamento

Sem configuração, o formulário monta a mensagem e abre o WhatsApp já preenchido
— funciona bem e não custa nada. Para receber por e-mail, crie uma conta
gratuita no Formspree, copie a URL do endpoint e cole em `CONFIG.formEndpoint`.

## Publicar

O site é estático, então qualquer hospedagem serve. As opções gratuitas mais
simples são Netlify (arrastar a pasta em app.netlify.com/drop e está no ar),
Vercel e GitHub Pages — este último aproveita o repositório git que já existe na
pasta. Depois é só apontar o domínio para a hospedagem escolhida.

Ao publicar, atualize a URL nas meta tags do `index.html` (`canonical` e
`og:url`) e cadastre o negócio no Google Meu Negócio. Para uma distribuidora
local recém-aberta, o perfil no Google costuma trazer mais contato nos primeiros
meses do que o site sozinho — e o site serve justamente para dar credibilidade a
quem clicar de lá.

---

# Próximas atualizações

Nada aqui está construído. É o plano, com as decisões já discutidas registradas
para não precisar redescobrir tudo depois.

## 1. Publicar num subdomínio gratuito

Primeiro passo, e o mais simples. O site vai ao ar num subdomínio gratuito da
própria hospedagem — `dtc-embalagens.netlify.app`, `dtcembalagens.vercel.app` ou
`luanrennanb15.github.io/dtcEmbalagens`. Não custa nada e já serve para
apresentar ao cliente e circular no Instagram.

O Netlify costuma dar o endereço mais apresentável, porque não carrega o nome de
usuário nem o nome do repositório no meio. Quando fizer sentido registrar
`dtcembalagens.com.br`, o domínio próprio é só apontado para a mesma hospedagem
— o site não muda em nada.

Lembre de tirar o `noindex` do `index.html` quando sair da fase de demonstração,
senão o Google nunca vai indexar.

## 2. Área do dono: cadastro de fornecedores e comparativo de preços

Uma área privada, de acesso exclusivo do dono, onde ele cadastra os fornecedores
com os produtos que cada um oferece e os respectivos valores. Ao buscar um item,
o sistema mostra um ranking em cascata dos fornecedores que têm aquele item, do
mais barato ao mais caro, indicando quanto cada um está acima do melhor preço.
Verde no mais barato, vermelho no mais caro.

O objetivo é substituir o que hoje é feito abrindo conversas de WhatsApp e
comparando de cabeça.

### Isto é outro sistema, não uma página deste site

Importante não confundir. Este site é estático: arquivos iguais para todo mundo,
sem servidor e sem banco. A área do dono precisa de banco de dados, login e um
servidor no meio. É outra aplicação, que só compartilha a marca.

E não pode ser uma página escondida daqui. Página não listada é página pública
que ainda não foi encontrada, e senha conferida no JavaScript não protege nada —
qualquer pessoa abre o código e lê. Tabela de preço de fornecedor é exatamente o
que um concorrente gostaria de ver, então isso exige login de verdade, no
servidor.

### Como os dados se organizam

São três cadastros: **fornecedor**, **produto** e a ligação entre os dois, que
vale a pena chamar de **oferta**.

O ponto que engana: o preço não pertence ao produto nem ao fornecedor. O mesmo
copo custa um valor num fornecedor e outro noutro; e o fornecedor não tem "um
preço", tem um preço para cada item. O preço pertence ao encontro dos dois — por
isso a oferta existe como cadastro próprio, guardando preço, data da última
alteração e uma observação livre.

Essa observação parece dispensável e não é. É onde cabe "só entrega acima de 10
caixas" ou "atrasou duas vezes" — o que impede a tela de virar uma máquina que
só olha número.

### O que faz dois itens serem o mesmo item

Esta é a decisão central, e é dela que tudo depende.

A comparação só acontece entre itens idênticos. Sacola 30x45 e sacola 40x45 são
produtos diferentes e nunca se comparam entre si. Isso simplifica muito a lógica
— basta agrupar por item e ordenar por preço, sem conversão de unidade.

Mas transfere todo o peso para a identidade do item. Se o produto for
identificado por um nome digitado, quebra na primeira semana: alguém cadastra
"Sacola 30x45", depois "sacola 30x45", depois "Sacola 30X45 branca". Para uma
pessoa é o mesmo item; para o sistema são três, cada um com um fornecedor só, e
o comparativo fica vazio sem dar erro nenhum.

Por isso o item não deve ter nome digitado como identidade. Ele é composto de
campos separados — tipo, medida, cor e embalagem — e são esses campos que
definem se duas ofertas comparam. O nome que aparece na tela é montado a partir
deles. Na prática: **listas de escolha no cadastro, nunca caixa de texto livre.**

O preço dessa regra é que, se um fornecedor vende a 30x45 em pacote de 5 kg e
outro em pacote de 3 kg, o sistema fica calado — são itens diferentes pela
regra. É justamente o caso em que se queria uma resposta. É um bom negócio por
enquanto, porque silêncio não engana ninguém, e é reversível depois. Só guarde a
quantidade da embalagem desde o começo, mesmo sem usar, senão a correção futura
exige recadastrar tudo.

### Detalhes do comparativo

A referência é sempre o mais barato: cada linha mostra quanto custa escolher
aquele fornecedor em vez do melhor. Mostre reais e porcentagem juntos, porque
cada um esconde o que o outro revela — R$ 3,00 é pouco sobre R$ 200 e é muito
sobre R$ 20.

Item com um fornecedor só não recebe cor. Ele não é "o mais barato", não há com
quem comparar, e pintar de verde seria mentira.

Com apenas dois fornecedores, um sempre seria verde e o outro sempre vermelho,
mesmo numa diferença de 2% — o que passa uma mensagem errada. Vale um limite:
só pinta de vermelho acima de uns 5% de diferença; abaixo disso, os dois ficam
neutros e a leitura correta aparece, que é "estão empatados, decida por prazo ou
atendimento".

A cor nunca deve ser o único sinal, porque cerca de 8% dos homens não distinguem
vermelho de verde. Como a lista já vem ordenada por preço, a posição carrega a
informação sozinha; a cor e o texto só reforçam.

### O que realmente vai matar este sistema

Não é dificuldade técnica. É desatualização.

Se os preços forem cadastrados com empolgação no primeiro mês e depois ninguém
atualizar, em noventa dias o sistema não fica só inútil: fica prejudicial. Vai
mostrar verde num fornecedor que subiu 20% e a compra vai ser feita errada, com
confiança.

A defesa não é técnica, é de design: **o sistema tem que admitir quando não
sabe.** A data da última atualização aparece em toda linha, sempre. Passando de
30 ou 60 dias, aquele preço aparece apagado e avisando "atualizado há 4 meses".
Um sistema que mostra a própria incerteza é muito mais útil do que um que finge
certeza.

### Histórico de preço

Decidido que não haverá histórico: preço novo substitui o antigo.

Meio-termo que custa quase nada e vale a pena: guardar na própria oferta dois
campos a mais, `preço anterior` e `data da alteração`. Sem tabela nova, sem
consulta complicada, e o sistema passa a conseguir mostrar "R$ 135,00 — subiu 5%
desde 12/06", que muda o tom de uma negociação.

O motivo de insistir é que esta é a única decisão irreversível da lista. Código
se reescreve; preço apagado não volta.

### Escopo da primeira versão

Cadastrar fornecedor, cadastrar oferta, buscar item, ver o ranking. Só isso.

Vai aparecer a tentação de registrar pedido, controlar estoque, emitir ordem de
compra. Cada uma é razoável e juntas nunca terminam. Terminando a primeira
versão pequena, ela passa a ser usada — e crescer em cima de algo vivo é bem
mais fácil que terminar algo que nunca funcionou.

### Como fazer de graça

Supabase no plano gratuito é a opção mais equilibrada: Postgres de verdade,
login já pronto, 500 MB de banco. A pegadinha é que projetos gratuitos pausam
depois de 7 dias sem uso — e como esse sistema só é aberto na hora de comprar,
ele estaria fora do ar justamente quando fosse necessário. Contorna-se com um
ping semanal agendado de graça (UptimeRobot, cron-job.org), mas é contorno, não
solução.

Firebase não pausa, porém é NoSQL, e o problema aqui é o exemplo de manual de
banco relacional. Neon é Postgres e religa sozinho, mas não traz login pronto.
Para a tela em si, Netlify, Vercel ou GitHub Pages resolvem de graça.

Com tudo custando zero, o critério de escolha deixa de ser preço e passa a ser
**quanto custa sair depois**. Postgres é formato padrão: exporta e leva para
qualquer lugar. Banco proprietário significa que migrar é reescrever. E vale
lembrar que plano gratuito encolhe — o Firebase tirou o Cloud Storage do plano
gratuito em fevereiro de 2026. Por isso, backup automático do banco desde o
primeiro dia: "grátis" e "garantido" nunca foram a mesma coisa.

### Antes de programar qualquer coisa

Para dois ou três fornecedores, uma planilha bem-feita entrega quase o mesmo
resultado numa tarde. Se o objetivo for resolver o problema do dono o quanto
antes, comece por ela.

Construir o sistema se justifica pelo aprendizado — e é um ótimo projeto para
isso, porque é pequeno, não move dinheiro, não afeta cliente se der errado, e
ainda assim encosta em banco de dados, relacionamento entre tabelas, login,
permissão, busca e uma regra de negócio com sutileza real.
