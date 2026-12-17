# Jornada com Deus: pacote PWA

Arquivos: index.html, manifest.webmanifest, sw.js e três ícones PNG. Todos ficam juntos, na mesma pasta.

## 1. Publicar de graça
GitHub Pages: crie um repositório público, envie os arquivos para a raiz e, em Settings > Pages, escolha Deploy from a branch, main, / (root). O endereço aparece em alguns minutos.
Cloudflare Pages: crie um projeto Pages com envio direto de arquivos e envie a pasta.
Os dois entregam HTTPS, que o modo offline exige.

## 2. Instalar no iPhone
Abra o endereço no Safari, toque em Compartilhar e em Adicionar à Tela de Início. O funcionamento offline ainda não está implementado no service worker atual. A comunicação com o ChatGPT requer internet.

## 3. Conectar o ChatGPT pelo Atalhos (sem senha)
Precisa do app ChatGPT instalado, com a sua conta, e da ação Perguntar ao ChatGPT disponível no Atalhos. No iPhone, crie um atalho chamado exatamente Jornada ChatGPT com estas ações:
1. Obter Área de Transferência.
2. Perguntar ao ChatGPT, usando a Área de Transferência como entrada. Se houver opção de conversa nova, use-a para cada pedido.
3. Copiar para a Área de Transferência, com a resposta do ChatGPT (não o pedido).
4. Abrir URLs: https://abelportuga.github.io/Jornada-com-Deus/#retorno

No Jornada com Deus, use Estudar com ChatGPT (Atalhos), Consultar professor (Atalhos) ou Buscar leituras com ChatGPT (Atalhos). O app prepara a pergunta, copia-a e inicia o atalho. Ao retornar, tenta ler a resposta e confere o identificador do pedido, a data e a etapa antes de aplicar. Se o iOS bloquear a leitura automática, volte ao mesmo navegador/aplicativo de origem e toque em Receber resposta do ChatGPT, permitindo colar. Safari e o app instalado na tela inicial podem ter armazenamentos separados: teste primeiro no Safari. Não envie respostas ou dados pessoais na URL.
As leituras recebidas exigem conferência da fonte e aprovação; as ações propostas pela IA também exigem aprovação. A conexão oficial e o fluxo automático em um iPhone real ainda não foram verificados. A opção manual permanece disponível, inclusive para outros dispositivos e navegadores. Nenhuma senha, chave de API ou sessão da conta é armazenada no Jornada com Deus.

## 4. Entrar com o ChatGPT (OAuth)
A OpenAI oferece o login Continuar com o ChatGPT, com uso do plano, para apps de código aberto e locais. App hospedado remotamente depende de aprovação pelo formulário de interesse da OpenAI. Esse acesso gera respostas e não dá acesso às suas conversas. Para trazer conversas antigas, use a exportação de dados do próprio ChatGPT.

## 5. Liturgia do dia
O app calcula tempo litúrgico, cor, semana e ano A, B ou C. As leituras vêm da fonte oficial: abra o link da CNBB ou o da Vatican News, copie e cole no campo da aba Hoje. Ainda não há busca automática das leituras, porque não encontrei uma fonte oficial aberta para o Brasil.

## 6. Importar conversas do ChatGPT
Aba Jornada, Importar estudos do ChatGPT. Escolha o conversations.json da exportação oficial de dados. Só os títulos marcados com IA: sim vão no pacote de aula.

## 7. Currículo de competências
Aba Estudos, Currículo e mapa de conhecimentos: 20 temas da formação bíblica complementar. O estado de cada tema (ainda não estudado, em aprendizagem, em revisão, com dificuldades, domínio demonstrado) vem só do seu desempenho nas perguntas. O app escolhe o foco do dia e você pode trocar.

## 8. Fontes e busca
Fontes oficiais com link (CNBB, Catecismo, Compêndio e Vatican News) e as que você adicionar. A busca olha aulas salvas, diário, cartões e conversas importadas e mostra a origem. A conferência de referências confirma livro e capítulo na Bíblia católica, não o versículo nem o texto.

## 9. Buscar as leituras com a IA
Aba Hoje, Buscar as leituras com a IA. O app monta o pedido (hoje ou amanhã), você o envia à sua IA pelo mesmo atalho Jornada ChatGPT ou copiando e colando. A resposta do atalho é importada no retorno quando o navegador permite; caso contrário, use Receber resposta do ChatGPT ou o método manual. O app só aceita se a data estiver certa, a IA tiver confirmado em fonte oficial e as referências existirem na Bíblia católica. Ele mostra o link da fonte para você conferir e só guarda depois de você tocar em Usar estas leituras. A IA informa só as referências, não o texto.
